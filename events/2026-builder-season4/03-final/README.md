# 빌더 시즌4 3차 발표 · CUBRID Kubernetes Operator

[한국어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.ko.md)과 [영어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.en.md)은 각각 본편 25장(표지, 목차와 질의응답 포함)으로 구성했습니다. 장별 발표자 메모의 발화 목표 합계는 16분 30초이며, 장표 전환과 질의응답을 포함한 20분은 실제 리허설에서 확인해야 합니다. [미리보기와 출력 방법](../../../presentation/decks/2026-builder-season4/03-final/README.md)을 참고하세요.

## 발표 구성

1. **프로젝트 소개(1–3장)**: CUBRID Kubernetes Operator의 목적과 대상 사용자를 소개합니다.
2. **해결하려는 문제(4–5장)**: DB Pod 장애 예시에서 Kubernetes 복구와 SQL·데이터 복구의 차이를 설명합니다. 운영자의 다섯 가지 질문을 설계 및 검증 목표와 연결하며 HA는 향후 목표로 구분합니다.
3. **공식·Lab 아키텍처 및 설계 선택(6–13장)**: 공식 Operator의 구조, Lab의 SQL 접속·DB 관리 분리, 설계 비교, Broker·Instance Manager·복원 선택 이유 및 비용, 실제 배포 구조와 Controller 동작을 보여 줍니다.
4. **시나리오 기반 개발(14–15장)**: 복원 시나리오와 PoC에서 설계 결정이 바뀐 과정을 설명하고 운영 시나리오를 이름으로 제시하고 첫 공개 단일 DB 검증 범위와 향후 HA 검증을 구분합니다.
5. **v0.1 구현·검증(16–22장)**: 단일 멤버 설치, Kubernetes 상태 확인, RW/RO SQL, S3 Full 백업, 독립 클러스터 복원 및 3회 재현 결과(11단계 × 3회), 60분 시험 기록과 실패 상황 시험을 설명합니다. 데모는 공개 실행 로그 발췌이며 영상 녹화가 아닙니다.
6. **출시 범위와 향후 계획, 질의응답(23–25장)**: HA 안전성 검증과 v0.1 standalone 범위 축소 이유, v0.2 HA 연구 목표 및 검증 환경 확대 방향을 설명합니다. 12월 27일 기준 출시 전입니다.

과거 HA 시험의 쓰기 안전성 관측을 범위 축소의 배경으로 소개하고, 시험별 기술적 한계를 유지하되 내부 CI 및 승인 절차는 발표자료에서 제외합니다. 일반적인 성능 우위 또는 v0.1 HA 지원을 주장하지 않습니다.

## 시연 출처

- [자동 실행 1](https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321) / [원본 증거 ZIP](https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880): 12/25 UTC, SHA-256 `77fa62b9757199bc856019e9ac1f79197b81318657e7ec701e694556b3135574`. `source-cluster.yaml`, `step_5_create_cluster.log`, `step_7_broker_check.log`, `step_9_backup.log`, `step_10_restore.log`의 필요한 부분을 발췌하고 표에서는 SQL 결과 행을 재배치했습니다. 식별자와 원본 경로 등 시연에 필요 없는 부분은 사용하지 않았습니다.
- [세 자동 실행 및 ZIP 검증](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623) / [60분 시험 보고](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965). 실행 후보와 관측된 결과만 인용하며, 자동 실행 1의 원본 검토는 메인테이너가 승인했으며, 60분 시험 원본 증거 검토 및 통합 출시 판단은 남아 있습니다. [원본 검토 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8116038453)

## 발표 확정 전 확인할 사항

- 최종 발표는 **2027년 1월 29일(금) 19:00–21:00**, 서울 역삼 MARU180 지하 1층입니다. 팀마다 질의응답을 포함해 20분이며, 발표 순서는 PPTX 제출 순서를 따릅니다. 주최 측 공개 일정은 처음에 데모데이를 1월 둘째 주로 안내했습니다. [Ship to Production 일정](https://cloudbro.ai/stp/apply)
- 내부 완료 목표는 **2027년 1월 24일 18:00**(검토한 PPTX, 발표자 메모, 예상 질문, 링크 확인, 전체 리허설), 제출 목표는 1월 25일, 주최 측 마감은 **1월 27일 23:59**입니다. 발표 언어와 제출 경로는 아직 주최 측에 확인해야 합니다. [발표 자료 마무리 이슈](https://github.com/cubrid-lab/showcase/issues/187)
- v0.1은 2026년 12월 16일에 standalone 클러스터로 범위를 줄였습니다. HA 연구의 핵심 관측과 한계를 본편과 발표자 메모에 유지하고, 본편에서는 아키텍처와 v0.1 구현 성과를 중심으로 설명합니다. v0.2는 연구 목표입니다. 공개 여부는 발표 전에 실제 결과로 고칩니다. [v0.1.0 릴리스 노트 초안](https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md)
- Operator 저장소에는 아직 공개 릴리스 Quick Start 문서가 없어서, 지금은 [고정 후보 재현 가이드](https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md)에 출시 전 문서라고 명시해 연결합니다. 공개된 standalone 설치 안내가 생기면 그 링크로 바꾸고 로그인 없이 열리는지 확인합니다.
- 2차까지의 결과는 시험 환경과 실행 범위를 유지해 인용합니다. 공개 후보의 커밋·이미지·시험 환경, 필수 결과와 메인테이너가 검토한 재현 기록은 확정된 근거가 생기면 발표에 반영합니다. [VM 시험 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122) · [공개 후보 검증](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126) · [재현 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127)
- 데모는 동일 후보 설치 → RW/RO SQL 확인 → S3 백업 → 새 클러스터 복원 → SQL 대조로 제한합니다. 슬라이드 18–20의 실제 로그 발췌와 SQL 대조를 영상 재생 실패 시 오프라인 대안으로 사용합니다. 최종 영상 제작 여부, 오프라인 재생 검증, PPTX 확정 및 발표 리허설은 아직 남아 있습니다. [최종 데모 준비](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128)

[시즌4 전체 발표 목록](../README.md)
