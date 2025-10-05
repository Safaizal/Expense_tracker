<template>
  <h3>Add your Transaction here...</h3>
  <form id="form" @submit.prevent="onSubmit">
    <div class="form-control">
      <label for="text">Text</label>
      <input type="text" id="text" placeholder="Enter your text..." />
    </div>
    <div class="form-control">
      <label for="amount">
        Amount <br /> (negative - expense, positive - income)
      </label>
      <input type="number" id="amount" placeholder="Enter your amount..." />
    </div>
    <button class="btn">Add Transaction</button>
  </form>
</template>

<script setup>

const onSubmit = () => {
  console.log("submit")
}

</script>
