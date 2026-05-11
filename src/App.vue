<script setup lang="ts">

import Navbar from  './components/Navbar.vue'
import Footer from  './components/Footer.vue'
</script>

<template>
  <Navbar />
  <router-view />
  <Footer />
</template>

<style>
  body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
  }
</style>