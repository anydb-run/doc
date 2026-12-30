# blob_pack

대량의 소규모 파일 객체 저장소 및 키-값 로그를 위한 불변 패키징 볼륨 라이브러리, 순수 안전 Rust 구현으로 `no_std` 지원. [ptr_mph](https://crates.io/crates/ptr_mph)와 [eliasfano](https://crates.io/crates/eliasfano)를 조합하여 컴팩트 테일 인덱스를 구축하고, 이중 CRC32C로 단일 범위 읽기의 무결성과 오해석 제로를 보장.

수만 개의 소규모 파일을 정렬 경계 기준으로 읽기 전용 패키징 볼륨에 병합하여 저층 파일 시스템의 대량 inode 오버헤드를 제거하고, 순수 무상태의 스페이스 앰플리피케이션 리커버리 볼륨 선택 플레너를 제공.

## 기능

- 정렬 추가 작성: `PackBuilder`는 64바이트부터 64 KiB까지의 2의 거듭제곱 정렬을 지원하며, 항목별 번호·길이·CRC32C 검증 헤드를 캡슐화
- 컴팩트 테일 인덱스: [ptr_mph](https://crates.io/crates/ptr_mph)의 최소 완전 해시와 [eliasfano](https://crates.io/crates/eliasfano)의 단조 오프셋 인코딩을 재사용하고, 48바이트 `PackTrailer`의 이중 slicing-by-8 CRC32C 검증과 결합
- 단일 범위 읽기 오해석 제로: `PackIndexRef::locate`와 벡터화 배치 인터페이스 `locate_batch`가 상수 시간에 후보 범위 읽기 구간을 제시하고, `decode_needle_record`가 번호·길이·CRC32C를 엄격 검증하여 존재하지 않는 키에 대해 가양성을 반환하지 않음
- 제로카피 전체 볼륨 뷰: `PackView`가 번호 기반 읽기와 순차 검증 이터레이터를 제공
- 결정적 리커버리 플레닝: `CompactionPicker`가 생존율 오름차순, 회수 가능 바이트 내림차순, 볼륨 번호 오름차순으로 IO 예산 내에서 볼륨을 선택
- `unsafe` 제로 구현, `no_std` + `alloc` 지원

## 사용 데모

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64바이트 정렬로 소규모 객체 패키징.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // 메모리 제로카피 전체 볼륨 뷰 조회.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // 테일 블록과 인덱스 기반으로 원격 단일 범위 읽기 시뮬레이션.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // 리커버리 컴팩션 대상 패키징 볼륨을 결정적으로 선택.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## 인터페이스 설명

- `PackBuilder`: 소규모 객체를 추가하고 본문·테일 인덱스·테일 블록을 포함한 불변 바이트 시퀀스를 생성
- `PackTrailer`: 48바이트 고정 테일 블록 인코딩/디코딩, 마술 수·버전·예약 비트·정렬·CRC32C 검증
- `PackIndexRef`: 테일 블록과 테일 인덱스를 오직 빌로우하는 제로카피 뷰로 `locate`와 `span_at_phys`를 제공
- `PackView`와 `PackIter`: 완전
- `decode_needle_record`：단일 원격 범위 읽기에서 반환된 번호, 길이 및 CRC32C 검증
- `CompactionPicker`, `CompactionPolicy` 및 `PackStat`：상태 없는 리클레임 볼륨 선택 플래너
- `Error`：에러 enum 생성, 파싱 및 검증, `Display` 및 `core::error::Error` 구현
