<template>
  <div class="bg-white/10 backdrop-blur-lg rounded-2xl p-6 shadow-2xl mb-6">
    <form @submit.prevent="handleSearch" class="flex flex-col md:flex-row gap-3">
      <input
        :value="city"
        @input="$emit('update:city', $event.target.value)"
        type="text"
        placeholder="Enter city name..."
        class="flex-1 px-6 py-3 rounded-xl bg-white/20 text-white placeholder-blue-200 border-2 border-white/30 focus:border-white focus:outline-none"
      />
      <button
        type="submit"
        :disabled="loading"
        class="px-8 py-3 bg-white text-blue-700 font-semibold rounded-xl hover:bg-blue-50 disabled:opacity-50"
      >
        {{ loading ? 'Searching...' : 'Search' }}
      </button>
    </form>

    <PopularCities 
      :cities="popularCities" 
      @select-city="$emit('search-popular', $event)" 
    />

    <ErrorMessage v-if="error" :message="error" />
  </div>
</template>

<script setup>
import PopularCities from './PopularCities.vue'
import ErrorMessage from './ErrorMessage.vue'

defineProps({
  city: String,
  loading: Boolean,
  error: String,
  popularCities: Array
})

const emit = defineEmits(['update:city', 'search', 'search-popular'])

const handleSearch = () => {
  emit('search')
}
</script>