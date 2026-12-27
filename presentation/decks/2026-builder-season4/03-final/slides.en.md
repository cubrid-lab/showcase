---
title: "CUBRID Kubernetes Operator — Final presentation"
---

<OperatorSlide class="final-talk" section="Project">

<div class="final-hero"><section><p class="op-kicker">Builder Season 4 final presentation</p><h1>CUBRID Kubernetes<br>Operator</h1><p class="final-sub">An open-source Operator for running CUBRID databases on Kubernetes</p><p class="final-team"><b>CUBRID Lab</b><br>Yeongseon Choe, Gyeongjun Paik / Co-maintainers</p></section><BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator" :height="184" /></div>

</OperatorSlide>

<!--
[30s]
Hello, we are Yeongseon Choe and Gyeongjun Paik from CUBRID Lab. We will introduce the project, explain the architectural problem and our response, then show what the first version implements and what comes next.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->
---

<OperatorSlide class="final-talk" section="Project introduction">

<h1 class="final-title">CUBRID Kubernetes Operator</h1><p class="final-sub">Declarative operation of the CUBRID relational database on Kubernetes</p><div class="final-path project-flow"><div class="node">User<small>Declare a database configuration</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Operator<small>Reconcile resources and DB operations</small></div><span class="arr" aria-hidden="true">→</span><div class="node">CUBRID<small>Install, connect, back up and restore</small></div></div><div class="final-columns"><section class="final-panel neutral"><h3>Project goal</h3><p>Declare database operations as Kubernetes resources and check their results through SQL and data.</p></section><section class="final-panel"><h3>Who it is for</h3><p>DevOps and platform engineers adopting CUBRID on Kubernetes, and database administrators</p></section></div><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">Project README</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First validation</a></p>

</OperatorSlide>

<!--
[60s]
CUBRID is a relational database. An Operator reconciles a declared database configuration into Kubernetes resources. We want to automate access, backup and restore as well as installation. This is an independent open-source project, not a claim to replace the official CUBRID Operator.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->
---

<OperatorSlide class="final-talk final-tight" section="Problem: existing architecture">

<h1 class="final-title">Existing CUBRID Operator architecture</h1><p class="final-sub">The database engine, CMS and Broker share each DB Pod</p><StandaloneArchitecture lang="en" variant="official" /><p class="final-bottom">SQL access and database management components share the DB Pod lifecycle</p><p class="final-source">Sources: <a href="https://github.com/CUBRID/cubrid-operator">https://github.com/CUBRID/cubrid-operator</a> / <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">Official Broker documentation</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First architecture comparison</a></p>

</OperatorSlide>

<!--
[75s]
The official CUBRID Operator provides HA status, storage and backup features. SQL travels through the Broker Service to a Broker inside the DB Pod. The Operator manages the DB with the CMS API and commands within the Pod. This diagram illustrates the logical structure per HA member. It does not claim missing features or general performance problems.

Sources:
https://github.com/CUBRID/cubrid-operator
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->
---

<OperatorSlide class="final-talk" section="Problem: existing architecture">

<h1 class="final-title">Why use a different architecture?</h1><div class="final-feature-table"><div><span>Access</span><b>Shared DB and Broker lifecycle</b><p>Replacing the DB Pod also replaces its co-located Broker.</p></div><div><span>Management</span><b>Per-database status and work tracking</b><p>Operators need database state and operation results in addition to Pod status.</p></div><div><span>Recovery</span><b>SQL and data verification</b><p>After Pod readiness, SQL access and restored data still need verification.</p></div></div><p class="final-bottom">Our goal is to extend operational checks from Pod status to database operations and SQL results</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First architecture and problem description</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation">Second validation record</a></p>

</OperatorSlide>

<!--
[85s]
The official Operator already observes database state. Our design choice separates SQL access and organizes database state and operations around an IM API and CR status. In the November historical comparison the first outage was 12.4 s official and 22 s Lab. In the second, the first Lab write was acknowledged 42.5 s after deletion while the official run ended after 31 minutes without resumed writes. Separate HA tests observed 13 and up to 73 acknowledged rows absent on the promoted member; these observations do not establish permanent loss. Neither is a v0.1 claim or a general benchmark.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/02-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702
-->
---

<OperatorSlide class="final-talk final-tight" section="Solution: our architecture">

<h1 class="final-title">Separate database management from SQL access</h1><p class="final-sub">v0.1 implementation: Instance Manager and separate RW/RO Brokers</p><StandaloneArchitecture lang="en" variant="lab" /><p class="final-bottom">The Operator reconciles resources while Brokers send SQL directly to the database</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">Operations guide</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">Backup and restore</a></p>

</OperatorSlide>

<!--
[95s]
The DB Pod contains CUBRID 11.4 and Instance Manager. Separate RW and RO Broker Deployments expose separate Services, both of which connect to the single standalone database. The Operator requests management operations through the IM API and reconciles the Broker and StatefulSet resources. Backups use S3-compatible object storage and restore into a new cluster. The Operator is not in the SQL path. Separating Brokers does not guarantee availability during single-database failures.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->
---

<OperatorSlide class="final-talk" section="Solution: our architecture">

<h1 class="final-title">What changed in our design?</h1><table class="final-compare-table"><thead><tr><th>Area</th><th>Official Operator</th><th>CUBRID Lab Operator</th></tr></thead><tbody><tr><th>DB management</th><td>CMS API, in-Pod commands</td><td>Instance Manager API</td></tr><tr><th>SQL access</th><td>Broker inside DB Pod</td><td>Separate RW/RO Broker Deployments</td></tr><tr><th>Deployment</th><td>DB, management and access in DB Pod</td><td>Separate DB and Broker resources</td></tr><tr><th>Backup</th><td>Scheduled backups</td><td>CubridBackup CR and S3 manifest</td></tr></tbody></table><p class="final-bottom">In HA configurations, both designs rely on the CUBRID engine for election and replication</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First architecture comparison</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">v0.1 reproduction guide</a></p>

</OperatorSlide>

<!--
[60s]
The principal changes are the separate access layer, Instance Manager based operations and the reproduction workflow. The official Operator has backup and database status capabilities. Our claims are limited to architectural differences and observed behavior. E2E tests or users execute SQL and data checks; the Operator does not automatically prove arbitrary database integrity.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
---

<OperatorSlide class="final-talk final-tight" section="v0.1 implementation">

<h1 class="final-title">What v0.1 implements</h1><p class="final-sub">The first version supports installation through fresh-cluster restore for one DB member</p><div class="final-feature-table"><div><span>Install</span><b>CubridCluster</b><p>Declarative database, StatefulSet and Service creation, status and PVC retention</p></div><div><span>Connect</span><b>Separate RW / RO Brokers</b><p>Read-write and read-only SQL access</p></div><div><span>Backup</span><b>CubridBackup</b><p>Full backup to S3-compatible storage with manifest and digest</p></div><div><span>Restore</span><b>New CubridCluster</b><p>Restore into an independent cluster and verify with SQL</p></div></div><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Draft v0.1 release notes</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">Reproduction guide</a></p>

</OperatorSlide>

<!--
[85s]
On December 16 the team decided to start with standalone. Do not install over existing HA. The verified environment uses fresh CUBRID 11.4 standalone, Linux/amd64 Kind and node-local RWO. Automatic failover and HA safety validation move to v0.2. As of Dec 27 the release candidate remains pre-release; publication requires separate approval.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->
---

<OperatorSlide class="final-talk final-tight" section="v0.1 demonstration / Install">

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

<OperatorSlide class="final-talk final-tight" section="v0.1 demonstration / Backup and restore">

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

<OperatorSlide class="final-talk final-tight" section="v0.1 demonstration / SQL verification">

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

<OperatorSlide class="final-talk" section="v0.1 implementation">

<h1 class="final-title">Repeatable validation of v0.1 features</h1><p class="final-sub">Dec 25 UTC, same pinned candidate in three fresh Kind clusters</p><div class="final-results"><section class="final-panel"><div class="final-big final-good">33/33</div><h3>Automated steps passed</h3><div class="final-runs"><div class="final-run"><span>Run 1</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>Run 2</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>Run 3</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div></div></section><section class="final-panel neutral"><h3>Verified workflow</h3><ul class="final-list"><li>Database installation and Ready</li><li>RW writes, RO reads and rejected writes</li><li>Full backup, fresh restore and SQL row checks</li><li>Original retained and restored DB accepts a write</li></ul></section></div><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">Three reproduction runs</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">Run 1 artifact</a></p>

</OperatorSlide>

<!--
[65s]
Three automated-run ZIPs on candidate 7bade1c3 were checked. Reproduction does not establish a production SLA or lossless HA. A separate 60-minute agent report recorded 3600 acknowledged commits, 238/238 reads and no restart; original evidence awaits maintainer review. The #94/#126/#127 publication gates remain open as of Dec 27.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
-->
---

<OperatorSlide class="final-talk" section="Roadmap">

<h1 class="final-title">Roadmap after v0.1</h1><div class="final-roadmap"><section><h3>v0.1</h3><p class="road-status">Standalone</p><ul class="final-list"><li>First public install, backup and restore</li><li>Improve documentation and installation experience</li></ul></section><section><h3>v0.2</h3><p class="road-status">HA</p><ul class="final-list"><li>Three-member HA and managed write isolation</li><li>Rebuild after volume loss</li><li>VM failure and network partition validation</li></ul></section><section><h3>Later</h3><p class="road-status">Broader usage</p><ul class="final-list"><li>Improvements from user feedback</li><li>Validate additional storage and deployment environments</li></ul></section></div><p class="final-bottom">v0.1 is a prerelease candidate as of Dec 27. HA remains a future validation goal.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">Roadmap</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2 milestone</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Draft release notes</a></p>

</OperatorSlide>

<!--
[80s]
Publication follows evidence review and maintainer approval. As of December 27 the separate main HA E2E failure after #1269 and the #94/#126/#127 gates still remain. v0.1 does not support production HA, transport encryption or verified CSI, and has a foreground deletion defect. Update release status before presenting. v0.2 targets managed write isolation and fault verification on the CUBRID engine HA foundation. Later environment expansion is a direction, not a promised version.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8107110049
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257
-->
---

<OperatorSlide class="final-talk" section="Q&amp;A">

<div class="final-closing"><BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="35" /><h1>Run CUBRID<br>on Kubernetes</h1><p class="final-sub">From v0.1 installation and restore toward broader HA validation</p><div class="final-bottom"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">github.com/cubrid-lab/cubrid-kubernetes-operator</a></div><p class="final-sub"><b>Q&amp;A</b> / Feedback and contributions are welcome</p><p class="final-notice">CUBRID Lab is independent and is not affiliated with, sponsored by or endorsed by CUBRID Corporation or the official CUBRID project. CUBRID is a trademark of its owner.</p></div>

</OperatorSlide>

<!--
[30s]
We built an Operator with separate management and SQL access paths and repeatedly validated standalone installation through fresh-cluster restore. We welcome feedback and contributions from CUBRID users and Operator developers. Questions?

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->
