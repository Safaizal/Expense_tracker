<template>

  <HeaderPage />

  <div class="container">
    <BalancePage :total="total" />
    <IncomePage :incometotal="+incometotal" :expensetotal="+expensetotal"/> 
     <!-- they are passing as string by adding the + sign before them make it Number -->
    <TransactionPage :transactions="transactions" 
    @transactionDeleted="HandleDeleted"/>
    <AddTransaction @transactionsSubmitted="HandleTransactions"/>
  </div>

</template>

<script setup>
import { useToast } from 'vue-toastification'
import HeaderPage from './components/HeaderPage.vue'
import BalancePage from './components/BalancePage.vue'
import IncomePage from './components/IncomePage.vue'
import TransactionPage from './components/TransactionPage.vue'
import AddTransaction from './components/AddTransaction.vue'
// to make something reative we need ref

import { ref, computed, onMounted } from 'vue'
const transactions = ref([])

const total = computed(() => {
  return transactions.value.reduce((acc, transactions) => { // to Add all value in transactions
    return acc + transactions.amount
  }, 0)
})

const toast = useToast()

const incometotal = computed(() => {
  return transactions.value.filter((transactions) => transactions.amount > 0).reduce((acc, transactions) => {
    return acc + transactions.amount
  }, 0)
})

onMounted(() =>{
  const saved = JSON.parse(localStorage.getItem('transactions'))

  if (saved){
    transactions.value = saved
  }
})
const expensetotal = computed(() => {
  return transactions.value.filter((transactions) => transactions.amount < 0).reduce((acc, transactions) => {
    return acc + transactions.amount
  }, 0)
})

const HandleTransactions = (trancdata) => {
  transactions.value.push({
    id : generateId(),
    text : trancdata.text,
    amount : trancdata.amount
  })
  save()

  toast.success("Transcation Added")
}

const generateId = () => {
  return Math.floor(Math.random()*100000)
}

const HandleDeleted = (id) => {
  transactions.value = transactions.value.filter((transactions) => transactions.id !== id)
  save()

  toast.success("Successfully deleted")
}

const save = () => {
  localStorage.setItem('transactions', JSON.stringify(transactions.value))
}


</script>