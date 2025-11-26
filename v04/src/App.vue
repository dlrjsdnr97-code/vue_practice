<!-- App.vue -->
<script>
import ChildCom from './components/ChildComponent.vue'

export default{
  data() {
    return {
      name : 'Jogn',
      age : 30,
    }
  },
  methods: {
    ageInc() {
      this.age++
    }
  },
  components: {
    ChildCom
  }
}
</script>

<template>
  <h1>나는 부모</h1>
  <button @click="ageInc">age++</button>
  <ChildCom :name="name" v-bind:age="age" />
</template>

<style>

</style>
