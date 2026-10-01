<script lang="ts" setup>
const number = ref(0)

const emits = defineEmits<{
  (e: 'addNumber', num: number): void
}>()

const handleClick = () => {
  number.value++
  console.log('childClick')
  emits('addNumber', number.value)
}

defineOptions({ name: 'child' })
</script>

<template>
  <div>
    <button @click="handleClick">cilck me</button>
  </div>
</template>

<style scoped></style>
