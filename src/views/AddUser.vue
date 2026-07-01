<script setup>
import { ref } from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const router = useRouter()

const name = ref('')
const email = ref('')
const avatar = ref('')

const saveUser = async () => {
  await axios.post(
    'https://6a3c84d4d8e212699e227107.mockapi.io/users',
    {
      name: name.value,
      email: email.value,
      avatar: avatar.value
    }
  )

  alert('Data berhasil ditambahkan')
  router.push('/')
}
</script>

<template>
  <Layout>
    <h1>Tambah User</h1>

    <div class="form">
      <input
        v-model="name"
        placeholder="Nama"
      />

      <input
        v-model="email"
        placeholder="Email"
      />

      <input
        v-model="avatar"
        placeholder="Link Foto"
      />

      <button @click="saveUser">
        Simpan
      </button>
    </div>
  </Layout>
</template>

<style scoped>
.form {
  width: 400px;
}

input {
  width: 100%;
  padding: 10px;
  margin-bottom: 15px;
}

button {
  background: #2563eb;
  color: white;
  border: none;
  padding: 10px 20px;
}
</style>