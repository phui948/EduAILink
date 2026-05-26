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
        <span class="text-gray-500 align-middle">文档下载</span>
      </div>
    </div>

    <div class="mx-auto px-4 pt-5 pb-8" style="width:1200px;">
      <div class="flex gap-5">
        <div class="flex-1 min-w-0">
          <div class="flex gap-6 pb-6 border-b border-gray-200">
            <div class="flex-shrink-0">
              <img :src="doc.img" width="335" height="228" class="rounded" />
            </div>
            <div class="flex-1">
              <h4 class="text-xl font-bold">{{ doc.title }}</h4>
              <div class="flex gap-1 text-yellow-500 text-lg mt-2">
                <UIcon v-for="i in 5" :key="i" :name="i <= doc.stars ? 'i-heroicons-star-20-solid' : 'i-heroicons-star-20-solid'" class="w-5 h-5" :class="i <= doc.stars ? 'text-yellow-500' : 'text-gray-300'" />
              </div>
              <p class="text-gray-500 text-sm leading-7 mt-2">{{ doc.summary }}</p>
              <p class="text-xs text-gray-500 mt-3">
                <img :src="doc.avatar" class="w-5 h-5 rounded-full inline-block align-middle" />
                <span class="align-middle ml-1">{{ doc.author }} {{ doc.date }} 上传 | 大小：{{ doc.size }} | 下载次数：{{ doc.downloads }}</span>
              </p>
              <div class="flex justify-between items-center mt-4">
                <div>
                  <UButton color="warning" variant="solid" size="lg" class="px-8">立即下载</UButton>
                  <span class="align-middle ml-2.5 text-sm text-gray-500">下载所需 <span class="text-red-500 font-medium">{{ doc.points }}</span> 积分</span>
                </div>
                <div class="text-base">
                  <a href="#" class="text-gray-500 hover:text-orange-500">
                    <UIcon name="i-heroicons-heart-20-solid" class="w-5 h-5 inline-block align-middle" />
                    <span class="align-middle">收藏</span>
                  </a>
                  <a href="#" class="text-gray-500 hover:text-orange-500 ml-5">
                    <UIcon name="i-heroicons-exclamation-triangle-20-solid" class="w-5 h-5 inline-block align-middle" />
                    <span class="align-middle">举报</span>
                  </a>
                </div>
              </div>
            </div>
          </div>

          <h3 class="text-base font-bold mt-6 pb-2 border-b-2 border-orange-500 inline-block">资源评价</h3>

          <p class="pt-4 text-base">
            <span class="align-middle">评分：</span>
            <span class="text-yellow-500 text-lg align-middle">
              <UIcon v-for="i in 5" :key="i" :name="i <= 3 ? 'i-heroicons-star-20-solid' : 'i-heroicons-star-20-solid'" class="w-5 h-5 inline-block" :class="i <= 3 ? 'text-yellow-500' : 'text-gray-300'" />
            </span>
          </p>

          <div class="border border-gray-200 rounded p-3 mt-3">
            <UTextarea v-model="newComment" placeholder="我来说两句..." :rows="4" class="w-full border-none" />
            <div class="flex justify-between items-center mt-2">
              <div class="text-base text-gray-600">
                <a href="#" class="text-gray-500 hover:text-orange-500 pr-5">
                  <UIcon name="i-heroicons-face-smile-20-solid" class="w-5 h-5 inline-block align-middle" />
                  <span class="align-middle">表情</span>
                </a>
                <a href="#" class="text-gray-500 hover:text-orange-500">
                  <UIcon name="i-heroicons-photo-20-solid" class="w-5 h-5 inline-block align-middle" />
                  <span class="align-middle">图片</span>
                </a>
              </div>
              <UButton color="primary" variant="solid">发布</UButton>
            </div>
          </div>

          <div class="mt-6">
            <div v-for="(review, idx) in reviews" :key="idx" class="flex gap-4 pb-5 mb-4 border-b border-gray-100 last:border-0">
              <div class="flex-shrink-0">
                <img :src="review.avatar" class="w-14 h-14 rounded-full object-cover" />
              </div>
              <div class="flex-1 pl-2">
                <h4 class="text-base font-medium pb-2">{{ review.author }}</h4>
                <p class="text-sm text-gray-700 leading-6">{{ review.content }}</p>
                <p class="text-xs text-gray-500 mt-2 clearfix">
                  <span class="fl">{{ review.date }}</span>
                  <span class="fr">
                    <a href="#" class="text-gray-500 hover:text-orange-500">回复</a>
                    <span class="text-gray-300 mx-1">|</span>
                    <a href="#" class="text-gray-500 hover:text-orange-500">举报</a>
                  </span>
                </p>
              </div>
            </div>
          </div>

          <div class="flex justify-center pt-4">
            <UPagination
              v-model="reviewPage"
              :total="reviewTotal"
              :page-size="reviewPageSize"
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
</template>

<script setup lang="ts">
const route = useRoute()
const id = computed(() => route.params.id)
const newComment = ref('')
const reviewPage = ref(1)
const reviewPageSize = 5
const reviewTotal = 30

const doc = {
  img: '/images/18shuangc_03.png',
  title: '全球首个"独角兽岛"占地67万㎡的超顶配中国新硅谷.doc',
  stars: 5,
  summary: '独角兽这一词汇，由Cowboy Ventures的创始人兼风险投资家Aileen Lee普及。它指的是那些估值超过十亿美元的创业公司。Facebook是"超级独角兽"（即按照定义估值...',
  avatar: '/images/18shuangc_13.png',
  author: '王美丽',
  date: '2018/11/20 12:00:12',
  size: '12.5MB',
  downloads: '500',
  points: '3'
}

const reviewItem = {
  avatar: '/images/5_12.png',
  author: '刘德刚',
  content: '在网上一年，学了70多小时的课程，有缘分发现韩老师的课，他的课可能要比同样技术的课要贵一点，但是绝对物超所值，值得你拥有。有了韩老师的课，你无须再看其他同类课程，绝对让你能从一个大白，一步一步，变成行业高手。遇到这样德艺双馨的老师，是我们的幸运。',
  date: '2018/11/16 15:00:00'
}

const reviews = Array(5).fill(null).map(() => ({ ...reviewItem }))

const latestResources = Array(3).fill(null).map(() => ({
  img: '/images/18shuangc_06.png',
  title: 'iOS开发UI篇--一个可扩展性极强的树形控件',
  author: '刘美丽',
  date: '2018/11/17 12:00:00'
}))
</script>
