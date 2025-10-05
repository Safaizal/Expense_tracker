<template>
  <h3>Add your Transaction here...</h3>
  <form id="form" @submit.prevent="onSubmit">
    <div class="form-control">
      <label for="text">Text</label>
      <input type="text" id="text" v-model="text" placeholder="Enter your text..." />
    </div>
    <div class="form-control">
      <label for="amount">
        Amount <br /> (negative - expense, positive - income)
      </label>
      <input type="text" id="amount" v-model="amount" placeholder="Enter your amount..." />
    </div>
    <button class="btn">Add Transaction</button>
  </form>
</template>

<script setup>

import { ref } from 'vue';
import { useToast } from 'vue-toastification';

const text = ref('')
const amount = ref('')

const emit = defineEmits([
  'transactionsSubmitted'
])

const toast = useToast()

const onSubmit = () => {
  if (!text.value || !amount.value){
    toast.error("Both fields are required!!!")
    return 
  }
  
  const trancdata = {
    text : text.value,
    amount : parseFloat(amount.value)
  }

  emit('transactionsSubmitted', trancdata)
  text.value = ''
  amount.value = ''
}

</script>
