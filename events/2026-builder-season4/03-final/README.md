# 빌더 시즌4 3차 발표 · CUBRID Kubernetes Operator

[한국어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.ko.md)과 [영어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.en.md)은 각각 구조도·비교표·검증 결과를 포함한 본문 13장과 부록 4장으로 되어 있고, 장별 발표자 메모와 슬라이드별 예상 시간(본문 약 12분, 질의응답 6분)을 포함합니다. [미리보기와 출력 방법](../../../presentation/decks/2026-builder-season4/03-final/README.md)을 참고하세요.

## 발표 구성

1. **프로젝트 배경**은 공식 Operator와 Lab Operator의 배포·접속 구조를 비교하고, v0.1이 풀 문제를 제시합니다. 멤버가 하나인 v0.1의 복구는 백업을 새 클러스터로 복원하고 SQL로 데이터를 확인하는 것이고, 장애 뒤 쓰기 재개 판단은 v0.2의 HA 문제로 둡니다.
2. **v0.1 구성**은 멤버 하나인 standalone 클러스터에서 Operator가 만드는 것, 앱의 SQL 경로, 백업과 새 클러스터 복원 경로를 보여주고, v0.1의 범위와 한계를 정리합니다.
3. **v0.1 검증**은 백업 시점의 SQL 대조, 고정 후보의 실제 자동 재현 3회(33/33단계), 별도 에이전트 60분 시험 보고와 공개 판단을 설명합니다. 12월 27일 기준 공개 승인은 No-Go이며, 검토 대기인 근거를 통과로 바꾸지 않습니다.
4. **다음 단계**는 v0.2에서 이어갈 HA와 장애 복구 검증, 지금 알려진 한계를 보여줍니다.
5. **부록**에는 공식 Operator와의 강제 삭제 비교, HA 쓰기 경로 구조, 쓰기 재개와 재구축 흐름, 2차까지의 HA 시험 결과를 연구 기록으로 둡니다. 질문이 나올 때만 씁니다.

## 발표 확정 전 확인할 사항

- 최종 발표는 **2027년 1월 29일(금) 19:00–21:00**, 서울 역삼 MARU180 지하 1층입니다. 팀마다 질의응답을 포함해 20분이며, 발표 순서는 PPTX 제출 순서를 따릅니다. 주최 측 공개 일정은 처음에 데모데이를 1월 둘째 주로 안내했습니다. [Ship to Production 일정](https://cloudbro.ai/stp/apply)
- 내부 완료 목표는 **2027년 1월 24일 18:00**(검토한 PPTX, 발표자 메모, 예상 질문, 링크 확인, 전체 리허설), 제출 목표는 1월 25일, 주최 측 마감은 **1월 27일 23:59**입니다. 발표 언어와 제출 경로는 아직 주최 측에 확인해야 합니다. [발표 자료 마무리 이슈](https://github.com/cubrid-lab/showcase/issues/187)
- v0.1은 2026년 12월 16일에 standalone 클러스터로 범위를 줄였습니다. 발표 본문은 v0.1을 중심으로 하고 HA 기능은 v0.2 목표와 부록으로 표기합니다. 공개 여부는 발표 전에 실제 결과로 고칩니다. [v0.1.0 릴리스 노트 초안](https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md)
- Operator 저장소에는 아직 공개 릴리스 Quick Start 문서가 없어서, 지금은 [고정 후보 재현 가이드](https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md)에 출시 전 문서라고 명시해 연결합니다. 공개된 standalone 설치 안내가 생기면 그 링크로 바꾸고 로그인 없이 열리는지 확인합니다.
- 2차까지의 결과는 시험 환경과 실행 범위를 유지해 인용합니다. 공개 후보의 커밋·이미지·시험 환경, 필수 결과와 메인테이너가 검토한 재현 기록은 확정된 근거가 생기면 발표에 반영합니다. [VM 시험 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122) · [공개 후보 검증](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126) · [재현 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127)
- 데모는 동일 후보 설치 → RW/RO SQL 확인 → S3 백업 → 새 클러스터 복원 → SQL 대조로 제한합니다. 슬라이드 9의 실제 로그 요약을 영상 재생 실패 시 대안으로 사용합니다. 최종 영상 제작 여부, 오프라인 재생 검증, PPTX 확정 및 발표 리허설은 아직 남아 있습니다. [최종 데모 준비](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128)

[시즌4 전체 발표 목록](../README.md)
