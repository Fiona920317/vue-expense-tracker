<template>
  <h3>History</h3>
  <ul id="list" class="list" v-for="(item, key) in transactions" :key="item.id">
    <li :class="item.amount > 0 ? 'plus' : 'minus'">
      {{ item.text }} <span>${{ item.amount }}</span
      ><button class="delete-btn">x</button>
    </li>
    <!-- <li class="minus">
      Cash <span>-$400</span><button class="delete-btn">x</button>
    </li>
    <li class="plus">
      Part-time <span>$400</span><button class="delete-btn">x</button>
    </li> -->
  </ul>
</template>
<script setup>
import { defineProps } from "vue";

const props = defineProps({
  transactions: {
    type: Array,
    required: true,
  },
});
</script>
