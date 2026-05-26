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
        <NuxtLink to="/project" class="text-gray-600 hover:text-orange-500 align-middle">双创项目</NuxtLink>
        <span class="text-gray-400 mx-1 align-middle">&gt;</span>
        <span class="text-gray-500 align-middle">项目详情</span>
      </div>
    </div>

    <div class="mx-auto px-4 pt-5 pb-8" style="width:1200px;">
      <div class="flex gap-6 pb-6 border-b border-gray-200">
        <div class="flex-shrink-0">
          <img :src="project.img" width="335" height="228" class="rounded" />
        </div>
        <div class="flex-1 pl-2">
          <h4 class="text-xl font-bold truncate">{{ project.title }}</h4>
          <div class="text-base mt-4">
            <p class="pb-2">
              <span class="pr-8">
                <img src="/images/6_10.png" class="inline-block align-middle" />
                <span class="text-gray-500 align-middle">项目类别：</span>
                <span class="align-middle">{{ project.category }}</span>
              </span>
              <span class="pr-8">
                <img src="/images/6_07.png" class="inline-block align-middle" />
                <span class="text-gray-500 align-middle">可赚经验值：</span>
                <span class="text-red-500 align-middle">{{ project.exp }}</span>
              </span>
              <span class="pr-8">
                <UIcon name="i-heroicons-eye-20-solid" class="w-4 h-4 text-gray-400 inline-block align-middle" />
                <span class="text-gray-500 align-middle">浏览量：</span>
                <span class="text-orange-500 align-middle">{{ project.views }}</span>
              </span>
            </p>
            <p class="text-gray-500 text-sm pt-1">
              <span class="pr-8">
                <UIcon name="i-heroicons-calendar-20-solid" class="w-4 h-4 inline-block align-middle" />
                项目有效期限：{{ project.expiry }}
              </span>
              <span>
                <UIcon name="i-heroicons-map-pin-20-solid" class="w-4 h-4 inline-block align-middle" />
                地点：{{ project.location }}
              </span>
            </p>
            <p class="text-gray-500 pt-2.5">意向价格：<b class="text-red-500 text-lg">{{ project.price }}</b></p>
            <div class="pt-4">
              <UButton color="warning" variant="solid" size="lg" class="px-8">申请接收项目</UButton>
            </div>
          </div>
        </div>
      </div>

      <h3 class="text-base font-bold mt-5 pb-2 border-b-2 border-orange-500 inline-block">项目简介</h3>
      <div class="text-sm text-gray-600 leading-7 mt-4 space-y-3">
        <p v-for="(para, idx) in project.intro" :key="idx">{{ para }}</p>
      </div>

      <h3 class="text-base font-bold mt-8 pb-2 border-b-2 border-orange-500 inline-block">项目优势</h3>
      <div class="text-sm text-gray-600 leading-7 mt-4 space-y-3">
        <p v-for="(para, idx) in project.advantages" :key="idx">{{ para }}</p>
      </div>

      <h3 class="text-base font-bold mt-8 pb-2 border-b-2 border-orange-500 inline-block">相关项目推荐</h3>
      <ul class="flex gap-4 mt-4">
        <li v-for="(item, idx) in relatedProjects" :key="idx" class="flex-1">
          <a href="#" class="block bg-white rounded-lg shadow-sm overflow-hidden group hover:bg-orange-500 transition-colors">
            <img :src="item.img" class="w-full h-28 object-cover" />
            <div class="p-2.5">
              <div class="text-sm truncate group-hover:text-white">{{ item.title }}</div>
              <div class="text-xs text-gray-500 mt-1 line-clamp-2 group-hover:text-white/80">{{ item.desc }}</div>
            </div>
          </a>
        </li>
      </ul>

      <h3 class="text-base font-bold mt-8 pb-2 border-b-2 border-orange-500 inline-block">学员评价</h3>

      <div class="border border-gray-200 rounded p-3 mt-4">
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
        <div v-for="(review, idx) in reviews" :key="idx" class="pb-5 mb-4 border-b border-gray-100 last:border-0">
          <div class="flex gap-4">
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

              <div v-if="review.reply" class="bg-gray-100 p-3 mt-3 rounded">
                <div class="flex gap-3">
                  <div class="flex-shrink-0">
                    <img :src="review.reply.avatar" class="w-10 h-10 rounded-full object-cover" />
                  </div>
                  <div class="flex-1">
                    <h4 class="text-sm font-medium pb-1">{{ review.reply.author }}</h4>
                    <p class="text-xs text-gray-600 leading-6">{{ review.reply.content }}</p>
                    <p class="text-xs text-gray-500 mt-1 clearfix">
                      <span class="fl">{{ review.reply.date }}</span>
                      <span class="fr">
                        <a href="#" class="text-gray-500 hover:text-orange-500">回复</a>
                        <span class="text-gray-300 mx-1">|</span>
                        <a href="#" class="text-gray-500 hover:text-orange-500">举报</a>
                      </span>
                    </p>
                  </div>
                </div>
              </div>
            </div>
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
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const id = computed(() => route.params.id)

const newComment = ref('')
const reviewPage = ref(1)
const reviewPageSize = 5
const reviewTotal = 30

const project = {
  img: '/images/7xiangq_07.png',
  title: '某信息技术区域龙头企业融资',
  category: '股权融资',
  exp: '50',
  views: '231480',
  expiry: '2017-11-29~2018-02-28',
  location: '上海',
  price: '20万',
  intro: [
    '项目名称：互联网房源共享平台',
    '项目介绍：通过互联网平台实现全中国房源共享，本项目致力打造一个优质平台，可以让买家与卖家之间直接互通，用户可以在平台注册会员，会员期间买家能查看附近小区多个房源，在平台上可以直接看房交易，交易后有关售后问题，可以交给代办公司负责，项目目标群为有房产需求的客户，给客户提供了多样的选择，收费方面也远低于房产中介3%的服务费，项目需要在各大互联网广告平台推广展现，增加曝光量，深入人心，让卖家放心录入房源，获取精准客户。',
    '项目规划：预测中国房地产互联网将产生几大变化：区域性的中国版MLS会出现，房源实现共享，提高行业成交效率；中国未来可能的终极形态是形成全国唯一或唯二的大规模MLS，房源共享范围大大增加，打破MLS的地理局限性；中国房地产互联网竞争到最后，关键竞争要素可能是经纪人规模和资本实力（融资）这两项要素，最后可能门店或经纪公司会消失，这可能是共享经济中的去中介化；未来门店及经纪公司会消失，但经纪人不会消失。有可能出现两种选择：一种情况是平台自建经纪人团队，重资产，有利于质量控制，一种是平台共享经纪人团队，轻资产，不利于质量控制。据数据显示，深圳2018二手房上半年成交量3.8万套，新房交易量4万套，仅半年就有不错的成交量，预计一套房为一个平台注册用户，会员数量即可大幅快速增长。',
    '盈利点：以注册平台会员，缴纳会员费为主要盈利点。买家与卖家均可注册平台会员，享受平台房源资源以及客户资源，实现买卖双方双赢模式。预估会员费2000元来估算，根据目前本市的成家量，年业绩能突破八千万。'
  ],
  advantages: [
    '资源优势：重点城市下行，一线城市在2015年就已经进入二手房时代，二、三线城市当前依旧还处于新房市场，也会逐步进入二手房主导。一线城市降幅最大，房屋自住属性强化，租赁住房、共有产权房供应不断增多，刚需和中小户型产品成交占比有望提升，大多数二三线城市的中高端大户型房源销量占比上升，深圳位于项目地，房源市场大将不断扩大。',
    '平台优势：平台拥有海量的房产、商铺、写字楼、装修家居、待租房、新房，所有用户可以轻松了解到房子的价位、户型、基本参数、地理位置、环境、配套设施、交通情况等信息。无需四处奔走、汗流浃背即可筛选到最适合自己的房子。挑选到称心如意的房子后，用户可以通过平台与商家洽谈交易、约定时间，也可以直接购买、轻松便捷。',
    '市场优势：去年两会后，"互联网+"顿时成了当世之显学，各个领域的资深专家和众多业界先进之士深埋其中，二手房业务作为一块巨大的诱人蛋糕，必将引得新兴电商潮涌而来、开发掘金。这是大势使然，不可抵挡。本项目将面向全国一二三线城市房源，房源多，成交量大。'
  ]
}

const relatedProjects = Array(5).fill(null).map(() => ({
  img: '/images/home_36.png',
  title: '藏药成药功能说明软件研发',
  desc: '推送健康常识，提高人群生活质量提高藏医药知名度，传承传统文化推送'
}))

const reviewItem = {
  avatar: '/images/5_12.png',
  author: '刘德刚',
  content: '在网上一年，学了70多小时的课程，有缘分发现韩老师的课，他的课可能要比同样技术的课要贵一点，但是绝对物超所值，值得你拥有。有了韩老师的课，你无须再看其他同类课程，绝对让你能从一个大白，一步一步，变成行业高手。遇到这样德艺双馨的老师，是我们的幸运。',
  date: '2018/11/16 15:00:00'
}

const reviews = [
  {
    ...reviewItem,
    reply: {
      avatar: '/images/7xiangq_42.png',
      author: '张美丽',
      content: '在网上一年，学了70多小时的课程，有缘分发现韩老师的课，他的课可能要比同样技术的课要贵一点，但是绝对物超所值，值得你拥有。有了韩老师的课，你无须再看其他同类课程，绝对让你能从一个大白，一步一步，变成行业高手。遇到这样德艺双馨的老师，是我们的幸运。',
      date: '2018/11/16 15:00:00'
    }
  },
  ...Array(4).fill(null).map(() => ({ ...reviewItem, reply: null }))
]
</script>
