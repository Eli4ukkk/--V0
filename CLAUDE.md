# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **uni-app** project for a flower delivery and gift shop application (花礼网). It uses Vue 2 and targets multiple platforms, primarily WeChat Mini Program (mp-weixin), but also supports App (iOS/Android), Alipay Mini Program, Baidu Mini Program, and Toutiao Mini Program.

## Development Environment

### IDE
This project is developed using **HBuilderX**, the official IDE for uni-app development.

### Running the Project
- Open the project in HBuilderX
- For WeChat Mini Program: Run → Run to Mini Program → WeChat Developer Tools
- For App: Run → Run to Phone or Simulator
- For H5: Run → Run to Browser

### Building for Production
- In HBuilderX: Build → Build to selected platform (mp-weixin, app, etc.)
- Output will be in `unpackage/dist/` directory

## Project Structure

```
├── pages/              # Application pages
│   └── index/         # Main page directory
│       ├── 1.vue      # 首页 (Home)
│       ├── 2.vue      # 分类 (Categories)
│       ├── 3.vue      # 花现 (Discover)
│       ├── 4.vue      # 购物车 (Cart)
│       ├── 5.vue      # 我的 (Profile)
│       └── detail.vue # 商品详情 (Product Detail)
├── static/            # Static resources (images, icons)
├── colorui/           # ColorUI framework files
│   ├── main.css
│   ├── icon.css
│   ├── animation.css
│   └── components/
├── App.vue            # Application entry component
├── main.js            # Application entry file
├── pages.json         # Page routing and tabBar configuration
├── manifest.json      # Platform-specific configurations
└── uni.scss           # Global SCSS variables
```

## UI Frameworks

### uview-ui (v2.0.38)
- Primary UI component library
- Components auto-imported via easycom in `pages.json`
- Usage: `<u-button>`, `<u-navbar>`, etc.
- Documentation: https://www.uviewui.com/

### ColorUI
- Custom CSS utility framework providing common styles
- Imported globally in App.vue
- Classes: `bg-white`, `padding`, `margin-top-sm`, `flex`, `text-center`, etc.

## Page Configuration

### pages.json
- Defines all page routes and their configurations
- TabBar configuration with 5 tabs (首页, 分类, 花现, 购物车, 我的)
- Global styles: `navigationStyle: "custom"` (custom navigation bar)
- Enable pull-down refresh on all pages

### manifest.json
- Platform-specific configurations (App ID, permissions, SDK configs)
- WeChat Mini Program appid: `wx9be670e54cf3c578`
- App name: 花礼网
- Vue version: 2

## Coding Patterns

### Component Structure
Pages follow standard Vue 2 SFC (Single File Component) structure:
```vue
<template>
  <view class="content">
    <!-- Use <view> instead of <div> -->
  </view>
</template>

<script>
export default {
  data() {
    return {}
  },
  methods: {}
}
</script>

<style lang="scss">
/* Scoped or global styles */
</style>
```

### Platform-Specific Code
Use conditional compilation for platform-specific code:
```javascript
// #ifdef MP-WEIXIN
// WeChat Mini Program only
// #endif

// #ifndef VUE3
// Vue 2 only
// #endif
```

### Status Bar Handling
Pages implement custom navigation bars and handle status bar height:
```javascript
data() {
  return {
    statusBarHeight: uni.getSystemInfoSync().statusBarHeight
  }
}
```

### Image Resources
- External images: Use full URLs (e.g., `https://img02.hua.com/...`)
- Local images: Use relative paths (e.g., `/static/shouye-1.png`)

## Key Conventions

1. **No separate API/utils/store directories**: API calls and utility functions are implemented directly in page components
2. **ColorUI classes**: Prefer ColorUI utility classes for layout and styling
3. **uview-ui components**: Use uview-ui components for interactive elements
4. **Responsive units**: Use `rpx` (responsive pixel) for dimensions that should scale across devices
5. **Navigation**: Custom navigation bars are used; pages handle their own top spacing for status bar

## WeChat Mini Program Specifics

- Primary target platform
- Test in WeChat Developer Tools
- `urlCheck` is disabled in manifest.json for development
- Uses WeChat-specific features (swiper, video player, etc.)

这是一个基于 uni-app 的项目，用于开发一个鲜花配送和礼品商城应用（花礼网）。

项目特点：

使用 Vue 2
支持多端运行：
微信小程序（主要平台）
App（iOS / Android）
支付宝小程序
百度小程序
今日头条小程序
开发环境
IDE

本项目使用 HBuilderX（uni-app 官方开发工具）进行开发。

运行项目

在 HBuilderX 中：

微信小程序：
运行 → 运行到小程序 → 微信开发者工具
App：
运行 → 运行到手机或模拟器
H5：
运行 → 运行到浏览器
打包发布

在 HBuilderX 中：

菜单：
发行 → 发行到指定平台（mp-weixin / app 等）

输出目录：

unpackage/dist/
项目结构
├── pages/              # 页面目录
│   └── index/         
│       ├── 1.vue      # 首页
│       ├── 2.vue      # 分类
│       ├── 3.vue      # 花现（发现）
│       ├── 4.vue      # 购物车
│       ├── 5.vue      # 我的
│       └── detail.vue # 商品详情页
├── static/            # 静态资源（图片、图标）
├── colorui/           # ColorUI 样式框架
│   ├── main.css
│   ├── icon.css
│   ├── animation.css
│   └── components/
├── App.vue            # 应用入口组件
├── main.js            # 入口 JS 文件
├── pages.json         # 页面路由 & tabBar 配置
├── manifest.json      # 各平台配置
└── uni.scss           # 全局 SCSS 变量
UI 框架
uview-ui（v2.0.38）
主 UI 组件库
通过 pages.json 中的 easycom 自动导入

使用方式示例：

<u-button>按钮</u-button>
<u-navbar></u-navbar>
官方文档：https://www.uviewui.com/
ColorUI
一个 CSS 工具类框架
在 App.vue 中全局引入

常用类：

布局：flex
背景：bg-white
间距：padding、margin-top-sm
对齐：text-center
页面配置
pages.json

作用：

定义页面路由
配置 tabBar（5 个标签页）：
首页
分类
花现
购物车
我的

全局设置：

"navigationStyle": "custom"

→ 使用自定义导航栏

功能：

所有页面启用下拉刷新
manifest.json

作用：

各平台相关配置（AppID、权限等）

关键配置：

微信小程序 AppID：

wx9be670e54cf3c578
应用名称：花礼网
Vue 版本：Vue 2
编码规范
组件结构（Vue2 单文件组件）
<template>
  <view class="content">
    <!-- 注意：用 view，不用 div -->
  </view>
</template>

<script>
export default {
  data() {
    return {}
  },
  methods: {}
}
</script>

<style lang="scss">
/* 样式 */
</style>
平台条件编译
// #ifdef MP-WEIXIN
// 仅微信小程序执行
// #endif

// #ifndef VUE3
// 仅 Vue2 执行
// #endif
状态栏处理
data() {
  return {
    statusBarHeight: uni.getSystemInfoSync().statusBarHeight
  }
}
图片资源

网络图片：

https://img02.hua.com/...

本地图片：

/static/xxx.png
关键约定
没有独立的 API / utils / store 目录
所有逻辑直接写在页面中
优先使用 ColorUI
用工具类快速布局
优先使用 uview-ui
交互组件统一用它
使用 rpx 单位
适配不同设备
自定义导航栏
页面需要手动处理顶部间距
微信小程序相关说明
主要运行平台
使用微信开发者工具调试
manifest.json 中：
urlCheck 已关闭（方便开发）
使用微信组件：
swiper（轮播）
video（视频）等
