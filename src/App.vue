<script setup>
import { computed, ref, watch } from 'vue'
import BookList from './components/BookList.vue'
import Cart from './components/Cart.vue'
import SearchBar from './components/SearchBar.vue'
import booksData from './data/books.json'

const books = ref(booksData)
const search = ref('')
const genre = ref('')
const sort = ref('')
const cart = ref(loadCart())

function loadCart() {
  try {
    const saved = JSON.parse(localStorage.getItem('cart')) ?? []
    return saved.flatMap(({ id, quantity }) => {
      const book = booksData.find((book) => book.id === id)
      return book && Number.isInteger(quantity) && quantity > 0 ? [{ ...book, quantity }] : []
    })
  } catch {
    return []
  }
}

watch(
  cart,
  (items) => {
    try {
      localStorage.setItem('cart', JSON.stringify(items.map(({ id, quantity }) => ({ id, quantity }))))
    } catch {
      return
    }
  },
  { deep: true },
)

const cartCount = computed(() => cart.value.reduce((total, item) => total + item.quantity, 0))

function addToCart(book) {
  const item = cart.value.find((item) => item.id === book.id)
  if (item) item.quantity++
  else cart.value.push({ ...book, quantity: 1 })
}

function increase(id) {
  cart.value.find((item) => item.id === id).quantity++
}

function decrease(id) {
  const item = cart.value.find((item) => item.id === id)
  if (item.quantity > 1) item.quantity--
  else cart.value = cart.value.filter((item) => item.id !== id)
}

const genres = computed(() => [...new Set(books.value.map((book) => book.genre))].sort())

const filteredBooks = computed(() => {
  const query = search.value.trim().toLowerCase()
  const result = books.value.filter(
    (book) =>
      (!genre.value || book.genre === genre.value) &&
      (book.title.toLowerCase().includes(query) || book.author.toLowerCase().includes(query)),
  )
  if (sort.value === 'asc') result.sort((a, b) => a.price - b.price)
  if (sort.value === 'desc') result.sort((a, b) => b.price - a.price)
  return result
})
</script>

<template>
  <nav class="navbar bg-dark sticky-top" data-bs-theme="dark">
    <div class="container">
      <span class="navbar-brand mb-0 h1">Bookstore</span>
      <button
        type="button"
        class="btn btn-outline-light"
        data-bs-toggle="offcanvas"
        data-bs-target="#cart"
        aria-controls="cart"
      >
        Cart <span class="badge text-bg-primary">{{ cartCount }}</span>
      </button>
    </div>
  </nav>

  <main class="container py-4">
    <h1 class="h3 mb-4">Book catalog</h1>
    <div class="row g-2 mb-4">
      <div class="col-12 col-md-6">
        <SearchBar v-model="search" />
      </div>
      <div class="col-12 col-sm-6 col-md-3">
        <select v-model="genre" class="form-select" aria-label="Filter by genre">
          <option value="">All genres</option>
          <option v-for="option in genres" :key="option">{{ option }}</option>
        </select>
      </div>
      <div class="col-12 col-sm-6 col-md-3">
        <select v-model="sort" class="form-select" aria-label="Sort by price">
          <option value="">Default order</option>
          <option value="asc">Price: low to high</option>
          <option value="desc">Price: high to low</option>
        </select>
      </div>
    </div>
    <BookList :books="filteredBooks" @add-to-cart="addToCart" />
  </main>

  <Cart :items="cart" @increase="increase" @decrease="decrease" />
</template>
