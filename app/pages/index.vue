<script setup lang="ts">
import { ref } from 'vue'
import {LMap, LTileLayer} from "vue-leaflet"

const zoom = ref<number>(2)
const map = ref()
</script>

<template>
  <LMap ref="map" v-model:zoom="zoom" :center="[47.41322, -1.219482]">
    <LTileLayer
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        layer-type="base"
        name="OpenStreetMap"
    ></LTileLayer>
  </LMap>
</template>

<style></style>


