<template>
  <div class="text-center">
    <img :src="icon" class="w-32 h-32 mx-auto mb-4" :alt="condition" />
    <p class="text-2xl text-white font-semibold">{{ condition }}</p>
  </div>
</template>

<script setup>
defineProps({
  icon: String,
  condition: String
})
</script>