# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a uni-app based flower e-commerce application (花礼网) built with Vue 2. The app supports multiple platforms including WeChat Mini Program, H5, and native apps.

## Tech Stack

- **Framework**: uni-app (Vue 2)
- **UI Libraries**:
  - uView UI (imported via easycom pattern `u-*`)
  - ColorUI (CSS framework)
- **Dependencies**:
  - `pinyin-pro`: Chinese pinyin conversion
  - `uview-ui`: UI component library

## Project Structure

- `pages/index/`: Main application pages
  - `1.vue`: Home page (首页)
  - `2.vue`: Category page (分类)
  - `3.vue`: Discovery page (花现)
  - `4.vue`: Shopping cart (购物车)
  - `5.vue`: User profile (我的)
  - `detail.vue`: Product detail page
  - `flower.vue`: Flower listing page
  - `information.vue`: Information page
  - `advance.vue`: Advanced features page
- `components/`: Reusable components
  - `AddressPicker`: Address selection component
  - `Advand`: Advanced features component
  - `ImageMosaic`: Image mosaic/gallery component
  - `PersonSetting`: Personal settings component
  - `TopBar`: Top navigation bar component
- `static/`: Static assets (images, icons)
- `colorui/`: ColorUI CSS framework files
- `uni_modules/`: uni-app plugin modules

## Key Configuration

### Platform Support

- **WeChat Mini Program**: appid `wx9be670e54cf3c578` (configured in manifest.json)
- **Vue Version**: 2 (not Vue 3)
- **Compiler**: Uses Vue 2 syntax with uni-app conditional compilation

### Navigation

- **Tab Bar**: 5 tabs configured in pages.json (Home, Category, Discovery, Cart, Profile)
- **Custom Navigation**: `navigationStyle: "custom"` is set globally, meaning custom navigation bars are used throughout the app
- **Status Bar**: Components need to handle status bar height manually (see TopBar usage in pages)

### Component Auto-Import

uView UI components are auto-imported via easycom configuration:
```json
"easycom": {
  "^u-(.*)": "uview-ui/components/u-$1/u-$1.vue"
}
```

## Development Commands

This project does not have npm scripts defined. Use HBuilderX or uni-app CLI for development:

- **Run in WeChat DevTools**: Open project in HBuilderX → Run → WeChat Mini Program
- **Run in Browser (H5)**: Open project in HBuilderX → Run → Browser
- **Build for Production**: Open project in HBuilderX → Build → Select target platform

## Code Patterns

### Conditional Compilation

The project uses uni-app's conditional compilation:
- `// #ifndef VUE3` / `// #endif`: Code for Vue 2
- `// #ifdef VUE3` / `// #endif`: Code for Vue 3 (currently not used)

### Status Bar Handling

Pages with custom navigation need to account for status bar height:
```javascript
statusBarHeight // Get from uni.getSystemInfoSync()
```

### Navigation

Use `uni.navigateTo()`, `uni.redirectTo()`, `uni.switchTab()` for page navigation based on the target page type.

### Styling

- Uses rpx units for responsive design (750rpx = screen width)
- ColorUI utility classes available (e.g., `cu-bar`, `padding`, `margin-top-xl`, `flex`, `text-sm`)
- Global styles in `uni.scss`

## Important Notes

- The project uses Vue 2 syntax, not Vue 3
- Custom navigation is enabled globally, so all pages need to handle navigation bar UI
- uView UI and ColorUI are both used for styling - check both libraries when working with UI components
