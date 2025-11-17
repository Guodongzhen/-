<template>
  <div class="page">
    <div class="toolbar">
      <router-link to="/" class="back">← 返回首页</router-link>
    </div>
    <HeroBanner
      image="/HomePage/机构.jpg"
      title="数字记忆 · 机构库"
      :height="320"
      description="机构库收录与计算机与网络安全学院相关的组织和机构资料，包括院系、研究中心、实验室等信息。"
    />

    <div class="searchbar">
      <input v-model="query" class="search-input" placeholder="搜索机构、类别…" />
    </div>

    <div class="grid">
      <LibraryCard v-for="item in filteredOrgs" :key="item.id"
                   :title="item.name" :subtitle="item.category"
                   :image="item.photo" :count="item.readCount"
                   :to="`/organizations/${item.id}`" />
    </div>
  </div>
</template>

<script setup>
import LibraryCard from '../components/LibraryCard.vue'
import HeroBanner from '../components/HeroBanner.vue'
import { organizations } from '../data/organizations'
import { ref, computed } from 'vue'

const query = ref('')
const filteredOrgs = computed(() => {
  const q = query.value.trim().toLowerCase()
  if (!q) return organizations
  return organizations.filter(o => [o.name, o.category, o.desc].filter(Boolean)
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