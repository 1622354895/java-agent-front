# 云诊助手

云诊助手是一个基于 Vue 3 和 Vite 的智能医疗咨询前端项目，提供医疗问答、就医指南和常见就诊提示展示。当前界面已改造为医疗助手工作台风格，包含左侧品牌导航、中间聊天区域和右侧就医信息卡片。

## 功能特性

- 智能医疗咨询聊天界面
- 支持流式展示后端回复内容
- 本地会话标识持久化，使用 `localStorage` 保存 `user_uuid`
- 北京协和医院就医指南静态展示
- 就医必读、常见问题和急诊热线信息展示
- 响应式布局，适配桌面端、平板和手机端

## 技术栈

- Vue 3
- Vite
- Element Plus
- Axios
- Font Awesome

## 后端接口

前端开发环境通过 Vite 代理访问后端接口：

```text
POST /api/xiaozhi/chat -> http://localhost:8080/xiaozhi/chat
```

请求体格式：

```json
{
  "memoryId": "用户会话 ID",
  "message": "用户输入内容"
}
```

## 本地运行

安装依赖：

```bash
npm install
```

启动开发服务：

```bash
npm run dev
```

默认访问地址：

```text
http://localhost:5173
```

构建生产包：

```bash
npm run build
```

## 项目说明

- 后端服务默认需要运行在 `http://localhost:8080`
- 前端代理配置位于 `vite.config.js`
- 主聊天界面位于 `src/components/ChatWindow.vue`
- 头像资源位于 `src/assets/logo.png`

