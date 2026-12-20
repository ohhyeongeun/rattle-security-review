# Anthropic Rattle 보안·건전성 방어 리뷰

> **보고서 보기 / Read the Report / 阅读报告:** [**한국어 (`REPORT.md`)**](./REPORT.md) · [**English (`REPORT_EN.md`)**](./REPORT_EN.md) · [**中文 (`REPORT_ZH.md`)**](./REPORT_ZH.md)

Anthropic이 2026년 12월 17일 공개한 형식 검증 지향 언어 Rattle([`anthropics/rattle`](https://github.com/anthropics/rattle))의 **독립적·방어적·읽기 전용 보안 및 건전성 리뷰**입니다.

전체 구조화된 분석 보고서는 [`REPORT.md`](./REPORT.md)(한국어), [`REPORT_EN.md`](./REPORT_EN.md)(English), [`REPORT_ZH.md`](./REPORT_ZH.md)(中文)에서 확인할 수 있습니다.

## 주요 발견 요약

- **공식 보안 정책·CI 부재:** 저장소 루트에 `SECURITY.md`와 `.github/` 디렉터리가 존재하지 않으며(자동 SAST·Dependabot 등 부재), 전체 코드가 단일 스쿼시 커밋(`3237c149`)으로 공개되어 릴리스 전 검토 이력을 추적할 수 없습니다.
- **공식 경고 및 TCB 한계:** 루트 `README.md`는 Rattle을 유지보수 중단·외부 기여 미수용·보안 감사 미실시 연구 프리뷰로 명시하며, AnTT와 Rattle 모두 알려진 구멍(known holes)이 있다고 경고합니다. `rattle/docs/THREAT_MODEL.md`는 신규 커널과 정교화기(elaborator)를 사람이 한 줄씩 검토한 적이 없다고 밝힙니다.
- **건전성 결함 및 미공개 메타이론:** `antt/docs/soundness-record.md`는 출시 직전(12월 11일~14일) 메인 커널(`kernels/judge`)에서 수정된 거짓(⊥) 증명 4건(`J2`~`J5`)을 기록합니다. `antt/docs/kernel/theory.md`는 타입 이론의 일관성을 보이는 공개 정리가 없다고 명시합니다.
- **컴파일러·런타임 공격 표면:** 대다수 AnTT 크레이트는 `#![forbid(unsafe_code)]`를 강제하지만, `mmap`·원시 힙·시스템콜을 다루는 5개 저수준 영역에 `unsafe`가 격리되어 있습니다. 또한 `rattle/bootstrap/steps.sh`는 `link --unproved`를 호출하며 `object` 단계의 `no theorem covers it` 경고를 `sed`로 제거합니다.
- **공개 이후 오컴파일 이슈:** 2026년 12월 20일 기준 공개 이슈 196건 중 [Issue #281](https://github.com/anthropics/rattle/issues/281)은 `proved = False` 및 기본 `fuel = 1024`에서 `u16` 연산 인라이닝 시 `movzwl`이 누락되는 오컴파일을 보고합니다.

## 기준 앵커

- **대상 저장소:** `https://github.com/anthropics/rattle`
- **점검 커밋:** [`3237c1496bb7566637d2bacf51c67d8c984d4e56`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56) (`Initial release`, 2026-12-17)
- **주요 이슈:** [#281](https://github.com/anthropics/rattle/issues/281), [#221](https://github.com/anthropics/rattle/issues/221), [#75](https://github.com/anthropics/rattle/issues/75)
- **점검 기준일:** 2026-12-20

## 범위 및 AI 활용 고지

본 저장소는 `anthropics/rattle`을 대상으로 수행한 **독립적·방어적·읽기 전용(read-only) 분석**입니다. 대상 저장소에 이슈·PR·댓글을 작성하지 않았으며, 어떠한 익스플로잇 페이로드도 포함하지 않습니다. 보고서 작성과 구조화에는 AI 보조 도구가 활용되었으며, 사실관계는 공개 저장소 파일·커밋·이슈 및 외부 자료를 기준으로 검증·구분하여 기재했습니다.

## 저자 및 라이선스

- **저자:** Hyeon-Geun Oh (오현근), 청주대학교 (Cheongju University)
- **ORCID:** [https://orcid.org/0009-0007-6327-2520](https://orcid.org/0009-0007-6327-2520)
- **라이선스:** [CC-BY-4.0](./LICENSE)
