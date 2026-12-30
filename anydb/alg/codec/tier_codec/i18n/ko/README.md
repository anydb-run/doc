# tier_codec

단일 코어 스토리지 엔진을 위한 계층별 압축/복호화 라이브러리입니다. 입력 특성과 스토리지 계층에 따라 원본 그대로 저장, LZ4 또는 Zstd 압축을 선택합니다.

## 핵심 기능

- `LocalTierCodec`은 생성된 스레드에서만 사용할 수 있습니다. `with_local_tier_codec`은 처음 빌릴 때 힙에 정렬된 코덱을 생성하고, 동일한 스레드에서 이후에 재사용하며, 스레드가 종료될 때 해제합니다. 중첩된 빌림은 `CodecBusy`를 반환합니다. 원시 프레임 복호화 시에는 코덱 초기화가 필요하지 않습니다.
- 매직 넘버 및 고엔트로피 퀵 스크리닝: JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD 등 이미 압축된 매직 넘버를 자동 식별하여 직접 바이패스하고, 대용량 입력에 대해서는 FearlessSIMD로 통계적 분포를 샘플링하며, inherited_high_entropy를 투명 전달하여 중복 탐지를 방지합니다.
- 이득 및 안전 가드레일: 압축률이 약 3.125%에 미달하거나 입력이 지나치게 작을 경우 자동으로 Raw로 회귀하며, 압축 해제 상한값과 디코딩 윈도우를 엄격히 검증하여 압축 해제 폭탄을 방지합니다.

## 사용 예시

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
