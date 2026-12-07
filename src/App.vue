<script setup>
import { ref } from 'vue'
import RickMorty from './img/RickMorty.png'
import './App.css'
import Characters from './components/CharacterList.vue'

const characters = ref([])
const currentPage = ref(1)
const totalPages = ref(1)
const showCharacters = ref(false)
const loading = ref(false)
const error = ref('')
const searchQuery = ref('')

const reqApi = async (page = 1, name = searchQuery.value) => {
  loading.value = true
  error.value = ''
  searchQuery.value = name

  try {
    const params = new URLSearchParams({ page: String(page) })
    if (name) params.set('name', name)
    const api = await fetch(`https://rickandmortyapi.com/api/character?${params}`)

    if (!api.ok) {
      if (api.status === 404) {
        characters.value = []
        totalPages.value = 1
        currentPage.value = 1
        showCharacters.value = true
        return
      }
      throw new Error('No se pudieron cargar los personajes.')
    }

    const charactersApi = await api.json()
    characters.value = charactersApi.results
    totalPages.value = charactersApi.info.pages
    currentPage.value = page
    showCharacters.value = true
  } catch (requestError) {
    error.value = requestError.message
  } finally {
    loading.value = false
  }
}

const resetCharacters = () => {
  showCharacters.value = false
  characters.value = []
  currentPage.value = 1
  searchQuery.value = ''
}
</script>

<template>
  <Characters
    v-if="showCharacters"
    :characters="characters"
    :current-page="currentPage"
    :total-pages="totalPages"
    :loading="loading"
    :error="error"
    @page-change="page => reqApi(page)"
    @search="name => reqApi(1, name)"
    @reset="resetCharacters"
  />
  <div v-else>
    <h1 class="title">
      Rick and Morty
    </h1>
    <br>
    <img
      :src="RickMorty"
      alt="Rick and Morty"
      class="img-home"
    >
    <br>
    <button
      class="btn-search"
      :disabled="loading"
      @click="reqApi()"
    >
      {{ loading ? 'Cargando...' : 'Buscar Personajes' }}
    </button>
    <p
      v-if="error"
      class="error-message"
    >
      {{ error }}
    </p>
  </div>
</template>
