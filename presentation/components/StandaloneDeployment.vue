<script setup>
const props = defineProps({ lang: { type: String, required: true } })
const ko = props.lang === 'ko'
</script>

<template>
  <svg class="deployment-detail" viewBox="0 0 870 308" role="img" :aria-label="ko ? 'Standalone 실제 리소스와 SQL, 관리, 백업 경로' : 'Standalone resources and SQL, control, and backup paths'">
    <defs>
      <marker id="dep-sql" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0L6 3L0 6Z" fill="#1f4e8c"/></marker>
      <marker id="dep-ctl" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto-start-reverse"><path d="M0 0L6 3L0 6Z" fill="#60758b"/></marker>
      <marker id="dep-store" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto-start-reverse"><path d="M0 0L6 3L0 6Z" fill="#13746e"/></marker>
    </defs>
    <rect class="boundary" x="130" y="5" width="624" height="277" rx="10"/>
    <text x="145" y="19" class="section-label left">Kubernetes Cluster</text>
    <rect class="neutral" x="0" y="34" width="108" height="48" rx="5"/>
    <text class="label" x="54" y="50">{{ ko ? '운영자' : 'DB admin' }}</text>
    <text class="small" x="54" y="68">kubectl</text>
    <rect class="control" x="146" y="31" width="270" height="51" rx="6"/>
    <text class="label" x="281" y="47">Kubernetes API Server</text>
    <text class="small" x="281" y="67">CubridCluster / CubridBackup</text>
    <rect class="control" x="457" y="31" width="283" height="51" rx="6"/>
    <text class="label" x="598.5" y="47">Operator Manager Pod</text>
    <text class="small" x="598.5" y="67">Cluster / Backup Controllers</text>
    <path class="ctl" d="M108 58H142" marker-end="url(#dep-ctl)"/>
    <path class="ctl" d="M420 58H453" marker-start="url(#dep-ctl)" marker-end="url(#dep-ctl)"/>
    <path class="ctl" d="M281 82V91" marker-end="url(#dep-ctl)"/>
    <rect class="config" x="146" y="94" width="442" height="41" rx="5"/>
    <text class="small" x="367" y="105">{{ ko ? 'API로 관리하는 구성 및 접근 정책' : 'Configuration and access policies via the API' }}</text>
    <text class="resource" x="367" y="122">ConfigMap (broker-config) / Secret (im-token) / NetworkPolicy</text>
    <rect class="neutral" x="0" y="184" width="108" height="46" rx="5"/>
    <text class="label" x="54" y="198">{{ ko ? '애플리케이션' : 'Application' }}</text>
    <text class="small" x="54" y="216">SQL</text>

    <rect class="service" x="146" y="151" width="111" height="47" rx="5"/>
    <text class="label" x="201.5" y="166">demo-rw</text>
    <text class="small" x="201.5" y="183">Service :33000</text>
    <rect class="service" x="146" y="222" width="111" height="47" rx="5"/>
    <text class="label" x="201.5" y="237">demo-ro</text>
    <text class="small" x="201.5" y="254">Service :33001</text>

    <rect class="broker" x="279" y="145" width="180" height="59" rx="6"/>
    <text class="label" x="369" y="158">demo-broker-rw</text>
    <text class="small" x="369" y="175">Deployment · RW</text>
    <text class="count" x="369" y="191">2 Broker Pods</text>
    <rect class="broker" x="279" y="216" width="180" height="59" rx="6"/>
    <text class="label" x="369" y="229">demo-broker-ro</text>
    <text class="small" x="369" y="246">Deployment · RO</text>
    <text class="count" x="369" y="262">2 Broker Pods</text>

    <rect class="dbgroup" x="498" y="145" width="242" height="130" rx="8"/>
    <text class="label" x="619" y="157">StatefulSet demo · Pod demo-0</text>
    <text class="tiny" x="619" y="173">{{ ko ? '고정 DNS: demo-0 / demo-instances' : 'Stable DNS: demo-0 / demo-instances' }}</text>
    <rect class="db" x="509" y="185" width="105" height="54" rx="5"/>
    <text class="label" x="561.5" y="200">CUBRID</text>
    <text class="small" x="561.5" y="216">11.4 :1523</text>
    <text class="tiny" x="561.5" y="229">{{ ko ? '단일 DB' : 'One DB' }}</text>
    <rect class="control" x="629" y="185" width="100" height="54" rx="5"/>
    <text class="label" x="679" y="198">Instance</text>
    <text class="label" x="679" y="214">Manager</text>
    <text class="tiny" x="679" y="229">HTTP :9090</text>
    <rect class="volume" x="509" y="250" width="220" height="19" rx="4"/>
    <text class="small" x="619" y="260">PVC data-demo-0</text>

    <rect class="store" x="778" y="190" width="91" height="49" rx="5"/>
    <text class="label" x="823.5" y="204">S3</text>
    <text class="tiny" x="823.5" y="222">{{ ko ? '백업 / 복원' : 'Backup / restore' }}</text>

    <path class="sql" d="M108 207H119V174.5H142" marker-end="url(#dep-sql)"/>
    <path class="sql" d="M119 207V245.5H142" marker-end="url(#dep-sql)"/>
    <path class="sql" d="M257 174.5H275" marker-end="url(#dep-sql)"/>
    <path class="sql" d="M257 245.5H275" marker-end="url(#dep-sql)"/>
    <path class="sql" d="M459 174.5H478V200H505" marker-end="url(#dep-sql)"/>
    <path class="sql" d="M459 245.5H478V225H505" marker-end="url(#dep-sql)"/>
    <path class="ctl" d="M726 82H747V190H733" marker-end="url(#dep-ctl)"/>
    <text x="733" y="100" class="small right">{{ ko ? '토큰 인증' : 'Bearer token' }}</text>
    <path class="ctl" d="M629 211H618" marker-end="url(#dep-ctl)"/>
    <path class="mount" d="M561.5 239V250M679 239V250"/>
    <path class="store-path" d="M733 213H774" marker-start="url(#dep-store)" marker-end="url(#dep-store)"/>
    <path class="sql" d="M146 296H171" marker-end="url(#dep-sql)"/>
    <text x="178" y="296" class="small left">SQL</text>
    <path class="ctl" d="M238 296H263" marker-end="url(#dep-ctl)"/>
    <text x="270" y="296" class="small left">{{ ko ? '관리 경로' : 'Control path' }}</text>
    <path class="store-path" d="M402 296H427" marker-end="url(#dep-store)"/>
    <text x="434" y="296" class="small left">{{ ko ? '백업 데이터' : 'Backup data' }}</text>
    <path class="mount" d="M580 296H605"/>
    <text x="612" y="296" class="small left">{{ ko ? '볼륨 마운트' : 'Volume mount' }}</text>
  </svg>
</template>

<style scoped>
.deployment-detail { display:block; width:100%; max-height:308px; font-family:var(--sans); }
.deployment-detail text { dominant-baseline:middle; text-anchor:middle; fill:var(--ink); }
.deployment-detail .label { font-size:14px; font-weight:750; }
.deployment-detail .small { font-size:12.5px; fill:var(--muted); }
.deployment-detail .tiny { font-size:11px; fill:var(--muted); }
.deployment-detail .resource { font-size:12px; font-weight:650; }
.deployment-detail .count { font-size:13px; font-weight:700; fill:var(--blue); }
.deployment-detail .section-label { font-size:14px; font-weight:750; fill:var(--blue); }
.deployment-detail .left { text-anchor:start; }
.deployment-detail .right { text-anchor:end; }
.deployment-detail .boundary { fill:#fbfcfe; stroke:#8eaac9; stroke-width:1.3; }
.deployment-detail .neutral { fill:#f1f4f7; stroke:#b4c2d0; }
.deployment-detail .control { fill:#eef2f7; stroke:#9eb0c4; }
.deployment-detail .config { fill:#f6f8fa; stroke:#c5d0dd; stroke-dasharray:4 3; }
.deployment-detail .service { fill:#eaf1f9; stroke:#9cb6d5; }
.deployment-detail .broker { fill:#e2eef9; stroke:#719ec8; }
.deployment-detail .dbgroup { fill:#f4f7fb; stroke:#8eaac9; }
.deployment-detail .db { fill:#dcebf8; stroke:#487fae; }
.deployment-detail .volume { fill:#e9edf3; }
.deployment-detail .store { fill:#e8f5f1; stroke:#7bb5a6; }
.deployment-detail .sql { fill:none; stroke:#1f4e8c; stroke-width:2; }
.deployment-detail .ctl { fill:none; stroke:#60758b; stroke-width:1.8; stroke-dasharray:5 4; }
.deployment-detail .store-path { fill:none; stroke:#13746e; stroke-width:1.8; }
.deployment-detail .mount { fill:none; stroke:#8c9aaa; stroke-width:1.5; }
</style>
