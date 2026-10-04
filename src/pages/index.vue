<script lang="ts" setup>
import { registerSW } from 'virtual:pwa-register'

onMounted(() => {
  registerSW({
    immediate: true,
    onRegisteredSW(_url, registration) {
      setInterval(
        () => {
          registration?.update()
        },
        60 * 60 * 1000,
      )
    },
  })
})

defineOptions({ name: 'index' })
</script>

<template>
  <div>home</div>
</template>

<style scoped></style>

<route lang="yaml">
meta:
  layout: empty-layout
</route>
