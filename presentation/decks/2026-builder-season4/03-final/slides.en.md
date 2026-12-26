---
title: "CUBRID Kubernetes Operator — Final Presentation"
---

<OperatorSlide class="op-session" section="Project introduction">

<div class="op-cover">
  <BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Lab Operator icon" :height="72" />
  <p class="op-kicker">Builder Season 4 · Final presentation</p>
  <h1 class="op-title">CUBRID K8s Operator</h1>
  <p class="op-lead">After a database failure, when can the application safely write again?</p>
  <div class="op-meta"><b>CUBRID Lab</b><span>Yeongseon Choe · Gyeongjun Paik · Co-maintainers</span></div>
</div>

<OperatorFlow label="Scope of the presentation" :steps="[['Project background'], ['What v0.1 is', '', 'project'], ['How v0.1 is verified']]" />

</OperatorSlide>

<!--
[about 0:45]
We are Yeongseon Choe and Gyeongjun Paik, the CUBRID Lab Operator co-maintainers. We'll start with the official Operator and the problem we want to solve, then show what our first release, v0.1, contains and how we verify it.
-->

---

<OperatorSlide class="op-session" section="Project background">

<ChapterDivider number="01" title="Project background" subtitle="From the official Operator to the recovery problem we chose" />

<OperatorFlow label="Project background" :steps="[['Official Operator'], ['Same test setup'], ['Recovery question', '', 'project']]" />

</OperatorSlide>

<!--
[about 0:20]
Start with the components of the official Operator and what each component does.
-->

---

<OperatorSlide class="op-compact op-session" section="Project background">

<h1 class="op-title">How the official CUBRID Operator works</h1>

<OperatorFlow label="Official Operator control path" :steps="[['CubridDB resource', 'Declares the database configuration'], ['CubridDB controller', 'Reconciles the StatefulSet'], ['CUBRID database Pods', 'Host the Broker and CUBRID HA', 'engine']]" />

<OperatorFlow label="Official Operator SQL path" :steps="[['Application', 'Sends SQL'], ['Broker Service', 'Routes to ready Broker endpoints'], ['Broker inside the DB Pod', 'Forwards SQL'], ['CUBRID HA', 'Elects the primary and replicates', 'engine']]" />

<p class="op-caption">CUBRID HA elects the primary and handles replication. <a href="https://github.com/CUBRID/cubrid-operator">Official Operator</a> · <a href="https://github.com/CUBRID/cubrid-operator/blob/develop/docs/broker-endpoint-controller.en.md">Broker endpoint controller</a></p>

</OperatorSlide>

<!--
[about 1:15]
A CubridDB custom resource describes the database. The official controller reconciles a StatefulSet for the database Pods. The Broker runs in those Pods. The endpoint reconciler checks Broker ports and updates the Service endpoints. CUBRID high availability manages primary election and replication.
-->

---

<OperatorSlide class="op-compact op-session" section="Project background">

<h1 class="op-title">Two deletions exposed different recovery behavior</h1>

<OperatorFlow label="Official Operator" :steps="[['First forced deletion', 'Writes resumed'], ['Second forced deletion', 'No new primary observed'], ['Cleanup at 31 min', 'Writes had not resumed']]" />

<OperatorFlow label="CUBRID Lab Operator" :steps="[['First forced deletion', 'Longer write interruption than the official Operator'], ['Second forced deletion', 'A new primary was elected'], ['Writes resumed', 'Client received a SQL acknowledgment', 'project']]" />

<p class="op-caption">Observations from this two-deletion test. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/122">Lab test record</a></p>

</OperatorSlide>

<!--
[about 1:30]
We forced primary Pod deletion twice in the same test setup. The Lab Operator saw a longer interruption after the first deletion. After the second deletion, writes resumed with the Lab Operator. In the official Operator run, no new primary had been elected by cleanup, 31 minutes later. These were observations from this particular comparison.
-->

---

<OperatorSlide class="op-compact op-session" section="Project background">

<h1 class="op-title">When can the application safely write again?</h1>

<OperatorFlow label="Safe write resumption" :steps="[['Primary uncertain', 'Members can disagree after a failure'], ['Close the managed write path', 'End existing connections and block new ones', 'project'], ['Verify the evidence', 'Reopen once safety conditions are met']]" />
<OperatorFlow label="When data recovery is needed" :steps="[['Lost volume or replacement cluster'], ['Rebuild or restore from backup', '', 'storage'], ['Verify the data in SQL']]" />

</OperatorSlide>

<!--
[about 1:00]
A running database Pod alone cannot tell us whether application writes should resume. We want to block writes while the primary is uncertain and show the evidence for reopening. When a volume is lost or a backup is moved to a new cluster, we also need to verify the recovered data.
-->

---

<OperatorSlide class="op-session" section="What v0.1 is">

<ChapterDivider number="02" title="What v0.1 is" subtitle="A standalone cluster with one member, and its backup and restore paths" />

<OperatorFlow label="Components" :steps="[['Operator', 'Controls the cluster'], ['Instance Manager', 'Member status and backups'], ['Broker Service', 'The application SQL path']]" />

</OperatorSlide>

<!--
[about 0:20]
v0.1 supports only a standalone cluster with one member. This chapter shows what the Operator creates and where the application's SQL and the backups go.
-->

---

<OperatorSlide class="op-compact op-session" section="What v0.1 is">

<h1 class="op-title">The Operator creates the member and its routes</h1>

<OperatorFlow label="Cluster control" :steps="[['CubridCluster', 'Declares one member'], ['Operator', 'StatefulSet, Brokers, token Secret', 'project'], ['Database Pod', 'CUBRID and the Instance Manager', 'engine']]" />

<OperatorFlow label="Application SQL path" :steps="[['Application'], ['-rw Service', 'Reads and writes'], ['Broker'], ['CUBRID member', 'One server', 'engine']]" />

<OperatorFlow label="Backup and restore" :steps="[['CubridBackup', 'Requests a backup'], ['Instance Manager', 'Uploads to S3-compatible storage', 'storage'], ['New cluster', 'Restore, then compare rows in SQL']]" />

<p class="op-caption">-ro reads the same server and refuses writes (-581). HA write isolation is a <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2</a> goal; see the appendix.</p>

</OperatorSlide>

<!--
[about 1:30]
When a CubridCluster declares one member, the Operator creates the StatefulSet, the Brokers and the Instance Manager token Secret. CUBRID and the Instance Manager run together in the database Pod. The application sends SQL through the -rw Service and a Broker. The -ro Service reads the same server and refuses writes with -581. The Instance Manager uploads backups to S3-compatible storage, and a restore always goes into a new cluster, after which the rows are compared through SQL.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/README.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/operations/backup-restore.md
-->

---

<OperatorSlide class="op-compact op-session" section="What v0.1 is">

<h1 class="op-title">v0.1 is narrowed to standalone clusters</h1>

<OperatorFlow label="In v0.1" :steps="[['One member', 'Standalone CUBRID 11.4'], ['Managed read/write and read-only Services', '-rw and -ro; -ro refuses writes'], ['Backup and new-cluster restore', 'S3-compatible storage', 'storage'], ['Authentication, retention, status', 'Secret-backed password, data kept on delete', 'project']]" />

<OperatorFlow label="Limits of v0.1" :steps="[['One member', 'If the member, node or volume stops, so does the database'], ['Restore only into a new cluster'], ['Standalone installer profile', 'Requests to create an HA cluster are refused']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md">Draft v0.1.0 release notes</a></p>

</OperatorSlide>

<!--
[about 1:15]
On December 16 the team narrowed v0.1 to standalone clusters with one member, because the HA tests still had conditions that did not pass. v0.1 covers creating and deleting a cluster with SQL checks, the read/write and read-only Services, backup and restore into a new cluster, the Secret-backed password, keeping data on deletion, and truthful status. With one member, the database stops when that member, its node or its volume stops, and a restore goes only into a new cluster. With the standalone installer profile, the API server refuses a request to create an HA cluster.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/releases/v0.1.0.md
-->

---

<OperatorSlide class="op-session" section="How v0.1 is verified">

<ChapterDivider number="03" title="How v0.1 is verified" subtitle="Pin the candidate, reproduce it from the documents, then decide" />

<OperatorFlow label="Verification chapter" :steps="[['Pin the candidate'], ['Reproduce from the documents', '', 'project'], ['Release decision']]" />

</OperatorSlide>

<!--
[about 0:20]
Next: how we set what counts as a pass before testing, and how a pinned candidate is reproduced from the documents before the release decision.
-->

---

<OperatorSlide class="op-compact op-session" section="How v0.1 is verified">

<h1 class="op-title">Set the pass criteria before implementation</h1>

<OperatorFlow label="Scenario development method" :steps="[['Define pass criteria', 'For example, zero writes acknowledged after isolation'], ['Automate in Kind', 'Check each code change'], ['Run in the VM lab', 'Observe power-off and network faults'], ['Repeat on a fixed candidate', 'Pin the commit, images and environment', 'project']]" />

<OperatorFlow label="What each run records" :steps="[['Before the fault', 'Log acknowledged SQL writes'], ['During isolation and recovery', 'Record timing and route status'], ['After recovery', 'Compare the rows through SQL']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126">Release qualification plan</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128">Demo follow-up</a></p>

</OperatorSlide>

<!--
[about 1:15]
We define passing criteria before implementation. Kind gives us repeatable Kubernetes checks. The VM lab is where we observe power-off and network conditions. We tie the status and elapsed time to the writes that the client actually received an acknowledgment for, and check the data after recovery. The final runs use the same pinned release candidate and test environment.
-->

---

<OperatorSlide class="op-compact op-session" section="How v0.1 is verified">

<h1 class="op-title">Reproduce the pinned candidate from the documents</h1>

<OperatorFlow label="Reproduction" :steps="[['Pin the candidate', 'Commit, image digests, installer hash'], ['Install', 'Apply only when the hash matches'], ['Check SQL and Brokers', '-rw writes, -ro refuses'], ['Back up and restore', 'Compare rows in a new cluster', 'storage']]" />

<OperatorFlow label="Documentation rehearsal" :steps="[['Agent in a new session', 'Ran steps 0–11 from the documents only'], ['Every step passed', 'arm64 Kind, not an independent reproduction'], ['10 documentation gaps fixed', 'Undefined variables, missing waits, role wording', 'project']]" />

<p class="op-caption">Decision of 2026-12-25: release evidence is an automated run of the pinned candidate, reviewed by the maintainer. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127">Reproduction record</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1263">Documentation fix PR</a></p>

</OperatorSlide>

<!--
[about 2:00]
A release candidate is pinned by its commit, image digests and installer hash. Whoever reproduces it follows only the documents: compare the installer hash, install, check the SQL and Broker paths, then restore a backup into a new cluster and compare the rows. On December 24 an agent in a new session ran steps 0 to 11 from the documents alone, and every step passed. It was an agent run on arm64 Kind, so it does not count as the independent reproduction. The rehearsal found 10 documentation gaps, such as undefined variables, missing waits and the role shown for a standalone member, and we fixed them. A run the maintainer did from the documents, with an agent typing the commands, also found that the install guide left out the standalone profile, and that was fixed. On December 25 the release evidence was set: the pinned candidate runs through the automated reproduction workflow, and the maintainer reviews its report and logs. The automated run passed every step all three times. No person followed the documents by hand, and the release notes say so.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/testing/v0.1-reproduction-kit.md
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1263
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127
-->

---

<OperatorSlide class="op-compact op-session" section="How v0.1 is verified">

<h1 class="op-title">The evidence decides the release</h1>

<OperatorFlow label="Release decision" :steps="[['Pin the candidate', 'Commit, images and installer hash'], ['Automated run, reviewed', 'The maintainer reviews the report and logs'], ['Further checks', 'Load, authentication, failed restore, images'], ['Go/No-Go', 'Missing evidence means no release', 'project']]" />

<OperatorFlow label="Left as of 2026-12-26" :steps="[['Reproduction review', 'Recorded by the maintainer on #127'], ['Duration', 'Whether one 60-minute run is enough'], ['Image security', 'Review of the final images'], ['Release approval', 'Label, first publish, tag']]" />

<p class="op-caption">The 2026-12-26 checkpoint is No-Go, with the candidate kept; updated with the outcome before the talk. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127">Reproduction</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94">Release decision</a></p>

</OperatorSlide>

<!--
[about 1:00]
The maintainer reviews the automated reproduction of the pinned candidate, the further checks are completed, and then the Go/No-Go decides the release. In an agent run on December 26, all 3,600 commits survived a continuous 60-minute SQL load, and the table restored into a new cluster matched the source. Only the correct DBA password was accepted, and a failed restore did not start the engine. As an agent run it passes no condition by itself, and that day's checkpoint is No-Go. Still left: the maintainer's recorded review of the reproduction, a decision on whether one 60-minute run is enough, the security review of the final images, and the release approval. Without the evidence, there is no release.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/127
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/94
-->

---

<OperatorSlide class="op-compact op-session" section="Next steps">

<h1 class="op-title">HA and fault recovery continue in v0.2</h1>

<OperatorFlow label="v0.2 goals" :steps="[['Three-member HA', 'One primary and two replicas'], ['Write isolation', 'Verified under network partitions'], ['Rebuild a member that lost its volume', '', 'storage'], ['VM-lab fault tests', 'Power, network and node faults', 'project']]" />

<OperatorFlow label="v0.2 is decided the same way" :steps="[['We do not claim zero data loss', 'Writes lost in HA failover stay on record'], ['Pin and reproduce the candidate', 'The same procedure as v0.1'], ['Go/No-Go', 'Missing evidence means no release', 'project']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2">v0.2 milestone</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1035">Writes lost during failover</a> · The HA test results up to the second validation are in the appendix.</p>

</OperatorSlide>

<!--
[about 1:15]
HA and fault recovery are validated again in v0.2: three-member clusters, write isolation under network partitions, rebuilding a member that lost its volume, and VM-lab power and network faults. We do not claim zero data loss. HA failover tests recorded acknowledged writes that were lost, and that record stays. Like v0.1, v0.2 is released only after a pinned candidate is reproduced from the documents and passes the Go/No-Go.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/milestone/2
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1035
-->

---

<OperatorSlide class="op-session" section="Q&amp;A">

<div class="op-cover op-closing">
  <h1 class="op-title">Q&amp;A</h1>
  <p class="op-lead">Thank you</p>
  <p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">CUBRID Kubernetes Operator project</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator#a-minimal-example-not-for-production">Minimal install example</a></p>
  <BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="40" />
</div>

<OperatorFlow label="When writes can resume" :steps="[['Write route is closed'], ['What evidence would justify reopening?']]" />
<OperatorFlow label="When a restore is complete" :steps="[['Backup restore operation completed'], ['What SQL results would verify success?']]" />

</OperatorSlide>

<!--
[Q&A 6 min]
Thank you. We'd like to hear what evidence would convince you that the application can write again and what SQL checks you would require to verify a restore.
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
<p class="op-caption">Up to 73 writes acknowledged before isolation were missing from the new primary in partition testing. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6965740005">Data comparison record</a> · All of these are HA test records from the first two validations, not evidence for the v0.1 release.</p>

</OperatorSlide>

<!--
[Appendix, only if asked]
In Kind, the rebuild completed 40.2 seconds after the request and all rows were checked by 48.9 seconds. The run was blocked because the timing limit was unset. In the partition observation, the client received zero successful writes through the managed route after closure. All three fresh-cluster restores in the November 21 TCP rerun passed. Power-loss timing ran from the Kubernetes out-of-service mark on the powered-off node to the first acknowledged write. The three runs measured 26 to 38 seconds and each failed its overall timing or data criteria.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/118#issuecomment-7094428389
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6949042526
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1076#issuecomment-7058670146
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1003#issuecomment-7020479542
-->
