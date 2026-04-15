

# NiceAdmin-Bootstrap

基于 NiceAdmin 模板的 Bootstrap 5 后台管理系统前端脚手架。

## 项目简介

NiceAdmin-Bootstrap 是一个基于 Bootstrap 5 开发的后台管理系统前端模板，提供了完整的管理后台页面布局和常用组件。本项目旨在为开发者提供一个快速启动的后台管理界面基础框架。

## 技术栈

- **前端框架**: Bootstrap 5.x
- **图标库**: Bootstrap Icons
- **JavaScript**: 原生 JavaScript (ES6+)
- **CSS**: 自定义样式 + Bootstrap CSS

## 项目结构

```
NiceAdmin-Bootstrap/
├── assets/
│   ├── css/
│   │   └── style.css          # 自定义样式
│   ├── img/                   # 图片资源
│   │   ├── favicon.png
│   │   ├── logo.png
│   │   ├── profile-img.jpg
│   │   └── ...
│   ├── js/
│   │   └── main.js            # 公共 JavaScript 函数
│   └── vendor/
│       ├── bootstrap/         # Bootstrap 5 源码
│       │   └── css/
│       └── bootstrap-icons/   # Bootstrap 图标库
│           ├── bootstrap-icons.css
│           └── fonts/         # 字体文件
├── 50x.html                   # 错误页面模板
└── README.md
```

## 主要功能

- 📊 **仪表盘**: 包含销售统计、收入报表、客户数据等信息卡片
- 📱 **响应式布局**: 完美适配桌面端和移动端
- 🎨 **主题定制**: 支持自定义颜色和样式
- 🧭 **侧边栏导航**: 可折叠的侧边栏菜单
- 📋 **常用组件**: 表格、卡片、表单、提示信息等
- 🔔 **通知中心**: 消息和通知下拉菜单
- 👤 **用户资料**: 个人资料页面模板
- 📄 **错误页面**: 500 系列错误页面模板

## 快速开始

### 直接使用

1. 克隆或下载本项目
2. 在浏览器中打开 `index.html`（如需创建入口文件）
3. 参考 `assets/css/style.css` 中的样式进行二次开发

### 开发建议

1. 在项目中添加您的主页面（如 `index.html`）
2. 引用所需的 CSS 和 JS 文件
3. 根据需求修改侧边栏导航内容
4. 参考 Bootstrap 官方文档扩展功能

## 页面布局示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <title>管理后台</title>
    <!-- Bootstrap CSS -->
    <link href="assets/vendor/bootstrap/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons -->
    <link href="assets/vendor/bootstrap-icons/bootstrap-icons.css" rel="stylesheet">
    <!-- 自定义样式 -->
    <link href="assets/css/style.css" rel="stylesheet">
</head>
<body>
    <!-- 侧边栏 -->
    <aside class="sidebar">...</aside>
    
    <!-- 主内容区 -->
    <main id="main">
        <!-- 顶部导航 -->
        <header class="header">...</header>
        
        <!-- 页面内容 -->
        <div class="pagetitle">
            <h1>页面标题</h1>
        </div>
        
        <section class="section">
            <!-- 在此添加内容 -->
        </section>
    </main>
    
    <!-- JavaScript -->
    <script src="assets/js/main.js"></script>
</body>
</html>
```

## 核心样式说明

项目在 `assets/css/style.css` 中扩展了以下功能：

| 类名 | 说明 |
|------|------|
| `.pagetitle` | 页面标题区域 |
| `.list-card` | 列表卡片容器 |
| `.list-table` | 数据表格样式 |
| `.query-row` | 查询条件行 |
| `.action-btns` | 操作按钮组 |
| `.status-enable` | 启用状态 |
| `.status-disable` | 禁用状态 |

## JavaScript 工具函数

项目在 `assets/js/main.js` 中提供了以下工具函数：

- `createAlert()` - 创建提示信息
- `addQueryParam()` - URL 参数添加

## 浏览器支持

- Chrome (最新版本)
- Firefox (最新版本)
- Safari (最新版本)
- Edge (最新版本)

## 许可证

本项目基于 NiceAdmin 模板开发，仅供学习和参考使用。

## 相关链接

- [Bootstrap 官方文档](https://getbootstrap.com/docs/5.3/)
- [Bootstrap Icons](https://icons.getbootstrap.com/)
- [NiceAdmin 原始模板](https://bootstrapmade.com/nice-admin-bootstrap-admin-html-template/)