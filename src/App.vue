<script setup>
import { computed, ref } from 'vue'
import BookList from './components/BookList.vue'
import SearchBar from './components/SearchBar.vue'
import booksData from './data/books.json'

const books = ref(booksData)
const search = ref('')

const filteredBooks = computed(() => {
  const query = search.value.trim().toLowerCase()
  return books.value.filter(
    (book) =>
      book.title.toLowerCase().includes(query) ||
      book.author.toLowerCase().includes(query),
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
    <SearchBar v-model="search" class="mb-4" />
    <BookList :books="filteredBooks" />
  </main>
</template>
