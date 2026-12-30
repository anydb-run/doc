# fsst_str

FSST 정적 심볼 테이블 알고리즘에 기반한 짧은 문자열 압축 라이브러리로, 단일 독립 압축 해제 및 표준 라이브러리 없는 환경을 지원합니다.

URL, 파일 경로, 테넌트 키, 로그 필드 등 중복도가 높은 짧은 텍스트에 적합합니다.

[fearless_simd](https://crates.io/crates/fearless_simd)를 활용해 이스케이프 바이트를 스캔하고, 이스케이프가 없는 데이터 블록에서는 분기 없는 심볼 복사 경로를 실행합니다.

${ ./bench.md }

## 기능

- 단일 짧은 문자열 임의 압축 해제, 전체 데이터 블록 해제 불필요
- 정적 심볼 테이블 다중 반복 학습, 이득 기준으로 빈도 높은 짧은 문자열 선별
- 결정론적 컴팩트 심볼 테이블 직렬화 및 엄격한 형식 검증, 손상된 입력 시 오류 반환(크래시 미발생)
- 이스케이프 스캔에 이식 가능한 안전한 SIMD 사용, 기본적으로 런타임 명령어 세트 감지 활성화, 기본 기능 비활성화 시 표준 라이브러리 없는 환경에서도 사용 가능
- 안전하지 않은 코드 0, 추가 런타임 종속성 0

## 사용 예시

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // 샘플로부터 정적 심볼 테이블 학습
  let compressor = Compressor::train(&sample_li);
  // 심볼 테이블 직렬화 및 역직렬화 엄격한 검증
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // 출력 버퍼 재사용하여 압축 및 압축 해제 실행
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## 인터페이스 설명

### Compressor

- `train`：샘플 슬라이스를 받아 다중 반복 학습을 수행하고 압축기 구축
- `compress`：출력 버퍼를 비운 후 압축 바이트 스트림을 기록하여 반복 재사용 용이
- `compress_vec`：압축 후 새로 할당된 바이트 배열 반환
- `decompressor`：동일한 심볼 테이블을 공유하는 독립 압축 해제기 생성
- `symbol_count`：현재 심볼 테이블에 포함된 심볼 수 반환

### Decompressor

- `to_bytes`：심볼 테이블을 결정론적 바이트 시퀀스로 내보내기
- `from_bytes`：마법 번호, 버전, 길이 및 페이로드 경계 검증 후 심볼 테이블 로드
- `decompress`：출력 버퍼를 비운 후 단일 독립 압축 해제 실행
- `decompress_vec`：압축 해제 후 새로 할당된 바이트 배열 반환
- `symbol_count`：현재 심볼 테이블에 포함된 심볼 수 반환

### Error

- `InvalidFormat`：마법 번호, 버전 또는 트레일러 바이트 레이아웃이 유효하지 않음
- `Truncated`：테이블 메타데이터, 테이블 페이로드 또는 이스케이프 바이트 스트림이 잘림
- `InvalidSymbolCode`：압축 스트림이 현재 심볼 테이블 범위를 초과하는 코드를 참조함
- `InvalidTable`：직렬화된 심볼 테이블이 유효하지 않은 심볼 길이를 선언함
