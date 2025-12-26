<template>
  <div class="text-center">
    <p class="text-7xl font-bold text-white">{{ Math.round(temp) }}°</p>
    <p class="text-blue-100">Feels like {{ Math.round(feelsLike) }}°C</p>
  </div>
</template>

<script setup>
defineProps({
  temp: Number,
  feelsLike: Number
})
</script>