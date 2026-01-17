<script setup>
import { ref, computed } from 'vue'
import Home from './views/Home.vue';
import Tools from './views/Tools.vue';
import Waiting from './views/Waiting.vue';

const navList = [
  {id:1,component:Home,name:'首页'},
  {id:2,component:Tools,name:'好用工具'},
  {id:3,component:Waiting,name:'未完待续'}
]
const activateId = ref(1)
const currentComponent = computed(() => {
    return navList.find(item=>item.id === activateId.value)?.component
})
const handleClick = (id) =>{
    activateId.value = id
}
</script>

<template>
  <div class="appindex">
    <div class="navbar">
      <button v-for="item in navList"
          :key="item.id"
          @click="handleClick(item.id)"
          :class="{active: activateId === item.id}"
      >
          {{ item.name }}
      </button>
    </div>

    <div class="content">
      <component :is="currentComponent"></component>
    </div>
  </div>
</template>


<style scoped>
.appindex {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  margin: 0;
  padding: 0;
}
.navbar {
  /* position:fixed;*/
  /* top: 0;
  left: 0;
  right: 0; */
  height: 80px;
  width: 100%;
  display: flex;
  background: url(./assets/navbar_background.png) no-repeat;
  background-size: 100% 100%;
}

.content {
  flex: 1;
  /* padding: 20px; */
  /* margin-top: 60px;
  min-height: calc(100vh-80px); */
  /* padding:20px; */
}
button{
  border:none;
  background: none;
  padding: 8px 16px;
  cursor: pointer;
  border-radius: 4px;
}
.active {
  background-color: #42b983;
  color: white;
}
</style>
