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
        <NuxtLink to="/news" class="text-gray-600 hover:text-orange-500 align-middle">双创资讯</NuxtLink>
        <span class="text-gray-400 mx-1 align-middle">&gt;</span>
        <span class="text-gray-500 align-middle">资讯详情</span>
      </div>
    </div>

    <div class="mx-auto px-4 pt-5 pb-8" style="width:1200px;">
      <div class="flex gap-5">
        <div class="flex-1 min-w-0">
          <h3 class="text-2xl text-center font-bold">{{ article.title }}</h3>
          <p class="text-gray-500 text-center text-xs border-b border-dashed border-gray-300 pb-5 pt-2.5">
            发布时间：{{ article.date }} 来源：{{ article.source }}
          </p>

          <div class="text-base leading-8 pt-4">
            <p v-for="(para, idx) in article.paragraphs" :key="idx" class="mb-4">
              <template v-if="para.type === 'text'">{{ para.content }}</template>
              <div v-if="para.type === 'image'" class="text-center my-4">
                <img :src="para.src" class="inline-block max-w-full" />
              </div>
            </p>
          </div>

          <div class="mt-8 pt-4 border-t border-dashed border-gray-300">
            <h3 class="text-lg font-bold">相关阅读</h3>
            <dl v-for="(item, idx) in relatedArticles" :key="idx" class="pt-4 pb-4 border-b border-dashed border-gray-300 last:border-0">
              <dt class="text-base pb-2 truncate">
                <a href="#" class="text-gray-800 hover:text-orange-500">{{ item.title }}</a>
              </dt>
              <dd class="text-gray-500 text-sm leading-7">
                <template v-if="item.img">
                  <div class="flex gap-4">
                    <a href="#" class="flex-shrink-0">
                      <img :src="item.img" class="w-16 h-16 rounded object-cover" />
                    </a>
                    <p class="flex-1">
                      {{ item.summary }}<a href="#" class="text-blue-500 hover:text-orange-500"> [详细]</a>
                    </p>
                  </div>
                </template>
                <template v-else>
                  {{ item.summary }}<a href="#" class="text-blue-500 hover:text-orange-500"> [详细]</a>
                </template>
              </dd>
            </dl>
          </div>
        </div>

        <div class="w-[250px] flex-shrink-0">
          <div>
            <a href="#"><img src="/images/2_05.png" class="w-full" /></a>
          </div>
          <ul class="mt-2.5">
            <li v-for="(hot, idx) in hotNews" :key="idx" class="border-b border-dashed border-gray-300 py-2 text-sm last:border-0">
              <a href="#" class="text-gray-600 hover:text-orange-500">{{ hot.title }}</a>
            </li>
          </ul>
          <div class="mt-4">
            <a href="#"><img src="/images/2_18.png" class="w-full" /></a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const id = computed(() => route.params.id)

const article = {
  title: '光子人工智能芯片：大学生创业园走出的创业新星',
  date: '2018-11-15 14:56:00',
  source: '创新创业教育网',
  paragraphs: [
    { type: 'text', content: '"山明水净夜来霜，数树深红出浅黄。"秋高气爽，北京高校大学生创业园里，学生们正忙得热火朝天。大学生创业园坐落于中关村，今年才开始运营，仅用半年就汇聚了160余支大学生创业团队，被称为"大创园"。' },
    { type: 'text', content: '创业园的10层为光子算数团队，他们新引进一台"光学平台"，建设好光子算数千级洁净工作棚。这标志着光子人工智能芯片的设计和测试工作都可以在大创园完成。' },
    { type: 'text', content: '2017年，光子算数由清华大学、北京大学、北京交通大学等校博士生创立；同年11月，经高校推荐，光子算数入驻大创园，完成工商注册；2018年7月，在"北京地区高校大学生优秀创业团队评选"中，光子算数勇折桂冠；同年9月，完成天使轮融资；10月，在国家双创周北京会场吸引了各界广泛关注，并在第四届中国"互联网+"大学生创新创业大赛取得一等奖；11月，光子算数大创园实验室正式投入使用。' },
    { type: 'image', src: '/images/3_03.png' },
    { type: 'text', content: '"要在传统芯片领域追赶国外太难了，但在适应人工智能场景的光子芯片等领域，我们与国外在同一起跑线上。"光子算数团队创始人，北京交通大学电子工程系博士白冰在采访中说，这种技术不是弯道超车，而是换道超车。他们研发的光子人工智能芯片拥有国内唯一、国际领先的技术。与传统电子人工智能芯片相比，具有低延迟、抗电磁干扰等优势，算力是其三个数量级，功耗是其百分之一。' },
    { type: 'text', content: '"光不仅能照明，还能够计算。"白冰有个梦想，做光子芯片基础研发，与人工智能结合，把学术成果产业化，助力国产芯片自主创新。白冰对光子芯片前途充满信心：有政策支持，有大创园的场地保障，有北京硅光芯片领域青年学术人员的共同努力，光子算数一定能站在芯片产业科技前沿。' },
    { type: 'text', content: '光子算数是大创园近300支大学生创业团队的缩影。大创园是北京市教委落实国家和北京市大众创业、万众创新的重要举措，是北京市"一街三园多点"高校大学生创新创业孵化体系的重要组成部分，是北京地区高校大学生创业团队孵化和创新创业教育的重要基地。未来，大创园将继续为建设大学生创新创业孵化基地和创新创业实践教育基地不断努力。' }
  ]
}

const relatedArticles = [
  {
    title: '大学生返乡创业 缝纫技术助残疾人就业增收',
    summary: '"不对，线应该从这一面出来。"11月13日上午，西藏拉萨市林周县利残缝制公司车间内，负责人索朗查巴正在教授残疾人员工缝纫技术。',
    img: '/images/3_07.png'
  },
  {
    title: '骗子公司忽悠大学生 别等悲剧发生才加强监管',
    summary: '"不对，线应该从这一面出来。"11月13日上午，西制公司车间内，负责人索朗查巴正在教授残疾人员工缝纫技术。'
  },
  {
    title: '骗子公司忽悠大学生 别等悲剧发生才加强监管',
    summary: '"不对，线应该从这一面出来。"11月13日上午，西制公司车间内，负责人索朗查巴正在教授残疾人员工缝纫技术。'
  }
]

const hotNews = [
  { title: '校媒人之星——2017-2018年度评选专题' },
  { title: '校媒人之星——2017-2018年度评选专题' },
  { title: '校媒人之星——2017-2018年度评选专题' },
  { title: '校媒人之星——2017-2018年度评选专题' }
]
</script>
