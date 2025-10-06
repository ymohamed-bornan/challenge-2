<template>
  <div>
    <table class="table table-striped table-bordered">

        <thead class="thead-dark">
            <tr>
                <th>Name</th>
                <th>Email</th>
                <th>Company name</th>
                <th>Street</th>
                <th>City</th>
                <th>Action</th>
            </tr>
        </thead>

        <tbody>
            <tr v-for="user in users" :key="user.id">
                <td>{{ user.name }}</td>
                <td>{{ user.email }}</td>
                <td>{{ user.company.name }}</td>
                <td>{{ user.address.street }}</td>
                <td>{{ user.address.city }}</td>
                <td>
                  <i class="fa-solid fa-pencil cursor"></i>
                  <i class="fa-solid fa-trash ml-3 cursor" @click="handleDelete(user.id)"></i>
                </td>
            </tr>

            <tr v-if="users.length === 0">
              <td colspan="6" class="text-danger" ><h4>No users found!</h4></td>
            </tr>
        </tbody>
    </table>
  </div>
</template>

<script lang="ts">
import { Component, Emit, Prop, Vue } from 'vue-property-decorator';
import axios from 'axios';
import { user } from '@/user';

@Component
export default class UserTable extends Vue {
  @Prop({}) users!: user

  handleDelete(userId: number) {
    this.$emit('delete', this.users.id = userId)
  }
  
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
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

.cursor{
  cursor: pointer;
}
</style>
