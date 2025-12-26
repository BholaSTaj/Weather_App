<template>
  <div class="mt-4">
    <p class="text-blue-100 text-sm mb-2">Popular cities:</p>
    <div class="flex flex-wrap gap-2">
      <button
        v-for="city in cities"
        :key="city"
        @click="$emit('select-city', city)"
        class="px-4 py-2 bg-white/20 text-white rounded-lg hover:bg-white/30 text-sm"
      >
        {{ city }}
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  cities: Array
})

defineEmits(['select-city'])
</script>