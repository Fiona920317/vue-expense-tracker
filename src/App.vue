<template>
  <Header />
  <div class="container">
    <Balance :total="total" />
    <IncomeExpenses :income="income" :expenses="expenses" />
    <TransactionList
      :transactions="transactions"
      @editedTransactionId="editTransaction"
      @deletedTransactionId="deleteTransaction"
    />
    <EditTransactionForm v-if="edit_state" />
    <AddTransactionForm v-else @addNewTransaction="addNewTransaction" />
  </div>
</template>

<script setup>
import Header from "./components/Header.vue";
import Balance from "./components/Balance.vue";
import IncomeExpenses from "./components/IncomeExpenses.vue";
import TransactionList from "./components/TransactionList.vue";
import EditTransactionForm from "./components/EditTransactionForm.vue";
import AddTransactionForm from "./components/AddTransactionForm.vue";

import { ref, computed } from "vue";

const transactions = ref([
  //用ref才有響應式功能，能即時更新資料到畫面上
  { id: 1, text: "Flower", amount: -20 },
  { id: 2, text: "Salary", amount: 300 },
  { id: 3, text: "Book", amount: -10 },
  { id: 4, text: "Camera", amount: 150 },
]);
let edit_state = true;

//Get total
const total = computed(() => {
  return transactions.value.reduce((acc, transaction) => {
    return acc + transaction.amount;
  }, 0);
});

//Get income & expenses
const income = computed(() => {
  return transactions.value
    .filter((transaction) => transaction.amount > 0)
    .reduce((acc, transaction) => {
      return acc + transaction.amount;
    }, 0);
});

const expenses = computed(() => {
  return transactions.value
    .filter((transaction) => transaction.amount < 0)
    .reduce((acc, transaction) => {
      return acc + transaction.amount;
    }, 0);
});

//addNewTransaction
const addNewTransaction = (transactionData) => {
  transactions.value.push({
    id: Math.random().toString(36).substring(2, 12),
    text: transactionData.text,
    amount: transactionData.amount,
  });
};
//deleteTransaction
const deleteTransaction = (Id) => {
  console.log("emit Id to App.vue", Id);
  transactions.value = transactions.value.filter((item) => item.id != Id);
};

//editTrasaction
const editTransaction = (Id) => {
  console.log(Id);
  const temp = { ...transactions.value.find((item) => item.id == Id) };
  console.log(temp);
};
</script>
