<template>

  <HeaderPage />

  <div class="container">
    <BalancePage />
    <IncomePage />
    <TransactionPage />
    <AddTransaction />
  </div>

</template>

<script>

import HeaderPage from './components/HeaderPage.vue'
import BalancePage from './components/BalancePage.vue'
import IncomePage from './components/IncomePage.vue'
import TransactionPage from './components/TransactionPage.vue'
import AddTransaction from './components/AddTransaction.vue'

export default {
  components : {
    HeaderPage, BalancePage, IncomePage, TransactionPage, AddTransaction
  }
}

</script>