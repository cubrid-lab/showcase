---
title: "CUBRID Kubernetes Operator — Final Presentation"
---

<OperatorSlide class="op-session" section="Project introduction">

<div class="op-cover">
  <BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Lab Operator icon" :height="72" />
  <p class="op-kicker">Builder Season 4 · Final presentation</p>
  <h1 class="op-title">CUBRID K8s Operator</h1>
  <p class="op-lead">Install CUBRID on Kubernetes, back it up and restore it into a new cluster</p>
  <div class="op-meta"><b>CUBRID Lab</b><span>Yeongseon Choe · Gyeongjun Paik · Co-maintainers</span></div>
</div>

<OperatorFlow label="Scope of the presentation" :steps="[['Project background'], ['What v0.1 is', '', 'project'], ['How v0.1 is verified'], ['Next steps']]" />

</OperatorSlide>

<!--
[about 0:45]
We are Yeongseon Choe and Gyeongjun Paik, the CUBRID Lab Operator co-maintainers. We are building an Operator that creates a CUBRID cluster on Kubernetes from one resource, restores backups into a new cluster and checks the data through SQL. We'll start with the official Operator, then show what v0.1, our first release, covers and how we verify it before publishing it.
-->

---

<OperatorSlide class="op-session" section="Project background">

<ChapterDivider number="01" title="Project background" subtitle="From the official Operator to the problem v0.1 solves" />


</OperatorSlide>

<!--
[about 0:20]
Start with the components of the official Operator, then the problem v0.1 solves.
-->

---

<OperatorSlide class="op-compact op-session" section="Project background">

<h1 class="op-title">Official and Lab Operator architecture</h1>

<table class="op-comparison"><thead><tr><th>Area</th><th>Official CUBRID Operator</th><th>CUBRID Lab v0.1</th></tr></thead><tbody>
<tr><td>Custom resources</td><td>CubridDB</td><td>CubridCluster, CubridBackup</td></tr>
<tr><td>DB control</td><td>Reconciles StatefulSet</td><td>StatefulSet + Instance Manager</td></tr>
<tr><td>SQL access</td><td>Broker in DB Pod and Service</td><td>Separate Brokers, -rw / -ro Services</td></tr>
<tr><td>Focus today</td><td>CUBRID HA election and replication</td><td>Standalone backup and fresh-cluster restore</td></tr>
</tbody></table>

<p class="op-caption">Architecture and scope comparison, not a safety or performance ranking. <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.en.md">Official Broker documentation</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Lab draft notes</a></p>

</OperatorSlide>

<!--
[about 1:15]
The official Operator reconciles the StatefulSet declared in CubridDB and connects ready Brokers through a Service. The engine handles HA election and replication. The Lab project uses separate Brokers, an Instance Manager inside the DB container and a CubridBackup resource. This release focuses on one member. This does not claim that the official project lacks backup support or performs worse. The historical comparison and its limits remain in the appendix.
-->

---

<OperatorSlide class="op-compact op-session" section="Project background">

<h1 class="op-title">Restore to the backup point</h1>

<div class="op-timeline"><div><small>01 Source</small><b>Committed rows</b><p>SQL ledger through the backup point</p></div><div><small>02 Backup</small><b>S3 object</b><p>Verify manifest and digest</p></div><div><small>03 Restore</small><b>Fresh standalone</b><p>Restore into a new cluster</p></div><div><small>04 Verify</small><b>Compare in SQL</b><p>Exclude post-backup writes</p></div></div>

<p class="op-boundary"><b>Limit:</b> if the member, node or volume stops, the DB stops. v0.1 has no automatic failover.</p>

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">Backup and restore guide</a></p>

</OperatorSlide>

<!--
[about 1:00]
Recovery in v0.1 returns to a backup point. Check more than object integrity: compare keys and values in SQL, exclude later writes and check that the restored cluster can accept a new write. This is not a guarantee about every application dataset or writes made after the backup.
-->

---

<OperatorSlide class="op-session" section="What v0.1 is">

<ChapterDivider number="02" title="What v0.1 is" subtitle="A standalone cluster with one member, and its backup and restore paths" />


</OperatorSlide>

<!--
[about 0:20]
v0.1 supports only a standalone cluster with one member. This chapter shows what the Operator creates and where the application's SQL and the backups go.
-->

---

<OperatorSlide class="op-compact op-session" section="What v0.1 is">

<h1 class="op-title">Architecture for a single member</h1>

<StandaloneArchitecture lang="en" /><p class="op-caption">-ro reads the same member and refuses writes (-581). <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md">Operations guide</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md">Backup and restore</a></p>

</OperatorSlide>

<!--
[about 1:30]
The Operator observes CubridCluster and CubridBackup and manages StatefulSet, Brokers and per-cluster IM tokens. The Instance Manager runs inside the database container with CUBRID, not as a sidecar. Applications reach the single DB through separate Brokers and the -rw or -ro Service. The Instance Manager writes backups to S3-compatible storage and a new cluster reads the backup on restore. The user provisions the object store. This is a logical topology, not a required placement of the object store.
-->

---

<OperatorSlide class="op-compact op-session" section="What v0.1 is">

<h1 class="op-title">Scope of the first experimental release</h1>

<table class="op-comparison"><thead><tr><th>Area</th><th>Test target and boundary</th></tr></thead><tbody>
<tr><td>One member</td><td>CUBRID 11.4, linux/amd64; Kubernetes 1.37 test target</td></tr>
<tr><td>Storage</td><td>RWO; only node-local tested; no CSI or zone-resilience claim</td></tr>
<tr><td>SQL and security</td><td>-rw / -ro, Secret-backed DBA password; no traffic encryption</td></tr>
<tr><td>Backup and restore</td><td>S3-compatible store; new cluster only; no automatic failover</td></tr>
<tr><td>Install and delete</td><td>Fresh cluster without existing CubridCluster or HA; default background deletion</td></tr>
</tbody></table>

<p class="op-caption">Experimental v1alpha1 API. Never install over existing HA. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Draft release notes</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1257">Foreground-delete issue</a></p>

</OperatorSlide>

<!--
[about 1:15]
On December 16 we narrowed the release to one member. The standalone installer rejects new HA objects, but admission does not stop reconciliation of existing objects, so install only into a fresh cluster. NetworkPolicy depends on an enforcing CNI; traffic is not encrypted. Retain and Delete have different meanings. A foreground-delete defect repeatedly recreates resources: use default background deletion and follow the documented uninstall procedure if stuck. The defect is not fixed.
-->

---

<OperatorSlide class="op-session" section="How v0.1 is verified">

<ChapterDivider number="03" title="How v0.1 is verified" subtitle="Pin the candidate, reproduce it from the documents, then decide" />


</OperatorSlide>

<!--
[about 0:20]
Next: how we set what counts as a pass before testing, and how a pinned candidate is reproduced from the documents before the release decision.
-->

---

<OperatorSlide class="op-compact op-session" section="How v0.1 is verified">

<h1 class="op-title">Backup and restore in the actual run logs</h1>

<div class="op-timeline"><div><small>Install</small><b>25–30 s</b><p>Source ready</p></div><div><small>SQL / Pod replacement</small><b>13 s</b><p>RW writes, RO reads/refuses writes, PVC UID kept</p></div><div><small>Backup</small><b>11 s</b><p>S3 manifest completed</p></div><div><small>Fresh restore</small><b>18–19 s</b><p>Restored cluster ready</p></div></div>

<table class="op-comparison"><thead><tr><th>SQL comparison (run 1)</th><th>Source</th><th>Restored cluster</th></tr></thead><tbody>
<tr><td>Backed-up row IDs</td><td>1, 2</td><td>1, 2 (match)</td></tr>
<tr><td>Write after restore</td><td>Still rows 1, 2</td><td>New write succeeded</td></tr>
</tbody></table>

<p class="op-caption">Observed in three automated runs on Dec 25. Log summary, not a recording or an RTO guarantee. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/51809340321">Run 1</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8070399606">Three-run record</a></p>

</OperatorSlide>

<!--
[about 1:30]
Three automated reproductions used the same candidate. These are actual log observations. In the first run both backed-up rows were restored, then a new write succeeded in the restored cluster while the source stayed unchanged. The times are separate measured steps, not a production recovery-time promise. The demo recording is not final; this slide can serve as a log-based fallback.
-->

---

<OperatorSlide class="op-compact op-session" section="How v0.1 is verified">

<h1 class="op-title">Repeated runs and a 60-minute workload</h1>

<p class="op-kicker">Automated reproduction, Dec 25, same candidate, Linux/amd64 Kind</p>

<div class="final-metrics">
  <div><strong>33/33</strong><b>Steps passed</b><small>11 steps × 3 runs</small></div>
  <div><strong>3/3</strong><b>Reproductions completed</b><small>Separate fresh Kind clusters</small></div>
</div>

<p class="op-kicker">60-minute SQL workload, Dec 26, agent report; raw-log review pending</p>

<div class="final-metrics">
  <div><strong>3,600</strong><b>Acknowledged commits</b><small>Reported all matched</small></div>
  <div><strong>238/238</strong><b>Read checks</b><small>Reported zero failures</small></div>
  <div><strong>0</strong><b>Container restarts</b><small>One node, one run</small></div>
</div>

<p class="op-caption">Candidate 7bade1c3; installer SHA-256 185503d0…e6ec0. Agent ZIP check complete; maintainer review pending. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127#issuecomment-8107100623">Reproduction evidence</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126#issuecomment-8087714965">60-minute report</a></p>

</OperatorSlide>

<style scoped>
.final-metrics { display: flex; gap: 26px; align-items: stretch; }
.final-metrics > div { flex: 1; display: grid; gap: 3px; border-top: 2px solid var(--blue); padding: 7px 0 2px; min-width: 0; }
.final-metrics strong { font-size: 36px; line-height: 1.1; font-weight: 820; color: var(--blue); font-variant-numeric: tabular-nums; }
.final-metrics b { font-size: 16px; line-height: 1.35; }
.final-metrics small { color: var(--muted); font-size: 13px; line-height: 1.3; }
</style>

<!--
[about 1:45]
We pinned the source commit 7bade1c3a3ab6ba5335613e0cd492fd3140016d5, both image digests and installer hash. An agent rehearsal on arm64 found ten documentation defects and we fixed them. A separate maintainer-assisted arm64/Rosetta run did not run Step 0 and missed the live Step 10 phase transitions. The three Dec 25 automated runs passed 33 of 33 steps; the agent checked the actual ZIPs, logs and hashes. This is not an independent human following the instructions by hand. A Dec 26 agent report describes 3600 commits, 238 successful read checks, no restarts, and matching 3600-row restore digest. The raw manual logs and maintainer review remain outstanding. The short repetitions and the one-hour workload are distinct evidence; do not add them together.
-->

---

<OperatorSlide class="op-compact op-session" section="How v0.1 is verified">

<h1 class="op-title">Release decision on Dec 27: No-Go</h1>

<p class="op-lead">Candidate retained · documentation PR #1269 merged · not released</p>

<table class="op-comparison"><thead><tr><th>Gate</th><th>Status on Dec 27</th></tr></thead><tbody>
<tr><td>Test amount</td><td>Three reproductions + one 60-minute run accepted as the amount, not the result</td></tr>
<tr><td>Candidate evidence</td><td>Maintainer review of #127 and original #126 manual evidence pending</td></tr>
<tr><td>Security and deletion</td><td>Final-image security and foreground-delete residual risk pending</td></tr>
<tr><td>Main CI</td><td>One post-merge HA rebuild E2E failed; disposition pending</td></tr>
<tr><td>Release authorization</td><td>Installer, isolation, auth verifier and #94 approval pending</td></tr>
</tbody></table>

<p class="op-caption">Update with actual status before the talk. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94">Release decision</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1269">Documentation PR</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/actions/runs/52045614264/job/160924429979">Main failure</a></p>

</OperatorSlide>

<!--
[about 1:15]
The Dec 26 maintainer decision set the amount of tests, not acceptance of their results. Automated ZIP review and the agent workload report are evidence pending maintainer acceptance. Final-image security (the prior upstream base OS-package risk acceptance is scoped), failed restores, authentication, installation and isolation evidence and #1257 residual risk need review. #1269 merged, but one HA rebuild E2E failed on post-merge main. That does not establish a standalone regression on the pinned candidate or justify ignoring the failure. No tag or publication took place. Update from the actual #94 decision immediately before presenting.
-->

---

<OperatorSlide class="op-compact op-session" section="Next steps">

<h1 class="op-title">HA and fault recovery are v0.2 goals</h1>

<div class="op-split"><div><h3 class="op-split-label">v0.1 · experimental</h3><ul class="op-list"><li>Create and connect to one member</li><li>Backup and restore to a fresh cluster</li><li>Release decision after evidence review</li></ul></div><div><h3 class="op-split-label">v0.2 · research and validation</h3><ul class="op-list"><li>Three-member HA and managed-write isolation during partitions</li><li>Rebuild a member after volume loss and compare data</li><li>VM power and network fault tests</li></ul></div></div>

<p class="op-boundary"><b>Principle:</b> closing the managed route is not complete DB fencing. Preserve earlier missing-row observations and failed HA verdicts.</p>

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2 milestone</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128">Second-review feedback and demo</a></p>

</OperatorSlide>

<!--
[about 1:15]
Goals for v0.2 are three-member HA, testing SQL write isolation for established and new connections during partitions, rebuilding after lost volume, and VM power/network faults. Managed-RW isolation is not complete fencing of direct DB clients. Keep records of acknowledged IDs missing from the new primary at the observed read point. Without later reconciliation do not assert permanent loss, and do not claim zero data loss.
-->

---

<OperatorSlide class="op-session" section="Q&amp;A">

<div class="op-cover op-closing">
  <h1 class="op-title">Q&amp;A</h1>
  <p class="op-lead">Thank you</p>
  <p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">CUBRID Kubernetes Operator project</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md">Candidate reproduction guide (pre-release)</a></p>
  <BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="40" />
</div>

<OperatorFlow label="Release evidence" :steps="[['Automated run, reviewed by the maintainer'], ['Would this be enough to release?']]" />
<OperatorFlow label="When a restore is complete" :steps="[['Backup restore operation completed'], ['What SQL results would verify success?']]" />

</OperatorSlide>

<!--
[Q&A 6 min]
Thank you. We'd like to hear what evidence you look for before releasing a database tool.
Anticipated questions: Why not HA? Unmet HA criteria led to the narrower first release. Is recovery lossless? We compare controlled rows at the backup point, not later commits. Is it released? Answer only with the actual #94 decision before the event. Is automated reproduction a human-run test? No; distinguish it from actual maintainer review.
-->

---

<OperatorSlide class="op-compact op-session" section="Appendix · HA research record">

<h1 class="op-title">Two deletions exposed different recovery behavior</h1>

<OperatorFlow label="Official Operator" :steps="[['First forced deletion', 'Writes resumed'], ['Second forced deletion', 'No new primary observed'], ['Cleanup at 31 min', 'Writes had not resumed']]" />

<OperatorFlow label="CUBRID Lab Operator" :steps="[['First forced deletion', 'Longer write interruption than the official Operator'], ['Second forced deletion', 'A new primary was elected'], ['Writes resumed', 'Client received a SQL acknowledgment', 'project']]" />

<p class="op-caption">One historical HA comparison (mutable official image tag); no general superiority or v0.1 release claim. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">Lab test record</a></p>

</OperatorSlide>

<!--
[about 1:30]
We forced primary Pod deletion twice in the same test setup. The Lab Operator saw a longer interruption after the first deletion. After the second deletion, writes resumed with the Lab Operator. In the official Operator run, no new primary had been elected by cleanup, 31 minutes later. These were observations from this particular comparison.
-->

---

<OperatorSlide class="op-compact op-session" section="Appendix · HA research record">

<h1 class="op-title">The Lab Operator controls a separate write Broker</h1>

<OperatorFlow label="Observe database members" :steps="[['Lab Operator', 'Queries the member roles', 'project'], ['Instance Manager', 'Runs inside each database container'], ['CUBRID member', 'Current role and replication state', 'engine']]" />

<OperatorFlow label="Control write isolation" :steps="[['Lab Operator', 'Cannot confirm the primary', 'project'], ['Read/write Broker Deployment', 'Scales to zero during isolation']]" />

<OperatorFlow label="Lab Operator SQL path" :steps="[['Application', 'Sends SQL'], ['Service', 'Routes connections'], ['Read/write Broker', 'Forwards SQL', 'project'], ['CUBRID HA', 'Elects the primary and replicates data', 'engine']]" />

<p class="op-caption">Observing HA members and isolating writes are <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> goals. v0.1 supports only standalone clusters with one member.</p>

</OperatorSlide>

<!--
[Appendix, only if asked]
The Instance Manager reports roles from each member. If the Operator cannot confirm the primary, it can scale the separate read/write Broker Deployment to zero. The application normally sends SQL through a Service and Broker. The CUBRID engine manages primary election and replication. This HA control is a v0.2 goal and is not part of v0.1.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md
-->

---

<OperatorSlide class="op-compact op-session" section="Appendix · HA research record">

<h1 class="op-title">Write isolation and data recovery</h1>

<OperatorFlow label="Resume writes after a fault" :steps="[['Isolate writes', 'Close existing connections and block new ones'], ['Check safety evidence', 'Verify the primary and other members', 'project'], ['Reopen the route', 'Check the first successful SQL write']]" />

<OperatorFlow label="Rebuild a member that lost its volume" :steps="[['Operator approval', 'Confirm the target member'], ['Current primary backup', 'Apply it to the approved member', 'storage'], ['Rejoin as a replica', 'Check the restored data']]" />

<OperatorFlow label="Restore to a new cluster" :steps="[['Choose the backup', '', 'storage'], ['Restore to a fresh cluster'], ['Compare rows through SQL']]" />

<p class="op-caption">v0.1 includes the standalone backup and the restore into a new cluster. Resuming writes and rebuilding a member are <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> goals. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126">Required recovery scenarios</a></p>

</OperatorSlide>

<!--
[Appendix, only if asked]
Isolation closes the path for existing and new write connections. Writes resume only after the required evidence is verified. For a member that loses its volume, an operator approves the target before the Lab Operator rebuilds it from the current primary’s backup. Restoring a backup into a fresh cluster is a separate operation. Compare the expected data through SQL after recovery. Of these, v0.1 includes the backup of a standalone cluster and the restore into a new cluster.
-->

---

<OperatorSlide class="op-compact op-session" section="Appendix · HA research record">

<h1 class="op-title">What the second validation measured</h1>

<div class="op-two" style="align-items: start">
  <OperatorFlow label="Kind · Volume rebuild" :steps="[['Rebuild completed', '40.2 s'], ['All rows checked', '48.9 s · verdict blocked']]" />
  <OperatorFlow label="VM · Network partition" :steps="[['Write route closed'], ['0 successful writes', 'Observed after closure', 'project']]" />
</div>
<div class="op-two" style="align-items: start">
  <OperatorFlow label="VM · Restore to a fresh cluster" :steps="[['Check restored rows'], ['3 passes', 'November 21 TCP rerun', 'project']]" />
  <OperatorFlow label="VM · Power-off" :steps="[['Mark the node out of service'], ['26–38 s to first write', 'Three runs · overall verdicts failed']]" />
</div>
<p class="op-caption">Separate historical partition runs found 13 (Nov 17) and up to 73 acknowledged IDs missing from the new primary at observation, not proven permanent loss. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6965740005">Data comparison record</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6951669544">13-ID record</a> · All of these are HA test records from the first two validations, not evidence for the v0.1 release.</p>

</OperatorSlide>

<!--
[Appendix, only if asked]
In Kind, the rebuild completed 40.2 seconds after the request and all rows were checked by 48.9 seconds. The run was blocked because the timing limit was unset. In the partition observation, the client received zero successful writes through the managed route after closure. All three fresh-cluster restores in the November 21 TCP rerun passed. Power-loss timing ran from the Kubernetes out-of-service mark on the powered-off node to the first acknowledged write. The three runs measured 26 to 38 seconds and each failed its overall timing or data criteria.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/118#issuecomment-7094428389
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6949042526
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1076#issuecomment-7058670146
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1003#issuecomment-7020479542
-->
