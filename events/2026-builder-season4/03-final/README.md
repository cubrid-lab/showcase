# 빌더 시즌4 3차 발표 · CUBRID Kubernetes Operator

[한국어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.ko.md)과 [영어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.en.md)은 각각 본편 15장(표지와 질의응답 포함)으로 구성했습니다. 장별 발표자 메모의 발화 목표 합계는 13분 40초이며, 장표 전환과 질의응답을 포함한 20분은 실제 리허설에서 확인해야 합니다. [미리보기와 출력 방법](../../../presentation/decks/2026-builder-season4/03-final/README.md)을 참고하세요.

## 발표 구성

1. **프로젝트 배경과 설계(1–3장)**: Pod 복구와 DB 복구의 차이, 공식 Operator와 Lab Operator의 관리·접속 구조를 설명합니다.
2. **빌더 시즌의 개발과 HA 연구(4–7장)**: 1·2차의 개발 결과, 11월 VM 비교 시험, 승인된 행의 미반영 사례와 쓰기 격리의 한계를 연결하여 12월 16일 standalone 우선 결정을 설명합니다. HA 관측값은 과거 시험 조건에 한정하며 v0.1 기능으로 소개하지 않습니다.
3. **v0.1 구현과 재현 데모(8–12장)**: 단일 멤버 아키텍처, CubridCluster/CubridBackup, 실제 자동 실행 1의 설치 YAML·RW/RO 로그·백업·복원 상태·SQL 행 대조를 보여 줍니다. 라이브 화면 녹화가 아닌 공개 실행 로그 발췌이며, 생략한 YAML 및 오류 메시지를 표시합니다.
4. **검증 결과·로드맵·질의응답(13–15장)**: 동일 후보 세 번의 자동 실행(33/33 단계)과 별도 60분 시험의 에이전트 보고를 구분합니다. 12월 27일 기준 출시 전이며 메인테이너 검토는 보류 상태입니다. v0.2 연구 목표와 현재 한계를 설명하고 질문을 받습니다.

## 시연 근거

- [자동 실행 1](https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321) / [원본 증거 ZIP](https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880): 12/25 UTC, SHA-256 `77fa62b9757199bc856019e9ac1f79197b81318657e7ec701e694556b3135574`. `source-cluster.yaml`, `step_5_create_cluster.log`, `step_7_broker_check.log`, `step_9_backup.log`, `step_10_restore.log`의 필요한 부분을 발췌하고 표에서는 SQL 결과 행을 재배치했습니다. 식별자와 원본 경로 등 시연에 필요 없는 부분은 사용하지 않았습니다.
- [세 자동 실행 및 ZIP 검증](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623) / [60분 시험 보고](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965). 실행 후보와 관측된 결과만 인용하며, 60분 시험 원본 증거의 메인테이너 검토는 남아 있습니다.

## 발표 확정 전 확인할 사항

- 최종 발표는 **2027년 1월 29일(금) 19:00–21:00**, 서울 역삼 MARU180 지하 1층입니다. 팀마다 질의응답을 포함해 20분이며, 발표 순서는 PPTX 제출 순서를 따릅니다. 주최 측 공개 일정은 처음에 데모데이를 1월 둘째 주로 안내했습니다. [Ship to Production 일정](https://cloudbro.ai/stp/apply)
- 내부 완료 목표는 **2027년 1월 24일 18:00**(검토한 PPTX, 발표자 메모, 예상 질문, 링크 확인, 전체 리허설), 제출 목표는 1월 25일, 주최 측 마감은 **1월 27일 23:59**입니다. 발표 언어와 제출 경로는 아직 주최 측에 확인해야 합니다. [발표 자료 마무리 이슈](https://github.com/cubrid-lab/showcase/issues/187)
- v0.1은 2026년 12월 16일에 standalone 클러스터로 범위를 줄였습니다. HA 연구의 결과와 한계를 본편에서 설명하되 v0.1 기능으로 주장하지 않습니다. v0.2는 연구 목표입니다. 공개 여부는 발표 전에 실제 결과로 고칩니다. [v0.1.0 릴리스 노트 초안](https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md)
- Operator 저장소에는 아직 공개 릴리스 Quick Start 문서가 없어서, 지금은 [고정 후보 재현 가이드](https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md)에 출시 전 문서라고 명시해 연결합니다. 공개된 standalone 설치 안내가 생기면 그 링크로 바꾸고 로그인 없이 열리는지 확인합니다.
- 2차까지의 결과는 시험 환경과 실행 범위를 유지해 인용합니다. 공개 후보의 커밋·이미지·시험 환경, 필수 결과와 메인테이너가 검토한 재현 기록은 확정된 근거가 생기면 발표에 반영합니다. [VM 시험 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122) · [공개 후보 검증](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126) · [재현 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127)
- 데모는 동일 후보 설치 → RW/RO SQL 확인 → S3 백업 → 새 클러스터 복원 → SQL 대조로 제한합니다. 슬라이드 10–12의 실제 로그 발췌와 SQL 대조를 영상 재생 실패 시 오프라인 대안으로 사용합니다. 최종 영상 제작 여부, 오프라인 재생 검증, PPTX 확정 및 발표 리허설은 아직 남아 있습니다. [최종 데모 준비](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128)

[시즌4 전체 발표 목록](../README.md)
