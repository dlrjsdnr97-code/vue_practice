<!-- GlobalChild.vue -->
 
<script>
export default {
    beforeCreate() { console.log("GlobalComponentbeforeCreate") },
    created() { console.log("GlobalComponentcreated") },
    beforeMount() { console.log("GlobalComponentbeforeMount") },
    mounted() { console.log("GlobalComponentmounted") },
    beforeUpdate() { console.log("GlobalComponentbeforeUpdate") },
    updated() { console.log("GlobalComponentupdated") },
    deforeUnmount() { console.log("GlobalComponentdeforeUnmount") },
    unmounted() { console.log("GlobalComponentunmounted") },
}
</script>

<template>
    <h1>전역 컴포넌트</h1>
    <p>전역 컴포넌트입니다</p>
</template>

<style scoped>
h1 { color: red;}
p { color: orange;}
</style>