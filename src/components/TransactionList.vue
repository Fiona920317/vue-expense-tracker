<template>
  <h3>History</h3>
  <ul
    v-if="transactions.length != 0"
    id="list"
    class="list"
    v-for="(item, key) in transactions"
    :key="item.id"
  >
    <li
      :class="item.amount > 0 ? 'plus' : 'minus'"
      @click="emit('editedTransactionId', item.id)"
    >
      {{ item.text }} <span>${{ item.amount }}</span>
      <button
        class="delete-btn"
        @click.prevent="emit('deletedTransactionId', item.id)"
      >
        x
      </button>
    </li>
  </ul>
  <div v-else style="text-align: center">
    <p style="font-size: 24px">No Transactions Here</p>
  </div>
</template>
<script setup>
const props = defineProps({
  transactions: {
    type: Array,
    required: true,
  },
});
const emit = defineEmits(["editedTransactionId", "deletedTransactionId"]);
</script>
