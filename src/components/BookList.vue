<script setup>
import BookCard from './BookCard.vue'

defineProps({
  books: { type: Array, required: true },
})

defineEmits(['add-to-cart'])
</script>

<template>
  <div v-if="books.length" class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
    <div v-for="book in books" :key="book.id" class="col">
      <BookCard :book="book" @add-to-cart="$emit('add-to-cart', $event)" />
    </div>
  </div>
  <p v-else class="alert alert-info text-center" role="status">No results</p>
</template>
