<template>
  <h3>History</h3>
  <ul id="list" class="list" v-for="(item, key) in transactions" :key="item.id">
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
</template>
<script setup>
const emit = defineEmits(["editedTransactionId", "deletedTransactionId"]);
const props = defineProps({
  transactions: {
    type: Array,
    required: true,
  },
});

const edit = (Id) => {
  console.log("edit", Id);
};
</script>
