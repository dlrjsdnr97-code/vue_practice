<!-- App.vue -->
<script>
import FancyButton from '@/components/FancyButton.vue';
import MainLayout from '@/components/MainLayout.vue';
export default {
  data() {
    return {
      buttonname : '클릭'
    }
  },
  components: {
    FancyButton,
    MainLayout
  }
}
</script>

<template>
  <h1>나는 App.vue</h1>

  <MainLayout>
    <template #header>
      <h1>Header</h1>
    </template>
    <template #default>
      <h1>contents !!</h1>
    </template>
    <template #footer>
      <h1>footer</h1>
    </template>
  </MainLayout>


  <FancyButton v-slot="{ buttonname }">
    {{buttonname}}
  </FancyButton>
</template>

<style scoped>

</style>
