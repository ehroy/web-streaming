<!-- MovieDetail.vue -->
<template>
  <div
    class="min-h-screen bg-gradient-to-br from-gray-900 via-gray-800 to-black text-white"
  >
    <!-- Back Button -->
    <header
      class="sticky top-0 z-40 backdrop-blur-lg bg-gray-900/80 border-b border-gray-800"
    >
      <div class="max-w-7xl mx-auto px-6 py-4">
        <button
          @click="goBack"
          class="flex items-center gap-2 text-gray-300 hover:text-white transition-colors"
        >
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M15 19l-7-7 7-7"
            ></path>
          </svg>
          Kembali
        </button>
      </div>
    </header>

    <div v-if="movie" class="max-w-7xl mx-auto px-6 py-8">
      <!-- Video Player Section -->
      <div class="mb-8">
        <div
          class="relative w-full bg-black rounded-2xl overflow-hidden shadow-2xl"
          style="padding-top: 56.25%"
        >
          <video
            v-if="currentVideoUrl"
            ref="videoPlayer"
            :src="currentVideoUrl"
            class="absolute inset-0 w-full h-full"
            controls
            autoplay
            @ended="onVideoEnded"
          >
            Browser Anda tidak mendukung video player.
          </video>
          <div
            v-else
            class="absolute inset-0 flex items-center justify-center bg-gray-800"
          >
            <p class="text-gray-400">Video tidak tersedia</p>
          </div>
        </div>

        <!-- Video Controls & Info -->
        <div class="mt-4 flex items-center justify-between">
          <div>
            <h1 class="text-3xl font-bold mb-2">{{ currentEpisodeTitle }}</h1>
            <div class="flex items-center gap-4 text-gray-300">
              <span class="flex items-center gap-1">
                <svg
                  class="w-5 h-5 text-yellow-400"
                  fill="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"
                  />
                </svg>
                {{ movie.rating || "N/A" }}
              </span>
              <span>{{ movie.year }}</span>
              <span>{{ movie.duration }}</span>
              <span class="bg-indigo-600 px-3 py-1 rounded-full text-sm">{{
                movie.genre
              }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Episodes / Series List (if available) -->
      <div v-if="movie.episodes && movie.episodes.length > 0" class="mb-8">
        <h2 class="text-2xl font-bold mb-4">Episode</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          <div
            v-for="(episode, index) in movie.episodes"
            :key="episode.id"
            @click="selectEpisode(episode, index)"
            :class="[
              'bg-gray-800 rounded-lg p-4 cursor-pointer transition-all hover:bg-gray-700',
              currentEpisodeIndex === index ? 'ring-2 ring-indigo-500' : '',
            ]"
          >
            <div class="flex gap-4">
              <div
                class="relative w-32 h-20 flex-shrink-0 bg-gray-700 rounded overflow-hidden"
              >
                <img
                  v-if="episode.thumbnail"
                  :src="episode.thumbnail"
                  :alt="episode.title"
                  class="w-full h-full object-cover"
                />
                <div class="absolute inset-0 flex items-center justify-center">
                  <div
                    class="w-8 h-8 bg-indigo-600 rounded-full flex items-center justify-center"
                  >
                    <svg
                      class="w-4 h-4 text-white ml-0.5"
                      fill="currentColor"
                      viewBox="0 0 24 24"
                    >
                      <path d="M8 5v14l11-7z" />
                    </svg>
                  </div>
                </div>
              </div>
              <div class="flex-1 min-w-0">
                <h3 class="font-semibold mb-1 truncate">{{ episode.title }}</h3>
                <p class="text-sm text-gray-400 line-clamp-2">
                  {{ episode.description || "Tidak ada deskripsi" }}
                </p>
                <span class="text-xs text-gray-500 mt-1 block">{{
                  episode.duration
                }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Movie Info -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 mb-8">
        <div class="lg:col-span-2">
          <h2 class="text-2xl font-bold mb-4">Sinopsis</h2>
          <p class="text-gray-300 leading-relaxed mb-6">
            {{ movie.description || "Deskripsi tidak tersedia." }}
          </p>

          <div v-if="movie.cast" class="mb-4">
            <h3 class="text-xl font-semibold mb-2">Pemain</h3>
            <p class="text-gray-300">{{ movie.cast }}</p>
          </div>

          <div v-if="movie.director" class="mb-4">
            <h3 class="text-xl font-semibold mb-2">Sutradara</h3>
            <p class="text-gray-300">{{ movie.director }}</p>
          </div>
        </div>

        <div>
          <div class="bg-gray-800 rounded-xl p-6">
            <h3 class="text-xl font-bold mb-4">Detail</h3>
            <div class="space-y-3 text-sm">
              <div>
                <span class="text-gray-400">Genre:</span>
                <span class="ml-2 text-white">{{ movie.genre }}</span>
              </div>
              <div>
                <span class="text-gray-400">Tahun:</span>
                <span class="ml-2 text-white">{{ movie.year }}</span>
              </div>
              <div>
                <span class="text-gray-400">Durasi:</span>
                <span class="ml-2 text-white">{{ movie.duration }}</span>
              </div>
              <div>
                <span class="text-gray-400">Rating:</span>
                <span class="ml-2 text-white">⭐ {{ movie.rating }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Similar Movies / Recommendations -->
      <div v-if="similarMovies.length > 0">
        <h2 class="text-2xl font-bold mb-4">Film Serupa</h2>
        <div
          class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4"
        >
          <div
            v-for="similar in similarMovies"
            :key="similar.id"
            @click="goToMovie(similar.id)"
            class="group cursor-pointer transform transition-all duration-300 hover:scale-105"
          >
            <div class="relative overflow-hidden rounded-xl shadow-xl">
              <img
                :src="
                  similar.poster ||
                  'https://via.placeholder.com/300x450?text=No+Image'
                "
                :alt="similar.title"
                class="w-full h-64 object-cover group-hover:scale-110 transition-transform duration-500"
              />
              <div
                class="absolute inset-0 bg-gradient-to-t from-black via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity"
              >
                <div class="absolute bottom-0 p-3 w-full">
                  <h3 class="font-bold text-sm line-clamp-2">
                    {{ similar.title }}
                  </h3>
                  <span class="text-xs text-gray-300"
                    >⭐ {{ similar.rating }}</span
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Loading State -->
    <div v-else class="flex items-center justify-center min-h-screen">
      <div class="text-center">
        <div
          class="w-16 h-16 border-4 border-indigo-600 border-t-transparent rounded-full animate-spin mx-auto mb-4"
        ></div>
        <p class="text-gray-400">Memuat film...</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import { useRouter, useRoute } from "vue-router";
import { dummyMovies } from "@/assets/dummyMovies";

const router = useRouter();
const route = useRoute();
const videoPlayer = ref(null);

const movie = ref(null);
const currentEpisodeIndex = ref(0);
const currentVideoUrl = ref("");
const currentEpisodeTitle = ref("");

// Load movie data
onMounted(() => {
  const movieId = parseInt(route.params.id);
  movie.value = dummyMovies.find((m) => m.id === movieId);

  if (movie.value) {
    // Set initial video
    if (movie.value.episodes && movie.value.episodes.length > 0) {
      selectEpisode(movie.value.episodes[0], 0);
    } else {
      currentVideoUrl.value = movie.value.videoUrl;
      currentEpisodeTitle.value = movie.value.title;
    }
  }
});

// Similar movies (by genre)
const similarMovies = computed(() => {
  if (!movie.value) return [];
  return dummyMovies
    .filter((m) => m.id !== movie.value.id && m.genre === movie.value.genre)
    .slice(0, 5);
});

// Select episode
const selectEpisode = (episode, index) => {
  currentEpisodeIndex.value = index;
  currentVideoUrl.value = episode.videoUrl;
  currentEpisodeTitle.value = episode.title;

  // Scroll to top
  window.scrollTo({ top: 0, behavior: "smooth" });
};

// Auto play next episode
const onVideoEnded = () => {
  if (
    movie.value.episodes &&
    currentEpisodeIndex.value < movie.value.episodes.length - 1
  ) {
    const nextIndex = currentEpisodeIndex.value + 1;
    selectEpisode(movie.value.episodes[nextIndex], nextIndex);
  }
};

const goBack = () => {
  router.push({ name: "Dashboard" });
};

const goToMovie = (movieId) => {
  router.push({ name: "MovieDetail", params: { id: movieId } });
  // Reload data
  const newMovie = dummyMovies.find((m) => m.id === movieId);
  movie.value = newMovie;
  currentEpisodeIndex.value = 0;
  if (newMovie.episodes && newMovie.episodes.length > 0) {
    selectEpisode(newMovie.episodes[0], 0);
  } else {
    currentVideoUrl.value = newMovie.videoUrl;
    currentEpisodeTitle.value = newMovie.title;
  }
  window.scrollTo({ top: 0, behavior: "smooth" });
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

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.animate-spin {
  animation: spin 1s linear infinite;
}
</style>
