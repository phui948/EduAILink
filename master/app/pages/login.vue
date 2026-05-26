<template>
  <div class="bg-gray-100 min-h-screen py-12">
    <div class="w-[480px] mx-auto bg-white p-8 shadow-sm">
      <h4 class="text-lg text-center pb-6 border-b border-gray-200 mb-6">账号登录</h4>

      <UInput v-model="username" placeholder="请输入用户名" size="lg" class="mb-5"
        :ui="{ base: 'h-14 bg-gray-100 border-none rounded-none' }" />

      <UInput v-model="password" type="password" placeholder="请输入密码" size="lg" class="mb-5"
        :ui="{ base: 'h-14 bg-gray-100 border-none rounded-none' }" />

      <div class="flex gap-0 mb-5">
        <UInput v-model="captcha" placeholder="请输入验证码" size="lg" class="flex-1"
          :ui="{ base: 'h-14 bg-gray-100 border-none rounded-none' }" />
        <div class="flex-shrink-0">
          <img src="/images/t_11.png" class="h-14" />
        </div>
      </div>

      <div class="flex justify-between text-base pt-2">
        <label class="flex items-center gap-1 cursor-pointer">
          <UCheckbox v-model="remember" />
          记住密码
        </label>
        <NuxtLink to="#" class="text-red-500 hover:text-red-600">忘记密码</NuxtLink>
      </div>

      <div class="pt-5 pb-2">
        <UButton block size="xl" class="rounded-full bg-[#093389] hover:bg-[#093389]/90 text-white py-4">登录</UButton>
      </div>

      <div class="text-center text-base text-gray-500 py-2">
        没有账号，<NuxtLink to="/register" class="text-gray-500 hover:text-orange-500">立即注册</NuxtLink>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const username = ref('')
const password = ref('')
const captcha = ref('')
const remember = ref(false)
</script>
