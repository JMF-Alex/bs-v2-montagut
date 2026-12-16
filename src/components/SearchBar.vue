<script setup>
defineProps({
  modelValue: { type: String, required: true },
})

defineEmits(['update:modelValue'])
</script>

<template>
  <input
    type="search"
    class="form-control"
    placeholder="Search by title or author..."
    aria-label="Search by title or author"
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)"
  />
</template>
