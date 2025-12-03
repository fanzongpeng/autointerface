# 接口自动化测试平台

一个功能强大的接口自动化测试平台，参考 Postman 的界面设计，提供完整的接口测试解决方案。

## 功能特性

### 1. 接口配置
- **请求方法**: 支持 GET、POST、PUT、DELETE、PATCH、HEAD、OPTIONS
- **URL 配置**: 支持动态 URL 和环境变量
- **参数管理**: Params 表格形式管理，支持启用/禁用、排序、批量操作
- **请求头**: Headers 管理，常用请求头快速选择
- **请求体**: 支持多种格式
  - Raw (Text/JSON/XML/HTML/JavaScript)
  - Form Data (支持文件上传)
  - x-www-form-urlencoded
  - Binary

### 2. 认证管理
- **Basic Auth**: 基础用户名密码认证
- **Bearer Token**: Token 认证
- **API Key**: 支持 Header/Query/Cookie 位置
- **Digest Auth**: 摘要认证
- **OAuth 1.0**: OAuth 1.0 协议支持
- **OAuth 2.0**: OAuth 2.0 协议支持

### 3. Cookie 管理
- 可视化 Cookie 编辑
- 支持域名、路径、过期时间等完整属性
- 导出/导入功能
- 启用/禁用控制

### 4. 前置操作 (Pre-request)
- **数据库操作**
  - 支持 MySQL、PostgreSQL、Oracle、SQL Server、MongoDB
  - 可视化数据库连接配置
  - SQL 查询编辑器
  - 查询结果保存到变量
- **自定义脚本**
  - 支持 Python/JavaScript
  - 丰富的 API 支持
  - 环境变量操作
  - HTTP 请求发送
  - 日志输出

### 5. 后置操作 (Post-request)
- **断言系统**
  - 响应状态码断言
  - 响应时间断言
  - 响应体断言 (支持 JSONPath)
  - 响应头断言
  - JSON Schema 验证
  - 多种比较操作符 (等于、不等于、包含、大于、小于、不为空)
- **参数提取**
  - JSONPath 提取
  - 正则表达式提取
  - XPath 提取
  - 响应头提取
  - 支持保存到环境变量/全局变量/测试变量
  - 默认值设置

### 6. 响应查看
- 实时响应状态码和响应时间
- 响应体格式化显示 (JSON 高亮)
- 响应头查看
- Cookies 查看
- 响应大小统计

### 7. 环境管理
- 多环境支持 (开发/测试/生产)
- 环境变量管理
- 快速环境切换

## 技术栈

- **前端框架**: Vue 3 (Composition API)
- **UI 组件库**: Element Plus
- **HTTP 客户端**: Axios
- **构建工具**: Vite
- **语言**: JavaScript/HTML/CSS

## 项目结构

```
autointerface/
├── src/
│   ├── components/
│   │   ├── AddApiPage.vue          # 主页面组件
│   │   └── tabs/
│   │       ├── ParamsTab.vue       # 参数标签页
│   │       ├── HeadersTab.vue      # 请求头标签页
│   │       ├── BodyTab.vue         # 请求体标签页
│   │       ├── AuthTab.vue         # 认证标签页
│   │       ├── CookiesTab.vue      # Cookie标签页
│   │       ├── PreRequestTab.vue   # 前置操作标签页
│   │       └── PostRequestTab.vue  # 后置操作标签页
│   ├── App.vue                     # 根组件
│   ├── main.js                     # 应用入口
│   └── style.css                   # 全局样式
├── index.html                       # HTML模板
├── vite.config.js                  # Vite配置
├── package.json                     # 项目配置
└── README.md                       # 项目文档
```

## 安装和运行

### 1. 安装依赖

```bash
npm install
```

### 2. 启动开发服务器

```bash
npm run dev
```

访问 http://localhost:3000 查看应用

### 3. 构建生产版本

```bash
npm run build
```

### 4. 预览生产版本

```bash
npm run preview
```

## 使用指南

### 创建新接口

1. 在左侧面板选择请求方法
2. 输入请求 URL
3. 根据需要配置 Params、Headers、Body
4. 配置认证信息 (如果需要)
5. 添加 Cookies (如果需要)
6. 设置前置操作 (数据库操作或自定义脚本)
7. 设置后置操作 (断言和参数提取)
8. 点击「发送」按钮调试接口
9. 在右侧面板查看响应结果

### 使用环境变量

1. 在顶部选择环境 (开发/测试/生产)
2. 在脚本中使用 `pm.environment.set()` 和 `pm.environment.get()` 操作变量
3. 在 URL 或参数中使用 `{{variable_name}}` 引用变量

### 数据库操作

1. 切换到「前置操作」->「数据库操作」
2. 启用数据库操作
3. 选择数据库类型
4. 填写连接信息
5. 编写 SQL 查询语句
6. 设置变量名保存查询结果

### 自定义脚本

1. 切换到「前置操作」->「自定义脚本」
2. 启用自定义脚本
3. 选择脚本语言 (Python/JavaScript)
4. 编写脚本代码
5. 可以使用内置 API 操作变量和发送请求

### 断言

1. 切换到「后置操作」->「断言」
2. 点击「添加断言」
3. 选择断言类型
4. 配置断言规则
5. 发送请求后自动执行断言

### 参数提取

1. 切换到「后置操作」->「参数提取」
2. 点击「添加提取器」
3. 选择提取类型
4. 配置提取规则
5. 提取的值会自动保存到指定位置

## 内置 API

### pm.environment
- `pm.environment.set(key, value)` - 设置环境变量
- `pm.environment.get(key)` - 获取环境变量
- `pm.environment.unset(key)` - 删除环境变量

### pm.globals
- `pm.globals.set(key, value)` - 设置全局变量
- `pm.globals.get(key)` - 获取全局变量
- `pm.globals.unset(key)` - 删除全局变量

### pm.sendRequest
```javascript
pm.sendRequest({
  url: 'https://api.example.com',
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: {
    mode: 'raw',
    raw: JSON.stringify({ key: 'value' })
  }
})
```

### console
- `console.log(message)` - 输出日志
- `console.error(message)` - 输出错误日志

## 工作流程

1. **接口设计**: 配置接口基本信息和参数
2. **前置处理**: 执行数据库操作或自定义脚本
3. **发送请求**: 发送 HTTP 请求到服务器
4. **后置处理**: 执行断言验证和参数提取
5. **结果查看**: 查看响应结果和执行日志
6. **报告生成**: 生成测试报告 (可扩展)
7. **自动化执行**: 集成到 CI/CD 流程 (可扩展)

## 扩展功能

平台设计具有良好的扩展性，可以轻松添加以下功能：

- 测试集合管理
- 测试报告生成
- Mock 服务
- 接口文档生成
- 团队协作功能
- 历史记录管理
- 性能测试
- 安全测试
- Docker 部署
- CI/CD 集成

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目。