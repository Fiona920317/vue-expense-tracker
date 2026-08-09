<template>
  <h3>Add new transaction</h3>

  <form id="form" @submit.prevent="onSubmit" novalidate>
    <div class="form-control">
      <label for="text">Text</label>
      <input
        type="text"
        id="text"
        placeholder="Enter text..."
        required
        v-model="temp.text"
        autocomplete="off"
      />
    </div>
    <div class="form-control">
      <label for="amount">
        Amount
        <br />
        (negative - expense, positive - income)
      </label>
      <input
        type="number"
        id="amount"
        placeholder="Enter amount..."
        required
        v-model="temp.amount"
      />
    </div>
    <button class="btn" type="submit">Add transaction</button>
  </form>
</template>
<script setup>
import { ref } from "vue";
import { toast } from "vue3-toastify";
import "vue3-toastify/dist/index.css";

//Add a new transaction record
const temp = ref({ id: null, text: null, amount: null });
const emit = defineEmits(["addNewTransaction"]);

const onSubmit = () => {
  if (!temp.value.text || !temp.value.amount) {
    console.log("failed");
    validationFailed();
  } else {
    console.log("successed", temp.value);
    validationSuccessed();
    emit("addNewTransaction", temp.value);
    temp.value.text = null;
    temp.value.amount = null;
  }
};
const validationFailed = () => {
  toast.error("Text and Amount are both required!", {
    autoClose: 2000, // 2秒後自動關閉
  });
};
const validationSuccessed = () => {
  toast.success("Successfully added!", {
    autoClose: 2000, // 2秒後自動關閉
  });
};
</script>
