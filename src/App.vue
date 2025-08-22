<script setup>
  import { ref } from 'vue';
  import Calendar from './Calendar.vue';

  const selectedDate = ref();
  const onSelectDate = (param) => {
    selectedDate.value = new Date(param);
  };
</script>

<template>
  <Calendar :date="'2018-07-10'" :locale="'en'" @select-date="onSelectDate" />
  <h1>{{ selectedDate }}</h1>
</template>

<style scoped></style>
