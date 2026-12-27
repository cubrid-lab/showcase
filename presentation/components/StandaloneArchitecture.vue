<script setup>
const props = defineProps({ lang: { type: String, required: true } })
const ko = props.lang === 'ko'
</script>

<template>
  <div class="standalone-topology">
    <div class="cluster">
      <div class="cluster-label">{{ ko ? 'Kubernetes 관리 리소스와 접속 경로' : 'Kubernetes resources and access paths' }}</div>
      <div class="control">
        <div class="node"><b>CubridCluster / CubridBackup</b><small>{{ ko ? '선언형 구성 · 백업 요청' : 'Cluster spec and backup request' }}</small></div>
        <span class="connector" aria-hidden="true">→</span>
        <div class="node managed"><b>Operator</b><small>{{ ko ? '리소스 조정 · 상태 확인' : 'Reconcile resources and status' }}</small></div>
        <span class="connector" aria-hidden="true">→</span>
        <div class="node"><b>Secret</b><small>{{ ko ? '사용자 DBA Secret 참조 · IM 토큰' : 'DBA Secret reference · IM token' }}</small></div>
      </div>
      <div class="control-note">{{ ko ? 'Operator가 Broker·StatefulSet을 조정하고 IM API를 호출' : 'Operator reconciles Broker and StatefulSet resources and calls IM API' }} <span aria-hidden="true">↓</span></div>
      <div class="sql">
        <div class="node app"><b>{{ ko ? '앱' : 'Application' }}</b><small>SQL</small></div>
        <span class="connector" aria-hidden="true">→</span>
        <div class="brokers">
          <div class="node"><b>-rw:33000</b><small>{{ ko ? 'RW Service · 별도 Broker' : 'RW Service / separate Broker' }}</small></div>
          <div class="node"><b>-ro:33001</b><small>{{ ko ? 'RO Service · 별도 Broker' : 'RO Service / separate Broker' }}</small></div>
        </div>
        <span class="connector" aria-hidden="true">→</span>
        <div class="stateful">
          <div class="workload-label">StatefulSet · 1 Pod</div>
          <div class="engine"><b>CUBRID 11.4</b><b>Instance Manager</b><small>{{ ko ? '동일 DB 컨테이너' : 'Same database container' }}</small></div>
          <div class="volume">PVC · RWO</div>
        </div>
        <span class="connector backup" aria-hidden="true">↔</span>
        <div class="node store"><b>S3</b><small>{{ ko ? '호환 객체 저장소' : 'Compatible object store' }}</small><small>{{ ko ? '백업 / 새 클러스터 복원' : 'Backup / fresh restore' }}</small></div>
      </div>
      <p class="legend">{{ ko ? '논리 구성도: 두 Broker Service는 한 DB로 연결됩니다. 앱과 객체 저장소 위치는 고정하지 않습니다.' : 'Logical topology: both Broker Services connect to one DB. App and object-store placement may vary.' }}</p>
    </div>
  </div>
</template>

<style scoped>
.standalone-topology { font-size: 15px; line-height: 1.3; color: var(--ink); }
.cluster { border: 1.5px solid var(--line); border-radius: 10px; padding: 12px 14px 10px; }
.cluster-label, .workload-label { color: var(--blue); font-size: 13px; font-weight: 750; margin-bottom: 8px; }
.control { display: grid; grid-template-columns: minmax(0,1.3fr) 24px minmax(0,1fr) 24px minmax(0,1.05fr); align-items: stretch; }
.node { padding: 9px 10px; border: 1px solid var(--line); border-radius: 6px; background: var(--paper); display: flex; flex-direction: column; justify-content: center; gap: 3px; min-width: 0; }
.node small, .engine small { font-size: 12px; color: var(--muted); font-weight: 500; }
.managed { background: var(--blue-soft); border-color: var(--blue); color: var(--blue); }
.connector { display: flex; align-items: center; justify-content: center; color: var(--blue); font-weight: 700; font-size: 20px; }
.control-note { text-align: center; color: var(--blue); font-weight: 650; font-size: 13px; margin: 8px 0 10px; }
.sql { display: grid; grid-template-columns: minmax(0,.62fr) 20px minmax(0,1.1fr) 20px minmax(0,1.65fr) 24px minmax(0,.82fr); align-items: center; }
.brokers { display: grid; gap: 7px; }
.stateful { padding: 9px; border: 1.5px solid var(--blue); border-radius: 6px; background: var(--blue-soft); }
.engine { display: grid; gap: 3px; padding: 8px 10px; background: var(--paper); border: 1px solid var(--line); border-radius: 5px; }
.volume { padding: 5px 8px 0; font-weight: 650; font-size: 13px; color: var(--blue); text-align: center; }
.store { border-style: dashed; }
.legend { font-size: 12px; color: var(--muted); margin: 10px 0 0; }
</style>
