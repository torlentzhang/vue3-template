<script lang="ts" setup>
const router = useRouter()

defineOptions({ name: '404-layout' })
</script>

<template>
  <div>
    <h1>404 - Page Not Found</h1>
    <router-view></router-view>
    <button @click="() => router.back()">返回</button>
  </div>
</template>

<style scoped></style>
