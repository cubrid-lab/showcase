---
title: "CUBRID Kubernetes Operator — 최종 발표"
---

<OperatorSlide class="final-talk" section="프로젝트">

<div class="final-hero"><section><p class="op-kicker">빌더 시즌4 최종 발표</p><h1>CUBRID Kubernetes<br>Operator</h1><p class="final-sub">Kubernetes에서 CUBRID를 설치하고 복구 결과까지 검증하는 오픈소스 프로젝트</p><p class="final-team"><b>CUBRID Lab</b><br>최영선, 백경준 / 공동 메인테이너</p></section><BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator" :height="184" /></div>

</OperatorSlide>

<!--
[30초]
안녕하세요. CUBRID Lab 최영선, 백경준입니다. 이번 시즌에는 CUBRID의 설치 자동화를 넘어서 장애와 복원 결과를 어떻게 확인할지에 집중했습니다. 실제로 해 본 HA 시험, 발견한 한계, 첫 공개 버전의 범위, 그리고 지금 재현할 수 있는 결과를 말씀드리겠습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
-->

---

<OperatorSlide class="final-talk" section="문제">

<h1 class="final-title">Pod가 Ready면 DB도 복구된 걸까?</h1><p class="final-sub">데이터베이스 운영에는 컨테이너 상태보다 더 많은 확인이 필요합니다</p><div class="final-status-pair"><div class="final-status"><h3>Kubernetes</h3><div class="final-big final-good">Ready</div><p>Pod 재생성 / 볼륨 연결</p></div><span class="final-symbol">≠</span><div class="final-status"><h3>CUBRID 운영자</h3><div class="final-big">복구 확인?</div><p>SQL 접근과 커밋된 데이터 확인</p></div></div><div class="final-checks"><div><b>Pod</b>프로세스 가용성</div><div><b>HA 역할</b>역할 확인</div><div><b>SQL</b>실제 읽기·쓰기</div><div><b>데이터</b>복구 후 행 대조</div></div><p class="final-source">근거: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 발표</a></p>

</OperatorSlide>

<!--
[55초]
Kubernetes는 Pod를 재생성하고 볼륨을 연결할 수 있지만 애플리케이션 데이터까지 검증하지는 않습니다. 플랫폼 담당자와 DBA가 같은 장애를 두고 서로 다른 질문을 합니다. 첫 발표에서는 이 간극을 네 가지 확인으로 정리했습니다. HA 역할은 HA 구성에서 필요한 확인이며, 단일 노드에서는 SQL과 데이터에 집중합니다.

근거:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->

---

<OperatorSlide class="final-talk" section="설계">

<h1 class="final-title">공식 Operator와 다른 관리·접속 구조</h1><div class="final-columns"><section class="final-panel neutral"><h3>공식 CUBRID Operator</h3><p>DB Pod 안에 CMS와 Broker</p><div class="final-path"><div class="node ">App</div><span class="arr" aria-hidden="true">→</span><div class="node ">Service</div><span class="arr" aria-hidden="true">→</span><div class="node strong">DB Pod<small>Broker + DB</small></div></div><div class="final-path"><div class="node ">Operator</div><span class="arr" aria-hidden="true">→</span><div class="node ">CMS API</div><span class="arr" aria-hidden="true">→</span><div class="node strong">CUBRID DB</div></div></section><section class="final-panel "><h3>CUBRID Lab Operator</h3><p>SQL 접속과 DB 관리 경로 분리</p><div class="final-path"><div class="node ">App</div><span class="arr" aria-hidden="true">→</span><div class="node ">RW / RO</div><span class="arr" aria-hidden="true">→</span><div class="node strong">Broker Pod<small>DB로 연결</small></div></div><div class="final-path"><div class="node ">Operator</div><span class="arr" aria-hidden="true">→</span><div class="node ">IM API</div><span class="arr" aria-hidden="true">→</span><div class="node strong">CUBRID DB</div></div></section></div><p class="final-bottom">독립 프로젝트의 설계 선택: Instance Manager로 상태·작업을 관리하고 별도 Broker로 SQL을 연결합니다</p><p class="final-source">근거: <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">공식 Broker 문서</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차 구조 비교</a></p>

</OperatorSlide>

<!--
[55초]
공식 CUBRID Operator는 이미 존재하며 DB Pod 안의 CMS와 Broker를 이용합니다. 저희는 기존 Operator를 대체한다고 주장하지 않습니다. 두 구조의 차이를 설명한 후, 우리 쪽에서는 별도 Broker와 DB 컨테이너 내부 Instance Manager를 이용합니다. 실제 SQL은 Broker에서 DB로 가며 Operator를 통과하지 않습니다. 당시 HA 구조에서는 두 프로젝트 모두 CUBRID 엔진이 역할 선출과 복제를 수행합니다.

근거:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->

---

<OperatorSlide class="final-talk" section="개발 과정">

<h1 class="final-title">1·2차 검증에서 첫 출시 범위까지</h1><div class="final-timeline"><section><time>10월 / 1차</time><h3>HA 배포와 관찰</h3><p>3멤버 구성, RW/RO 연결, 역할과 상태 확인</p></section><section><time>11월 / 2차</time><h3>장애 실험</h3><p>쓰기 격리, 볼륨 재구축, 백업·복원과 데이터 대조</p></section><section><time>12월 / 최종 준비</time><h3>검증 가능한 첫 버전</h3><p>HA 위험을 분리하고 standalone 후보로 설치·복원 반복</p></section></div><p class="final-bottom">12월 16일, 첫 버전의 범위를 standalone으로 결정했습니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">1차</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">2차</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264">범위 결정</a></p>

</OperatorSlide>

<!--
[50초]
1차는 3멤버 HA 배포와 운영 상태를 설명했습니다. 2차는 실제 VM/Kind 시험과 쓰기 격리, 볼륨 손실 재구축을 진행했습니다. 결과를 검토하며 쓰기 차단만으로 확인할 수 없는 승인 데이터의 미반영도 발견했습니다. 12월 16일 standalone 우선으로 범위를 결정했습니다. 처음 계획을 그대로 밀어붙이지 않고 검증한 범위부터 공개하려는 선택입니다.

근거:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
-->

---

<OperatorSlide class="final-talk" section="HA 연구">

<h1 class="final-title">강제 삭제를 반복하자 복구 결과가 달라졌습니다</h1><p class="final-sub">11월 25일 VM 비교 시험 / 3멤버 HA 연구 기록</p><div class="final-columns"><section class="final-panel neutral"><h3>첫 번째 장애: 쓰기 중단</h3><div class="final-bar-row"><span>공식</span><div class="final-bar-track"><i style="width:56.36%"></i></div><b>12.4 s</b></div><div class="final-bar-row"><span>Lab</span><div class="final-bar-track"><i class="lab" style="width:100%"></i></div><b>22 s</b></div><p>첫 시험에서는 공식 Operator의 쓰기 중단이 더 짧았습니다</p></section><section class="final-panel "><h3>두 번째 장애: 다시 쓰기</h3><div class="final-stat-two"><div><b class="final-accent">42.5 s</b><p>Lab: 삭제 후 첫 쓰기 성공</p></div><div><b class="final-risk">31 min</b><p>공식: 시험 종료까지 쓰기 미재개</p></div></div><p>멤버 목록 일관성이 역할 선출에 영향을 주는 사례를 관찰했습니다</p></section></div><p class="final-bottom">한 환경의 관측 결과이며 일반적인 성능 우위나 v0.1 기능을 뜻하지 않습니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">2차 발표 비교 기록</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">VM 랩 기록</a></p>

</OperatorSlide>

<!--
[65초]
11월 25일 동일 VM 랩에서 master Pod 강제 삭제를 두 차례씩 수행했습니다. 첫 번째 쓰기 중단은 공식 12.4초, Lab 22초였습니다. 두 번째 Lab의 첫 쓰기 승인은 삭제 후 42.5초이며 최장 승인 간격은 32.8초였습니다. 공식 쪽 31분은 중단 시간이 확정된 것이 아니라 시험 종료까지 쓰기가 재개되지 않은 관측 기간입니다. 서로 다른 지표를 비율로 비교하지 않습니다. 당시 비교에 쓴 공식 이미지 태그는 mutable이었고 네트워크 분할은 포함하지 않았습니다. 공식 프로젝트의 일반적 결함 또는 우위를 주장하지 않습니다.

근거:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
-->

---

<OperatorSlide class="final-talk" section="HA 연구">

<h1 class="final-title">차단 전 승인된 데이터가 새 master에 없었습니다</h1><p class="final-sub">11월 HA 연구 / 서로 다른 장애 시험의 관측값</p><div class="final-columns"><section class="final-panel risk"><div class="final-big risk">13행</div><h3>VM 전원 차단</h3><p>복제 정지 후 승인된 13개 행이 승격된 멤버에 없었습니다</p></section><section class="final-panel risk"><div class="final-big risk">최대 73행</div><h3>네트워크 분할</h3><p>승격된 멤버에서 승인된 행의 미반영을 관측했습니다</p></section></div><p class="final-bottom">별도 시험에서 RW Broker를 0개로 줄인 뒤 쓰기 성공 0건. 위 미반영 행은 영구 손실 판정이 아닙니다.</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">2차 시험·한계</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md">HA 설계·결과</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702">재현 기록</a></p>

</OperatorSlide>

<!--
[65초]
전원 차단 시험에서는 복제를 일부러 멈춘 조건에서 13건을 관측했고 해당 행은 이전 master 디스크에 남았습니다. 네트워크 분할 시험에서는 승격된 멤버에 최대 73건이 미반영된 사례가 있었습니다. 서로 다른 장애와 관측 시점입니다. 영구적 또는 전체 멤버의 데이터 손실로 단정하지 않습니다. 별도의 쓰기 격리 유지 시험에서는 차단 후 성공 0건을 확인했지만, Operator가 DB 엔진 복제와 모든 직접 연결을 완전히 차단한다는 뜻이 아닙니다. 이 차이가 안전한 출시 범위를 좁힌 이유입니다.

근거:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
-->

---

<OperatorSlide class="final-talk" section="v0.1 결정">

<h1 class="final-title">첫 버전은 검증 가능한 단일 멤버부터</h1><div class="final-columns"><section class="final-panel "><h3>v0.1 / Standalone</h3><div class="final-big ">멤버 1개</div><ul class="final-list"><li>선언형 설치 및 RW/RO 접속</li><li>S3 백업과 새 클러스터 복원</li><li>SQL 행 대조로 복원 검증</li></ul></section><section class="final-panel neutral"><h3>v0.2 / HA 연구</h3><div class="final-big ">멤버 3개</div><ul class="final-list"><li>자동 장애 조치 및 쓰기 격리</li><li>볼륨 손실 후 멤버 재구축</li><li>VM·네트워크 장애와 데이터 검증</li></ul></section></div><p class="final-bottom">v0.1은 기존 HA 환경에 덮어쓰지 않는 실험적 버전입니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264">12/16 범위 결정</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">릴리스 초안</a></p>

</OperatorSlide>

<!--
[50초]
12월 16일 결정한 범위입니다. Standalone에는 자동 failover가 없고 노드, 볼륨 장애에서는 중단됩니다. S3 백업을 사용해 새 클러스터를 구성하고 데이터가 백업 시점과 일치하는지 확인합니다. HA 기능 연구를 폐기한 것이 아니라 안전 조건과 장애 검증을 v0.2로 이동했습니다. 첫 버전은 검증된 환경만을 대상으로 합니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
-->

---

<OperatorSlide class="final-talk" section="아키텍처">

<h1 class="final-title">v0.1의 실제 아키텍처</h1><p class="final-sub">Operator는 관리 작업을 조정하고 애플리케이션 SQL은 Broker를 통해 전달됩니다</p><StandaloneArchitecture lang="ko" /><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">설치·운영 가이드</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">백업·복원 문서</a></p>

</OperatorSlide>

<!--
[65초]
사용자는 CubridCluster와 CubridBackup 두 CR을 선언합니다. Operator는 StatefulSet과 별도의 Broker 리소스, Service, 보안 설정을 조정하고 DB 컨테이너 안의 Instance Manager를 관리합니다. SQL은 -rw/-ro Service와 Broker를 지나 CUBRID로 전달됩니다. RO는 같은 DB를 조회하고 쓰기를 거부합니다. Instance Manager가 S3 호환 오브젝트 저장소에 백업을 만들고 새 클러스터의 복원을 준비합니다. 앱과 저장소의 물리 배치는 고정되지 않습니다. 기존 HA와 섞지 않습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk" section="구현 기능">

<h1 class="final-title">선언형 리소스로 운영 작업을 연결합니다</h1><div class="final-columns"><section class="final-panel "><h3>CubridCluster</h3><div class="final-path"><div class="node strong">설치<small>spec</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">상태<small>Conditions</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">접속<small>RW / RO</small></div></div><p>단일 DB 생성, Pod 재조정, PVC 보존 정책 적용</p></section><section class="final-panel neutral"><h3>CubridBackup</h3><div class="final-path"><div class="node strong">백업 요청<small>spec</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">S3<small>manifest</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">복원<small>new cluster</small></div></div><p>백업 상태·파일·digest를 기록하고 새 클러스터로 복원</p></section></div><p class="final-bottom">복원 성공 기준은 백업 시점의 데이터와 SQL 접속입니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">후보 재현 가이드</a></p>

</OperatorSlide>

<!--
[45초]
주요 구현을 운영 관점으로 설명합니다. 클러스터를 선언하고, 상태와 접속 조건을 확인합니다. Pod 교체에서도 Retain PVC를 유지하는 동작을 확인했습니다. 백업에서는 CR을 생성해 작업을 완료하고 manifest digest를 기록합니다. 복원은 새 CubridCluster만을 지원하며 백업 뒤의 쓰기는 복원 범위가 아닙니다. SQL 데이터 대조는 E2E 및 사용자가 실행하는 확인으로, Operator가 자동으로 모든 데이터를 증명하지는 않습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
-->

---

<OperatorSlide class="final-talk final-tight" section="데모 / 설치">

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

<OperatorSlide class="final-talk final-tight" section="데모 / 백업·복원">

<h1 class="final-title">데모: S3 백업에서 새 클러스터 복원</h1><div class="final-path"><div class="node ">source<small>원본 DB</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">CubridBackup<small>Full 백업</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3<small>manifest + digest</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">restored<small>독립 새 DB</small></div></div><div class="final-demo"><div class="final-terminal"><header>백업 로그 발췌</header><pre>cubridbackup.database.cubrid.io/backup-1 created&#10;<strong>ok: backup phase is 'Completed'</strong>&#10;ok: backup Ready condition is 'True'&#10;<strong>Backup completed after  11 s</strong></pre></div><div class="final-terminal"><header>복원 로그 발췌</header><pre>BootstrapReady  True  RecoveryComplete&#10;Ready  True  ClusterReady&#10;<strong>Restored cluster ready after  18 s</strong>&#10;ok: bootstrap mode is 'Recovery'</pre></div></div><p class="final-bottom">11초와 18초는 작은 테스트 데이터에서의 관측값입니다. 운영 RTO는 아닙니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">실행 1 원본 로그 (step 9, step 10)</a></p>

</OperatorSlide>

<!--
[60초]
실행 1에서 source DB에 2번째 행을 추가한 다음 CubridBackup CR을 만들었습니다. 매니페스트 크기를 포함한 백업 기록을 남겼고, backup Completed까지 11초, 복원 클러스터 Ready까지 18초가 관찰됐습니다. 다른 새 클러스터로 복원합니다. 실제 시간은 대략 2.1 MB 테스트 데이터, 같은 Kind 환경, 해당 실행에 한정됩니다. 이 상태만으로는 성공이라고 판정하지 않고 다음 장에서 SQL을 검증합니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->

---

<OperatorSlide class="final-talk final-tight" section="데모 / SQL 검증">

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

<OperatorSlide class="final-talk final-tight" section="검증 결과">

<h1 class="final-title">같은 후보로 세 번 재현했습니다</h1><p class="final-sub">Linux/amd64 Kind, Kubernetes v1.37.0 / 12월 25일 UTC</p><div class="final-columns"><section class="final-panel "><div class="final-big ">33/33</div><h3>자동 재현 단계 통과</h3><div class="final-runs"><div class="final-run"><span>실행 1</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>실행 2</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>실행 3</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div></div><p>새로운 Kind 환경에서 11단계씩 3회</p></section><section class="final-panel neutral"><h3>60분 SQL 부하 시험 보고</h3><div class="final-stat-two"><div><b class="final-accent">3,600</b><p>승인된 커밋</p></div><div><b class="final-accent">238/238</b><p>읽기 확인</p></div></div><p>컨테이너 재시작 0회 보고. 원본 기록의 메인테이너 검토 대기</p></section></div><p class="final-bottom">자동 실행 기록은 확인했습니다. 장시간 시험과 출시 승인은 별도입니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">3회 실제 ZIP·로그 검증 기록</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">60분 시험 보고</a></p>

</OperatorSlide>

<!--
[65초]
동일한 고정 후보 7bade1c3와 installer SHA-256 185503d0…e6ec0, 이미지 digest를 3개 실행 ZIP과 원본 로그에서 교차 확인했습니다. 세 실행의 11/11 단계 총 33/33, 3/3 성공 기록입니다. 60분 시험은 다른 1회 에이전트 실행 보고로 3600.6초, 승인 커밋 3600, 읽기 확인 238, 재시작 0이 보고됐습니다. 아직 실제 메인테이너는 원본 로그와 수동 실패 조건 검증 증거를 승인하지 않았습니다. 시험량의 승인은 결과 승인과 다르며 24시간 시험은 하지 않았습니다. 12월 24일 별도 arm64/Rosetta 리허설은 도중 보조·문서 변경이 있어 3회 amd64 자동 재현에 합하지 않았습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8080914480
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
-->

---

<OperatorSlide class="final-talk" section="로드맵">

<h1 class="final-title">다음 단계: 첫 공개 후 HA 검증 확대</h1><div class="final-columns"><section class="final-panel "><h3>v0.1 / 출시 후보</h3><ul class="final-list"><li>CUBRID 11.4, linux/amd64, K8s 1.37 시험 환경</li><li>새 standalone, node-local RWO만 검증</li><li>전송 암호화 없음, CSI 미검증, foreground 삭제 결함</li></ul></section><section class="final-panel neutral"><h3>v0.2 / 연구 목표</h3><ul class="final-list"><li>3멤버 HA 복구 및 관리형 쓰기 격리</li><li>볼륨 손실과 VM·네트워크 장애 검증</li><li>실사용자 피드백과 지원 환경 확대</li></ul></section></div><p class="final-bottom">12월 27일 기준: 출시 전 후보. 검증 증거와 메인테이너 승인 후 공개 여부를 결정합니다</p><p class="final-source">근거: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">v0.1 릴리스 초안</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">로드맵</a></p>

</OperatorSlide>

<!--
[60초]
2026-12-27 기준 아직 No-Go입니다. 후보는 유지합니다. 발표 전 실제 결과로 이 문장을 갱신해야 합니다. #1269 문서 검증 보완 PR의 머지는 릴리스 승인과 다릅니다. 머지 이후 main HA E2E 1건 실패는 별도로 조사/판단해야 하고, #126과 #127의 실제 메인테이너 증거 검토 및 보안·설치·삭제 조건, #94 최종 승인도 남아 있습니다. #1257 foreground 삭제 결함은 미수정, 기본 background 삭제만 검증했습니다. 운영환경 지원이나 HA 안정성을 약속하지 않습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257
https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/52045614264
-->

---

<OperatorSlide class="final-talk" section="질의응답">

<div class="final-closing"><BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="35" /><h1>복구는 SQL과 데이터로<br>확인합니다</h1><p class="final-sub">CUBRID Kubernetes Operator의 첫 단계는 설치부터 새 클러스터 복원까지 재현 가능한 운영 흐름입니다</p><div class="final-bottom"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">github.com/cubrid-lab/cubrid-kubernetes-operator</a></div><p class="final-sub"><b>Q&amp;A</b> / 사용자 피드백과 기여를 기다립니다</p><p class="final-notice">CUBRID Lab은 CUBRID Corporation 및 공식 CUBRID 프로젝트와 제휴·후원·보증 관계가 없는 독립 프로젝트입니다. CUBRID는 해당 권리자의 상표입니다.</p></div>

</OperatorSlide>

<!--
[35초]
오늘의 핵심은 Kubernetes 상태와 데이터베이스 데이터의 복구를 함께 확인하는 것입니다. HA 연구에서 실패 조건을 발견했고, 먼저 standalone을 재현 가능하게 만드는 방향으로 범위를 정했습니다. Kubernetes 환경에서 CUBRID를 운영하거나 Operator 복구를 연구하는 분들의 피드백과 기여를 환영합니다. 질문 받겠습니다.

근거:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
