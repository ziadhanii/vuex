<template>
  <button @click="addOne">Add 1</button>
</template>

<script>
export default {
  methods: {
    addOne() {
      return this.$store.state.counter++;
    },
  },
};
</script>
