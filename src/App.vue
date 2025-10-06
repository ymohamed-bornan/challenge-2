<template>
  <div id="app">
    <!-- <img alt="Vue logo" src="./assets/logo.png">
    <HelloWorld msg="Welcome to Your Vue.js + TypeScript App"/> -->
    <h1>Users</h1>
    <SearchBar @search="searchByName"></SearchBar>
    <div v-if="loading" class="d-flex">
      <span class="spinner-border text-primary"></span>
      <p class="ml-3 font-weight-bold">Loading...</p>
    </div>
    <UserTable v-if="!loading" :users="getUsers" @delete="deleteUser"></UserTable>
  </div>
</template>

<script lang="ts">
import { Component, Vue } from 'vue-property-decorator';
import axios from 'axios';
import HelloWorld from './components/HelloWorld.vue';
import UserTable from './components/UserTable.vue';
import SearchBar from './components/SearchBar.vue';
import { user } from './user';

@Component({
  components: {
    UserTable,
    SearchBar
  },
})
export default class App extends Vue {

  loading = false
  
  search = ""
  users: user[] = []

  async mounted() {
    this.loading = true;
    try {
        const response = await axios.get<user[]>('https://jsonplaceholder.typicode.com/users')
        this.users = response.data;
        console.log('Users:',this.users);
        
    } catch (error) {
        console.log('API Error', error);
        
    }
    finally {
      this.loading = false;
    }
  }

  async deleteUser(userId: number) {
    try {
      await axios.delete<user[]>('https://jsonplaceholder.typicode.com/users/${userId}')
      this.users = this.users.filter(user => user.id !== userId)
    } catch (error) {
      console.log('Error deleting user', error);
    }
  }

  get getUsers(): user[] {
    // console.log('filteredusers:',this.users.filter(user => user.name.toLowerCase().includes(this.search)));
    
    return this.users.filter(user => user.name.toLowerCase().includes(this.search))
  }

  searchByName(searchitem: string) {
    this.search = searchitem
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
  h1{
    text-align: left;
  }
}
</style>
