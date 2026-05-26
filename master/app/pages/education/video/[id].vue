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
        <span class="text-gray-500 align-middle">视频详情</span>
      </div>
    </div>

    <div class="mx-auto px-4 pt-5" style="width:1200px;">
      <div class="flex gap-6 pb-6 border-b border-gray-200">
        <div class="flex-shrink-0">
          <img :src="video.img" width="418" height="282" class="rounded" />
        </div>
        <div class="flex-1">
          <h4 class="text-xl font-bold pt-2">{{ video.title }}</h4>
          <div class="flex gap-1 text-yellow-500 text-lg mt-2">
            <UIcon v-for="i in 5" :key="i" name="i-heroicons-star-20-solid" class="w-5 h-5"
              :class="i <= video.stars ? 'text-yellow-500' : 'text-gray-300'" />
          </div>
          <p class="text-gray-500 text-sm leading-7 mt-3">{{ video.summary }}</p>
          <p class="text-xs text-gray-500 mt-5 pt-3">
            <img :src="video.avatar" class="w-5 h-5 rounded-full inline-block align-middle" />
            <span class="align-middle ml-1">{{ video.author }} {{ video.date }} 上传 | 大小：{{ video.size }} | 下载次数：{{
              video.downloads }}</span>
          </p>
          <div class="flex justify-between items-center mt-4">
            <div>
              <UButton color="warning" variant="solid" size="lg" class="px-8">购买并播放</UButton>
              <span class="align-middle ml-2.5 text-sm text-gray-500">所需 <span class="text-red-500 font-medium">{{
                  video.points }}</span> 积分</span>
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

      <div class="flex gap-5 pt-5">
        <div class="flex-1 min-w-0">
          <h2 class="text-xl font-bold">课程介绍</h2>
          <div class="flex flex-wrap gap-2 mt-4">
            <span class="text-sm text-gray-500 font-medium">标签：</span>
            <span v-for="(tag, idx) in video.tags" :key="idx"
              class="inline-block bg-gray-100 text-gray-600 text-xs px-3 py-1 rounded hover:text-orange-500 cursor-pointer">{{
              tag }}</span>
          </div>

          <div class="mt-5 text-sm text-gray-600 leading-7">
            <h3 class="text-base font-bold text-gray-800">课程大纲：</h3>
            <ul class="mt-2 space-y-1">
              <li v-for="(item, idx) in video.outline" :key="idx" class="text-gray-600">{{ item }}</li>
            </ul>

            <h3 class="text-base font-bold text-gray-800 mt-5">适合人群</h3>
            <p class="mt-2 text-gray-600">{{ video.audience }}</p>
          </div>

          <h2 class="text-xl font-bold mt-8">课程目录</h2>
          <ul class="mt-4 space-y-2 pb-6">
            <li v-for="(ep, idx) in video.episodes" :key="idx">
              <NuxtLink :to="`/education/video/${id}/play/${idx + 1}`"
                class="flex justify-between items-center px-4 py-3 bg-gray-50 hover:bg-orange-50 rounded transition-colors border border-gray-100 hover:border-orange-200">
                <div class="flex items-center gap-3 min-w-0">
                  <UIcon name="i-heroicons-play-circle-20-solid" class="w-5 h-5 text-orange-500 flex-shrink-0" />
                  <span class="text-base truncate">{{ ep.title }}</span>
                </div>
                <span class="text-sm text-gray-500 flex-shrink-0 ml-2">{{ ep.duration }}</span>
              </NuxtLink>
            </li>
          </ul>

          <h3 class="text-base font-bold mt-6 pb-2 border-b-2 border-orange-500 inline-block">学员评论</h3>

          <p class="pt-4 text-base">
            <span class="align-middle">评分：</span>
            <span class="text-yellow-500 text-lg align-middle">
              <UIcon v-for="i in 5" :key="i" name="i-heroicons-star-20-solid" class="w-5 h-5 inline-block"
                :class="i <= 3 ? 'text-yellow-500' : 'text-gray-300'" />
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
            <div v-for="(review, idx) in reviews" :key="idx"
              class="flex gap-4 pb-5 mb-4 border-b border-gray-100 last:border-0">
              <div class="flex-shrink-0">
                <img :src="review.avatar" class="w-14 h-14 rounded-full object-cover" />
              </div>
              <div class="flex-1 min-w-0 pl-2">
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

          <div class="flex justify-center pt-4 pb-8">
            <UPagination v-model="reviewPage" :total="reviewTotal" :page-size="reviewPageSize" :ui="{
              wrapper: 'flex items-center gap-1',
              base: 'min-w-[36px] h-9 text-sm rounded-none',
              active: 'bg-orange-500 text-white border-orange-500 hover:bg-orange-600',
              inactive: 'text-gray-600 bg-white border border-gray-300 hover:bg-gray-50',
              disabled: 'opacity-50 cursor-not-allowed'
            }" />
          </div>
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
const id = computed(() => route.params.id)
const newComment = ref('')
const reviewPage = ref(1)
const reviewPageSize = 5
const reviewTotal = 30

const video = {
  img: '/images/19shi_03.png',
  title: '战略地图在多个行业的应用（10集）',
  stars: 5,
  summary: '独角兽这一词汇，由Cowboy Ventures的创始人兼风险投资家Aileen Lee普及。它指的是那些估值超过十亿美元的创业公司。Facebook是"超级独角兽"（即按照定义估值...',
  avatar: '/images/18shuangc_13.png',
  author: '王美丽',
  date: '2018/11/20 12:00:12',
  size: '12.5MB',
  downloads: '500',
  points: '3',
  tags: ['战略地图应用', '战略地图应用', '战略地图应用', '战略地图应用'],
  outline: [
    '一、传统国企如何运用战略地图入驻名人堂',
    '二、炊具行业如何运用战略地图实现战略突破',
    '三、小酒厂如何运用战略地图跃升行业翘楚',
    '四、汽车零部件行业利用战略地图实现制造升级',
    '五、服装电商如何运用战略地图实现互联网经济的战略突破',
    '六、文化地产如何打造差异化战略',
    '七、医美行业战略地图运用新领域',
    '八、环保行业如何运用战略地图驰骋蓝海'
  ],
  audience: '1、高血压、高血脂、冠心病、动脉硬化、糖尿病、油腻食品食用过多、醉酒者。2、中老年人与年轻人饮用,增加大脑皮质兴奋神经,适宜经常熬夜精神疲惫的白领们。',
  episodes: Array(10).fill(null).map((_, i) => ({
    title: i === 0 ? '精彩片段 免费试看' : `第${i + 1}讲 战略地图应用实战`,
    duration: '00:04:50'
  }))
}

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

const reviewItem = {
  avatar: '/images/5_12.png',
  author: '刘德刚',
  content: '在网上一年，学了70多小时的课程，有缘分发现韩老师的课，他的课可能要比同样技术的课要贵一点，但是绝对物超所值，值得你拥有。有了韩老师的课，你无须再看其他同类课程，绝对让你能从一个大白，一步一步，变成行业高手。遇到这样德艺双馨的老师，是我们的幸运。',
  date: '2018/11/16 15:00:00'
}

const reviews = Array(5).fill(null).map(() => ({ ...reviewItem }))
</script>
