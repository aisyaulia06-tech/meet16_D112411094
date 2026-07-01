<script setup>
import Navbar from './Navbar.vue'
</script>

<template>
  <div>
    <Navbar />
    <div class="container">
      <slot></slot>
    </div>
  </div>
</template>

<style>
.container {
  padding: 30px;
}
</style>