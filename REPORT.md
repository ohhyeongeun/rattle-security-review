# Anthropic Rattle 보안·건전성 방어 리뷰

커밋 [`3237c149`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56)(2026년 12월 17일) 기준 공식 고지, TCB, 건전성 결함, 코드젠·공급망 공격 표면과 공개 이슈를 읽기 전용으로 점검한 방어적 보안 리뷰입니다.

> **안내:** 본 문서는 독립적·방어적·읽기 전용 분석이며 익스플로잇 페이로드를 포함하지 않습니다. 작성·정리 과정에서 AI 보조 도구가 사용되었습니다.

## 핵심 지표 (2026-12-20 기준)

| 지표 | 값 | 비고 |
| --- | --- | --- |
| `SECURITY.md` 및 `.github/` | 없음 | 취약점 제보 정책 및 공개 CI 미구성 |
| 커밋 이력 | 1개 | 단일 스쿼시 커밋 (`3237c1496bb7566637d2bacf51c67d8c984d4e56`) |
| 출시 직전 수정된 ⊥ 증명 | 4건 | `antt/docs/soundness-record.md` (`J2`~`J5`) |
| 공개 이슈 수 | 196건 | GitHub API 기준 (일부 비기술·스팸 이슈 포함) |

## 공식 경고 요약 (직접 확인)

루트 `README.md`는 Rattle을 **유지보수 중단·외부 기여 미수용·보안 감사 미실시 연구 프리뷰**로 명시하며, AnTT와 Rattle 모두 알려진 구멍(known holes)이 있어 신뢰할 수 없는 코드 검증이나 프로덕션 배포에 사용하지 말라고 경고합니다. 또한 `tools/`·`tests/` 스크립트는 신뢰 입력 전용이며, AnTT·Bazel 캐시를 신뢰할 수 없는 사용자·작업과 공유하지 말라고 명시합니다.

## 1. 공식 고지 및 신뢰 컴퓨팅 기반(TCB)

| 항목 | 저장소 증거 | 보안·신뢰 한계 |
| --- | --- | --- |
| 보안 정책·CI | `SECURITY.md`, `.github/` 미존재 | 취약점 제보 채널, 자동 SAST·의존성 점검(Dependabot 등) 부재 |
| AnTT 커널 | `rattle/docs/THREAT_MODEL.md` | 신규 커널·정교화기(elaborator)를 사람이 한 줄씩 검토한 적이 없다고 명시 |
| 프론트엔드 | `rattle/docs/THREAT_MODEL.md` | 증명은 MIR 기준이며, 소스(`.rt`)→MIR 변환·계약 파싱 오류 시 엉뚱한 대상을 증명 |
| x86·Linux 모델 | `README.md` | 실제 하드웨어·커널과의 일치는 증명이 아닌 테스트로만 확인. 디버거·`/proc` 쓰기·부채널 미방어 |
| 빌드·캐시 | `README.md`, `rattle/bootstrap/steps.sh` | AnTT·Bazel 캐시 공유 금지, `tools/`·`tests/` 스크립트는 신뢰 입력 전용 |

## 2. 건전성(Soundness)과 커널 공백

### 출시 직전 메인 커널의 거짓(⊥) 증명 4건 (높은 위험 · 직접 확인)

`antt/docs/soundness-record.md`는 메인 커널(`kernels/judge`)에서 2026년 12월 11일~14일 사이 수정된 ⊥ 증명(`J2`~`J5`) 4건과 봉인(sealing) 관련 결함(`J1`)을 기록합니다.

- **`J1` (Dec 11, 수정됨):** 봉인된 상수가 펼쳐지는 환경에서 기억된 호출 결과를 그렇지 않은 곳에 재사용하여 추상 정의가 본문과 같아지는 문제.
- **`J2` (Dec 11, 수정됨):** **⊥의 닫힌 증명**. 이미 사라진 문맥의 변수를 유지해 다른 타입의 이후 변수와 혼동.
- **`J3` (Dec 11, 수정됨):** **⊥의 닫힌 증명**. 헤드 폼(head form)이 이를 변경하는 치환을 넘어 전달됨.
- **`J4` (Dec 14, 수정됨):** **⊥의 닫힌 증명**. 작업 메모리 한도 16 GiB 이상에서 바이트코드 컴파일러 목록 인덱스가 32비트로 절단됨.
- **`J5` (Dec 14, 수정됨):** **⊥의 닫힌 증명**. 대용량 메모리(51 GiB / 20 GiB) 또는 4 GB 초과 파일에서 로더 피연산자 카운트가 32비트로 절단됨.

### 공개되지 않은 메타이론과 기존 참조 검사기 (높은 위험 · 직접 확인)

`antt/docs/kernel/theory.md`는 이 타입 이론의 일관성을 보이는 **공개된 정리가 없다**고 밝힙니다. 에이전트의 Agda·Lean 증명은 비공개이며 레코드·일반 데이터·봉인(sealing)을 제외합니다. `antt/docs/soundness-record.md` 역시 구 커널과 참조 검사기가 미공개 상태라고 적고 있습니다.

### 자동 전술(`grind`)의 암묵적 선택 위험 (중간 위험 · 직접 확인)

`antt/docs/soundness-record.md`는 12월 15일 이후 교체된 `grind`·`grind_qf` 등 전술이 데이터·인스턴스를 요구하는 목표에서 강제되지 않은 값이나 한도 초과 시 다른 값을 별도 안내 없이 선택할 수 있다고 경고합니다.

### MIR 별칭 규칙 부재 (중간 위험 · 직접 확인)

`rattle/docs/THREAT_MODEL_DETAILS.md`는 MIR 자체에 별칭(aliasing) 규칙이 없으며, 힙 경계 초과·UAF·이중 해제는 언어 코어가 아니라 `core`, `alloc`, `heap`, `global`, `std` 라이브러리의 계약에 의해 배제된다고 설명합니다. 또한 `pruning_selected`, `listing`, 일부 테스트 및 하네스 크레이트는 검증 대상에서 제외됩니다.

## 3. 컴파일러·런타임·공급망 공격 표면

### Rust `unsafe` 격리와 수동 메모리 관리

대다수 AnTT 크레이트(`antt-core`, `antt-lsp`, `antt-bytes`, `antt-terms`, `antt-elab`, `antt-refiner`, `antt-tactics`, `antt-native`, `antt-formats`, `antt-export`, `antt-matches`, `antt-proved-kernel`)는 `#![forbid(unsafe_code)]`를 강제합니다. 다만 아래 5개 저수준 영역은 `unsafe`를 허용하며 직접 `mmap`·원시 포인터·시스템콜을 다룹니다.

- `antt/kernels/judge/src/raw.rs`: `#[allow(unsafe_code)]`, 원시 힙 재활용 및 `RLIM_INFINITY` 설정
- `antt/kernels/proved/store/src/raw.rs`, `life.rs`: `extern "C" fn mmap` 및 수동 수명 불변성
- `antt/crates/antt-values/src/raw.rs`: `libc::mmap`, `libc::sysconf`
- `antt/crates/antt-appendvec/src/{lib,index,reserve}.rs`: `unsafe impl Send/Sync`, `libc::getrlimit`
- `antt/crates/antt-process-sys/src/lib.rs`: OOM 종료·huge pages·프로세스 호출

### 미검증(`--unproved`) 빌드 경로와 부트스트랩

- `rattle/compiler/backend/README.md`와 `rattle/compiler/cli/rattle/src/build.rt`는 `--unproved` 빌드에 어떤 정리도 적용되지 않음을 명시합니다 (`"this build checks no proof, so no theorem covers it"`).
- `rattle/bootstrap/steps.sh`는 `link --unproved`를 호출하고 `object` 단계 표준 오류에서 `no theorem covers it` 문구를 `sed`로 제거합니다.
- `rattle/logic/assembly/README.md`에 따르면 미검증 빌드에서는 검증된 인라인 어셈블리(`asm fn`) 대신 참조 구현이 실행됩니다.

### 공급망·빌드 이력 점검

- `rattle/MODULE.bazel.lock`과 `antt/Cargo.lock`이 존재해 기본 버전 고정은 되어 있으나, `.github/` 부재로 공개 CI 파이프라인·GitHub Actions SHA 고정 여부를 검증할 수 없습니다.
- 전체 저장소가 단일 스쿼시 커밋(`3237c149`)으로 공개되어 릴리스 전 변경·검토 이력 추적이 불가능합니다.

## 4. 검증된 증거 대 일반 아키텍처 위험

| 구분 | 내용 |
| --- | --- |
| **저장소 직접 확인** | `SECURITY.md`·`.github/` 부재, `THREAT_MODEL.md`의 미검토 고지, `soundness-record.md`의 `J1`~`J5`, `--unproved` 경로 및 `sed` 로그 필터링, 격리된 5개 `unsafe` 영역, 오픈 이슈 #281 재현 설명 |
| **외부 보고·일반 위험** | 커뮤니티 이슈 #221이 인용한 일부 통계(과거 "wrong yes" 591건, 미해결 F 8건, `facade.rt` FFI 공리 ~140개 등)는 본 리뷰에서 원문 전체를 재검증하지 못한 인용입니다. 비신뢰 `.rt`/`.antt` 파싱 시 메모리·시간 고갈(DoS) 및 부채널 유출은 일반적 구조 위험으로 분류됩니다. |

## 5. 공개 이후 이슈·외부 분석 (2026년 12월 17일~20일)

1. **[Issue #281](https://github.com/anthropics/rattle/issues/281) (오컴파일 · Open):** `rattle-smith` 퍼저가 발견한 버그입니다. `proved = False` 및 기본 `fuel = 1024`에서 `u16`의 `max`·`min`·`midpoint`·`abs_diff` 인라이닝 시 `movzwl`이 누락되어 상위 비트가 섞인 32/64비트 비교가 수행됩니다. `fuel = 0`(최적화 비활성)에서만 회피됩니다.
2. **[Issue #221](https://github.com/anthropics/rattle/issues/221) (메타감사 · Closed):** `kernels/proved`의 Lean 증명 미공개, 단일 커밋 히스토리, `bootstrap.sh`로 빌드된 `rattle` 바이너리가 미검증 상태라는 점을 비판한 이슈입니다.
3. **[Issue #75](https://github.com/anthropics/rattle/issues/75) (Open):** 닫힌 박스(closed-box) 함수와 불완전한 모델링으로 인한 건전성 한계를 지적한 이슈입니다.
4. **[Hacker News 토론](https://news.ycombinator.com/item?id=50958822) 및 파서 버그 3건:** 검증된 파서가 명세(spec)대로 동작하더라도 명세 자체의 문법 공백으로 정상 Rattle 코드를 거부하는 사례 3건입니다. 파서 보안 취약점이 아니라 "검증은 명세의 의도를 증명하지 못한다"는 대표 사례입니다.

## 6. Python + Lean 4.37.1 연구자를 위한 권고

- **연구 스택 유지:** 공개된 커널·메타이론·Mathlib4 생태계를 갖춘 **Python + Lean 4.37.1**을 그대로 유지하세요.
- **읽기 전용 아키텍처 참고:** Rattle과 AnTT는 기본 불투명(opaque-by-default) 정의, 양방향 전술, `x86-model/`의 Lean 모델 설계 아이디어 참고용으로만 한정하세요.
- **격리 환경 및 캐시 분리:** 실험 빌드가 필요한 경우 네트워크·호스트 파일이 격리된 컨테이너·VM에서 실행하고 Bazel·AnTT 캐시를 절대 공유하지 마세요.
- **미검증 출력 불신:** Issue #281처럼 `--unproved` 또는 `proved = False` 경로의 최적화 버그는 조용한 오컴파일(silent miscompilation)로 이어질 수 있습니다.

## 참고 자료 (Sources)

1. [anthropics/rattle 저장소 (커밋 3237c149, 2026-12-17)](https://github.com/anthropics/rattle)
2. [GitHub Issue #281: Miscompilation: inlining a narrow-width operation drops the operand narrowing](https://github.com/anthropics/rattle/issues/281)
3. [GitHub Issue #221: MISSING VERIFIED KERNELS](https://github.com/anthropics/rattle/issues/221)
4. [GitHub Issue #75: Framework lacks soundness](https://github.com/anthropics/rattle/issues/75)
5. [Hacker News: Three bugs in Anthropic's verified Rattle parser](https://news.ycombinator.com/item?id=50958822)
6. [MLQ.ai: Anthropic's Rattle release & parser analysis](https://mlq.ai/news/anthropic-open-sources-rattle-a-rust-like-language-for-verified-code/)
7. [hisoka.blog: Anthropic Rattle 분석 (한국어)](https://hisoka.blog/anthropic-rattle-formal-verification-agent-prover-loop/)
8. [Medium(@aristojeff): Anthropic의 새 언어 'Rattle' 심층 분석](https://medium.com/@aristojeff/anthropic%EC%9D%98-%EC%83%88-%EC%96%B8%EC%96%B4-rattle-%EC%8B%AC%EC%B8%B5-%EB%B6%84%EC%84%9D-ai%EA%B0%80-%EC%BD%94%EB%93%9C%EB%A5%BC-%EC%A7%9C%EB%8A%94-%EC%8B%9C%EB%8C%80-%EA%B2%80%EC%A6%9D%EC%9D%80-%EC%88%98%ED%95%99%EC%9D%B4-%ED%95%9C%EB%8B%A4-71f0e2e07da8)

---

*Author: Hyeon-Geun Oh (오현근), Cheongju University — ORCID: [0009-0007-6327-2520](https://orcid.org/0009-0007-6327-2520) — License: [CC-BY-4.0](./LICENSE)*
