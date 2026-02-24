<script setup lang="ts">
  import { ref } from 'vue'

  defineProps<{ msg: string }>()

  const count = ref(0)
  const arr = [10, 20, 30, 40]
</script>

<template>
  <h1>{{ msg }}</h1>

  <div class="card">
    <button :class="[{ 'text-blue-400': count > 2 }, 'px-4 py-2']" type="button" @click="count++">
      count is {{ count }}
    </button>
    <p>
      Edit
      <code>components/HelloWorld.vue</code> to test HMR
    </p>
  </div>
  <ul>
    <li
      v-for="item in arr"
      :key="item"
      class="cursor-pointer"
      :content="item"
      @click="count += item"
    >
      {{ item }}
    </li>
  </ul>

  <p>
    Check out
    <a href="https://vuejs.org/guide/quick-start.html#local" target="_blank">create-vue</a>, the
    official Vue + Vite starter
  </p>
  <p>
    Learn more about IDE Support for Vue in the
    <a href="https://vuejs.org/guide/scaling-up/tooling.html#ide-support" target="_blank"
      >Vue Docs Scaling up Guide</a
    >.
  </p>
  <p class="read-the-docs">Click on the Vite and Vue logos to learn more</p>
</template>

<style scoped>
  .read-the-docs {
    color: #888;
  }
</style>
