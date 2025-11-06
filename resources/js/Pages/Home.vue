<template>
  <div class="min-h-screen bg-gray-100 flex items-center justify-center">
    <div class="max-w-2xl mx-auto p-8 bg-white rounded-lg shadow-lg">
      <h1 class="text-4xl font-bold text-gray-800 mb-4">Welcome to Laravel + Inertia.js + Vue 3!</h1>
      <p class="text-lg text-gray-600 mb-6">
        Your application is successfully set up and running.
      </p>

      <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6">
        <h2 class="text-xl font-semibold text-blue-800 mb-2">Stack Information:</h2>
        <ul class="list-disc list-inside text-blue-700 space-y-1">
          <li>Laravel 12</li>
          <li>Inertia.js 2.0</li>
          <li>Vue 3</li>
          <li>Vite</li>
          <li>Tailwind CSS</li>
        </ul>
      </div>

      <div class="space-y-3">
        <p class="text-gray-700">
          <strong>Current Time:</strong> {{ currentTime }}
        </p>
        <button
          @click="refreshTime"
          class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 transition-colors"
        >
          Refresh Time
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const currentTime = ref(new Date().toLocaleString())

const refreshTime = () => {
  currentTime.value = new Date().toLocaleString()
}
</script>
