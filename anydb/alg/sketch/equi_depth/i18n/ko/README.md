# 등심도 히스토그램

`equi_depth`는 수치 샘플을 정렬된 버킷으로 압축하여 단일 지점 밀도, 구간 비율 및 병합된 파티션 통계를 추정하는 데 사용합니다. 각 버킷은 상한과 개수를 기록하며, 히스토그램은 별도로 최솟값을 저장합니다.

## 병합된 파티션

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## 선택할 인터페이스

- `build`는 정렬되지 않은 샘플을 받아 유한하지 않은 값을 제거한 후 제자리에서 정렬합니다. `from_sorted`는 이미 오름차순으로 정렬된 유한 샘플을 사용합니다. 상한이 동일한 경우 병합되므로 실제 버킷 수는 최대 한도보다 적을 수 있습니다.
- `merge`는 두 개의 커서를 사용하여 상한에 따라 차례로 진행합니다. 버킷 내에서는 균등 분포를 가정하여 누적 개수를 추정한 후 인접한 값의 차이를 계산합니다. 병합 소요 시간은 입력 버킷 수에 따라 선형적으로 증가하며, 결과 공간만 할당합니다. 총 개수는 변하지 않지만, 버킷을 다시 나누면 정밀도가 손실될 수 있으며 병합 순서에 따라 분포가 달라질 수 있습니다.
- `selectivity_eq`는 이분 탐색으로 값이 속한 버킷을 찾습니다. 단일 지점 버킷은 해당 지점과만 일치하며, 범위를 벗어나면 가장자리 버킷의 밀도를 따릅니다. `selectivity_range`는 닫힌 구간의 커버리지 비율을 추정하며, 누락된 쪽은 경계가 없음을 나타냅니다.
- `lower()`와 `bucket_li()`를 사용하여 최솟값과 버킷을 읽어옵니다. 빈 히스토그램은 `Histogram::default()`로 생성합니다. 비어 있지 않은 히스토그램을 복원할 때 `restore`는 상한이 증가하는지, 개수가 양수인지, 총량이 오버플로우되지 않는지 확인합니다.
