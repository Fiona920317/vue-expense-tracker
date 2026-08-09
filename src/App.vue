<template>
  <Header />
  <div class="container">
    <Balance :total="total" />
    <IncomeExpenses :income="income" :expenses="expenses" />
    <TransactionList
      :transactions="transactions"
      @deletedTransactionId="deleteTransaction"
    />
    <AddTransactionForm @addNewTransaction="addNewTransaction" />
  </div>
</template>

<script setup>
import Header from "./components/Header.vue";
import Balance from "./components/Balance.vue";
import IncomeExpenses from "./components/IncomeExpenses.vue";
import TransactionList from "./components/TransactionList.vue";
import AddTransactionForm from "./components/AddTransactionForm.vue";

import { ref, computed, onMounted } from "vue";
import { toast } from "vue3-toastify";
import "vue3-toastify/dist/index.css";

const transactions = ref([
  //用ref才有響應式功能，能即時更新資料到畫面上
]);

onMounted(() => {
  const savedTransactions = JSON.parse(localStorage.getItem("transactions"));
  if (savedTransactions) {
    transactions.value = savedTransactions;
  }
});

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
  localStorage.setItem("transactions", JSON.stringify(transactions.value));
};
//deleteTransaction
const deleteTransaction = (Id) => {
  console.log("emit Id to App.vue", Id);
  transactions.value = transactions.value.filter((item) => item.id != Id);
  toast.success("Transaction deleted!", {
    autoClose: 2000, // 2秒後自動關閉
  });
  localStorage.setItem("transactions", JSON.stringify(transactions.value));
};
</script>
