<template>
  <div>
    <input v-model="search" type="text" placeholder="Search by name..." class="form-control mb-2" @input="handleSearch">
  </div>
</template>

<script lang="ts">
import { Component, Emit, Prop, Vue } from 'vue-property-decorator';

@Component
export default class SearchBar extends Vue {

  search = ''

  handleSearch() {
    this.$emit('search', this.search)
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
</style>
