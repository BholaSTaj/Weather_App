<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-900 via-blue-700 to-blue-500 p-4 md:p-8">
    <div class="max-w-4xl mx-auto">
      <AppHeader />
      
      <SearchBox 
        v-model:city="city"
        :loading="loading"
        :error="error"
        :popular-cities="popularCities"
        @search="fetchWeather"
        @search-popular="fetchWeather"
      />

      <WeatherDisplay 
        v-if="weather" 
        :weather="weather" 
      />

      <WelcomeMessage 
        v-if="!weather && !error && !loading" 
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import SearchBox from './components/SearchBox.vue'
import WeatherDisplay from './components/WeatherDisplay.vue'
import WelcomeMessage from './components/WelcomeMessage.vue'

const city = ref('')
const weather = ref(null)
const loading = ref(false)
const error = ref('')

const popularCities = [
  'Kathmandu', 'Pokhara','Lalitpur', 'Bhaktapur', 'Dharan'
]

const fetchWeather = async (searchCity) => {
  const cityName = searchCity || city.value
  if (!cityName) {
    error.value = 'Please enter a city name'
    return
  }

  loading.value = true
  error.value = ''

  try {
    const API_KEY = 'e37e03b97f2644ffbcb61114252612'
    const res = await fetch(
      `https://api.weatherapi.com/v1/current.json?key=${API_KEY}&q=${encodeURIComponent(cityName)}&aqi=no`
    )

    if (!res.ok) throw new Error('City not found')

    weather.value = await res.json()
    city.value = ''
  } catch (err) {
    error.value = err.message
    weather.value = null
  } finally {
    loading.value = false
  }
}
</script>