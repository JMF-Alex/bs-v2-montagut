<script setup>
import { computed } from 'vue'

const props = defineProps({
  items: { type: Array, required: true },
})

defineEmits(['increase', 'decrease'])

const total = computed(() => props.items.reduce((sum, item) => sum + item.price * item.quantity, 0))
</script>

<template>
  <div id="cart" class="offcanvas offcanvas-end" tabindex="-1" aria-labelledby="cart-title">
    <div class="offcanvas-header">
      <h2 id="cart-title" class="offcanvas-title h5">Your cart</h2>
      <button type="button" class="btn-close" data-bs-dismiss="offcanvas" aria-label="Close"></button>
    </div>
    <div class="offcanvas-body">
      <ul v-if="items.length" class="list-group list-group-flush">
        <li v-for="item in items" :key="item.id" class="list-group-item px-0">
          <div class="d-flex justify-content-between gap-2">
            <div>
              <h3 class="h6 mb-1">{{ item.title }}</h3>
              <small class="text-body-secondary">{{ item.price.toFixed(2) }} € each</small>
            </div>
            <span class="fw-semibold text-nowrap">{{ (item.price * item.quantity).toFixed(2) }} €</span>
          </div>
          <div class="btn-group btn-group-sm mt-2">
            <button
              type="button"
              class="btn btn-outline-secondary"
              :aria-label="`Remove one ${item.title}`"
              @click="$emit('decrease', item.id)"
            >
              -
            </button>
            <span class="btn btn-outline-secondary disabled">{{ item.quantity }}</span>
            <button
              type="button"
              class="btn btn-outline-secondary"
              :aria-label="`Add one ${item.title}`"
              @click="$emit('increase', item.id)"
            >
              +
            </button>
          </div>
        </li>
      </ul>
      <p v-else class="text-body-secondary text-center my-4">Your cart is empty</p>
      <div v-if="items.length" class="d-flex justify-content-between border-top pt-3 mt-2 fs-5">
        <span>Total</span>
        <strong>{{ total.toFixed(2) }} €</strong>
      </div>
    </div>
  </div>
</template>
