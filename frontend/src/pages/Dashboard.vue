<!-- Dashboard.vue -->
<template>
  <div
    class="min-h-screen bg-gradient-to-br from-gray-900 via-gray-800 to-black text-white"
  >
    <!-- Header -->
    <header
      class="sticky top-0 z-40 backdrop-blur-lg bg-gray-900/80 border-b border-gray-800"
    >
      <div class="max-w-7xl mx-auto px-6 py-4">
        <div class="flex items-center justify-between">
          <h1
            class="text-3xl font-bold bg-gradient-to-r from-indigo-500 to-purple-500 bg-clip-text text-transparent"
          >
            🎬 Movie Dashboard
          </h1>
          <div class="relative">
            <input
              v-model="search"
              type="text"
              placeholder="Cari film..."
              class="bg-gray-800/50 text-white px-4 py-2 pl-10 rounded-full w-64 focus:ring-2 focus:ring-indigo-500 focus:outline-none transition-all"
            />
            <svg
              class="w-5 h-5 absolute left-3 top-2.5 text-gray-400"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
              ></path>
            </svg>
          </div>
        </div>
      </div>
    </header>

    <!-- Movie Grid -->
    <main class="max-w-7xl mx-auto px-6 py-8">
      <div
        class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-6"
      >
        <div
          v-for="movie in filteredMovies"
          :key="movie.id"
          @click="goToDetail(movie.id)"
          class="group cursor-pointer transform transition-all duration-300 hover:scale-105"
        >
          <div class="relative overflow-hidden rounded-xl shadow-2xl">
            <!-- Movie Poster -->
            <img
              :src="
                movie.poster ||
                'https://via.placeholder.com/300x450?text=No+Image'
              "
              :alt="movie.title"
              class="w-full h-72 object-cover group-hover:scale-110 transition-transform duration-500"
            />

            <!-- Overlay -->
            <div
              class="absolute inset-0 bg-gradient-to-t from-black via-black/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"
            >
              <div class="absolute bottom-0 p-4 w-full">
                <h3 class="font-bold text-lg mb-1 line-clamp-2">
                  {{ movie.title }}
                </h3>
                <div class="flex items-center gap-2 text-sm text-gray-300">
                  <span class="flex items-center gap-1">
                    ⭐ {{ movie.rating || "N/A" }}
                  </span>
                  <span>•</span>
                  <span>{{ movie.year || "N/A" }}</span>
                </div>
              </div>

              <!-- Play Button -->
              <div class="absolute inset-0 flex items-center justify-center">
                <div
                  class="w-16 h-16 bg-indigo-600 rounded-full flex items-center justify-center shadow-lg transform scale-0 group-hover:scale-100 transition-transform duration-300"
                >
                  <svg
                    class="w-8 h-8 text-white ml-1"
                    fill="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path d="M8 5v14l11-7z" />
                  </svg>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-if="filteredMovies.length === 0" class="text-center py-20">
        <svg
          class="w-24 h-24 mx-auto text-gray-600 mb-4"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M12 12h.01M12 12h.01M12 12h.01M12 12h.01M12 12h.01"
          ></path>
        </svg>
        <p class="text-xl text-gray-400">Tidak ada film ditemukan</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import { useRouter } from "vue-router";
import { dummyMovies } from "@/assets/dummyMovies";

const router = useRouter();
const search = ref("");

const filteredMovies = computed(() =>
  dummyMovies.filter((movie) =>
    movie.title.toLowerCase().includes(search.value.toLowerCase())
  )
);

const goToDetail = (movieId) => {
  router.push({ name: "MovieDetail", params: { id: movieId } });
};
</script>

<style scoped>
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #1f2937;
}

::-webkit-scrollbar-thumb {
  background: #4b5563;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #6b7280;
}
</style>
