# icode

Rust 및 JavaScript를 위한 열 기반 바이너리 직렬화 라이브러리입니다.

Rust 측에서는 `serde`에 의존하지 않고 `icode::Encode` 및 `icode::Decode`를 통해 인코딩/디코딩을 파생 구현합니다. JavaScript 측에서는 [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode)가 인코딩/디코딩 및 정적 코드 생성을 제공하며, Rust 측과 라인 형식 호환이 가능합니다.

결과물은 결정론적 리틀 엔디언 형식을 사용하므로, 아키텍처 및 바이트 순서가 다른 기기에서도 동일한 바이트 스트림을 생성합니다.

동일한 프레임 형식에서 구조체 말단에 기본값이 지정된 필드를 추가하면, 기존 구조체와 새 구조체가 상호 읽기 가능하게 됩니다. Rust는 입력 내 문자열을 `&str`으로 차용할 수 있습니다.

기존 프레임 형식에서 업그레이드할 때는, 먼저 기존 디코더로 기존 데이터를 읽고 새 인코더로 다시 인코딩합니다. Rust와 JavaScript 양쪽을 동시에 업데이트하세요. 구·신 형식이 혼재하는 경우 외부 버전 식별자로 디코더를 선택해야 하며, 말단 바이트만으로 형식을 판단해서는 안 됩니다.

## 성능 평가

${ ./bench.md }

## 사용법

### Rust

전체 실행 가능 코드는 [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs)를 참조하세요.

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// Default를 구현하지 않은 타입은 디코딩 시 누락된 경우 `#[icode(default = ...)]`를 통해 초기화합니다.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// 기존 필드 순서와 타입을 변경하지 않고 구조체 끝에 새로운 필드만 추가합니다.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// 컨테이너 수준의 `#[icode(default)]`는 별도로 지정되지 않은 필드에 대해 기본적으로 Default::default()를 사용합니다.
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. 구조체 및 열거형 기본 인코딩/디코딩, `icode::Encode` 및 `icode::Decode` 파생
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. Buffer 재사용을 통해 호출 간 힙 할당 감소
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. 제로 카피 빌로우 디코딩 `&'a str` 필드
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. 구조체 끝 필드 진화에 대한 양방향 호환(중첩 구조체 포함)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

인터페이스 및 파생 특성 설명:

- `encode` / `decode`: 단일 직렬화 및 역직렬화 진입점.
- `Buffer`: 내부 열 버퍼 및 인코더 상태를 여러 호출에 걸쳐 재사용하여 반복적인 메모리 할당을 방지합니다.
- `Encode` / `Decode<'a>` / `DecodeOwned`: 파생 매크로로 생성된
- `#[derive(icode::Encode, icode::Decode)]`: 이름이 있는 구조체, 튜플 구조체, 단위 구조체 및 열거형을 지원하며, 빌로우 수명 매개변수를 지원합니다.

### JavaScript

JavaScript 측에서 [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode)를 통해 인코딩/디코딩을 제공하며, 전체 예제는 [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js)를 참조하세요.

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. 조합자를 직접 사용하여 컬럼 기반 인코딩/디코딩 수행
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. 구조체 말단 필드 진화에 대한 양방향 호환성
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. 희소 배열 열거형(빈 공간은 페이로드 없는 변형을 나타냄)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. 수치 기반 설명으로 필요 시 가져오는 JS 인코딩/디코딩 모듈 생성
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

JavaScript 모듈 설명:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: 인코딩과 디코딩을 독립 조합자로 분리하며, 구조체·튜플·열거형 페이로드는 모두 위치 배열로 매핑되고, 번들러와 함께 필요 시 트리 셰이킹 최적화를 수행합니다.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: 수치 타입 설명으로 정적 JS 인코딩/디코딩 모듈을 생성하며, 명령줄 `icode2js`로 일괄 출력합니다.
- 전체 타입 목록, 오류 코드 및 코드 생성 설명은 [icode.js 문서](https://atomgit.com/i18n-site/rs/tree/main/icode.js)를 참조하세요.

## 구조 진화 및 호환성

구조체는 위치 기준으로 필드를 매칭합니다. 이미 인코딩된 필드의 순서, 타입, 인코딩 방식을 유지하고 말단에 기본값이 지정된 필드를 추가하면 버전 간 읽기가 가능합니다. 이 규칙은 중첩 구조체 및 컬렉션 내 구조체에도 동일하게 적용됩니다.

- 새 구조체가 기존 데이터를 읽을 때는, 누락된 말단 열에 기본값만 채웁니다. 이미 선언된 열이 잘린 경우 오류를 반환합니다.
- 기존 구조체가 새 데이터를 읽으면 알려지지 않은 말단 열을 건너뛰고, 다시 인코딩 시 해당 열이 폐기됩니다. 확장 필드를 유지해야 할 경우 전체 구조를 이해하는 프로그램이 다시 작성하도록 해야 합니다.
- 동일 타입 필드의 순서 변경은 의미를 묵시적으로 바꿀 수 있습니다. 일반 튜플과 열거형 페이로드는 독립된 구조체 경계가 없으므로, 확장 시 구조체로 감싸 사용해야 합니다. 다중 변체 열거형에서 말단에 구조체를 포함하는 변체를 추가하고 새 변체의 카운트가 0인 경우, 구·신 버전 간 양방향 읽기가 가능합니다. 단일 변체 열거형을 다중 변체 열거형으로 확장하면 라벨 열 레이아웃이 변경되므로 이 규칙에 해당하지 않습니다.
- 컬렉션 키의 고유성을 유지하세요. 읽기 후 서로 다른 키가 동일한 값으로 병합되면 `BTreeMap`과 `BTreeSet`은 `Error::DuplicateKey`를 반환합니다.

설정 속성 설명:

- `#[icode(default)]`(필드): 구조체 말단에서 추가된 필드를 표시하며, 누락 시 `Default::default()`를 호출합니다. 이 속성 이후의 스킵되지 않은 필드도 `default` 또는 `skip`으로 표시해야 합니다.
- `#[icode(default)]`(구조체): 현재 구조체에서 개별 설정되지 않았고 스킵되지 않은 필드에 대해 `Default::default()`를 일괄 활성화합니다. 필드 타입은 `Default`를 구현해야 합니다.
- `#[icode(default = 표현식)]`: 누락된 필드에 대해 초기화 표현식을 지정하며, `Default`를 구현하지 않은 타입이나 영이 아닌 기본값이 필요한 상황에 적용됩니다. 표현식 내의 `Self`는 원본 구조체 또는 열거형을 가리키고, `return`은 해당 필드의 초기 값만 반환합니다.
- `#[icode(skip)]`: 해당 필드의 인코딩/디코딩을 무시하며, 디코딩 시 `Default::default()`로 채우거나 `#[icode(skip, default = 표현식)]`과 결합하여 초기값을 지정합니다.
- `#[icode(crate = 경로)]`: 래핑 crate를 통해 `icode`를 재수출할 때 매크로 확장 경로를 지정합니다.

중첩 필드가 전체적으로 누락된 경우, 외부 필드의 초기화 규칙에 따라 대상을 생성합니다. 예시의 `EndpointV2`를 예로 들면, 기존 구버전 엔드포인트를 읽을 때 `port`가 빠지면 `8080`을 얻습니다. 엔드포인트 전체가 누락되어 있고 외부에서 `#[icode(default)]`를 사용하는 경우, 파생된 `EndpointV2::default()`가 포트를 `0`으로 설정합니다.

## 프레임 형식

각 루트 값은 한 프레임으로 인코딩되며, 열 데이터, 전위 순차 정렬된 구조체 메타데이터, 바이트 역순으로 작성된 메타데이터 총 길이가 순서대로 저장됩니다. 메타데이터 정수와 패킹된 열의 예외 카운트 모두 최단 무부호 LEB128을 사용합니다.

구조체 노드가 없을 경우에도 프레임 끝에 `0`을 하나 기록합니다. 예를 들어 `()`는 `[0]`로, `7u8`은 `[7, 0]`으로 인코딩됩니다. 새로 추가된 열거형 변형이 구조체를 처음 도입하더라도, 해당 프레임에서 이를 사용하지 않는 한 기존 변형의 프레임 레이아웃은 그대로 유지됩니다.

구조체 열 그룹은 요소 카운트가 0보다 클 때만 노드를 발행하며, 빈 집합, `Option::None`, 카운트 0인 열거형 변형은 페이로드를 생성하지도 노드를 작성하지도 않습니다. 노드는 먼저 컴팩트 헤더 `(필드 수 << 2) | (페이로드 있음 << 1) | 자식 있음`을 작성한 다음, 해당 플래그가 1일 때만 0이 아닌 페이로드 바이트 수와 0이 아닌 자식 메타

쓰기 필드 수를 `w`, 읽기 필드 수를 `r`, 필수 접두어 길이를 `p`라고 합시다.

- `w < p`인 경우 디코딩을 거부합니다.
- 그렇지 않으면 앞의 `min(w, r)`개 열을 읽습니다. 각 중첩 노드는 이 규칙을 독립적으로 적용합니다.
- `w <= r`인 경우, 해당 노드 내의 페이로드와 자손 메타데이터가 정확히 소진되어야 하며, 나머지 `r - w`개 필드는 기본값을 사용합니다.
- `w > r`인 경우, 노드 경계에 따라 미지의 끝부분을 건너뛰고, 미지 열의 내부 내용은 파싱하지 않습니다.

이 규칙은 트리의 높이를 기준으로 검증할 수 있습니다. 리프 노드는 필드 수에 의해 공통 접두어가 결정되며, 열이 0바이트를 차지하더라도 존재 여부를 판정할 수 있습니다. 부모 노드가 자식 노드 헤더를 읽은 후, 두 길이에 따라 서브트리를 잘라내고 그 슬라이스 내에서 재귀적으로 디코딩합니다. 따라서 자식 노드가 마지막 열을 얼마나 보완하거나 건너뛰더라도, 부모 노드는 서브트리 끝에서 다음 형제 열을 읽습니다. 각 방문된 노드는 한 번만 읽으며, 미지 서브트리를 건너뛰는 데 걸리는 시간은 서브트리 크기와 무관합니다.

이 보증은 입력 프레임이 유효하고, 양측이 공통 접두어를 합의할 것을 요구합니다. 프레임에는 필드 이름과 타입이 포함되지 않으므로, 동일한 폭의 필드 순서 교환을 자동으로 식별할 수 없으며, 미지 마지막 열의 내부 의미를 검증할 수도 없습니다.

## 열 검증

- 비트 패킹 열의 각 증분은 `base + delta <= 255`를 만족해야 하며, 마지막 바이트의 사용되지 않은 상위 비트는 0이어야 합니다. 디코더는 먼저 비트 폭으로 열 전체가 오버플로되지 않음을 증명할 수 있고, 그렇지 않으면 항목별로 검사합니다.
- `PFOR`는 링 윈도우를 사용합니다. `d = (value - base) mod 256`로 정합니다. `d < 15`인 경우, 반바이트에는 `d`를 직접 기록합니다. 나머지 값에는 마커 `15`를 기록하고, 원본 바이트를 마커 순서대로 이스케이프 테이블에 저장합니다. 마커와 테이블 항목은 일대일로 대응해야 합니다.
- 길이 열은 `255` 마커로 보조 열에 저장된 길이를 표시합니다. 먼저 각 보조 값이 `255` 이상인지 확인한 후, 총 길이 상한을 확인합니다.
- 문자열 사전은 먼저 각 항목의 UTF-8 인코딩을 검증하고, 중복을 확인합니다. 해시가 동일한 후보 항목은 바이트 단위로 비교합니다. 새 번호는 `0`부터 첫 등장 순서대로 증가하며, 이미 확인된 번호는 반복 사용할 수 있습니다. 디코딩 시 각 행에서 먼저 번호를 확인하고, 해당 행의 바이트 수를 누적하여 상한을 확인한 후, 모든 항목이 사용되었는지 확인합니다.
- 인코더는 샘플링에 따라 압축 방식을 선택할 수 있습니다. 디코더는 완전한 데이터 또는 증명 가능한 경계에만 기반하여 유효성을 판단합니다.

## 디코딩 상한

`decode`와 `Buffer::decode`는 기본적으로 열 단위로 전개된 길이를 제한하며, 기본값은 `DEFAULT_LIMIT`(`2^24`)입니다. 집합은 동일 열의 모든 행에 걸친 요소 총수로, 고정 길이 배열은 전개 후 요소 수로, 문자열은 전개 후 UTF-8 바이트 총수로 계산합니다. 압축률은 한도에 영향을 주지 않습니다.

`decode_with_limit(raw, max_len)`와 `Buffer::decode_with_limit(raw, max_len)`는 이번 호출에 대해서만 조정합니다. 64비트 플랫폼에서는 `0..=2^30-1`을 지정할 수 있고, 32비트 플랫폼의 최대치는 `2^27-1`입니다. 범위를 초과하면 `Error::Len`이 반환됩니다. 인코딩 시에는 기본 디코딩 한도가 적용되지 않습니다. 대량 데이터 처리 시 읽기 측에서 충분한 한도를 설정하거나 분할 인코딩해야 합니다. 한도는 프레임 내에서 실제로 디코딩되는 열만 제약합니다. 누락 필드의 기본값은 로컬 코드에서 생성되며, 호출 측에서 해당 오버헤드와 결과의 총 메모리 사용량을 별도로 제어해야 합니다.

## 핵심 설계

- 결정적 리틀 엔디안: 모든 정수와 부동소수점은 고정된 리틀 엔디안 및 비트 폭 레이아웃으로 인코딩되며, 생성된 바이트 스트림은 플랫폼 바이트 순서 및 포인터 폭과 무관합니다.
- 컬럼 기반 저장 및 바이트 평면 분할: 동명 필드는 연속적으로 모여 저장되고, 정수(프레임 기준값 감산 후)와 부동소수점은 유효 바이트 평면으로 분할되어 `zlib` 및 `zstd`에 대한 지역적 상관성이 향상됩니다.
- 적응형 컬럼 인코딩: 바이트 평면은 값 분포에 따라 상수, 비트 폭 패킹, `PFOR` 예외 패치 또는 원본 채널을 선택하며, 문자열 컬럼은 기수에 따라 상수, 구간별 사전 및 원본 슬라이스 채널로 전환합니다.
- 벡터 프리미티브 격리: 아키텍처 관련 벡터 구현은 내부 통합 코어 trait로 수렴되며, 리틀 엔디안 아키텍처는 SIMD 경로로 분배되고, 나머지 아키텍처 및 잔여 길이는 스칼라 구현으로 대체됩니다.
- 디코딩 완결성 검증: 결정적 규칙에 따라 프레임 트레일러, 정준 LEB128, 노드 비영 플래그 쌍사상, 열 경계, 압축 열 꼬리부의 미사용 패딩 제로 비트, enum 판별값 및 UTF-8 유효성을 검증합니다.

## 성능 평가 상세

${ ./bench/detail.md }
