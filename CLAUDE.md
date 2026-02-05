# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

ObShare 是一个 Obsidian 插件,用于将 Obsidian 笔记同步和分享到飞书云文档。插件通过飞书开放平台 API 实现文档上传、格式转换、权限管理等功能。

## 开发命令

### 构建和开发
```bash
# 开发模式 (启用 watch 模式和 source maps)
npm run dev

# 生产构建 (优化构建,无 source maps)
npm run build

# 类型检查 (不生成文件)
npm run build  # 会先执行 tsc -noEmit -skipLibCheck
```

### 版本管理
```bash
# 更新版本号 (自动更新 manifest.json 和 versions.json)
npm run version
```

## 核心架构

### 主要模块职责

1. **main.ts** - 插件主入口
   - `FeishuUploaderPlugin`: 插件主类,管理整个生命周期
   - `FeishuUploaderSettingTab`: 设置界面,包含配置管理和上传历史
   - `DocumentPermissionModal`: 文档权限设置对话框
   - `UploadProgressModal`: 上传进度显示
   - `NotificationManager`: 通知管理器,防止重复通知

2. **feishu-api.ts** - 飞书 API 客户端
   - `FeishuApiClient`: 封装所有飞书 API 调用
   - 处理 token 管理、请求重试、限流控制
   - 支持文档上传、权限设置、块操作等

3. **crypto-utils.ts** - 加密工具
   - 使用 AES-GCM 256 位加密敏感配置 (App ID, App Secret, 文件夹 Token, 用户 ID)
   - 基于设备特征生成固定密钥

4. **格式转换模块**
   - `callout-converter.ts`: 将 Obsidian Callout 转换为飞书高亮块
   - `yaml-processor.ts`: 处理 YAML frontmatter
   - `mermaid-converter.ts`: 将 Mermaid 图表转换为 PNG 图片
   - `svg-converter.ts`: SVG 图片格式转换
   - `link-processor.ts`: 处理双链引用,自动上传引用文档

5. **smart-update.ts** - 智能更新管理器
   - 检测文档是否已上传过
   - 执行增量更新而非创建新文档

### 数据流程

#### 文档上传流程
1. 用户触发上传 (命令/右键菜单/工具栏按钮)
2. 读取文档内容
3. 处理双链引用 (如果启用双链模式)
4. 提取并移除 YAML frontmatter
5. 收集所有图片信息 (普通图片、Mermaid、SVG)
6. 转换 Mermaid 图表为 PNG
7. 检查是否应使用智能更新
8. 上传文档到飞书 (通过导入任务 API)
9. 处理 YAML 和 Callout 转换
10. 保存上传历史
11. 显示权限设置对话框

#### 权限设置流程
- 从上传流程调用: 设置权限并转移所有权
- 从设置页面调用: 仅更新权限,不转移所有权
- 自动为引用文档设置相同权限

### 关键设计模式

1. **进度回调**: 所有长时间操作都支持进度回调,用于更新 UI
2. **错误重试**: API 调用失败时自动重试 (最多 2 次)
3. **缓存机制**: Mermaid 图片使用静态缓存避免重复转换
4. **加密存储**: 敏感数据在保存前自动加密
5. **通知去重**: NotificationManager 防止相同通知重复显示

### 配置文件

- **manifest.json**: 插件元数据 (ID, 名称, 版本, 最低 Obsidian 版本)
- **versions.json**: 版本历史记录
- **data.json**: 用户配置和上传历史 (敏感字段已加密)

### TypeScript 配置

- 目标: ES2018
- 模块系统: CommonJS
- 严格模式: 启用所有严格检查
- 不生成输出文件 (由 esbuild 处理)

### 构建配置 (esbuild.config.mjs)

- 入口: main.ts
- 输出: main.js (CommonJS 格式)
- 外部依赖: obsidian, electron, @codemirror/*
- 开发模式: 启用 watch 和 inline source maps
- 生产模式: 禁用 source maps, 启用 tree shaking

## 开发注意事项

### 添加新功能时
1. 如果涉及 API 调用,在 `feishu-api.ts` 中添加方法
2. 如果需要用户配置,在 `FeishuUploaderSettings` 接口中添加字段
3. 如果是敏感配置,在 `crypto-utils.ts` 的 `sensitiveFields` 中添加
4. 更新 `DEFAULT_SETTINGS` 提供默认值
5. 在设置界面添加对应的 UI 控件

### 调试
- 启用调试日志: 在设置中开启"调试日志"选项
- 调试信息会输出到浏览器控制台
- 使用 `FeishuApiClient.setDebugEnabled()` 控制各模块的调试输出

### API 调用计数
- 所有 API 调用都会自动计数
- 每月 1 日北京时间自动重置
- 在 `feishu-api.ts` 中通过 `apiCallCountCallback` 实现

### 安全性
- 所有敏感配置使用 AES-GCM 加密存储
- 不收集任何用户数据
- 仅在用户主动操作时与飞书 API 通信

### 测试上传功能
1. 配置飞书应用凭证 (App ID, App Secret)
2. 配置用户 ID 和文件夹 Token
3. 点击"测试连接"验证配置
4. 使用命令面板或右键菜单上传文档

## 常见问题

### 上传失败
- 检查网络连接
- 验证飞书应用权限配置
- 确认用户 ID 和文件夹 Token 正确
- 查看调试日志获取详细错误信息

### 格式转换问题
- Callout: 自动转换为飞书高亮块
- Mermaid: 自动渲染为 PNG 图片
- YAML: 作为信息块插入文档开头
- 双链: 启用双链模式自动上传引用文档

### 权限设置
- 公开文档: 允许任何人通过链接访问
- 允许复制: 需要先开启公开文档
- 允许下载: 需要先开启公开文档
