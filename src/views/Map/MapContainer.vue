<template>
  <div class="map-container">
    <div class="map-placeholder">
      <p>地图容器占位</p>
      <p>在这里集成地图组件（如高德地图、百度地图等）</p>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.map-container {
  flex: 1;
  position: relative;
  background-color: #f9f9f9;
}

.map-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #999;
}

.map-placeholder p {
  margin: 0.5rem 0;
  font-size: 1.2rem;
}
</style>
