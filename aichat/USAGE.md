# AI 对话页面 Demo

## 功能特性

- 🤖 **DeepSeek API 集成** - 直接调用 DeepSeek API，无需后端
- 💬 **实时对话** - 流畅的对话体验
- 🎨 **美观界面** - 现代化的聊天界面设计
- 📝 **Markdown 支持** - 支持代码块、表格等格式
- 💾 **本地存储** - 自动保存对话历史
- 🔐 **安全** - API Key 仅存储在本地浏览器

## 如何使用

### 1. 启动项目
```bash
npm run dev
```

### 2. 获取 DeepSeek API Key
1. 访问 [DeepSeek 官网](https://platform.deepseek.com/)
2. 注册账号并获取 API Key
3. 在应用中输入 API Key

### 3. 开始对话
- 输入你的问题
- 按 Enter 发送（Shift + Enter 换行）
- 支持 Markdown 格式的回答

## 主要组件

- `ChatInterface.vue` - 主聊天界面组件
- 包含 API Key 管理、消息显示、输入处理等功能

## 技术栈

- Vue 3 + TypeScript
- Vite 构建工具
- Marked.js (Markdown 渲染)
- 原生 CSS (响应式设计)

## 注意事项

- API Key 仅保存在本地，不会上传到服务器
- 需要网络连接调用 DeepSeek API
- 对话历史保存在浏览器 localStorage 中
