<template>
  <div class="pre-request-tab">
    <el-tabs v-model="activeSubTab" type="card">
      <!-- 数据库操作 -->
      <el-tab-pane label="数据库操作" name="database">
        <div class="database-section">
          <div class="section-header">
            <el-switch v-model="localPreRequest.database.enabled" @change="handleChange" />
            <span>启用数据库操作</span>
          </div>
          <el-form v-if="localPreRequest.database.enabled" label-width="120px">
            <el-form-item label="数据库类型">
              <el-select v-model="localPreRequest.database.type" @change="handleChange">
                <el-option label="MySQL" value="mysql" />
                <el-option label="PostgreSQL" value="postgresql" />
                <el-option label="Oracle" value="oracle" />
                <el-option label="SQL Server" value="sqlserver" />
                <el-option label="MongoDB" value="mongodb" />
              </el-select>
            </el-form-item>
            <el-form-item label="主机地址">
              <el-input
                v-model="localPreRequest.database.host"
                placeholder="输入主机地址"
                @change="handleChange"
              />
            </el-form-item>
            <el-form-item label="端口">
              <el-input
                v-model="localPreRequest.database.port"
                placeholder="输入端口"
                @change="handleChange"
              />
            </el-form-item>
            <el-form-item label="用户名">
              <el-input
                v-model="localPreRequest.database.username"
                placeholder="输入用户名"
                @change="handleChange"
              />
            </el-form-item>
            <el-form-item label="密码">
              <el-input
                v-model="localPreRequest.database.password"
                type="password"
                placeholder="输入密码"
                show-password
                @change="handleChange"
              />
            </el-form-item>
            <el-form-item label="数据库名">
              <el-input
                v-model="localPreRequest.database.database"
                placeholder="输入数据库名"
                @change="handleChange"
              />
            </el-form-item>
            <el-form-item label="SQL查询">
              <el-input
                v-model="localPreRequest.database.query"
                type="textarea"
                :rows="8"
                placeholder="输入SQL查询语句"
                @change="handleChange"
              />
              <div class="query-hints">
                <el-tag size="small">提示: 支持SELECT/INSERT/UPDATE/DELETE等操作</el-tag>
              </div>
            </el-form-item>
            <el-form-item label="变量名">
              <el-input
                v-model="localPreRequest.database.variableName"
                placeholder="查询结果将保存到该变量"
                @change="handleChange"
              />
            </el-form-item>
          </el-form>
        </div>
      </el-tab-pane>

      <!-- 自定义脚本 -->
      <el-tab-pane label="自定义脚本" name="script">
        <div class="script-section">
          <div class="section-header">
            <el-switch v-model="localPreRequest.script.enabled" @change="handleChange" />
            <span>启用自定义脚本</span>
          </div>
          <div v-if="localPreRequest.script.enabled" class="script-content">
            <div class="script-language">
              <el-select v-model="scriptLanguage" size="small" style="width: 120px">
                <el-option label="Python" value="python" />
                <el-option label="JavaScript" value="javascript" />
              </el-select>
            </div>
            <div class="code-editor">
              <el-input
                v-model="localPreRequest.script.code"
                type="textarea"
                :rows="15"
                placeholder="输入脚本代码"
                @change="handleChange"
              />
            </div>
            <div class="script-hints">
              <el-collapse v-model="hintsActiveNames">
                <el-collapse-item title="Python示例" name="python">
                  <pre>
# 设置环境变量
pm.environment.set('token', 'abc123')

# 发送HTTP请求
response = pm.sendRequest({
    'url': 'https://api.example.com/auth',
    'method': 'POST',
    'body': {
        'mode': 'raw',
        'raw': JSON.stringify({'username': 'test', 'password': '123456'})
    }
})

# 解析响应
const data = response.json()
pm.environment.set('auth_token', data.token)

# 日志输出
console.log('前置脚本执行完成')
                  </pre>
                </el-collapse-item>
                <el-collapse-item title="可用API" name="api">
                  <ul>
                    <li><strong>pm.environment.set(key, value)</strong> - 设置环境变量</li>
                    <li><strong>pm.environment.get(key)</strong> - 获取环境变量</li>
                    <li><strong>pm.environment.unset(key)</strong> - 删除环境变量</li>
                    <li><strong>pm.globals.set(key, value)</strong> - 设置全局变量</li>
                    <li><strong>pm.sendRequest(options)</strong> - 发送HTTP请求</li>
                    <li><strong>pm.expect(value)</strong> - 断言库</li>
                    <li><strong>console.log(message)</strong> - 日志输出</li>
                  </ul>
                </el-collapse-item>
              </el-collapse>
            </div>
          </div>
        </div>
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { reactive, ref, watch } from 'vue'

const props = defineProps({
  preRequest: {
    type: Object,
    default: () => ({
      database: {
        enabled: false,
        type: 'mysql',
        host: '',
        port: '',
        username: '',
        password: '',
        database: '',
        query: '',
        variableName: ''
      },
      script: {
        enabled: false,
        code: ''
      }
    })
  }
})

const emit = defineEmits(['update:preRequest'])

const localPreRequest = reactive({ ...props.preRequest })
const activeSubTab = ref('database')
const scriptLanguage = ref('python')
const hintsActiveNames = ref([])

// 监听props变化
watch(() => props.preRequest, (newPreRequest) => {
  Object.assign(localPreRequest, newPreRequest)
}, { deep: true })

// 处理变化
const handleChange = () => {
  emit('update:preRequest', { ...localPreRequest })
}
</script>

<style scoped>
.pre-request-tab {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
  font-weight: 600;
}

.database-section,
.script-section {
  padding: 10px;
}

.query-hints {
  margin-top: 10px;
}

.script-content {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.script-language {
  align-self: flex-start;
}

.code-editor {
  flex: 1;
}

.code-editor textarea {
  font-family: 'Courier New', monospace;
  font-size: 14px;
}

.script-hints pre {
  background: #f5f7fa;
  padding: 15px;
  border-radius: 4px;
  overflow-x: auto;
  margin: 0;
}

.script-hints ul {
  margin: 0;
  padding-left: 20px;
}

.script-hints li {
  margin-bottom: 8px;
}
</style>