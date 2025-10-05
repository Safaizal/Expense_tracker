<template>
  <h3>History</h3>
  <ul id="list" class="list">
    <li v-for="item in transactions" :key="item.id" :class="item.amount < 0 ? 'minus' : 'plus'">
      {{ item.text }} <span>{{ item.amount }}$</span>
      <button class="delete-btn" @click="deleteTransaction(item.id)">x</button>
    </li>
  </ul>

</template>

<script setup>
import { defineProps } from 'vue';

const emit = defineEmits(['transactionDeleted'])

const props = defineProps({
  transactions : {
    type : Array,
    required : true
  }
})

const deleteTransaction = (id) => {
  emit('transactionDeleted', id)
}

</script>
