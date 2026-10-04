# YB-Front-Vue3

个人自用vue3+ts项目模板

## 启动

```sh
pnpm i

pnpm dev
```

## 项目架构

> 本模板由 **create-vue 脚手架**初始化，之后做了若干技术选型的增删。
> 清单按「自己加的」与「脚手架自带的」分开列，一眼看出差异。版本号为主版本.次版本。

### 自己加的技术（10 个）

| 包名                         | 版本  | 作用              | 备注                                                       |
| ---------------------------- | ----- | ----------------- | ---------------------------------------------------------- |
| @vueuse/core                 | 15.0  | 组合式 API 工具集 | 已进入自动导入范围，231 个 API 免 import                   |
| vue-macros                   | 3.1   | Vue 宏语法扩展    | 代理挂载 vue / vueJsx 两个插件                             |
| unplugin-auto-import         | 21.1  | API 自动导入      | presets：vue、vue-router、@vueuse/core                     |
| unplugin-vue-components      | 32.1  | 组件自动注册      | resolvers 为空，按默认范围扫描`src/components`             |
| vite-plugin-vue-layouts-next | 3.1   | 布局系统          | layoutsDirs:`src/layouts`，defaultLayout: `default-layout` |
| unocss                       | 66.10 | 原子化 CSS 引擎   | presets：`presetWind3()` + `presetIcons()`                 |
| @unocss/reset                | 66.10 | 样式重置          | `main.ts` 引入 `tailwind-compat.css`                       |
| sass                         | 1.104 | CSS 预处理器      | 未见显式配置，由 Vite 内置支持                             |
| @iconify/json                | 2.2   | 图标数据集        | 配合 presetIcons 按需加载，用法`i-<集合>-<图标名>`         |
| vite-plugin-pwa              | 1.3   | PWA（离线缓存 + 可安装） | autoUpdate；配套 `workbox-window` 7.4；`ReloadPrompt` 组件负责更新提示 |

### 脚手架自带的技术（30 个）

#### 核心运行时

| 包名       | 版本 | 作用                                                                |
| ---------- | ---- | ------------------------------------------------------------------- |
| vue        | 3.5  | 框架运行时                                                          |
| vue-router | 5.2  | 路由库，改用`vue-router/auto-routes` 文件式自动路由，不再手写路由表 |
| pinia      | 4.0  | 状态管理                                                            |

#### 构建与开发体验

| 包名                     | 版本 | 作用                                        |
| ------------------------ | ---- | ------------------------------------------- |
| vite                     | 8.2  | 构建工具 / 开发服务器，`@` 别名指向 `./src` |
| @vitejs/plugin-vue       | 6.0  | SFC 编译，由 vue-macros 代理挂载            |
| @vitejs/plugin-vue-jsx   | 5.1  | JSX 编译，同上                              |
| vite-plugin-vue-devtools | 8.2  | 浏览器调试面板                              |
| jiti                     | 2.7  | TS / ESM 配置加载器                         |
| npm-run-all2             | 9.0  | 脚本并行 / 串行编排                         |

#### 代码质量与类型

| 包名                          | 版本  | 作用                                            |
| ----------------------------- | ----- | ----------------------------------------------- |
| typescript                    | 6.0   | TS 编译器                                       |
| vue-tsc                       | 3.3   | Vue 专用类型检查                                |
| oxlint                        | 1.86  | Rust 高速 linter                                |
| eslint                        | 10.11 | ESLint                                          |
| prettier                      | 3.9   | 代码格式化，只处理`src/`                        |
| eslint-plugin-oxlint          | 1.86  | 桥接 oxlint 与 ESLint，关闭重叠规则避免重复报错 |
| eslint-plugin-vue             | 10.9  | Vue 规则                                        |
| @vue/eslint-config-typescript | 14.9  | Vue + TS 共享配置                               |
| eslint-config-prettier        | 10.1  | 关闭与 Prettier 冲突的格式化规则                |
| eslint-plugin-cypress         | 6.4   | Cypress 规则，仅作用于`cypress/**`              |
| @vitest/eslint-plugin         | 1.6   | Vitest 规则，仅作用于`src/**/__tests__/*`       |
| vue-eslint-parser             | 10.4  | `<template>` 解析器                             |
| @vue/tsconfig                 | 0.9   | Vue tsconfig 基础预设                           |
| @tsconfig/node22              | 22.0  | Node 22 tsconfig 预设                           |
| @types/node                   | 24.13 | Node 类型声明                                   |

#### 测试

| 包名                  | 版本 | 作用                            |
| --------------------- | ---- | ------------------------------- |
| vitest                | 4.1  | 单元测试运行器，jsdom 环境      |
| @vue/test-utils       | 2.5  | 组件挂载工具                    |
| jsdom                 | 29.1 | 测试用 DOM 环境                 |
| @types/jsdom          | 28.0 | jsdom 类型声明                  |
| cypress               | 15   | 端到端测试框架，baseUrl 为 4173 |
| start-server-and-test | 3.0  | 起服务 → 等端口就绪 → 跑测试    |

### 目录作用

| 目录 / 文件                                                   | 作用                                                      |
| ------------------------------------------------------------- | --------------------------------------------------------- |
| `src/pages/`                                                  | 文件式路由目录（自己加的），文件名直接决定 URL            |
| `src/layouts/`                                                | 布局目录（自己加的），页面用 route block 指定用哪个布局   |
| `src/components/`                                             | 组件自动注册的扫描范围，含`icons/` 子目录                 |
| `src/components/__tests__/`                                   | 单元测试文件位置                                          |
| `src/router/index.ts`                                         | 创建 router 实例，注入自动生成的路由与布局                |
| `src/stores/`                                                 | Pinia store                                               |
| `src/styles/main.css`                                         | 全局样式入口（当前是空文件）                              |
| `src/main.ts`                                                 | 入口：注册 pinia / router，引入 reset + UnoCSS + 全局样式 |
| `src/App.vue`                                                 | 根组件，只渲染`<RouterView/>`                             |
| `cypress/`                                                    | e2e：`e2e/` 用例、`fixtures/` 桩数据、`support/` 全局支持 |
| `public/`                                                     | 静态资源（favicon）                                       |
| `auto-imports.d.ts` / `components.d.ts` / `typed-router.d.ts` | 构建时自动生成，已纳入版本管理                            |
| `uno.config.ts`                                               | UnoCSS 配置                                               |
| `vite.config.ts`                                              | Vite 配置：插件注册 +`@` 别名                             |
| `eslint.config.ts` / `vitest.config.ts` / `cypress.config.ts` | 对应工具的配置                                            |
| `tsconfig.json` + `tsconfig.app/node/vitest.json`             | 类型检查按应用 / Node / 测试三份拆分                      |
| `env.d.ts`                                                    | 自动路由、布局、宏的类型声明                              |
| `pnpm-workspace.yaml`                                         | pnpm 11 的 overrides / allowBuilds / saveExact 配置       |

### 应用装配链路

1. `index.html` 提供 `<div id="app">` 挂载点并加载 `/src/main.ts`
2. `main.ts` 依次引入 reset 样式、`virtual:uno.css`、全局样式
3. `createApp(App)` → `use(createPinia())` → `use(router)` → `mount('#app')`
4. `App.vue` 只渲染 `<RouterView/>`，由布局插件把页面套进 layout 后交给自动路由渲染

### 路由与布局约定

`src/router/index.ts` **不手写路由表**，而是把自动生成的路由交给布局插件包装：

```ts
import { routes, handleHotUpdate } from 'vue-router/auto-routes'
import { setupLayouts } from 'virtual:generated-layouts'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: setupLayouts(routes),
})
```

`src/pages` 下的文件名直接决定 URL：`index.vue` → `/`、`myhome.vue` → `/myhome`、`child.vue` → `/child`。`typed-router.d.ts` 为其提供编译期类型。

布局在页面文件末尾用 `<route lang="yaml">` 块声明：

```yaml
<route lang="yaml">
meta:
  layout: default-layout
</route>
```

`myhome.vue` 用 `default-layout`，`index.vue` 用 `empty-layout`。某个页面不声明时，回落使用 `default-layout`。

> `pages/child.vue` 有双重身份：既是路由 `/child`，又被 `index.vue` 当普通局部组件引入使用。

### 常用命令

| 命令                | 作用                   | 备注                                          |
| ------------------- | ---------------------- | --------------------------------------------- |
| `pnpm dev`          | 启动开发服务器         | —                                             |
| `pnpm build`        | 类型检查 + 构建        | `run-p` 并行执行 `type-check` 与 `build-only` |
| `pnpm build-only`   | 只构建，跳过类型检查   | —                                             |
| `pnpm preview`      | 预览构建产物           | 默认端口 4173                                 |
| `pnpm type-check`   | 全量类型检查           | `vue-tsc --build`                             |
| `pnpm test:unit`    | 单元测试               | Vitest + jsdom                                |
| `pnpm test:e2e`     | 端到端测试             | 先起 preview，端口就绪后跑`cypress run`       |
| `pnpm test:e2e:dev` | 交互式 e2e 调试        | 起 dev 服务，打开 Cypress 界面                |
| `pnpm lint`         | 依次跑全部 lint 子任务 | `run-s "lint:*"`，先 oxlint 后 eslint         |
| `pnpm lint:oxlint`  | oxlint 检查并修复      | —                                             |
| `pnpm lint:eslint`  | eslint 检查并修复      | 带`--cache`                                   |
| `pnpm format`       | 格式化`src/`           | Prettier                                      |

### 工程约束

- **包管理器**：`pnpm@11`（`packageManager` 字段锁定）
- **Node**：`^22.18.0 || >=24.12.0`
- `pnpm-workspace.yaml` 在本单包项目中承载的不是 workspace 声明，而是三项 pnpm 11 配置：`overrides`、`allowBuilds`（放行 `@parcel/watcher` 与 `cypress` 的安装脚本）、`packageConfigs`（`saveExact: true`）
- **测试文件位置**：`src/**/__tests__/*`；e2e 用例放 `cypress/e2e/`
- **构建产物**：默认输出到 `dist/`，已在 `.gitignore` 中

### PWA

由 `vite-plugin-pwa` 实现（`vite.config.ts:70`），`registerType: 'autoUpdate'`，构建时自动生成 service worker 与 manifest（dev 默认不生效）。`src/components/ReloadPrompt.vue` 提供「离线就绪 / 有新内容」提示，已在 `src/pages/index.vue` 挂载。

### 易踩坑备忘

- **三个自动生成文件已进版本库**：`auto-imports.d.ts`、`components.d.ts`、`typed-router.d.ts` 都未被 gitignore，且被 `tsconfig.app.json` 纳入类型检查。好处是 clone 后可直接 type-check；代价是 dev 下 `components.d.ts` 只增不减（见下条），会积累无意义 diff。若改成 gitignore，注意 `pnpm build` 是并行跑 type-check 与 build 的，全新环境下类型检查可能抢在文件生成之前。
- **两套 linter 并存**：`pnpm lint` 依次跑 oxlint 和 eslint（按 package.json 里 scripts 的定义顺序，oxlint 在前）。oxlint 用 Rust 实现、速度快，负责 correctness 一类的大类规则；eslint 补上 Vue / TS 专属规则。两者靠 `eslint-plugin-oxlint` 协调——它读 `.oxlintrc.json` 把 oxlint 已管的规则在 eslint 侧关掉，避免同一个问题报两遍。
