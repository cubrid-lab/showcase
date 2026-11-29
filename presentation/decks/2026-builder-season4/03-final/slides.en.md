---
title: "CUBRID Kubernetes Operator — Final Presentation"
---

<OperatorSlide class="op-session" section="Project introduction">

<div class="op-cover">
  <BrandMark name="cubrid-kubernetes-operator" alt="CUBRID Lab Operator icon" :height="72" />
  <p class="op-kicker">Builder Season 4 · Final presentation draft</p>
  <h1 class="op-title">CUBRID K8s Operator</h1>
  <p class="op-lead">After a database failure, when can the application safely write again?</p>
  <div class="op-meta"><b>CUBRID Lab</b><span>Yeongseon Choe · Gyeongjun Paik · Co-maintainers</span></div>
</div>

<OperatorFlow label="Scope of the presentation" :steps="[['Official Operator'], ['Lab architecture', '', 'project'], ['Verification scenarios']]" />

</OperatorSlide>

<!--
We are Yeongseon Choe and Gyeongjun Paik, the CUBRID Lab Operator co-maintainers. We'll start with the official Operator, explain why we are building a separate write-control path, and show the scenarios that guide our work.
-->

---

<OperatorSlide class="op-session" section="Project background">

<ChapterDivider number="01" title="Project background" subtitle="From the official Operator to the recovery problem we chose" />

<OperatorFlow label="Project background" :steps="[['Official Operator'], ['Same test setup'], ['Recovery question', '', 'project']]" />

</OperatorSlide>

<!--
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
We forced primary Pod deletion twice in the same test setup. The Lab Operator saw a longer interruption after the first deletion. After the second deletion, writes resumed with the Lab Operator. In the official Operator run, no new primary had been elected by cleanup, 31 minutes later. These were observations from this particular comparison.
-->

---

<OperatorSlide class="op-compact op-session" section="Project background">

<h1 class="op-title">When can the application safely write again?</h1>

<OperatorFlow label="Safe write resumption" :steps="[['Primary uncertain', 'Members can disagree after a failure'], ['Close the managed write path', 'End existing connections and block new ones', 'project'], ['Verify the evidence', 'Reopen once safety conditions are met']]" />
<OperatorFlow label="When data recovery is needed" :steps="[['Lost volume or replacement cluster'], ['Rebuild or restore from backup', '', 'storage'], ['Verify the data in SQL']]" />

</OperatorSlide>

<!--
A running database Pod alone cannot tell us whether application writes should resume. We want to block writes while the primary is uncertain and show the evidence for reopening. When a volume is lost or a backup is moved to a new cluster, we also need to verify the recovered data.
-->

---

<OperatorSlide class="op-session" section="Our architecture">

<ChapterDivider number="02" title="Our architecture" subtitle="Where the Lab Operator observes, isolates and recovers" />

<OperatorFlow label="Architecture chapter" :steps="[['Observe member roles', '', 'project'], ['Control write access', '', 'project'], ['Verify recovered data']]" />

</OperatorSlide>

<!--
Next, trace the Lab Operator’s control path and the application's SQL path.
-->

---

<OperatorSlide class="op-compact op-session" section="Our architecture">

<h1 class="op-title">The Lab Operator controls a separate write Broker</h1>

<OperatorFlow label="Observe database members" :steps="[['Lab Operator', 'Queries the member roles', 'project'], ['Instance Manager', 'Runs inside each database container'], ['CUBRID member', 'Current role and replication state', 'engine']]" />

<OperatorFlow label="Control write isolation" :steps="[['Lab Operator', 'Cannot confirm the primary', 'project'], ['Read/write Broker Deployment', 'Scales to zero during isolation']]" />

<OperatorFlow label="Lab Operator SQL path" :steps="[['Application', 'Sends SQL'], ['Service', 'Routes connections'], ['Read/write Broker', 'Forwards SQL', 'project'], ['CUBRID HA', 'Elects the primary and replicates data', 'engine']]" />

</OperatorSlide>

<!--
The Instance Manager reports roles from each member. If the Operator cannot confirm the primary, it can scale the separate read/write Broker Deployment to zero. The application normally sends SQL through a Service and Broker. The CUBRID engine manages primary election and replication.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/blob/main/docs/adr/0005-failover-split-brain.md
-->

---

<OperatorSlide class="op-compact op-session" section="Our architecture">

<h1 class="op-title">Write isolation and data recovery</h1>

<OperatorFlow label="Resume writes after a fault" :steps="[['Isolate writes', 'Close existing connections and block new ones'], ['Check safety evidence', 'Verify the primary and other members', 'project'], ['Reopen the route', 'Check the first successful SQL write']]" />

<OperatorFlow label="Rebuild a member that lost its volume" :steps="[['Operator approval', 'Confirm the target member'], ['Current primary backup', 'Apply it to the approved member', 'storage'], ['Rejoin as a replica', 'Check the restored data']]" />

<OperatorFlow label="Restore to a new cluster" :steps="[['Choose the backup', '', 'storage'], ['Restore to a fresh cluster'], ['Compare rows through SQL']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126">Required recovery scenarios</a></p>

</OperatorSlide>

<!--
Isolation closes the path for existing and new write connections. Writes resume only after the required evidence is verified. For a member that loses its volume, an operator approves the target before the Lab Operator rebuilds it from the current primary’s backup. Restoring a backup into a fresh cluster is a separate operation. Compare the expected data through SQL after recovery.
-->

---

<OperatorSlide class="op-session" section="Scenario-driven development">

<ChapterDivider number="03" title="Scenario-driven development" subtitle="Define the evidence before running the tests" />

<OperatorFlow label="Scenario chapter" :steps="[['Define pass criteria'], ['Record observations', '', 'project'], ['Repeat on the candidate']]" />

</OperatorSlide>

<!--
The scenarios tell us what to build, what to measure and how to decide whether a candidate passes.
-->

---

<OperatorSlide class="op-compact op-session" section="Scenario-driven development">

<h1 class="op-title">Set the pass criteria before implementation</h1>

<OperatorFlow label="Scenario development method" :steps="[['Define pass criteria', 'For example, zero writes acknowledged after isolation'], ['Automate in Kind', 'Check each code change'], ['Run in the VM lab', 'Observe power-off and network faults'], ['Repeat on a fixed candidate', 'Pin the commit, images and environment', 'project']]" />

<OperatorFlow label="What each run records" :steps="[['Before the fault', 'Log acknowledged SQL writes'], ['During isolation and recovery', 'Record timing and route status'], ['After recovery', 'Compare the rows through SQL']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126">Release qualification plan</a> · <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/128">Demo follow-up</a></p>

</OperatorSlide>

<!--
We define passing criteria before implementation. Kind gives us repeatable Kubernetes checks. The VM lab is where we observe power-off and network conditions. We tie the status and elapsed time to the writes that the client actually received an acknowledgment for, and check the data after recovery. The final runs use the same pinned release candidate and test environment.
-->

---

<OperatorSlide class="op-compact op-session" section="Scenario-driven development">

<h1 class="op-title">What the second validation measured</h1>

<div class="op-two" style="align-items: start">
  <OperatorFlow label="Kind · Volume rebuild" :steps="[['Rebuild completed', '40.2 s'], ['All rows checked', '48.9 s · verdict blocked']]" />
  <OperatorFlow label="VM · Network partition" :steps="[['Write route closed'], ['0 successful writes', 'Observed after closure', 'project']]" />
</div>
<div class="op-two" style="align-items: start">
  <OperatorFlow label="VM · Restore to a fresh cluster" :steps="[['Check restored rows'], ['3 passes', 'November 21 TCP rerun', 'project']]" />
  <OperatorFlow label="VM · Power-off" :steps="[['Mark the node out of service'], ['26–38 s to first write', 'Three runs · overall verdicts failed']]" />
</div>
<p class="op-caption">Up to 73 writes acknowledged before isolation were missing from the new primary in partition testing. <a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6965740005">Data comparison record</a></p>

</OperatorSlide>

<!--
In Kind, the rebuild completed 40.2 seconds after the request and all rows were checked by 48.9 seconds. The run was blocked because the timing limit was unset. In the partition observation, the client received zero successful writes through the managed route after closure. All three fresh-cluster restores in the November 21 TCP rerun passed. Power-loss timing ran from the Kubernetes out-of-service mark on the powered-off node to the first acknowledged write. The three runs measured 26 to 38 seconds and each failed its overall timing or data criteria.
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/118#issuecomment-7094428389
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/702#issuecomment-6949042526
https://github.com/cubrid-lab/cubrid-kubernetes-operator/pull/1076#issuecomment-7058670146
https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/1003#issuecomment-7020479542
-->

---

<OperatorSlide class="op-compact op-session" section="Scenario-driven development">

<h1 class="op-title">Release candidate validation is still pending</h1>

<OperatorFlow label="Release qualification" :steps="[['Pin one candidate', 'Record the source, images and environment'], ['Run required scenarios', 'Repeat fault and recovery checks and run a 24-hour soak', 'project'], ['Reproduce independently', 'Follow the documented installation, failover and restore'], ['Decide whether to release', 'Review all required evidence before deciding']]" />

<p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator/issues/126">Candidate validation requirements</a></p>

</OperatorSlide>

<!--
The release candidate still needs its own results. Run the required scenarios and the 24-hour soak on the same fixed candidate, then have another person reproduce the process from the documentation. The v0.1 decision remains open until the team reviews the required evidence.
-->

---

<OperatorSlide class="op-session" section="Q&amp;A">

<div class="op-cover op-closing">
  <h1 class="op-title">Q&amp;A</h1>
  <p class="op-lead">Thank you</p>
  <p class="op-caption"><a href="https://github.com/cubrid-lab/cubrid-kubernetes-operator">CUBRID Kubernetes Operator project</a></p>
  <BrandMark name="lockup-horizontal" alt="CUBRID Lab" :height="40" />
</div>

<OperatorFlow label="When writes can resume" :steps="[['Write route is closed'], ['What evidence would justify reopening?']]" />
<OperatorFlow label="When a restore is complete" :steps="[['Backup restore operation completed'], ['What SQL results would verify success?']]" />

</OperatorSlide>

<!--
Thank you. We'd like to hear what evidence would convince you that the application can write again and what SQL checks you would require to verify a restore.
-->
