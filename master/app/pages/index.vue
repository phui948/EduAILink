<template>
  <div>
    <div class="mx-auto px-4 pt-4" style="width:1200px;">
      <div class="relative">
        <UCarousel ref="bannerCarousel" v-slot="{ item }" :items="banners" dots arrows
          :prev="{ color: 'neutral', variant: 'ghost', class: 'hidden' }"
          :next="{ color: 'neutral', variant: 'ghost', class: 'hidden' }"
          :ui="{ item: 'basis-full', container: 'rounded-none', dots: 'bottom-2' }">
          <img :src="item" class="w-full" />
        </UCarousel>

        <div class="absolute top-10 right-8 z-10 bg-white/90 p-4 w-56 shadow-sm">
          <h4 class="text-base mb-2 font-normal">热门新闻</h4>
          <div class="h-[234px] overflow-hidden">
            <UMarquee :pause-on-hover="true" :repeat="3" orientation="vertical"
              :ui="{ content: 'h-full flex-col w-full' }" class="h-full">
              <div v-for="(item, index) in hotNewsList" :key="index"
                class="py-2 border-b border-dashed border-gray-300 last:border-0 text-xs">
                <a href="#" class="text-gray-600 hover:text-orange-500 leading-6">
                  <span class="text-orange-500">{{ item.tag }}</span>{{ item.text }}
                </a>
              </div>
            </UMarquee>
          </div>
        </div>
      </div>

      <div class="mt-4">
        <ul class="flex gap-4">
          <li v-for="(item, index) in bannerLinks" :key="index" class="w-[288px] h-[165px] overflow-hidden">
            <a href="#"><img :src="item"
                class="w-full h-full object-cover hover:scale-110 transition-transform duration-300" /></a>
          </li>
        </ul>
      </div>
    </div>

    <div class="bg-gray-100 mt-8 py-12">
      <div class="mx-auto px-4" style="width:1200px;">
        <h2 class="text-2xl text-center text-gray-500">
          <span class="pr-5">—</span> 双 · 创 · 项 · 目 <span class="pl-5">—</span>
        </h2>
        <div class="flex gap-6 pt-8">
          <div v-for="(item, index) in featuredProjects" :key="index" class="flex-1"
            :class="index === 1 ? 'bg-[#f39800]' : 'bg-[#093389]'">
            <div class="p-6 text-white">
              <div class="flex justify-between items-start">
                <div>
                  <span class="text-sm opacity-80">推荐</span>
                  <b class="text-lg ml-1">{{ item.title }}</b>
                </div>
                <a href="#" class="text-white text-sm pt-2 hover:underline">查看详情</a>
              </div>
              <p class="text-sm opacity-90 mt-2 leading-relaxed">{{ item.desc }}</p>
            </div>
          </div>
        </div>
        <ul class="flex gap-4 pt-4 -mx-2">
          <li v-for="(item, index) in projectItems" :key="index" class="w-1/5 px-2">
            <a href="#"
              class="block bg-white rounded-lg shadow-sm overflow-hidden group hover:bg-orange-500 transition-colors">
              <div class="overflow-hidden">
                <img :src="item.img"
                  class="w-full h-32 object-cover rounded-t-lg group-hover:scale-110 transition-transform duration-300" />
              </div>
              <div class="p-3">
                <h4 class="text-sm font-bold truncate group-hover:text-white">{{ item.title }}</h4>
                <p class="text-xs text-gray-500 mt-1 line-clamp-2 group-hover:text-white/80">{{ item.desc }}</p>
              </div>
            </a>
          </li>
        </ul>
      </div>
    </div>

    <div class="py-12">
      <div class="mx-auto px-4" style="width:1200px;">
        <h2 class="text-2xl text-center text-gray-500">
          <span class="pr-5">—</span> 双 · 创 · 导 · 师 <span class="pl-5">—</span>
        </h2>
        <div class="flex gap-6 pt-8">
          <div class="w-1/5">
            <div class="bg-white shadow-sm text-center">
              <img src="/images/home_57.png" class="w-full" />
              <div class="text-lg pt-2">胡敏</div>
              <p class="text-xs text-gray-500 mt-1">新航道董事长兼CEO<br />著名英语教育专家与教学专家</p>
              <div class="text-xs text-gray-500 leading-5 p-3 bg-gray-50 mt-2">
                此处为说明文字此处为说明文字此处为说明文字此处为说明文字此处为说明文字此处为说明文字此处为说明文字此处为说明文字为说明文字此处为说明文字此处为说明文字此处为说明</div>
            </div>
          </div>
          <div class="flex-1">
            <div class="flex flex-wrap -mx-2">
              <div v-for="(item, index) in teacherItems" :key="index" class="w-1/4 px-2 pb-5">
                <a href="#"
                  class="block bg-white rounded-lg shadow-sm overflow-hidden group hover:bg-orange-500 transition-colors">
                  <div class="overflow-hidden">
                    <img :src="item.img"
                      class="w-full h-32 object-cover rounded-t-lg group-hover:scale-110 transition-transform duration-300" />
                  </div>
                  <div class="p-3">
                    <div class="text-base group-hover:text-white">{{ item.name }}</div>
                    <p class="text-xs text-gray-500 mt-1 line-clamp-2 group-hover:text-white/80">{{ item.desc }}</p>
                  </div>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="bg-gray-100 py-12">
      <div class="mx-auto px-4" style="width:1200px;">
        <h2 class="text-2xl text-center text-gray-500 pb-8">
          <span class="pr-5">—</span> 双 · 创 · 教 · 育 <span class="pl-5">—</span>
        </h2>
        <UTabs v-model="educationTabIndex" :items="educationTabItems" class="w-full mb-6" :content="false" />
        <UCarousel ref="educationCarousel" v-slot="{ item: card }" :items="educationTabPages[educationTabIndex]" dots
          :ui="{ item: 'basis-1/5', dots: 'gap-2' }">
          <a href="#"
            class="block bg-white rounded-lg shadow-sm overflow-hidden group hover:bg-orange-500 transition-colors mx-1">
            <div class="overflow-hidden">
              <img :src="card.img"
                class="w-full h-32 object-cover rounded-t-lg group-hover:scale-110 transition-transform duration-300" />
            </div>
            <div class="p-3">
              <div class="text-base group-hover:text-white">{{ card.title }}</div>
              <p class="text-xs text-gray-500 mt-1 line-clamp-2 group-hover:text-white/80">{{ card.desc }}</p>
              <div class="flex justify-between items-center mt-2">
                <span class="text-sm font-bold group-hover:text-white">{{ card.price }}</span>
                <span class="text-xs text-gray-500 group-hover:text-white/80">在线点击{{ card.clicks }}</span>
              </div>
            </div>
          </a>
        </UCarousel>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const bannerCarousel = ref()
const educationTabIndex = ref(0)

const banners = [
  '/images/banner.png',
  '/images/banner.png',
  '/images/banner.png'
]

const hotNewsList = [
  { tag: '【报道】', text: '大学生就业形势日益严峻,应届生的出路在哪里?' },
  { tag: '【报道】', text: '漳州市人社局副局长杨火旺走进闽南师范大学解读大学生就业创业政策' },
  { tag: '【报道】', text: '青年红色筑梦之旅大学生创业就业能力支持公益计划暨"Youth Can" 项目在京启动' },
  { tag: '【报道】', text: '大学生就业形势日益严峻,应届生的出路在哪里?' },
  { tag: '【报道】', text: '漳州市人社局副局长杨火旺走进闽南师范大学解读大学生就业创业政策' },
  { tag: '【报道】', text: '青年红色筑梦之旅大学生创业就业能力支持公益计划暨"Youth Can" 项目在京启动' },
  { tag: '【报道】', text: '大学生就业形势日益严峻,应届生的出路在哪里?' },
  { tag: '【报道】', text: '漳州市人社局副局长杨火旺走进闽南师范大学解读大学生就业创业政策' },
  { tag: '【报道】', text: '青年红色筑梦之旅大学生创业就业能力支持公益计划暨"Youth Can" 项目在京启动' }
]

const bannerLinks = [
  '/images/home_25.png',
  '/images/home_27.png',
  '/images/home_29.png',
  '/images/home_31.png'
]

const featuredProjects = [
  {
    title: '大学生就业创业网',
    desc: '大学生就业创业网是在河南省教育厅的支持下，由河南省大学生就业创业综合服务基地与河南智达教育科技有限公司联合推出的一站式综合人才服务网站，旨在为河南大学生就业创业、职业发展提供全面帮助与支持。'
  },
  {
    title: '首欣教育科技',
    desc: '大学生就业创业网是在河南省教育厅的支持下，由河南省大学生就业创业综合服务基地与河南智达教育科技有限公司联合推出的一站式综合人才服务网站，旨在为河南大学生就业创业、职业发展提供全面帮助与支持。'
  }
]

const projectItems = [
  { img: '/images/home_36.png', title: '藏药成药功能说明软件研发', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_38.png', title: '藏药成药功能说明软件研发', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_40.png', title: '藏药成药功能说明软件研发', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_42.png', title: '藏药成药功能说明软件研发', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_44.png', title: '藏药成药功能说明软件研发', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' }
]

const teacherItems = [
  { img: '/images/home_50.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_51.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_52.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_54.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_63.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_64.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_65.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_66.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' }
]

const cardItem = { img: '/images/home_72.png', title: 'Python全栈开发工程师', desc: '推送健康常识，提高人群生活质量提', price: '￥7980.00', clicks: '12' }

const educationTabItems = [
  { label: '课程' },
  { label: '视频' },
  { label: '文档' }
]

const educationTabPages = [
  Array(15).fill(null).map(() => ({ ...cardItem })),
  Array(15).fill(null).map(() => ({ ...cardItem })),
  Array(15).fill(null).map(() => ({ ...cardItem }))
]

let bannerTimer: ReturnType<typeof setInterval> | null = null

onMounted(() => {
  bannerTimer = setInterval(() => {
    bannerCarousel.value?.api?.scrollNext()
  }, 3000)
})

onUnmounted(() => {
  if (bannerTimer) clearInterval(bannerTimer)
})
</script>
