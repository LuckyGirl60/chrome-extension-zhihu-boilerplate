# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个Chrome/Firefox扩展样板项目，使用React + TypeScript + Vite + Turborepo构建。项目采用monorepo架构，支持热模块替换(HMR)和现代化的开发体验。

## 核心命令

### 开发命令
- `pnpm dev` - 启动Chrome扩展开发模式（Windows需要管理员权限）
- `pnpm dev:firefox` - 启动Firefox扩展开发模式
- `pnpm build` - 构建Chrome扩展生产版本
- `pnpm build:firefox` - 构建Firefox扩展生产版本

### 代码质量
- `pnpm lint` - 运行ESLint检查
- `pnpm lint:fix` - 自动修复ESLint问题
- `pnpm format` - 使用Prettier格式化代码
- `pnpm type-check` - TypeScript类型检查

### 打包和测试
- `pnpm zip` - 打包Chrome扩展为zip文件
- `pnpm zip:firefox` - 打包Firefox扩展为zip文件
- `pnpm e2e` - 运行端到端测试
- `pnpm e2e:firefox` - 运行Firefox端到端测试

### 清理命令
- `pnpm clean` - 清理所有构建文件和依赖
- `pnpm clean:bundle` - 清理构建文件
- `pnpm clean:node_modules` - 清理node_modules
- `pnpm clean:install` - 清理后重新安装依赖

### 工具命令
- `pnpm module-manager` - 启用/禁用模块管理器
- `pnpm update-version <version>` - 更新扩展版本
- `pnpm set-global-env` - 设置全局环境变量

## 项目架构

### Monorepo结构
项目采用Turborepo管理的monorepo架构：

- **chrome-extension/** - 扩展核心文件
  - `manifest.ts` - 生成manifest.json的脚本
  - `src/background/` - 后台脚本
  - `public/` - 图标和静态资源

- **pages/** - 扩展页面组件
  - `popup/` - 点击扩展图标时的弹窗
  - `options/` - 扩展选项页面
  - `content/` - 注入到网页的脚本
  - `content-ui/` - 注入到网页的React组件
  - `content-runtime/` - 运行时注入的内容脚本
  - `devtools/` - 开发者工具扩展
  - `devtools-panel/` - 开发者工具面板
  - `new-tab/` - 覆盖新标签页
  - `side-panel/` - 侧边栏面板

- **packages/** - 共享包
  - `shared/` - 共享代码、类型、hooks、组件
  - `storage/` - Chrome存储API封装
  - `i18n/` - 国际化包（支持类型安全）
  - `hmr/` - 自定义热模块替换插件
  - `env/` - 环境变量管理
  - `dev-utils/` - 开发工具（manifest解析器等）
  - `ui/` - 共享UI组件
  - `tailwind-config/` - Tailwind配置
  - `tsconfig/` - TypeScript配置
  - `vite-config/` - Vite配置

### 关键特性
- **模块化架构** - 每个页面都是独立的模块，可以单独开发
- **热模块替换** - 自定义HMR系统，支持开发时实时更新
- **类型安全** - 完整的TypeScript支持和类型检查
- **国际化支持** - 自定义i18n包，支持多语言
- **存储管理** - 封装的Chrome存储API，简化数据持久化

### 环境变量
项目支持通过.env文件管理环境变量：
- 复制`.example.env`为`.env`
- 所有以`CEB_`开头的变量会被自动加载
- 使用`packages/env`包访问环境变量

### 模块管理
使用`pnpm module-manager`可以启用或禁用不需要的页面模块，减少最终包的大小。

## 开发注意事项

### Chrome扩展加载
1. 运行`pnpm dev`
2. 打开Chrome，访问`chrome://extensions`
3. 启用开发者模式
4. 点击"加载已解压的扩展程序"
5. 选择项目中的`dist`目录

### Firefox扩展加载
1. 运行`pnpm dev:firefox`
2. 打开Firefox，访问`about:debugging#/runtime/this-firefox`
3. 点击"加载临时附加组件"
4. 选择`./dist/manifest.json`

### 权限配置
默认配置允许"读取和更改您在所有网站上的数据"，生产环境应根据需要在`manifest.ts`中限制权限。

### 依赖管理
- 根目录依赖：`pnpm i <package> -w`
- 模块依赖：`pnpm i <package> -F <module-name>`