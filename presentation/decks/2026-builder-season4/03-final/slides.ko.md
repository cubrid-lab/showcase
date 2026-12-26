---
title: "CUBRID Kubernetes Operator — 3차 발표"
---

<OperatorSlide class="op-compact" section="빌더 시즌4 · 3차 발표">

<div class="op-cover">
  <BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator 아이콘" :height="74" />
  <h1 class="op-title">CUBRID Kubernetes Operator</h1>
  <p class="op-lead">DB 서버에 장애가 나면 언제 다시 써도 될까요?</p>
  <div class="op-meta"><b>CUBRID Lab</b><span>최영선 · 백경준 · 공동 메인테이너</span></div>
</div>

<OperatorFlow label="발표 흐름" :steps="[['프로젝트 배경'], ['v0.1 구성'], ['v0.1 검증']]" />

</OperatorSlide>

<!--
[약 0:45]
저희는 Kubernetes에서 CUBRID를 운영할 때 DB 서버에 장애가 나면 쓰기를 언제 다시 열어도 되는지 확인하고 있습니다. 공식 Operator에서 시작해 저희가 풀려는 문제를 말씀드리고, 첫 공개 버전인 v0.1의 구성과 이를 검증한 방법을 보여드리겠습니다.
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<ChapterDivider number="01" title="프로젝트 배경" subtitle="공식 Operator 구조에서 출발해 쓰기 복구 문제를 살펴봅니다." />
<OperatorFlow label="이 장에서 볼 내용" :steps="[['공식 구조'], ['장애 관측'], ['해결할 문제']]" />

</OperatorSlide>

<!--
[약 0:20]
공식 Operator가 배포를 어떻게 관리하는지 먼저 보여드리겠습니다. 그리고 같은 조건에서 두 번 장애를 냈을 때 어떤 일이 있었는지 설명하겠습니다.
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<h1 class="op-title">공식 Operator는 CUBRID 배포를 관리합니다</h1>
<OperatorFlow label="배포 경로" :steps="[['CubridDB', 'Kubernetes에 원하는 구성을 선언'], ['공식 Operator', 'StatefulSet을 조정', 'project'], ['DB Pod', 'Broker와 CUBRID 실행']]" />
<OperatorFlow label="SQL 연결 경로" :steps="[['앱', 'SQL 연결'], ['Broker Service', 'Broker가 준비된 Pod로 연결'], ['DB Pod의 Broker', 'SQL 요청 전달'], ['CUBRID HA', '쓰기 서버 선출·복제', 'engine']]" />

<p class="op-caption"><a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">공식 Broker Endpoint 문서</a></p>

</OperatorSlide>

<!--
[약 1:15]
CubridDB 설정을 바탕으로 컨트롤러가 StatefulSet을 조정합니다. BrokerEndpoint 컨트롤러는 각 Pod의 Broker가 준비됐는지 확인해 Service의 연결 대상을 관리합니다. DB 서버의 역할 결정과 복제는 CUBRID HA가 담당합니다.
https://github.com/CUBRID/cubrid-operator/blob/develop/internal/controller/cubriddb_controller.go
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<h1 class="op-title">두 번째 장애 뒤 쓰기 복구가 달랐습니다</h1>
<OperatorFlow label="공식 Operator" :steps="[['첫 번째 강제 삭제', '쓰기 재개'], ['두 번째 강제 삭제', '쓰기 서버 재선출 미관측'], ['31분 뒤 시험 종료', '쓰기 미재개']]" />
<OperatorFlow label="CUBRID Lab Operator" :steps="[['첫 번째 강제 삭제', '공식 쪽보다 쓰기 중단이 길었음'], ['두 번째 강제 삭제', '새 쓰기 서버 선출'], ['쓰기 재개', 'SQL 성공 응답 확인', 'project']]" />

<p class="op-caption">같은 시험 환경에서 강제 삭제를 두 번 실행한 사례입니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">시험 기록</a></p>

</OperatorSlide>

<!--
[약 1:30]
첫 번째 강제 삭제에서는 Lab 쪽의 중단이 더 길었습니다. 두 번째 강제 삭제 뒤에는 Lab 쪽에서 새 쓰기 서버가 선출되었고 SQL 쓰기가 재개됐습니다. 공식 Operator 쪽은 31분 뒤 시험을 정리할 때까지 새 쓰기 서버 선출과 쓰기 재개를 관측하지 못했습니다. 이 결과는 해당 시험 구성과 실행에 한정됩니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<h1 class="op-title">장애 뒤 앱은 언제 다시 써도 될까요?</h1>
<OperatorFlow label="쓰기를 안전하게 재개하는 순서" :steps="[['쓰기 서버가 불확실', '장애 직후 멤버의 상태가 다를 수 있음'], ['관리하는 쓰기 경로 차단', '새 연결과 기존 연결을 모두 끊음', 'project'], ['다시 열 근거 확인', '안전 조건 확인 뒤 쓰기 재개']]" />
<OperatorFlow label="데이터 복구가 필요한 경우" :steps="[['데이터 볼륨 손실 또는 클러스터 교체'], ['백업으로 재구축 또는 새 클러스터 복원', '', 'storage'], ['SQL로 데이터 확인']]" />

</OperatorSlide>

<!--
[약 1:00]
저희가 풀려는 문제는 운영자가 쓰기를 다시 열 수 있는 시점을 판단하는 일입니다. 불확실한 동안 관리하는 쓰기 연결을 닫고, 안전 근거를 확인한 뒤 엽니다. 재구축과 복원은 SQL로 데이터를 확인할 때까지 검증 범위에 포함합니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 구성">

<ChapterDivider number="02" title="v0.1 구성" subtitle="멤버 하나인 standalone 클러스터와 백업·복원 경로를 보여줍니다." />
<OperatorFlow label="구성 요소" :steps="[['Operator', '클러스터 제어'], ['Instance Manager', '멤버 상태와 백업 작업'], ['Broker Service', '앱의 SQL 경로']]" />

</OperatorSlide>

<!--
[약 0:20]
v0.1은 멤버 하나인 standalone 클러스터만 지원합니다. 이 장에서는 Operator가 무엇을 만들고, 앱의 SQL과 백업이 어디로 흐르는지 보겠습니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 구성">

<h1 class="op-title">Operator가 멤버와 접속 경로를 만듭니다</h1>
<OperatorFlow label="클러스터 제어" :steps="[['CubridCluster', '멤버 하나를 선언'], ['Operator', 'StatefulSet·Broker·토큰 Secret 생성', 'project'], ['DB Pod', 'CUBRID와 Instance Manager', 'engine']]" />
<OperatorFlow label="앱의 SQL 경로" :steps="[['앱'], ['-rw Service', '쓰기와 읽기'], ['Broker'], ['CUBRID 멤버', '서버 하나', 'engine']]" />
<OperatorFlow label="백업과 복원" :steps="[['CubridBackup', '백업 요청'], ['Instance Manager', 'S3 호환 저장소로 업로드', 'storage'], ['새 클러스터', '백업으로 복원 뒤 SQL로 대조']]" />

<p class="op-caption">-ro Service는 같은 서버를 읽고 쓰기는 -581로 거부합니다. HA 멤버 관찰과 쓰기 차단은 <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> 목표이며, 구조는 부록에 있습니다.</p>

</OperatorSlide>

<!--
[약 1:30]
CubridCluster에 멤버 하나를 선언하면 Operator가 StatefulSet과 Broker, Instance Manager 토큰 Secret을 만듭니다. DB Pod 안에서는 CUBRID와 Instance Manager가 함께 돕니다. 앱은 -rw Service와 Broker를 거쳐 SQL을 보냅니다. -ro Service는 같은 서버를 읽고, 쓰기는 -581로 거부합니다. 백업은 Instance Manager가 S3 호환 저장소로 올리고, 복원은 항상 새 클러스터로 한 뒤 SQL로 데이터를 대조합니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->

---

<OperatorSlide class="op-compact" section="v0.1 구성">

<h1 class="op-title">v0.1은 standalone 클러스터로 범위를 줄였습니다</h1>
<OperatorFlow label="v0.1에 들어가는 것" :steps="[['멤버 하나', 'standalone CUBRID 11.4'], ['관리형 쓰기·읽기 Service', '-rw와 -ro, -ro는 쓰기 거부'], ['백업과 새 클러스터 복원', 'S3 호환 저장소', 'storage'], ['인증·보존·상태', 'Secret 비밀번호, 삭제 시 데이터 보존', 'project']]" />
<OperatorFlow label="v0.1의 한계" :steps="[['멤버 하나', '멤버·노드·볼륨이 멈추면 DB도 멈춤'], ['복원은 새 클러스터로만'], ['standalone 설치 프로필', 'HA 클러스터 생성 요청은 거부']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">v0.1.0 릴리스 노트 초안</a></p>

</OperatorSlide>

<!--
[약 1:15]
12월 16일에 v0.1 범위를 멤버 하나인 standalone 클러스터로 줄였습니다. HA 시험에서 아직 통과하지 못한 조건이 남아 있었기 때문입니다. v0.1에는 생성·삭제와 SQL 확인, 쓰기용과 읽기 전용 Service, 백업과 새 클러스터 복원, Secret 기반 비밀번호, 삭제할 때의 데이터 보존, 상태 표시가 들어갑니다. 멤버가 하나라 그 멤버나 노드, 볼륨이 멈추면 데이터베이스도 멈추고, 복원은 새 클러스터로만 합니다. standalone 설치 프로필로 설치하면 HA 클러스터를 만드는 요청은 API 서버가 거부합니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<ChapterDivider number="03" title="v0.1 검증" subtitle="후보를 고정하고 문서대로 재현해 공개를 판단합니다." />
<OperatorFlow label="검증 흐름" :steps="[['후보 고정'], ['문서대로 재현'], ['공개 판단']]" />

</OperatorSlide>

<!--
[약 0:20]
이제 무엇을 관측하면 통과인지 먼저 정하고, 고정한 후보를 문서대로 재현해 공개를 판단하는 과정을 말씀드리겠습니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<h1 class="op-title">기능을 만들기 전에 통과 기준을 정합니다</h1>
<OperatorFlow label="개발과 검증" :steps="[['기대 동작 정의', '예: 차단 후 쓰기 성공 0건'], ['Kind 자동 시험', '코드 변경마다 빠르게 확인'], ['VM 랩 시험', '전원 차단과 네트워크 장애 재현'], ['같은 후보로 반복', '커밋·이미지·환경을 고정', 'project']]" />
<OperatorFlow label="시험 근거" :steps="[['장애 전 SQL', '성공 응답을 받은 쓰기 기록'], ['장애 시각과 경로 상태', '차단·재개 시점 기록'], ['복구 후 SQL', '남은 행을 대조해 판정']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126">공개 후보 검증 기준</a></p>

</OperatorSlide>

<!--
[약 1:15]
먼저 장애와 기대 동작을 정의합니다. 예를 들어 관리형 쓰기 경로를 닫은 뒤에는 성공 응답이 없어야 합니다. Kind는 코드 변경을 빠르게 확인하고, VM 랩에서는 전원과 네트워크 장애를 재현합니다. 복구 뒤에는 장애 전 성공 응답을 기록한 행과 실제 데이터를 대조합니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<h1 class="op-title">고정한 후보를 문서만 보고 재현합니다</h1>
<OperatorFlow label="재현 절차" :steps="[['후보 고정', '커밋·이미지 digest·설치 파일 해시'], ['설치', '해시가 같을 때만 적용'], ['SQL과 Broker 확인', '-rw 쓰기, -ro 거부'], ['백업과 복원', '새 클러스터에서 행 대조', 'storage']]" />
<OperatorFlow label="문서 리허설" :steps="[['새 세션 에이전트', '문서만 보고 0–11단계 실행'], ['전 단계 통과', 'arm64 Kind, 독립 재현 아님'], ['문서 결함 10개 수정', '변수 누락·대기 조건·역할 표기', 'project']]" />

<p class="op-caption">12월 25일 결정: 고정한 후보의 자동 재현을 메인테이너가 검토한 기록이 공개 근거입니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127">재현 기록</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1263">문서 수정 PR</a></p>

</OperatorSlide>

<!--
[약 2:00]
공개 후보는 커밋, 이미지 digest, 설치 파일 해시로 고정합니다. 재현하는 사람은 문서만 보고 설치 파일 해시를 대조한 뒤 설치하고, SQL과 Broker 경로를 확인하고, 백업을 새 클러스터에 복원해 행을 대조합니다. 12월 24일에는 새 세션의 에이전트가 문서만 보고 0단계부터 11단계까지 돌렸고 모두 통과했습니다. 다만 arm64 Kind에서 돌린 에이전트 실행이라 독립 재현으로 치지 않습니다. 이 리허설에서 정의되지 않은 변수, 빠진 대기 조건, standalone의 역할 표기 같은 문서 결함 10개를 찾아 고쳤습니다. 메인테이너가 에이전트와 함께 문서대로 돌린 실행에서는 설치 가이드가 standalone 프로필을 빠뜨린 결함도 찾아 고쳤습니다. 12월 25일에는 공개 근거를 정했습니다. 고정한 후보를 자동 재현 워크플로로 돌리고, 메인테이너가 그 보고서와 로그를 검토한 기록입니다. 자동 실행은 세 번 모두 전 단계를 통과했습니다. 사람이 문서를 손으로 따라 한 재현은 아니어서, 릴리스 노트에 그 점을 밝힙니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1263
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<h1 class="op-title">공개 여부는 근거로 정합니다</h1>
<OperatorFlow label="공개 판단" :steps="[['후보 고정', '커밋·이미지·설치 파일 해시'], ['자동 재현과 검토', '메인테이너가 보고서·로그 검토'], ['추가 점검', '부하·인증·실패한 복원·이미지'], ['Go/No-Go', '근거가 빠지면 공개 보류', 'project']]" />
<OperatorFlow label="12월 26일 기준 남은 것" :steps="[['재현 검토 기록', '메인테이너가 #127에 기록'], ['시간 기준', '60분 실행 한 번으로 충분한지'], ['이미지 보안', '최종 이미지 검토'], ['공개 승인', '라벨·첫 배포·태그']]" />

<p class="op-caption">2026년 12월 26일 체크포인트는 No-Go(후보 유지)입니다. 발표 전에 결과로 고칩니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127">재현</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94">공개 판단</a></p>

</OperatorSlide>

<!--
[약 1:00]
공개 여부는 고정한 후보의 자동 재현을 메인테이너가 검토하고, 추가 점검을 마친 뒤 Go/No-Go로 정합니다. 12월 26일 에이전트 실행에서는 60분 연속 SQL 부하 동안 커밋 3600건이 모두 남았고, 새 클러스터로 복원한 테이블이 원본과 같았습니다. DBA 비밀번호는 맞는 값만 통과했고, 실패한 복원에서는 엔진이 시작되지 않았습니다. 에이전트 실행이라 이것만으로 통과한 조건은 없고, 그날 체크포인트는 No-Go입니다. 메인테이너의 재현 검토 기록, 60분 한 번으로 충분한지에 대한 판단, 최종 이미지 보안 검토, 공개 승인이 남았습니다. 근거가 빠지면 공개하지 않습니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94
-->

---

<OperatorSlide class="op-compact" section="다음 단계">

<h1 class="op-title">HA와 장애 복구는 v0.2에서 이어갑니다</h1>
<OperatorFlow label="v0.2 목표" :steps="[['멤버 세 개 HA', '쓰기 서버 하나와 복제 멤버 둘'], ['쓰기 경로 차단', '네트워크 분할에서도 검증'], ['볼륨 손실 멤버 재구축', '', 'storage'], ['VM 랩 장애 검증', '전원·네트워크·노드 장애', 'project']]" />
<OperatorFlow label="v0.2도 같은 방식으로 판단" :steps="[['데이터 유실이 없다고 주장하지 않음', 'HA 장애 조치의 쓰기 유실 기록 보존'], ['후보 고정과 문서 재현', 'v0.1과 같은 절차'], ['Go/No-Go', '근거가 빠지면 공개 보류', 'project']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2 마일스톤</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1035">장애 조치 중 쓰기 유실</a> · 2차까지의 HA 시험 결과는 부록에 있습니다.</p>

</OperatorSlide>

<!--
[약 1:15]
HA와 장애 복구는 v0.2에서 다시 검증합니다. 멤버 세 개 구성, 네트워크 분할에서의 쓰기 경로 차단, 볼륨을 잃은 멤버의 재구축, VM 랩의 전원·네트워크 장애 시험이 대상입니다. 데이터 유실이 없다고 주장하지 않습니다. HA 장애 조치에서 성공 응답을 받은 쓰기가 사라진 기록이 있고, 그대로 남겨 둡니다. v0.2도 v0.1처럼 후보를 고정하고 문서대로 재현한 뒤 Go/No-Go로 공개를 정합니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1035
-->

---

<OperatorSlide class="op-compact" section="질의응답">

<h1 class="op-title">질의응답</h1>
<OperatorFlow label="쓰기 재개 판단" :steps="[['쓰기 경로가 차단된 상태'], ['어떤 근거가 있어야 다시 써도 될까요?']]" />
<OperatorFlow label="복원 완료 판단" :steps="[['백업 복원 작업 완료'], ['어떤 SQL 결과를 보면 성공이라고 판단할까요?']]" />
<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">CUBRID Kubernetes Operator 프로젝트</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator#a-minimal-example-not-for-production">최소 설치 예시</a></p>

</OperatorSlide>

<!--
[질의응답 6분]
감사합니다. 장애 뒤 쓰기 재개를 판단할 때 어떤 증거를 확인하는지, 백업 복원 결과를 어떻게 검증하는지 운영 경험을 듣고 싶습니다.
-->

---

<OperatorSlide class="op-compact" section="부록 · HA 연구 기록">

<h1 class="op-title">Operator가 쓰기 경로를 조정합니다</h1>
<OperatorFlow label="멤버 관찰" :steps="[['Operator', '모든 멤버의 역할을 조회', 'project'], ['Instance Manager', 'DB 컨테이너 내부에서 상태 조회'], ['CUBRID 멤버', '현재 역할·복제 상태', 'engine']]" />
<OperatorFlow label="쓰기 차단 제어" :steps="[['Operator', '쓰기 서버를 확정할 수 없음', 'project'], ['쓰기용 Broker Deployment', '복제본 수를 0으로 조정']]" />
<OperatorFlow label="앱의 SQL 경로" :steps="[['앱'], ['Kubernetes Service'], ['쓰기용 Broker'], ['CUBRID HA', '쓰기 서버 선출·복제', 'engine']]" />

<p class="op-caption">HA 멤버 관찰과 쓰기 차단은 <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> 목표입니다. v0.1은 멤버 하나인 standalone 클러스터만 지원합니다.</p>

</OperatorSlide>

<!--
[부록, 질문이 나올 때만]
Operator는 DB 컨테이너 안에 있는 Instance Manager에 요청해 각 멤버의 역할을 확인합니다. 불확실하면 별도 쓰기용 Broker Deployment의 복제본 수를 0으로 줄여 앱의 관리형 쓰기 경로를 닫습니다. 실제 SQL은 Service와 Broker를 거칩니다. 쓰기 서버 선출과 데이터 복제는 CUBRID HA가 수행합니다. 이 HA 제어는 v0.2 목표이고, v0.1에는 들어가지 않습니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128
-->

---

<OperatorSlide class="op-compact" section="부록 · HA 연구 기록">

<h1 class="op-title">쓰기 재개와 데이터 복구에는 각각 확인이 필요합니다</h1>
<OperatorFlow label="장애 뒤 쓰기 재개" :steps="[['쓰기 차단', '새 연결과 기존 연결 종료'], ['안전 근거 확인', '쓰기 서버와 다른 멤버의 상태 확인', 'project'], ['경로 열기', '첫 SQL 쓰기 성공 확인']]" />
<OperatorFlow label="볼륨을 잃은 멤버 재구축" :steps="[['운영자 승인', '대상 멤버 확인'], ['현재 쓰기 서버 백업', '승인한 멤버에 적용', 'storage'], ['복제 멤버로 합류', '데이터 확인']]" />
<OperatorFlow label="새 클러스터로 복원" :steps="[['검증할 백업 선택', '', 'storage'], ['새 클러스터에 복원'], ['SQL 데이터 대조']]" />

<p class="op-caption">v0.1에 들어가는 것은 standalone 백업과 새 클러스터 복원입니다. 쓰기 재개와 멤버 재구축은 <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> 목표입니다.</p>

</OperatorSlide>

<!--
[부록, 질문이 나올 때만]
쓰기 경로를 닫은 뒤 새 연결과 기존 연결 양쪽에서 쓰기가 멈췄는지 확인합니다. 서버 역할에 대한 안전 근거가 갖춰져야 경로를 엽니다. 볼륨을 잃은 멤버는 운영자가 대상을 확인한 뒤 현재 쓰기 서버의 백업으로 재구축합니다. 새 클러스터 복원은 별도 흐름으로 확인하며 복원 데이터는 SQL로 대조합니다. 이 가운데 v0.1에 들어가는 것은 standalone 클러스터의 백업과 새 클러스터 복원입니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128
-->

---

<OperatorSlide class="op-compact" section="부록 · HA 연구 기록">

<h1 class="op-title">시나리오마다 관측값과 판정을 남겼습니다</h1>
<div class="op-two">
  <OperatorFlow label="Kind · 볼륨 재구축" :steps="[['복구 완료', '40.2초'], ['행 확인 완료', '48.9초 · 판정 보류']]" />
  <OperatorFlow label="VM · 네트워크 분할" :steps="[['쓰기 경로 차단'], ['차단 후 성공 0건', '관측한 실행 기준', 'project']]" />
</div>
<div class="op-two">
  <OperatorFlow label="VM · 새 클러스터 복원" :steps="[['복원 뒤 행 대조'], ['3회 통과', '11월 21일 TCP 재시험', 'project']]" />
  <OperatorFlow label="VM · 전원 차단" :steps="[['노드를 서비스 제외로 표시'], ['첫 쓰기까지 26–38초', '3회 측정 · 전체 판정 실패']]" />
</div>
<p class="op-caption">네트워크 분할에서는 차단 전 성공 응답을 받은 쓰기가 새 쓰기 서버에 최대 73건 없었습니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6965740005">데이터 대조 기록</a> · 모두 2차까지의 HA 시험 기록이며, v0.1 공개 근거가 아닙니다.</p>

</OperatorSlide>

<!--
[부록, 질문이 나올 때만]
Kind에서는 재구축 요청부터 완료까지 40.2초, 모든 행을 대조하기까지 48.9초가 걸렸습니다. 당시 시간 기준이 설정되지 않아 판정은 보류됐습니다. 네트워크 분할에서는 관리형 쓰기 경로가 닫힌 뒤 성공한 쓰기가 관측되지 않았습니다. 새 클러스터 복원은 11월 21일 TCP 방식으로 다시 실행한 세 건이 통과했습니다. 전원 차단 시험에서는 꺼진 노드에 Kubernetes out-of-service 표시를 한 때부터 첫 쓰기 성공 응답까지 26–38초였습니다. 시간이나 데이터 조건을 충족하지 못해 해당 세 실행의 전체 판정은 모두 실패였습니다. 이 결과는 모두 HA 시험 기록이라 v0.1 공개 근거로 쓰지 않고, 연구 기록으로 남깁니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/118#issuecomment-7094428389
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6949042526
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1076#issuecomment-7058670146
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1003#issuecomment-7020479542
-->
