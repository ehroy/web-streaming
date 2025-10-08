<template>
  <div
    class="bg-gray-800 rounded-xl overflow-hidden shadow-lg hover:scale-105 transition-transform duration-200"
  >
    <img
      :src="movie.poster_path"
      alt="poster"
      class="w-full h-80 object-cover"
    />
    <div class="p-3 text-white">
      <h2 class="font-semibold text-lg truncate">{{ movie.title }}</h2>
      <div class="flex justify-between text-sm mt-1 opacity-80">
        <span>⭐ {{ movie.rating }}</span>
        <span>{{ movie.release_date }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  movie: Object,
});
</script>
