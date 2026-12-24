---
title: "CUBRID Kubernetes Operator — 3차 발표"
---

<OperatorSlide class="op-compact" section="빌더 시즌4 · 3차 발표 초안">

<div class="op-cover">
  <BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator 아이콘" :height="74" />
  <h1 class="op-title">CUBRID Kubernetes Operator</h1>
  <p class="op-lead">DB 서버에 장애가 나면 언제 다시 써도 될까요?</p>
  <div class="op-meta"><b>CUBRID Lab</b><span>최영선 · 백경준 · 공동 메인테이너</span></div>
</div>

<OperatorFlow label="발표 흐름" :steps="[['프로젝트 배경'], ['우리 아키텍처'], ['시나리오 기반 개발']]" />

</OperatorSlide>

<!--
저희는 Kubernetes에서 CUBRID를 운영할 때 DB 서버에 장애가 나면 쓰기를 언제 다시 열어도 되는지 확인하고 있습니다. 공식 Operator에서 시작해 저희가 풀려는 문제와 구조, 시나리오로 기능을 검증한 방법을 말씀드리겠습니다.
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<ChapterDivider number="01" title="프로젝트 배경" subtitle="공식 Operator 구조에서 출발해 쓰기 복구 문제를 살펴봅니다." />
<OperatorFlow label="이 장에서 볼 내용" :steps="[['공식 구조'], ['장애 관측'], ['해결할 문제']]" />

</OperatorSlide>

<!--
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
저희가 풀려는 문제는 운영자가 쓰기를 다시 열 수 있는 시점을 판단하는 일입니다. 불확실한 동안 관리하는 쓰기 연결을 닫고, 안전 근거를 확인한 뒤 엽니다. 재구축과 복원은 SQL로 데이터를 확인할 때까지 검증 범위에 포함합니다.
-->

---

<OperatorSlide class="op-compact" section="우리 아키텍처">

<ChapterDivider number="02" title="우리 아키텍처" subtitle="SQL이 흐르는 경로와 이를 제어하는 경로를 나눠 보여줍니다." />
<OperatorFlow label="구성 요소" :steps="[['Operator', '클러스터 제어'], ['Instance Manager', '멤버 상태와 작업'], ['쓰기용 Broker', '앱의 쓰기 경로']]" />

</OperatorSlide>

<!--
다음 그림에서 앱의 SQL이 지나가는 곳과 Operator가 조정하는 곳을 구분해 보겠습니다.
-->

---

<OperatorSlide class="op-compact" section="우리 아키텍처">

<h1 class="op-title">Operator가 쓰기 경로를 조정합니다</h1>
<OperatorFlow label="멤버 관찰" :steps="[['Operator', '모든 멤버의 역할을 조회', 'project'], ['Instance Manager', 'DB 컨테이너 내부에서 상태 조회'], ['CUBRID 멤버', '현재 역할·복제 상태', 'engine']]" />
<OperatorFlow label="쓰기 차단 제어" :steps="[['Operator', '쓰기 서버를 확정할 수 없음', 'project'], ['쓰기용 Broker Deployment', '복제본 수를 0으로 조정']]" />
<OperatorFlow label="앱의 SQL 경로" :steps="[['앱'], ['Kubernetes Service'], ['쓰기용 Broker'], ['CUBRID HA', '쓰기 서버 선출·복제', 'engine']]" />

<p class="op-caption">HA 멤버 관찰과 쓰기 차단은 <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> 목표입니다. v0.1은 멤버 하나인 standalone 클러스터만 지원합니다.</p>

</OperatorSlide>

<!--
Operator는 DB 컨테이너 안에 있는 Instance Manager에 요청해 각 멤버의 역할을 확인합니다. 불확실하면 별도 쓰기용 Broker Deployment의 복제본 수를 0으로 줄여 앱의 관리형 쓰기 경로를 닫습니다. 실제 SQL은 Service와 Broker를 거칩니다. 쓰기 서버 선출과 데이터 복제는 CUBRID HA가 수행합니다. 이 HA 제어는 v0.2 목표이고, v0.1에는 들어가지 않습니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128
-->

---

<OperatorSlide class="op-compact" section="우리 아키텍처">

<h1 class="op-title">쓰기 재개와 데이터 복구에는 각각 확인이 필요합니다</h1>
<OperatorFlow label="장애 뒤 쓰기 재개" :steps="[['쓰기 차단', '새 연결과 기존 연결 종료'], ['안전 근거 확인', '쓰기 서버와 다른 멤버의 상태 확인', 'project'], ['경로 열기', '첫 SQL 쓰기 성공 확인']]" />
<OperatorFlow label="볼륨을 잃은 멤버 재구축" :steps="[['운영자 승인', '대상 멤버 확인'], ['현재 쓰기 서버 백업', '승인한 멤버에 적용', 'storage'], ['복제 멤버로 합류', '데이터 확인']]" />
<OperatorFlow label="새 클러스터로 복원" :steps="[['검증할 백업 선택', '', 'storage'], ['새 클러스터에 복원'], ['SQL 데이터 대조']]" />

<p class="op-caption">v0.1에 들어가는 것은 standalone 백업과 새 클러스터 복원입니다. 쓰기 재개와 멤버 재구축은 <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> 목표입니다.</p>

</OperatorSlide>

<!--
쓰기 경로를 닫은 뒤 새 연결과 기존 연결 양쪽에서 쓰기가 멈췄는지 확인합니다. 서버 역할에 대한 안전 근거가 갖춰져야 경로를 엽니다. 볼륨을 잃은 멤버는 운영자가 대상을 확인한 뒤 현재 쓰기 서버의 백업으로 재구축합니다. 새 클러스터 복원은 별도 흐름으로 확인하며 복원 데이터는 SQL로 대조합니다. 이 가운데 v0.1에 들어가는 것은 standalone 클러스터의 백업과 새 클러스터 복원입니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128
-->

---

<OperatorSlide class="op-compact" section="시나리오 기반 개발">

<ChapterDivider number="03" title="시나리오 기반 개발" subtitle="시나리오마다 통과 기준을 정하고 SQL 결과로 판정합니다." />
<OperatorFlow label="검증 흐름" :steps="[['시나리오 정의'], ['시험 실행'], ['근거로 판정']]" />

</OperatorSlide>

<!--
이제 실제로 장애를 내고 무엇을 관측하면 통과인지 정한 방법과, 이전 시험에서 확인한 결과를 말씀드리겠습니다.
-->

---

<OperatorSlide class="op-compact" section="시나리오 기반 개발">

<h1 class="op-title">기능을 만들기 전에 통과 기준을 정합니다</h1>
<OperatorFlow label="개발과 검증" :steps="[['기대 동작 정의', '예: 차단 후 쓰기 성공 0건'], ['Kind 자동 시험', '코드 변경마다 빠르게 확인'], ['VM 랩 시험', '전원 차단과 네트워크 장애 재현'], ['같은 후보로 반복', '커밋·이미지·환경을 고정', 'project']]" />
<OperatorFlow label="시험 근거" :steps="[['장애 전 SQL', '성공 응답을 받은 쓰기 기록'], ['장애 시각과 경로 상태', '차단·재개 시점 기록'], ['복구 후 SQL', '남은 행을 대조해 판정']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126">공개 후보 검증 기준</a></p>

</OperatorSlide>

<!--
먼저 장애와 기대 동작을 정의합니다. 예를 들어 관리형 쓰기 경로를 닫은 뒤에는 성공 응답이 없어야 합니다. Kind는 코드 변경을 빠르게 확인하고, VM 랩에서는 전원과 네트워크 장애를 재현합니다. 복구 뒤에는 장애 전 성공 응답을 기록한 행과 실제 데이터를 대조합니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126
-->

---

<OperatorSlide class="op-compact" section="시나리오 기반 개발">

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
Kind에서는 재구축 요청부터 완료까지 40.2초, 모든 행을 대조하기까지 48.9초가 걸렸습니다. 당시 시간 기준이 설정되지 않아 판정은 보류됐습니다. 네트워크 분할에서는 관리형 쓰기 경로가 닫힌 뒤 성공한 쓰기가 관측되지 않았습니다. 새 클러스터 복원은 11월 21일 TCP 방식으로 다시 실행한 세 건이 통과했습니다. 전원 차단 시험에서는 꺼진 노드에 Kubernetes out-of-service 표시를 한 때부터 첫 쓰기 성공 응답까지 26–38초였습니다. 시간이나 데이터 조건을 충족하지 못해 해당 세 실행의 전체 판정은 모두 실패였습니다. 이 결과는 모두 HA 시험 기록이라 v0.1 공개 근거로 쓰지 않고, 연구 기록으로 남깁니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/118#issuecomment-7094428389
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6949042526
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1076#issuecomment-7058670146
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1003#issuecomment-7020479542
-->

---

<OperatorSlide class="op-compact" section="시나리오 기반 개발">

<h1 class="op-title">v0.1은 standalone 클러스터로 범위를 줄였습니다</h1>
<OperatorFlow label="v0.1에 들어가는 것" :steps="[['멤버 하나', 'standalone CUBRID 11.4'], ['관리형 쓰기·읽기 Service', '-rw와 -ro, -ro는 쓰기 거부'], ['백업과 새 클러스터 복원', 'S3 호환 저장소', 'storage'], ['인증·보존·상태', 'Secret 비밀번호, 삭제 시 데이터 보존', 'project']]" />
<OperatorFlow label="공개 판단" :steps="[['후보 고정', '커밋·이미지·설치 파일 해시'], ['메인테이너 직접 재현', '문서대로 설치·백업·복원'], ['남은 점검', '업로드 중단, 권한, 이미지 보안'], ['Go/No-Go', '근거가 빠지면 공개 보류', 'project']]" />

<p class="op-caption">2026년 12월 24일 기준 공개 전입니다. 발표 전에 결과로 고칩니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">v0.1.0 릴리스 노트 초안</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127">재현</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94">공개 판단</a></p>

</OperatorSlide>

<!--
12월 16일에 v0.1 범위를 멤버 하나인 standalone 클러스터로 줄였습니다. HA 시험에서 아직 통과하지 못한 조건이 남아 있었기 때문입니다. v0.1에는 생성·삭제와 SQL 확인, 쓰기용과 읽기 전용 Service, 백업과 새 클러스터 복원, Secret 기반 비밀번호, 삭제할 때의 데이터 보존, 상태 표시가 들어갑니다. 공개 여부는 고정한 후보를 메인테이너가 문서대로 직접 재현하고, 남은 보안·권한 점검을 마친 뒤 Go/No-Go로 정합니다. 근거가 빠지면 공개하지 않습니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94
-->

---

<OperatorSlide class="op-compact" section="다음 단계">

<h1 class="op-title">HA와 장애 복구는 v0.2에서 이어갑니다</h1>
<OperatorFlow label="v0.2 목표" :steps="[['멤버 세 개 HA', '쓰기 서버 하나와 복제 멤버 둘'], ['쓰기 경로 차단', '네트워크 분할에서도 검증'], ['볼륨 손실 멤버 재구축', '', 'storage'], ['VM 랩 장애 검증', '전원·네트워크·노드 장애', 'project']]" />
<OperatorFlow label="지금 알려진 한계" :steps="[['데이터 유실 0 주장 없음', 'HA 장애 조치에서 확인된 쓰기 유실 기록 보존'], ['멤버 하나', '멤버·노드·볼륨이 멈추면 DB도 멈춤'], ['복원은 새 클러스터로만', '']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2 마일스톤</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1035">장애 조치 중 쓰기 유실</a></p>

</OperatorSlide>

<!--
HA와 장애 복구는 v0.2에서 다시 검증합니다. 멤버 세 개 구성, 네트워크 분할에서의 쓰기 경로 차단, 볼륨을 잃은 멤버의 재구축, VM 랩의 전원·네트워크 장애 시험이 대상입니다. 데이터 유실이 없다고 주장하지 않습니다. HA 장애 조치에서 성공 응답을 받은 쓰기가 사라진 기록이 있고, 그대로 남겨 둡니다. v0.1은 멤버가 하나라 그 멤버나 노드, 볼륨이 멈추면 데이터베이스도 멈추고, 복원은 새 클러스터로만 합니다.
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
감사합니다. 장애 뒤 쓰기 재개를 판단할 때 어떤 증거를 확인하는지, 백업 복원 결과를 어떻게 검증하는지 운영 경험을 듣고 싶습니다.
-->
