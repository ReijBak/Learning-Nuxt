<template>
  <div>
    <nuxt-link to="/">Landing</nuxt-link>
    <nuxt-link to="/dashboard">Dashboard</nuxt-link>
    <nuxt-link to="/login">Login</nuxt-link>
    <nuxt-link to="/register">Register</nuxt-link>
    <NuxtPage/>
  </div>
</template>
<script setup lang="ts">
import Dashboard from "~/pages/dashboard.vue";
</script>