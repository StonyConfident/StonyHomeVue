<template>
    <div class="home">
        <div class="sidebar">
            <button
                v-for="item in list"
                :key="item.id"
                :class="['nav_btn',{active:activateId ===item.id}]"
                @click="activateId=item.id"
            >{{ item.name }}
            </button>
        </div>
        <div class="content">
            <component :is="currentComponent"></component>
        </div>
    </div>
</template>


<script setup>
import {ref,computed} from 'vue';
import Page1 from './HomeComponents/page1.vue';
import Page2 from './HomeComponents/page2.vue';

const list = [
    {id:1,name:'个人介绍',component:Page1},
    {id:2,name:'工作区',component:Page2},
]
const activateId = ref(1)
const currentComponent = computed(() => {
    return list.find(item=>item.id === activateId.value)?.component
})
</script>



<style scoped>
    .home {
        display: flex;
        width: 100vw;
        height: 100vh;
    }
    .sidebar {
        width: 200px;
        background-color: #2c3e50;
        /* padding-top: 20px; */
        display: flex;
        flex-direction: column;
        /* gap: 10px; */
    }
    .nav_btn {
        border: none;
        background: transparent;
        color: #fff;
        padding: 12px 20px;
        text-align: left;
        cursor: pointer;
    }
    .nav_btn.active {
        background-color: #3498db;
    }
    .content {
        flex:1;
        padding:20px;
        background-color:#ecf0f1;
    }
</style>