<template>
  <div>
    <div>
      <img src="/images/4_02.jpg" class="w-full" />
    </div>

    <div class="bg-white shadow-sm py-2.5">
      <div class="mx-auto px-4" style="width:1200px;">
        <div class="flex gap-0">
          <NuxtLink
            v-for="cat in categories"
            :key="cat.key"
            :to="cat.to"
            class="px-5 py-1.5 text-sm transition-colors"
            :class="activeCategory === cat.key ? 'text-orange-500 font-bold border-b-2 border-orange-500' : 'text-gray-600 hover:text-orange-500'"
          >
            {{ cat.label }}
          </NuxtLink>
        </div>
      </div>
    </div>

    <div class="mx-auto px-4 pt-4 pb-8" style="width:1200px;">
      <div class="flex items-center justify-between bg-gray-100 px-4 py-3">
        <div class="flex items-center gap-4">
          <span class="text-sm text-gray-700 font-medium">综合排序</span>
        </div>
        <div class="relative w-64">
          <UInput
            v-model="searchQuery"
            placeholder="AI 搜索导师..."
            size="lg"
            class="w-full"
          >
            <template #trailing>
              <UButton icon="i-heroicons-sparkles-20-solid" color="primary" variant="ghost" size="sm" />
            </template>
          </UInput>
        </div>
      </div>

      <div class="flex flex-wrap -mx-3 pt-4">
        <div v-for="(item, index) in mentorList" :key="index" class="w-1/4 px-3 pb-6">
          <div class="bg-white rounded-lg shadow-sm overflow-hidden border border-gray-100">
            <NuxtLink :to="`/mentor/${item.id}`">
              <img :src="item.avatar" class="w-full" />
            </NuxtLink>
            <div class="p-4">
              <h4 class="text-base font-bold text-center">{{ item.name }}</h4>
              <div class="flex justify-center gap-2 mt-2">
                <span v-for="(tag, tIdx) in item.tags" :key="tIdx" class="inline-block bg-gray-100 text-gray-600 text-xs px-2 py-0.5 rounded">{{ tag }}</span>
              </div>
              <p class="text-xs text-gray-500 mt-2 leading-5 line-clamp-2">{{ item.desc }}</p>
              <dl class="mt-3 pt-3 border-t border-gray-100">
                <dt class="text-xs text-orange-500 font-medium">擅长领域</dt>
                <dd class="text-xs text-gray-500 mt-1 leading-5 line-clamp-2">{{ item.expertise }}</dd>
              </dl>
              <NuxtLink :to="`/mentor/${item.id}`" class="block text-center text-sm text-orange-500 hover:text-orange-600 mt-3 pt-2 border-t border-gray-100">查看更多</NuxtLink>
            </div>
          </div>
        </div>
      </div>

      <div class="flex justify-center pt-4">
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
  </div>
</template>

<script setup lang="ts">
const page = ref(1)
const pageSize = 12
const totalItems = 48
const activeCategory = ref('all')
const searchQuery = ref('')

const categories = [
  { key: 'all', label: '全部', to: '#' },
  { key: 'innovation', label: '创新导师', to: '#' },
  { key: 'entrepreneurship', label: '创业导师', to: '#' }
]

const mentorTemplate = {
  id: 1,
  avatar: '/images/4_05.png',
  name: '郭舒姝',
  tags: ['国家级优秀导师', '国家级优秀导师'],
  desc: '教学经验丰富。善于把英语和实际生活相联系，授课注重学生对新知识的熟练运用能力。为人乐观开朗，',
  expertise: '北京邮电大学硕士毕业，就职于腾讯，先后负责腾讯地图Android SDK的开发和维护，期间支持了QQ、微信、滴滴、饿了么、大众点评等客'
}

const mentorList = Array(12).fill(null).map((_, i) => ({
  ...mentorTemplate,
  id: i + 1,
  name: i === 0 ? '郭舒姝' : ['韩峰', '白冰', '胡敏', '刘德刚', '索朗查巴', '杨火旺', 'Benjamin', 'Harlan', 'Estéban', 'Kevin', 'Michael'][i % 11]
}))
</script>
