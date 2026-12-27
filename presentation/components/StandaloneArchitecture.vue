<script setup>
const props = defineProps({
  lang: { type: String, required: true },
  variant: { type: String, default: 'lab' },
})
const ko = props.lang === 'ko'
const official = props.variant === 'official'
const id = official ? 'official' : 'lab'
const explain = official
  ? (ko ? '공식 Operator의 논리 구조: Broker, CUBRID DB, CMS가 DB Pod에 함께 위치합니다.' : 'Official Operator logical topology: Broker, CUBRID DB and CMS reside together in a DB Pod.')
  : (ko ? 'Lab v0.1 논리 구조: 별도 RW/RO Broker와 Instance Manager가 각각 SQL 접속과 DB 관리를 담당합니다.' : 'Lab v0.1 logical topology: separate RW/RO Brokers and Instance Manager handle SQL access and database management.')
</script>

<template>
  <svg class="final-architecture" viewBox="0 0 870 280" role="img" :aria-label="explain">
    <defs>
      <marker :id="id + '-sql'" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0 0L7 3.5L0 7Z" fill="#1f4e8c"/></marker>
      <marker :id="id + '-ctl'" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0 0L7 3.5L0 7Z" fill="#60758b"/></marker>
      <marker :id="id + '-store'" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto-start-reverse"><path d="M0 0L7 3.5L0 7Z" fill="#13746e"/></marker>
    </defs>
    <rect class="client" x="15" y="10" width="220" height="43" rx="7"/>
    <text class="label" x="125" y="37">{{ ko ? '애플리케이션' : 'Application' }}</text>
    <rect class="client" x="15" y="76" width="220" height="43" rx="7"/>
    <text class="label" x="125" y="103">{{ official ? 'Broker Service' : 'RW / RO Services' }}</text>
    <path class="sql" d="M125 53V72" :marker-end="'url(#'+id+'-sql)'"/>
    <text class="hint left" x="143" y="68">SQL</text>
    <template v-if="official">
      <rect class="control" x="605" y="10" width="250" height="43" rx="7"/>
      <text class="label" x="730" y="37">CUBRID Operator</text>
      <rect class="pod legacy" x="15" y="143" width="840" height="129" rx="9"/>
      <text class="pod-label left" x="260" y="165">{{ ko ? 'DB Pod (각 HA 멤버)' : 'DB Pod (each HA member)' }}</text>
      <rect class="client" x="33" y="182" width="184" height="48" rx="6"/>
      <text class="label" x="125" y="211">Broker</text>
      <rect class="db" x="345" y="182" width="180" height="48" rx="6"/>
      <text class="label" x="435" y="211">CUBRID DB</text>
      <rect class="control" x="640" y="182" width="180" height="48" rx="6"/>
      <text class="label" x="730" y="211">CMS</text>
      <path class="sql" d="M125 119V178" :marker-end="'url(#'+id+'-sql)'"/>
      <path class="sql" d="M217 206H341" :marker-end="'url(#'+id+'-sql)'"/>
      <path class="ctl" d="M730 53V178" :marker-end="'url(#'+id+'-ctl)'"/>
      <text class="hint left" x="742" y="95">CMS API</text><text class="hint left" x="742" y="109">pods/exec</text>
      <path class="ctl" d="M640 206H529" :marker-end="'url(#'+id+'-ctl)'"/>
      <rect class="volume-label" x="345" y="238" width="180" height="25" rx="4"/>
      <text class="small" x="435" y="255">PVC</text>
    </template>
    <template v-else>
      <rect class="control" x="438" y="10" width="250" height="43" rx="7"/>
      <text class="label" x="563" y="37">CUBRID Lab Operator</text>
      <rect class="pod" x="15" y="143" width="220" height="129" rx="9"/>
      <text class="pod-label left" x="31" y="165">Broker Pods</text>
      <rect class="client" x="32" y="181" width="186" height="33" rx="5"/>
      <text class="label" x="125" y="202">RW Broker</text>
      <rect class="client" x="32" y="225" width="186" height="33" rx="5"/>
      <text class="label" x="125" y="246">RO Broker</text>
      <rect class="pod" x="292" y="143" width="378" height="129" rx="9"/>
      <text class="pod-label left" x="308" y="165">{{ ko ? 'DB Pod × 1 (v0.1)' : 'DB Pod × 1 (v0.1)' }}</text>
      <rect class="db" x="309" y="181" width="164" height="67" rx="6"/>
      <text class="label" x="391" y="206">CUBRID DB</text>
      <text class="small" x="391" y="229">11.4</text>
      <rect class="control" x="492" y="181" width="159" height="67" rx="6"/>
      <text class="label" x="571.5" y="206">Instance</text>
      <text class="label" x="571.5" y="228">Manager</text>
      <text class="small" x="391" y="265">PVC (RWO)</text>
      <path class="sql" d="M125 119V177" :marker-end="'url(#'+id+'-sql)'"/>
      <path class="sql" d="M61 119V135H24V241H28" :marker-end="'url(#'+id+'-sql)'"/>
      <path class="sql" d="M218 198H304" :marker-end="'url(#'+id+'-sql)'"/>
      <path class="sql" d="M218 241H304" :marker-end="'url(#'+id+'-sql)'"/>
      <path class="ctl" d="M563 53V177" :marker-end="'url(#'+id+'-ctl)'"/>
      <text class="hint left" x="578" y="95">IM API</text>
      <path class="ctl" d="M492 215H477" :marker-end="'url(#'+id+'-ctl)'"/>
      <rect class="store" x="710" y="181" width="145" height="67" rx="7"/>
      <text class="label" x="782.5" y="203">S3</text>
      <text class="small" x="782.5" y="225">{{ ko ? '백업 / 복원' : 'Backup / restore' }}</text>
      <path class="store-path" d="M655 215H706" :marker-start="'url(#'+id+'-store)'" :marker-end="'url(#'+id+'-store)'"/>
    </template>
  </svg>
</template>

<style scoped>
.final-architecture { width: 100%; max-height: 280px; display: block; font-family: var(--sans); }
.final-architecture text { dominant-baseline: middle; text-anchor: middle; fill: var(--ink); }
.final-architecture .label { font-size: 16px; font-weight: 700; }
.final-architecture .small { font-size: 13px; fill: var(--muted); }
.final-architecture .hint { font-size: 12px; fill: var(--muted); font-weight: 600; }
.final-architecture .pod-label { font-size: 13px; fill: var(--blue); font-weight: 750; }
.final-architecture .left { text-anchor: start; }
.final-architecture .pod { fill: #f4f7fb; stroke: #8eaac9; stroke-width: 1.4; }
.final-architecture .pod.legacy { fill: #f6f7f9; stroke: #aab7c7; }
.final-architecture .client { fill: #eaf1f9; stroke: #9cb6d5; stroke-width: 1.1; }
.final-architecture .control { fill: #f1f4f7; stroke: #b4c2d0; stroke-width: 1.1; }
.final-architecture .db { fill: #dcebf8; stroke: #487fae; stroke-width: 1.3; }
.final-architecture .store { fill: #e8f5f1; stroke: #7bb5a6; stroke-width: 1.1; }
.final-architecture .volume-label { fill: #e9edf3; }
.final-architecture .sql { fill: none; stroke: #1f4e8c; stroke-width: 2.4; }
.final-architecture .ctl { fill: none; stroke: #60758b; stroke-width: 2.1; stroke-dasharray: 5 4; }
.final-architecture .store-path { fill: none; stroke: #13746e; stroke-width: 2.1; }
</style>
