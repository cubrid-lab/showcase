# 빌더 시즌4 3차 발표 · CUBRID Kubernetes Operator

[한국어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.ko.md)과 [영어 발표 원본](../../../presentation/decks/2026-builder-season4/03-final/slides.en.md)은 각각 다이어그램 중심의 13장 초안이며, 장별 발표자 메모를 포함합니다. [미리보기와 출력 방법](../../../presentation/decks/2026-builder-season4/03-final/README.md)을 참고하세요.

## 발표 구성

1. **프로젝트 배경**은 공식 Operator의 배포·접속 구조와 두 차례 장애 시험에서 관측한 차이를 설명합니다. 이어 쓰기 재개를 안전하게 판단하고 복구한 데이터를 확인한다는 문제를 제시합니다.
2. **Lab Operator 아키텍처**는 앱의 SQL 경로와 Operator의 제어 경로를 구분합니다. 쓰기 격리와 재개, 볼륨 손실 뒤 재구축, 새 클러스터로의 복원을 각각 흐름도로 보여줍니다.
3. **시나리오 기반 개발**은 시험 전에 통과 기준을 정하고 Kind와 VM에서 SQL·시간·데이터 근거를 수집하는 과정을 설명합니다. 2차까지의 관측 결과를 제시한 뒤 공개 후보에서 반복할 시험을 정리합니다.

## 발표 확정 전 확인할 사항

- 주최 측 공개 일정은 데모데이를 **2027년 1월 둘째 주**로 안내합니다. 정확한 발표일, 발표 시간과 제출 형식은 팀 공지로 확인합니다. [Ship to Production 일정](https://cloudbro.ai/stp/apply)
- 2차까지의 결과는 시험 환경과 실행 범위를 유지해 인용합니다. 공개 후보의 커밋·이미지·시험 환경, 필수 결과와 독립 재현 기록은 확정된 근거가 생기면 발표에 반영합니다. [VM 시험 기록](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122) · [공개 후보 검증](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126) · [독립 재현](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127)
- 데모에서 사용할 화면과 기록은 같은 시험 근거와 연결합니다. [최종 데모 준비](https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128)

[시즌4 전체 발표 목록](../README.md)
