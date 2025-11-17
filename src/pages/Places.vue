<template>
  <div class="page">
    <div class="toolbar">
      <router-link to="/" class="back">← 返回首页</router-link>
    </div>
    <HeroBanner
      image="/HomePage/place.jpg"
      title="数字记忆 · 地点库"
      :height="320"
      description="地点库，主要收录与重��大学相关的地理位置、建筑、地标等信息，它提供每个地点的图片、影像，以及与该地点相关联的人物、机构，以及相关事件，以帮助用户更好地了解和探索重庆大学的魅力。"
    />

    <div class="searchbar">
      <input v-model="query" class="search-input" placeholder="搜索地点、类别…" />
    </div>

    <div class="grid">
      <LibraryCard v-for="item in filteredPlaces" :key="item.id"
                   :title="item.name" :subtitle="item.category"
                   :image="item.photo" :count="item.readCount"
                   :to="`/places/${item.id}`" />
    </div>
  </div>
</template>

<script setup>
import LibraryCard from '../components/LibraryCard.vue'
import HeroBanner from '../components/HeroBanner.vue'
import { places } from '../data/places'
import { ref, computed } from 'vue'

const query = ref('')
const filteredPlaces = computed(() => {
  const q = query.value.trim().toLowerCase()
  if (!q) return places
  return places.filter(p => [p.name, p.category, p.desc].filter(Boolean)
    .some(v => String(v).toLowerCase().includes(q)))
})
</script>

<style scoped>
.page{ min-height:100vh; background:linear-gradient(#2c2f30,#1e2122); padding:20px; box-sizing:border-box; color:#fff; }
.toolbar{ display:flex; align-items:center; gap:20px; }
.back{ color:#cfe9ff; text-decoration:none; font-size:14px; }
.title{ margin:0; font-size:22px; }
.desc{ margin:12px 0 20px; color:#cbd3d6; }
.searchbar{ display:flex; justify-content:flex-end; margin:10px 0 6px; }
.search-input{ width:260px; max-width:50vw; padding:8px 12px; border-radius:8px; border:1px solid rgba(255,255,255,0.25); background:rgba(0,0,0,0.35); color:#fff; outline:none; }
.search-input::placeholder{ color:#cbd3d6; }
.grid{ display:grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap:16px; margin-top: 8px; }
</style>