<script setup>
defineProps({
  book: { type: Object, required: true },
})

defineEmits(['add-to-cart'])
</script>

<template>
  <article class="card h-100 shadow-sm">
    <div class="card-body d-flex flex-column">
      <div>
        <span class="badge text-bg-secondary mb-2">{{ book.genre }}</span>
      </div>
      <h2 class="card-title h5">{{ book.title }}</h2>
      <p class="card-text text-body-secondary">{{ book.author }}</p>
      <p class="card-text fs-5 fw-semibold mt-auto mb-0">{{ book.price.toFixed(2) }} €</p>
      <button type="button" class="btn btn-primary mt-3" @click="$emit('add-to-cart', book)">
        Add to cart
      </button>
    </div>
  </article>
</template>
