<script setup>
import BookCard from './BookCard.vue'

defineProps({
  books: { type: Array, required: true },
})
</script>

<template>
  <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
    <div v-for="book in books" :key="book.id" class="col">
      <BookCard :book="book" />
    </div>
  </div>
</template>
