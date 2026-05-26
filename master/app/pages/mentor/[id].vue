<template>
  <div>
    <div class="bg-gradient-to-b from-orange-50 to-white pt-8 pb-6">
      <div class="mx-auto px-4" style="width:1200px;">
        <div class="flex justify-between items-start">
          <div class="flex gap-6">
            <div class="flex-shrink-0">
              <img :src="mentor.avatar" class="w-32 h-32 rounded object-cover" />
            </div>
            <div>
              <h4 class="text-2xl font-bold inline-block">{{ mentor.name }}</h4>
              <span class="inline-block bg-orange-500 text-white text-xs px-2 py-0.5 rounded ml-2 align-middle">LV{{ mentor.level }}</span>
              <div class="flex gap-6 mt-4">
                <div v-for="(stat, idx) in mentor.stats" :key="idx" class="text-center px-6 border-r border-gray-300 last:border-0">
                  <div class="text-lg font-bold">{{ stat.value }}</div>
                  <span class="text-xs text-gray-500">{{ stat.label }}</span>
                </div>
              </div>
              <p class="mt-3 flex items-center gap-3">
                <span v-for="(badge, bIdx) in mentor.badges" :key="bIdx" class="inline-flex items-center gap-1 text-sm text-gray-600">
                  <UIcon :name="badge.icon" class="w-4 h-4" />
                  <span>{{ badge.label }}</span>
                </span>
              </p>
            </div>
          </div>
          <div class="flex-shrink-0">
            <UButton color="warning" variant="solid" size="lg" class="px-8">申请联系方式</UButton>
          </div>
        </div>
        <p class="text-xs text-gray-500 leading-7 mt-5 pt-4 border-t border-gray-200">{{ mentor.bio }}</p>
      </div>
    </div>

    <div class="mx-auto px-4 pt-5 pb-8" style="width:1200px;">
      <h3 class="text-lg font-bold">基本信息</h3>
      <div class="text-base text-gray-600 mt-3">
        <div class="grid grid-cols-3 gap-4 py-3 border-b border-dashed border-gray-200">
          <div v-for="(info, idx) in mentor.info" :key="idx" class="py-1">{{ info.label }}：{{ info.value }}</div>
        </div>
      </div>

      <div class="bg-gray-100 p-4 mt-4 rounded">
        <p class="text-base font-bold">擅长领域</p>
        <div class="flex flex-wrap gap-2 mt-2">
          <span v-for="(field, idx) in mentor.fields" :key="idx"
            class="inline-block px-4 py-1.5 text-sm rounded"
            :class="[
              'bg-orange-500 text-white',
              'bg-blue-500 text-white',
              'bg-red-500 text-white',
              'bg-green-500 text-white',
              'bg-purple-500 text-white',
              'bg-teal-500 text-white'
            ][idx % 6]"
          >
            {{ field }}
          </span>
        </div>
      </div>

      <h3 class="text-lg font-bold mt-8 mb-4 pb-2 border-b-2 border-orange-500 inline-block">学员评价</h3>

      <div class="border border-gray-200 rounded p-3">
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
        <div v-for="(review, idx) in reviews" :key="idx" class="flex gap-4 pt-5 pb-5 border-b border-gray-100 last:border-0">
          <div class="flex-shrink-0">
            <img :src="review.avatar" class="w-14 h-14 rounded-full object-cover" />
          </div>
          <div class="flex-1 pl-2">
            <h4 class="text-base font-medium pb-2">{{ review.author }}</h4>
            <p class="text-sm text-gray-700 leading-6">{{ review.content }}</p>
            <p class="text-xs text-gray-500 mt-2">{{ review.date }}</p>
          </div>
        </div>
      </div>

      <div class="flex justify-center pt-6">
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
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const id = computed(() => route.params.id)

const newComment = ref('')
const reviewPage = ref(1)
const reviewPageSize = 5
const reviewTotal = 30

const mentor = {
  name: '韩峰',
  level: 2,
  avatar: '/images/5_03.png',
  stats: [
    { value: '189W+', label: '信誉分' },
    { value: '48', label: '积分' },
    { value: '375', label: '项目' }
  ],
  badges: [
    { icon: 'i-heroicons-star-20-solid', label: '明星导师' },
    { icon: 'i-heroicons-academic-cap-20-solid', label: '专家导师' },
    { icon: 'i-heroicons-chalkboard-teacher-20-solid', label: '讲师' }
  ],
  bio: '只要稍微打个招呼就会胡思乱想，要是互相发短信，心中还会起波澜，接到对方来电的那一整天，都会对着来电记录傻笑，可是我知道，那只是温柔，对我温柔的人对别人也同样温柔，这种事差点就忘记了,如果说真相是残酷的，谎言肯定是温柔的，所以温柔是谎言，一次又一次期待，一次又一次落空，不知从何时开始，便不再怀抱希望。',
  info: [
    { label: '真实姓名', value: '韩峰' },
    { label: '性别', value: '男' },
    { label: '电话', value: '***（申请后可查看）' },
    { label: '地址', value: '***（申请后可查看）' },
    { label: '', value: '' },
    { label: '学校', value: '北京师范大学珠海分校' },
    { label: '项目完成率', value: '95%' }
  ],
  fields: ['擅长领域1', '擅长领域2', '擅长领域3', '擅长领域4', '擅长领域5', '擅长领域6']
}

const reviewItem = {
  avatar: '/images/5_12.png',
  author: '刘德刚',
  content: '在网上一年，学了70多小时的课程，有缘分发现韩老师的课，他的课可能要比同样技术的课要贵一点，但是绝对物超所值，值得你拥有。有了韩老师的课，你无须再看其他同类课程，绝对让你能从一个大白，一步一步，变成行业高手。遇到这样德艺双馨的老师，是我们的幸运。',
  date: '2018/11/16 15:00:00'
}

const reviews = Array(5).fill(null).map(() => ({ ...reviewItem }))
</script>
