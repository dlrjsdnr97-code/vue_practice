<!-- ChildComponent.vue -->
<script>
export default{
    props: ["name", "age"],
    created() {
        // 훅 써서 잘 받아오는지 확인용
        console.log(this.name)
    },
    methods: {
        propsUpdater() {
            this.age = 30;
        }
    }
}
</script>

<template>
    <h1>Child component</h1>
    <p>Name : {{ name }}</p>
    <p>Age : {{ age }}</p>
</template>