# anydb_frame

적응형 압축 프레임은 레코드, 페이지, 스필 파일에 CRC32 무결성 검사를 포함하는 LZ4 인코딩을 제공합니다.

짧은 페이로드와 압축 불가능한 페이로드는 원본 그대로 저장하고, 압축이 실제로 이득이 있을 때만 프레임을 추가합니다. 프레임 헤더에는 원본 길이와 IEEE CRC-32를 기록하며, 언패킹 시 매직 넘버, 버전, 길이, 체크섬을 일괄 검증하여 절단과 손상을 발견할 수 있습니다. 압축 해제 결과의 기본 상한은 64 MiB입니다.

## 사용법

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("패킹");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("언패킹") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("압축 가능한 페이로드에는 프레임이 추가됩니다"),
}
```

빈번한 호출 시 동일한 버퍼를 재사용할 수 있습니다:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("패킹");
```

## 인터페이스

- `Frame::pack_adaptive`: 짧은 페이로드와 압축 불가능한 페이로드는 원본 그대로 반환합니다. 프레임 매직 넘버로 시작하는 원본 페이로드는 항상 프레임이 추가되어 두 형식을 구분할 수 있도록 보장합니다.
- `Frame::pack_adaptive_into`: 호출자 버퍼에 기록하고 별도의 `scratch`로 압축 버퍼를 재사용합니다. 동일한 크기를 반복 압축할 때 다시 0으로 초기화하지 않습니다.
- `Frame::unpack`: 프레임이 추가되지 않은 입력은 그대로 빌려오고, 프레임이 추가된 입력은 압축 해제 후 소유 바이트를 반환합니다.
