<script setup>
import { ref } from 'vue'

defineProps({
  characters: { type: Array, required: true },
  currentPage: { type: Number, required: true },
  totalPages: { type: Number, required: true },
  loading: { type: Boolean, required: true },
  error: { type: String, required: true },
})

const emit = defineEmits(['page-change', 'reset', 'search'])
const searchQuery = ref('')
</script>

<template>
  <div class="characters">
    <header class="characters-header">
      <div>
        <p class="eyebrow">
          EL UNIVERSO DE RICK Y MORTY
        </p>
        <h1>Explora los personajes</h1>
        <p class="characters-intro">
          Encuentra a tus habitantes favoritos del multiverso.
        </p>
      </div>
      <button
        class="btn-search back-button"
        @click="emit('reset')"
      >
        Volver al inicio
      </button>
    </header>
    <form
      class="character-search"
      role="search"
      @submit.prevent="emit('search', searchQuery.trim())"
    >
      <label
        class="visually-hidden"
        for="character-name"
      >
        Buscar personajes por nombre
      </label>
      <input
        id="character-name"
        v-model="searchQuery"
        type="search"
        placeholder="Prueba con Rick, Morty, Summer..."
        :disabled="loading"
      >
      <button
        class="btn-search"
        type="submit"
        :disabled="loading"
      >
        {{ loading ? 'Buscando...' : 'Buscar' }}
      </button>
    </form>
    <div class="container-characters">
      <div
        v-for="character in characters"
        :key="character.id"
        class="character-container"
      >
        <div class="character-image">
          <img
            :src="character.image"
            :alt="character.name"
          >
        </div>
        <div class="character-info">
          <div class="character-heading">
            <h2>{{ character.name }}</h2>
            <span class="character-status">
              <span
                class="status-dot"
                :class="`status-${character.status.toLowerCase()}`"
              />
              {{ character.status === 'Alive' ? 'Vivo' : character.status === 'Dead' ? 'Muerto' : 'Desconocido' }}
            </span>
          </div>
          <p class="character-species">
            {{ character.species }}<span v-if="character.gender"> · {{ character.gender }}</span>
          </p>
          <div class="character-meta">
            <p>
              <span>Última ubicación</span>{{ character.location.name }}
            </p>
            <p>
              <span>Apariciones</span>{{ character.episode.length }} episodios
            </p>
          </div>
        </div>
      </div>
    </div>
    <p v-if="loading">
      Cargando personajes...
    </p>
    <p
      v-if="error"
      class="error-message"
    >
      {{ error }}
    </p>
    <p
      v-if="!loading && !error && characters.length === 0"
      class="empty-state"
    >
      No encontramos personajes con ese nombre. Prueba otra búsqueda.
    </p>
    <div
      class="pagination"
      aria-label="Paginación de personajes"
    >
      <button
        class="btn-pagination"
        :disabled="loading || currentPage === 1"
        @click="emit('page-change', currentPage - 1)"
      >
        Anterior
      </button>
      <span>Página {{ currentPage }} de {{ totalPages }}</span>
      <button
        class="btn-pagination"
        :disabled="loading || currentPage === totalPages"
        @click="emit('page-change', currentPage + 1)"
      >
        Siguiente
      </button>
    </div>
  </div>
</template>
