---
title: "CUBRID Kubernetes Operator — 최종 발표"
---

<OperatorSlide class="final-talk" section="프로젝트">

<div class="final-hero"><section><p class="op-kicker">빌더 시즌4 최종 발표</p><h1>CUBRID Kubernetes<br>Operator</h1><p class="final-sub">Kubernetes에서 CUBRID 데이터베이스를 운영하는 오픈소스 Operator</p><p class="final-team"><b>CUBRID Lab</b><br>최영선, 백경준 / 공동 메인테이너</p></section><BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator" :height="184" /></div>

</OperatorSlide>

<!--
[25초]
안녕하세요. CUBRID Lab 최영선, 백경준입니다. 오늘은 DB 장애 이후 무엇을 확인해야 하는지에서 출발해, 저희가 왜 다른 운영 구조를 설계했고 첫 번째 버전에서 어디까지 구현했는지 말씀드리겠습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->

---

<OperatorSlide class="final-talk final-tight" section="목차">

<h1 class="final-title">목차</h1><div class="final-agenda"><div class="agenda-row"><span class="agenda-index">01</span><b>프로젝트 소개</b><span class="agenda-pages">3</span></div><div class="agenda-row"><span class="agenda-index">02</span><b>해결하려는 문제</b><span class="agenda-pages">4–5</span></div><div class="agenda-row"><span class="agenda-index">03</span><b>기존·제안 아키텍처 및 설계 이유</b><span class="agenda-pages">6–13</span></div><div class="agenda-row"><span class="agenda-index">04</span><b>운영 시나리오 기반 개발</b><span class="agenda-pages">14–15</span></div><div class="agenda-row"><span class="agenda-index">05</span><b>v0.1 구현·데모·검증 결과</b><span class="agenda-pages">16–22</span></div><div class="agenda-row"><span class="agenda-index">06</span><b>향후 계획</b><span class="agenda-pages">23–24</span></div><div class="agenda-row"><span class="agenda-index">07</span><b>질의응답</b><span class="agenda-pages">25</span></div></div>

</OperatorSlide>

<!--
[10초]
프로젝트 소개와 문제 정의를 시작으로, 두 아키텍처와 설계 이유, 개발 방법, v0.1 구현 및 검증, 향후 계획을 말씀드리겠습니다.
-->

---

<OperatorSlide class="final-talk" section="프로젝트 소개">

<h1 class="final-title">CUBRID Kubernetes Operator</h1><p class="final-sub">CUBRID는 관계형 데이터베이스입니다. Operator는 DB 설정과 운영 작업을 자동으로 조정합니다</p><div class="final-path project-flow"><div class="node">사용자<small>원하는 DB 설정과 작업 요청</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Operator<small>설정에 맞춰 DB 구성 및 작업 관리</small></div><span class="arr" aria-hidden="true">→</span><div class="node">CUBRID<small>설치·접속·백업·복원</small></div></div><div class="final-columns"><section class="final-panel neutral"><h3>프로젝트 목표</h3><p>설치 이후에도 DB 작업의 상태를 추적하고, 장애와 복원 후 SQL(데이터 읽기·쓰기)과 실제 데이터로 확인하는 것이 목표입니다.</p></section><section class="final-panel"><h3>대상 사용자</h3><p>CUBRID를 Kubernetes에 도입하는 플랫폼 엔지니어와 데이터베이스 관리자(DBA)</p></section></div><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">프로젝트 README</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 발표</a></p>

</OperatorSlide>

<!--
[35초]
CUBRID는 관계형 데이터베이스입니다. Operator는 사용자가 선언한 DB 구성을 실제 Kubernetes 리소스로 조정하는 컨트롤러입니다. 설치 이후 접속, 백업과 복원에 이르기까지 운영 작업을 조정하고 결과를 확인하는 것이 목표입니다. 독립 오픈소스 프로젝트이며 공식 CUBRID Operator를 대체한다고 주장하지 않습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->

---

<OperatorSlide class="final-talk final-tight" section="해결하려는 문제">

<h1 class="final-title">Pod가 복구되면 DB도 복구된 걸까?</h1><p class="final-sub">예시: 주문 서비스의 DB Pod(Kubernetes 실행 단위)가 종료됐습니다</p><div class="final-path incident-flow"><div class="node incident-loss">DB Pod 종료<small>주문 처리 중단 가능</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Pod 재생성<small>기존 데이터 디스크 재연결</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Pod Ready<small>Pod 준비 상태 정상</small></div></div><div class="final-columns incident-checks"><section class="final-panel neutral"><h3>플랫폼 운영자</h3><ul class="final-list"><li>Pod가 다시 실행되는가?</li><li>데이터 디스크가 연결되고 Pod가 준비되었는가?</li></ul></section><section class="final-panel "><h3>DB 운영자</h3><ul class="final-list"><li>SQL로 주문을 다시 저장할 수 있는가?</li><li>장애 전 저장 완료된 주문이 남아 있는가?</li></ul></section></div><p class="final-bottom">서비스를 다시 열려면 Pod 상태뿐 아니라 SQL과 데이터도 확인해야 합니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 발표 문제 정의</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">운영 시나리오</a></p>

</OperatorSlide>

<!--
[40초]
예를 들어 주문 서비스에서 DB Pod가 갑자기 종료됐다고 가정해 보겠습니다. Kubernetes가 Pod를 재생성하고 기존 볼륨을 연결해서 Ready를 표시할 수 있습니다. 그렇지만 주문을 다시 받을 수 있는지, 종료 직전에 정상 응답했던 주문이 남아 있는지는 별도로 확인해야 합니다. HA 환경이면 어느 멤버가 쓰기를 받아도 안전한지도 판단해야 합니다. 이 예시는 실제 장애 사례를 주장하는 것이 아니라 우리가 검증하던 운영 요구사항입니다. 첫 버전에서는 단일 DB에서 SQL 접속과 데이터 보존 및 복원부터 확인합니다.

출처:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
-->

---

<OperatorSlide class="final-talk final-tight" section="해결하려는 문제">

<h1 class="final-title">운영자가 마주하는 다섯 가지 질문</h1><table class="final-compare-table problem-map"><thead><tr><th style="width:27%">운영 상황</th><th style="width:40%">운영자의 질문</th><th style="width:33%">우리가 선택한 접근</th></tr></thead><tbody><tr><th>DB Pod 재생성</th><td>장애 전 저장한 데이터가 남아 있고 SQL이 동작하는가?</td><td>SQL 실행 및 데이터 대조</td></tr><tr><th>접속 중계기(Broker) 설정</th><td>DB Pod를 교체하지 않고 접속 설정을 바꿀 수 있는가?</td><td>독립 Broker 배포</td></tr><tr><th>DB 관리 작업</th><td>응답이 끊겨도 백업 명령의 실행 상태를 알 수 있는가?</td><td>DB 관리 API (Instance Manager)</td></tr><tr><th>백업에서 복원</th><td>원본을 건드리지 않고 실제 복원 결과를 확인할 수 있는가?</td><td>별도 클러스터 복원</td></tr><tr><th>고가용성(HA) 장애</th><td>어느 DB에 써야 할지 불확실하면 쓰기를 멈추고 복구할 수 있는가?</td><td>쓰기 격리 및 복구 검증<br><span class="problem-future">향후 HA 목표</span></td></tr></tbody></table><p class="final-source">출처: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 발표</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">운영 시나리오</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md">Broker 설계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md">관리 API 설계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md">복원 설계</a></p>

</OperatorSlide>

<!--
[45초]
이 질문은 공식 Operator에 기능이 없다고 주장하는 것이 아닙니다. 우리 프로젝트에서 각 운영 상황을 어떤 단위와 방식으로 풀지 정한 요구사항입니다. 접속 설정은 DB에서 분리하고, 관리 작업은 작업 ID로 추적하며, 복원은 원본을 보존한 채 검증합니다. Pod 장애의 SQL과 데이터 확인은 v0.1의 시험 기준으로 삼았습니다. HA 장애 대응은 별도의 연구와 검증이 필요한 다음 목표입니다. 이제 두 아키텍처가 이 문제에 어떻게 접근하는지 비교하겠습니다.

출처:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md
-->

---

<OperatorSlide class="final-talk final-tight" section="기존 아키텍처">

<h1 class="final-title">공식 CUBRID Operator의 구조</h1><p class="final-sub">DB Pod 안에 DB 엔진, 접속 중계기(Broker), 관리 도구(CMS)를 함께 배치합니다</p><StandaloneArchitecture lang="ko" variant="official" /><p class="final-bottom">DB Pod 단위로 SQL 접속과 DB 관리 기능을 제공합니다. PVC는 데이터 저장 공간을 요청하는 리소스입니다.</p><p class="final-source">출처: <a href="https://github.com/CUBRID/cubrid-operator">https://github.com/CUBRID/cubrid-operator</a> / <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">공식 Broker 문서</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 발표 구조 비교</a></p>

</OperatorSlide>

<!--
[45초]
공식 CUBRID Operator는 HA 상태 조회, 스토리지 관리와 백업 기능을 제공합니다. 애플리케이션 SQL은 Broker Service를 거쳐 DB Pod 안의 Broker로 전달됩니다. Operator는 동일 Pod 안의 CMS API와 Pod 내부 명령 실행을 통해 관리합니다. 도식은 각 HA 멤버의 논리적 구조를 설명합니다. 기능 부재 또는 일반적 성능 저하를 주장하지 않습니다.

출처:
https://github.com/CUBRID/cubrid-operator
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->

---

<OperatorSlide class="final-talk final-tight" section="우리 아키텍처">

<h1 class="final-title">우리는 DB 관리와 SQL 접속을 분리했습니다</h1><p class="final-sub">RW(읽기·쓰기)와 RO(읽기 전용) Broker를 분리하고 Instance Manager가 DB를 관리합니다</p><StandaloneArchitecture lang="ko" variant="lab" /><p class="final-bottom">Broker는 별도 배포하고 DB 작업은 Instance Manager에 요청합니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">https://github.com/cubrid-lab/cubrid-kubernetes-operator</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">운영 가이드</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">백업·복원</a></p>

</OperatorSlide>

<!--
[45초]
DB Pod 안에는 CUBRID 11.4와 Instance Manager가 같이 있습니다. RW와 RO Broker는 별도 Deployment로 구성되어 각각 Service를 제공합니다. 두 접속 경로 모두 standalone DB 하나로 연결합니다. Operator는 IM API로 상태와 관리 작업을 요청하고 Broker 및 StatefulSet을 조정합니다. 백업 파일을 S3 호환 객체 저장소로 저장하고 새 클러스터를 복원합니다. SQL은 Operator를 통과하지 않습니다. Broker를 분리했다고 해서 단일 DB 장애가 자동 복구되거나 접속이 무중단이라는 뜻은 아닙니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->

---

<OperatorSlide class="final-talk final-tight" section="우리 아키텍처">

<h1 class="final-title">공식 Operator와 Lab의 설계 차이</h1><table class="final-compare-table"><thead><tr><th style="width:14%">항목</th><th style="width:24%">공식 Operator</th><th style="width:28%">Lab Operator</th><th style="width:34%">Lab에서 얻는 이점</th></tr></thead><tbody><tr><th>배포</th><td>DB Pod 내 Broker</td><td>별도 Broker Deployment</td><td>DB를 유지하며 Broker 설정 변경</td></tr><tr><th>SQL 접속</th><td>여러 Broker 설정 및 접속 가능 주소 관리</td><td>RW/RO Broker 및 Service 분리</td><td>RW/RO 접속 계층을 독립 운영</td></tr><tr><th>DB 관리</th><td>CMS API, Pod 내부 명령</td><td>Instance Manager API</td><td>인증 API로 DB 상태와 작업 추적</td></tr><tr><th>백업</th><td>BackupDB 요청 및 예약 백업</td><td>CubridBackup 요청, S3 저장소</td><td>복원할 백업 파일과 검증 정보 추적</td></tr></tbody></table><p class="final-bottom">운영 단위와 관리 방식의 차이입니다. 성능이나 가용성의 우열을 뜻하지 않습니다.</p><p class="final-source">출처: <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/api-reference.en.md">공식 API</a> / <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">Broker Endpoint</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 구조 비교</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">v0.1 재현 가이드</a></p>

</OperatorSlide>

<!--
[35초]
공식 Operator도 여러 Broker 설정(spec.broker[]), 준비된 Broker 엔드포인트 제어, BackupDB CR 및 예약 백업을 제공합니다. 비교는 기능 유무가 아닌 관리 경계와 소유권입니다. Lab은 접속 계층을 DB와 분리하여 배포 단위를 나누고, IM API와 백업 매니페스트로 작업·산출물을 추적합니다. 공식 HA 구성과 Lab standalone의 성능이나 가용성을 직접 비교하지 않습니다.

출처:
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/api-reference.en.md
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk final-tight" section="설계 선택 / Broker">

<h1 class="final-title">Broker 설정 변경 범위를 줄이는 방법</h1><p class="final-sub">접속 설정을 바꿀 때 DB Pod를 유지할 수 있도록 배포 단위를 분리했습니다</p><div class="final-path"><div class="node ">RW / RO Service<small>33000 / 33001</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Broker Deployment<small>ACCESS_MODE=RW / RO</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">CUBRID DB<small>안정적인 멤버 DNS</small></div></div><div class="final-detail"><section><h3>배포 단위</h3><p>Broker 설정이 바뀌면 Broker만 새로 배포할 수 있습니다. DB Pod는 유지합니다.</p></section><section><h3>접속 제어</h3><p>읽기·쓰기와 읽기 전용 접속을 구분합니다. 향후 HA에서도 Broker가 쓰기 대상을 선택하도록 설계했습니다.</p></section></div><p class="final-bottom">고려 사항: RW/RO 각 2개 Pod 추가 운영, Broker 교체 시 세션 종료 가능. 두 경로는 동일 DB에 연결됩니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md">Broker 분리 설계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md">Broker 동작 시험</a></p>

</OperatorSlide>

<!--
[45초]
DB Pod에 Broker를 넣는 구조도 가능하지만, Lab은 접속 계층의 롤아웃 단위를 분리했습니다. 향후 HA에서도 Operator가 master 라벨을 전환하는 방식에 쓰기 경로를 의존시키지 않고 CUBRID Broker의 고유 선택 기능을 사용하는 것이 설계 의도입니다. Standalone에서는 두 Broker가 하나의 DB를 사용하며 읽기 전용 모드의 쓰기 거부는 -581로 확인했습니다. Broker 교체 중 기존 세션은 끊길 수 있고 새 구성 요소의 관리 비용도 생깁니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md
-->

---

<OperatorSlide class="final-talk final-tight" section="설계 선택 / Instance Manager">

<h1 class="final-title">DB 관리 작업의 상태를 추적하는 방법</h1><p class="final-sub">DB 시작·백업·복원 명령은 CUBRID가 실행되는 환경을 사용해야 합니다</p><div class="final-path"><div class="node ">Operator<small>요청 및 상태 조정</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Instance Manager<small>토큰 인증 HTTP API</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">로컬 CUBRID<small>server · backupdb · restoredb</small></div></div><div class="final-detail"><section><h3>같은 컨테이너</h3><p>DB와 같은 컨테이너에서 CUBRID 설치 경로, 실행 환경과 데이터 디스크를 공유합니다. 별도 설치가 필요 없습니다.</p></section><section><h3>작업 추적</h3><p>같은 요청을 식별하는 키와 작업 ID로 결과를 디스크에 기록합니다. 재시도할 때 API로 이전 작업 상태를 확인합니다.</p></section></div><p class="final-bottom">고려 사항: 별도 이미지와 인증 API 유지보수 필요. Pod 내부 직접 명령 없이 관리하며, v0.1 HTTP 전송은 암호화되지 않습니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md">Instance Manager 설계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md">관리 API 동작 시험</a></p>

</OperatorSlide>

<!--
[45초]
프로세스만 볼 수 있는 sidecar에서는 CUBRID CLI에 필요한 설치, 환경, 파일시스템을 공유하기 어렵습니다. DB와 같은 컨테이너의 Instance Manager가 명령을 수행하고 Controller는 인증된 API를 호출합니다. 긴 작업은 202와 작업 ID로 응답하고 완료 상태를 조회합니다. 요청 응답이 유실되어도 기록으로 작업을 확인합니다. PVC 결과 기록은 실행 상태 추적이며 모든 장애에서 무조건 성공하는 보장은 아닙니다. v0.1의 IM HTTP 전송은 암호화되지 않습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md
-->

---

<OperatorSlide class="final-talk final-tight" section="설계 선택 / 백업·복원">

<h1 class="final-title">원본 DB를 보존하면서 복원을 확인하는 방법</h1><p class="final-sub">CUBRID 동작을 직접 시험하고 복원 안전 조건을 정했습니다</p><div class="final-path"><div class="node ">CubridBackup<small>Full backup</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3<small>백업 파일 저장 후 검증 목록 기록</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">새 CubridCluster<small>빈 데이터 디스크에 복원</small></div></div><div class="final-detail"><section><h3>설계 이유</h3><p>CUBRID 복원 명령(restoredb -u)이 이미 존재하는 DB를 덮어쓸 수 있음을 시험에서 확인했습니다.</p></section><section><h3>안전 조건</h3><p>복원할 백업을 manifestUri로 지정하고 파일 크기와 해시를 확인합니다. 기존 DB가 있는 곳에는 복원하지 않습니다.</p></section></div><p class="final-bottom">원본 DB는 유지하고 SQL로 복원 데이터를 확인합니다. 고려 사항: 새 PVC와 별도 복원 환경 필요.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0007-backup-execution.md">백업 설계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md">복원 설계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md">복원 동작 시험</a></p>

</OperatorSlide>

<!--
[45초]
백업은 데이터와 설정을 이미 가진 IM에서 실행합니다. S3에 데이터 파일을 먼저 업로드한 다음 매니페스트를 기록하며, 복원 시 URI와 메타데이터, 파일 크기와 체크섬을 확인합니다. POC-11에서 CUBRID restoredb -u를 기존 DB에 재실행했더니 명령이 거부 없이 덮어쓰기를 수행했습니다. 그래서 새 클러스터의 빈 PVC에서 시작하고 기존 DB나 불명확한 데이터를 복원 대상으로 삼지 않는 보호 조건을 마련했습니다. 예약 백업과 in-place 복원은 v0.1 범위에 없습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0007-backup-execution.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md
-->

---

<OperatorSlide class="final-talk final-tight" section="우리 아키텍처">

<h1 class="final-title">v0.1 실제 Kubernetes 배포 구조</h1><StandaloneDeployment lang="ko" /><p class="final-bottom">앱의 읽기·쓰기와 읽기 전용 요청은 각각 Broker를 거쳐 같은 단일 DB로 전달됩니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/topology.md">System topology</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/broker.go">Broker Controller</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridcluster_controller.go">Cluster Controller</a></p>

</OperatorSlide>

<!--
[55초]
이름은 demo 클러스터의 실제 이름 규칙 예시입니다. API Server에 CubridCluster와 CubridBackup이 있고 Operator Manager는 두 Controller를 실행합니다. Kubernetes가 StatefulSet과 Deployment의 Pod를 만들고, Service가 준비된 Broker로 SQL을 전달합니다. DB에 대한 Broker 연결은 고정 멤버 DNS와 TCP 1523으로 이루어집니다. API에는 broker-config ConfigMap, im-token Secret, NetworkPolicy가 있습니다. DB Pod의 한 컨테이너 안에 CUBRID와 IM이 있으며, PVC에는 데이터와 작업 기록이 남습니다. IM 9090은 토큰으로 보호되나 v0.1에서 mTLS는 제공하지 않습니다. S3 이동은 IM이 수행합니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/topology.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/broker.go
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridcluster_controller.go
-->

---

<OperatorSlide class="final-talk final-tight" section="우리 아키텍처">

<h1 class="final-title">Operator는 어떻게 DB 상태를 맞추는가</h1><p class="final-sub">요청한 DB 구성(CubridCluster)과 실제 실행 상태를 비교해 차이를 조정합니다</p><div class="final-path reconcile-flow"><div class="node ">변경 감지<small>DB 설정·관련 리소스</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">설정 반영<small>Service · Secret · StatefulSet</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">DB·접속 상태 확인<small>관리 API·Broker 구성</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">상태 기록<small>상태 및 이벤트 기록</small></div></div><section class="reconcile-secondary"><h3>백업 요청은 CubridBackup으로 별도 진행 상태를 추적</h3><div class="final-path "><div class="node ">CubridBackup<small>백업 요청</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">DB 관리 API<small>작업 ID 발급·조회</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3 업로드<small>파일 목록·검증값</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Backup status<small>완료 / 실패</small></div></div></section><p class="final-bottom">Operator는 Kubernetes 구성을 관리하고, Instance Manager는 실제 DB 명령을 실행합니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/reconciliation.md">Reconciliation</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/adr/0003-instance-manager.md">Instance Manager ADR</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridbackup_controller.go">Backup Controller</a></p>

</OperatorSlide>

<!--
[45초]
CubridCluster 변경 또는 소유 리소스 변경에서 reconcile이 시작됩니다. API로 headless/alias Services, IM Secret, NetworkPolicies, StatefulSet을 작성합니다. Kubernetes가 Pod와 볼륨을 실행합니다. 단일 DB의 IM 상태를 확인하고 Broker ConfigMap과 Deployments, Services를 조정하여 Conditions와 Events를 기록합니다. 이후 이벤트나 필요한 재조회 시 다시 동작합니다. 새 클러스터 복원은 완료까지 별도 poll을 하고, 백업 Controller는 작업 ID를 조회하여 동일 작업의 진행 상태와 artifact를 기록합니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/reconciliation.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/adr/0003-instance-manager.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridbackup_controller.go
-->

---

<OperatorSlide class="final-talk final-tight" section="개발 방법">

<h1 class="final-title">운영 시나리오에서 출발한 개발</h1><p class="final-sub">기능 목록보다 먼저 실제 DB 동작과 통과 조건을 정의했습니다</p><div class="final-path scenario-method"><div class="node ">시나리오<small>정상·실패 조건</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">동작 실험<small>PoC: CUBRID 시험</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">설계 결정<small>ADR: 결정 기록</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">구현<small>Operator·관리 API</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">검증<small>테스트 클러스터·가상 서버</small></div></div><div class="method-feedback"><span>검증 결과를 다음 시나리오와 설계에 반영</span></div><div class="method-example"><section><h3>예시: 백업 복원 시나리오</h3><p>원본 DB에서 데이터 저장 후 백업하고 새 DB에 복원합니다. 두 DB의 SQL 결과를 비교합니다.</p></section><section><h3>동작 실험이 바꾼 설계</h3><p>기존 DB를 덮어쓸 수 있음을 확인했습니다. 그래서 빈 데이터 디스크에만 복원하도록 설계했습니다.</p></section></div><p class="final-bottom">실패 조건까지 시험하고, 결과를 다음 설계와 시나리오에 반영했습니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">운영 시나리오 문서</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/poc/RESULTS.md">CUBRID 동작 실험 결과</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md">로드맵</a></p>

</OperatorSlide>

<!--
[45초]
예를 들어 복원 시나리오는 먼저 데이터를 넣고 백업한 뒤 새 DB에 복원해서 두 DB의 SQL 결과를 대조하도록 정의했습니다. 실제 CUBRID PoC에서 restoredb -u로 기존 DB를 덮어쓸 수 있다는 동작을 확인했기 때문에 빈 PVC에만 복원하도록 ADR에 설계 결정을 기록했습니다. 이후 Controller와 IM으로 구현해 Kind에서 정상·실패 경로를 시험했습니다. HA 쓰기 안전성처럼 검증에서 부족한 조건이 나오면 다시 시나리오와 설계에 반영했습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/poc/RESULTS.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md
-->

---

<OperatorSlide class="final-talk final-tight readable-scope" section="개발 방법">

<h1 class="final-title">운영 시나리오: 현재와 앞으로의 범위</h1><p class="final-sub">첫 버전은 단일 DB(Standalone), 고가용성(HA)은 이후 검증</p><div class="scenario-scope"><section><h3>v0.1 검증 대상</h3><div class="scope-row"><b>설치·접속</b><span>DB 설치, 읽기·쓰기 SQL, Pod 재생성 후 데이터 확인</span></div><div class="scope-row"><b>백업·복원</b><span>전체 백업과 새 DB에 복원</span></div><div class="scope-row"><b>삭제 정책</b><span>데이터 디스크 유지·삭제</span></div><div class="scope-row"><b>인증</b><span>DBA와 DB 관리 API의 기본 인증 및 잘못된 요청 거부</span></div><p class="scope-note">백업·복원은 단일 DB에서 별도로 검증</p></section><section class="future"><h3>향후 검증 및 개발</h3><div class="scope-row"><b>HA 구성</b><span>여러 DB 구성과 읽기·쓰기 접속</span></div><div class="scope-row"><b>장애 대응</b><span>DB·가상 서버·Broker·Operator 장애와 네트워크 단절</span></div><div class="scope-row"><b>DB 복구</b><span>DB 재합류와 디스크 손실 후 재구축</span></div><div class="scope-row"><b>업데이트</b><span>노드 드레인과 순차 업그레이드</span></div><p class="scope-note">HA·복구·노드 드레인: v0.2 / 업그레이드: v0.3+</p></section></div><p class="final-bottom">시나리오를 정의하는 것과 실제 시험을 통과하는 것은 다릅니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">운영 시나리오 문서</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/standalone-release-profile.md">단일 DB 검증 범위</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md">로드맵</a></p>

</OperatorSlide>

<!--
[45초]
S00–S15는 정상 운영과 장애 상황을 포함하며, S16(순차 업데이트)은 아직 작성되지 않은 예약 항목입니다. 12월 16일 standalone으로 범위를 좁혔습니다. S11/S12는 기존 HA 시험의 통과로 계산하지 않고 별도 standalone 시험으로 검증합니다. S14 전체에는 후속 토큰 운용 검증도 있으며, v0.1은 기본 인증과 거부 동작을 대상으로 합니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/standalone-release-profile.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 구현 성과">

<h1 class="final-title">v0.1에서 구현한 기능</h1><p class="final-sub">실험 버전(Experimental) · CUBRID 11.4 · 신규 단일 DB(Standalone)</p><div class="final-capabilities"><section><h3>설치 및 상태 관리</h3><ul class="final-list"><li>CubridCluster 설정으로 DB와 접속 주소 구성</li><li>Pod 재생성 후 저장 완료된 데이터 유지 확인</li><li>데이터 디스크 유지(기본) 또는 삭제*</li></ul></section><section><h3>접속 및 인증</h3><ul class="final-list"><li>읽기·쓰기 / 읽기 전용 접속을 별도 구성</li><li>Kubernetes Secret으로 DBA 인증 정보 관리</li><li>클러스터별 DB 관리 API 인증 토큰</li></ul></section><section><h3>백업</h3><ul class="final-list"><li>CubridBackup 요청으로 전체 백업 실행</li><li>S3 호환 저장소에 백업 파일 목록과 검증값 기록</li></ul></section><section><h3>새 클러스터 복원</h3><ul class="final-list"><li>기존 DB와 분리된 복원 클러스터 생성</li><li>백업 파일 검증 및 복원 상태 확인</li></ul></section></div><p class="final-bottom">* Kubernetes의 기본 삭제 방식(background)만 사용. 검증: Kind(linux/amd64, RWO). HA는 제외합니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/commit/7bade1c3a3ab6ba5335613e0cd492fd3140016d5">v0.1 구현 코드</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">릴리스 노트 초안</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257">삭제 정책의 알려진 문제</a></p>

</OperatorSlide>

<!--
[40초]
CUBRID 11.4의 신규 standalone 단일 DB를 대상으로 설치, 접속, 백업, 새 클러스터 복원을 구현했습니다. 검증은 linux/amd64 Kind, node-local RWO 환경에서 수행했습니다. SQL 데이터 대조는 별도의 검증 방법입니다. v0.1은 Experimental 후보이며 HA나 일반 운영 환경을 보장하지 않습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 운영">

<h1 class="final-title">운영자는 Kubernetes에서 무엇을 확인하는가</h1><p class="final-sub">CubridCluster와 CubridBackup의 상태로 DB와 운영 작업을 확인합니다</p><table class="final-compare-table detail-tests"><thead><tr><th>상태</th><th>의미</th></tr></thead><tbody><tr><th>Ready</th><td>DB와 초기 복원 준비 상태</td></tr><tr><th>BrokerReady</th><td>읽기·쓰기 및 읽기 전용 Broker가 모두 준비됨</td></tr><tr><th>RoutingReady</th><td>단일 DB와 읽기·쓰기 Broker가 준비됨</td></tr><tr><th>CubridBackup status.phase</th><td>대기 / 실행 / 업로드 / 완료 / 실패 (상태값)</td></tr></tbody></table><p class="final-bottom">상태가 정상이어도 실제 SQL 수행 결과와 복원 데이터는 별도 검증합니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/observability.md">상태 정의</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">백업·복원 운영 가이드</a></p>

</OperatorSlide>

<!--
[30초]
Ready와 BrokerReady는 서로 다른 상태입니다. Standalone에서 HAReady=False와 HADisabled는 정상입니다. RoutingReady는 DB와 쓰기 Broker 준비를 보고하지만 모든 실제 SQL 성공을 보장하지 않습니다. 백업 Completed는 IM이 완료를 보고하고 Controller가 아티팩트 정보를 수용했다는 의미입니다. 별도의 SQL 검증으로 데이터와 실행 결과를 확인합니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/observability.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 데모 / 설치">

<h1 class="final-title">데모: DB 설치와 읽기·쓰기 접속</h1><div class="final-demo"><div class="final-terminal"><header>DB 설치 설정(YAML) 발췌</header><pre>apiVersion: database.cubrid.io/v1alpha1&#10;kind: CubridCluster&#10;metadata:&#10;  name: source&#10;spec:&#10;  databases:&#10;  - name: appdb&#10;  highAvailability:&#10;    enabled: false&#10;  topology:&#10;    promotableMembers: 1&#10;    readReplicas: 0&#10;  version: "11.4" </pre></div><div class="final-terminal"><header>설치·접속 검증 결과(로그 발췌)</header><pre>cubridcluster.database.cubrid.io/source created&#10;HAReady  False  HADisabled&#10;<strong>Ready  True  ClusterReady</strong>&#10;<strong>Source cluster ready after  30 s</strong>&#10;&#10;write through -rw committed&#10;read through -ro: [(1, 'through-rw')]&#10;<span class="warning">write through -ro refused: ... errno=-581</span>&#10;<strong>BROKER-CHECK-OK</strong></pre></div></div><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321">2026-12-25 UTC 자동 실행 1 / 설치·SQL 로그</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">원본 ZIP</a></p><p class="final-source">DB 생성, 쓰기·읽기 성공, 읽기 전용 접속의 쓰기 거부 확인. 설정과 오류 메시지는 일부 발췌.</p>

</OperatorSlide>

<!--
[40초]
원본 ZIP의 source-cluster.yaml 일부와 step_5, step_7 로그입니다. 실행 1에서 source Ready가 30초 후 관찰됐습니다. 읽기 쓰기 경로에서 커밋하고 읽기 전용 경로에서 조회했으며, RO 쓰기는 -581로 거부했습니다. HAReady=False는 standalone에서 정상입니다. 실제 설치에는 storage와 objectStorage 등 생략된 설정이 필요합니다. 라이브 시연 영상은 아직 녹화하지 않았으므로 이 화면은 실제 출력 발췌로 설명합니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 데모 / 백업·복원">

<h1 class="final-title">데모: S3 백업에서 새 클러스터 복원</h1><div class="final-path"><div class="node ">source<small>원본 DB</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">CubridBackup<small>전체 백업</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3<small>백업 목록 및 검증값</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">restored<small>독립 새 DB</small></div></div><div class="final-demo"><div class="final-terminal"><header>백업 로그 발췌</header><pre>cubridbackup.database.cubrid.io/backup-1 created&#10;<strong>ok: backup phase is 'Completed'</strong>&#10;ok: backup Ready condition is 'True'&#10;<strong>Backup completed after  11 s</strong></pre></div><div class="final-terminal"><header>복원 로그 발췌</header><pre>BootstrapReady  True  RecoveryComplete&#10;Ready  True  ClusterReady&#10;<strong>Restored cluster ready after  18 s</strong>&#10;ok: bootstrap mode is 'Recovery'</pre></div></div><p class="final-bottom">백업 11초, 복원 18초는 소규모 시험 결과이며 실제 운영의 복구 시간을 보장하지 않습니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">백업·복원 원본 로그</a></p>

</OperatorSlide>

<!--
[40초]
실행 1에서 source DB에 2번째 행을 추가한 다음 CubridBackup CR을 만들었습니다. 매니페스트 크기를 포함한 백업 기록을 남겼고, backup Completed까지 11초, 복원 클러스터 Ready까지 18초가 관찰됐습니다. 다른 새 클러스터로 복원합니다. 실제 시간은 대략 2.1 MB 테스트 데이터, 같은 Kind 환경, 해당 실행에 한정됩니다. 이 상태만으로는 성공이라고 판정하지 않고 다음 장에서 SQL을 검증합니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 데모 / SQL 검증">

<h1 class="final-title">데모: 복원된 데이터와 원본을 SQL로 대조</h1><p class="final-sub">SELECT id, note FROM install_check ORDER BY id;</p><div class="final-rows"><section><h3>원본 (복원 후에도 유지)</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section><section><h3>새 복원 클러스터</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section></div><div class="final-terminal"><header>복원된 DB에 별도 쓰기 — 실제 로그 발췌</header><pre>1 row affected. (0.005000 sec) Committed. (0.000000 sec)&#10;<strong>ok: rows of restore_check on restored-0 is '1|'after-restore-20261225T155002Z''</strong></pre></div><p class="final-bottom">두 데이터 행이 일치하고 새 DB에 쓰기가 가능했습니다. 원본 데이터는 그대로 유지됐습니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">복원 후 SQL 검증 로그</a></p>

</OperatorSlide>

<!--
[35초]
복원된 install_check를 조회한 실제 결과는 두 행 1 installed, 2 before backup입니다. 복원 DB에 restore_check 테이블을 추가하고 쓰기한 후 원본 install_check는 그대로 두 행임을 다시 확인했습니다. 백업 데이터의 복원과 새 클러스터 쓰기 가능성, 이번 원본 비교를 검증한 것입니다. 전체 데이터가 영원히 안전하거나 무손실 HA라는 주장은 아닙니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 구현 성과">

<h1 class="final-title">동일한 v0.1 버전으로 설치·복원을 3회 검증</h1><p class="final-sub">12월 25일 UTC, 새 Kubernetes 테스트 클러스터(Kind) 3개</p><div class="final-results final-verification"><section class="final-panel"><div class="final-big">33/33</div><h3>자동 검증 단계 통과 (11단계 × 3회)</h3><div class="final-runs"><div class="final-run"><span>실행 1</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>실행 2</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>실행 3</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div></div><p class="final-mini">설치, 읽기·쓰기, 백업, 새 DB 복원과 원본 데이터 대조</p></section><section class="final-panel neutral"><h3>별도 60분 SQL 시험</h3><div class="final-stat-two"><div><b>3,600</b><p>쓰기 완료 확인</p></div><div><b>238/238</b><p>읽기 확인</p></div></div><p>단일 노드 시험 보고에 기록된 결과입니다.</p></section></div><p class="final-bottom">제한된 환경에서 확인한 결과입니다. 실제 운영 가용성이나 HA 무손실 복구를 보장하지 않습니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">세 번의 재현 기록</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">60분 시험 보고</a></p>

</OperatorSlide>

<!--
[45초]
동일 후보를 새 Kind 클러스터에서 3회 실행했고 매번 11단계를 통과했습니다. 33/33은 11단계의 3회 반복이며 서로 다른 33개 시험이 아닙니다. 별도 60분 시험 보고에는 커밋 확인 3600, 읽기 238/238, 재시작 0이 기록됐습니다. 특정 환경의 결과로 해석하며 운영 수준 SLA나 무손실 HA를 입증하지 않습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8116038453
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 검증">

<h1 class="final-title">정상 동작 외에 실패 상황도 시험했습니다</h1><p class="final-sub">12월 24·26일 시험 보고 및 3회 재현 결과</p><table class="final-compare-table detail-tests"><thead><tr><th>시험</th><th>관측 결과</th></tr></thead><tbody><tr><th>백업 업로드 중단</th><td>백업 실패로 기록, 완료된 백업 파일 묶음 없음, 원본 데이터 유지</td></tr><tr><th>잘못된 인증</th><td>관리 API 요청 10건 인증 거부(HTTP 401), 잘못된 DB 비밀번호 거부</td></tr><tr><th>복원 실패</th><td>백업 다운로드 중단 또는 반복 복원 명령 중단 후 DB가 시작되지 않음</td></tr><tr><th>Pod 교체</th><td>정상 시험 3회에서 디스크와 저장 완료된 데이터 유지</td></tr></tbody></table><p class="final-bottom">개별 장애·실패 상황에서 관측한 결과이며 모든 장애에 대한 안전성 또는 보안을 보장하지 않습니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8113871300">12/24 시험 보고</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">12/26 시험 보고</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">3회 재현 기록</a></p>

</OperatorSlide>

<!--
[45초]
실패 복구를 주장할 때 정상 경로만 확인해서는 부족합니다. 특정 업로드 중단 시 Failed를 반환하고 원본이 유지됨을 보고했습니다. IM API는 유효하지 않은 토큰 10건을 거부했지만 두 health probe는 의도적으로 열려 있습니다. 복원이 반복 실패한 경우 DB가 시작되지 않았습니다. 3회 자동 실행의 Pod 교체 및 원본 유지 결과도 확인했습니다. 별도 기록은 에이전트 보고이며 모든 위험을 해결한 것은 아닙니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8113871300
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
-->

---

<OperatorSlide class="final-talk final-tight" section="검증 결과와 출시 범위">

<h1 class="final-title">왜 고가용성(HA)을 첫 버전에서 제외했는가</h1><p class="final-sub">장애 시 다른 DB로 전환하는 HA는 계속 연구하고, 단일 DB부터 검증합니다</p><div class="final-timeline"><section><time>10–11월</time><h3>HA 구현과 가상 서버 시험</h3><p>DB 상태 확인, 쓰기 대상 선택, 복제와 재구축을 조사했습니다.</p></section><section><time>11월</time><h3>쓰기 안전성 확인</h3><p>일부 장애 시험에서, 저장 완료로 응답한 행 중 일부가 새 주 DB에 없었습니다.</p></section><section><time>12월 16일</time><h3>첫 출시 범위 변경</h3><p>안전한 쓰기 전환을 충분히 검증하지 못해 신규 단일 DB로 범위를 좁혔습니다.</p></section></div><p class="final-bottom">향후 HA에서 확인할 것: 잘못된 쓰기 차단, 장애 후 데이터 대조, DB 재구축. 무손실을 약속하지 않습니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md">HA 안전 설계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">VM 시험 기록</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264">범위 축소 결정</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">로드맵</a></p>

</OperatorSlide>

<!--
[45초]
초기 목표는 3멤버 HA였고 실제 장애 시험에서 일부 승인된 쓰기 행이 승격 멤버에서 보이지 않았습니다. 이는 영구 손실을 확정하는 수치가 아니지만 쓰기 안전성을 충분히 검증하지 못했다는 점은 분명합니다. 기존 실험의 No-Go를 그대로 보존하고 12월 16일 신규 standalone으로 v0.1 범위를 축소했습니다. v0.2에서 장애 조치, 쓰기 격리 및 재구축을 검증합니다. 이전 실험에서 관측한 특정 시간이나 행 수를 실운영의 일반 성능으로 해석하지 않습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md
-->

---

<OperatorSlide class="final-talk final-tight" section="향후 계획">

<h1 class="final-title">첫 버전은 단일 DB, 다음 목표는 고가용성</h1><p class="final-sub">v0.1.0 Experimental 후보 · 2026년 12월 27일 기준</p><div class="release-roadmap"><section class="current"><p class="stage-label">현재 출시 후보</p><h3>v0.1.0</h3><p class="road-status">단일 DB (Standalone)</p><ul class="final-list"><li>설치·접속·백업·복원 구현</li><li>삭제 제한 및 이미지 보안 위험 공개</li><li>신규 단일 데이터베이스</li></ul></section><section><p class="stage-label">향후 검증</p><h3>v0.2</h3><p class="road-status">고가용성 (HA)</p><ul class="final-list"><li>장애 시 DB 전환 및 잘못된 쓰기 차단</li><li>재구축 및 데이터 대조</li><li>가상 서버 장애, 네트워크 단절, 장시간 시험</li></ul></section><section><p class="stage-label">이후 계획</p><h3>v0.3+</h3><p class="road-status">지원 환경 확대</p><ul class="final-list"><li>업그레이드</li><li>다양한 스토리지(CSI) 검증</li><li>선택적 모니터링</li></ul></section></div><p class="final-bottom">첫 버전은 단일 DB부터 검증하고, 고가용성과 지원 환경을 단계적으로 확대합니다.</p><p class="final-source">출처: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">v0.1 릴리스 노트 초안</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">로드맵</a></p>

</OperatorSlide>

<!--
[45초]
v0.1은 CUBRID 11.4의 신규 standalone 단일 DB를 대상으로 하고, 검증 환경은 amd64 Kind 및 node-local RWO입니다. Foreground 삭제 결함은 background 기본 사용으로 제한하며 v0.2에서 수정할 계획입니다. 이미지 보안 위험은 알려진 제한으로 공개할 예정입니다. TLS 전송 암호화, CSI, 운영 HA는 v0.1 보장 범위가 아닙니다. 이후 장애 조치와 쓰기 격리, 복구 시험, 지원 환경 확대로 이어갑니다. 발표 전에 실제 공개 여부를 확인합니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md
-->

---

<OperatorSlide class="final-talk" section="질의응답">

<div class="final-closing"><BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="35" /><h1>CUBRID를 Kubernetes에서<br>운영하고 복구를 확인합니다</h1><p class="final-sub">단일 DB부터 검증하고 고가용성(HA)으로 확장합니다.</p><div class="final-bottom"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">github.com/cubrid-lab/cubrid-kubernetes-operator</a></div><p class="final-sub"><b>Q&amp;A</b> / 사용자 피드백과 기여를 기다립니다</p><p class="final-notice">CUBRID Lab은 CUBRID Corporation 및 공식 CUBRID 프로젝트와 제휴·후원·보증 관계가 없는 독립 프로젝트입니다. CUBRID는 해당 권리자의 상표입니다.</p></div>

</OperatorSlide>

<!--
[20초]
CUBRID Lab은 DB 관리와 SQL 접속을 분리한 구조를 갖춘 Operator를 개발했고, 단일 DB 설치부터 새 클러스터 복원까지 반복 검증했습니다. Kubernetes에서 CUBRID를 운영하거나 Operator를 개발하는 분들의 피드백과 기여를 환영합니다. 질문 받겠습니다.

출처:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->
