---
title: "CUBRID Kubernetes Operator — Final presentation"
---

<OperatorSlide class="final-talk" section="Project">

<div class="final-hero"><section><p class="op-kicker">Builder Season 4 final presentation</p><h1>CUBRID Kubernetes<br>Operator</h1><p class="final-sub">An open-source project for deploying CUBRID on Kubernetes and verifying recovery</p><p class="final-team"><b>CUBRID Lab</b><br>Yeongseon Choe, Gyeongjun Paik / Co-maintainers</p></section><BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator" :height="184" /></div>

</OperatorSlide>

<!--
[30 seconds]
We are CUBRID Lab. Across this season we asked how to verify recovery beyond deploying a database. We will show the HA experiments, what they taught us, the first release scope and the results we can reproduce today.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
-->

---

<OperatorSlide class="final-talk" section="Problem">

<h1 class="final-title">Does a Ready Pod mean the database recovered?</h1><p class="final-sub">Database recovery requires evidence beyond container readiness</p><div class="final-status-pair"><div class="final-status"><h3>Kubernetes</h3><div class="final-big final-good">Ready</div><p>Pod replaced / volume attached</p></div><span class="final-symbol">≠</span><div class="final-status"><h3>Database administrator</h3><div class="final-big">Recovered?</div><p>SQL access and committed data checks</p></div></div><div class="final-checks"><div><b>Pod</b>Process availability</div><div><b>HA role</b>Role checks</div><div><b>SQL</b>Actual reads/writes</div><div><b>Data</b>Row comparison</div></div><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First validation</a></p>

</OperatorSlide>

<!--
[55 seconds]
Kubernetes can recreate pods and attach volumes, but does not establish the contents of database rows. Platform and database teams ask different questions. The first talk framed four checks. HA role verification only applies to HA configurations; standalone focuses on SQL and data.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->

---

<OperatorSlide class="final-talk" section="Design">

<h1 class="final-title">A different management and SQL access design</h1><div class="final-columns"><section class="final-panel neutral"><h3>Official CUBRID Operator</h3><p>CMS and Broker inside DB Pod</p><div class="final-path"><div class="node ">App</div><span class="arr" aria-hidden="true">→</span><div class="node ">Service</div><span class="arr" aria-hidden="true">→</span><div class="node strong">DB Pod<small>Broker + DB</small></div></div><div class="final-path"><div class="node ">Operator</div><span class="arr" aria-hidden="true">→</span><div class="node ">CMS API</div><span class="arr" aria-hidden="true">→</span><div class="node strong">CUBRID DB</div></div></section><section class="final-panel "><h3>CUBRID Lab Operator</h3><p>Separate SQL and management paths</p><div class="final-path"><div class="node ">App</div><span class="arr" aria-hidden="true">→</span><div class="node ">RW / RO</div><span class="arr" aria-hidden="true">→</span><div class="node strong">Broker Pod<small>Connects to DB</small></div></div><div class="final-path"><div class="node ">Operator</div><span class="arr" aria-hidden="true">→</span><div class="node ">IM API</div><span class="arr" aria-hidden="true">→</span><div class="node strong">CUBRID DB</div></div></section></div><p class="final-bottom">Design choice: Instance Manager handles database operations while separate Brokers carry SQL traffic</p><p class="final-source">Sources: <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">Official Broker docs</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First validation</a></p>

</OperatorSlide>

<!--
[55 seconds]
The official project already exists and uses CMS and Broker inside its DB Pod. We do not claim to replace it. Our design uses separate Broker workloads and an Instance Manager in the database container. SQL passes through Broker to CUBRID, not through the Operator. In the historical HA design, both delegate election and replication to the CUBRID engine.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->

---

<OperatorSlide class="final-talk" section="Development">

<h1 class="final-title">From the first validation to the release candidate</h1><div class="final-timeline"><section><time>October / first validation</time><h3>HA deployment</h3><p>Three members, RW/RO connections, role and status checks</p></section><section><time>November / second validation</time><h3>Fault experiments</h3><p>Write isolation, volume rebuild, backup/restore and row checks</p></section><section><time>December / final preparation</time><h3>A reproducible first release</h3><p>Separate HA risks; repeat standalone install and restore</p></section></div><p class="final-bottom">On Dec 16, the team scoped the first release to standalone</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">Second</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264">Scope decision</a></p>

</OperatorSlide>

<!--
[50 seconds]
Round one showed the HA deployment and observed state. Round two exercised real VM/Kind failures, write isolation and volume rebuild. We found acknowledged rows missing at the observed promoted member. On Dec 16 the team chose standalone first, to keep the release scope aligned with evidence.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
-->

---

<OperatorSlide class="final-talk" section="HA research">

<h1 class="final-title">Repeated failures changed the recovery outcome</h1><p class="final-sub">Nov 25 VM comparison / three-member HA research</p><div class="final-columns"><section class="final-panel neutral"><h3>First fault: write interruption</h3><div class="final-bar-row"><span>Official</span><div class="final-bar-track"><i style="width:56.36%"></i></div><b>12.4 s</b></div><div class="final-bar-row"><span>Lab</span><div class="final-bar-track"><i class="lab" style="width:100%"></i></div><b>22 s</b></div><p>The official Operator had the shorter interruption in this test</p></section><section class="final-panel "><h3>Second fault: writes resume</h3><div class="final-stat-two"><div><b class="final-accent">42.5 s</b><p>Lab: first acknowledged write after deletion</p></div><div><b class="final-risk">31 min</b><p>Official: no resumed write by test end</p></div></div><p>The experiment showed how inconsistent member ordering can affect election</p></section></div><p class="final-bottom">One environment and a historical HA observation, no general performance or v0.1 claim</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">Second validation comparison</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">VM lab record</a></p>

</OperatorSlide>

<!--
[65 seconds]
On Nov 25 each operator underwent two forced master-Pod deletions in the same VM lab. In the first test, interruptions measured 12.4 s and 22 s. In the second, Lab recorded the first acknowledged write 42.5 s after deletion and the longest gap between acknowledgements was 32.8 s. The official trial ended at 31 minutes without a resumed write; this is a censored observation, not a measured recovery duration. Do not calculate a speedup. The official image tag was mutable and partition faults were not part of this comparison.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
-->

---

<OperatorSlide class="final-talk" section="HA research">

<h1 class="final-title">Acknowledged rows were absent on the new master</h1><p class="final-sub">November HA research / observations from different scenarios</p><div class="final-columns"><section class="final-panel risk"><div class="final-big risk">13 rows</div><h3>VM power-off</h3><p>After pausing replication, 13 acknowledged rows were absent on the promoted member</p></section><section class="final-panel risk"><div class="final-big risk">Up to 73 rows</div><h3>Network partition</h3><p>Acknowledged rows were not visible on the promoted member</p></section></div><p class="final-bottom">A separate test observed zero successful writes after scaling RW Broker to zero. Missing rows do not establish permanent loss.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">Second validation limits</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md">HA design and results</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702">Observation record</a></p>

</OperatorSlide>

<!--
[65 seconds]
In the power-off experiment with replication deliberately paused, 13 rows were not visible on the promoted member and remained on the old master disk. A separate partition trial observed up to 73 acknowledged rows absent on the promoted member. Neither establishes permanent loss across all members. A different isolation test observed zero successful writes after closure of the managed path; it does not constitute full database fencing. The unresolved risk motivated the narrower initial release.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
-->

---

<OperatorSlide class="final-talk" section="v0.1 decision">

<h1 class="final-title">Release one starts with a verifiable single member</h1><div class="final-columns"><section class="final-panel "><h3>v0.1 / Standalone</h3><div class="final-big ">1 member</div><ul class="final-list"><li>Declarative install and RW/RO access</li><li>S3 backup and fresh-cluster restore</li><li>Verify restored rows with SQL</li></ul></section><section class="final-panel neutral"><h3>v0.2 / HA research</h3><div class="final-big ">3 members</div><ul class="final-list"><li>Failover and managed write isolation</li><li>Rebuild a member after volume loss</li><li>VM and partition tests, data verification</li></ul></section></div><p class="final-bottom">v0.1 is experimental, fresh installations only; do not install over existing HA</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264">Dec 16 scope decision</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Release draft</a></p>

</OperatorSlide>

<!--
[50 seconds]
This is the Dec 16 decision. Standalone has no automatic failover and suffers downtime on node or volume failure. Recover by creating a new cluster from an S3 backup and comparing rows from the backup point. HA remains research for v0.2, not a feature we promise in v0.1.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
-->

---

<OperatorSlide class="final-talk" section="Architecture">

<h1 class="final-title">Standalone v0.1 architecture</h1><p class="final-sub">The Operator reconciles resources; application SQL travels through Brokers</p><StandaloneArchitecture lang="en" /><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">Operation guide</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">Backup and restore</a></p>

</OperatorSlide>

<!--
[65 seconds]
Two custom resources describe desired state: CubridCluster and CubridBackup. The Operator reconciles the StatefulSet, separate Broker workloads, services and security configuration. SQL uses -rw/-ro services and Brokers, and the Instance Manager shares the DB container. RO queries the same member and refuses writes. Backup and fresh restore use an S3-compatible store; app and object-store placement may vary.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk" section="Implementation">

<h1 class="final-title">Two resources automate database operations</h1><div class="final-columns"><section class="final-panel "><h3>CubridCluster</h3><div class="final-path"><div class="node strong">Install<small>spec</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">State<small>Conditions</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Access<small>RW / RO</small></div></div><p>Create one DB, reconcile Pods and apply PVC retention policy</p></section><section class="final-panel neutral"><h3>CubridBackup</h3><div class="final-path"><div class="node strong">Backup<small>spec</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">S3<small>manifest</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Restore<small>new cluster</small></div></div><p>Record backup status, artifact and digest; restore into a new cluster</p></section></div><p class="final-bottom">Validate restoration at the backup point and through SQL access</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">Candidate reproduction guide</a></p>

</OperatorSlide>

<!--
[45 seconds]
Declare a cluster, inspect conditions and connect through RW/RO. A Retain claim was observed to stay in place during Pod replacement. A backup CR produces a manifest digest and status. The restore targets a fresh new cluster; writes after the backup are outside its scope. The E2E/user performs the SQL comparison; the Operator does not automatically prove all row contents.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Demo / Install">

<h1 class="final-title">Demo: install CUBRID and connect via RW/RO</h1><div class="final-demo"><div class="final-terminal"><header>Excerpt from source-cluster.yaml</header><pre>apiVersion: database.cubrid.io/v1alpha1&#10;kind: CubridCluster&#10;metadata:&#10;  name: source&#10;spec:&#10;  databases:&#10;  - name: appdb&#10;  highAvailability:&#10;    enabled: false&#10;  topology:&#10;    promotableMembers: 1&#10;    readReplicas: 0&#10;  version: "11.4" </pre></div><div class="final-terminal"><header>Excerpts from actual logs</header><pre>cubridcluster.database.cubrid.io/source created&#10;HAReady  False  HADisabled&#10;<strong>Ready  True  ClusterReady</strong>&#10;<strong>Source cluster ready after  30 s</strong>&#10;&#10;write through -rw committed&#10;read through -ro: [(1, 'through-rw')]&#10;<span class="warning">write through -ro refused: ... errno=-581</span>&#10;<strong>BROKER-CHECK-OK</strong></pre></div></div><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321">Dec 25 UTC automated run 1 / install and SQL logs</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">Original ZIP</a></p><p class="final-source">Log excerpts, not a recorded live demo. YAML and the error message are shortened.</p>

</OperatorSlide>

<!--
[60 seconds]
Shown excerpts from source-cluster.yaml, step_5 and step_7. Run 1 reached source Ready in 30 seconds; RW committed, RO read a row and rejected a write with -581. HAReady=False is intended in standalone. The shortened YAML omits required storage and object-store settings. This is actual log replay rather than a recorded live demo.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Demo / Backup and restore">

<h1 class="final-title">Demo: restore a new cluster from an S3 backup</h1><div class="final-path"><div class="node ">source<small>Source DB</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">CubridBackup<small>Full backup</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3<small>manifest + digest</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">restored<small>Fresh independent DB</small></div></div><div class="final-demo"><div class="final-terminal"><header>Backup log excerpt</header><pre>cubridbackup.database.cubrid.io/backup-1 created&#10;<strong>ok: backup phase is 'Completed'</strong>&#10;ok: backup Ready condition is 'True'&#10;<strong>Backup completed after  11 s</strong></pre></div><div class="final-terminal"><header>Restore log excerpt</header><pre>BootstrapReady  True  RecoveryComplete&#10;Ready  True  ClusterReady&#10;<strong>Restored cluster ready after  18 s</strong>&#10;ok: bootstrap mode is 'Recovery'</pre></div></div><p class="final-bottom">11 s and 18 s are observations on small test data, not an operational RTO</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">Run 1 original logs (steps 9–10)</a></p>

</OperatorSlide>

<!--
[60 seconds]
Run 1 inserted a second row before creating a CubridBackup. Completion was observed after 11 s, then fresh restored cluster readiness after 18 s. The run used a small roughly 2.1 MB backup in the same Kind environment. The observations are not RTO or capacity claims. Ready is followed by SQL checks.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->

---

<OperatorSlide class="final-talk final-tight" section="Demo / SQL verification">

<h1 class="final-title">Demo: compare restored rows using SQL</h1><p class="final-sub">SELECT id, note FROM install_check ORDER BY id;</p><div class="final-rows"><section><h3>Source (unchanged after restore)</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section><section><h3>Fresh restored cluster</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section></div><div class="final-terminal"><header>Write to the restored DB — actual log excerpt</header><pre>1 row affected. (0.005000 sec) Committed. (0.000000 sec)&#10;<strong>ok: rows of restore_check on restored-0 is '1|'after-restore-20261225T155002Z''</strong></pre></div><p class="final-bottom">Rows 1 and 2 match; new DB write succeeded; source rows unchanged</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">Run 1 step 10 SQL log</a></p>

</OperatorSlide>

<!--
[60 seconds]
The actual restored install_check query produced rows 1 installed and 2 before backup. We created restore_check in the restored database, wrote a row, then checked that the original install_check still had exactly the same two rows. This verifies the backed-up data and new-cluster write in this run. It does not establish zero-loss HA or all possible dataset integrity.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->

---

<OperatorSlide class="final-talk final-tight" section="Validation">

<h1 class="final-title">Three reproductions on the same candidate</h1><p class="final-sub">Linux/amd64 Kind, Kubernetes v1.37.0 / Dec 25 UTC</p><div class="final-columns"><section class="final-panel "><div class="final-big ">33/33</div><h3>Automated steps passed</h3><div class="final-runs"><div class="final-run"><span>Run 1</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>Run 2</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>Run 3</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div></div><p>11 steps per run in three fresh Kind environments</p></section><section class="final-panel neutral"><h3>Reported 60-minute SQL workload</h3><div class="final-stat-two"><div><b class="final-accent">3,600</b><p>Acknowledged commits</p></div><div><b class="final-accent">238/238</b><p>Read checks</p></div></div><p>Reported zero restarts. Original evidence awaits maintainer review</p></section></div><p class="final-bottom">Automated evidence verified; workload and release review pending</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">Three-run ZIP/log verification</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">60-minute report</a></p>

</OperatorSlide>

<!--
[65 seconds]
The three reports and raw ZIPs match pinned source 7bade1c3, installer hash 185503d0…e6ec0 and image digests. Each has 11/11 steps, totaling 33/33. The separate 60-minute Dec 26 agent report describes 3,600 acknowledgements, 238/238 read checks and zero restarts over 3,600.6 seconds; the maintainer must review the original evidence. Approval of test amount is not acceptance of results, and no longer soak was run. A Dec 24 arm64/Rosetta rehearsal is separate and not counted among the three amd64 runs.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8080914480
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
-->

---

<OperatorSlide class="final-talk" section="Roadmap">

<h1 class="final-title">First release, then expanded HA validation</h1><div class="final-columns"><section class="final-panel "><h3>v0.1 / Release candidate</h3><ul class="final-list"><li>CUBRID 11.4, linux/amd64, K8s 1.37 test environment</li><li>Fresh standalone, node-local RWO verified</li><li>No transport encryption, CSI unverified, foreground deletion defect disclosed</li></ul></section><section class="final-panel neutral"><h3>v0.2 / Research goals</h3><ul class="final-list"><li>Three-member HA recovery and managed write isolation</li><li>Volume-loss, VM and network-fault validation</li><li>User feedback and expanded environment coverage</li></ul></section></div><p class="final-bottom">Dec 27 status: prerelease candidate; publication follows evidence review and maintainer approval</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">v0.1 draft release notes</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">Roadmap</a></p>

</OperatorSlide>

<!--
[60 seconds]
As of Dec 27 this is No-Go and the pinned candidate remains unchanged. Update the status before the actual talk. Merging the documentation PR #1269 did not authorize release; one post-merge main HA rebuild E2E failure remains a separate question. Actual maintainer review of #126/#127 evidence, final-image security, install and deletion conditions, and #94 approval remain necessary. Foreground deletion #1257 is unresolved; default background was validated. No production or HA reliability claim.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257
https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/52045614264
-->

---

<OperatorSlide class="final-talk" section="Q&amp;A">

<div class="final-closing"><BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="35" /><h1>Verify recovery with<br>SQL and data</h1><p class="final-sub">Our first step is a reproducible workflow from deployment to fresh-cluster restore</p><div class="final-bottom"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">github.com/cubrid-lab/cubrid-kubernetes-operator</a></div><p class="final-sub"><b>Q&amp;A</b> / Feedback and contributions are welcome</p><p class="final-notice">CUBRID Lab is independent and is not affiliated with, sponsored by or endorsed by CUBRID Corporation or the official CUBRID project. CUBRID is a trademark of its owner.</p></div>

</OperatorSlide>

<!--
[35 seconds]
The central point is to verify the database, not simply the infrastructure. HA research exposed unsafe conditions and led us to make the standalone path reproducible first. We welcome feedback and contributions from Kubernetes operators, CUBRID users and researchers. Questions are welcome.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
