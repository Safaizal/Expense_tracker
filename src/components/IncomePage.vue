<template>
  <div class="inc-exp-container">
    <div>
      <h4>Income</h4>
      <p id="money-plus" class="money plus">+${{ incometotal }}</p>
    </div>
    <div>
      <h4>Expense</h4>
      <p id="money-minus" class="money minus">${{ expensetotal }}</p>
    </div>
  </div>
</template>

<script setup>

import { defineProps } from 'vue';

const props = defineProps({
  incometotal : {
    type : Number,
    required : true
  },
  expensetotal : {
    type : Number,
    required : true
  }
})
</script>
