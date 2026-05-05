## KcsElearning - 企业在线学习平台

> 基于 Vue3 + Vite 构建的企业级在线学习解决方案

---

### 📋 项目概览

KcsElearning 是一套完整的企业在线学习平台，包含移动端H5应用和管理后台系统，提供培训课程管理、在线考试、成绩统计等核心功能。

### 📁 项目结构

```
KcsElearning/
├── elearning_mobility_H5/    # 移动端H5学习应用
├── elearning_portal/          # 管理后台门户
├── todolist.md               # 升级计划与待办清单
└── push_all_git.bat          # Git批量推送脚本
```

### 🛠️ 技术栈

| 分类 | 技术 | 版本 |
|------|------|------|
| 前端框架 | Vue | 3.4.x |
| 构建工具 | Vite | 5.4.x |
| 路由管理 | Vue Router | 4.3.x |
| 状态管理 | Vuex | 4.1.x |
| UI组件库 | Element Plus | 2.6.x |
| 国际化 | Vue I18n | 9.1.x |
| HTTP客户端 | Axios | 1.6.x |
| 图表库 | ECharts | 5.5.x |

### ✨ 核心功能

- **用户认证**: 支持企业微信OAuth授权登录
- **课程管理**: 培训课程列表、详情查看、学习进度追踪
- **在线考试**: 题目答题、实时评分、成绩查询
- **成绩统计**: 学习数据可视化展示
- **多语言支持**: 中英文切换

### 🚀 快速开始

```bash
# 进入项目目录
cd elearning_mobility_H5

# 安装依赖
npm install --legacy-peer-deps

# 开发模式运行
npm run dev

# 生产构建
npm run build
```

### 🔧 配置说明

| 环境变量 | 说明 | 默认值 |
|----------|------|--------|
| VUE_APP_SERVER_URL_HOST | API服务器地址 | http://112.126.81.113:9021 |
| VUE_APP_WECHAT_CORPID | 企业微信CorpID | - |
| VUE_APP_WECHAT_AGENTID | 企业微信AgentID | - |

### 📱 项目状态

| 项目 | 状态 | 升级进度 |
|------|------|----------|
| elearning_mobility_H5 | ✅ 完成 | Vue2 → Vue3 |
| elearning_portal | 🚧 进行中 | 待升级 |

### 📝 更新记录

- **2026-05-04**: elearning_mobility_H5 完成 Vue2 → Vue3 升级
- **基础设施**: Vue CLI → Vite
- **UI组件**: Element UI → Element Plus

---

*Built with ❤️ for enterprise e-learning*
