<template>
  <div>
    <div class="bg-gray-50 py-8 border-t">
      <div class="mx-auto px-4 flex justify-between" style="width:1200px;">
        <div>
          <h4 class="text-2xl pb-2 font-normal">友情链接</h4>
          <p class="text-xs text-gray-500">
            <a v-for="(link, index) in friendLinks" :key="index" href="#" class="inline-block pr-2 text-gray-500 hover:text-orange-500">{{ link }}</a>
          </p>
        </div>
        <div class="text-right text-xs text-gray-500">
          <div class="inline-block text-center mr-4">
            <img src="/images/home_96.png" class="mx-auto" />
            <p class="pt-2 text-gray-500">关注微信公众号</p>
          </div>
          <div class="inline-block align-top pl-8">
            <div class="flex gap-8 text-lg">
              <div>
                <div>客服热线</div>
                <div class="pt-1">400-605-9009</div>
              </div>
              <div>
                <div>集团客服热线</div>
                <div class="pt-1">400-605-9009</div>
              </div>
            </div>
            <ul class="text-gray-500 leading-6 pt-2">
              <li>公司地址：江苏省苏州市高新区竹园路129号苏州创业园4号楼<br />(乘车路线：地铁一号线)</li>
              <li>邮编：215000</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
    <div class="bg-gray-800 text-gray-400 text-xs leading-[38px]">
      <div class="mx-auto px-4 flex justify-between" style="width:1200px;">
        <div>
          <a v-for="(link, index) in bottomLinks" :key="index" :href="link.to" class="text-gray-400 hover:text-white pr-10">{{ link.label }}</a>
        </div>
        <span>Copyright &copy; www.xhd.cn All Rights Reserved 京IPC备05069206</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const friendLinks = [
  '无锡托福培训', '无锡托福培训', '无锡托福培训',
  '无锡托福培训', '无锡托福培训', '无锡托福培训'
]

const bottomLinks = [
  { label: '关于我们', to: '#' },
  { label: 'About us', to: '#' },
  { label: '客服中心', to: '#' },
  { label: '集团邮箱', to: '#' },
  { label: '意见建议', to: '#' }
]
</script>
