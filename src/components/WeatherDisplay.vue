<template>
  <div class="bg-white/10 backdrop-blur-lg rounded-2xl p-8 shadow-2xl">
    <div class="text-center mb-8">
      <h2 class="text-3xl md:text-4xl font-bold text-white">
        {{ weather.location.name }}, {{ weather.location.country }}
      </h2>
      <p class="text-blue-100">{{ weather.location.localtime }}</p>
    </div>

    <div class="flex flex-col md:flex-row items-center justify-center gap-8 mb-8">
      <WeatherIcon 
        :icon="weather.current.condition.icon" 
        :condition="weather.current.condition.text" 
      />
      
      <WeatherTemperature 
        :temp="weather.current.temp_c" 
        :feels-like="weather.current.feelslike_c" 
      />
    </div>
  </div>
</template>

<script setup>
import WeatherIcon from './WeatherIcon.vue'
import WeatherTemperature from './WeatherTemperature.vue'

defineProps({
  weather: Object
})
</script>