# crc32c_simd

하드웨어 가속 Castagnoli 체크섬 라이브러리로, 스트리밍 제로-할당 증분 계산과 표준 라이브러리 없는 환경에서의 안전한 테이블 기반 폴백을 지원합니다.

## 핵심 기능

- 하드웨어 명령어 패스: aarch64에서는 3-way 병렬 CRC 명령어와 컴파일 시점 시프트 테이블 접기를 사용하고, x86_64에서는 3-way SSE4.2 명령어와 실행 시점 기능 검사를 결합하여 자동으로 분배합니다.
- 컴파일 시점 안전 폴백: 하드웨어 가속을 지원하지 않거나 std 기능이 비활성화된 대상에서는 컴파일 시점에 생성된 8-way 슬라이스 테이블 조회 구현으로 자동으로 폴백합니다.
- 제로-할당 스트리밍 인터페이스: 단일 체크섬 계산용 crc32c, 증분 추가 계산용 crc32c_append, 재사용 가능한 상태 머신 Crc32cHasher를 제공합니다.

## 사용 예시

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // 단일 계산용 표준 테스트 벡터
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // 분할 추가 계산과 스트리밍 해시기의 결과가 일치합니다
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
