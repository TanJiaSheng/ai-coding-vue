---
name: create-page
description: 指导在前端项目中按团队规范创建页面，包括目录结构、文件命名、路由配置等。当前端需要新增页面时使用本技能。
---

# 创建页面

## 使用场景

当你需要：

- 新增一个**完整的页面**
- 为现有模块添加新的页面
- 重构现有页面

请使用本技能，并同时遵守 `.agents/rules/03-项目结构.md` 中的项目结构规范。

---

## 页面放在哪里？

根据 `.agents/rules/03-项目结构.md` 中的规范：

- 页面文件放在 `src/views/` 目录下
- 每个页面独立目录，导出到 `index.vue`
- 页面专用组件放在 `src/views/<page-name>/components/` 目录

命名约定：

- 目录名：`kebab-case`，例如 `people-manage`
- 页面文件名：`index.vue`

---

## 标准目录结构

页面目录结构示例：

```text
src/views/people-manage/
  ├─ components/           # 仅供当前页面使用的子组件
  │   └─ peopleDialog.vue
  └─ index.vue
```

---

## 步骤 1：创建页面目录结构

1. 在 `src/views/` 目录下创建页面目录，例如 `people-manage`
2. 在页面目录下创建 `components/` 目录，用于存放页面专用组件
3. 在页面目录下创建 `index.vue` 文件，作为页面的主文件

---

## 步骤 2：编写页面主文件

页面主文件 `index.vue` 的基本结构：

```vue
<template>
  <div class="page-people-manage">
    <UniversalPage
      ref="pageRef"
      name="people-manage"
      allowRest
      :conditions="conditions"
      :conditionMode="1"
      :columns="columns"
      :fetch-func="fetchList"
      :props-keys="{ primaryKey: 'id' }"
      @select="handleSelect"
      @reset="onReset"
    >
      <template #buttons>
        <!-- 按钮区域 -->
      </template>
      
      <!-- 自定义列内容 -->
    </UniversalPage>
    
    <!-- 弹窗组件 -->
  </div>
</template>

<script lang="ts" setup>
// 导入必要的依赖
import { ref, onMounted } from 'vue'
import { ElMessageBox, ElMessage } from 'element-plus'
import UniversalPage from '@/components/UniversalPage/index.vue'

// 页面逻辑
// ...
</script>

<style lang="scss" scoped>
// 页面样式
// ...
</style>
```

---

## 步骤 3：创建页面专用组件

对于页面中需要的弹窗、表单等组件，放在 `components/` 目录下：

```vue
<template>
  <el-dialog
    v-model="dialogVisible"
    :title="isEdit ? '编辑' : '新增'"
    width="600px"
  >
    <!-- 弹窗内容 -->
  </el-dialog>
</template>

<script lang="ts" setup>
// 组件逻辑
// ...
</script>

<style lang="scss" scoped>
// 组件样式
// ...
</style>
```

---

## 步骤 4：配置 API 接口

根据 `.agents/rules/03-项目结构.md` 中的规范，API 接口应该按照以下结构组织：

```text
src/api/
  ├─ index.ts      # 导出所有 API 函数
  └─ <feature>/
    ├─ index.ts      # 导出所有 API 函数
    └─ types.ts      # 类型定义
```

1. 在 `src/api/` 目录下创建功能模块目录，例如 `people`
2. 在模块目录下创建 `index.ts` 文件，定义 API 函数
3. 在模块目录下创建 `types.ts` 文件，定义类型

---

## 步骤 5：配置路由

在 `src/router/routes.ts` 文件中添加页面路由：

```typescript
const functionalRoutes: RouteRecordRaw[] = [
  {
    path: '/peopleManage',
    component: PageLayout,
    name: 'PeopleManage',
    meta: { title: '人员管理', icon: 'IconPeople' },
    redirect: { name: 'PeopleList' },
    children: [
      {
        path: 'list',
        name: 'PeopleList',
        component: () => import('@/views/peopleManage/index.vue'),
        meta: {
          title: '人员列表',
          keepAlive: true,
          icon: 'IconOnlineMeeting'
        }
      }
    ]
  }
]
```

---

## 步骤 6：实现页面功能

1. **查询功能**：配置 `conditions` 数组，定义搜索条件
2. **列表展示**：配置 `columns` 数组，定义表格列
3. **数据获取**：实现 `fetchList` 函数，从 API 获取数据
4. **增删改查**：实现新增、编辑、删除、批量删除等操作
5. **导出功能**：实现数据导出功能

---

## 快速检查清单

- [ ] 页面目录是否放在了 `src/views/` 目录下？
- [ ] 页面是否使用了 `index.vue` 作为主文件？
- [ ] 页面专用组件是否放在了 `components/` 目录下？
- [ ] API 接口是否按照 `src/api/<feature>/` 结构组织？
- [ ] 路由是否在 `src/router/routes.ts` 中配置？
- [ ] 页面是否使用了 `UniversalPage` 组件？
- [ ] 代码是否符合项目的编码规范？

---

## 与其他技能的协同

- 当需要创建可复用组件时，请使用 `create-component` 技能
- 当需要进行样式还原时，请参考 `create-proposal` 技能中的「样式还原验证检查清单」
