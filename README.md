# 接口自动化测试平台

一个功能强大的接口自动化测试平台，支持接口调试、参数管理、断言验证等功能，界面类似Postman。

## 功能特性

### 核心功能
- ✅ **接口调试**: 支持GET、POST、PUT、DELETE等多种HTTP方法
- ✅ **参数管理**: Params、Headers、Body（form-data、x-www-form-urlencoded、raw、binary）
- ✅ **认证方式**: Basic Auth、Bearer Token、API Key、OAuth 2.0
- ✅ **Cookie管理**: 支持自定义Cookie
- ✅ **前置操作**: 数据库操作、自定义脚本、发送请求、设置环境变量
- ✅ **后置操作**: 断言验证、参数提取（JSONPath、XPath、正则表达式）
- ✅ **响应查看**: 支持查看Body、Headers、Cookies、测试结果
- ✅ **接口保存**: 支持将接口保存到本地存储

### 技术栈
- **前端框架**: Vue 3
- **UI组件库**: Element Plus
- **HTTP客户端**: Axios
- **代码编辑器**: Monaco Editor
- **构建工具**: Vite

## 快速开始

### 1. 安装依赖
```bash
npm install
```

### 2. 启动开发服务器
```bash
npm run dev
```

服务器将在 `http://localhost:3000` 启动。

### 3. 构建生产版本
```bash
npm run build
```

### 4. 预览生产版本
```bash
npm run preview
```

## 使用指南

### 添加接口

1. **基本信息**
   - 选择HTTP方法（GET、POST、PUT、DELETE等）
   - 输入接口URL
   - 填写接口名称
   - 点击「发送」按钮调试接口
   - 点击「保存」按钮保存接口

2. **参数设置**
   - **Params**: 添加URL查询参数
   - **Headers**: 添加请求头
   - **Body**: 根据需要选择不同的Body类型
     - `none`: 无请求体
     - `form-data`: 表单数据
     - `x-www-form-urlencoded`: URL编码表单
     - `raw`: 原始数据（支持Text、JavaScript、JSON、HTML、XML）
     - `binary`: 二进制数据

3. **认证设置**
   - 选择认证类型并填写相应信息

4. **Cookie设置**
   - 添加自定义Cookie

5. **前置操作**
   - 支持多种前置操作类型：
     - **数据库操作**: 支持MySQL、PostgreSQL、MongoDB、Redis
     - **自定义脚本**: 支持Python、JavaScript脚本
     - **发送请求**: 发送前置请求
     - **设置环境变量**: 设置全局环境变量

6. **后置操作**
   - **断言**: 验证响应结果
     - 状态码断言
     - 响应时间断言
     - JSON字段断言
     - 包含文本断言
   - **提取参数**: 从响应中提取参数
     - JSONPath: 提取JSON数据
     - XPath: 提取XML数据
     - 正则表达式: 提取文本数据
     - Header: 提取响应头
     - Cookie: 提取Cookie

### 查看响应

- **Body**: 查看响应内容，支持JSON格式化
- **Headers**: 查看响应头
- **Cookies**: 查看响应Cookie
- **测试结果**: 查看断言和提取参数的结果

## 项目结构

```
api-automation-platform/
├── src/
│   ├── components/
│   │   └── AddApiPage.vue      # 添加接口页面组件
│   ├── App.vue                 # 主应用组件
│   └── main.js                 # 应用入口
├── index.html                  # HTML入口
├── vite.config.js              # Vite配置
├── package.json                # 项目配置
└── README.md                   # 项目说明
```

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge

## 许可证

MIT
