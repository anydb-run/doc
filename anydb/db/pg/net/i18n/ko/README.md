# anydb_pg_net

anydb의 네트워크 액세스 계층: 각 hio 워크 코어가 독립적으로 TCP 및 Unix 도메인 소켓을 리스닝하고, PostgreSQL 시작 협상과 TLS 업그레이드를 완료하며, 재사용 가능한 프레임 분할 스트림, 코어 간 취소 라우팅 및 우아한 종료를 제공합니다.

[hio](https://atomgit.com/net3/hio) 기반 단일 코어 런타임에서 핫 패스는 스레드 간 상태를 공유하지 않습니다. 종료는 시그널 watch와 제로 버퍼 클로즈 브로드캐스트에 의해 구동되며, 주기적 폴링이 없습니다.

## 기능

- 각 코어는 `bind_reused`로 동일한 TCP 주소를 리스닝하며, 커널은 연결을 각 코어의 큐에 분배합니다. 동일한 인터페이스는 `/tmp/.s.PGSQL.<port>` 형태의 로컬 소켓도 지원합니다.
- 시작 패킷은 메이저 버전 3의 모든 마이너 버전을 허용합니다. 3.2를 초과하는 마이너 버전은 서버 측에 넘겨 롤백하고 `NegotiateProtocolVersion`을 보내며, 전송 계층에서 사전에 거부하지 않습니다.
- `SSLRequest`는 제자리에서 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)로 업그레이드되며, 연결은 해당 코어의 `NetCore::shared_pool()` 버퍼 풀을 공유합니다.
- 첫 바이트가 `0x16`인 경우 직접 TLS(`sslnegotiation=direct`)로 처리합니다. 먼저 peek으로 탐지하고, 바이트는 커널 수신 큐에 남아 있으며, TLS 계층이 직접 ClientHello를 읽으므로 접두사를 결합하거나 `SSLRequest`를 대기할 필요가 없습니다.
- `hio`의 `tls` 기능을 활성화하면 kTLS를 사용합니다. 핸드셰이크가 완료되면 트래픽 키를 커널에 넘기고 사용자 공간의 TLS 상태는 초기화됩니다. 커널이 레코드 경계에서 보고하는 `-EIO`(상대편의 `close_notify`)는 정상 EOF로 정규화됩니다.
- `NetCfg::tls_mode`는 `Disabled`, `Allow`, `Require`를 제공합니다. 인증서가 구성되지 않았을 때 `Allow`는 `Disabled`로 축소되어 인증서 없이 시작할 수 있습니다. `Require`는 평문 `StartupMessage`에 대해 SQLSTATE `28000`을 반환합니다.
- TLS 인증서는 `TlsAcceptorSlot`을 통해 단일 코어에서 핫 스왑되며, SIGHUP은 파일 재
- `PgStream`은 첫 읽기 시에만 버퍼풀에서 4 KiB 블록을 대여하며, 정상 프레임은 복사하지 않는다. 유휴 상태에서는 읽기/쓰기 버퍼를 보유하지 않으며, 유휴 대기 시 `AsyncReadable::readable()`만 감싸므로 타임아웃이 진행 중인 `io.read`를 취소하지 않는다.
- 평문 및 kTLS 연결은 `into_idle`로 `IdleState`에 탈수한 뒤 `hio::idle::IdleTcpSet`에 park할 수 있다. `from_idle`로 후속 읽기를 복원하며, 버퍼에 아직 바이트가 남아 있으면 `WouldBlock`을 반환한다. 평문은 첫 읽기 시 `recv_managed()`를 경유한다.
- `CancelHub`는 `pid % core_cnt`에 따라 `CancelReq`를 해당 세션이 속한 코어로 라우팅한다. `CancelRegistry`는 16바이트 keyed MAC만 유지하며, `derive_cancel_secret`은 `pid`, 연결 세대 및 프로토콜 버전을 기반으로 무상태로 키를 파생할 수 있다.
- `Shutdown`은 `watch_shutdown_with`와 `hio::chan`의 종료 브로드캐스트에 의해 깨어지며, `wait()`는 폴링 간격을 설정하지 않는다.
- 클라이언트는 `connect_tcp`(Happy Eyeballs v2)와 `connect_uds`를 통합하여 다이얼링하며, `PgReplClient`는 아웃바운드 로직 리플리케이션 연결을 제공한다.

## 사용

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// 시작 패킷 이후의 각 프로토콜 프레임을 에코한다.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // 읽을 요청이 없을 경우 즉시 write-back하여 ACK 지연을 방지한다.
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

멀티코어 런타임에는 `#[hio::main(core_cnt = 2, mode = "each")]`를 사용하며, 각 코어가 동일한 바인딩 로직을 실행하면 주소를 재사용할 수 있다. 완전한 예제는 `examples/echo.rs`를 참조한다.

## 인터페이스

### 리스닝

- `Listener::bind_tcp`: `bind_reused`로 TCP 바인딩하며, 여러 코어가 동일한 주소를 바인딩할 수 있다.
- `Listener::bind_uds`: Unix 도메인 소켓을 바인딩하며, `uds_path(port)`는 PostgreSQL 기본 경로를 반환한다.
- `Listener::accept`: 연결을 수락하고 필요 시 `SSLRequest`/TLS 협상을 완료하며, `Incoming::Conn` 또는 `Incoming::Cancel`을 반환한다.
- `Listener::serve`: 각 세션을 인라인으로 처리하며, 동시 세션은 모두 `anydb_net::CoreServer`에 위임하여 스케줄링한다.
- `NetCfg`: 프레임 채널, TLS, `TlsMode`, 취소 라우팅, 시작 타임아웃 및 `TCP_NODELAY`(기본 활성화)를 구성한다. `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout`은 각각 `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`에 매핑되며 기본값은 비활성화다. 옵션을 백엔드가 지원하지 않으면 디버그 로그만 기록하고 수락을 중단하지 않는다. `effective_tls_mode`는 실제 실행 정책을 반환한다.
- 리스너는 `SO_RCVBUF`/`SO_SNDBUF`를 설정하지 않으며, 수신/송신 버퍼는 커널 자동 튜닝에 맡긴다.

### 세션

- `Conn::read_startup`: 시작 패킷을 읽는다.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: 형식 지정 프레임 읽기/쓰기.
- `PgStream::buffered_in`: 버퍼에 저장되었으나 아직 소비되지 않은 요청 바이트 수.
- `PgStream::pending_out`: flush를 대기 중인 응답 바이트 수.
- `Conn::into_idle` / `Conn::from_idle`: 유휴 연결의 탈수(비활성화) 및 복원. `PgStream::into_idle`는 수신/송신 버퍼에 아직 데이터가 남아 있으면 `Error::IdleWouldBlock`을 반환한다.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: 평문, 혼합 및 강제 TLS. `Require`는 평문 시작을 거부하고 `28000`에 매핑한다.
- `TlsSource::pem` / `der`: 인증서 소스로, PEM 파일 또는 런타임에 생성된 DER을 지원합니다.
- `TlsAcceptorSlot::new` / `with_pool`: 해당 코어에서 acceptor를 생성하고 버퍼 풀을 공유합니다.
- `TlsAcceptorSlot::reload` / `install`: 인증서를 다시 읽거나 교체합니다.
- `TlsAcceptorSlot::arm_reload`: SIGHUP 수신 시 자동으로 핫스왑합니다.

### 취소 및 종료

- `CancelReq`: 고정 길이 POD로, pid, 키 길이 및 256바이트 키 버퍼를 포함합니다. `new`는 4~256바이트를 검증하고, `secret_slice`는 유효한 접두사를 추출합니다.
- `CancelHub::new`: 각 코어에 락 없는 수신함을 생성합니다.
- `CancelHub::pid_for` / `owner_of` / `route`: pid에 따라 전체 `CancelReq`를 할당, 위치 파악 및 라우팅합니다. `route_u32`는 키가 없는 기존 호출과 호환됩니다.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: 해당 코어 세션 등록 및 상수 시간 검증으로, 항목은 16바이트 MAC만 저장합니다. `register_u32`는 기존 호출과 호환됩니다.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch`, 프로토콜 버전을 기반으로 상태 없이 `CancelKey`를 파생하므로, 유휴 세션은 키를 저장할 필요가 없습니다.
- `is_ktls_close_notify`: kTLS 레코드 경계를 식별하는 `EIO`입니다.
- `serve_cancel`: 세션이 속한 코어에서 취소 요청을 처리하며, 검증 실패 시 `AbortToken`을 트리거하지 않습니다.
- `Shutdown`: 공유된 SIGINT/SIGTERM 래치와 종료 브로드캐스트를 복제합니다. `wait`는 이벤트 기반으로 대기하고, `trigger`는 수동으로 트리거합니다.

### 클라이언트

- `connect_tcp`: Happy Eyeballs v2를 사용하며, 도메인 이름을 먼저 듀얼 스택으로 조회한 후 교차 방식으로 경쟁 연결을 시도합니다.
- `connect_uds`: 로컬 소켓 연결을 시도합니다.
- `dial`: `Endpoint`에 따라 통일된 연결 방식을 선택합니다.
- `ReplCfg`, `PgReplClient`: `replication=database`로 시작하고 SCRAM-SHA-256 인증을 수행하며, 사용자 공간 TLS(키 추출 비활성화)를 선택적으로 사용할 수 있습니다. `start_replication`은 `START_REPLICATION`을 보내고 `CopyBothResponse`까지 소비한 후 `XLogData`, `PrimaryKeepalive`, `StandbyStatusUpdate`를 주고받습니다. `stream_mut`는 다른 복제 명령이 동일한 프레임 채널을 재사용할 수 있도록 제공합니다.

## 설계 핵심 사항

읽기 버퍼는 `BufPool`에서 임대합니다. 첫 번째 블록은 4KiB로 고정되며, 한 프레임이 1~2번의 읽기 내에 도착하면 직접 빌려와 프레임별 복사 오버헤드가 발생하지 않습니다. 64KiB 풀 한도를 초과하는 프레임은 힙 버퍼로 전환되며, 용량은 현재 크기의 두 배로 늘리고 읽기 작업은 상각 O(n)으로 처리됩니다. 완전히 소비된 후 4개 읽기 블록을 초과하는 버퍼는 해제되고, 쓰기 버퍼는 flush 직후 반환됩니다. 유휴 연결은 사용자 공간 버퍼를 점유하지 않습니다.

쓰기 측은 프레임 단위로 대량 누적합니다. 배치 크기가 첫 번째 세그먼트 용량을 초과하면 두 번째 세그먼트를 별도로 할당하며, 더 큰 버퍼로 첫 번째 세그먼트 전체를 복사하지 않습니다. flush 시 `hio_buf::IoPair`를 사용해 두 세그먼트를 한 번의 `writev`에 전달하므로, 파이프라인 응답은 일반적으로 단일 시스템 호출만 발생합니다.

TLS 구성은 rustls가 `Arc`로 보유하며, 이는 이 crate의 유일한 공유 경계입니다. 연결이 수립된 후 각 코어는 `Rc<TlsAcceptor>`와 `Rc<BufPool>`만 유지합니다.

취소 요청은 임의의 코어로 전달될 수 있으며, `CancelHub`는 pid에 따라 수신함만 선택하므로 락을 도입하지 않습니다. 대상 코어는 상수 시간 비교를 통해 16바이트 MAC 또는 파생 키를 검증하고, 통과 시 해당 코어의 `AbortSource`가 세션에 알림을 보냅니다.

직접 TLS는 `MSG_PEEK`를 사용해 단 한 바이트만 탐색하므로 수신 큐를 소모하지 않습니다. 핸드셰이크, 인증 및 복제 프레임은 모두 동일한 `PgStream`과 코어별 버퍼 풀을 재사용합니다.
