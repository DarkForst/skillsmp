---
name: "create-code-page-from-route"
description: "根据路由代码自动生成页面文件并注册路由。在需要基于 sceneResponse.json 中的 code 创建新页面并更新 routesMap.tsx 时调用。"
---

# Create Code Page From Route

此技能用于根据指定的路由 `code` 自动化创建页面组件并完成路由注册。

## 使用场景

当用户要求根据某个特定的路由 `code`（如从 `sceneResponse.json` 中找到的）创建一个新页面，或者需要为某个缺失组件的路由补全页面实现时使用。

## 执行步骤

### 1. 解析路由配置
- 读取 `config/plugins/plugin-routes/sceneResponse.json`。
- 递归搜索整个 JSON 树，找到 `code` 字段与目标值匹配的对象。
- 提取该对象的 `component` 字段值。
- 如果找不到对应的 `code`，向用户报告错误。

### 2. 创建页面文件
- 确定页面文件路径。`component` 路径（如 `./Monitor/home/Air`）相对于 `src/pages`。
- 检查目标目录是否存在，如果不存在则递归创建。
- 创建 `.tsx` 文件（默认为 React TypeScript 项目）。
- 如果文件已存在，询问用户是否覆盖。
- 使用以下基础模板生成代码：

```tsx
import React from 'react';
import type { FC } from 'react';

const NewPage: FC = () => {
  return (
    <div>
      <div>新页面已创建</div>
    </div>
  );
};

export default NewPage;
```

### 3. 更新路由注册表
- 修改 `src/patchClientRoutes/routesMap.tsx`。
- 在文件顶部的 `lazy` 导入部分添加新组件：
  `const ComponentName = lazy(() => import('../pages/<component_path>'));`
  注意：`ComponentName` 应基于路径生成（如 `MonitorHomeAir`）。
- 在 `export default` 对象中添加映射：
  `"<code>": ComponentName,`

### 4. 验证
- 检查代码中是否有 lint 错误。
- 确认文件已正确写入磁盘。

## 示例

**输入**: "根据 code `saas_fWpVzPUycOc` 创建页面"

**操作**:
1. 在 `sceneResponse.json` 找到组件路径 `./Monitor/home/Air`。
2. 创建 `src/pages/Monitor/home/Air.tsx`。
3. 在 `routesMap.tsx` 中添加导入和映射。
