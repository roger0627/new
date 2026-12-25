<script setup>
import HelloWorld from './components/HelloWorld.vue'
import { reactive, ref,watch, watchEffect } from 'vue'

const test = ref(0)
const test2 = ref({
  name:'roger',
  age:18
})
const test3 = reactive({
  gender:'難',
  address:'北投區'
})
watchEffect(()=>{
  console.log('監聽開始了',test2.value,test3.address,test3.gender);
})
</script>

<template>
  <h1>我的測試</h1>
  TEST{{ test }}
  <br>
  <br>
  TEST2{{ test2.name}}
  <button @click="test2=123">watch button</button>
  <button @click="test3.gender='女'">watch test3 button</button>
</template>
