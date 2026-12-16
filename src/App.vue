<script setup>
import { ref } from 'vue'
import BookList from './components/BookList.vue'
import booksData from './data/books.json'

const books = ref(booksData)
</script>

<template>
  <nav class="navbar bg-dark sticky-top" data-bs-theme="dark">
    <div class="container">
      <span class="navbar-brand mb-0 h1">Bookstore</span>
    </div>
  </nav>

  <main class="container py-4">
    <h1 class="h3 mb-4">Book catalog</h1>
    <BookList :books="books" />
  </main>
</template>
