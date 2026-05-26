<template>
  <div>
    <div class="mx-auto px-4 pt-5" style="width:1200px;">
      <div class="flex gap-4">
        <div class="w-[200px] flex-shrink-0">
          <div class="bg-white border border-gray-200 rounded">
            <h4 class="text-sm font-bold px-4 py-3 border-b border-gray-200">资源类型</h4>
            <ul>
              <li>
                <a href="javascript:;" class="flex justify-between items-center px-4 py-2.5 text-sm text-gray-700 hover:text-orange-500 border-b border-gray-50" @click="toggleSubmenu('type')">
                  <span>全部</span>
                  <UIcon name="i-heroicons-chevron-down-20-solid" class="w-4 h-4 transition-transform" :class="openMenus.type ? 'rotate-180' : ''" />
                </a>
                <ul v-if="openMenus.type" class="bg-gray-50">
                  <li v-for="t in resourceTypes" :key="t.key">
                    <a href="javascript:;" class="block px-6 py-2 text-sm text-gray-600 hover:text-orange-500" :class="activeType === t.key ? 'text-orange-500' : ''" @click="activeType = t.key">{{ t.label }}</a>
                  </li>
                </ul>
              </li>
            </ul>
          </div>

          <div class="bg-white border border-gray-200 rounded mt-3">
            <h4 class="text-sm font-bold px-4 py-3 border-b border-gray-200">资源分类</h4>
            <ul>
              <li v-for="(cat, idx) in resourceCategories" :key="idx">
                <a href="javascript:;" class="flex justify-between items-center px-4 py-2.5 text-sm text-gray-700 hover:text-orange-500 border-b border-gray-50" @click="toggleSubmenu('cat_' + idx)">
                  <span>{{ cat.label }}</span>
                  <UIcon v-if="cat.children" name="i-heroicons-chevron-down-20-solid" class="w-4 h-4 transition-transform" :class="openMenus['cat_' + idx] ? 'rotate-180' : ''" />
                </a>
                <ul v-if="cat.children && openMenus['cat_' + idx]" class="bg-gray-50">
                  <li v-for="child in cat.children" :key="child">
                    <a href="javascript:;" class="block px-6 py-2 text-sm text-gray-600 hover:text-orange-500">{{ child }}</a>
                  </li>
                </ul>
              </li>
            </ul>
          </div>
        </div>

        <div class="flex-1 min-w-0">
          <div class="bg-gray-100 px-4 py-3">
            <div class="flex items-center gap-4">
              <div class="flex-1 max-w-md">
                <UInput v-model="searchQuery" placeholder="AI 搜索资源..." size="lg">
                  <template #trailing>
                    <UButton icon="i-heroicons-sparkles-20-solid" color="primary" variant="ghost" size="sm" />
                  </template>
                </UInput>
              </div>
              <div class="text-sm text-gray-500">热门关键词：毕业 工作 创业 会计 就业</div>
            </div>
          </div>

          <div class="flex items-center justify-between bg-gray-100 px-4 py-3 mt-1">
            <div class="flex items-center gap-4">
              <span class="text-sm text-gray-700 font-medium">综合排序</span>
            </div>
            <div class="flex items-center gap-1 text-sm">
              <a href="#" class="text-gray-400 hover:text-gray-600"><UIcon name="i-heroicons-chevron-left-20-solid" class="w-5 h-5" /></a>
              <span class="text-orange-500 font-medium">1</span>
              <span class="text-gray-400">/</span>
              <a href="#" class="text-gray-500 hover:text-orange-500">100</a>
              <a href="#" class="text-gray-400 hover:text-gray-600"><UIcon name="i-heroicons-chevron-right-20-solid" class="w-5 h-5" /></a>
            </div>
          </div>

          <div class="pt-3">
            <div v-for="(item, idx) in resourceList" :key="idx" class="flex gap-4 pb-4 mb-4 border-b border-gray-200 last:border-0">
              <div class="flex-shrink-0 w-[200px]">
                <NuxtLink :to="item.type === 'document' ? `/education/document/${item.id}` : `/education/video/${item.id}`">
                  <img :src="item.img" class="w-full h-[137px] object-cover rounded" />
                </NuxtLink>
              </div>
              <div class="flex-1 min-w-0 pl-2">
                <div class="flex justify-between items-start">
                  <div class="text-lg font-bold truncate flex-1">
                    <NuxtLink :to="item.type === 'document' ? `/education/document/${item.id}` : `/education/video/${item.id}`" class="text-gray-800 hover:text-orange-500">
                      {{ item.title }}
                    </NuxtLink>
                  </div>
                  <span class="text-orange-500 font-medium flex-shrink-0 ml-2">{{ item.rating }}分</span>
                </div>
                <div class="text-xs text-gray-500 pt-2.5 pb-1.5">{{ item.author }} | {{ item.date }}</div>
                <p class="text-xs text-gray-500 leading-6 line-clamp-2">{{ item.desc }}</p>
                <div class="text-xs text-gray-500 pt-2">
                  <span class="pr-5">
                    <UIcon name="i-heroicons-arrow-down-tray-20-solid" class="w-4 h-4 inline-block align-middle text-gray-400" />
                    <span class="align-middle">下载次数：{{ item.downloads }}次</span>
                  </span>
                  <span class="pr-5">
                    <img src="/images/10shuangj_20.png" class="inline-block align-middle w-4 h-4" />
                    <span class="align-middle">资源大小：{{ item.size }}</span>
                  </span>
                  <span>
                    <img src="/images/10shuangj_22.png" class="inline-block align-middle w-4 h-4" />
                    <span class="align-middle">所需积分：{{ item.points }}积分</span>
                  </span>
                </div>
              </div>
            </div>
          </div>

          <div class="flex justify-center py-6">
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
          <NuxtLink to="#" class="flex items-center justify-center bg-orange-500 text-white rounded py-3 mb-4">
            <img src="/images/10shuangj_03.png" class="w-5 h-5" />
            <b class="text-lg ml-2">上传资源</b>
          </NuxtLink>

          <div class="bg-gray-100 p-4 rounded text-center">
            <p class="text-sm text-gray-500 leading-6">
              分享优质资源<br />即可获得相应积分<br /><NuxtLink to="#" class="text-orange-500 font-medium">了解详情</NuxtLink>
            </p>
          </div>

          <div class="mt-4">
            <div class="flex justify-between items-center border-b border-gray-200 pb-2 mb-3">
              <b class="text-sm">最新资源</b>
              <NuxtLink to="#" class="text-xs text-gray-500 hover:text-orange-500">更多&gt;</NuxtLink>
            </div>
            <div v-for="(latest, idx) in latestResources" :key="idx" class="mb-4">
              <NuxtLink to="#">
                <img :src="latest.img" class="w-full h-24 object-cover rounded" />
                <div class="text-sm pt-2 leading-5 line-clamp-2">{{ latest.title }}</div>
                <p class="text-xs text-gray-500 pt-1">{{ latest.author }} | {{ latest.date }}</p>
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const page = ref(1)
const pageSize = 7
const totalItems = 70
const searchQuery = ref('')
const activeType = ref('all')

const openMenus = ref<Record<string, boolean>>({
  type: false,
  cat_0: false,
  cat_1: false,
  cat_2: false,
  cat_3: false,
  cat_4: false
})

function toggleSubmenu(key: string) {
  openMenus.value[key] = !openMenus.value[key]
}

const resourceTypes = [
  { key: 'all', label: '全部' },
  { key: 'document', label: '文档' },
  { key: 'video', label: '视频' }
]

const resourceCategories = [
  {
    label: '双创课程',
    children: ['基础课程', '进阶课程', 'MOOC课程']
  },
  {
    label: '公司运营',
    children: ['注册', '管理', '股权', '融资']
  },
  { label: '学科竞赛' },
  { label: '双创文件' },
  { label: '双创教育' }
]

const resourceTemplate = {
  id: 1,
  img: '/images/6shuang_09.png',
  title: 'css布局 - 常规上中下分左右布局的一百种实现方法',
  author: '李德林',
  date: '2018/11/17 19:45:00',
  rating: '4.5',
  desc: '企业简介 公司成立十多年，团队稳定，技术优势突出，是一家专业的顶级行业及云服务解决方案供应商。客户都是大B企业',
  downloads: '1288',
  size: '20MB',
  points: '50',
  type: 'document' as const
}

const resourceList = Array(7).fill(null).map((_, i) => ({
  ...resourceTemplate,
  id: i + 1,
  title: i % 2 === 0 ? 'css布局 - 常规上中下分左右布局的一百种实现方法' : 'Python全栈开发从入门到精通实战课程',
  type: (i % 2 === 0 ? 'document' : 'video') as 'document' | 'video',
  img: i % 2 === 0 ? '/images/6shuang_09.png' : '/images/19shi_03.png'
}))

const latestResources = Array(3).fill(null).map(() => ({
  img: '/images/18shuangc_06.png',
  title: 'iOS开发UI篇--一个可扩展性极强的树形控件',
  author: '刘美丽',
  date: '2018/11/17 12:00:00'
}))
</script>
