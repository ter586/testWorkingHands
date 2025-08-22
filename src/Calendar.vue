<script setup>
  import { computed, onMounted, ref } from 'vue';

  const props = defineProps({
    date: {
      type: String,
      default: new Date().toString(),
    },
    locale: {
      type: String,
      default: 'en',
    },
  });

  const emits = defineEmits(['select-date']);

  const weekDaysEn = ['Sun', 'Mon', 'Tue', 'Wen', 'Thu', 'Fri', 'Sat'];
  const weekDaysRu = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'];

  const date = ref(new Date(props.date));

  const selectDate = ref(
    new Date(
      date.value.getFullYear(),
      date.value.getMonth(),
      date.value.getDate()
    )
  );

  const firstDayInMonth = computed(() => {
    return new Date(date.value.getFullYear(), date.value.getMonth(), 1);
  });

  const lastDayInMonth = computed(() => {
    return new Date(
      date.value.getFullYear(),
      date.value.getMonth() + 1,
      0
    ).getDate();
  });

  const getDaysInMonthEn = computed(() => {
    const diffFDayMonthAndFDayWeek = firstDayInMonth.value.getDay();

    const arrDays = [];

    for (let i = 0, j = 1; i < 42; i++) {
      arrDays.push({
        id: i,
        value: 0,
        date: date.value,
      });
      if (
        i >= diffFDayMonthAndFDayWeek &&
        i < lastDayInMonth.value + diffFDayMonthAndFDayWeek
      ) {
        arrDays[i].value = j;
        arrDays[i].date = new Date(
          date.value.getFullYear(),
          date.value.getMonth(),
          j
        );
        j++;
      }
    }
    return arrDays;
  });

  const getDaysInMonthRu = computed(() => {
    const diffFDayMonthAndFDayWeek =
      firstDayInMonth.value.getDay() === 0
        ? 6
        : firstDayInMonth.value.getDay() - 1;

    const arrDays = [];

    for (let i = 0, j = 1; i < 42; i++) {
      arrDays.push({
        id: i,
        value: 0,
        date: date.value,
      });
      if (
        i >= diffFDayMonthAndFDayWeek &&
        i < lastDayInMonth.value + diffFDayMonthAndFDayWeek
      ) {
        arrDays[i].value = j;
        arrDays[i].date = new Date(
          date.value.getFullYear(),
          date.value.getMonth(),
          j
        );
        j++;
      }
    }
    return arrDays;
  });

  const onPreviousMonth = () => {
    date.value = new Date(
      date.value.getFullYear(),
      date.value.getMonth() - 1,
      date.value.getDate()
    );
  };

  const onNextMonth = () => {
    date.value = new Date(
      date.value.getFullYear(),
      date.value.getMonth() + 1,
      date.value.getDate()
    );
  };

  const onSelectDate = (day) => {
    if (day.value !== 0) {
      selectDate.value = new Date(
        date.value.getFullYear(),
        date.value.getMonth(),
        day.value
      );
      emits('select-date', selectDate.value);
    }
  };

  onMounted(() => {});
</script>

<template>
  <div class="container">
    <div class="month-control">
      <button
        class="prev-month button-change-month button"
        @click="onPreviousMonth"
      ></button>
      <div class="selected-month" v-if="props.locale === 'en'">
        {{ date.toLocaleString('en', { month: 'short' }) }}
        {{ date.getFullYear() }}
      </div>
      <div class="selected-month" v-if="props.locale === 'ru'">
        {{ date.toLocaleString('ru', { month: 'short' }) }}
        {{ date.getFullYear() }}
      </div>
      <button
        class="next-month button-change-month button"
        @click="onNextMonth"
      ></button>
    </div>
    <div class="week-days" v-if="props.locale === 'en'">
      <div class="week-day" v-for="weekDay in weekDaysEn" :key="weekDay">
        {{ weekDay }}
      </div>
    </div>
    <div class="week-days" v-if="props.locale === 'ru'">
      <div class="week-day" v-for="weekDay in weekDaysRu" :key="weekDay">
        {{ weekDay }}
      </div>
    </div>
    <div class="days" v-if="props.locale === 'en'">
      <button
        class="day button"
        @click="onSelectDate(day)"
        :class="[
          day.value === 0 ? 'non-button' : 'day-button',
          day.date.getTime() === selectDate.getTime() && day.value !== 0
            ? 'selected-day'
            : '',
        ]"
        v-for="day in getDaysInMonthEn"
        :key="day.id"
      >
        {{ day.value !== 0 ? day.value : '' }}
      </button>
    </div>
    <div class="days" v-if="props.locale === 'ru'">
      <button
        class="day button"
        @click="onSelectDate(day)"
        :class="[
          day.value === 0 ? 'non-button' : 'day-button',
          day.date.getTime() === selectDate.getTime() && day.value !== 0
            ? 'selected-day'
            : '',
        ]"
        v-for="day in getDaysInMonthRu"
        :key="day.id"
      >
        {{ day.value !== 0 ? day.value : '' }}
      </button>
    </div>
  </div>
</template>

<style scoped>
  .container {
    width: 200px;
    height: 200px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    border: 1px solid #d6d6d6;
  }

  .month-control,
  .week-days,
  .days {
    width: 100%;
  }

  .month-control {
    display: flex;
    justify-content: space-between;
  }

  .selected-month {
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .button {
    cursor: pointer;
  }

  .non-button {
    cursor: default;
  }

  .button-change-month {
    width: 20px;
    height: 20px;
    border: none;
  }

  .prev-month,
  .next-month {
    background-color: transparent;
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
  }

  .prev-month {
    background-image: url(./assets/icons/caret-left-svgrepo-com.svg);
  }

  .next-month {
    background-image: url(./assets/icons/caret-right-svgrepo-com.svg);
  }

  .selected-month {
    font-size: 12px;
  }

  .week-days {
    display: flex;
  }

  .week-day {
    flex: 1;
    display: flex;
    justify-content: center;
    font-size: 11px;
    color: #353535;
  }

  .days {
    height: 150px;
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    grid-template-rows: repeat(6, 1fr);
  }

  .day {
    display: flex;
    justify-content: center;
    align-items: center;
    border: 1px solid transparent;
    background-color: transparent;
    font-size: 12px;
  }

  .day-button:hover {
    background-color: rgba(145, 215, 235, 0.2);
  }

  .selected-day {
    border: 1px solid #91d7eb;
  }
</style>
