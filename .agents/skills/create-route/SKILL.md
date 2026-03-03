---
name: create-route
description: 指导在前端项目中按团队规范创建和维护路由，包括目录结构、页面组件创建及 Vue Router 配置。当前端需要新增或重构页面路由时使用本技能。
---

# 创建与维护路由

## 重要提示

在开始创建之前，请务必阅读以下关键规范：

**必读规范**：
- `.agents/rules/03-项目结构.md` - 目录结构要求（特别是 `index.module.scss`）
- `.agents/rules/06-路由规范.md` - 路由配置约束

**常见错误警告**：
- 样式文件必须使用 `.module.scss` 后缀，禁止使用 `.scss`
- 页面目录名使用 `kebab-case`，例如 `login`、`ai-editor`
- 必须在全局唯一路由入口注册，禁止多处维护同一条路由

---

## 标准页面目录结构

每个页面对应 `src/views/<view-name>/` 目录：

```text
src/views/login/
  ├─ Page.vue              # 页面主组件
  └─ index.module.scss     # 样式文件（必须是 .module.scss）
```

**关键要求**：
- 样式文件后缀：`index.module.scss`（非 `.scss`）
- 组件导出：默认导出 `Page` 组件
- 目录名：`kebab-case`

---

## 步骤 1：创建 Page 组件

```vue
<!-- src/views/login/Page.vue -->
<template>
  <div class="login-page">
    LoginPage
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped lang="scss">
.login-page {
  // 样式内容
}
</style>
```

**验证点**：
- [ ] 文件名为 `Page.vue`
- [ ] 样式使用 `<style scoped lang="scss">` 包裹
- [ ] 默认导出组件

---

## 步骤 2：在全局路由中注册

在 `src/router/index.ts` 中注册：

```ts
import { createRouter, createWebHistory } from 'vue-router';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/login',
      component: () => import(/* webpackChunkName: "login" */ '@/views/login/Page.vue'),
      meta: {
        isAuthenticated: true,  // 根据实际需求设置
      },
    },
    // ...
  ],
});

export default router;
```

**验证点**：
- [ ] 只在唯一路由入口注册
- [ ] 使用动态导入实现懒加载
- [ ] 导入路径正确 `@/views/login/Page.vue`

---

## 步骤 3：验证文件结构

创建完成后，检查目录结构是否符合规范：

```text
src/views/<view-name>/
  └─ Page.vue              ✓
```

**快速验证命令**：

```bash
ls -la src/views/<view-name>/
```

应该看到一个文件，样式直接放在 `.vue` 文件中。

---

## 页面级组件放置

如果页面需要专用组件，创建 `components/` 目录：

```text
src/views/ai-editor/
  ├─ Page.vue
  └─ components/           # 页面专用组件
      └─ xxx/
          └─ index.vue
```

**组件放置规则**（详见 `.agents/rules/04-组件规范.md`）：
- 页面级组件（仅当前页面使用）→ `src/views/<view>/components/`
- 通用组件（多处复用）→ `src/components/`

---

## 快速检查清单

创建完成后，逐项核对：

- [ ] 页面目录名为 `kebab-case`
- [ ] 存在 `Page.vue`
- [ ] 样式使用 `<style scoped lang="scss">` 包裹
- [ ] 路由在唯一入口文件注册
- [ ] 使用动态导入实现懒加载
- [ ] 组件放置位置正确（通用 vs 页面级）

**样式还原检查**：涉及 UI 还原的样式开发，请参考 `.agents/skills/create-proposal/SKILL.md` 中的「样式还原验证检查清单」及对应页面的 `docs/样式还原/<名称>-UI分析清单.md`。
