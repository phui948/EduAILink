<template>
  <div>
    <div class="mx-auto px-4 pt-5" style="width:1200px;">
      <div>
        <a href="#"><img src="/images/20shuangc_03.png" class="w-full" /></a>
      </div>

      <ul class="flex gap-0 mt-5 pb-8">
        <li v-for="(cat, idx) in categories" :key="idx" class="flex-1">
          <div class="relative">
            <NuxtLink :to="`/news/${idx + 1}`">
              <img :src="cat.img" class="w-full" />
              <span class="absolute bottom-0 left-0 right-0 bg-black/50 text-white text-center py-2 text-sm">{{ cat.label }}</span>
            </NuxtLink>
          </div>
        </li>
      </ul>
    </div>

    <div class="bg-gray-100 py-8">
      <div class="mx-auto px-4" style="width:1200px;">
        <h2 class="text-xl text-center text-gray-500">
          <span class="pr-4 text-gray-400">—</span> 人 · 物 · 专 · 访 <span class="pl-4 text-gray-400">—</span>
        </h2>
        <div class="flex gap-6 pt-6">
          <div class="w-[240px] flex-shrink-0">
            <div class="bg-gradient-to-b from-orange-400 to-orange-500 rounded-lg text-white text-center py-8 px-5">
              <img src="/images/20shuangc_55.png" width="59" height="59" class="rounded-full mx-auto" />
              <h3 class="text-base font-bold pt-4">名人推荐</h3>
              <div class="w-8 h-0.5 bg-white/60 mx-auto my-3"></div>
              <div class="text-base">{{ featuredPerson.name }}</div>
              <p class="text-xs leading-6 px-2 pt-2 opacity-90">{{ featuredPerson.desc }}</p>
            </div>
          </div>
          <div class="flex-1 min-w-0">
            <div class="grid grid-cols-3 gap-5">
              <NuxtLink v-for="(person, idx) in people" :key="idx" :to="`/news/${idx + 10}`" class="block bg-white rounded-lg shadow-sm overflow-hidden group hover:bg-orange-500 transition-colors">
                <img :src="person.img" class="w-full" />
                <div class="p-3">
                  <div class="text-base group-hover:text-white">{{ person.name }}</div>
                  <p class="text-xs text-gray-500 mt-1 line-clamp-2 group-hover:text-white/80">{{ person.desc }}</p>
                </div>
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="py-8">
      <div class="mx-auto px-4" style="width:1200px;">
        <h2 class="text-xl text-center text-gray-500 pb-6">
          <span class="pr-4 text-gray-400">—</span> 优 · 秀 · 企 · 业 <span class="pl-4 text-gray-400">—</span>
        </h2>
        <div class="relative">
          <UCarousel v-slot="{ item }" :items="enterpriseLogos" :ui="{ item: 'basis-1/5', container: 'rounded-none' }">
            <NuxtLink :to="`/news/${item.id}`" class="block mx-1">
              <img :src="item.img" class="w-full" />
            </NuxtLink>
          </UCarousel>
        </div>
        <div class="text-sm text-gray-600 leading-7 mt-5 space-y-3">
          <p v-for="(para, idx) in enterpriseDesc" :key="idx" v-html="para"></p>
        </div>
      </div>
    </div>

    <div class="py-8" style="background: linear-gradient(to bottom, #312e81, #3730a3);">
      <div class="mx-auto px-4" style="width:1200px;">
        <h2 class="text-xl text-center text-white pb-8">
          <span class="pr-4 text-white/50">—</span> 优 · 秀 · 导 · 师 <span class="pl-4 text-white/50">—</span>
        </h2>
        <UCarousel v-slot="{ item }" :items="teacherCards" arrows
          :prev="{ color: 'neutral', variant: 'ghost', class: 'text-white' }"
          :next="{ color: 'neutral', variant: 'ghost', class: 'text-white' }"
          :ui="{ item: 'basis-1/3', container: 'rounded-none' }">
          <div class="bg-white rounded-lg p-5 text-center mx-2">
            <img :src="item.avatar" width="59" height="59" class="rounded-full mx-auto" />
            <h5 class="text-base mt-3 font-medium">{{ item.name }}</h5>
            <p class="text-xs text-gray-500 mt-2 leading-6">{{ item.desc }}</p>
          </div>
        </UCarousel>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const categories = [
  { img: '/images/20shuangc_06.png', label: '成功人士' },
  { img: '/images/20shuangc_08.png', label: '优秀企业' },
  { img: '/images/20shuangc_10.png', label: '项目成果' },
  { img: '/images/20shuangc_12.png', label: '优秀导师' },
  { img: '/images/20shuangc_14.png', label: '优质高校' }
]

const featuredPerson = {
  name: '毛玉博',
  desc: '此处为简单内容解说此处为简单内容解说此处为简单内容解说'
}

const people = [
  { img: '/images/home_50.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_51.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_52.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_54.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_63.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' },
  { img: '/images/home_64.png', name: '郭舒姝', desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送' }
]

const enterpriseLogos = [
  '/images/20shuangc_37.png',
  '/images/20shuangc_39.png',
  '/images/20shuangc_41.png',
  '/images/20shuangc_43.png',
  '/images/20shuangc_45.png',
  '/images/20shuangc_47.png',
  '/images/20shuangc_37.png',
  '/images/20shuangc_37.png',
  '/images/20shuangc_37.png',
  '/images/20shuangc_37.png'
].map((img, i) => ({ img, id: i + 20 }))

const enterpriseDesc = [
  '高德是中国领先的数字地图内容、导航和位置服务解决方案提供商。拥有导航电子地图甲级测绘资质、测绘航空摄影甲级资质和互联网地图服务甲级测绘资质"三甲"资质，其优质的电子地图数据库成为公司的核心竞争力。',
  '公司2010年登陆美国纳斯达克全球精选市场（NasdaqAMAP）。2014年12月，高德发布了"出行保障"计划，宣布此项服务长期有效，而且最高赔付额度提高到了1000元。2018年6月5日 苹果在美国时间6月4日的苹果开发者大会上，发布了最新的iOS 12操作系统，CarPlay支持高德地图。',
  '最新地图浏览器：最新矢量地图渲染，最高质量地图效果、最丰富数据信息、最快速操作体验、最节省数据流量。专业地图服务：实地采集、网络采集，行业领先。2000万POI信息，每年四次信息更新领先的地图渲染技术：性能提升10倍，所占空间降低80%，比传统地图软件节省流量超过90%<br>专业在线导航功能：覆盖全国364个城市、全国道路里程352万公里<br>在线导航功能：最新高德在线导航引擎，全程语音指引提示，完善偏航判定和偏航重导功能。<br>AR虚拟实景：AR功能结合手机摄像头和用户位置、方向等信息，将信息点以更直观的方式展现给用户，为发现和目标地点指引<br>丰富的出行查询功能：地名信息查询、分类信息查询、公交换乘、驾车路线规划、公交线路查询、位置收藏夹等丰富的基础地理信息查询工具。<br>锁屏语音提示，即使你的手机在锁屏状态也能听到高德导航的语音提示，不用担心一直开着手机屏幕费电了。<br>夜间导航HUD抬头提示，打开高德导航并开启HUD，把手机放到汽车挡风玻璃下，高德导航会把路线提示倒映到汽车挡风玻璃上，看起来特别方便，不用担心低头看手机影响驾驶了。'
]

const teacherCards = Array(7).fill(null).map(() => ({
  avatar: '/images/20shuangc_55.png',
  name: '王宁',
  desc: '此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字此处为导师介绍文字'
}))
</script>
