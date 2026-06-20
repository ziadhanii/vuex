<templete>
<button @click="addOne">Add 1</button>
</templete>


<script>
export default {
  methods: {
    addOne() {
      return this.$store.state.counter++;
    }
  }
};
</script>