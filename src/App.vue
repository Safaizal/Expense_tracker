<template>

  <HeaderPage />

  <div class="container">
    <BalancePage />
    <IncomePage />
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

import { ref } from 'vue'

const transactions = ref([
  { id: 1, text: "A", amount: 9000 },
  { id: 2, text: "B", amount: -4000 },
  { id: 3, text: "C", amount: 7000 },
  { id: 4, text: "D", amount: -6000 },
])

</script>