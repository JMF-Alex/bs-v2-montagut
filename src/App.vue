<script setup>
import { computed, ref } from 'vue'
import BookList from './components/BookList.vue'
import SearchBar from './components/SearchBar.vue'
import booksData from './data/books.json'

const books = ref(booksData)
const search = ref('')
const genre = ref('')

const genres = computed(() => [...new Set(books.value.map((book) => book.genre))].sort())

const filteredBooks = computed(() => {
  const query = search.value.trim().toLowerCase()
  return books.value.filter(
    (book) =>
      (!genre.value || book.genre === genre.value) &&
      (book.title.toLowerCase().includes(query) || book.author.toLowerCase().includes(query)),
  )
})
</script>

<template>
  <nav class="navbar bg-dark sticky-top" data-bs-theme="dark">
    <div class="container">
      <span class="navbar-brand mb-0 h1">Bookstore</span>
    </div>
  </nav>

  <main class="container py-4">
    <h1 class="h3 mb-4">Book catalog</h1>
    <div class="row g-2 mb-4">
      <div class="col-12 col-md-8">
        <SearchBar v-model="search" />
      </div>
      <div class="col-12 col-md-4">
        <select v-model="genre" class="form-select" aria-label="Filter by genre">
          <option value="">All genres</option>
          <option v-for="option in genres" :key="option">{{ option }}</option>
        </select>
      </div>
    </div>
    <BookList :books="filteredBooks" />
  </main>
</template>
