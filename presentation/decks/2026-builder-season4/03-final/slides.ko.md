---
title: "CUBRID Kubernetes Operator — 최종 발표"
---

<OperatorSlide class="final-talk" section="프로젝트">

<div class="final-hero"><section><p class="op-kicker">빌더 시즌4 최종 발표</p><h1>CUBRID Kubernetes<br>Operator</h1><p class="final-sub">Kubernetes에서 CUBRID 데이터베이스를 운영하는 오픈소스 Operator</p><p class="final-team"><b>CUBRID Lab</b><br>최영선, 백경준 / 공동 메인테이너</p></section><BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator" :height="184" /></div>

</OperatorSlide>

<!--
[30초]
안녕하세요. CUBRID Lab 최영선, 백경준입니다. 오늘은 CUBRID를 Kubernetes에서 운영하는 데 어떤 구조가 필요하다고 보았고, 저희가 그 문제를 어떻게 풀었는지, 첫 번째 버전에서 무엇을 만들었는지 소개합니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->
---

<OperatorSlide class="final-talk" section="프로젝트 소개">

<h1 class="final-title">CUBRID Kubernetes Operator</h1><p class="final-sub">관계형 DBMS CUBRID를 Kubernetes에서 선언형으로 운영합니다</p><div class="final-path project-flow"><div class="node">사용자<small>원하는 DB 구성 선언</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Operator<small>Kubernetes 리소스와 DB 작업 조정</small></div><span class="arr" aria-hidden="true">→</span><div class="node">CUBRID<small>설치·접속·백업·복원</small></div></div><div class="final-columns"><section class="final-panel neutral"><h3>프로젝트 목표</h3><p>DB 운영 작업을 Kubernetes 리소스로 선언하고, 실제 SQL과 데이터로 결과를 확인합니다.</p></section><section class="final-panel"><h3>대상 사용자</h3><p>CUBRID를 Kubernetes에 도입하는 DevOps·플랫폼 엔지니어와 DBA</p></section></div><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">프로젝트 README</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 발표</a></p>

</OperatorSlide>

<!--
[60초]
CUBRID는 관계형 데이터베이스입니다. Operator는 사용자가 선언한 DB 구성을 실제 Kubernetes 리소스로 조정하는 컨트롤러입니다. 저희는 설치 이후의 접속과 백업 복원까지 자동화하는 것을 목표로 합니다. 독립 오픈소스 프로젝트이며 공식 CUBRID Operator를 대체한다고 주장하지 않습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->
---

<OperatorSlide class="final-talk final-tight" section="기존 아키텍처">

<h1 class="final-title">공식 CUBRID Operator의 구조</h1><p class="final-sub">각 DB Pod에 DB 엔진, CMS, Broker가 함께 배치됩니다</p><StandaloneArchitecture lang="ko" variant="official" /><p class="final-bottom">DB, CMS, Broker를 DB Pod 단위로 구성하고 관리합니다</p><p class="final-source">근거: <a href="https://github.com/CUBRID/cubrid-operator">https://github.com/CUBRID/cubrid-operator</a> / <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">공식 Broker 문서</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 발표 구조 비교</a></p>

</OperatorSlide>

<!--
[75초]
공식 CUBRID Operator는 HA 상태 조회, 스토리지 관리와 백업 기능을 제공합니다. 애플리케이션 SQL은 Broker Service를 거쳐 DB Pod 안의 Broker로 전달됩니다. Operator는 동일 Pod 안의 CMS API와 Pod 내부 명령 실행을 통해 관리합니다. 도식은 각 HA 멤버의 논리적 구조를 설명합니다. 기능 부재 또는 일반적 성능 저하를 주장하지 않습니다.

근거:
https://github.com/CUBRID/cubrid-operator
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->
---

<OperatorSlide class="final-talk" section="설계 목표">

<h1 class="final-title">DB 운영에서 고려한 요구사항</h1><div class="final-feature-table"><div><span>접속</span><b>SQL 접속 경로 관리</b><p>DB와 Broker의 배포 단위를 운영 요구에 맞게 선택합니다.</p></div><div><span>관리</span><b>DB 상태와 작업 추적</b><p>Pod 상태와 함께 DB 상태 및 관리 작업 결과를 확인합니다.</p></div><div><span>복구</span><b>SQL과 복원 데이터 확인</b><p>복원 후 실제 SQL 접속과 백업 데이터 일치를 확인합니다.</p></div></div><p class="final-bottom">이 요구사항을 기준으로 CUBRID Lab의 아키텍처를 설계했습니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 구조·설계 요구사항</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">2차 실험 기록</a></p>

</OperatorSlide>

<!--
[85초]
이 세 가지는 DB 운영에서 공통적으로 고려할 요구사항이며 공식 Operator의 결함을 의미하지 않습니다. 공식 Operator도 DB 상태를 확인합니다. 차이는 저희가 접속 계층을 DB Pod에서 분리하고 상태 및 작업 추적을 별도의 IM API와 CR 상태로 구성하려는 설계 선택입니다. 11월 반복 장애 검증에서 첫 장애 공식 12.4초, Lab 22초였고 두 번째는 Lab 첫 쓰기 42.5초, 공식은 31분 관찰 종료 시까지 쓰기 미재개였습니다. 특정 시험 결과일 뿐입니다. 별도 HA 시험에서는 승인된 쓰기 13행, 최대 73행이 새로 승격된 멤버에 없었습니다. 쓰기 경로를 닫기 전에 승인된 쓰기가 남는다고 보장하지 않습니다. 이 수치는 본편 기능이나 우위 근거로 사용하지 않습니다.

근거:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702
-->
---

<OperatorSlide class="final-talk final-tight" section="우리 아키텍처">

<h1 class="final-title">DB 관리와 SQL 접속을 분리했습니다</h1><p class="final-sub">v0.1 구현 구조: Instance Manager와 독립 RW/RO Broker</p><StandaloneArchitecture lang="ko" variant="lab" /><p class="final-bottom">Operator는 DB·Broker 리소스를 조정하고 SQL은 Broker에서 DB로 직접 전달됩니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">https://github.com/cubrid-lab/cubrid-kubernetes-operator</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">운영 가이드</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">백업·복원</a></p>

</OperatorSlide>

<!--
[95초]
DB Pod 안에는 CUBRID 11.4와 Instance Manager가 같이 있습니다. RW와 RO Broker는 별도 Deployment로 구성되어 각각 Service를 제공합니다. 두 접속 경로 모두 standalone DB 하나로 연결합니다. Operator는 IM API로 상태와 관리 작업을 요청하고 Broker 및 StatefulSet을 조정합니다. 백업 파일을 S3 호환 객체 저장소로 저장하고 새 클러스터를 복원합니다. SQL은 Operator를 통과하지 않습니다. Broker를 분리했다고 해서 단일 DB 장애가 자동 복구되거나 접속이 무중단이라는 뜻은 아닙니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->
---

<OperatorSlide class="final-talk final-tight" section="우리 아키텍처">

<h1 class="final-title">설계 선택과 운영상 장점</h1><table class="final-compare-table"><thead><tr><th style="width:14%">항목</th><th style="width:24%">공식 Operator</th><th style="width:28%">Lab Operator</th><th style="width:34%">Lab 설계의 운영상 장점</th></tr></thead><tbody><tr><th>배포</th><td>DB Pod 내 Broker</td><td>별도 Broker Deployment</td><td>DB와 Broker 배포 리소스를 별도로 관리</td></tr><tr><th>SQL 접속</th><td>DB Pod 내부 Broker</td><td>RW/RO Broker 및 Service 분리</td><td>읽기·쓰기 접속 경로별 관리</td></tr><tr><th>DB 관리</th><td>CMS API, Pod 내부 명령</td><td>Instance Manager API</td><td>DB 상태 조회와 관리 작업 요청을 API로 처리</td></tr><tr><th>백업</th><td>예약 백업</td><td>CubridBackup CR, S3</td><td>매니페스트·digest로 백업 산출물 및 복원 입력 추적</td></tr></tbody></table><p class="final-bottom">운영 요구에 따른 설계 선택이며, 성능·가용성의 우열을 주장하지 않습니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 구조 비교</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">v0.1 재현 가이드</a></p>

</OperatorSlide>

<!--
[60초]
공식 Operator에도 DB 관리와 백업 기능이 있습니다. 두 설계는 운영 단위와 인터페이스에 관한 선택입니다. Lab은 Broker 리소스를 별도로 조정하고 RW/RO별 접속 경로를 관리하며, IM API와 백업 CR·매니페스트로 작업과 산출물을 추적합니다. 분리된 배포 리소스는 관리할 대상도 늘어나며 DB 자체의 가용성을 보장하지 않습니다. HA 구성의 역할 선출과 복제는 두 방식 모두 CUBRID 엔진이 담당합니다. 저희가 보장하려는 범위는 설계와 실제 시험에서 확인한 동작입니다. SQL과 데이터 검증은 E2E 또는 사용자가 실행하며 Operator 자체가 임의의 DB 데이터 무결성을 자동 증명하지 않습니다.

근거:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
---

<OperatorSlide class="final-talk final-tight" section="우리 아키텍처">

<h1 class="final-title">운영 상황에서 설계가 주는 이점</h1><div class="op-scenarios"><div class="op-scenario-head"><span>운영 상황</span><span>설계가 작동하는 방식</span><span>운영상 이점</span></div><div class="op-scenario-row"><b>Broker 설정 변경</b><div class="op-scenario-flow"><span class="op-scenario-node ">설정 변경</span><span class="op-scenario-arrow" aria-hidden="true">→</span><span class="op-scenario-node active">Broker 교체</span><span class="op-scenario-divider" aria-hidden="true"></span><span class="op-scenario-node hold">DB 유지</span></div><p>DB Pod를 교체하지 않고 접속 계층만 변경할 수 있습니다.</p></div><div class="op-scenario-row"><b>조회 전용 앱 연결</b><div class="op-scenario-flow"><span class="op-scenario-node ">RO Service</span><span class="op-scenario-arrow" aria-hidden="true">→</span><span class="op-scenario-node active">RO Broker</span><span class="op-scenario-arrow" aria-hidden="true">→</span><span class="op-scenario-node ">동일 DB</span></div><p>조회 경로에서 쓰기 및 DDL을 거부합니다.</p></div><div class="op-scenario-row"><b>DB 관리 작업 추적</b><div class="op-scenario-flow"><span class="op-scenario-node ">Operator</span><span class="op-scenario-arrow" aria-hidden="true">→</span><span class="op-scenario-node active">IM API</span><span class="op-scenario-arrow" aria-hidden="true">→</span><span class="op-scenario-node ">CUBRID CLI</span></div><p>pods/exec 없이 관리 작업을 요청하고 백업 등의 작업 ID를 추적합니다.</p></div><div class="op-scenario-row"><b>복원 연습</b><div class="op-scenario-flow"><span class="op-scenario-node ">원본 DB</span><span class="op-scenario-arrow" aria-hidden="true">→</span><span class="op-scenario-node active">S3 백업</span><span class="op-scenario-arrow" aria-hidden="true">→</span><span class="op-scenario-node ">새 DB</span></div><p>원본 DB를 덮어쓰지 않고 새 DB에서 복원 결과를 SQL로 확인합니다.</p></div></div><p class="final-bottom">v0.1은 단일 DB 기준입니다. Broker 교체 시 연결이 끊길 수 있고 RO는 별도 복제본이 아닙니다.</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md">Broker 설계 ADR</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md">IM 설계 ADR</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">백업·복원 가이드</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">v0.1 재현 가이드</a></p>

</OperatorSlide>

<!--
[55초]
운영자가 접속 계층의 설정(예: Broker 최대 CAS 수)을 바꾸는 상황을 생각해 봅니다. 별도 Deployment와 구성 해시 덕분에 Broker만 교체하도록 설계했습니다. DB Pod를 교체할 필요는 없지만 교체되는 Broker의 기존 세션은 종료될 수 있습니다. v0.1에서 무중단 교체를 입증한 결과는 아닙니다. 조회 전용 애플리케이션은 RO Service로 연결하며 실제 시험에서 쓰기 거부(-581)를 확인했습니다. RW와 RO는 같은 DB로 향하므로 읽기 부하 분산이나 복제를 의미하지 않습니다. IM은 DB와 같은 컨테이너의 CUBRID 명령을 인증된 HTTP API로 호출하고 백업 작업 ID 및 상태를 기록합니다. 마지막으로 원본을 덮어쓰지 않는 새 클러스터 복원은 복구 절차를 연습하고 데이터를 SQL로 비교할 때 유용합니다. 다음 장부터 실제 v0.1 자동 실행 기록을 보여 드립니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
---

<OperatorSlide class="final-talk final-tight" section="v0.1 구현 성과">

<h1 class="final-title">v0.1에서 구현한 기능</h1><p class="final-sub">첫 번째 버전은 단일 DB 멤버의 설치부터 새 클러스터 복원까지 지원합니다</p><div class="final-feature-table"><div><span>설치</span><b>CubridCluster</b><p>YAML 기반 DB·StatefulSet·Service 생성, 상태 확인, PVC 보존(기본값)</p></div><div><span>접속</span><b>별도 RW / RO Broker</b><p>쓰기와 읽기 전용 SQL 접속 제공</p></div><div><span>백업</span><b>CubridBackup</b><p>S3 호환 저장소에 Full 백업, 매니페스트·digest 기록</p></div><div><span>복원</span><b>새 CubridCluster</b><p>백업에서 독립 클러스터 복원, SQL로 결과 확인</p></div></div><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">v0.1 릴리스 노트 초안</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">재현 가이드</a></p>

</OperatorSlide>

<!--
[85초]
12월 16일 첫 공개 범위를 standalone으로 결정했습니다. 기존 HA에 덮어 설치하지 않습니다. v0.1은 CUBRID 11.4의 새 standalone, linux/amd64 Kind, node-local RWO 구성에서 검증했습니다. 자동 장애 조치와 HA 안전 검증은 v0.2로 이관했습니다. 12월 27일 기준 출시 전 후보이며 공식 출시 승인은 별도입니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
---

<OperatorSlide class="final-talk final-tight" section="v0.1 데모 / 설치">

<h1 class="final-title">데모: CUBRID 설치와 RW/RO 연결</h1><div class="final-demo"><div class="final-terminal"><header>실제 source-cluster.yaml 일부</header><pre>apiVersion: database.cubrid.io/v1alpha1&#10;kind: CubridCluster&#10;metadata:&#10;  name: source&#10;spec:&#10;  databases:&#10;  - name: appdb&#10;  highAvailability:&#10;    enabled: false&#10;  topology:&#10;    promotableMembers: 1&#10;    readReplicas: 0&#10;  version: "11.4" </pre></div><div class="final-terminal"><header>실제 실행 로그 발췌</header><pre>cubridcluster.database.cubrid.io/source created&#10;HAReady  False  HADisabled&#10;<strong>Ready  True  ClusterReady</strong>&#10;<strong>Source cluster ready after  30 s</strong>&#10;&#10;write through -rw committed&#10;read through -ro: [(1, 'through-rw')]&#10;<span class="warning">write through -ro refused: ... errno=-581</span>&#10;<strong>BROKER-CHECK-OK</strong></pre></div></div><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321">2026-12-25 UTC 자동 실행 1 / 설치·SQL 로그</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">원본 ZIP</a></p><p class="final-source">로그 발췌 화면입니다. YAML 일부 및 오류 메시지를 줄여 표시합니다.</p>

</OperatorSlide>

<!--
[60초]
원본 ZIP의 source-cluster.yaml 일부와 step_5, step_7 로그입니다. 실행 1에서 source Ready가 30초 후 관찰됐습니다. 읽기 쓰기 경로에서 커밋하고 읽기 전용 경로에서 조회했으며, RO 쓰기는 -581로 거부했습니다. HAReady=False는 standalone에서 정상입니다. 실제 설치에는 storage와 objectStorage 등 생략된 설정이 필요합니다. 라이브 시연 영상은 아직 녹화하지 않았으므로 이 화면은 실제 출력 발췌로 설명합니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
---

<OperatorSlide class="final-talk final-tight" section="v0.1 데모 / 백업·복원">

<h1 class="final-title">데모: S3 백업에서 새 클러스터 복원</h1><div class="final-path"><div class="node ">source<small>원본 DB</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">CubridBackup<small>Full 백업</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3<small>manifest + digest</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">restored<small>독립 새 DB</small></div></div><div class="final-demo"><div class="final-terminal"><header>백업 로그 발췌</header><pre>cubridbackup.database.cubrid.io/backup-1 created&#10;<strong>ok: backup phase is 'Completed'</strong>&#10;ok: backup Ready condition is 'True'&#10;<strong>Backup completed after  11 s</strong></pre></div><div class="final-terminal"><header>복원 로그 발췌</header><pre>BootstrapReady  True  RecoveryComplete&#10;Ready  True  ClusterReady&#10;<strong>Restored cluster ready after  18 s</strong>&#10;ok: bootstrap mode is 'Recovery'</pre></div></div><p class="final-bottom">데이터가 거의 없는 시험용 DB 기준 시간이라 실제 운영 DB에서는 더 오래 걸릴 수 있습니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">실행 1 원본 로그 (step 9, step 10)</a></p>

</OperatorSlide>

<!--
[60초]
실행 1에서 source DB에 2번째 행을 추가한 다음 CubridBackup CR을 만들었습니다. 매니페스트 크기를 포함한 백업 기록을 남겼고, backup Completed까지 11초, 복원 클러스터 Ready까지 18초가 관찰됐습니다. 다른 새 클러스터로 복원합니다. 실제 시간은 대략 2.1 MB 테스트 데이터, 같은 Kind 환경, 해당 실행에 한정됩니다. 이 상태만으로는 성공이라고 판정하지 않고 다음 장에서 SQL을 검증합니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->
---

<OperatorSlide class="final-talk final-tight" section="v0.1 데모 / SQL 검증">

<h1 class="final-title">데모: 복원된 데이터와 원본을 SQL로 대조</h1><p class="final-sub">SELECT id, note FROM install_check ORDER BY id;</p><div class="final-rows"><section><h3>원본 (복원 후에도 유지)</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section><section><h3>새 복원 클러스터</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section></div><div class="final-terminal"><header>복원된 DB에 별도 쓰기 — 실제 로그 발췌</header><pre>1 row affected. (0.005000 sec) Committed. (0.000000 sec)&#10;<strong>ok: rows of restore_check on restored-0 is '1|'after-restore-20261225T155002Z''</strong></pre></div><p class="final-bottom">행 1, 2 일치 / 새 DB 쓰기 성공 / 원본 행 유지</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">실행 1 step 10 SQL 로그</a></p>

</OperatorSlide>

<!--
[60초]
복원된 install_check를 조회한 실제 결과는 두 행 1 installed, 2 before backup입니다. 복원 DB에 restore_check 테이블을 추가하고 쓰기한 후 원본 install_check는 그대로 두 행임을 다시 확인했습니다. 백업 데이터의 복원과 새 클러스터 쓰기 가능성, 이번 원본 비교를 검증한 것입니다. 전체 데이터가 영원히 안전하거나 무손실 HA라는 주장은 아닙니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->
---

<OperatorSlide class="final-talk" section="v0.1 구현 성과">

<h1 class="final-title">구현한 기능을 반복 재현했습니다</h1><p class="final-sub">2026년 12월 25일 UTC, 동일 후보 및 새 Kind 클러스터 3개</p><div class="final-results"><section class="final-panel"><div class="final-big final-good">33/33</div><h3>자동 검증 단계 통과</h3><div class="final-runs"><div class="final-run"><span>실행 1</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>실행 2</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>실행 3</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div></div></section><section class="final-panel neutral"><h3>검증한 운영 흐름</h3><ul class="final-list"><li>DB 설치 및 Ready 확인</li><li>RW 쓰기·RO 조회 및 쓰기 거부</li><li>Full 백업·새 DB 복원·SQL 행 대조</li><li>원본 유지 및 복원 DB 별도 쓰기</li></ul></section></div><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">3회 재현 증거</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">실행 1 원본</a></p>

</OperatorSlide>

<!--
[65초]
동일 고정 후보 7bade1c3의 실제 3회 자동실행 ZIP을 검증했습니다. 하나의 고정 후보를 새 Kind 클러스터 3개에서 재현했으며 운영 수준 SLA나 무손실 HA를 입증하지 않습니다. 별도 60분 에이전트 보고는 승인 커밋 3600, 읽기 확인 238/238, 재시작 0이며 실제 메인테이너 원본 검토 대기입니다. 12월 27일 기준 #94/#126/#127 출시 검토는 그대로 남습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
-->
---

<OperatorSlide class="final-talk" section="향후 계획">

<h1 class="final-title">v0.1 이후 로드맵</h1><div class="final-roadmap"><section><h3>v0.1</h3><p class="road-status">Standalone</p><ul class="final-list"><li>설치·백업·복원 첫 공개</li><li>사용자 문서와 설치 경험 개선</li></ul></section><section><h3>v0.2</h3><p class="road-status">HA</p><ul class="final-list"><li>3멤버 HA 및 관리형 쓰기 격리</li><li>볼륨 손실 후 멤버 재구축</li><li>VM 장애·네트워크 분할 검증</li></ul></section><section><h3>이후</h3><p class="road-status">사용 환경 확대</p><ul class="final-list"><li>사용자 피드백 기반 개선</li><li>스토리지·배포 환경 검증 확대</li></ul></section></div><p class="final-bottom">v0.1은 12월 27일 기준 출시 후보이며, HA는 향후 검증 목표입니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">로드맵</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2 마일스톤</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">릴리스 초안</a></p>

</OperatorSlide>

<!--
[80초]
v0.1 릴리스 후보는 검증 증거와 실제 메인테이너 승인 후 공개 여부를 결정합니다. 12월 27일 #1269 머지 뒤 별도 main HA E2E 실패와 #94/#126/#127 승인 조건이 남아 있습니다. v0.1은 전송 암호화 없음, CSI 미검증, foreground 삭제 결함이 있으며 운영 HA를 지원하지 않습니다. 발표 전 출시 상태를 갱신합니다. v0.2는 CUBRID 자체 HA 기반 복제와 선출에 대한 쓰기 격리, VM·네트워크 장애 검증을 진행합니다. 이후 지원 환경 확대는 사용자 수요 및 검증에 따라 추진하는 방향이며 특정 버전을 약속하지 않습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257
-->
---

<OperatorSlide class="final-talk" section="질의응답">

<div class="final-closing"><BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="35" /><h1>CUBRID를 Kubernetes에서<br>함께 운영합니다</h1><p class="final-sub">v0.1 설치·접속·백업·복원부터 시작해 HA 검증으로 확장합니다</p><div class="final-bottom"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">github.com/cubrid-lab/cubrid-kubernetes-operator</a></div><p class="final-sub"><b>Q&amp;A</b> / 사용자 피드백과 기여를 기다립니다</p><p class="final-notice">CUBRID Lab은 CUBRID Corporation 및 공식 CUBRID 프로젝트와 제휴·후원·보증 관계가 없는 독립 프로젝트입니다. CUBRID는 해당 권리자의 상표입니다.</p></div>

</OperatorSlide>

<!--
[30초]
CUBRID Lab은 DB 관리와 SQL 접속을 분리한 구조를 갖춘 Operator를 개발했고, 단일 DB 설치부터 새 클러스터 복원까지 반복 검증했습니다. Kubernetes에서 CUBRID를 운영하거나 Operator를 개발하는 분들의 피드백과 기여를 환영합니다. 질문 받겠습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->
