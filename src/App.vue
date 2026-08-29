<script setup lang="ts">
import { onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { RouterLink, RouterView } from 'vue-router'
import { useDeliveryStore } from './store'
const store = useDeliveryStore()
const { approvedShare, offers, urgent } = storeToRefs(store)
onMounted(store.load)
</script>

<template><div class="shell"><aside><div class="brand">PackLoopEU<span>PACKAGING REUSE</span></div><nav><RouterLink to="/">Packaging programmes</RouterLink><RouterLink to="/insights">Reuse guidance</RouterLink></nav><div class="health"><i /> Java packaging transition service connected</div></aside><main><header><div><span class="eyebrow">Coordinate reusable and recyclable packaging delivery across Europe</span><h1>Packaging Reuse Readiness Desk</h1></div><button @click="store.addOffer">Add packaging programme</button></header><section class="summary"><article><small>Programmes ready</small><strong>{{ approvedShare }}%</strong><div class="bar"><span :style="{ width: `${approvedShare}%` }" /></div></article><article><small>Programmes coordinated</small><strong>{{ offers.length }}</strong><p>Shared readiness view</p></article><article><small>High-priority blockers</small><strong>{{ urgent }}</strong><p>Needs attention</p></article></section><RouterView /></main></div></template>
