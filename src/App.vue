<script setup lang="ts">
import { ref } from 'vue'

const isMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
    <!-- Navigation -->
    <nav class="bg-white shadow-lg">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16">
          <div class="flex items-center">
            <div class="flex-shrink-0">
              <h1 class="text-2xl font-bold text-indigo-600">Vue + Tailwind</h1>
            </div>
          </div>
          <div class="hidden md:flex items-center space-x-8">
            <a
              href="#"
              class="text-gray-700 hover:text-indigo-600 px-3 py-2 rounded-md text-sm font-medium transition-colors"
              >Home</a
            >
            <a
              href="#"
              class="text-gray-700 hover:text-indigo-600 px-3 py-2 rounded-md text-sm font-medium transition-colors"
              >About</a
            >
            <a
              href="#"
              class="text-gray-700 hover:text-indigo-600 px-3 py-2 rounded-md text-sm font-medium transition-colors"
              >Contact</a
            >
          </div>
          <div class="md:hidden flex items-center">
            <button
              @click="isMenuOpen = !isMenuOpen"
              class="text-gray-700 hover:text-indigo-600 focus:outline-none"
            >
              <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M4 6h16M4 12h16M4 18h16"
                />
              </svg>
            </button>
          </div>
        </div>
        <!-- Mobile menu -->
        <div v-if="isMenuOpen" class="md:hidden">
          <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
            <a
              href="#"
              class="text-gray-700 hover:text-indigo-600 block px-3 py-2 rounded-md text-base font-medium"
              >Home</a
            >
            <a
              href="#"
              class="text-gray-700 hover:text-indigo-600 block px-3 py-2 rounded-md text-base font-medium"
              >About</a
            >
            <a
              href="#"
              class="text-gray-700 hover:text-indigo-600 block px-3 py-2 rounded-md text-base font-medium"
              >Contact</a
            >
          </div>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
      <div class="text-center">
        <h1 class="text-4xl md:text-6xl font-bold text-gray-900 mb-6">
          Welcome to
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-600 to-blue-600">
            Vue + Tailwind
          </span>
        </h1>
        <p class="text-xl text-gray-600 mb-8 max-w-3xl mx-auto">
          Build beautiful, responsive user interfaces with Vue.js and Tailwind CSS. This is a modern
          starter template to kickstart your next project.
        </p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <button
            class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-3 px-8 rounded-lg shadow-lg hover:shadow-xl transform hover:-translate-y-1 transition-all duration-200"
          >
            Get Started
          </button>
          <button
            class="border-2 border-indigo-600 text-indigo-600 hover:bg-indigo-600 hover:text-white font-semibold py-3 px-8 rounded-lg transition-all duration-200"
          >
            Learn More
          </button>
        </div>
      </div>
    </div>

    <!-- Features Section -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Why Choose This Stack?</h2>
        <p class="text-lg text-gray-600 max-w-2xl mx-auto">
          Combine the power of Vue.js with the utility-first approach of Tailwind CSS
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <!-- Feature 1 -->
        <div
          class="bg-white rounded-xl shadow-lg p-8 hover:shadow-xl transition-shadow duration-300"
        >
          <div class="w-12 h-12 bg-indigo-100 rounded-lg flex items-center justify-center mb-6">
            <svg
              class="w-6 h-6 text-indigo-600"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M13 10V3L4 14h7v7l9-11h-7z"
              ></path>
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-gray-900 mb-4">Lightning Fast</h3>
          <p class="text-gray-600">
            Built with Vite for incredibly fast development and optimized production builds.
          </p>
        </div>

        <!-- Feature 2 -->
        <div
          class="bg-white rounded-xl shadow-lg p-8 hover:shadow-xl transition-shadow duration-300"
        >
          <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center mb-6">
            <svg
              class="w-6 h-6 text-green-600"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"
              ></path>
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-gray-900 mb-4">Developer Friendly</h3>
          <p class="text-gray-600">
            Enjoy excellent TypeScript support and a great developer experience out of the box.
          </p>
        </div>

        <!-- Feature 3 -->
        <div
          class="bg-white rounded-xl shadow-lg p-8 hover:shadow-xl transition-shadow duration-300"
        >
          <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center mb-6">
            <svg
              class="w-6 h-6 text-purple-600"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zM21 5a2 2 0 00-2-2h-4a2 2 0 00-2 2v12a4 4 0 004 4h4a2 2 0 002-2V5z"
              ></path>
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-gray-900 mb-4">Fully Responsive</h3>
          <p class="text-gray-600">
            Create beautiful interfaces that work perfectly on all devices and screen sizes.
          </p>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center">
          <h3 class="text-2xl font-bold mb-4">Ready to build something amazing?</h3>
          <p class="text-gray-400 mb-6">
            Visit the official documentation to learn more about Vue.js and Tailwind CSS.
          </p>
          <div class="flex justify-center space-x-6">
            <a
              href="https://vuejs.org/"
              target="_blank"
              rel="noopener"
              class="text-gray-400 hover:text-white transition-colors duration-200"
            >
              Vue.js Docs
            </a>
            <a
              href="https://tailwindcss.com/"
              target="_blank"
              rel="noopener"
              class="text-gray-400 hover:text-white transition-colors duration-200"
            >
              Tailwind CSS
            </a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped></style>
