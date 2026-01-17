<template>
    <nav class="navbar">
    <button v-for="item in navList"
        :key="item.path"
        @click="handleClick(item.path)"
        :class="{active: navPath === item.path}"
    >
        {{ item.name }}
    </button> 
    </nav>
</template>


<script setup>
import {ref} from 'vue'

const navPath = ref('/')
const navList = ref([{path:'/',name:'首页'},{path:'/tools',name:'好用工具'},{path:'/waiting',name:'未完待续'}])
const handleClick = (path) =>{
    navPath.value = path
}
defineExpose({navPath})
</script>

<style scoped>
    .navbar {
        position:fixed;
        top: 0;
        left: 0;
        display: flex;
        width: 100%;
        /* gap: 20px; */
        padding: 20px;
        background: url(../assets/navbar_background.png) no-repeat;
        background-size: 100% 100%;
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