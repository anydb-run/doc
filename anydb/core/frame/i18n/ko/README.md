# anydb_frame

적응형 압축 프레임으로, 레코드, 페이지 및 스파일 파일에 대해 CRC32 무결성 검사를 포함한 LZ4 인코딩을 제공합니다.

짧은 페이로드와 압축 불가능한 페이로드는 있는 그대로 저장되며, 압축을 통해 실제로 이득이 있을 때만 프레임이 추가됩니다. 프레임 헤더에는 원본 길이와 IEEE CRC-32가 기록됩니다. 언팩 시 마직 넘버, 버전, 길이 및 체크섬이 모두 검증되어 잘림이나 손상 여부를 감지합니다. 디컴프레스된 출력의 기본 최대 크기는 64 MiB입니다.

## 사용법

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

빈번하게 호출되는 경우 동일한 버퍼를 재사용하세요:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## 인터페이스

- `Frame::pack_adaptive`: 짧은 페이로드와 압축 불가능한 페이로드는 있는 그대로 반환됩니다. 프레임 마직 넘버로 시작하는 원본 페이로드는 항상 프레임화되어 두 형태를 구별할 수 있도록 보장합니다.
- `Frame::pack_adaptive_into`: 호출자의 버퍼에 쓰고 별도의 `scratch`를 통해 압축 버퍼를 재사용합니다. 동일한 크기를 반복적으로 압축할 때는 더 이상 버퍼를 0으로 초기화하지 않습니다.
- `Frame::unpack`: 프레임화되지 않은 입력은 직접 참조하여 반환하고, 프레임화된 입력은 디컴프레스하여 소유된 바이트로 반환합니다.
