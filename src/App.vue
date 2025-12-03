<template>
  <div class="api-test-platform">
    <div class="header">
      <h1>接口自动化测试平台</h1>
    </div>
    
    <div class="main-content">
      <!-- 左侧导航 -->
      <div class="sidebar">
        <el-button type="primary" @click="showAddApiDialogBox">+ 新建接口</el-button>
        <div class="api-list">
          <div v-for="api in apiList" :key="api.id" class="api-item" @click="selectApi(api)">
            <span>{{ api.name }}</span>
          </div>
        </div>
      </div>

      <!-- 右侧编辑区域 -->
      <div class="edit-area">
        <div v-if="selectedApi" class="api-editor">
          <!-- 接口基本信息 -->
          <div class="api-header">
            <el-input v-model="selectedApi.name" placeholder="接口名称" class="api-name" />
            <div class="method-url">
              <el-select v-model="selectedApi.method" class="method-select">
                <el-option label="GET" value="GET" />
                <el-option label="POST" value="POST" />
                <el-option label="PUT" value="PUT" />
                <el-option label="DELETE" value="DELETE" />
              </el-select>
              <el-input v-model="selectedApi.url" placeholder="请求URL" class="url-input" />
            </div>
          </div>

          <!-- 标签页 -->
          <el-tabs v-model="activeTabValue" class="api-tabs">
            <!-- Params -->
            <el-tab-pane label="Params" name="params">
              <div class="key-value-table">
                <el-button type="success" size="small" @click="addParam">+ 添加</el-button>
                <el-table :data="selectedApi.params" border style="width: 100%; margin-top: 10px">
                  <el-table-column prop="key" label="参数名" width="200">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.params[$index].key" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column prop="value" label="参数值" width="200">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.params[$index].value" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column prop="description" label="描述">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.params[$index].description" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column label="操作" width="100">
                    <template #default="{ row, $index }">
                      <el-button type="danger" size="small" @click="removeParam($index)">删除</el-button>
                    </template>
                  </el-table-column>
                </el-table>
              </div>
            </el-tab-pane>

            <!-- Headers -->
            <el-tab-pane label="Headers" name="headers">
              <div class="key-value-table">
                <el-button type="success" size="small" @click="addHeader">+ 添加</el-button>
                <el-table :data="selectedApi.headers" border style="width: 100%; margin-top: 10px">
                  <el-table-column prop="key" label="参数名" width="200">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.headers[$index].key" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column prop="value" label="参数值" width="200">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.headers[$index].value" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column prop="description" label="描述">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.headers[$index].description" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column label="操作" width="100">
                    <template #default="{ row, $index }">
                      <el-button type="danger" size="small" @click="removeHeader($index)">删除</el-button>
                    </template>
                  </el-table-column>
                </el-table>
              </div>
            </el-tab-pane>

            <!-- Body -->
            <el-tab-pane label="Body" name="body">
              <div class="body-content">
                <el-select v-model="selectedApi.bodyType" class="body-type-select" style="margin-bottom: 10px">
                  <el-option label="JSON" value="json" />
                  <el-option label="Form Data" value="formdata" />
                  <el-option label="x-www-form-urlencoded" value="urlencoded" />
                  <el-option label="Raw" value="raw" />
                  <el-option label="Binary" value="binary" />
                </el-select>
                
                <el-input v-model="selectedApi.body" type="textarea" :rows="10" placeholder="请输入请求体内容" />
              </div>
            </el-tab-pane>

            <!-- Auth -->
            <el-tab-pane label="Auth" name="auth">
              <div class="auth-content">
                <el-select v-model="selectedApi.authType" class="auth-type-select" style="margin-bottom: 10px">
                  <el-option label="None" value="none" />
                  <el-option label="Basic Auth" value="basic" />
                  <el-option label="Bearer Token" value="bearer" />
                  <el-option label="API Key" value="apikey" />
                </el-select>
                
                <div v-if="selectedApi.authType === 'basic'">
                  <el-input v-model="selectedApi.authUsername" placeholder="用户名" style="margin-bottom: 10px" />
                  <el-input v-model="selectedApi.authPassword" placeholder="密码" type="password" />
                </div>
                
                <div v-if="selectedApi.authType === 'bearer'">
                  <el-input v-model="selectedApi.authToken" placeholder="Token" />
                </div>
                
                <div v-if="selectedApi.authType === 'apikey'">
                  <el-input v-model="selectedApi.authApiKey" placeholder="API Key" style="margin-bottom: 10px" />
                  <el-input v-model="selectedApi.authApiKeyLocation" placeholder="Location (header/query)" />
                </div>
              </div>
            </el-tab-pane>

            <!-- Cookies -->
            <el-tab-pane label="Cookies" name="cookies">
              <div class="key-value-table">
                <el-button type="success" size="small" @click="addCookie">+ 添加</el-button>
                <el-table :data="selectedApi.cookies" border style="width: 100%; margin-top: 10px">
                  <el-table-column prop="key" label="Cookie名" width="200">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.cookies[$index].key" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column prop="value" label="Cookie值" width="200">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.cookies[$index].value" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column prop="description" label="描述">
                    <template #default="{ row, $index }">
                      <el-input v-model="selectedApi.cookies[$index].description" size="small" />
                    </template>
                  </el-table-column>
                  <el-table-column label="操作" width="100">
                    <template #default="{ row, $index }">
                      <el-button type="danger" size="small" @click="removeCookie($index)">删除</el-button>
                    </template>
                  </el-table-column>
                </el-table>
              </div>
            </el-tab-pane>

            <!-- 前置操作 -->
            <el-tab-pane label="前置操作" name="preactions">
              <div class="preactions-content">
                <el-button type="success" size="small" @click="addPreAction">+ 添加</el-button>
                <div v-for="(action, index) in selectedApi.preActions" :key="index" class="action-item" style="margin-top: 10px">
                  <el-select v-model="action.type" class="action-type-select" style="margin-bottom: 10px">
                    <el-option label="数据库操作" value="database" />
                    <el-option label="Python脚本" value="python" />
                  </el-select>
                  
                  <div v-if="action.type === 'database'">
                    <el-input v-model="action.connection" placeholder="数据库连接字符串" style="margin-bottom: 10px" />
                    <el-input v-model="action.query" type="textarea" :rows="5" placeholder="SQL查询语句" />
                  </div>
                  
                  <div v-if="action.type === 'python'">
                    <el-input v-model="action.script" type="textarea" :rows="10" placeholder="Python脚本内容" />
                  </div>
                  
                  <el-button type="danger" size="small" @click="removePreAction(index)">删除</el-button>
                </div>
              </div>
            </el-tab-pane>

            <!-- 后置操作 -->
            <el-tab-pane label="后置操作" name="postactions">
              <div class="postactions-content">
                <el-button type="success" size="small" @click="addPostAction">+ 添加</el-button>
                <div v-for="(action, index) in selectedApi.postActions" :key="index" class="action-item" style="margin-top: 10px">
                  <el-select v-model="action.type" class="action-type-select" style="margin-bottom: 10px">
                    <el-option label="断言" value="assert" />
                    <el-option label="参数提取" value="extract" />
                  </el-select>
                  
                  <div v-if="action.type === 'assert'">
                    <el-input v-model="action.expression" placeholder="断言表达式" style="margin-bottom: 10px" />
                    <el-input v-model="action.expectedValue" placeholder="期望的值" />
                  </div>
                  
                  <div v-if="action.type === 'extract'">
                    <el-select v-model="action.extractType" class="extract-type-select" style="margin-bottom: 10px">
                      <el-option label="JSONPath" value="jsonpath" />
                      <el-option label="XPath" value="xpath" />
                      <el-option label="正则表达式" value="regex" />
                    </el-select>
                    <el-input v-model="action.extractExpression" placeholder="提取表达式" style="margin-bottom: 10px" />
                    <el-input v-model="action.paramName" placeholder="参数名（用于后续接口调用）" />
                  </div>
                  
                  <el-button type="danger" size="small" @click="removePostAction(index)">删除</el-button>
                </div>
              </div>
            </el-tab-pane>
          </el-tabs>

          <!-- 操作按钮 -->
          <div class="api-actions">
            <el-button type="primary" @click="sendRequest">发送</el-button>
            <el-button @click="saveApi">保存</el-button>
            <el-button type="warning" @click="clearResponse">清除</el-button>
          </div>

          <!-- 响应区域 -->
          <div class="response-area">
            <h3>响应结果</h3>
            <el-input v-model="response.body" type="textarea" :rows="10" readonly />
          </div>
        </div>

        <div v-else class="empty-state">
          <p>请选择或创建一个接口</p>
        </div>
      </div>
    </div>

    <!-- 新建接口对话框 -->
    <el-dialog :visible="showAddApiDialog" @update:visible="showAddApiDialog = $event" title="新建接口" @close="resetNewApi">
      <el-form :model="newApi" label-width="80px">
        <el-form-item label="接口名称">
          <el-input v-model="newApi.name" placeholder="请输入接口名称" />
        </el-form-item>
        <el-form-item label="请求方法">
          <el-select v-model="newApi.method" placeholder="请选择请求方法">
            <el-option label="GET" value="GET" />
            <el-option label="POST" value="POST" />
          </el-select>
        </el-form-item>
        <el-form-item label="请求URL">
          <el-input v-model="newApi.url" placeholder="请输入请求URL" />
        </el-form-item>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showAddApiDialog = false">取消</el-button>
          <el-button type="primary" @click="createApi">确定</el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import axios from 'axios'

// 状态管理
const apiList = ref([])
const selectedApi = ref(null)
const showAddApiDialog = ref(false)
const activeTabValue = ref('params')

// 显示新建接口对话框
const showAddApiDialogBox = () => {
  showAddApiDialog.value = true
}

// 新建接口表单
const newApi = reactive({
  name: '',
  method: 'GET',
  url: ''
})

// 响应结果
const response = reactive({
  body: ''
})

// 初始化数据
const initData = () => {
  // 从本地存储加载数据
  const savedData = localStorage.getItem('apiTestPlatformData')
  if (savedData) {
    apiList.value = JSON.parse(savedData)
  }
}

// 保存数据到本地存储
const saveData = () => {
  localStorage.setItem('apiTestPlatformData', JSON.stringify(apiList.value))
}

// 新建接口
const createApi = () => {
  if (!newApi.name || !newApi.url) {
    ElMessage.warning('请填写接口名称和URL')
    return
  }

  const api = {
    id: Date.now(),
    name: newApi.name,
    method: newApi.method,
    url: newApi.url,
    params: [],
    headers: [],
    bodyType: 'json',
    body: '',
    authType: 'none',
    authUsername: '',
    authPassword: '',
    authToken: '',
    authApiKey: '',
    authApiKeyLocation: 'header',
    cookies: [],
    preActions: [],
    postActions: []
  }

  apiList.value.push(api)
  saveData()
  showAddApiDialog.value = false
  resetNewApi()
  ElMessage.success('接口创建成功')
}

// 重置新建接口表单
const resetNewApi = () => {
  newApi.name = ''
  newApi.method = 'GET'
  newApi.url = ''
}

// 选择接口
const selectApi = (api) => {
  // 深拷贝对象，避免直接修改原数据
  selectedApi.value = JSON.parse(JSON.stringify(api))
}

// 保存接口
const saveApi = () => {
  if (!selectedApi.value) return

  const index = apiList.value.findIndex(item => item.id === selectedApi.value.id)
  if (index !== -1) {
    apiList.value[index] = selectedApi.value
    saveData()
    ElMessage.success('接口保存成功')
  }
}

// 添加参数
const addParam = () => {
  if (!selectedApi.value) return
  
  selectedApi.value.params.push({
    key: '',
    value: '',
    description: ''
  })
}

// 删除参数
const removeParam = (index) => {
  if (!selectedApi.value) return
  
  selectedApi.value.params.splice(index, 1)
}

// 添加请求头
const addHeader = () => {
  if (!selectedApi.value) return
  
  selectedApi.value.headers.push({
    key: '',
    value: '',
    description: ''
  })
}

// 删除请求头
const removeHeader = (index) => {
  if (!selectedApi.value) return
  
  selectedApi.value.headers.splice(index, 1)
}

// 添加Cookie
const addCookie = () => {
  if (!selectedApi.value) return
  
  selectedApi.value.cookies.push({
    key: '',
    value: '',
    description: ''
  })
}

// 删除Cookie
const removeCookie = (index) => {
  if (!selectedApi.value) return
  
  selectedApi.value.cookies.splice(index, 1)
}

// 添加前置操作
const addPreAction = () => {
  if (!selectedApi.value) return
  
  selectedApi.value.preActions.push({
    type: 'database',
    connection: '',
    query: '',
    script: ''
  })
}

// 删除前置操作
const removePreAction = (index) => {
  if (!selectedApi.value) return
  
  selectedApi.value.preActions.splice(index, 1)
}

// 添加后置操作
const addPostAction = () => {
  if (!selectedApi.value) return
  
  selectedApi.value.postActions.push({
    type: 'assert',
    expression: '',
    expectedValue: '',
    extractType: 'jsonpath',
    extractExpression: '',
    paramName: ''
  })
}

// 删除后置操作
const removePostAction = (index) => {
  if (!selectedApi.value) return
  
  selectedApi.value.postActions.splice(index, 1)
}

// 发送请求
const sendRequest = async () => {
  if (!selectedApi.value || !selectedApi.value.url) {
    ElMessage.warning('请填写请求URL')
    return
  }

  try {
    // 构建请求配置
    const config = {
      method: selectedApi.value.method,
      url: selectedApi.value.url,
      params: {},
      headers: {},
      data: null
    }

    // 处理Params
    selectedApi.value.params.forEach(param => {
      if (param.key) {
        config.params[param.key] = param.value
      }
    })

    // 处理Headers
    selectedApi.value.headers.forEach(header => {
      if (header.key) {
        config.headers[header.key] = header.value
      }
    })

    // 处理Auth
    if (selectedApi.value.authType === 'basic') {
      config.headers['Authorization'] = 'Basic ' + btoa(selectedApi.value.authUsername + ':' + selectedApi.value.authPassword)
    } else if (selectedApi.value.authType === 'bearer') {
      config.headers['Authorization'] = 'Bearer ' + selectedApi.value.authToken
    } else if (selectedApi.value.authType === 'apikey') {
      if (selectedApi.value.authApiKeyLocation === 'header') {
        config.headers[selectedApi.value.authApiKey] = selectedApi.value.authApiKeyValue
      } else if (selectedApi.value.authApiKeyLocation === 'query') {
        config.params[selectedApi.value.authApiKey] = selectedApi.value.authApiKeyValue
      }
    }

    // 处理Body
    if (selectedApi.value.body) {
      if (selectedApi.value.bodyType === 'json') {
        config.headers['Content-Type'] = 'application/json'
        config.data = JSON.parse(selectedApi.value.body)
      } else if (selectedApi.value.bodyType === 'formdata') {
        // 需要使用FormData对象
        const formData = new FormData()
        // 这里需要解析用户输入的formdata内容，暂时简化处理
        config.data = selectedApi.value.body
      } else if (selectedApi.value.bodyType === 'urlencoded') {
        config.headers['Content-Type'] = 'application/x-www-form-urlencoded'
        config.data = selectedApi.value.body
      } else if (selectedApi.value.bodyType === 'raw') {
        config.data = selectedApi.value.body
      }
    }

    // 处理Cookies
    if (selectedApi.value.cookies.length > 0) {
      const cookies = selectedApi.value.cookies.map(cookie => `${cookie.key}=${cookie.value}`).join('; ')
      config.headers['Cookie'] = cookies
    }

    // 执行前置操作
    if (selectedApi.value.preActions.length > 0) {
      for (const action of selectedApi.value.preActions) {
        if (action.type === 'database') {
          // 这里应该执行数据库操作，暂时简化处理
          console.log('执行数据库操作:', action)
        } else if (action.type === 'python') {
          // 这里应该执行Python脚本，暂时简化处理
          console.log('执行Python脚本:', action)
        }
      }
    }

    // 发送请求
    const axiosResponse = await axios(config)

    // 处理响应结果
    response.body = JSON.stringify(axiosResponse.data, null, 2)

    // 执行后置操作
    if (selectedApi.value.postActions.length > 0) {
      for (const action of selectedApi.value.postActions) {
        if (action.type === 'assert') {
          // 这里应该执行断言操作，暂时简化处理
          console.log('执行断言:', action)
        } else if (action.type === 'extract') {
          // 这里应该执行参数提取操作，暂时简化处理
          console.log('执行参数提取:', action)
        }
      }
    }

    ElMessage.success('请求发送成功')
  } catch (error) {
    console.error('请求错误:', error)
    if (error.response) {
      response.body = JSON.stringify(error.response.data, null, 2)
    } else {
      response.body = error.message
    }
    ElMessage.error('请求发送失败')
  }
}

// 清除响应
const clearResponse = () => {
  response.body = ''
}

// 初始化
initData()
</script>

<style scoped>
.api-test-platform {
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background-color: #1890ff;
  color: white;
  padding: 10px 20px;
  display: flex;
  align-items: center;
}

.header h1 {
  margin: 0;
  font-size: 20px;
}

.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
}

.sidebar {
  width: 250px;
  background-color: #f0f2f5;
  padding: 10px;
  overflow-y: auto;
}

.sidebar .api-list {
  margin-top: 10px;
}

.sidebar .api-item {
  padding: 8px 12px;
  margin-bottom: 5px;
  background-color: white;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.sidebar .api-item:hover {
  background-color: #e6f7ff;
  border-left: 4px solid #1890ff;
}

.edit-area {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
}

.empty-state {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
  font-size: 18px;
  color: #909399;
}

.api-editor {
  width: 100%;
}

.api-header {
  margin-bottom: 20px;
}

.api-name {
  width: 300px;
  margin-bottom: 10px;
}

.method-url {
  display: flex;
  align-items: center;
  gap: 10px;
}

.method-select {
  width: 120px;
}

.url-input {
  flex: 1;
}

.api-tabs {
  margin-bottom: 20px;
}

.key-value-table {
  width: 100%;
}

.body-content,
.auth-content,
.preactions-content,
.postactions-content {
  width: 100%;
}

.body-type-select,
.auth-type-select,
.action-type-select,
.extract-type-select {
  width: 200px;
}

.api-actions {
  margin-bottom: 20px;
}

.api-actions button {
  margin-right: 10px;
}

.response-area {
  width: 100%;
}

.response-area h3 {
  margin: 0 0 10px 0;
}
</style>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>