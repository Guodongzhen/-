<template>
  <div class="page">
    <div class="toolbar">
      <router-link to="/" class="back">← 返回首页</router-link>
    </div>
    <HeroBanner
      image="/HomePage/人物库.png"
      title="数字记忆 · 人物库"
      :height="320"
      description="人物库收录与计算机与网络安全学院相关的教职工和校友，例如老师，知名校友等。"
    />

    <div class="searchbar">
      <input v-model="query" class="search-input" 
             placeholder="搜索人物姓名、职位、研究方向…" 
             @input="handleSearch" />
      <button v-if="query" @click="clearSearch" class="clear-btn">×</button>
    </div>

    <div class="filter-options" v-if="hasData">
      <label class="filter-label">排序方式:</label>
      <select v-model="sortBy" class="sort-select">
        <option value="name">按姓名</option>
        <option value="readCount">按阅读量</option>
      </select>
      
      <label class="filter-label">显示:</label>
      <select v-model="categoryFilter" class="category-select">
        <option value="">全部</option>
        <option v-for="category in uniqueCategories" :key="category" :value="category">
          {{ category }}
        </option>
      </select>
    </div>

    <div v-if="loading" class="loading">加载中...</div>
    
    <div v-else-if="!hasData" class="empty-state">
      <p>暂无数据</p>
    </div>
    
    <div v-else class="grid">
      <LibraryCard v-for="item in filteredAndSortedPeople" :key="item.id"
                   :title="item.name" :subtitle="item.category"
                   :image="item.photo" :count="item.readCount"
                   :to="`/people/${item.id}`" />
    </div>
  </div>
</template>

<script setup>
import LibraryCard from '../components/LibraryCard.vue'
import HeroBanner from '../components/HeroBanner.vue'
import { people, loadPeopleData, preloadImages } from '../data/people'
import { ref, computed, onMounted, nextTick } from 'vue'

const query = ref('')
const sortBy = ref('name')
const categoryFilter = ref('')
const loading = ref(false)
// 创建响应式数据，初始使用默认数据
const peopleData = ref(people)

// 异步加载JSON数据
onMounted(async () => {
  try {
    loading.value = true
    // 加载JSON文件中的数据
    const loadedPeople = await loadPeopleData();
    // 更新数据
    peopleData.value = loadedPeople;
    console.log('成功加载导师信息数据，共', loadedPeople.length, '条记录');
    
    // 使用nextTick确保DOM更新后再预加载图片
    nextTick(() => {
      preloadImages(loadedPeople);
      console.log('已预加载图片');
    });
  } catch (error) {
    console.error('加载数据失败:', error);
    // 这里可以添加用户友好的错误提示
  } finally {
    loading.value = false
  }
})

// 计算属性：是否有数据
const hasData = computed(() => peopleData.value && peopleData.value.length > 0)

// 计算属性：唯一的职位类别列表
const uniqueCategories = computed(() => {
  if (!peopleData.value) return []
  const categories = new Set(
    peopleData.value.map(p => p.category).filter(Boolean)
  )
  return Array.from(categories).sort()
})

// 搜索处理函数
const handleSearch = () => {
  // 可以添加搜索防抖逻辑
}

// 清空搜索
const clearSearch = () => {
  query.value = ''
}

// 计算属性：过滤和排序后的人员列表
const filteredAndSortedPeople = computed(() => {
  // 先过滤
  let result = peopleData.value
  
  // 类别过滤
  if (categoryFilter.value) {
    result = result.filter(p => p.category === categoryFilter.value)
  }
  
  // 关键词搜索
  const q = query.value.trim().toLowerCase()
  if (q) {
    result = result.filter(person => {
      // 搜索多个字段，提高搜索准确性
      const searchFields = [
        person.name,
        person.category,
        person.bio,
        // 可以根据需要添加更多搜索字段
      ].filter(Boolean).map(v => String(v).toLowerCase())
      
      return searchFields.some(field => field.includes(q))
    })
  }
  
  // 排序
  if (sortBy.value === 'name') {
    result = [...result].sort((a, b) => a.name.localeCompare(b.name))
  } else if (sortBy.value === 'readCount') {
    result = [...result].sort((a, b) => (b.readCount || 0) - (a.readCount || 0))
  }
  
  return result
})
</script>

<style scoped>
.page{ min-height:100vh; background:linear-gradient(#2c2f30,#1e2122); padding:20px; box-sizing:border-box; color:#fff; }
.toolbar{ display:flex; align-items:center; gap:20px; }
.back{ color:#cfe9ff; text-decoration:none; font-size:14px; }
.title{ margin:0; font-size:22px; }
.desc{ margin:12px 0 20px; color:#cbd3d6; }
.searchbar{ display:flex; justify-content:flex-end; align-items:center; margin:10px 0 16px; position:relative; }
.search-input{ width:260px; max-width:50vw; padding:8px 12px; padding-right:32px; border-radius:8px; border:1px solid rgba(255,255,255,0.25); background:rgba(0,0,0,0.35); color:#fff; outline:none; }
.search-input:focus{ border-color:#4a9eff; }
.search-input::placeholder{ color:#cbd3d6; }
.clear-btn{ position:absolute; right:8px; background:none; border:none; color:#cbd3d6; font-size:18px; cursor:pointer; padding:4px 8px; }
.clear-btn:hover{ color:#fff; }

.filter-options{ display:flex; gap:16px; align-items:center; margin-bottom:16px; flex-wrap:wrap; }
.filter-label{ color:#cbd3d6; font-size:14px; }
.sort-select, .category-select{ padding:6px 12px; border-radius:6px; border:1px solid rgba(255,255,255,0.25); background:rgba(0,0,0,0.35); color:#fff; outline:none; }

.grid{ display:grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap:16px; margin-top: 8px; }

.loading, .empty-state{ text-align:center; padding:40px; color:#cbd3d6; font-size:16px; }
</style>