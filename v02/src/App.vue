<!-- setup은 compositon api용
option api는 옛날거지만 기존 vue로 구성된 페이지들은 아직 option써서 알아야함 -->
<script>
export default {
    // vue에서 사용할 data라는 '속성'을 정의
    data() {
        return {
            // 'channel', 'subscribe'라는 변수에 각각 할당
            channel : "<b>홈페이지 만들기</b>",
            subscribe: 2677,
        }
    },
};
</script>

<!-- text interpolation -->
 <!-- v-pre는 그냥 태그 안의 글자 그대로 렌더링됨 -->
<template>
    <h1 v-pre>채널명 : {{ channel }}</h1>
    <h2>수강수 : {{ subscribe }}</h2>
    <p>오늘의 행운의 숫자 : {{ Math.ceil(Math.random() * 45) }}</p>

    <!-- 위의 text interpolation과 밑의 directive는 같음 -->
    <!-- v-html하면 글자 진해짐(대신 속성에 b태그 넣어야함) -->
    <p v-html="channel"></p>
    <p v-text="subscribe"></p>

    <!-- v-if는 참이면 출력, 거짓이면 출력x -->
    <h1></h1>
</template>

<style>

</style>
