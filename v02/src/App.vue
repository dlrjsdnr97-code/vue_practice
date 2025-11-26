<!-- App.vue -->

<script>
export default {
    methods: {
        logInput() {
            console.log(this.$refs.myInput.value);
            // console.log(document.getElementById("myInput").value); 이걸 쓰려면 밑의 input에 id="myInput"
        }
    }
}

</script>


<template>
    <div>
        <input type="text" ref="myInput" />
        <button @click="logInput">Log</button>
    </div>

</template>
