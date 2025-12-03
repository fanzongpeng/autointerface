<template>
  <div class="add-api-page">
    <!-- 顶部导航栏 -->
    <div class="top-header">
      <div class="header-left">
        <el-button type="primary" icon="Search" @click="saveApi">保存</el-button>
        <el-button icon="Play" @click="debugApi">发送</el-button>
        <el-button icon="Save" @click="saveAs">另存为</el-button>
        <el-button icon="Delete" @click="deleteApi">删除</el-button>
      </div>
      <div class="header-right">
        <el-select v-model="selectedEnvironment" placeholder="选择环境" style="width: 150px">
          <el-option label="开发环境" value="dev" />
          <el-option label="测试环境" value="test" />
          <el-option label="生产环境" value="prod" />
        </el-select>
        <el-button icon="Setting">设置</el-button>
      </div>
    </div>

    <!-- 主要内容区域 -->
    <div class="main-content">
      <!-- 左侧配置面板 -->
      <div class="left-panel">
        <!-- 接口基本信息 -->
        <div class="api-info">
          <div class="method-selector">
            <el-select v-model="apiConfig.method" size="large" style="width: 120px">
              <el-option label="GET" value="GET" />
              <el-option label="POST" value="POST" />
              <el-option label="PUT" value="PUT" />
              <el-option label="DELETE" value="DELETE" />
              <el-option label="PATCH" value="PATCH" />
              <el-option label="HEAD" value="HEAD" />
              <el-option label="OPTIONS" value="OPTIONS" />
            </el-select>
          </div>
          <div class="url-input">
            <el-input
              v-model="apiConfig.url"
              placeholder="输入请求URL"
              size="large"
              clearable
            >
              <template #prefix>
                <span class="protocol">https://</span>
              </template>
            </el-input>
          </div>
        </div>

        <!-- 标签页 -->
        <el-tabs v-model="activeTab" type="card" @tab-click="handleTabClick">
          <el-tab-pane label="Params" name="params">
            <ParamsTab :params="apiConfig.params" @update:params="updateParams" />
          </el-tab-pane>
          <el-tab-pane label="Headers" name="headers">
            <HeadersTab :headers="apiConfig.headers" @update:headers="updateHeaders" />
          </el-tab-pane>
          <el-tab-pane label="Body" name="body">
            <BodyTab :body="apiConfig.body" @update:body="updateBody" />
          </el-tab-pane>
          <el-tab-pane label="Auth" name="auth">
            <AuthTab :auth="apiConfig.auth" @update:auth="updateAuth" />
          </el-tab-pane>
          <el-tab-pane label="Cookies" name="cookies">
            <CookiesTab :cookies="apiConfig.cookies" @update:cookies="updateCookies" />
          </el-tab-pane>
          <el-tab-pane label="前置操作" name="pre-request">
            <PreRequestTab :preRequest="apiConfig.preRequest" @update:preRequest="updatePreRequest" />
          </el-tab-pane>
          <el-tab-pane label="后置操作" name="post-request">
            <PostRequestTab :postRequest="apiConfig.postRequest" @update:postRequest="updatePostRequest" />
          </el-tab-pane>
        </el-tabs>
      </div>

      <!-- 右侧响应面板 -->
      <div class="right-panel">
        <div class="response-header">
          <span>响应</span>
          <el-button icon="Refresh" circle @click="clearResponse" />
        </div>
        <div class="response-content">
          <div v-if="responseData" class="response-result">
            <div class="response-meta">
              <span class="status-code" :class="getStatusClass(responseData.status)">
                {{ responseData.status }}
              </span>
              <span class="response-time">{{ responseData.time }}ms</span>
              <span class="response-size">{{ responseData.size }}B</span>
            </div>
            <el-tabs v-model="responseTab" type="border-card">
              <el-tab-pane label="Body" name="response-body">
                <div class="response-body">
                  <pre>{{ formatJson(responseData.body) }}</pre>
                </div>
              </el-tab-pane>
              <el-tab-pane label="Headers" name="response-headers">
                <div class="response-headers">
                  <div v-for="(value, key) in responseData.headers" :key="key" class="header-item">
                    <span class="header-key">{{ key }}:</span>
                    <span class="header-value">{{ value }}</span>
                  </div>
                </div>
              </el-tab-pane>
              <el-tab-pane label="Cookies" name="response-cookies">
                <div class="response-cookies">
                  <div v-if="responseData.cookies.length === 0" class="empty-text">
                    没有Cookies
                  </div>
                  <div v-else v-for="cookie in responseData.cookies" :key="cookie.name" class="cookie-item">
                    <span class="cookie-name">{{ cookie.name }}</span>
                    <span class="cookie-value">{{ cookie.value }}</span>
                  </div>
                </div>
              </el-tab-pane>
            </el-tabs>
          </div>
          <div v-else class="empty-response">
            <el-empty description="发送请求后查看响应结果" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import axios from 'axios'
import ParamsTab from './tabs/ParamsTab.vue'
import HeadersTab from './tabs/HeadersTab.vue'
import BodyTab from './tabs/BodyTab.vue'
import AuthTab from './tabs/AuthTab.vue'
import CookiesTab from './tabs/CookiesTab.vue'
import PreRequestTab from './tabs/PreRequestTab.vue'
import PostRequestTab from './tabs/PostRequestTab.vue'

// 状态管理
const activeTab = ref('params')
const responseTab = ref('response-body')
const selectedEnvironment = ref('dev')

// 接口配置
const apiConfig = reactive({
  method: 'GET',
  url: '',
  params: [],
  headers: [],
  body: {
    type: 'none',
    raw: '',
    formData: [],
    urlEncoded: [],
    binary: null
  },
  auth: {
    type: 'none',
    basic: { username: '', password: '' },
    bearer: { token: '' },
    apiKey: { key: '', value: '', in: 'header' }
  },
  cookies: [],
  preRequest: {
    database: {
      enabled: false,
      host: '',
      port: '',
      username: '',
      password: '',
      database: '',
      query: ''
    },
    script: {
      enabled: false,
      code: ''
    }
  },
  postRequest: {
    assertions: [],
    extractors: []
  }
})

// 响应数据
const responseData = ref(null)

// 更新参数
const updateParams = (newParams) => {
  apiConfig.params = newParams
}

const updateHeaders = (newHeaders) => {
  apiConfig.headers = newHeaders
}

const updateBody = (newBody) => {
  apiConfig.body = newBody
}

const updateAuth = (newAuth) => {
  apiConfig.auth = newAuth
}

const updateCookies = (newCookies) => {
  apiConfig.cookies = newCookies
}

const updatePreRequest = (newPreRequest) => {
  apiConfig.preRequest = newPreRequest
}

const updatePostRequest = (newPostRequest) => {
  apiConfig.postRequest = newPostRequest
}

// 标签页切换
const handleTabClick = (tab) => {
  console.log('切换到标签页:', tab.name)
}

// 调试接口
const debugApi = async () => {
  try {
    const startTime = Date.now()
    
    // 构建请求配置
    const config = {
      method: apiConfig.method,
      url: apiConfig.url,
      params: Object.fromEntries(apiConfig.params.filter(p => p.enabled).map(p => [p.key, p.value])),
      headers: Object.fromEntries(apiConfig.headers.filter(h => h.enabled).map(h => [h.key, h.value])),
      timeout: 30000
    }

    // 添加认证信息
    if (apiConfig.auth.type === 'basic') {
      config.auth = {
        username: apiConfig.auth.basic.username,
        password: apiConfig.auth.basic.password
      }
    } else if (apiConfig.auth.type === 'bearer') {
      config.headers.Authorization = `Bearer ${apiConfig.auth.bearer.token}`
    } else if (apiConfig.auth.type === 'apiKey') {
      const { key, value, in: inType } = apiConfig.auth.apiKey
      if (inType === 'header') {
        config.headers[key] = value
      } else if (inType === 'query') {
        config.params[key] = value
      }
    }

    // 添加请求体
    if (apiConfig.body.type === 'raw') {
      config.data = apiConfig.body.raw
    } else if (apiConfig.body.type === 'form-data') {
      const formData = new FormData()
      apiConfig.body.formData.forEach(item => {
        if (item.enabled) {
          formData.append(item.key, item.value)
        }
      })
      config.data = formData
    } else if (apiConfig.body.type === 'urlencoded') {
      config.data = Object.fromEntries(apiConfig.body.urlEncoded.filter(item => item.enabled).map(item => [item.key, item.value]))
    }

    // 发送请求
    const response = await axios(config)
    const endTime = Date.now()

    // 处理响应
    responseData.value = {
      status: response.status,
      statusText: response.statusText,
      time: endTime - startTime,
      size: JSON.stringify(response.data).length,
      headers: response.headers,
      cookies: response.headers['set-cookie'] || [],
      body: response.data
    }

    // 执行后置操作
    executePostRequest(response.data)

  } catch (error) {
    console.error('请求错误:', error)
    if (error.response) {
      responseData.value = {
        status: error.response.status,
        statusText: error.response.statusText,
        time: 0,
        size: JSON.stringify(error.response.data).length,
        headers: error.response.headers,
        cookies: error.response.headers['set-cookie'] || [],
        body: error.response.data
      }
    } else {
      responseData.value = {
        status: 0,
        statusText: error.message,
        time: 0,
        size: 0,
        headers: {},
        cookies: [],
        body: { error: error.message }
      }
    }
  }
}

// 执行后置操作
const executePostRequest = (responseBody) => {
  // 执行断言
  apiConfig.postRequest.assertions.forEach(assertion => {
    if (assertion.enabled) {
      try {
        const actual = getValueByPath(responseBody, assertion.actual)
        const expected = assertion.expected
        let result = false

        switch (assertion.operator) {
          case 'equals':
            result = actual === expected
            break
          case 'notEquals':
            result = actual !== expected
            break
          case 'contains':
            result = String(actual).includes(expected)
            break
          case 'greaterThan':
            result = Number(actual) > Number(expected)
            break
          case 'lessThan':
            result = Number(actual) < Number(expected)
            break
          case 'notNull':
            result = actual !== null && actual !== undefined
            break
        }

        console.log(`断言 ${assertion.description}:`, result ? '通过' : '失败')
      } catch (e) {
        console.error('断言执行错误:', e)
      }
    }
  })

  // 执行参数提取
  apiConfig.postRequest.extractors.forEach(extractor => {
    if (extractor.enabled) {
      try {
        const value = getValueByPath(responseBody, extractor.source)
        if (value !== undefined) {
          console.log(`提取参数 ${extractor.variableName}:`, value)
          // 这里可以将提取的值保存到环境变量
        }
      } catch (e) {
        console.error('参数提取错误:', e)
      }
    }
  })
}

// 根据路径获取值（支持JSONPath）
const getValueByPath = (obj, path) => {
  try {
    // 简单的JSONPath实现
    if (!path || path === '$') return obj
    
    const paths = path.replace(/^\$\./, '').split('.')
    let result = obj
    
    for (const p of paths) {
      if (result === undefined || result === null) return undefined
      if (p.includes('[')) {
        const [key, indexStr] = p.split('[')
        const index = parseInt(indexStr.replace(']', ''))
        result = result[key]?.[index]
      } else {
        result = result[p]
      }
    }
    
    return result
  } catch (e) {
    console.error('路径解析错误:', e)
    return undefined
  }
}

// 格式化JSON
const formatJson = (data) => {
  return JSON.stringify(data, null, 2)
}

// 获取状态码样式
const getStatusClass = (status) => {
  if (status >= 200 && status < 300) return 'success'
  if (status >= 300 && status < 400) return 'redirect'
  if (status >= 400 && status < 500) return 'client-error'
  if (status >= 500) return 'server-error'
  return 'unknown'
}

// 保存接口
const saveApi = () => {
  console.log('保存接口:', apiConfig)
  ElMessage.success('接口保存成功')
}

// 另存为
const saveAs = () => {
  console.log('另存为接口')
}

// 删除接口
const deleteApi = () => {
  ElMessageBox.confirm('确定要删除这个接口吗?', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    ElMessage.success('删除成功')
  }).catch(() => {
    ElMessage.info('已取消删除')
  })
}

// 清空响应
const clearResponse = () => {
  responseData.value = null
}
</script>

<style scoped>
.add-api-page {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f5f7fa;
}

/* 顶部导航栏 */
.top-header {
  height: 50px;
  background: #fff;
  border-bottom: 1px solid #e4e7ed;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.header-left,
.header-right {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* 主要内容区域 */
.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
}

/* 左侧配置面板 */
.left-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 20px;
  overflow-y: auto;
}

/* 接口基本信息 */
.api-info {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.method-selector {
  flex-shrink: 0;
}

.url-input {
  flex: 1;
}

.protocol {
  color: #909399;
  margin-right: 5px;
}

/* 右侧响应面板 */
.right-panel {
  width: 500px;
  background: #fff;
  border-left: 1px solid #e4e7ed;
  display: flex;
  flex-direction: column;
}

.response-header {
  height: 50px;
  border-bottom: 1px solid #e4e7ed;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  font-weight: 600;
}

.response-content {
  flex: 1;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.response-result {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.response-meta {
  padding: 15px 20px;
  background: #fafafa;
  border-bottom: 1px solid #e4e7ed;
  display: flex;
  gap: 20px;
}

.status-code {
  padding: 2px 8px;
  border-radius: 4px;
  font-weight: 600;
}

.status-code.success {
  background: #f0f9ff;
  color: #409eff;
}

.status-code.redirect {
  background: #fdf6ec;
  color: #e6a23c;
}

.status-code.client-error {
  background: #fef0f0;
  color: #f56c6c;
}

.status-code.server-error {
  background: #fef0f0;
  color: #f56c6c;
}

.response-time,
.response-size {
  color: #606266;
}

.response-body,
.response-headers,
.response-cookies {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  font-family: 'Courier New', monospace;
  font-size: 13px;
}

.response-body pre {
  margin: 0;
  white-space: pre-wrap;
  word-wrap: break-word;
}

.header-item,
.cookie-item {
  margin-bottom: 8px;
  padding: 8px;
  background: #fafafa;
  border-radius: 4px;
}

.header-key,
.cookie-name {
  font-weight: 600;
  color: #409eff;
}

.header-value,
.cookie-value {
  margin-left: 5px;
  color: #606266;
}

.empty-response {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.empty-text {
  color: #909399;
  text-align: center;
  padding: 20px;
}
</style>