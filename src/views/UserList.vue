<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const users = ref([])

const getUsers = async () => {
  const response = await axios.get(
    'https://6a3c84d4d8e212699e227107.mockapi.io/users'
  )

  users.value = response.data
}

onMounted(() => {
  getUsers()
})
</script>

<template>
  <Layout>
    <h1>Data User</h1>

    <router-link to="/add">
      Tambah User
    </router-link>

    <table>
      <thead>
        <tr>
          <th>Foto</th>
          <th>Nama</th>
          <th>Email</th>
        </tr>
      </thead>

      <tbody>
        <tr
          v-for="user in users"
          :key="user.id"
        >
          <td>
            <img
              :src="user.avatar"
              width="60"
            />
          </td>

          <td>{{ user.name }}</td>
          <td>{{ user.email }}</td>
        </tr>
      </tbody>
    </table>
  </Layout>
</template>

<style scoped>
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

th,
td {
  border: 1px solid #ddd;
  padding: 15px;
}

th {
  background: #2563eb;
  color: white;
}

img {
  border-radius: 50%;
}
</style>