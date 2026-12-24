# anydb_pg_net

anydb의 네트워크 액세스 계층: 각 hio 워크 코어는 독립적으로 TCP 및 Unix 도메인 소켓을 리스닝하여 PostgreSQL 시작 협상과 TLS 업그레이드를 완료하고, 재사용 가능한 프레임화 스트림, 코어 간 취소 라우팅 및 우아한 종료 기능을 제공합니다.

[hio](https://atomgit.com/net3/hio) 기반의 단일 코어 런타임; 핫패스는 스레드 간에 어떠한 상태도 공유하지 않습니다. 종료는 시그널 리스닝과 제로 버퍼 클로즈 브로드캐스트로 구동되며, 주기적인 폴링이 필요 없습니다.

## 기능

- 각 코어는 `bind_reused`를 통해 동일한 TCP 주소를 리스닝하며, 커널이 연결을 각 코어의 큐에 분배합니다. 동일한 인터페이스는 `/tmp/.s.PGSQL.<port>` 형태의 로컬 소켓도 지원합니다.
- 시작 패킷은 메이저 버전 3의 모든 마이너 버전을 허용합니다. 3.2보다 높은 마이너 버전은 서버가 후퇴 처리하며, 서버는 `NegotiateProtocolVersion`을 전송합니다. 전송 계층은 미리 거부하지 않습니다.
- `SSLRequest`는 제자리에서 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)로 업그레이드되며, 연결은 각 코어의 `NetCore::shared_pool()` 버퍼 풀을 공유합니다.
- 첫 바이트가 `0x16`이면 직접 TLS(`sslnegotiation=direct`)입니다. 먼저 피크(peek)를 수행해 해당 바이트를 커널 수신 큐에 그대로 두며, TLS 계층이 직접 ClientHello를 읽으므로 접두사 조립이나 `SSLRequest` 대기 없이 진행됩니다.
- `hio`의 `tls` 기능을 활성화하면 트래픽이 kTLS로 처리됩니다. 핸드셰이크 완료 시 트래픽 키를 커널에 인계하고 사용자 공간 TLS 상태를 제로화하며, 커널이 기록 경계(상대방 `close_notify`)에서 보고하는 `-EIO`는 깨끗한 EOF로 정규화됩니다.
- `NetCfg::tls_mode`는 `Disabled`, `Allow`, `Require`를 제공합니다. 인증서가 설정되지 않으면 `Allow`가 `Disabled`로 격하되어 인증서 없는 시작을 지원합니다. 평문 `StartupMessage`에 대해 `Require`는 SQLSTATE `28000`을 반환합니다.
- TLS 인증서는 `TlsAcceptorSlot`을 통해 코어별로 핫 스왑됩니다. SIGHUP은 파일 재읽기를 트리거하며, 진행 중인 핸드셰이크는 기존 인증서를 계속 사용합니다.
- `PgStream`은 최초 읽기 시에만 버퍼 풀에서 4 KiB 블록을 빌립니다. 일반 프레임은 복사되지 않습니다. 유휴 상태에서는 읽기/쓰기 버퍼를 보유하지 않으며, 유휴 대기는 `AsyncReadable::readable()`만 감쌉니다. 타임아웃이 진행 중인 `io.read`를 취소하지 않습니다.
- 평문 연결과 kTLS 연결 모두 `into_idle`을 통해 `IdleState`로 탈수되어 `hio::idle::IdleTcpSet`에 주차됩니다. `from_idle`은 후속 읽기를 복원하며, 버퍼에 바이트가 남아 있으면 `WouldBlock`을 반환합니다. 최초 평문 읽기는 `recv_managed()`를 거칩니다.
- `CancelHub`는 `pid % core_cnt`로 `CancelReq`를 세션 코어로 라우팅합니다. `CancelRegistry`는 16바이트 HMAC만 저장하며, `derive_cancel_secret`은 `pid`, 연결 세대, 프로토콜 버전에서 무상태로 키를 파생합니다.
- `Shutdown`은 `watch_shutdown_with` 및 `hio::chan` 클로즈 브로드캐스트로 깨어납니다. `wait()`는 폴링 간격을 사용하지 않습니다.
- 클라이언트는 `connect_tcp`(Happy Eyeballs v2)와 `connect_uds`의 다이얼 로직을 통합했습니다. `PgReplClient`는 아웃바운드 로직 복제 연결을 제공합니다.

## 사용법

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// 스타트업 패킷 이후 모든 프로토콜 프레임에 대해 에코 처리합니다.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // 읽을 데이터가 없을 때 즉시 다시 써 지연 확인을 방지합니다.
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

멀티코어 런타임의 경우 `#[hio::main(core_cnt = 2, mode = "each")]`를 사용하세요. 각 코어는 동일한 바인딩 로직을 실행하여 주소를 공유합니다. 전체 예제는 `examples/echo.rs`를 참조하세요.

## API

### 리스닝

- `Listener::bind_tcp`: `bind_reused`를 통해 TCP를 바인딩합니다. 여러 코어가 동일한 주소를 바인딩할 수 있습니다.
- `Listener::bind_uds`: Unix 도메인 소켓을 바인딩합니다. `uds_path(port)`는 PostgreSQL 기본 경로를 생성합니다.
- `Listener::accept`: 연결을 수락하고 필요 시 `SSLRequest`/TLS 협상까지 완료한 뒤 `Incoming::Conn` 또는 `Incoming::Cancel`을 반환합니다.
- `Listener::serve`: 각 세션을 순차 처리합니다. 동시 세션은 모두 `anydb_net::CoreServer`에 일괄 분배됩니다.
- `NetCfg`: 프레임 채널, TLS, `TlsMode`, 취소 라우팅, 시작 타임아웃 및 `TCP_NODELAY`(기본 활성화)를 구성합니다. `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout`은 각각 `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`에 해당하며 기본값은 모두 비활성입니다. 백엔드가 특정 옵션을 지원하지 않으면 디버그 로그만 기록하고 연결 수락을 중단하지 않습니다. `effective_tls_mode`는 실제로 적용된 정책을 보고합니다.
- 리스너는 `SO_RCVBUF`/`SO_SNDBUF`를 설정하지 않으며, 수신 및 전송 버퍼는 커널 자동 조정으로 위임됩니다.

### 세션

- `Conn::read_startup`: 시작 패킷을 읽습니다.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: 타입별 프레임 I/O.
- `PgStream::buffered_in`: 버퍼링되었지만 아직 처리되지 않은 요청 바이트 수.
- `PgStream::pending_out`: 플러시 대기 중인 응답 바이트 수.
- `Conn::into_idle` / `Conn::from_idle`: 유휴 연결 상태를 추출 및 복원합니다. 송신 또는 수신 버퍼에 잔여 데이터가 있을 경우 `PgStream::into_idle`은 `Error::IdleWouldBlock`을 반환합니다.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: 평문, 혼합, 강제 TLS. `Require`는 평문 시작을 거부하고 `28000`으로 매핑합니다.
- `TlsSource::pem` / `der`: 인증서 소스, PEM 파일 또는 런타임에 생성된 DER를 지원합니다.
- `TlsAcceptorSlot::new` / `with_pool`: 이 코어를 위한 TLS 수신기를 생성하고 버퍼 풀을 공유합니다.
- `TlsAcceptorSlot::reload` / `install`: 인증서를 다시 로드하거나 교체합니다.
- `TlsAcceptorSlot::arm_reload`: SIGHUP 수신 시 자동으로 핫스왑합니다.

### 취소 및 종료

- `CancelReq`: 고정 크기 POD로, pid, 키 길이, 256바이트 키 버퍼를 포함합니다. `new`는 4~256바이트를 검증하고 `secret_slice`는 유효한 접두사를 반환합니다.
- `CancelHub::new`: 각 코어에 잠금 없는 수신함을 생성합니다.
- `CancelHub::pid_for` / `owner_of` / `route`: pid 기준으로 전체 `CancelReq`를 할당하고, 소유 코어를 조회하며, 라우팅합니다. `route_u32`는 키가 없는 기존 호출과 호환됩니다.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: 현재 코어에서 세션을 등록하며 상수 시간 검증을 사용합니다. 항목은 16바이트 MAC만 저장합니다. `register_u32`는 기존 호출과 호환됩니다.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch`, 프로토콜 버전으로부터 상태 없이 `CancelKey`를 파생합니다. 유휴 세션은 키를 저장할 필요가 없습니다.
- `is_ktls_close_notify`: kTLS 레코드 경계에서 `EIO`를 감지합니다.
- `serve_cancel`: 세션이 속한 코어에서 취소 요청을 처리합니다. 검증 실패 시 `AbortToken`이 트리거되지 않습니다.
- `Shutdown`: 공유된 SIGINT/SIGTERM 래치와 종료 브로드캐스트를 복제합니다. `wait`는 이벤트 기반 방식으로 블로킹하고, `trigger`는 수동으로 트리거합니다.

### 클라이언트

- `connect_tcp`: Happy Eyeballs v2를 적용하여 먼저 호스트 이름을 해석해 듀얼 스택을 지원한 후, 교차 방식으로 연결을 수립합니다.
- `connect_uds`: 로컬 소켓에 연결합니다.
- `dial`: `Endpoint`를 기반으로 균일하게 선택합니다.
- `ReplCfg`, `PgReplClient`: `replication=database`로 시작하며 SCRAM-SHA-256 인증을 사용하고, 사용자 공간 TLS(키 추출 제외)를 선택적으로 사용할 수 있습니다. `start_replication`은 `START_REPLICATION`을 보내고 `CopyBothResponse`까지 소비한 뒤, `XLogData`, `PrimaryKeepalive`, `StandbyStatusUpdate`를 교환합니다. `stream_mut`를 통해 다른 복제 명령이 동일한 프레임 채널을 재사용할 수 있습니다.

## 설계 하이라이트

읽기 버퍼는 `BufPool`에서 임대합니다. 첫 블록은 4 KiB로 고정되며, 프레임이 한두 번의 읽기 내에 도착하면 프레임별 복사 없이 바로 사용합니다. 64 KiB 풀 한도를 초과하는 프레임은 힙 버퍼로 전환되며, 용량은 현재 크기의 두 배로 증가하여 읽기의 상각 복잡도는 O(n)입니다. 완전히 소비된 후 4개 읽기 블록을 초과하는 버퍼는 해제됩니다. 쓰기 버퍼는 플러시 직후 반환되며, 유휴 연결은 사용자 공간 버퍼를 전혀 유지하지 않습니다.

쓰기는 프레임 단위로 배치 처리합니다. 배치 크기가 첫 번째 세그먼트 용량을 초과하면 첫 번째 세그먼트를 더 큰 버퍼로 통째로 복사하는 대신 두 번째 세그먼트를 할당합니다. 플러시 작업은 `hio_buf::IoPair`를 통해 두 세그먼트를 하나의 `writev`에 함께 전달하므로, 파이프라인 방식 응답은 일반적으로 단일 시스템 호출만 필요합니다.

TLS 구성은 rustls에 의해 `Arc`로 보유됩니다. 이 crate에서 유일한 공유 경계입니다. 연결이 수립된 후 각 코어는 `Rc<TlsAcceptor>`와 `Rc<BufPool>`만 유지합니다.

취소 요청은 임의의 코어에 도달할 수 있습니다. `CancelHub`는 pid만으로 수신함을 선택하며 어떠한 잠금도 도입하지 않습니다. 대상 코어는 상수 시간 비교를 통해 16바이트 MAC 또는 파생 키를 검증하고, 검증이 성공한 경우에만 해당 코어의 `AbortSource`가 세션에 알림을 보냅니다.

직접 TLS는 `MSG_PEEK`를 사용하여 수신 큐를 소모하지 않고 단일 바이트를 탐지합니다. 핸드셰이크, 인증 및 복제 프레임은 모두 동일한 `PgStream`과 코어별 버퍼 풀을 재사용합니다.
