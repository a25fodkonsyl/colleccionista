<script setup>
const route = useRoute()

useHead({
  title: 'Detail'
})
</script>

<template>
  <h1>Detail</h1>
  <p>Identificador: {{ route.params.id }}</p>
</template>