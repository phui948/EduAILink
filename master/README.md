# 基于AI的产教研融合与协同创新系统

基于 **Nuxt 4.4.4 + Nuxt UI 4 + Vue 3 + Tailwind CSS v4** 构建的资讯类网站，采用 SSR 技术实现 SEO 友好。

## 技术栈亮点

- **Nuxt UI** — 开箱即用的 UI 组件库（`UButton`、`UInput`、`UCarousel`、`UPagination` 等），取代传统手写 UI
- **Tailwind CSS v4** — 原子化 CSS 引擎，通过 `@theme` 自定义品牌色系（主色 `#093389`、强调色 `#f39800`）
- **Iconify** — 图标框架，直接使用 `@iconify-json/heroicons` / `@iconify-json/lucide` 图标集
- 无需额外引入 Bootstrap / jQuery 等第三方前端库

## 项目结构

```
EduAILink/
├── app/                          # Vue 应用代码（编译为页面路由）
│   ├── app.vue                   # 根组件（入口）
│   ├── pages/                    # 页面路由（自动生成路由）
│   │   ├── index.vue             # 首页
│   │   ├── login.vue             # 登录页
│   │   ├── news/                 # 双创资讯
│   │   ├── mentor/               # 双创导师
│   │   ├── project/              # 双创项目
│   │   ├── education/            # 双创教育（含文档 / 视频子页）
│   │   └── star.vue              # 双创之星
│   ├── layouts/                  # 布局壳
│   │   └── default.vue           # 默认布局（AppHeader + slot + AppFooter）
│   ├── components/               # 可复用组件（自动注册，全局可用）
│   │   ├── AppHeader.vue         # 顶部栏 + 导航栏
│   │   └── AppFooter.vue         # 底部（友情链接 + 联系方式 + 版权）
│   └── assets/                   # 样式 / 资源文件
│       └── css/main.css          # Tailwind CSS 入口 + Nuxt UI 主题变量
├── public/                       # 静态资源（直接映射到服务器根路径）
│   ├── images/                   # 图片资源（图标、横幅、头像等）
│   ├── favicon.ico
│   └── robots.txt
├── nuxt.config.ts                # Nuxt 项目配置（注册 @nuxt/ui 模块）
├── package.json
└── tsconfig.json
```

## 核心逻辑说明

### Nuxt UI — 组件驱动，而非手写 UI

本项目摒弃传统的手写 HTML/CSS/JS 方式（如 Bootstrap + jQuery），全面采用 **Nuxt UI** 内置组件来构建界面。这意味着：

- **表单控件** — 用 `<UInput>` / `<UButton>` / `<UCheckbox>` 替代原生 `<input>` / `<button>`
- **导航菜单** — 用 `<UDropdownMenu>` 替代手写下拉菜单
- **轮播 / 滚动** — 用 `<UCarousel>` / `<UMarquee>` 替代手写 JS 轮播
- **分页** — 用 `<UPagination>` 替代手写分页逻辑
- **标签页** — 用 `<UTabs>` 替代手写 tab 切换
- **图标** — 用 `<UIcon name="i-heroicons-xxx" />` 直接引用图标

所有 Nuxt UI 组件都支持 `:ui` prop 进行细粒度样式覆盖，配合 Tailwind CSS 的 utility classes 完成自定义视觉呈现。

### app/ 与 public/ 的拼合机制

Nuxt 4（`compatibilityVersion: 4`）将项目代码与静态资源分离管理，开发服务器运行时两者自动整合：

**`public/` — 静态文件服务器**

`public/` 目录下的任何文件都会被原封不动地托管到服务器的根路径。例如：

- `public/images/logo.png` → 浏览器访问 `/images/logo.png`
- `public/favicon.ico` → 浏览器访问 `/favicon.ico`

在代码中引用时，从根路径开始写即可：`src="/images/logo.png"`。

**`app/` — Vue 应用源代码**

Nuxt 在开发/构建时读取 `app/` 目录下的文件，编译处理后生成路由和组件：

- `app/pages/index.vue` → 编译成 `/` 路由的页面
- `app/pages/news.vue` → 编译成 `/news` 路由的页面
- `app/layouts/default.vue` → 默认页面布局壳
- `app/components/` → 自动注册为全局组件，页面中可直接使用 `<AppHeader />`

**运行时拼合流程**

用户访问 `http://localhost:3000/` 时：

1. **SSR 渲染**：Nuxt 执行 `app/app.vue` → `<NuxtLayout>` 使用 `layouts/default.vue` → `<NuxtPage />` 渲染 `pages/index.vue`，生成完整 HTML
2. **样式注入**：Nuxt UI 和 Tailwind CSS 的样式通过 `app/assets/css/main.css` 入口自动注入
3. **静态资源**：浏览器解析 HTML 发现图片等引用时，Nuxt dev server 直接返回 `public/` 目录下对应的文件

### 布局（Layout）与 slot 插槽机制

布局文件（`layouts/default.vue`）是页面的"壳"，通过 Vue 的 `<slot />` 插槽机制将实际页面内容嵌入其中：

```vue
<!-- layouts/default.vue -->
<template>
  <div>
    <AppHeader /> ← 布局提供的公共头部 <slot /> ← 这里会被替换成具体的页面内容
    <AppFooter /> ← 布局提供的公共底部
  </div>
</template>
```

这个机制的完整链路如下：

1. `app/app.vue` 是入口，它渲染 `<NuxtLayout>` 和 `<NuxtPage />`
2. `<NuxtLayout>` 找到 `layouts/default.vue` 作为当前页面的布局壳
3. `<NuxtPage />` 根据 URL 匹配到对应的 `pages/` 下的页面组件（如 `pages/index.vue`）
4. 匹配到的页面内容被**自动插入**到布局的 `<slot />` 位置

```
用户访问 /  →  NuxtPage 找到 pages/index.vue
                   │
                   ▼
layouts/default.vue 渲染:
  <AppHeader />
  <slot />     ← 这里被替换为 index.vue 的 HTML
  <AppFooter />
```

这就意味着：**所有放在 `pages/` 下的 `.vue` 文件，都会自动复用 `default.vue` 布局**，无需在每个页面中重复编写 Header 和 Footer。

### 组件化设计

顶部栏（AppHeader）和底部（AppFooter）被抽取为可复用组件：

- **AppHeader** — 通过 `activeMenu` prop 控制当前高亮菜单项；通过 `isLoggedIn` prop 控制显示登录态（`<UDropdownMenu>`）或游客态（`<UButton>` 登录/注册）；搜索框使用 `<UInput>` 组件
- **AppFooter** — 纯展示组件，友情链接、联系方式、版权信息
- **default.vue** 布局将两个组件与页面内容组合，新增页面只需在 `pages/` 下创建 `.vue` 文件即可继承同一布局

### 主题定制

品牌色系在 `app/assets/css/main.css` 中通过 Tailwind CSS v4 的 `@theme` 指令定义：

```css
@import "tailwindcss";
@import "@nuxt/ui";

@theme static {
  --color-primary-500: #093389; /* 主色 */
  --color-orange-500: #f39800; /* 强调色 / 品牌橙色 */
  /* ... 其他色阶 */
}
```

主题色通过 Nuxt UI 的 `color` prop 全局生效：`<UButton color="primary" />` → 自动使用 `#093389`。

## 依赖关系

| 包名                      | 用途                       |
| ------------------------- | -------------------------- |
| `nuxt` ^4.4.4             | 框架核心（SSR + 文件路由） |
| `@nuxt/ui` ^4.7.1         | UI 组件库                  |
| `vue` ^3.5.33             | 视图层                     |
| `@iconify-json/heroicons` | Heroicons 图标集           |
| `@iconify-json/lucide`    | Lucide 图标集              |

## Setup

```bash
npm install
```

## Development Server

启动开发服务器（默认 http://localhost:3000）：

```bash
npm run dev
```

## Production

构建生产版本：

```bash
npm run build
```

本地预览生产构建：

```bash
npm run preview
```
