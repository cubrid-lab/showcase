---
title: "CUBRID Kubernetes Operator — Final presentation"
---

<OperatorSlide class="final-talk" section="Project">

<div class="final-hero"><section><p class="op-kicker">Builder Season 4 final presentation</p><h1>CUBRID Kubernetes<br>Operator</h1><p class="final-sub">An open-source Operator for running CUBRID databases on Kubernetes</p><p class="final-team"><b>CUBRID Lab</b><br>Yeongseon Choe, Gyeongjun Paik / Co-maintainers</p></section><BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Kubernetes Operator" :height="184" /></div>

</OperatorSlide>

<!--
[25s]
Hello, we are Yeongseon Choe and Gyeongjun Paik from CUBRID Lab. We will start with what an operator needs to check after a database fault, explain our architectural choices, and show what the first version implements.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->

---

<OperatorSlide class="final-talk final-tight" section="Agenda">

<h1 class="final-title">Agenda</h1><div class="final-agenda"><div class="agenda-row"><span class="agenda-index">01</span><b>Project introduction</b><span class="agenda-pages">3</span></div><div class="agenda-row"><span class="agenda-index">02</span><b>The problem</b><span class="agenda-pages">4–5</span></div><div class="agenda-row"><span class="agenda-index">03</span><b>Architecture comparison and design choices</b><span class="agenda-pages">6–13</span></div><div class="agenda-row"><span class="agenda-index">04</span><b>Scenario-based development</b><span class="agenda-pages">14–15</span></div><div class="agenda-row"><span class="agenda-index">05</span><b>v0.1 features, demos and validation</b><span class="agenda-pages">16–22</span></div><div class="agenda-row"><span class="agenda-index">06</span><b>Future plans</b><span class="agenda-pages">23–24</span></div><div class="agenda-row"><span class="agenda-index">07</span><b>Q&amp;A</b><span class="agenda-pages">25</span></div></div>

</OperatorSlide>

<!--
[10s]
I will introduce the problem, compare the architectures and design choices, explain our development method, then show the v0.1 results and future plans.
-->

---

<OperatorSlide class="final-talk" section="Project introduction">

<h1 class="final-title">CUBRID Kubernetes Operator</h1><p class="final-sub">CUBRID is a relational database. The Operator manages its setup and operations on Kubernetes.</p><div class="final-path project-flow"><div class="node">User<small>Specify DB settings and jobs</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Operator<small>Apply settings and manage DB jobs</small></div><span class="arr" aria-hidden="true">→</span><div class="node">CUBRID<small>Install, connect, back up and restore</small></div></div><div class="final-columns"><section class="final-panel neutral"><h3>Project goal</h3><p>Track database operations after installation and check SQL and data after a fault or restore.</p></section><section class="final-panel"><h3>Who it is for</h3><p>DevOps and platform engineers adopting CUBRID on Kubernetes, and database administrators</p></section></div><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">Project README</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First validation</a></p>

</OperatorSlide>

<!--
[35s]
CUBRID is a relational database. An Operator reconciles a declared database configuration into Kubernetes resources. We want to coordinate access, backup and restore after installation, and check the results. This is an independent open-source project, not a claim to replace the official CUBRID Operator.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->

---

<OperatorSlide class="final-talk final-tight" section="The problem">

<h1 class="final-title">A recovered Pod: is the database recovered?</h1><p class="final-sub">Example: a database Pod (Kubernetes execution unit) stops during order processing</p><div class="final-path incident-flow"><div class="node incident-loss">DB Pod stops<small>Orders may be interrupted</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Pod recreated<small>Existing data disk reattached</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Pod Ready<small>Pod readiness check passes</small></div></div><div class="final-columns incident-checks"><section class="final-panel neutral"><h3>Platform engineer</h3><ul class="final-list"><li>Is the Pod running again?</li><li>Is its volume attached and is it Ready?</li></ul></section><section class="final-panel "><h3>Database administrator</h3><ul class="final-list"><li>Can SQL save new orders again?</li><li>Are orders saved before the fault still there?</li></ul></section></div><p class="final-bottom">Resuming service requires SQL and data checks as well as Pod status.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First presentation: problem definition</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">Operating scenarios</a></p>

</OperatorSlide>

<!--
[40s]
Imagine a DB Pod stopping while a service is saving orders. Kubernetes can recreate the Pod, attach the existing volume and display Ready. But we still need to check whether orders can be accepted again and whether previously committed orders remain. In HA, we would also need to determine which member may safely accept writes. This is an illustrative scenario, not a claim of a real customer incident. Our first version starts with SQL access, data persistence and restore checks on a single database.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
-->

---

<OperatorSlide class="final-talk final-tight" section="The problem">

<h1 class="final-title">Five questions about database operations</h1><table class="final-compare-table problem-map"><thead><tr><th style="width:27%">Situation</th><th style="width:40%">Question for the operator</th><th style="width:33%">Our approach</th></tr></thead><tbody><tr><th>DB Pod recreated</th><td>Can SQL run, and are previously committed rows still there?</td><td>SQL and data comparison</td></tr><tr><th>SQL access (Broker) settings</th><td>Can access settings change without replacing the DB Pod?</td><td>Separate Broker deployments</td></tr><tr><th>DB admin operation</th><td>If a response is lost, can we still check the backup job?</td><td>DB job API (Instance Manager)</td></tr><tr><th>Restore from backup</th><td>Can we verify a restore without touching the source DB?</td><td>Restore into a new cluster</td></tr><tr><th>High availability (HA) fault</th><td>Can we stop writes safely if it is unclear which DB should accept them?</td><td>Write isolation and recovery checks<br><span class="problem-future">Future HA goal</span></td></tr></tbody></table><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First presentation</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">Operating scenarios</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md">Broker ADR</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md">Management API ADR</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md">Restore ADR</a></p>

</OperatorSlide>

<!--
[45s]
These questions do not imply that the official Operator lacks features. They express the operating requirements that shaped our deployment and management choices. We separate access settings from the DB, track administrative jobs by ID, and keep the source database intact during restoration. SQL and data checks after Pod replacement are part of v0.1 validation. HA fault handling is a separate research and validation goal. Let us compare how the architectures approach these requirements.

Sources:
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Reference architecture">

<h1 class="final-title">Official CUBRID Operator architecture</h1><p class="final-sub">Each DB Pod includes the DB engine, SQL gateway (Broker) and DB management tool (CMS)</p><StandaloneArchitecture lang="en" variant="official" /><p class="final-bottom">Each DB Pod handles access and management. PVC requests persistent storage.</p><p class="final-source">Sources: <a href="https://github.com/CUBRID/cubrid-operator">https://github.com/CUBRID/cubrid-operator</a> / <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">Official Broker documentation</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First architecture comparison</a></p>

</OperatorSlide>

<!--
[45s]
The official CUBRID Operator provides HA status, storage and backup features. SQL travels through the Broker Service to a Broker inside the DB Pod. The Operator manages the DB with the CMS API and commands within the Pod. This diagram illustrates the logical structure per HA member. It does not claim missing features or general performance problems.

Sources:
https://github.com/CUBRID/cubrid-operator
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
-->

---

<OperatorSlide class="final-talk final-tight" section="Our architecture">

<h1 class="final-title">Separate SQL access from DB management</h1><p class="final-sub">Separate read/write (RW) and read-only (RO) Brokers. Instance Manager handles DB jobs.</p><StandaloneArchitecture lang="en" variant="lab" /><p class="final-bottom">Change Brokers independently and request DB jobs via Instance Manager.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">https://github.com/cubrid-lab/cubrid-kubernetes-operator</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">Operations guide</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">Backup and restore</a></p>

</OperatorSlide>

<!--
[45s]
The DB Pod contains CUBRID 11.4 and Instance Manager. Separate RW and RO Broker Deployments expose separate Services, both of which connect to the single standalone database. The Operator requests management operations through the IM API and reconciles the Broker and StatefulSet resources. Backups use S3-compatible object storage and restore into a new cluster. The Operator is not in the SQL path. Separating Brokers does not guarantee availability during single-database failures.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Our architecture">

<h1 class="final-title">How the two architectures differ</h1><table class="final-compare-table"><thead><tr><th style="width:14%">Area</th><th style="width:24%">Official Operator</th><th style="width:28%">Lab Operator</th><th style="width:34%">What Lab gains</th></tr></thead><tbody><tr><th>Deploy</th><td>Broker in DB Pod</td><td>Separate Broker Deployments</td><td>Change Broker settings independently</td></tr><tr><th>SQL access</th><td>Multiple Broker configs and available endpoints</td><td>Separate RW/RO Brokers and Services</td><td>Manage RW/RO access tier independently</td></tr><tr><th>DB admin</th><td>CMS API, in-Pod commands</td><td>Instance Manager API</td><td>Query DB state and request operations via API</td></tr><tr><th>Backup</th><td>BackupDB requests and scheduled backups</td><td>CubridBackup requests and S3 storage</td><td>Track backup files and integrity information</td></tr></tbody></table><p class="final-bottom">Different approaches to database operations. No claim of higher performance or availability.</p><p class="final-source">Sources: <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/api-reference.en.md">Official API</a> / <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md">Broker Endpoint</a> / <a href="https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation">First comparison</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">v0.1 reproduction guide</a></p>

</OperatorSlide>

<!--
[35s]
The official Operator supports multiple Broker configurations (spec.broker[]), readiness-based Broker endpoints, and BackupDB CR and scheduled backups. We compare operational boundaries and ownership, not missing functions. Lab separates Broker rollout from the database and tracks operations and artifacts through the IM API and backup manifest. The official HA setup and Lab standalone are not directly comparable performance or availability benchmarks.

Sources:
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/api-reference.en.md
https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.md
https://github.com/cubrid-lab/showcase/tree/main/events/2026-builder-season4/01-validation
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Design choice / Broker">

<h1 class="final-title">Limiting the scope of Broker changes</h1><p class="final-sub">Separate deployments let the Broker change without replacing the DB Pod</p><div class="final-path"><div class="node ">RW / RO Service<small>33000 / 33001</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Broker Deployment<small>ACCESS_MODE=RW / RO</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">CUBRID DB<small>Stable member DNS</small></div></div><div class="final-detail"><section><h3>Deployment boundary</h3><p>A Broker setting change can replace the Brokers while keeping the DB Pod.</p></section><section><h3>Access control</h3><p>Read/write and read-only access are separated. For future HA, Brokers select the write target without relying on an Operator master label.</p></section></div><p class="final-bottom">Trade-off: two Pods per RW/RO tier; Broker rollouts may end sessions. Both paths reach one DB.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md">Broker separation design</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md">Broker behavior test</a></p>

</OperatorSlide>

<!--
[45s]
A Broker per DB Pod is a valid deployment model. Lab chose a separate access-tier rollout boundary. For future HA the intent is to avoid making the write path depend on the Operator moving a master label, using native Broker selection instead. For standalone, both Brokers reach one database and POC-33 observed rejected writes with -581. Broker replacement may close existing sessions and more components must be managed.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0002-broker-routing.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Design choice / Instance Manager">

<h1 class="final-title">Tracking database administration jobs</h1><p class="final-sub">DB start, backup and restore commands need the database execution environment</p><div class="final-path"><div class="node ">Operator<small>Request and reconcile</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Instance Manager<small>Token-authenticated HTTP API</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Local CUBRID<small>server · backupdb · restoredb</small></div></div><div class="final-detail"><section><h3>Same container</h3><p>Share the CUBRID installation, execution environment and data volume in the DB container.</p></section><section><h3>Operation tracking</h3><p>Identify each request and job, record results on disk and query the previous job status on retry.</p></section></div><p class="final-bottom">Trade-off: maintain a separate image and authenticated API. No commands directly in Pods. v0.1 HTTP is unencrypted.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md">Instance Manager design</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md">Management API tests</a></p>

</OperatorSlide>

<!--
[45s]
A sidecar that only shares process visibility cannot readily run CLIs that depend on the CUBRID installation and local environment. The manager in the database container runs them, while the Controller uses an authenticated API. Long operations return 202 and an operation ID, and the controller polls the status instead of assuming success. PVC-backed records track operations across restarts, not a guarantee of success in every failure mode. v0.1 IM HTTP traffic is unencrypted.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0003-instance-manager.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Design choice / Backup and restore">

<h1 class="final-title">Checking a restore while preserving the source</h1><p class="final-sub">We tested native CUBRID behavior before defining restore safeguards</p><div class="final-path"><div class="node ">CubridBackup<small>Full backup</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3<small>Store files, then write verification list</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">New CubridCluster<small>Restore onto an empty data disk</small></div></div><div class="final-detail"><section><h3>Design reason</h3><p>A CUBRID experiment showed that restoredb -u can overwrite an existing database.</p></section><section><h3>Safety checks</h3><p>Select the backup with manifestUri and verify file sizes and hashes. Refuse a target with an existing DB.</p></section></div><p class="final-bottom">Keep the source and verify restored rows with SQL. Trade-off: a new data disk and separate restore environment.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0007-backup-execution.md">Backup design</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md">Restore design</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md">Restore behavior test</a></p>

</OperatorSlide>

<!--
[45s]
Instance Manager runs the backup locally. It uploads data files before writing the manifest, and recovery checks URI, metadata, file sizes and hashes. POC-11 found that repeating restoredb -u against an existing DB overwrote it instead of refusing. We chose fresh storage and safeguards against valid or ambiguous existing data. Scheduled backups and in-place restore are outside v0.1.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0007-backup-execution.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0008-restore-semantics.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/poc/RESULTS.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Our architecture">

<h1 class="final-title">v0.1 Kubernetes deployment topology</h1><StandaloneDeployment lang="en" /><p class="final-bottom">Applications read and write via separate Brokers that connect to the same single database.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/topology.md">System topology</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/broker.go">Broker Controller</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridcluster_controller.go">Cluster Controller</a></p>

</OperatorSlide>

<!--
[55s]
The names are the actual naming convention for an example cluster named demo. The API server stores the two custom resources. The manager hosts two reconcilers, while Kubernetes runs the workloads. Services select ready Broker Pods; the Brokers connect to the database at stable member DNS and TCP 1523. The API-managed objects include a broker-config ConfigMap, im-token Secret and NetworkPolicies. The DB container runs CUBRID and IM together; the PVC holds data and operation records. IM port 9090 uses bearer tokens but not mTLS in v0.1. The IM handles transfers to and from S3.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/topology.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/broker.go
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridcluster_controller.go
-->

---

<OperatorSlide class="final-talk final-tight" section="Our architecture">

<h1 class="final-title">How the Operator adjusts database state</h1><p class="final-sub">Compare the requested DB configuration (CubridCluster) with the running system</p><div class="final-path reconcile-flow"><div class="node ">Watch changes<small>DB settings and resources</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Apply settings<small>Service, Secret, StatefulSet</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Check DB and access<small>DB API, Broker configuration</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Report status<small>Status and events</small></div></div><section class="reconcile-secondary"><h3>Track each backup job via CubridBackup</h3><div class="final-path "><div class="node ">CubridBackup<small>Backup request</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">DB job API<small>Start and query operation ID</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3 upload<small>File list and checksum</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Backup status<small>Completed / Failed</small></div></div></section><p class="final-bottom">The Operator manages Kubernetes resources. Instance Manager executes database commands.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/reconciliation.md">Reconciliation</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/adr/0003-instance-manager.md">Instance Manager ADR</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridbackup_controller.go">Backup Controller</a></p>

</OperatorSlide>

<!--
[45s]
A reconcile starts after a change to a CubridCluster or an owned resource. The controller writes the headless and alias Services, IM Secret, NetworkPolicies and StatefulSet. Kubernetes runs the Pods and volumes. For standalone it observes IM state, configures the Broker tier and records conditions and events. Further events or a required requeue start another pass. Recovery polls until complete, and the separate backup controller follows an operation ID to report progress and its artifact.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/architecture/reconciliation.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/adr/0003-instance-manager.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/internal/controller/cubridbackup_controller.go
-->

---

<OperatorSlide class="final-talk final-tight" section="Development method">

<h1 class="final-title">We started with operating scenarios</h1><p class="final-sub">Define database behavior and acceptance criteria before implementing features</p><div class="final-path scenario-method"><div class="node ">Scenario<small>Expected behavior</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Experiment<small>PoC: CUBRID tests</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">Design<small>ADR: decision record</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Implement<small>Operator and DB API</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">Validate<small>Test clusters and VMs</small></div></div><div class="method-feedback"><span>Feed validation results into scenarios and design</span></div><div class="method-example"><section><h3>Example: backup and restore</h3><p>Insert data, back up the source, restore into a new DB and compare both SQL results.</p></section><section><h3>An experiment changed the design</h3><p>CUBRID could overwrite an existing DB, so we required an empty data disk for restore.</p></section></div><p class="final-bottom">Use both successful and failed tests to revise the design and scenarios.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">Operating scenarios</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/poc/RESULTS.md">CUBRID experiment results</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md">Roadmap</a></p>

</OperatorSlide>

<!--
[45s]
For the restore scenario, we first define a data insert, backup, restoration into a new DB, and comparison of SQL results in both databases. A native CUBRID PoC showed that restoredb -u could overwrite an existing DB. The ADR therefore specifies restoration only to an empty PVC. We implemented it through the Controller and IM and tested successful and failing paths in Kind. Other findings, including HA write safety, feed back into the scenarios and design.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/poc/RESULTS.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md
-->

---

<OperatorSlide class="final-talk final-tight readable-scope" section="Development method">

<h1 class="final-title">Operating scenarios: now and next</h1><p class="final-sub">First release targets one database (standalone). HA needs further validation.</p><div class="scenario-scope"><section><h3>v0.1 validation targets</h3><div class="scope-row"><b>Install / access</b><span>DB install, read/write SQL, data checks after Pod replacement</span></div><div class="scope-row"><b>Backup / restore</b><span>Full backup and restore into a new DB</span></div><div class="scope-row"><b>Delete policy</b><span>Keep or delete data disks</span></div><div class="scope-row"><b>Authentication</b><span>Basic DB admin and management API authentication; refusals</span></div><p class="scope-note">Backup and restore tested separately on a single DB.</p></section><section class="future"><h3>Future validation and development</h3><div class="scope-row"><b>HA setup</b><span>Multiple DBs and read/write access</span></div><div class="scope-row"><b>Failure response</b><span>DB, VM, Broker, Operator faults and network outages</span></div><div class="scope-row"><b>DB recovery</b><span>DB rejoin and rebuild after disk loss</span></div><div class="scope-row"><b>Updates</b><span>Node drain and rolling upgrades</span></div><p class="scope-note">HA, recovery and node drain: v0.2 / upgrades: v0.3+</p></section></div><p class="final-bottom">Defining a scenario is different from passing its tests.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md">Operating scenarios</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/standalone-release-profile.md">Standalone validation scope</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md">Roadmap</a></p>

</OperatorSlide>

<!--
[45s]
S00–S15 cover normal operations and faults; S16, rolling updates, is reserved and not yet written. On December 16, we narrowed the first release to standalone. Separate standalone tests are based on S11/S12; the original HA tests are not counted as passed. S14 also covers later token operation checks; v0.1 targets basic authentication and refusals.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/scenario-contract.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/docs/testing/standalone-release-profile.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/7bade1c3a3ab6ba5335613e0cd492fd3140016d5/ROADMAP.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 implementation">

<h1 class="final-title">What v0.1 implements</h1><p class="final-sub">Experimental version, CUBRID 11.4, one fresh database (standalone)</p><div class="final-capabilities"><section><h3>Installation and status</h3><ul class="final-list"><li>Configure DB and access addresses via CubridCluster</li><li>Keep saved data after Pod replacement and report status</li><li>Keep (default) or delete the data disk (known issue)</li></ul></section><section><h3>Access and authentication</h3><ul class="final-list"><li>Separate read/write and read-only access</li><li>Store DB admin credentials in Kubernetes Secrets</li><li>Per-cluster DB management API token</li></ul></section><section><h3>Backup</h3><ul class="final-list"><li>Request a full backup with CubridBackup</li><li>Backup file list and checksums in S3-compatible storage</li></ul></section><section><h3>Restore to a new cluster</h3><ul class="final-list"><li>Create a separate cluster, preserving the source</li><li>Verify backup files and report restore status</li></ul></section></div><p class="final-bottom">Use only the default Kubernetes deletion mode (background). Verified on Kind (Linux/amd64, RWO); no HA.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/commit/7bade1c3a3ab6ba5335613e0cd492fd3140016d5">v0.1 implementation code</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Draft release notes</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257">Known Delete-policy issue</a></p>

</OperatorSlide>

<!--
[40s]
v0.1 implements installation, access, backup and new-cluster restore for a fresh single CUBRID 11.4 database. Tests used Linux/amd64 Kind and node-local RWO. SQL row comparison is a separate validation method. The Experimental candidate does not guarantee HA or general production support.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 operations">

<h1 class="final-title">What can an operator observe in Kubernetes?</h1><p class="final-sub">CubridCluster and CubridBackup status report database and operation state</p><table class="final-compare-table detail-tests"><thead><tr><th>Status</th><th>Meaning</th></tr></thead><tbody><tr><th>Ready</th><td>Database readiness and initial restore state</td></tr><tr><th>BrokerReady</th><td>Both read/write and read-only Brokers are available</td></tr><tr><th>RoutingReady</th><td>Single database and read/write Broker are ready</td></tr><tr><th>CubridBackup status.phase</th><td>Pending, Running, Uploading, Completed, Failed</td></tr></tbody></table><p class="final-bottom">Healthy status still needs separate SQL and restored-data verification.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/observability.md">Status definitions</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">Backup and restore operations guide</a></p>

</OperatorSlide>

<!--
[30s]
Ready and BrokerReady differ. HAReady=False with HADisabled is normal for standalone. RoutingReady reports the ready DB and available write Broker, not the outcome of every SQL request. Backup Completed says the manager reported completion and the controller accepted artifact facts. Verify actual SQL and data separately.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/observability.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 demonstration / Install">

<h1 class="final-title">Demo: install CUBRID and read/write data</h1><div class="final-demo"><div class="final-terminal"><header>DB setup configuration (YAML excerpt)</header><pre>apiVersion: database.cubrid.io/v1alpha1&#10;kind: CubridCluster&#10;metadata:&#10;  name: source&#10;spec:&#10;  databases:&#10;  - name: appdb&#10;  highAvailability:&#10;    enabled: false&#10;  topology:&#10;    promotableMembers: 1&#10;    readReplicas: 0&#10;  version: "11.4" </pre></div><div class="final-terminal"><header>Installation and access test logs</header><pre>cubridcluster.database.cubrid.io/source created&#10;HAReady  False  HADisabled&#10;<strong>Ready  True  ClusterReady</strong>&#10;<strong>Source cluster ready after  30 s</strong>&#10;&#10;write through -rw committed&#10;read through -ro: [(1, 'through-rw')]&#10;<span class="warning">write through -ro refused: ... errno=-581</span>&#10;<strong>BROKER-CHECK-OK</strong></pre></div></div><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321">Dec 25 UTC automated run 1 / install and SQL logs</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">Original ZIP</a></p><p class="final-source">DB created, writes and reads succeeded, and read-only writes were refused. Shortened excerpts.</p>

</OperatorSlide>

<!--
[40s]
Shown excerpts from source-cluster.yaml, step_5 and step_7. Run 1 reached source Ready in 30 seconds; RW committed, RO read a row and rejected a write with -581. HAReady=False is intended in standalone. The shortened YAML omits required storage and object-store settings. This is actual log replay rather than a recorded live demo.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 demonstration / Backup and restore">

<h1 class="final-title">Demo: restore a new cluster from an S3 backup</h1><div class="final-path"><div class="node ">source<small>Source DB</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">CubridBackup<small>Full backup</small></div><span class="arr" aria-hidden="true">→</span><div class="node strong">S3<small>File list and checksums</small></div><span class="arr" aria-hidden="true">→</span><div class="node ">restored<small>Fresh independent DB</small></div></div><div class="final-demo"><div class="final-terminal"><header>Backup log excerpt</header><pre>cubridbackup.database.cubrid.io/backup-1 created&#10;<strong>ok: backup phase is 'Completed'</strong>&#10;ok: backup Ready condition is 'True'&#10;<strong>Backup completed after  11 s</strong></pre></div><div class="final-terminal"><header>Restore log excerpt</header><pre>BootstrapReady  True  RecoveryComplete&#10;Ready  True  ClusterReady&#10;<strong>Restored cluster ready after  18 s</strong>&#10;ok: bootstrap mode is 'Recovery'</pre></div></div><p class="final-bottom">Backup 11 s and restore 18 s: small test data, not a guaranteed recovery time.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">Original backup and restore logs</a></p>

</OperatorSlide>

<!--
[40s]
Run 1 inserted a second row before creating a CubridBackup. Completion was observed after 11 s, then fresh restored cluster readiness after 18 s. The run used a small roughly 2.1 MB backup in the same Kind environment. The observations are not RTO or capacity claims. Ready is followed by SQL checks.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 demonstration / SQL verification">

<h1 class="final-title">Demo: compare restored rows using SQL</h1><p class="final-sub">SELECT id, note FROM install_check ORDER BY id;</p><div class="final-rows"><section><h3>Source (unchanged after restore)</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section><section><h3>Fresh restored cluster</h3><table><thead><tr><th>id</th><th>note</th></tr></thead><tbody><tr><td>1</td><td>installed</td></tr><tr><td>2</td><td>before backup</td></tr></tbody></table></section></div><div class="final-terminal"><header>Write to the restored DB — actual log excerpt</header><pre>1 row affected. (0.005000 sec) Committed. (0.000000 sec)&#10;<strong>ok: rows of restore_check on restored-0 is '1|'after-restore-20261225T155002Z''</strong></pre></div><p class="final-bottom">Both rows match. The new DB accepts writes and the source data remains unchanged.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880">Post-restore SQL validation log</a></p>

</OperatorSlide>

<!--
[35s]
The actual restored install_check query produced rows 1 installed and 2 before backup. We created restore_check in the restored database, wrote a row, then checked that the original install_check still had exactly the same two rows. This verifies the backed-up data and new-cluster write in this run. It does not establish zero-loss HA or all possible dataset integrity.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321
https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321/artifacts/17858425880
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 implementation">

<h1 class="final-title">Three successful install and restore runs</h1><p class="final-sub">Dec 25 UTC, three fresh Kubernetes test clusters (Kind)</p><div class="final-results final-verification"><section class="final-panel"><div class="final-big">33/33</div><h3>Automated steps passed (11 × 3 runs)</h3><div class="final-runs"><div class="final-run"><span>Run 1</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>Run 2</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div><div class="final-run"><span>Run 3</span><div class="final-ticks"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div><span>11/11</span></div></div><p class="final-mini">Install, read/write, backup, fresh restore and data comparison</p></section><section class="final-panel neutral"><h3>Separate 60-minute SQL run</h3><div class="final-stat-two"><div><b>3,600</b><p>Completed writes</p></div><div><b>238/238</b><p>Reads verified</p></div></div><p>Reported results from a single-node test.</p></section></div><p class="final-bottom">Results from a limited test environment. No production availability or lossless HA guarantee.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">Three reproduction runs</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">60-minute run report</a></p>

</OperatorSlide>

<!--
[45s]
The same candidate ran on three fresh Kind clusters, passing 11 steps on each run. 33/33 means 11 steps repeated three times, not 33 distinct tests. A separate 60-minute test report recorded 3600 acknowledged commits, 238/238 reads and no restarts. These observations do not establish a production SLA or lossless HA.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8116038453
-->

---

<OperatorSlide class="final-talk final-tight" section="v0.1 validation">

<h1 class="final-title">What happened when operations failed?</h1><p class="final-sub">Dec 24 and 26 test reports and three reproduction runs</p><table class="final-compare-table detail-tests"><thead><tr><th>Test</th><th>Observed result</th></tr></thead><tbody><tr><th>Interrupted upload</th><td>Backup marked failed, no completed backup package, source data unchanged</td></tr><tr><th>Invalid credentials</th><td>10 DB management requests rejected (HTTP 401), wrong DB passwords refused</td></tr><tr><th>Failed restore</th><td>DB did not start after interrupted download or repeated restore interruption</td></tr><tr><th>Pod replacement</th><td>Data disk and saved rows retained in three normal test runs</td></tr></tbody></table><p class="final-bottom">Observed cases only; these do not guarantee safety or security under every failure.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8113871300">Dec 24 report</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">Dec 26 report</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">Three runs</a></p>

</OperatorSlide>

<!--
[45s]
Success paths are not enough. The test report records a failed backup with an unchanged source after an upload interruption. The manager refused 10 invalid-token requests; two probes intentionally remained open. When recovery repeatedly failed, the DB was not started. Three automated runs also kept the PVC and data after Pod replacement. The separate reports come from agent runs. These tests do not establish safety in every failure.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94#issuecomment-8113871300
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623
-->

---

<OperatorSlide class="final-talk final-tight" section="Validation and release scope">

<h1 class="final-title">Why defer high availability beyond v0.1?</h1><p class="final-sub">We continue HA research (switching DBs after faults) and validate one database first</p><div class="final-timeline"><section><time>Oct–Nov</time><h3>HA code and virtual server tests</h3><p>Investigated DB health, write-target selection, replication and rebuilding.</p></section><section><time>Nov</time><h3>Write safety finding</h3><p>In some fault tests, the new primary DB lacked rows that had already been acknowledged as saved.</p></section><section><time>Dec 16</time><h3>Narrowed first release</h3><p>Narrowed to a fresh single DB because safe write failover was not established.</p></section></div><p class="final-bottom">Next: block unsafe writes, compare data after faults, and validate rebuilding. No zero-loss promise.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md">HA safety design</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">VM test record</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264">Scope decision</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">Roadmap</a></p>

</OperatorSlide>

<!--
[45s]
We originally targeted three-member HA. Some acknowledged rows were absent on the promoted member after faults. This does not establish permanent data loss, but it shows we had not established write safety. The earlier No-Go remains unchanged. On Dec 16 we narrowed v0.1 to fresh standalone. v0.2 targets failover, write isolation and rebuild validation, with no general HA performance or zero-loss claims.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/308#issuecomment-7774446264
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md
-->

---

<OperatorSlide class="final-talk final-tight" section="Roadmap">

<h1 class="final-title">Single database first, high availability next</h1><p class="final-sub">v0.1.0 Experimental candidate · As of Dec 27, 2026</p><div class="release-roadmap"><section class="current"><p class="stage-label">CURRENT CANDIDATE</p><h3>v0.1.0</h3><p class="road-status">Single DB (standalone)</p><ul class="final-list"><li>Install, connect, backup, restore</li><li>Disclose deletion and image risks</li><li>One fresh database</li></ul></section><section><p class="stage-label">FUTURE VALIDATION</p><h3>v0.2</h3><p class="road-status">High availability (HA)</p><ul class="final-list"><li>DB failover and blocking unsafe writes</li><li>Rebuild and SQL comparison</li><li>Server faults, network outages, long tests</li></ul></section><section><p class="stage-label">LATER PLANS</p><h3>v0.3+</h3><p class="road-status">Broader support</p><ul class="final-list"><li>Upgrades</li><li>Validate more storage types (CSI)</li><li>Optional monitoring</li></ul></section></div><p class="final-bottom">Start within the tested environment, then expand HA and supported environments in stages.</p><p class="final-source">Sources: <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Draft v0.1 release notes</a> / <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md">Roadmap</a></p>

</OperatorSlide>

<!--
[45s]
v0.1 targets a fresh single CUBRID 11.4 database, qualified in amd64 Kind with node-local RWO. Deleting a cluster in foreground mode has a known defect. Use the default background deletion; the fix is planned for v0.2. Image risks are planned for disclosure as known limitations. No transport encryption, CSI qualification or production HA is claimed. Future work covers failover, write isolation, rebuild and broader environments. Update release status before presentation.

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/ROADMAP.md
-->

---

<OperatorSlide class="final-talk" section="Q&amp;A">

<div class="final-closing"><BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="35" /><h1>Run CUBRID on Kubernetes<br>and check recovery</h1><p class="final-sub">Validate a single database first, then extend to high availability (HA).</p><div class="final-bottom"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">github.com/cubrid-lab/cubrid-kubernetes-operator</a></div><p class="final-sub"><b>Q&amp;A</b> / Feedback and contributions are welcome</p><p class="final-notice">CUBRID Lab is independent and is not affiliated with, sponsored by or endorsed by CUBRID Corporation or the official CUBRID project. CUBRID is a trademark of its owner.</p></div>

</OperatorSlide>

<!--
[20s]
We built an Operator with separate management and SQL access paths and repeatedly validated standalone installation through fresh-cluster restore. We welcome feedback and contributions from CUBRID users and Operator developers. Questions?

Sources:
https://github.com/cubrid-lab/cubrid-kubernetes-operator
-->
