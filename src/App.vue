<template>
  <main class="app-shell">
    <section class="card">
      <p class="eyebrow">Практическая работа по Vue</p>
      <h1>Счетчик: {{ count }}</h1>
      <button type="button" class="counter-button" @click="increment">
        Увеличить
      </button>
      <Child message="Привет из родительского компонента!" />
    </section>
  </main>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import Child from './components/Child.vue'

const count = ref(0)

const increment = () => {
  count.value++
}

onMounted(() => {
  console.log('Компонент App смонтирован!')
})
</script>
