<template>

  <HeaderPage />

  <div class="container">
    <BalancePage :total="total" />
    <IncomePage :incometotal="+incometotal" :expensetotal="+expensetotal"/> // they are passing as string by adding the + sign before them make it Number
    <TransactionPage :transactions="transactions"/>
    <AddTransaction />
  </div>

</template>

<script setup>

import HeaderPage from './components/HeaderPage.vue'
import BalancePage from './components/BalancePage.vue'
import IncomePage from './components/IncomePage.vue'
import TransactionPage from './components/TransactionPage.vue'
import AddTransaction from './components/AddTransaction.vue'
// to make something reative we need ref

import { ref, computed } from 'vue'

const transactions = ref([
  { id: 1, text: "A", amount: 9000 },
  { id: 2, text: "B", amount: -4000 },
  { id: 3, text: "C", amount: 7000 },
  { id: 4, text: "D", amount: -6000 },
])

const total = computed(() => {
  return transactions.value.reduce((acc, transactions) => { // to Add all value in transactions
    return acc + transactions.amount
  }, 0)
})

const income = transactions.value.filter((transactions) => transactions.amount > 0)
const expense = transactions.value.filter((transactions) => transactions.amount < 0)

const incometotal = computed(() => {
  return income.reduce((acc, transactions) => {
    return acc + transactions.amount
  }, 0)
})

const expensetotal = computed(() => {
  return expense.reduce((acc, transactions) => {
    return acc + transactions.amount
  }, 0)
})

</script>