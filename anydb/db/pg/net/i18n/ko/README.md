# anydb_pg_net

anydb의 네트워크 액세스 계층: 각 hio 워커 코어는 TCP와 Unix 도메인 소켓에서 독립적으로 리스닝하며, PostgreSQL 시작 협상과 TLS 업그레이드를 완료하고, 재사용 가능한 프레임 스트림, 코어 간 취소 라우팅, 그리고 정상 종료를 제공합니다.

[hio](https://atomgit.com/net3/hio) 기반의 단일 코어 런타임. 핫 패스는 스레드 간 상태를 공유하지 않습니다. 종료를 시그널 감시와 제로 버퍼 닫기 브로드캐스트로 제어하며, 주기적인 폴링은 없습니다.

## 기능

- 각 코어는 `bind_reused`를 통해 동일한 TCP 주소에서 리스닝하며, 커널이 연결을 코어별 큐로 분배합니다. 동일한 인터페이스는 `/tmp/.s.PGSQL.<port>` 형태의 로컬 소켓도 지원합니다.
- 시작 패킷은 메이저 버전 3의 모든 마이너 버전을 허용합니다. 3.2를 초과하는 마이너 버전은 폴백을 위해 서버로 전달되며, 서버는 `NegotiateProtocolVersion`을 보냅니다. 전송 계층은 초기에 거부하지 않습니다.
- `SSLRequest`는 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)로 인플레이스 업그레이드됩니다. 연결은 코어별 `NetCore::shared_pool()` 버퍼 풀을 공유합니다.
- 첫 바이트가 `0x16`인 경우, 직접 TLS(`sslnegotiation=direct`)가 적용됩니다. 먼저 피킹하여 바이트가 커널 수신 큐에 유지되도록 하며, TLS 계층은 접두사 결합이나 `SSLRequest` 대기 없이 ClientHello를 직접 읽습니다.
- `hio`의 `tls` 기능이 활성화되면 트래픽은 kTLS를 거칩니다. 핸드셰이크 완료 시 트래픽 키가 커널로 전달되고 사용자 공간 TLS 상태는 0으로 초기화되며, 커널이 레코드 경계(피어 `close_notify`)에서 보고하는 `-EIO`는 깨끗한 EOF로 정규화됩니다.
- `NetCfg::tls_mode`에는 `Disabled`, `Allow`, `Require`가 있습니다. 인증서가 구성되지 않으면 `Allow`는 `Disabled`로 하향 조정되어 인증서 없는 시작이 가능하며, `Require`는 평문 `StartupMessage`에 대해 SQLSTATE `28000`을 반환합니다.
- TLS 인증서는 `TlsAcceptorSlot`을 통해 코어별로 핫 스왑됩니다. SIGHUP가 트리거되면 파일을 재읽지만, 진행 중인 핸드셰이크는 기존 인증서로 계속됩니다.
- `PgStream`은 첫 번째 읽기 시에만 버퍼 풀에서 4 KiB 블록을 빌립니다. 일반 프레임은 복사되지 않습니다. 유휴 상태에서는 읽기/쓰기 버퍼를 보유하지 않으며, 유휴 대기 시 `AsyncReadable::readable()`만 감싸고, 타임아웃은 진행 중인 `io.read`를 취소하지 않습니다.
- 평문 및 kTLS 연결 모두 `into_idle`을 통해 `IdleState`로 비활성화되어 `hio::idle::IdleTcpSet`에 보관됩니다. `from_idle`은 후속 읽기를 재개하며, 버퍼링된 바이트가 남아 있으면 `WouldBlock`을 반환합니다. 첫 번째 평문 읽기는 `recv_managed()`를 거칩니다.
- `CancelHub`가 `pid % core_cnt`를 통해 `CancelReq`를 세션의 코어로 라우팅합니다. `CancelRegistry`는 16바이트 키 기반 MAC만 저장하며, `derive_cancel_secret`은 `pid`, 연결 세대, 프로토콜 버전에서 무상태로 키를 유도합니다.
- `Shutdown`은 `watch_shutdown_with` 및 `hio::chan` 클로즈 브로드캐스트로 깨워지며, `wait()`는 폴링 간격을 사용하지 않습니다.
- 클라이언트는 `connect_tcp`(Happy Eyeballs v2)와 `connect_uds` 다이얼링을 통합하며, `PgReplClient`는 outbound 논리적 복제 연결을 제공합니다.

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
    // 읽기 대기 중인 요청이 없을 경우 즉시 응답하여 지연된 ACK를 방지합니다.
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

멀티코어 런타임의 경우 `#[hio::main(core_cnt = 2, mode = "each")]`를 사용하세요. 각 코어는 동일한 바인드 로직을 실행하여 주소를 공유합니다. 전체 예제는 `examples/echo.rs`를 참조하세요.

## API

### 리스닝

- `Listener::bind_tcp`: `bind_reused`를 통해 TCP를 바인딩합니다. 여러 코어가 동일한 주소를 바인딩할 수 있습니다.
- `Listener::bind_uds`: Unix 도메인 소켓을 바인딩합니다. `uds_path(port)`는 PostgreSQL 기본 경로를 반환합니다.
- `Listener::accept`: 연결을 수락하고 필요 시 `SSLRequest`/TLS 협상까지 완료한 뒤 `Incoming::Conn` 또는 `Incoming::Cancel`을 반환합니다.
- `Listener::serve`: 각 세션을 인라인으로 처리하며, 동시 세션은 `anydb_net::CoreServer`에 일괄 배정됩니다.
- `NetCfg`: 프레임 채널, TLS, `TlsMode`, 캔슬 라우팅, 스타트업 타임아웃, `TCP_NODELAY`(기본 활성화)를 설정합니다. `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout`은 각각 `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`으로 매핑되며, 모두 기본적으로 비활성화됩니다. 백엔드가 특정 옵션을 지원하지 않으면 디버그 로그를 기록하고 수락을 중단하지 않습니다. `effective_tls_mode`는 실제 적용 정책을 보고합니다.
- 리스너는 `SO_RCVBUF`/`SO_SNDBUF`를 설정하지 않으며, 수신 및 전송 버퍼는 커널의 자동 튜닝에 맡겨집니다.

### 세션

- `Conn::read_startup`: 시작 패킷을 읽습니다.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: 타입별 프레임 I/O.
- `PgStream::buffered_in`: 버퍼링되었지만 아직 소비되지 않은 요청 바이트 수.
- `PgStream::pending_out`: 플러시를 대기 중인 응답 바이트 수.
- `Conn::into_idle` / `Conn::from_idle`: 비활성 연결을 탈水和 복원합니다. `PgStream::into_idle`는 전송 또는 수신 버퍼가 남아 있을 경우 `Error::IdleWouldBlock`을 반환합니다.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: 평문, 혼합, 강제 TLS. `Require`는 평문 시작을 거부하고 `28000`에 매핑됩니다.
- `TlsSource::pem` / `der`: 인증서 소스, PEM 파일 또는 런타임에 생성된 DER를 지원합니다.
- `TlsAcceptorSlot::new` / `with_pool`: 이 코어용 어셉터를 생성하며 버퍼 풀을 공유합니다.
- `TlsAcceptorSlot::reload` / `install`: 인증서를 재로드하거나 교체합니다.
- `TlsAcceptorSlot::arm_reload`: SIGHUP 시 자동 핫 스왑.

### 취소 및 종료

- `CancelReq`: pid, 키 길이, 256바이트 키 버퍼를 포함하는 고정 크기 POD. `new`는 4~256바이트를 검증하고, `secret_slice`는 유효 접두사를 반환합니다.
- `CancelHub::new`: 각 코어당 락프리 수신함을 생성합니다.
- `CancelHub::pid_for` / `owner_of` / `route`: pid 기준으로 완전한 `CancelReq`를 할당, 위치 확인 및 라우팅합니다. `route_u32`는 이전 제로 키 호출과 호환됩니다.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: 상수 시간 검증을 통해 이 코어에 세션을 등록합니다. 항목은 16바이트 MAC만 저장합니다. `register_u32`는 이전 호출과 호환됩니다.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch`, 프로토콜 버전으로부터 상태 없이 `CancelKey`를 파생합니다. 비활성 세션은 키를 저장할 필요가 없습니다.
- `is_ktls_close_notify`: kTLS 레코드 경계에서 `EIO`를 감지합니다.
- `serve_cancel`: 세션이 위치한 코어에서 취소 요청을 처리합니다. 검증 실패는 `AbortToken`을 트리거하지 않습니다.
- `Shutdown`: 공유 SIGINT/SIGTERM 래치와 종료 브로드캐스트를 복제합니다. `wait`는 이벤트 기반 블로킹을 수행하고, `trigger`는 수동으로 시작합니다.

### 클라이언트

- `connect_tcp`: Happy Eyeballs v2를 사용하여 호스트네임을 이중 스택에 맞춰 먼저 해결한 뒤 연결을 교차 처리합니다.
- `connect_uds`: 로컬 소켓에 연결합니다.
- `dial`: `Endpoint`에 따라 균일하게 선택합니다.
- `ReplCfg`, `PgReplClient`: `replication=database`로 시작하며, SCRAM-SHA-256 인증을 사용하고, 선택적으로 사용자 공간 TLS(키 추출 없음)를 지원합니다. `start_replication`은 `START_REPLICATION`을 전송하고 최대 `CopyBothResponse`까지 소비한 후, `XLogData`, `PrimaryKeepalive`, `StandbyStatusUpdate`를 교환합니다. `stream_mut`를 사용하면 다른 복제 명령이 동일한 프레임 채널을 재사용할 수 있습니다.

## 설계 주요 특징

읽기 버퍼는 `BufPool`에서 임대됩니다. 첫 번째 블록은 4KiB로 고정되며, 한두 번의 읽기 내에 프레임이 도착하면 프레임별 복사 없이 바로 빌려 사용합니다. 64KiB 풀 한도를 초과하는 프레임은 힙 버퍼로 대체되며, 용량은 현재 크기를 기준으로 두 배로 증가하고 읽기 작업은 상각 O(n) 시간을 가집니다. 전체 소비 후 4개 읽기 블록을 초과하는 버퍼는 해제됩니다. 쓰기 버퍼는 플러시 직후 반환되며, 유휴 연결은 사용자 공간 버퍼를 보유하지 않습니다.

쓰기는 프레임별로 배치됩니다. 배치 크기가 첫 번째 세그먼트의 용량을 초과하면, 첫 번째 세그먼트 전체를 더 큰 버퍼로 복사하는 대신 두 번째 세그먼트를 엽니다. 플러시 시 `hio_buf::IoPair`를 통해 두 세그먼트를 단일 `writev`로 전달하므로, 파이프라인 응답은 일반적으로 하나의 시스템 호출로 처리됩니다.

TLS 구성은 `Arc`를 통해 rustls에 의해 관리되며, 이는 이 크레이트 내에서 유일한 공유 경계입니다. 연결이 수립된 후 각 코어는 `Rc<TlsAcceptor>`와 `Rc<BufPool>`만 보유합니다.

취소 요청은 어떤 코어에나 도착할 수 있습니다. `CancelHub`는 pid만으로 수신함을 선택하므로 락이 필요 없습니다. 대상 코어는 16바이트 MAC 또는 파생 키를 상수 시간 비교를 통해 검증하며, 검증이 완료된 후에야 해당 코어의 `AbortSource`가 세션에 알림을 보냅니다.

직접 TLS는 `MSG_PEEK`를 사용하여 수신 큐를 소비하지 않고 단일 바이트를 탐색합니다. 핸드셰이크, 인증, 복제 프레임은 모두 동일한 `PgStream`과 코어별 버퍼 풀을 재사용합니다.
