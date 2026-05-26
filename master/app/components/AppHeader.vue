<template>
  <div>
    <div class="bg-gray-900 text-gray-300 text-sm leading-[45px]">
      <div class="mx-auto px-4" style="width:1200px;">
        <div class="flex justify-between items-center">
          <span>您好，欢迎进入大学生创新创业教育网官网！</span>
          <div class="flex items-center">
            <a href="#"
              class="px-3 text-gray-400 hover:text-white border-r border-gray-600 leading-[45px] inline-block">
              <img src="/images/home_06.png" class="inline-block align-middle" /> 新浪微博
            </a>
            <a href="#"
              class="px-3 text-gray-400 hover:text-white border-r border-gray-600 leading-[45px] inline-block">
              <img src="/images/home_08.png" class="inline-block align-middle" /> 微信公众号
            </a>
            <template v-if="isLoggedIn">
              <UDropdownMenu :items="userMenuItems">
                <div class="flex items-center gap-1 px-3 cursor-pointer">
                  <img src="/images/home_03.png" class="w-6 h-6 rounded-full inline-block" />
                  <span class="text-white align-middle">管理员丽丽</span>
                  <UIcon name="i-heroicons-chevron-down" class="w-4 h-4" />
                </div>
                <template #item="{ item }">
                  <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">{{ item.label }}</a>
                </template>
              </UDropdownMenu>
            </template>
            <template v-else>
              <UButton to="/login" color="primary" variant="solid" size="sm" class="ml-2">登录</UButton>
              <UButton to="/register" color="warning" variant="solid" size="sm" class="ml-2">注册</UButton>
            </template>
          </div>
        </div>
      </div>
    </div>
    <div class="bg-white shadow-md py-5">
      <div class="mx-auto px-4" style="width:1200px;">
        <div class="flex items-center justify-between">
          <NuxtLink to="/" class="flex-shrink-0">
            <img src="/images/logo.png" class="h-10" />
          </NuxtLink>
          <nav class="flex items-center ml-8">
            <NuxtLink v-for="item in navItems" :key="item.key" :to="item.path"
              class="px-4 py-4 text-base hover:text-orange-500 transition-colors"
              :class="activeMenu === item.key ? 'text-orange-500 font-bold' : 'text-gray-700'">
              {{ item.label }}
            </NuxtLink>
          </nav>
          <div class="relative w-[230px]">
            <UInput placeholder="Search for..." variant="outline" size="md" class="w-full">
              <template #trailing>
                <UButton icon="i-heroicons-magnifying-glass-20-solid" color="neutral" variant="ghost" size="sm" />
              </template>
            </UInput>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps({
  isLoggedIn: {
    type: Boolean,
    default: true
  }
})

const route = useRoute()

const activeMenu = computed(() => {
  const path = route.path
  if (path === '/') return 'home'
  const match = navItems.find(item => path.startsWith(item.path) && item.path !== '/')
  return match?.key || 'home'
})

const userMenuItems = [
  { label: '个人中心', to: '#' },
  { label: '个人消息', to: '#' },
  { label: '修改密码', to: '#' },
  { label: '退出登录', to: '#' }
]

const navItems = [
  { key: 'home', path: '/', label: '首页' },
  { key: 'news', path: '/news', label: '双创资讯' },
  { key: 'mentor', path: '/mentor', label: '双创导师' },
  { key: 'project', path: '/project', label: '双创项目' },
  { key: 'education', path: '/education', label: '双创教育' },
  { key: 'star', path: '/star', label: '双创之星' }
]
</script>
