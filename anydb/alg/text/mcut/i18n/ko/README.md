# mcut

제로-카피, 저메모리, 고처리량, 다국어 혼합(간체 중국어, 번체 중국어, 일본어, 타이어 등) 분사 사전 라이브러리로, 전체 텍스트 검색, 하이라이트 위치 지정 및 리소스 제한 환경에 적합합니다.

신조어와 최신 소셜 네트워크 유행어는 수작업 규칙 없이도 자연스럽게 분사됩니다(예: `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). `C++`, `Rust语言`, `GPT-4o模型` 등 크로스스크립트 도메인 전문 용어는 사전 구축된 `.mdict` 사용자 사전으로 전체 단어를 직접 고정할 수 있습니다.

통일된 다중언어 자동 인식 인터페이스만 노출: 즉시 사용 가능한 글로벌 인스턴스 `MCUT`와 설정 가능한 `Cutter::builder()` 모두 제로 비용 정적 분파 trait `Cut`을 구현. 핵심 로직 crate `mcut`과 언어별 분할 옵션 모델 패키지는 완전히 분리(기본값으로 대용량 사전 내장, 소용량 사전 또는 전면 제외 후 외부 마운트 옵션도 가능); 모든 모델은 `&'static [u8]` 읽기 전용 슬라이스로 필요 시 페이지 폴트 매핑, 콜드 스타트업 시 힙 할당 제로, 추론은 순수 한자 스택 기반 빠른 경로 + `fearless_simd` 벡터화 경계 판정 적용, 정상 상태 `cut_each` 힙 할당 제로, 라이브러리 전체 `#![forbid(unsafe_code)]` 선언.

## 성능 평가

${ ./bench.md }

## 사용 및 토큰화 모드

아래 예시는 [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs)와 동일한 로직을 가집니다:

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. 즉시 사용 가능한 글로벌 인스턴스 MCUT로 정확 모드, 전체 분할 및 검색 모드 데모
  let text = "난징시 창장 대교";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. 혼합 언어, 번체 중국어 및 영문/숫자/버전 번호 식별자 자동 인식
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85는 UTF-8과 GPT-4o를 지원";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "번체 중국어와 日本語テスト 및 Rust 1.85 혼합 검색 엔진";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. 제로 힙 할당 스트리밍 출력, 공백 및 구두점 바이트 오프셋 동시 보존
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, 세계 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. 사전 구성 .mdict 제로-copy 사용자 사전 덮어쓰기 (Rust 언어 / GPT-4o 모델 등 크로스 스크립트 전문 용어 지원)
  let owned = OwnedUserDict::from_word_li(["Rust 언어", "GPT-4o 모델"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("저는 Rust 언어로 GPT-4o 모델을 호출하는 것을 좋아합니다", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. LangCut을 통해 새 언어 연결, 내장 다중언어 혼합 라우팅 유지
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ 난징시!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. 제로카피 빈 모델 통계 정보 확인
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### 토큰화 모드

- `CutMode::Precise`: 점별 경계 점수를 기반으로 단일 패스 최적 분할, 타이 문자 TCC 음절 클러스터 보호 및 사용자 사전 하드 경계 동시 반영.
- `CutMode::Search`: 정확어 기반으로, 길이가 2자를 초과하는 단어에 사전에서 매칭된 2/3자 하위 단어를 보충; 사전 하위 단어 미매칭의 긴 미등록어는 음수 임계값에 따라 약 경계로 분할 후 원어를 출력하여 검색 엔진 역색인 재호출률 향상.
- `CutMode::Full`: 모든 사전 접두어 매칭(크로스 스크립트 사용자 사전 포함)을 열거, 사전 매칭 분석에 적합; 사전 미매칭 한자는 자당, 일본어는 세분 스크립트 구간, 타이 문자는 TCC 클러스터 기준으로 폴백.

공백 분할형 어계(한국어, 영어, 러시아어, 아랍어, 그리스어, 히브리어, 데바나가리어 등)는 정확 모드 및 검색 모드에서 단어 내 아포스트로피, 하이픈, 언더스코어 및 천 자리 구분점/소수점 연결을 자동 보존(`UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar` 등), 숫자는 일괄 `TokenKind::Number`로 지정.

### 사전 계층 분리 패키징 및 기능 트리밍

모델 가중치는 '언어 × 규모' 기준으로 6개의 제로 의존성 `#![no_std]` 데이터 crate로 분할, `dep:` 엄격한 게이트로 필요 시 페칭; 향후 알고리즘 crate만 업그레이드해도 사전 데이터 재다운로드 불필요. 동일 언어의 대/소 기능 동시 활성화 시(`--all-features` 또는 다중 의존성 혼용), 가산성 우선으로 대용량 사전 채택 후 링커의 데드 코드 제거로 소용량 사전 배제:

| 기능 / 사전 패키지 | 사전 / 슬롯 규모 | 원본 크기 | 압축 다운로드 (`gz`) | 평가 `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, 기본） | 158,000 단어 / 328,032 슬롯 | 4.15 MiB | 2.12 MiB | 간체 `0.9804`（경계 `0.9930`）· 번체 `0.9591` |
| `mcut_ja`（`ja`, 기본） | 60,000 단어 / 161,960 슬롯 | 2.09 MiB | 1.03 MiB | 일본어 `0.9843`（경계 `0.9943`） |
| `mcut_th`（`th`, 기본） | 35,000 단어 / 158,360 슬롯 | 1.99 MiB | 1.00 MiB | 타이국어 `0.9214`（경계 `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 단어 / 101,360 슬롯 | 1.35 MiB | 0.68 MiB | 간체 `0.9162`（경계 `0.9695`）· 번체 `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 단어 / 60,328 슬롯 | 0.82 MiB | 0.39 MiB | 일본어 `0.9816`（경계 `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 단어 / 108,576 슬롯 | 1.37 MiB | 0.68 MiB | 타이국어 `0.9015`（경계 `0.9629`） |

- 기본 기능: `default = ["global", "lg"]`（전역 `MCUT` 및 `zh`/`ja`/`th` 대규모 사전 활성화, 3개 언어 합계 `8.23 MiB` 원본 / `4.15 MiB` `gz` 다운로드）。
- 경량 엣지 빌드: `default-features = false, features = ["global", "sm"]`(3개 언어 소형 사전 합계 `3.54 MiB` 원본 / `1.76 MiB` `gz` 다운로드).
- 언어별 축소 및 혼합: `zh` 단독 또는 `["global", "zh", "ja-sm"]` 형태의 혼합 지원.
- 외부 제로 임베딩: `default-features = false` 시 모델 및 `MCUT` 완전 비임베딩, `Model::from_slice` / `UserDict::from_slice`로 런타임 `mmap` 슬라이스를 직접 제로카피 매핑; `Cutter::builder().with_model(model)`로 특정 언어 오버라이드 시 해당 내장 `.rodata` 페이지 접근 완전 제외.

## 중국어 일반 문장 토큰화 결과

다음은 `mcut_bench -- --sample` 실측으로 `MCUT`의 일반 중국어 모호 문장, 번체 문장 및 다중언어 혼합 문장 출력:

| 원문 | Precise 모드 | Search 모드 |
|---|---|---|
| 난징시 창장 대교 | 난징시 / 창장 대교 | 난징 / 난징시 / 창장 / 대교 / 창장 대교 |
| 결혼한 것과 아직 결혼하지 않은 것 | 결혼 / 한 / 것 / 과 / 아직 / 결혼 / 하지 / 않은 / 것 | 결혼 / 한 / 것 / 과 / 아직 / 결혼 / 하지 / 않은 / 것 |
| 생명의 기원 연구 | 연구 / 생명 / 의 / 기원 | 연구 / 생명 / 의 / 기원 |
| 탁구공 경매 완료 | 탁구공 / 경매 / 완료 | 탁구 / 탁구공 / 경매 / 완료 |
| 비 오는 날 손님을 붙잡고 하늘은 사람을 붙잡지만 나는 붙잡지 않는다 | 비 오는 날 / 붙잡다 / 손님 / 하늘 / 사람을 붙잡다 / 붙잡지 않다 | 비 / 오는 날 / 비 오는 날 / 붙잡다 / 손님 / 하늘 / 사람을 붙잡다 / 붙잡지 않다 |
| 공업정보화처의 여성 간사는 매달 산하 과실을 지날 때마다 24포트 스위치 등 기술 장치의 설치 작업을 직접 구두로 지시해야 했다 | 공업 / 정보 / 처녀 / 간사 / 매월 / 경유 / 산하 / 과실 / 모두 / 해야 함 / 직접 / 지시 / 24 / 포트 / 스위치 / 등 / 기술적 / 장치 / 의 / 설치 / 작업 | 공업 / 정보 / 처녀 / 간사 / 매월 / 경유 / 산하 / 과실 / 모두 / 해야 함 / 직접 / 지시 / 24 / 포트 / 교환 / 스위치 / 등 / 기술 / 기술적 / 장치 / 의 / 설치 / 작업 |
| 인민은행이 예금 준비금 비율을 인하한다고 발표 | 인민은행 / 발표 / 인하 / 예금 / 준비금 / 비율 | 중국 / 국민 / 인민 / 은행 / 중국인 / 인민은행 / 발표 / 인하 / 예금 / 준비 / 준비금 / 비율 |
| Rust 1.85가 UTF-8, GPT-4o 및 v1.20.3 고성능 전체 텍스트 검색 지원 | Rust / 1.85 / 지원 / UTF-8 / GPT-4o / 및 / v1.20.3 / 고성능 / 전체 / 검색 | Rust / 1.85 / 지원 / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / 및 / v1.20.3 / v1 / 20 / 3 / 성능 / 고성능 / 전체 / 검색 |
| 저는 C++와 Rust 언어로 검색 엔진을 개발합니다 | 저 / 사용 / C / 및 / Rust / 언어 / 개발 / 검색 엔진 | 저 / 사용 / C / 및 / Rust / 언어 / 개발 / 검색 / 인덱스 / 엔진 / 검색 엔진 |
| 오늘 난징시 창장대교에 갑니다. 내일은 도쿄에서 테스트합니다. | 오늘 / 가다 / 난징시 / 창장대교 / 내일 / は / 도쿄 / 에서 / 테스트 / 하 / 다 | 오늘 / 가다 / 난징 / 난징시 / 창장 / 대교 / 창장대교 / 내일 / は / 도쿄 / 에서 / 테스 / 토 / 테스트 / 하 / 다 |
| 번체 중국어 검색 엔진 및 인공지능 데이터베이스 시스템 | 번체 / 중국어 / 검색 / 엔진 / 및 / 인공지능 / 데이터베이스 / 시스템 | 번체 / 중국어 / 검색 / 엔진 / 및 / 인공 / 지능 / 인공지능 / 데이터 / 데이터베이스 / 시스템 |
| 타이베이시 정부가 고속철도 및 자연어 처리 기술 추진 | 타이베이시 / 정부 / 추진 / 고속철도 / 및 / 자연어 / 처리 / 기술 | 타이베이 / 타이베이시 / 정부 / 추진 / 고속 / 철도 / 고속철도 / 및 / 자연 / 언어 / 자연어 / 처리 / 기술 |
| 번체 중국어와 일본어 테스트 및 Rust 1.85 혼합 검색 엔진 | 번체 / 중국어 / 와 / 일본 / 어 / テスト / 및 / Rust / 1.85 / 혼합 / 검색 / 엔진 | 번체 / 중국어 / 와 / 일본 / 어 / テス / スト / テスト / 및 / Rust / 1.85 / 혼합 / 검색 / 엔진 |

신조어와 현대 소셜 미디어 유행어 역시 수동 규칙 없이 자연스럽게 분할됩니다（예: `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。`C++`, `Rust언어`, `GPT-4o모델` 등 크로스 스크립트 도메인 전문 용어는 사전 구축된 `.mdict` 사용자 사전으로 직접 전체 단어를 고정할 수 있습니다（위 섹션 4단계 참조）。

## 알고리즘 및 설계

- 블록 벡터화 포인트와이즈 선형 분류(PLC): [Vaporetto](https://arxiv.org/abs/2406.17185)에서 영감받아 분사를 각 문자 간격의 선형 스코어링으로 모델링하고, Viterbi 격자와 힙 동적 배열을 완전히 제거한다. 일반 경로는 고정 128슬롯 연속 스택 버퍼와 [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` 접두 트리밍 배치 경계 판정을 사용한다. 순수 BMP 한자 짧은 문장은 추가로 초간소 스택 단축 경로로 진입하여 3바이트 스텝으로 직접 디코딩하고, `HAN4` 타입 바이어스를 사전 접기하며, `i16` 오버플로우가 수학적으로 없음이 증명된 전제 하에 단일 명령 `wrapping_add`로 누적하고, 추가 작업 메모리는 상수 $O(1)$이다. `Search` 모드는 스코어링 단계에서 `u64`/`u128` 비트 마스크에 기록된 2/3자 사전 히트 결과를 재사용하여 장단어 2차 조회를 생략한다.
- 8슬롯 SWAR SwissTable 융합 접두사 트리(`FusedTrie`): 단자어 가중치, 2/3-그램 가중치 및 이중 레벨 사전 접두사 매칭을 동일한 정적 제로-copy 구조에 통합하고, 로드 시 고정 슬롯 그룹 슬라이스 기준으로 검증을 수행하여 핫패스 분할 및 제산 오버헤드를 방지합니다. 핫존 BMP 한자 문자는 직접 주소 배열을 통해 14-bit 간결 문자 ID로 한 단계 매핑되며, 4바이트 단자어 가중치 테이블은 L1 캐시에 상주합니다. 깊이 ≥ 2의 전이 슬롯은 그룹당 8슬롯의 `u64` 캐리 없는 SWAR 7-bit 태그 병렬 비교를 사용하여, 약 95%의 미스 쿼리는 단자어 제어 바이트 로드 후 즉시 종료되며 메인 슬롯 테이블에 접근하지 않습니다. 내부 노드는 20-bit 자식 노드 블룸 필터와 2-bit 사전 강/약 레벨 비트를 추가로 포함하며, 4바이트 앞선 소프트웨어 프리페치를 통해 메모리 접근 지연을 가립니다.
- SIMD 문장 경계 스캔 및 크로스 스크립트 라우팅: 가나 없는 문서는 `fearless_simd` `u8x16` 전체 세그먼트 고속 판정으로 문장 단위 분할 직접 스킵, CJK 구두점 및 풀앵글 기호는 구간 빠른 경로를 통해 Unicode 슬로우 테이블 참조 회피; 가나 포함 문서는 가나 및 515개 중국-일본 상호배타 한자(`O(1)` 컴파일 타임 `[u64; 328]` 비트맵 참조)로 중국어, 일본어 또는 문장 내 혼합 분할 세그먼트 라우팅 자동 판정.
- 통일 제로 비용 trait 추상: `Cut`이 `MCUT`, `Cutter`, `PlcSegmenter` 진입점 통일, `LangCut` 및 `LangPack`는 컴파일 타임 제네릭 체인 `LangChain<L, E>`(또는 슬라이스/`Vec`)로 신규 언어 확장, 제로 크기 플레이스홀더 `NoLang::IS_EMPTY`가 컴파일 타임에 불필요한 분기 제거.
- `.mcut` 및 `.mdict` 바이너리 형식: `.mcut`(80바이트 파일 헤더에 30바이트 이중 레벨 사전 가중치 + 타입 테이블 + `FusedTrie` 포함) 및 `.mdict`(32바이트 파일 헤더 + 혼합 스크립트 마커 + Daciuk 최소 비순환 FST) 모두 마법 숫자, 로드 시 범위 초과 검증 및 `ihash::hash32` 체크섬을 포함하며, 검증을 통과하면 제로-copy 참조가 가능합니다.

## 오프라인 학습 및 사전 구축 사전

사전 구축된 사전은 지속적으로 반복되며, 코퍼스는 기존 정적 어휘보다 업데이트가 빠릅니다: `Ultra-FineWeb-zh`, `FineWeb-2` 및 Universal Dependencies 기본 코퍼스 외에도 [Bluesky](https://bsky.network/) 실제 소셜 네트워크의 실시간 유행어를 연동하여 `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` 등 현대 신조어가 초기 상태에서 정확히 분할되도록 합니다。

전체 코퍼스, 크롤러 및 학습 도구는 [mcut_train](https://atomgit.com/i18n-site/mcut_train)에서 독립적으로 호스팅됩니다:

- PageRank 기반 소셜 코퍼스 수집（`mcut_train crawl`）: 라이브 스트림과 주제 시드를 결합하여 다국어 팔로우 관계 그래프를 구축하고, 주제 민감형 Personalized PageRank로 활성 계정을 선별합니다（기본 `min_follower = 10`, 간체/번체 중국어는 상한 없이 최대한 수집）. 저발신 및 팔로우 조작 계정을 필터링한 후 `data/{zh,zh-TW,ja,th}` 언어별 디렉터리로 사용자별 [NestedText](https://nestedtext.org/)（`.nt`） 파일로 저장합니다. 작성 전 단일 저자 내 원글 및 SimHash 중복 제거를 자동 수행하고, `last_rkey` 기반 체크포인트 증분 업데이트를 지원합니다。
- 시맨틱 해시 중복 제거(`mcut_train dedup`): 64비트 Charikar SimHash 및 5세그먼트 LSH(해밍 거리 4 이하로 유사성 판정)를 활용해 게시물 간 중복을 제거하고 독립 구절로 분할하며, 저자 식별자를 포함하는 코퍼스 스트림을 동시 출력하여 저자 간 분포를 측정합니다.
- 이중 스트림 비지도 신조어 마이닝(`mcut_train mine`): 다중 샤드 웹 코퍼스와 소셜 다중 저자 코퍼스 스트림을 융합하여, Min-Split PMI(상호정보), 좌/우 분기 엔트로피([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), 인접 다양도([Feng et al. 2004](https://aclanthology.org/J04-1004/)) 및 C-value 부분 문자열 흡수 보정을 종합하여 신조어를 발견하고, `filter/*.txt` 및 수동 사전 감사를 통해 파편 및 노이즈를 필터링합니다.
- AutoPhrase 품사 경계 + 단어 레벨 MDL EM 자가 증류(`mcut_train em-segment`): [AutoPhrase](https://arxiv.org/abs/1702.04457) 및 Unigram LM([Kudo 2018](https://arxiv.org/abs/1804.10959))를 참고하여, 품사 경계 및 단어 레벨 MDL 압축 이득 검증을 통과한 고결합 신조어만 사전에 통합하고, 3라운드 EM Viterbi 재분사를 수행한 뒤 OpenCC(`s2twp`/`s2hk`) 및 실제 번체 중국어 소셜 신조어와 융합하여 2단계 핵심/확장 사전을 생성합니다.
- L1-L2 선형 SVM 및 영향도 트리밍(`mcut_train train`): 좌표 하강법으로 L1 정규화 L2-손실 선형 SVM을 풀어, 주파수 가중 영향도 $\sum |w| \cdot \sqrt{f}$ 로 고수익 n-gram을 선별하여 양자화 후 `.mcut`으로 패킹합니다.

최신 소셜 코퍼스를 정기적으로 수집하고 사전을 재학습하여 업데이트할 때, 아래 단계를 수행합니다:

```bash
# 1. 독립 코퍼스 및 학습 리포지토리 클론
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank 기반 최신 Bluesky 코퍼스 증분 수집(data/{zh,zh-TW,ja,th}으로)
./script/crawl.sh

# 3. 시맨틱 해시 중복 제거, 이중 스트림 신조어 마이닝, EM 재분사 후 mcut_dict에 6개 레벨 모델 재학습
./script/train_all.sh

# 4. 신규 OOV 사전 감사 및 신/구 모델 분사 결과 비교(노이즈 단어를 filter/zh.txt에 추가 후 재실행)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. 텍스트 사전을 제로-카피 .mdict 바이너리 사전으로 컴파일하거나, 모델/사전 통계 정보 조회
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## 성능 평가 상세

${ ./bench/detail.md }
