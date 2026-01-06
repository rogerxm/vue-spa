<template>
  <section class="flex flex-col">
    <h1 class="text-3xl">
      Pokemon <small class="text-blue-500 font-bold">{{ id }}</small>
    </h1>

    <img
      class="w-50 h-50 mt-5"
      width="200"
      height="200"
      :src="`https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/${id}.svg`"
    />

    <RouterLink
      class="bg-blue-500 p-2 text-white rounded mt-5 text-center"
      :to="{ name: 'pokemon', params: { id: id + 1 } }"
      >Siguiente</RouterLink
    >
  </section>
</template>

<script setup lang="ts">
interface Props {
  id: number
}

defineProps<Props>()
</script>
