<template>
  <div class="home">
    <h1>欢迎来到主站</h1>
    <p>这是网站首页</p>
    <nav>
      <router-link to="/map">前往美食地图</router-link>
    </nav>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.home {
  padding: 2rem;
  text-align: center;
}

h1 {
  color: #42b983;
  margin-bottom: 1rem;
}

nav {
  margin-top: 2rem;
}

nav a {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  background-color: #42b983;
  color: white;
  text-decoration: none;
  border-radius: 4px;
  transition: background-color 0.3s;
}

nav a:hover {
  background-color: #35a372;
}
</style>
