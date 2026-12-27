---
title: "CUBRID Kubernetes Operator — 3차 발표"
---

<OperatorSlide class="op-compact" section="빌더 시즌4 · 3차 발표">

<div class="op-cover">
  <BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator 아이콘" :height="74" />
  <h1 class="op-title">CUBRID Kubernetes Operator</h1>
  <p class="op-lead">Kubernetes에서 CUBRID를 설치하고, 백업하고, 새 클러스터로 복원합니다</p>
  <div class="op-meta"><b>CUBRID Lab</b><span>최영선 · 백경준 · 공동 메인테이너</span></div>
</div>

<OperatorFlow label="발표 흐름" :steps="[['프로젝트 배경'], ['v0.1 구성'], ['v0.1 검증'], ['다음 단계']]" />

</OperatorSlide>

<!--
[약 0:45]
저희는 Kubernetes에서 리소스 하나로 CUBRID 클러스터를 만들고, 백업을 새 클러스터로 복원해 SQL로 확인하는 Operator를 만들고 있습니다. 공식 Operator에서 출발해 첫 공개 버전인 v0.1이 무엇을 다루는지, 그리고 공개 전에 어떻게 검증하는지 보여드리겠습니다.
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<ChapterDivider number="01" title="프로젝트 배경" subtitle="공식 Operator 구조에서 출발해 v0.1이 풀 문제를 정합니다." />

</OperatorSlide>

<!--
[약 0:20]
공식 Operator가 배포를 어떻게 관리하는지 먼저 보고, v0.1이 풀려는 문제를 말씀드리겠습니다.
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<h1 class="op-title">공식 Operator와 Lab Operator의 구조 차이</h1>

<table class="op-comparison"><thead><tr><th>구분</th><th>공식 CUBRID Operator</th><th>CUBRID Lab v0.1</th></tr></thead><tbody>
<tr><td>선언형 리소스</td><td>CubridDB</td><td>CubridCluster, CubridBackup</td></tr>
<tr><td>DB 제어</td><td>StatefulSet 조정</td><td>StatefulSet 조정 + Instance Manager</td></tr>
<tr><td>SQL 접속</td><td>DB Pod 안 Broker와 Service</td><td>별도 Broker, -rw / -ro Service</td></tr>
<tr><td>이번 발표의 초점</td><td>CUBRID HA의 역할 선출·복제</td><td>Standalone 백업과 새 클러스터 복원</td></tr>
</tbody></table>

<p class="op-caption">설계와 이번 검증 범위의 비교입니다. 제품 간 안전성·성능 우위를 주장하지 않습니다. <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">공식 Broker 문서</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Lab v0.1 초안</a></p>

</OperatorSlide>

<!--
[약 1:15]
공식 Operator는 CubridDB를 통해 StatefulSet을 조정하고 DB Pod의 Broker를 서비스에 연결합니다. 엔진이 HA 역할 선출과 복제를 담당합니다. Lab 프로젝트는 별도 Broker와 DB 컨테이너 안의 Instance Manager를 사용하며 CubridBackup으로 백업을 요청합니다. 이번 버전은 단일 멤버에 집중합니다. 공식 제품의 백업 기능 부재나 성능 열위를 주장하는 표가 아닙니다. 2차 발표의 비교 시험은 부록에 원래 제약과 함께 남겨 두었습니다.
-->

---

<OperatorSlide class="op-compact" section="프로젝트 배경">

<h1 class="op-title">복원 기준은 백업 시점의 데이터입니다</h1>

<div class="op-timeline"><div><small>01 원본</small><b>커밋한 행</b><p>백업 시점까지 SQL 기록</p></div><div><small>02 백업</small><b>S3 객체</b><p>manifest 및 digest 확인</p></div><div><small>03 복원</small><b>새 standalone</b><p>새 클러스터에서 복원</p></div><div><small>04 검증</small><b>SQL 대조</b><p>백업 후 쓰기는 제외</p></div></div>

<p class="op-boundary"><b>한계:</b> 멤버·노드·볼륨 장애 시 DB는 중단됩니다. v0.1에는 자동 장애 조치가 없습니다.</p>

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">백업·복원 가이드</a></p>

</OperatorSlide>

<!--
[약 1:00]
v0.1에서 복구란 백업 시점으로 돌아가는 것입니다. 객체 무결성만 확인하는 것이 아니라 백업 시점의 키와 값을 SQL로 비교하고 이후 데이터가 없는지, 복원 클러스터에서 새 쓰기를 할 수 있는지 확인합니다. 모든 애플리케이션 데이터나 장애 이후 쓰기의 무손실을 보장하는 의미는 아닙니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 구성">

<ChapterDivider number="02" title="v0.1 구성" subtitle="멤버 하나인 standalone 클러스터와 백업·복원 경로를 보여줍니다." />

</OperatorSlide>

<!--
[약 0:20]
v0.1은 멤버 하나인 standalone 클러스터만 지원합니다. 이 장에서는 Operator가 무엇을 만들고, 앱의 SQL과 백업이 어디로 흐르는지 보겠습니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 구성">

<h1 class="op-title">단일 멤버를 관리하는 실제 아키텍처</h1>

<StandaloneArchitecture lang="ko" /><p class="op-caption">-ro는 같은 멤버를 읽고 쓰기는 -581로 거부합니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">운영 가이드</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">백업·복원</a></p>

</OperatorSlide>

<!--
[약 1:30]
CubridCluster와 CubridBackup을 관찰하는 Operator는 StatefulSet과 Broker, 클러스터별 IM 토큰을 관리합니다. Instance Manager는 사이드카가 아니라 CUBRID와 동일 DB 컨테이너에 있습니다. 애플리케이션은 -rw 또는 -ro 서비스로 별도 Broker를 통해 단일 DB에 연결합니다. Backup은 Instance Manager 작업으로 S3 호환 저장소에 기록하고, 복원 시 새 클러스터가 백업을 읽습니다. S3 저장소는 사용자가 준비합니다. 그림은 논리적 연결이며 실제 저장소 위치를 강제하지 않습니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 구성">

<h1 class="op-title">첫 실험 버전의 지원 범위</h1>

<table class="op-comparison"><thead><tr><th>지원 범위</th><th>검증 대상과 제한</th></tr></thead><tbody>
<tr><td>단일 멤버</td><td>CUBRID 11.4, linux/amd64 · Kubernetes 1.37 시험 대상</td></tr>
<tr><td>저장소</td><td>RWO · node-local 시험만, CSI·다중 영역 미검증</td></tr>
<tr><td>SQL·보안</td><td>-rw / -ro, Secret 기반 DBA 비밀번호 · 전송 암호화 없음</td></tr>
<tr><td>백업·복원</td><td>S3 호환 저장소, 새 클러스터만 · 자동 failover 없음</td></tr>
<tr><td>설치·삭제</td><td>기존 CubridCluster/HA가 없는 새 환경 · 기본 background 삭제</td></tr>
</tbody></table>

<p class="op-caption">실험적 v1alpha1 API. 기존 HA 환경에 덮어쓰면 안 됩니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">릴리스 노트 초안</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257">foreground 삭제 결함</a></p>

</OperatorSlide>

<!--
[약 1:15]
12월 16일 단일 멤버로 범위를 좁혔습니다. standalone installer는 HA의 신규 생성을 거부하지만 기존 객체의 reconciliation을 차단하지 않으므로 새 클러스터에만 설치합니다. 기존 HA에 적용하지 않습니다. 네트워크 정책은 CNI가 적용할 때만 유효하고 전송 암호화는 없습니다. 기본 Retain과 Delete 정책의 의미를 구분합니다. foreground 삭제 중 재생성 결함이 확인되어 기본 background 삭제를 사용하고 문제가 생기면 운영 가이드 절차를 따릅니다. 결함 자체는 해결되지 않았습니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<ChapterDivider number="03" title="v0.1 검증" subtitle="후보를 고정하고 문서대로 재현해 공개를 판단합니다." />

</OperatorSlide>

<!--
[약 0:20]
이제 무엇을 관측하면 통과인지 먼저 정하고, 고정한 후보를 문서대로 재현해 공개를 판단하는 과정을 말씀드리겠습니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<h1 class="op-title">실제 재현 로그로 보는 백업·복원</h1>

<div class="op-timeline"><div><small>설치</small><b>25–30초</b><p>원본 Ready</p></div><div><small>SQL / Pod 교체</small><b>13초</b><p>RW 쓰기, RO 읽기·쓰기 거부, PVC UID 유지</p></div><div><small>백업</small><b>11초</b><p>S3 manifest 완료</p></div><div><small>새 클러스터 복원</small><b>18–19초</b><p>복원 Ready</p></div></div>

<table class="op-comparison"><thead><tr><th>SQL 대조 (실행 1)</th><th>원본</th><th>복원 클러스터</th></tr></thead><tbody>
<tr><td>백업한 행 ID</td><td>1, 2</td><td>1, 2 (일치)</td></tr>
<tr><td>복원 후 추가 쓰기</td><td>원본 1, 2 유지</td><td>새 쓰기 성공</td></tr>
</tbody></table>

<p class="op-caption">12/25 자동 실행 3회의 관측값. 로그를 요약한 표이며 화면 시연·RTO 보장이 아닙니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321">실행 1</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8070399606">3회 기록</a></p>

</OperatorSlide>

<!--
[약 1:30]
12월 25일 동일 후보의 자동 재현 세 번을 실행했습니다. 표는 실제 로그에서 확인한 관측값입니다. 첫 실행에서 같은 두 행을 복원한 후 새 쓰기를 성공했고 원본은 그대로였습니다. 소스 Ready부터 복원까지의 시간은 각각 별개의 단계 관측값으로 운영 RTO나 성능 보장으로 비교하지 않습니다. 재현 화면 영상은 아직 확정하지 않았으며 이 장표 자체가 로그 기반의 발표 대안입니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<h1 class="op-title">고정 후보의 반복 실행과 60분 검증</h1>

<p class="op-kicker">자동 재현 · 12/25 · 같은 후보 · Linux/amd64 Kind</p>

<div class="final-metrics">
  <div><strong>33/33</strong><b>단계 통과</b><small>11단계 × 3회</small></div>
  <div><strong>3/3</strong><b>완료한 재현</b><small>별도 새 Kind 환경</small></div>
</div>

<p class="op-kicker">60분 SQL · 12/26 · 에이전트 보고, 원본 로그 검토 대기</p>

<div class="final-metrics">
  <div><strong>3,600</strong><b>응답 받은 커밋</b><small>모두 대조되었다고 보고</small></div>
  <div><strong>238/238</strong><b>읽기 확인</b><small>실패 0건으로 보고</small></div>
  <div><strong>0</strong><b>컨테이너 재시작</b><small>단일 노드·1회</small></div>
</div>

<p class="op-caption">후보 7bade1c3 · installer SHA-256 185503d0…e6ec0. 자동 ZIP 검증 완료, 메인테이너 승인 대기. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">재현 증거</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">60분 시험</a></p>

</OperatorSlide>

<style scoped>
.final-metrics { display: flex; gap: 26px; align-items: stretch; }
.final-metrics > div { flex: 1; display: grid; gap: 3px; border-top: 2px solid var(--blue); padding: 7px 0 2px; min-width: 0; }
.final-metrics strong { font-size: 36px; line-height: 1.1; font-weight: 820; color: var(--blue); font-variant-numeric: tabular-nums; }
.final-metrics b { font-size: 16px; line-height: 1.35; }
.final-metrics small { color: var(--muted); font-size: 13px; line-height: 1.3; }
</style>

<!--
[약 1:45]
후보 SHA 7bade1c3a3ab6ba5335613e0cd492fd3140016d5, 이미지 digest 두 개와 설치 파일 해시를 고정했습니다. 12월 24일 에이전트 리허설은 arm64였고 문서 결함 10개를 고쳤습니다. 별도 메인테이너 보조 실행도 arm64/Rosetta였으며 Step 0 미실행, Step 10 단계 전환을 직접 관찰하지 못했습니다. 12월 25일 자동 실행 세 번은 실제 ZIP과 로그, 해시를 검토한 33/33 단계입니다. 사람이 손으로 문서를 따른 독립 재현은 아닙니다. 12월 26일 에이전트 보고의 단일 60분 실행은 3600 커밋, 238 읽기 확인, 재시작 0, 3600행 복원 digest 일치를 기록했습니다. 원본 수동 로그와 메인테이너 검토는 남아 있습니다. 세 번의 짧은 실행과 한 번의 60분 시험은 서로 다른 증거이며 합산하지 않습니다.
-->

---

<OperatorSlide class="op-compact" section="v0.1 검증">

<h1 class="op-title">12월 27일 공개 판단: No-Go</h1>

<p class="op-lead">후보 유지 · #1269 문서 및 검증 보완 머지 완료 · 아직 출시 전</p>

<table class="op-comparison"><thead><tr><th>검토 항목</th><th>12/27 기준</th></tr></thead><tbody>
<tr><td>시험량 결정</td><td>3회 재현 + 60분 1회 기준 승인 (결과 승인 아님)</td></tr>
<tr><td>후보 근거 검토</td><td>메인테이너 #127 재현·#126 수동 원본 증거 검토 대기</td></tr>
<tr><td>보안 및 삭제 결함</td><td>최종 이미지 보안·foreground 잔여 위험 판단 대기</td></tr>
<tr><td>main CI</td><td>머지 후 E2E HA 재구축 1건 실패 · 원인/처리 판단 대기</td></tr>
<tr><td>공개 승인</td><td>설치·격리·인증 verifier 및 #94 최종 승인 대기</td></tr>
</tbody></table>

<p class="op-caption">12/27 기준. 발표 전 실제 결과로 갱신합니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94">공개 판단</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1269">문서 PR</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/52045614264/job/160924429979">main 실패 로그</a></p>

</OperatorSlide>

<!--
[약 1:15]
12월 26일 메인테이너는 요구 시험량을 정했지만 수행 결과를 승인하지 않았습니다. 자동 ZIP 검토와 60분 실행 보고는 공개 근거 후보입니다. 최종 이미지 보안(기존 upstream base OS 위험의 제한적 수용 제외) 및 실패 복원, 인증, 설치/격리 등의 원본 근거와 #1257 잔여 위험을 메인테이너가 검토해야 합니다. #1269는 머지되었지만 그 이후 main의 HA E2E에서 재구축 1건이 실패했습니다. 이는 고정 후보의 standalone 실패를 입증하지도, 그냥 무시할 근거도 아닙니다. 태그나 배포는 하지 않았습니다. #94의 최종 판단을 확인해 발표 직전 갱신합니다.
-->

---

<OperatorSlide class="op-compact" section="다음 단계">

<h1 class="op-title">v0.2는 HA와 장애 복구를 검증합니다</h1>

<div class="op-split"><div><h3 class="op-split-label">v0.1 · experimental</h3><ul class="op-list"><li>단일 DB 생성 및 접속</li><li>백업과 새 클러스터 복원</li><li>근거 검토 후 공개 판단</li></ul></div><div><h3 class="op-split-label">v0.2 · 연구 및 검증 목표</h3><ul class="op-list"><li>3멤버 HA 및 네트워크 분할 시 관리형 쓰기 차단</li><li>볼륨 손실 멤버 재구축과 비교 검증</li><li>VM 전원·네트워크 장애 시험</li></ul></div></div>

<p class="op-boundary"><b>원칙:</b> 관리형 쓰기 차단은 완전한 DB fencing을 뜻하지 않습니다. 기존 HA의 누락 행 관측과 실패 판정을 보존합니다.</p>

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2 마일스톤</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128">2차 피드백 및 데모</a></p>

</OperatorSlide>

<!--
[약 1:15]
v0.2에서는 세 멤버 HA, 네트워크 분할에서 새로운 연결과 기존 연결의 SQL 쓰기 차단, 볼륨 손실 뒤 재구축, VM 전원 및 네트워크 장애 검증이 목표입니다. 관리형 RW 경로의 차단은 DB 직접 연결을 모두 막는 fencing과 다릅니다. 과거 관측 시점에 성공 응답을 받은 ID가 새 primary에서 빠진 기록을 유지합니다. 후속 데이터 대조 없이 영구 유실을 단정하지 않고 zero data loss를 주장하지 않습니다.
-->

---

<OperatorSlide class="op-compact" section="질의응답">

<h1 class="op-title">질의응답</h1>
<OperatorFlow label="공개 근거" :steps="[['자동 재현과 메인테이너 검토'], ['이 정도면 공개해도 된다고 판단할까요?']]" />
<OperatorFlow label="복원 완료 판단" :steps="[['백업 복원 작업 완료'], ['어떤 SQL 결과를 보면 성공이라고 판단할까요?']]" />
<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">CUBRID Kubernetes Operator 프로젝트</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">고정 후보 재현 가이드 (출시 전)</a></p>

</OperatorSlide>

<!--
[질의응답 6분]
감사합니다. 데이터베이스 도구를 공개할 때 어떤 근거를 보고 판단하는지 운영 경험을 듣고 싶습니다.
예상 질문: 왜 HA가 아닌가? HA 연구의 미통과 조건 때문에 첫 버전 범위를 줄였습니다. 복원은 무손실인가? 백업 시점의 제어된 SQL 데이터만 일치하는지 검증했고 이후 커밋의 보존은 보장하지 않습니다. 출시되었나? 발표 직전 #94에서 확인된 실제 결론만 답합니다. 자동 재현이 사람이 따라한 시험인가? 아니며 실제 메인테이너 증거 검토와 구분합니다.
-->

---

<OperatorSlide class="op-compact" section="부록 · HA 연구 기록">

<h1 class="op-title">두 번째 장애 뒤 쓰기 복구가 달랐습니다</h1>
<OperatorFlow label="공식 Operator" :steps="[['첫 번째 강제 삭제', '쓰기 재개'], ['두 번째 강제 삭제', '쓰기 서버 재선출 미관측'], ['31분 뒤 시험 종료', '쓰기 미재개']]" />
<OperatorFlow label="CUBRID Lab Operator" :steps="[['첫 번째 강제 삭제', '공식 쪽보다 쓰기 중단이 길었음'], ['두 번째 강제 삭제', '새 쓰기 서버 선출'], ['쓰기 재개', 'SQL 성공 응답 확인', 'project']]" />

<p class="op-caption">과거 HA 비교 1건(공식 이미지 태그 가변). 일반적 우위나 v0.1 공개 근거가 아닙니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">시험 기록</a></p>

</OperatorSlide>

<!--
[약 1:30]
첫 번째 강제 삭제에서는 Lab 쪽의 중단이 더 길었습니다. 두 번째 강제 삭제 뒤에는 Lab 쪽에서 새 쓰기 서버가 선출되었고 SQL 쓰기가 재개됐습니다. 공식 Operator 쪽은 31분 뒤 시험을 정리할 때까지 새 쓰기 서버 선출과 쓰기 재개를 관측하지 못했습니다. 이 결과는 해당 시험 구성과 실행에 한정됩니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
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
<p class="op-caption">과거 분할 시험의 별개 관측에서 성공 응답 ID 13건(11/17), 최대 73건이 새 primary에 없었습니다. 영구 유실을 입증하지 않습니다. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6965740005">데이터 대조 기록</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6951669544">13건 기록</a> · 모두 2차까지의 HA 시험 기록이며, v0.1 공개 근거가 아닙니다.</p>

</OperatorSlide>

<!--
[부록, 질문이 나올 때만]
Kind에서는 재구축 요청부터 완료까지 40.2초, 모든 행을 대조하기까지 48.9초가 걸렸습니다. 당시 시간 기준이 설정되지 않아 판정은 보류됐습니다. 네트워크 분할에서는 관리형 쓰기 경로가 닫힌 뒤 성공한 쓰기가 관측되지 않았습니다. 새 클러스터 복원은 11월 21일 TCP 방식으로 다시 실행한 세 건이 통과했습니다. 전원 차단 시험에서는 꺼진 노드에 Kubernetes out-of-service 표시를 한 때부터 첫 쓰기 성공 응답까지 26–38초였습니다. 시간이나 데이터 조건을 충족하지 못해 해당 세 실행의 전체 판정은 모두 실패였습니다. 이 결과는 모두 HA 시험 기록이라 v0.1 공개 근거로 쓰지 않고, 연구 기록으로 남깁니다.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/118#issuecomment-7094428389
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6949042526
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1076#issuecomment-7058670146
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1003#issuecomment-7020479542
-->
