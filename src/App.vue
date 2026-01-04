<script setup>
import { ref, watch } from 'vue'
import Navbar from './components/Navbar.vue'
import Home from './views/Home.vue';
import Tools from './views/Tools.vue';
import Waiting from './views/Waiting.vue';

const navbarRef = ref(null)
const currentPath = ref('/')
watch(
  ()=>navbarRef.value?.navPath,
  (newPath)=> {
    currentPath.value = newPath
  }
)
</script>


<template>
  <Navbar ref="navbarRef"/>
  <div class="content">
    <Home v-if="currentPath === '/'"/>
    <Tools v-if="currentPath === '/tools'"/>
    <Waiting v-if="currentPath === '/waiting'"/>
  </div>
</template>


<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.content {
  margin-top: 20px;
}
</style>
