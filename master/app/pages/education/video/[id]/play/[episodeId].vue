<template>
  <div>
    <div class="bg-gray-100 py-2.5 text-sm">
      <div class="mx-auto px-4" style="width:1200px;">
        <span class="text-blue-500">
          <UIcon name="i-heroicons-map-pin-20-solid" class="w-4 h-4 inline-block align-middle" />
        </span>
        <span class="text-gray-500 align-middle">当前所在位置:</span>
        <NuxtLink to="/" class="text-gray-600 hover:text-orange-500 align-middle">首页</NuxtLink>
        <span class="text-gray-400 mx-1 align-middle">&gt;</span>
        <NuxtLink to="/education" class="text-gray-600 hover:text-orange-500 align-middle">双创教育</NuxtLink>
        <span class="text-gray-400 mx-1 align-middle">&gt;</span>
        <NuxtLink :to="`/education/video/${videoId}`" class="text-gray-600 hover:text-orange-500 align-middle">{{ videoTitle }}</NuxtLink>
        <span class="text-gray-400 mx-1 align-middle">&gt;</span>
        <span class="text-gray-500 align-middle">{{ episode.title }}</span>
      </div>
    </div>

    <div class="mx-auto px-4 pt-5 pb-8" style="width:1200px;">
      <div class="bg-black rounded-lg overflow-hidden aspect-video flex items-center justify-center">
        <div class="text-center text-white">
          <UIcon name="i-heroicons-play-circle-20-solid" class="w-20 h-20 mx-auto text-white/70 hover:text-white cursor-pointer transition-colors" />
          <p class="text-sm text-gray-400 mt-3">视频播放区域 - {{ episode.title }}</p>
          <p class="text-xs text-gray-500 mt-1">时长：{{ episode.duration }}</p>
        </div>
      </div>

      <div class="flex justify-between items-start mt-4">
        <div>
          <h3 class="text-lg font-bold">{{ episode.title }}</h3>
          <p class="text-xs text-gray-500 mt-1">
            <img :src="avatar" class="w-5 h-5 rounded-full inline-block align-middle" />
            <span class="align-middle ml-1">{{ author }} | {{ date }} | 大小：{{ size }} | 下载次数：{{ downloads }}</span>
          </p>
        </div>
        <div class="flex gap-3">
          <UButton color="warning" variant="solid">购买课程</UButton>
          <UButton color="primary" variant="outline" icon="i-heroicons-heart-20-solid">收藏</UButton>
        </div>
      </div>

      <div class="flex gap-5 mt-6">
        <div class="flex-1 min-w-0">
          <h4 class="text-base font-bold pb-2 border-b border-gray-200">课程目录</h4>
          <ul class="mt-3 space-y-2">
            <li v-for="(ep, idx) in episodes" :key="idx">
              <NuxtLink
                :to="`/education/video/${videoId}/play/${idx + 1}`"
                class="flex justify-between items-center px-4 py-3 rounded transition-colors border"
                :class="episodeIndex === idx + 1 ? 'bg-orange-50 border-orange-300 text-orange-600' : 'bg-gray-50 border-gray-100 hover:bg-orange-50 hover:border-orange-200'"
              >
                <div class="flex items-center gap-3 min-w-0">
                  <UIcon name="i-heroicons-play-circle-20-solid" class="w-5 h-5 flex-shrink-0" :class="episodeIndex === idx + 1 ? 'text-orange-500' : 'text-gray-400'" />
                  <span class="text-sm truncate">{{ ep.title }}</span>
                </div>
                <span class="text-xs text-gray-500 flex-shrink-0 ml-2">{{ ep.duration }}</span>
              </NuxtLink>
            </li>
          </ul>
        </div>

        <div class="w-[230px] flex-shrink-0">
          <h4 class="text-base font-bold pb-3 border-b border-gray-200">讲师介绍</h4>
          <div class="text-center pt-4">
            <img :src="teacher.avatar" width="90" height="90" class="rounded-full mx-auto" />
            <p class="text-base pt-2 font-medium">{{ teacher.name }}</p>
          </div>
          <p class="text-xs text-gray-500 leading-6 mt-3 break-words">{{ teacher.bio }}</p>

          <div class="bg-gray-100 p-3 mt-4 rounded">
            <p class="text-blue-500 text-xs font-medium">{{ teacher.students }}人学习过</p>
            <ul class="flex flex-wrap justify-center gap-3 mt-3">
              <li v-for="(student, idx) in teacher.studentsList.slice(0, 4)" :key="idx" class="text-center">
                <a href="#" class="block">
                  <img :src="student.avatar" class="w-9 h-9 rounded-full mx-auto" />
                  <p class="text-xs text-gray-500 pt-1 truncate w-12">{{ student.name }}</p>
                </a>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const videoId = computed(() => route.params.id)
const episodeIndex = computed(() => Number(route.params.episodeId))

const videoTitle = '战略地图在多个行业的应用（10集）'
const avatar = '/images/18shuangc_13.png'
const author = '王美丽'
const date = '2018/11/20 12:00:12'
const size = '12.5MB'
const downloads = '500'

const episodes = Array(10).fill(null).map((_, i) => ({
  title: i === 0 ? '精彩片段 免费试看' : `第${i + 1}讲 战略地图应用实战`,
  duration: '00:04:50'
}))

const episode = computed(() => {
  const idx = episodeIndex.value - 1
  return episodes[idx] || episodes[0]
})

const teacher = {
  avatar: '/images/19shi_11.png',
  name: '包绿菲',
  bio: '企业战略专家，战略地图应用实战专家。毕业于美国波士顿Simmons大学，获工商管理硕士(MBA)学位，英国高德拉特机构TOC认证顾问，拥有扎实的国内外企业管理理论和经验，为多家企业主持和担任战略领域项目的咨询。近几年她致力于协助客户建立完善的战略执行，绩效管理系统与供应链管理体',
  students: '1020',
  studentsList: Array(8).fill(null).map(() => ({
    avatar: '/images/19shi_15.png',
    name: '刘宁宁'
  }))
}
</script>
