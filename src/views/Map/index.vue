<template>
  <div class="map-page">
    <header class="map-header">
      <h1>美食地图</h1>
      <router-link to="/" class="back-link">返回首页</router-link>
    </header>
    <MapContainer />
  </div>
</template>

<script setup lang="ts">
import MapContainer from './MapContainer.vue'
</script>

<style scoped>
.map-page {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.map-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #f5f5f5;
  border-bottom: 1px solid #e0e0e0;
}

.map-header h1 {
  margin: 0;
  color: #333;
}

.back-link {
  padding: 0.5rem 1rem;
  background-color: #42b983;
  color: white;
  text-decoration: none;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.back-link:hover {
  background-color: #35a372;
}
</style>
