<template>
  <div class="mt-4 p-4 bg-red-500/20 border border-red-300 rounded-lg">
    <p class="text-white text-center">{{ message }}</p>
  </div>
</template>

<script setup>
defineProps({
  message: String
})
</script>