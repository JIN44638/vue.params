<template>
  <div class="card">
    <h2>게시글 상세</h2>
    <p>글번호 : {{ postId }}</p>
    <p>제목 : {{ post.title }}</p>
    <p>내용 : {{ post.content }}</p>
  </div>
</template>
<script setup>
import { ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
//  route.params.postId의 postId는 index.js에서 내가 설장한것 받아오는것
const postId = route.params.postId;
// null = 아무것도 없는것을 임의로 post에 담아두겠다.
const post = ref(null);
const dummyPosts = {
  101: { title: "Vue 시작하기", content: "Vue는 정말 쉬워요!" },
  202: { title: "Vue Router 배우기", content: "params는 유용해요!" },
};
post.value = dummyPosts[postId];
</script>

<style lang="scss" scoped>
@use "../assets/styles/card" as *;
</style>
