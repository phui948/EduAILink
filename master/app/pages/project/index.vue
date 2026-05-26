<template>
  <div>
    <div>
      <img src="/images/6shuang_02.jpg" class="w-full" />
    </div>

    <div class="mx-auto px-4" style="width:1200px;">
      <div class="flex items-center justify-between bg-gray-100 px-4 py-3 mt-4">
        <div class="flex items-center gap-4">
          <span class="text-sm text-gray-700 font-medium">综合排序</span>
        </div>
        <div class="relative w-72">
          <UInput v-model="searchQuery" placeholder="AI 搜索项目..." size="lg" class="w-full">
            <template #trailing>
              <UButton icon="i-heroicons-sparkles-20-solid" color="primary" variant="ghost" size="sm" />
            </template>
          </UInput>
        </div>
      </div>

      <div class="pt-4">
        <div v-for="(item, idx) in projectList" :key="idx"
          class="flex gap-4 pb-5 mb-3 border-b border-gray-200 last:border-0">
          <div class="flex-shrink-0">
            <NuxtLink :to="`/project/${item.id}`">
              <img :src="item.img" width="276" height="187" class="rounded object-cover" />
            </NuxtLink>
          </div>
          <div class="flex-1 min-w-0 pl-2">
            <h4 class="text-lg font-bold truncate">
              <NuxtLink :to="`/project/${item.id}`" class="text-gray-800 hover:text-orange-500">{{ item.title }}
              </NuxtLink>
            </h4>
            <p class="pt-2.5 pb-1.5 text-sm">
              <span class="pr-8">
                <img src="/images/6_10.png" class="inline-block align-middle" />
                <span class="text-gray-500 align-middle">项目类别：</span>
                <span class="align-middle">{{ item.category }}</span>
              </span>
              <span class="pr-8">
                <img src="/images/6_07.png" class="inline-block align-middle" />
                <span class="text-gray-500 align-middle">可赚经验值：</span>
                <span class="text-red-500 align-middle">{{ item.exp }}</span>
              </span>
              <span class="pr-8">
                <UIcon name="i-heroicons-eye-20-solid" class="w-4 h-4 text-gray-400 inline-block align-middle" />
                <span class="text-gray-500 align-middle">浏览量：</span>
                <span class="text-orange-500 align-middle">{{ item.views }}</span>
              </span>
            </p>
            <p class="text-gray-500 text-xs leading-6 line-clamp-3">{{ item.desc }}</p>
            <div class="flex justify-between items-center mt-2 text-xs text-gray-500">
              <div>
                <span class="pr-8">
                  <UIcon name="i-heroicons-calendar-20-solid" class="w-4 h-4 inline-block align-middle" />
                  项目有效期限：{{ item.expiry }}
                </span>
                <span>
                  <UIcon name="i-heroicons-map-pin-20-solid" class="w-4 h-4 inline-block align-middle" />
                  地点：{{ item.location }}
                </span>
              </div>
              <NuxtLink :to="`/project/${item.id}`" class="text-base text-red-500 hover:text-red-600 font-medium">
                消耗10经验值，查看详情
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>

      <div class="flex justify-center py-6">
        <UPagination v-model="page" :total="totalItems" :page-size="pageSize" :ui="{
          wrapper: 'flex items-center gap-1',
          base: 'min-w-[36px] h-9 text-sm rounded-none',
          active: 'bg-orange-500 text-white border-orange-500 hover:bg-orange-600',
          inactive: 'text-gray-600 bg-white border border-gray-300 hover:bg-gray-50',
          disabled: 'opacity-50 cursor-not-allowed'
        }" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const page = ref(1)
const pageSize = 5
const totalItems = 30
const searchQuery = ref('')

const projectTemplate = {
  id: 1,
  img: '/images/6shuang_09.png',
  title: '某信息技术区域龙头企业融资',
  category: '股权融资',
  exp: '50',
  views: '231480',
  desc: '企业简介 公司成立十多年，团队稳定，技术优势突出，是一家专业的顶级行业及云服务解决方案供应商。客户都是大B企业，在某区域内内是该领域的龙头企业。也是高新技术企业。 主要服务内容包括三大块，1）咨询服务 公司成立十多年，团队稳定，技术优势突出，是一家专业的顶级行业及云服务解决方案供应商。客户都是大B企业，在某区域内内是该领域的龙头企业。也是高新技术企业。 主要服务内容包括三大块，1）咨询服',
  expiry: '2017-11-29~2018-02-28',
  location: '上海'
}

const projectList = Array(5).fill(null).map((_, i) => ({
  ...projectTemplate,
  id: i + 1
}))
</script>
