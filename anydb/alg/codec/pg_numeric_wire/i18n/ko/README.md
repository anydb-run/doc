# 10진수의 바이너리 인코딩 및 디코딩

PostgreSQL의 바이너리 수치 형식과 10진수 계수 간을 변환합니다. 필드 내용만 읽고 쓰며, 길이 접두사는 호출 측에서 처리합니다. 일반적인 정수 계수는 스택에서 직접 그룹화하고, 디코딩 시 입력을 그대로 재사용합니다. 정수 범위를 초과하는 경우에만 10진수 문자열을 생성합니다.

이 패키지는 `NUMERIC`을 처리합니다. 날짜, 시간, 간격은 동일 워크스페이스의 [pg_temporal_wire](../../../pg_temporal_wire)에서 처리합니다. 데이터베이스 유형 변환 및 프로토콜 오류 매핑은 `db/pg/proto`에 유지합니다.

## 사용법

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

계수에 10의 음수 스케일 거듭제곱을 곱하면 실제 수치가 됩니다. `write_i128`은 음수가 아닌 스케일을, `write_coefficient`는 선택적 부호가 있는 10진수 정수 문자열을 받으며, 음수 스케일도 지원합니다. `Special::write`는 NaN 또는 양/음의 무한대를 기록합니다. 기록은 기존 버퍼에 추가되며, 매개변수가 유효하지 않으면 기존 내용을 유지합니다.

`Numeric::decode`는 전체 데이터를 검증하고, 정수 계수와 스케일, 정확한 소수 텍스트 또는 특수 값을 반환합니다. 표시 스케일은 최대 16383이며, 가중치는 부호 있는 short 정수, 그룹 수는 부호 없는 short 정수입니다. 불필요한 바이트, 잘못된 그룹, 표시 정밀도를 초과하는 0이 아닌 숫자는 모두 오류로 처리됩니다.
