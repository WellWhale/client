<template>
  <div class="container">
    <table class="table table-hover">
      <caption>
        total :
        {{
          count
        }}
      </caption>
      <thead>
        <tr>
          <th>No.</th>
          <th>도서명</th>
          <th>저자</th>
          <th>출판사</th>
          <th>출판일수</th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="book in bookList"
          v-bind:key="book.no"
          v-on:click="goToDetail(book.no)"
        >
          <td>{{ book.no }}</td>
          <td>{{ book.name }}</td>
          <td>{{ book.writer }}</td>
          <td>{{ book.publisher }}</td>
          <td>
            {{ useDatesUtils.dateFormat(book.publication_date, "yyyy-MM-dd") }}
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
// 1) 데이터 준비
import axios from "axios";
import useDatesUtils from "@/utils/useDates";
import { computed, onBeforeMount, shallowRef } from "vue";

const bookList = shallowRef([]); // 반응형 객체

const count = computed(() => {
  return bookList.value.length;
});

import { useRouter } from "vue-router";
const router = useRouter();
const goToDetail = (bookNo) => {
  router.push({ name: "bookInfo", params: { bno: bookNo } });
  // bno 는 index 때문인가?
  // query 는 어떨때 쓰고 params는 어떨때 쓰는가?
};

// 2) 서버로부터 데이터 가져오기 -> axios API -> axios 임포트
const getBookList = async () => {
  let result = await axios.get("/api/books").catch((err) => console.log(err));
  bookList.value = result.data;
};

// 3) 컴포넌트가 화면에 보여지기 전에 데이터를 bookList 에 할당
onBeforeMount(() => {
  getBookList();
});
</script>

<style scoped>
table * {
  text-align: center;
}
</style>
