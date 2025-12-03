<template>
  <div class="add-api-page">
    <!-- 接口基本信息 -->
    <el-card class="api-info-card" shadow="hover">
      <div class="api-info">
        <el-select v-model="apiInfo.method" class="method-select" @change="updateMethod">
          <el-option label="GET" value="GET" />
          <el-option label="POST" value="POST" />
          <el-option label="PUT" value="PUT" />
          <el-option label="DELETE" value="DELETE" />
          <el-option label="PATCH" value="PATCH" />
          <el-option label="OPTIONS" value="OPTIONS" />
          <el-option label="HEAD" value="HEAD" />
        </el-select>
        <el-input
          v-model="apiInfo.url"
          class="url-input"
          placeholder="输入接口地址 (例如: https://api.example.com/users)"
          prefix-icon="Link"
        />
        <el-input
          v-model="apiInfo.name"
          class="name-input"
          placeholder="接口名称"
          prefix-icon="Document"
        />
        <el-button type="primary" icon="Play" @click="sendRequest" class="send-btn">
          发送
        </el-button>
        <el-button type="success" icon="Check" @click="saveApi" class="save-btn">
          保存
        </el-button>
      </div>
    </el-card>

    <!-- 标签页 -->
    <el-tabs v-model="activeTab" class="api-tabs">
      <!-- Params -->
      <el-tab-pane label="Params" name="params">
        <div class="tab-content">
          <el-button type="primary" icon="Plus" @click="addParam" size="small" class="add-btn">
            添加参数
          </el-button>
          <el-table
            :data="apiInfo.params"
            border
            stripe
            style="margin-top: 10px"
            max-height="400"
          >
            <el-table-column prop="key" label="参数名" min-width="150">
              <template #default="scope">
                <el-input v-model="scope.row.key" placeholder="参数名" />
              </template>
            </el-table-column>
            <el-table-column prop="value" label="参数值" min-width="150">
              <template #default="scope">
                <el-input v-model="scope.row.value" placeholder="参数值" />
              </template>
            </el-table-column>
            <el-table-column prop="description" label="描述" min-width="200">
              <template #default="scope">
                <el-input v-model="scope.row.description" placeholder="描述" />
              </template>
            </el-table-column>
            <el-table-column label="操作" width="120" fixed="right">
              <template #default="scope">
                <el-button type="danger" icon="Delete" size="small" @click="removeParam(scope.$index)">
                  删除
                </el-button>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

      <!-- Headers -->
      <el-tab-pane label="Headers" name="headers">
        <div class="tab-content">
          <el-button type="primary" icon="Plus" @click="addHeader" size="small" class="add-btn">
            添加Header
          </el-button>
          <el-table
            :data="apiInfo.headers"
            border
            stripe
            style="margin-top: 10px"
            max-height="400"
          >
            <el-table-column prop="key" label="Header名" min-width="150">
              <template #default="scope">
                <el-input v-model="scope.row.key" placeholder="Header名" />
              </template>
            </el-table-column>
            <el-table-column prop="value" label="Header值" min-width="150">
              <template #default="scope">
                <el-input v-model="scope.row.value" placeholder="Header值" />
              </template>
            </el-table-column>
            <el-table-column prop="description" label="描述" min-width="200">
              <template #default="scope">
                <el-input v-model="scope.row.description" placeholder="描述" />
              </template>
            </el-table-column>
            <el-table-column label="操作" width="120" fixed="right">
              <template #default="scope">
                <el-button type="danger" icon="Delete" size="small" @click="removeHeader(scope.$index)">
                  删除
                </el-button>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

      <!-- Body -->
      <el-tab-pane label="Body" name="body">
        <div class="tab-content">
          <el-select v-model="apiInfo.bodyType" class="body-type-select" style="margin-bottom: 10px">
            <el-option label="none" value="none" />
            <el-option label="form-data" value="form-data" />
            <el-option label="x-www-form-urlencoded" value="x-www-form-urlencoded" />
            <el-option label="raw" value="raw" />
            <el-option label="binary" value="binary" />
          </el-select>

          <!-- Form Data -->
          <div v-if="apiInfo.bodyType === 'form-data'">
            <el-button type="primary" icon="Plus" @click="addFormData" size="small" class="add-btn">
              添加字段
            </el-button>
            <el-table
              :data="apiInfo.formData"
              border
              stripe
              style="margin-top: 10px"
              max-height="400"
            >
              <el-table-column prop="key" label="字段名" min-width="150">
                <template #default="scope">
                  <el-input v-model="scope.row.key" placeholder="字段名" />
                </template>
              </el-table-column>
              <el-table-column prop="value" label="字段值" min-width="150">
                <template #default="scope">
                  <el-input v-model="scope.row.value" placeholder="字段值" />
                </template>
              </el-table-column>
              <el-table-column prop="type" label="类型" width="120">
                <template #default="scope">
                  <el-select v-model="scope.row.type">
                    <el-option label="text" value="text" />
                    <el-option label="file" value="file" />
                  </el-select>
                </template>
              </el-table-column>
              <el-table-column label="操作" width="120" fixed="right">
                <template #default="scope">
                  <el-button type="danger" icon="Delete" size="small" @click="removeFormData(scope.$index)">
                    删除
                  </el-button>
                </template>
              </el-table-column>
            </el-table>
          </div>

          <!-- x-www-form-urlencoded -->
          <div v-else-if="apiInfo.bodyType === 'x-www-form-urlencoded'">
            <el-button type="primary" icon="Plus" @click="addUrlEncoded" size="small" class="add-btn">
              添加字段
            </el-button>
            <el-table
              :data="apiInfo.urlEncoded"
              border
              stripe
              style="margin-top: 10px"
              max-height="400"
            >
              <el-table-column prop="key" label="字段名" min-width="150">
                <template #default="scope">
                  <el-input v-model="scope.row.key" placeholder="字段名" />
                </template>
              </el-table-column>
              <el-table-column prop="value" label="字段值" min-width="150">
                <template #default="scope">
                  <el-input v-model="scope.row.value" placeholder="字段值" />
                </template>
              </el-table-column>
              <el-table-column label="操作" width="120" fixed="right">
                <template #default="scope">
                  <el-button type="danger" icon="Delete" size="small" @click="removeUrlEncoded(scope.$index)">
                    删除
                  </el-button>
                </template>
              </el-table-column>
            </el-table>
          </div>

          <!-- Raw -->
          <div v-else-if="apiInfo.bodyType === 'raw'">
            <el-select v-model="apiInfo.rawType" class="raw-type-select" style="margin-bottom: 10px">
              <el-option label="Text" value="text" />
              <el-option label="JavaScript" value="javascript" />
              <el-option label="JSON" value="json" />
              <el-option label="HTML" value="html" />
              <el-option label="XML" value="xml" />
            </el-select>
            <textarea
              v-model="apiInfo.rawBody"
              class="raw-textarea"
              placeholder="输入请求体内容"
            />
          </div>
        </div>
      </el-tab-pane>

      <!-- Auth -->
      <el-tab-pane label="Auth" name="auth">
        <div class="tab-content">
          <el-select v-model="apiInfo.authType" class="auth-type-select" style="margin-bottom: 20px">
            <el-option label="No Auth" value="noauth" />
            <el-option label="Basic Auth" value="basic" />
            <el-option label="Bearer Token" value="bearer" />
            <el-option label="API Key" value="apikey" />
            <el-option label="OAuth 2.0" value="oauth2" />
          </el-select>

          <!-- Basic Auth -->
          <div v-if="apiInfo.authType === 'basic'" class="auth-content">
            <el-input
              v-model="apiInfo.auth.basic.username"
              placeholder="用户名"
              style="margin-bottom: 10px"
            />
            <el-input
              v-model="apiInfo.auth.basic.password"
              placeholder="密码"
              type="password"
            />
          </div>

          <!-- Bearer Token -->
          <div v-else-if="apiInfo.authType === 'bearer'" class="auth-content">
            <el-input
              v-model="apiInfo.auth.bearer.token"
              placeholder="Token"
            />
          </div>

          <!-- API Key -->
          <div v-else-if="apiInfo.authType === 'apikey'" class="auth-content">
            <el-input
              v-model="apiInfo.auth.apikey.key"
              placeholder="Key"
              style="margin-bottom: 10px"
            />
            <el-input
              v-model="apiInfo.auth.apikey.value"
              placeholder="Value"
              style="margin-bottom: 10px"
            />
            <el-select v-model="apiInfo.auth.apikey.in">
              <el-option label="Header" value="header" />
              <el-option label="Query" value="query" />
            </el-select>
          </div>
        </div>
      </el-tab-pane>

      <!-- Cookies -->
      <el-tab-pane label="Cookies" name="cookies">
        <div class="tab-content">
          <el-button type="primary" icon="Plus" @click="addCookie" size="small" class="add-btn">
            添加Cookie
          </el-button>
          <el-table
            :data="apiInfo.cookies"
            border
            stripe
            style="margin-top: 10px"
            max-height="400"
          >
            <el-table-column prop="name" label="Cookie名" min-width="150">
              <template #default="scope">
                <el-input v-model="scope.row.name" placeholder="Cookie名" />
              </template>
            </el-table-column>
            <el-table-column prop="value" label="Cookie值" min-width="150">
              <template #default="scope">
                <el-input v-model="scope.row.value" placeholder="Cookie值" />
              </template>
            </el-table-column>
            <el-table-column prop="domain" label="域名" min-width="150">
              <template #default="scope">
                <el-input v-model="scope.row.domain" placeholder="域名" />
              </template>
            </el-table-column>
            <el-table-column prop="path" label="路径" min-width="100">
              <template #default="scope">
                <el-input v-model="scope.row.path" placeholder="路径" />
              </template>
            </el-table-column>
            <el-table-column label="操作" width="120" fixed="right">
              <template #default="scope">
                <el-button type="danger" icon="Delete" size="small" @click="removeCookie(scope.$index)">
                  删除
                </el-button>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

      <!-- 前置操作 -->
      <el-tab-pane label="前置操作" name="pre">
        <div class="tab-content">
          <el-button type="primary" icon="Plus" @click="addPreStep" size="small" class="add-btn">
            添加前置步骤
          </el-button>
          <div v-for="(step, index) in apiInfo.preSteps" :key="index" class="step-item">
            <div class="step-header">
              <el-select v-model="step.type" @change="updateStepType(index)">
                <el-option label="数据库操作" value="db" />
                <el-option label="自定义脚本" value="script" />
                <el-option label="发送请求" value="request" />
                <el-option label="设置环境变量" value="env" />
              </el-select>
              <el-button type="danger" icon="Delete" size="small" @click="removePreStep(index)">
                删除
              </el-button>
            </div>

            <!-- 数据库操作 -->
            <div v-if="step.type === 'db'" class="step-content">
              <el-select v-model="step.dbType" style="margin-bottom: 10px">
                <el-option label="MySQL" value="mysql" />
                <el-option label="PostgreSQL" value="postgresql" />
                <el-option label="MongoDB" value="mongodb" />
                <el-option label="Redis" value="redis" />
              </el-select>
              <el-input
                v-model="step.connection"
                placeholder="连接字符串"
                style="margin-bottom: 10px"
              />
              <el-input
                v-model="step.sql"
                placeholder="SQL语句"
                type="textarea"
                :rows="3"
                style="margin-bottom: 10px"
              />
              <el-input
                v-model="step.saveToVar"
                placeholder="保存结果到变量名"
              />
            </div>

            <!-- 自定义脚本 -->
            <div v-else-if="step.type === 'script'" class="step-content">
              <el-select v-model="step.scriptLang" style="margin-bottom: 10px">
                <el-option label="Python" value="python" />
                <el-option label="JavaScript" value="javascript" />
              </el-select>
              <textarea
                v-model="step.script"
                class="script-textarea"
                placeholder="输入脚本代码"
              />
            </div>

            <!-- 发送请求 -->
            <div v-else-if="step.type === 'request'" class="step-content">
              <el-input
                v-model="step.requestUrl"
                placeholder="请求地址"
                style="margin-bottom: 10px"
              />
              <el-select v-model="step.requestMethod" style="margin-bottom: 10px">
                <el-option label="GET" value="GET" />
                <el-option label="POST" value="POST" />
              </el-select>
              <el-input
                v-model="step.saveResponseToVar"
                placeholder="保存响应到变量名"
              />
            </div>

            <!-- 设置环境变量 -->
            <div v-else-if="step.type === 'env'" class="step-content">
              <el-input
                v-model="step.envVarName"
                placeholder="变量名"
                style="margin-bottom: 10px"
              />
              <el-input
                v-model="step.envVarValue"
                placeholder="变量值"
              />
            </div>
          </div>
        </div>
      </el-tab-pane>

      <!-- 后置操作 -->
      <el-tab-pane label="后置操作" name="post">
        <div class="tab-content">
          <el-button type="primary" icon="Plus" @click="addPostStep" size="small" class="add-btn">
            添加后置步骤
          </el-button>
          <div v-for="(step, index) in apiInfo.postSteps" :key="index" class="step-item">
            <div class="step-header">
              <el-select v-model="step.type" @change="updateStepType(index)">
                <el-option label="断言" value="assert" />
                <el-option label="提取参数" value="extract" />
              </el-select>
              <el-button type="danger" icon="Delete" size="small" @click="removePostStep(index)">
                删除
              </el-button>
            </div>

            <!-- 断言 -->
            <div v-if="step.type === 'assert'" class="step-content">
              <el-select v-model="step.assertType" style="margin-bottom: 10px">
                <el-option label="状态码" value="status" />
                <el-option label="响应时间" value="responseTime" />
                <el-option label="JSON字段" value="json" />
                <el-option label="包含文本" value="contains" />
              </el-select>
              <el-input
                v-model="step.assertExpression"
                placeholder="断言表达式"
                style="margin-bottom: 10px"
              />
              <el-select v-model="step.assertOperator" style="margin-bottom: 10px">
                <el-option label="等于" value="==" />
                <el-option label="大于" value=">" />
                <el-option label="小于" value="<" />
                <el-option label="包含" value="contains" />
                <el-option label="不等于" value="!=" />
              </el-select>
              <el-input
                v-model="step.assertExpected"
                placeholder="预期值"
              />
            </div>

            <!-- 提取参数 -->
            <div v-else-if="step.type === 'extract'" class="step-content">
              <el-select v-model="step.extractType" style="margin-bottom: 10px">
                <el-option label="JSONPath" value="jsonpath" />
                <el-option label="XPath" value="xpath" />
                <el-option label="正则表达式" value="regex" />
                <el-option label="Header" value="header" />
                <el-option label="Cookie" value="cookie" />
              </el-select>
              <el-input
                v-model="step.extractExpression"
                placeholder="提取表达式"
                style="margin-bottom: 10px"
              />
              <el-input
                v-model="step.saveToVar"
                placeholder="保存到变量名"
              />
            </div>
          </div>
        </div>
      </el-tab-pane>
    </el-tabs>

    <!-- 响应区域 -->
    <el-card class="response-card" shadow="hover" style="margin-top: 20px">
      <div class="response-header">
        <h3>响应结果</h3>
        <div class="response-info">
          <span class="status-code" :class="getStatusClass(response.status)">
            {{ response.status }}
          </span>
          <span class="response-time">
            {{ response.time }}ms
          </span>
          <span class="response-size">
            {{ response.size }}B
          </span>
        </div>
      </div>
      <div class="response-content">
        <el-tabs v-model="responseTab">
          <el-tab-pane label="Body" name="body">
            <pre class="response-body">{{ formattedResponse }}</pre>
          </el-tab-pane>
          <el-tab-pane label="Headers" name="headers">
            <pre class="response-body">{{ JSON.stringify(response.headers, null, 2) }}</pre>
          </el-tab-pane>
          <el-tab-pane label="Cookies" name="cookies">
            <pre class="response-body">{{ JSON.stringify(response.cookies, null, 2) }}</pre>
          </el-tab-pane>
          <el-tab-pane label="测试结果" name="tests">
            <div class="test-results">
              <div v-for="(test, index) in response.tests" :key="index" class="test-item">
                <span class="test-name">{{ test.name }}</span>
                <span class="test-status" :class="test.passed ? 'passed' : 'failed'">
                  {{ test.passed ? '✓ 通过' : '✗ 失败' }}
                </span>
                <span v-if="!test.passed" class="test-error">{{ test.error }}</span>
              </div>
            </div>
          </el-tab-pane>
        </el-tabs>
      </div>
    </el-card>
  </div>
</template>

<script>
import axios from 'axios'
import jsonpath from 'jsonpath'
import { DOMParser } from 'xmldom'
import xpath from 'xpath'

export default {
  name: 'AddApiPage',
  data() {
    return {
      activeTab: 'params',
      responseTab: 'body',
      apiInfo: {
        name: '',
        method: 'GET',
        url: '',
        params: [],
        headers: [],
        bodyType: 'none',
        rawType: 'json',
        rawBody: '',
        formData: [],
        urlEncoded: [],
        authType: 'noauth',
        auth: {
          basic: { username: '', password: '' },
          bearer: { token: '' },
          apikey: { key: '', value: '', in: 'header' },
          oauth2: { token: '' }
        },
        cookies: [],
        preSteps: [],
        postSteps: []
      },
      response: {
        status: 0,
        time: 0,
        size: 0,
        body: '',
        headers: {},
        cookies: {},
        tests: []
      }
    }
  },
  computed: {
    formattedResponse() {
      try {
        return JSON.stringify(JSON.parse(this.response.body), null, 2)
      } catch {
        return this.response.body
      }
    }
  },
  methods: {
    // 参数操作
    addParam() {
      this.apiInfo.params.push({ key: '', value: '', description: '' })
    },
    removeParam(index) {
      this.apiInfo.params.splice(index, 1)
    },

    // Header操作
    addHeader() {
      this.apiInfo.headers.push({ key: '', value: '', description: '' })
    },
    removeHeader(index) {
      this.apiInfo.headers.splice(index, 1)
    },

    // Body操作
    updateMethod() {
      if (['GET', 'HEAD', 'DELETE', 'OPTIONS'].includes(this.apiInfo.method)) {
        this.apiInfo.bodyType = 'none'
      }
    },

    // Form Data
    addFormData() {
      this.apiInfo.formData.push({ key: '', value: '', type: 'text' })
    },
    removeFormData(index) {
      this.apiInfo.formData.splice(index, 1)
    },

    // x-www-form-urlencoded
    addUrlEncoded() {
      this.apiInfo.urlEncoded.push({ key: '', value: '' })
    },
    removeUrlEncoded(index) {
      this.apiInfo.urlEncoded.splice(index, 1)
    },

    // Cookie操作
    addCookie() {
      this.apiInfo.cookies.push({ name: '', value: '', domain: '', path: '/' })
    },
    removeCookie(index) {
      this.apiInfo.cookies.splice(index, 1)
    },

    // 前置操作
    addPreStep() {
      this.apiInfo.preSteps.push({ type: 'db', dbType: 'mysql', connection: '', sql: '', saveToVar: '' })
    },
    removePreStep(index) {
      this.apiInfo.preSteps.splice(index, 1)
    },
    updateStepType(index) {
      const step = this.apiInfo.preSteps[index]
      if (step.type === 'db') {
        step.dbType = 'mysql'
        step.connection = ''
        step.sql = ''
        step.saveToVar = ''
      } else if (step.type === 'script') {
        step.scriptLang = 'python'
        step.script = ''
      } else if (step.type === 'request') {
        step.requestUrl = ''
        step.requestMethod = 'GET'
        step.saveResponseToVar = ''
      } else if (step.type === 'env') {
        step.envVarName = ''
        step.envVarValue = ''
      }
    },

    // 后置操作
    addPostStep() {
      this.apiInfo.postSteps.push({ type: 'assert', assertType: 'status', assertExpression: '', assertOperator: '==', assertExpected: '200' })
    },
    removePostStep(index) {
      this.apiInfo.postSteps.splice(index, 1)
    },

    // 执行前置操作
    async executePreSteps() {
      for (const step of this.apiInfo.preSteps) {
        try {
          switch (step.type) {
            case 'db':
              // 模拟数据库操作
              console.log('执行数据库操作:', step)
              break
            case 'script':
              // 模拟脚本执行
              console.log('执行脚本:', step)
              break
            case 'request':
              // 发送前置请求
              const preResponse = await axios({
                method: step.requestMethod,
                url: step.requestUrl
              })
              console.log('前置请求响应:', preResponse)
              break
            case 'env':
              // 设置环境变量
              console.log('设置环境变量:', step.envVarName, '=', step.envVarValue)
              break
          }
        } catch (error) {
          console.error('前置操作执行失败:', error)
          throw error
        }
      }
    },

    // 执行后置操作
    executePostSteps(response) {
      const tests = []
      
      for (const step of this.apiInfo.postSteps) {
        try {
          if (step.type === 'assert') {
            let actualValue
            
            switch (step.assertType) {
              case 'status':
                actualValue = response.status
                break
              case 'responseTime':
                actualValue = response.config.meta?.responseTime || 0
                break
              case 'json':
                try {
                  const jsonData = typeof response.data === 'string' ? JSON.parse(response.data) : response.data
                  actualValue = jsonpath.query(jsonData, step.assertExpression)[0]
                } catch (e) {
                  actualValue = ''
                }
                break
              case 'contains':
                actualValue = typeof response.data === 'string' ? response.data : JSON.stringify(response.data)
                break
            }

            let passed = false
            switch (step.assertOperator) {
              case '==':
                passed = String(actualValue) === String(step.assertExpected)
                break
              case '>':
                passed = Number(actualValue) > Number(step.assertExpected)
                break
              case '<':
                passed = Number(actualValue) < Number(step.assertExpected)
                break
              case 'contains':
                passed = String(actualValue).includes(String(step.assertExpected))
                break
              case '!=':
                passed = String(actualValue) !== String(step.assertExpected)
                break
            }

            tests.push({
              name: `断言: ${step.assertType} ${step.assertOperator} ${step.assertExpected}`,
              passed,
              error: passed ? '' : `实际值: ${actualValue}`
            })
          } else if (step.type === 'extract') {
            let extractedValue
            
            switch (step.extractType) {
              case 'jsonpath':
                try {
                  const jsonData = typeof response.data === 'string' ? JSON.parse(response.data) : response.data
                  extractedValue = jsonpath.query(jsonData, step.extractExpression)[0]
                } catch (e) {
                  extractedValue = null
                }
                break
              case 'xpath':
                try {
                  const xmlData = typeof response.data === 'string' ? response.data : JSON.stringify(response.data)
                  const doc = new DOMParser().parseFromString(xmlData, 'text/xml')
                  extractedValue = xpath.select(step.extractExpression, doc)[0]?.textContent
                } catch (e) {
                  extractedValue = null
                }
                break
              case 'regex':
                try {
                  const textData = typeof response.data === 'string' ? response.data : JSON.stringify(response.data)
                  const regex = new RegExp(step.extractExpression)
                  extractedValue = textData.match(regex)?.[1]
                } catch (e) {
                  extractedValue = null
                }
                break
              case 'header':
                extractedValue = response.headers[step.extractExpression.toLowerCase()]
                break
              case 'cookie':
                extractedValue = response.headers['set-cookie']?.find(cookie => cookie.startsWith(`${step.extractExpression}=`))?.split('=')[1]?.split(';')[0]
                break
            }

            if (extractedValue !== undefined && extractedValue !== null) {
              console.log(`提取参数: ${step.saveToVar} = ${extractedValue}`)
              tests.push({
                name: `提取参数: ${step.saveToVar}`,
                passed: true,
                error: ''
              })
            } else {
              tests.push({
                name: `提取参数: ${step.saveToVar}`,
                passed: false,
                error: '提取失败'
              })
            }
          }
        } catch (error) {
          tests.push({
            name: step.type === 'assert' ? `断言失败` : `提取参数失败`,
            passed: false,
            error: error.message
          })
        }
      }
      
      return tests
    },

    // 发送请求
    async sendRequest() {
      if (!this.apiInfo.url) {
        this.$message.error('请输入接口地址')
        return
      }

      try {
        // 执行前置操作
        await this.executePreSteps()

        const config = {
          method: this.apiInfo.method,
          url: this.apiInfo.url,
          params: Object.fromEntries(this.apiInfo.params.filter(p => p.key).map(p => [p.key, p.value])),
          headers: Object.fromEntries(this.apiInfo.headers.filter(h => h.key).map(h => [h.key, h.value])),
          timeout: 30000
        }

        // 添加认证
        switch (this.apiInfo.authType) {
          case 'basic':
            config.auth = {
              username: this.apiInfo.auth.basic.username,
              password: this.apiInfo.auth.basic.password
            }
            break
          case 'bearer':
            config.headers.Authorization = `Bearer ${this.apiInfo.auth.bearer.token}`
            break
          case 'apikey':
            if (this.apiInfo.auth.apikey.in === 'header') {
              config.headers[this.apiInfo.auth.apikey.key] = this.apiInfo.auth.apikey.value
            } else {
              config.params[this.apiInfo.auth.apikey.key] = this.apiInfo.auth.apikey.value
            }
            break
        }

        // 添加Cookies
        if (this.apiInfo.cookies.length > 0) {
          config.headers.Cookie = this.apiInfo.cookies.map(c => `${c.name}=${c.value}`).join('; ')
        }

        // 添加请求体
        if (this.apiInfo.bodyType === 'form-data') {
          const formData = new FormData()
          this.apiInfo.formData.forEach(field => {
            if (field.key) {
              formData.append(field.key, field.value)
            }
          })
          config.data = formData
        } else if (this.apiInfo.bodyType === 'x-www-form-urlencoded') {
          config.data = Object.fromEntries(this.apiInfo.urlEncoded.filter(f => f.key).map(f => [f.key, f.value]))
          config.headers['Content-Type'] = 'application/x-www-form-urlencoded'
        } else if (this.apiInfo.bodyType === 'raw') {
          config.data = this.apiInfo.rawBody
          if (this.apiInfo.rawType === 'json') {
            config.headers['Content-Type'] = 'application/json'
          } else if (this.apiInfo.rawType === 'xml') {
            config.headers['Content-Type'] = 'application/xml'
          }
        }

        const startTime = Date.now()
        const response = await axios(config)
        const endTime = Date.now()

        // 执行后置操作
        const tests = this.executePostSteps(response)

        // 处理响应
        const responseSize = typeof response.data === 'string' ? response.data.length : JSON.stringify(response.data).length
        
        this.response = {
          status: response.status,
          time: endTime - startTime,
          size: responseSize,
          body: typeof response.data === 'string' ? response.data : JSON.stringify(response.data),
          headers: response.headers,
          cookies: response.headers['set-cookie'] || [],
          tests
        }

        this.$message.success('请求发送成功')
      } catch (error) {
        console.error('请求失败:', error)
        
        if (error.response) {
          // 服务器返回错误
          const responseSize = typeof error.response.data === 'string' ? error.response.data.length : JSON.stringify(error.response.data).length
          this.response = {
            status: error.response.status,
            time: error.response.config.meta?.responseTime || 0,
            size: responseSize,
            body: typeof error.response.data === 'string' ? error.response.data : JSON.stringify(error.response.data),
            headers: error.response.headers || {},
            cookies: error.response.headers['set-cookie'] || [],
            tests: []
          }
          this.$message.error(`请求失败: ${error.response.status} ${error.response.statusText}`)
        } else if (error.request) {
          // 请求没有收到响应
          this.$message.error('请求超时或服务器无响应')
        } else {
          // 请求配置错误
          this.$message.error(`请求配置错误: ${error.message}`)
        }
      }
    },

    // 保存接口
    saveApi() {
      if (!this.apiInfo.name || !this.apiInfo.url) {
        this.$message.error('请填写接口名称和地址')
        return
      }

      // 保存到本地存储
      const savedApis = JSON.parse(localStorage.getItem('apis') || '[]')
      const newApi = {
        id: Date.now(),
        ...this.apiInfo,
        createTime: new Date().toISOString()
      }
      savedApis.push(newApi)
      localStorage.setItem('apis', JSON.stringify(savedApis))

      this.$message.success('接口保存成功')
    },

    // 获取状态码样式
    getStatusClass(status) {
      if (status >= 200 && status < 300) return 'success'
      if (status >= 300 && status < 400) return 'redirect'
      if (status >= 400 && status < 500) return 'client-error'
      if (status >= 500) return 'server-error'
      return ''
    }
  }
}
</script>

<style scoped>
.add-api-page {
  padding: 20px;
}

.api-info-card {
  margin-bottom: 20px;
}

.api-info {
  display: flex;
  gap: 15px;
  align-items: center;
  flex-wrap: wrap;
}

.method-select {
  width: 120px;
}

.url-input {
  flex: 1;
  min-width: 300px;
}

.name-input {
  width: 200px;
}

.send-btn,
.save-btn {
  min-width: 100px;
}

.api-tabs {
  margin-bottom: 20px;
}

.tab-content {
  padding: 10px 0;
}

.add-btn {
  margin-bottom: 10px;
}

.step-item {
  border: 1px solid #e4e7ed;
  border-radius: 4px;
  padding: 15px;
  margin-bottom: 15px;
  background: #fafafa;
}

.step-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.step-content {
  padding-left: 20px;
}

.script-textarea {
  width: 100%;
  min-height: 200px;
  padding: 10px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  font-size: 14px;
  resize: vertical;
}

.raw-textarea {
  width: 100%;
  min-height: 300px;
  padding: 10px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  font-size: 14px;
  resize: vertical;
}

.response-card {
  margin-top: 20px;
}

.response-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.response-info {
  display: flex;
  gap: 20px;
  align-items: center;
}

.status-code {
  padding: 4px 12px;
  border-radius: 4px;
  font-weight: bold;
  font-size: 14px;
}

.status-code.success {
  background: #f0f9eb;
  color: #67c23a;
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
  background: #f5f5f5;
  color: #909399;
}

.response-time,
.response-size {
  font-size: 14px;
  color: #606266;
}

.response-content {
  min-height: 400px;
}

.response-body {
  background: #1e1e1e;
  color: #d4d4d4;
  padding: 15px;
  border-radius: 4px;
  overflow-x: auto;
  max-height: 500px;
  overflow-y: auto;
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  font-size: 14px;
  line-height: 1.4;
}

.test-results {
  padding: 10px;
}

.test-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 0;
  border-bottom: 1px solid #f0f0f0;
}

.test-name {
  flex: 1;
  font-size: 14px;
}

.test-status {
  font-weight: bold;
  padding: 2px 8px;
  border-radius: 4px;
}

.test-status.passed {
  background: #f0f9eb;
  color: #67c23a;
}

.test-status.failed {
  background: #fef0f0;
  color: #f56c6c;
}

.test-error {
  color: #f56c6c;
  font-size: 12px;
  flex: 1;
}

.body-type-select,
.raw-type-select,
.auth-type-select {
  width: 200px;
}

.auth-content {
  padding: 15px;
  background: #fafafa;
  border-radius: 4px;
}
</style>
