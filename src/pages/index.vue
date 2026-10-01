<script lang="ts" setup>
import Child from './child.vue'

const msg = ref('hello world')

const handleClick = (num: number) => {
  console.log('index click', num)
}

defineOptions({ name: 'index' })
</script>

<template>
  <div>index</div>
  <router-link to="/myhome">myhome</router-link>
  <HelloWorld :msg="msg"></HelloWorld>

  <!-- A basic anchor icon from Phosphor icons -->
  <div class="i-ph-anchor-simple-thin" />
  <!-- An orange alarm from Material Design Icons -->
  <div class="i-mdi-alarm text-orange-400" />
  <!-- A large Vue logo -->
  <div class="i-logos-vue text-3xl" />
  <!-- Sun in light mode, Moon in dark mode, from Carbon -->
  <button class="i-carbon-sun dark:i-carbon-moon" />
  <!-- Twemoji of laugh, turns to tear on hovering -->
  <div class="i-twemoji-grinning-face-with-smiling-eyes hover:i-twemoji-face-with-tears-of-joy" />

  <Child @add-number="handleClick"></Child>
</template>

<style scoped></style>

<route lang="yaml">
meta:
  layout: empty-layout
</route>
