<template>
  <nav class="navbar">
    <h2>User Manager App</h2>

    <div>
      <router-link to="/">Data User</router-link>
      <router-link to="/add">Tambah User</router-link>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  background: #2563eb;
  padding: 20px;
  display: flex;
  justify-content: space-between;
}

a {
  color: white;
  text-decoration: none;
  margin-left: 20px;
}

h2 {
  color: white;
}
</style>