<script>
export default {
    data() {
        return {
            buttonname: 'ㅂㅂ'
        }
    }
}
</script>

<template>
    <button class="fancy-btn">
        <slot :buttonname>디폴트 문자</slot>
    </button>
</template>