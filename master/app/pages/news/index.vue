<template>
  <div>
    <UCarousel
      v-slot="{ item }"
      :items="banners"
      dots
      :ui="{
        item: 'basis-full',
        container: 'rounded-none',
        dots: 'bottom-1 [&>button]:w-2 [&>button]:h-2 [&>button]:bg-white/60 [&>button[data-active=true]]:bg-orange-500'
      }"
    >
      <img :src="item" class="w-full" />
    </UCarousel>

    <div class="mx-auto px-4 pt-5 pb-8" style="width:1200px;">
      <div class="flex gap-5">
        <div class="w-[135px] flex-shrink-0">
          <div class="bg-white shadow-sm">
            <ul class="text-center">
              <li v-for="cat in categories" :key="cat.key" class="border-b border-gray-100 last:border-0">
                <NuxtLink
                  :to="cat.to"
                  class="block py-2.5 text-sm transition-colors"
                  :class="activeCategory === cat.key ? 'bg-orange-500 text-white' : 'text-gray-700 hover:text-orange-500'"
                >
                  {{ cat.label }}
                </NuxtLink>
              </li>
            </ul>
          </div>
        </div>

        <div class="flex-1 min-w-0">
          <div v-for="(item, index) in newsList" :key="index" class="flex gap-4 pb-5 pt-2 border-b border-gray-200 last:border-0">
            <div class="flex-shrink-0">
              <a href="#">
                <img :src="item.img" width="67" height="67" class="rounded object-cover" />
              </a>
            </div>
            <div class="flex-1 min-w-0">
              <h4 class="text-base pt-1 truncate">
                <a href="#" class="text-gray-800 hover:text-orange-500">{{ item.title }}</a>
              </h4>
              <div class="text-gray-500 text-xs pt-3">
                {{ item.date }}
                <span class="px-4">阅读量：{{ item.views }}</span>
                <span class="inline-block bg-gray-100 text-gray-600 px-2 py-0.5 rounded text-xs">{{ item.tag }}</span>
              </div>
            </div>
          </div>

          <div class="flex justify-center pt-6">
            <UPagination
              v-model="page"
              :total="totalItems"
              :page-size="pageSize"
              :ui="{
                wrapper: 'flex items-center gap-1',
                base: 'min-w-[36px] h-9 text-sm rounded-none',
                active: 'bg-orange-500 text-white border-orange-500 hover:bg-orange-600',
                inactive: 'text-gray-600 bg-white border border-gray-300 hover:bg-gray-50',
                disabled: 'opacity-50 cursor-not-allowed'
              }"
            />
          </div>
        </div>

        <div class="w-[250px] flex-shrink-0">
          <UInput placeholder="请输入搜索内容" size="lg" class="w-full">
            <template #trailing>
              <UButton icon="i-heroicons-magnifying-glass-20-solid" color="neutral" variant="ghost" size="sm" />
            </template>
          </UInput>

          <div class="mt-4">
            <a href="#"><img src="/images/2_05.png" class="w-full" /></a>
          </div>

          <ul class="mt-2.5">
            <li v-for="(hot, idx) in hotNews" :key="idx" class="border-b border-dashed border-gray-300 py-2 text-sm last:border-0">
              <a href="#" class="text-gray-600 hover:text-orange-500">{{ hot.title }}</a>
            </li>
          </ul>

          <div class="mt-4">
            <a href="#"><img src="/images/2_18.png" class="w-full" /></a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  layout: 'default'
})

const page = ref(1)
const pageSize = 10
const totalItems = 100
const activeCategory = ref('all')

const banners = [
  '/images/2_02.jpg',
  '/images/2_02.jpg',
  '/images/2_02.jpg'
]

const categories = [
  { key: 'all', label: '推荐', to: '#' },
  { key: 'news', label: '资讯', to: '#' },
  { key: 'latest', label: '最新文章', to: '#' },
  { key: 'blockchain', label: '区块链', to: '#' },
  { key: 'ai', label: '人工智能', to: '#' },
  { key: 'cloud', label: '云计算/大数据', to: '#' },
  { key: 'frontend', label: '前端开发', to: '#' },
  { key: 'backend', label: '后端开发', to: '#' },
  { key: 'mobile', label: '移动互联', to: '#' },
  { key: 'tools', label: '工具资源', to: '#' },
  { key: 'career', label: '职场生活', to: '#' },
  { key: 'humor', label: '幽默段子', to: '#' },
  { key: 'other', label: '其他', to: '#' }
]

const newsItem = {
  img: '/images/2_09.png',
  title: '为何很多博士生会劝大学生别考研究生？女教授无意间透露背后实情',
  date: '2018/11/15',
  views: '123456',
  tag: '职场生活'
}

const newsList = Array(10).fill(null).map(() => ({ ...newsItem }))

const hotNews = [
  { title: '校媒人之星——2017-2018年度评选专题' },
  { title: '校媒人之星——2017-2018年度评选专题' },
  { title: '校媒人之星——2017-2018年度评选专题' },
  { title: '校媒人之星——2017-2018年度评选专题' }
]
</script>
