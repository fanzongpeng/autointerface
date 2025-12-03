<template>
  <div class="post-request-tab">
    <el-tabs v-model="activeSubTab" type="card">
      <!-- 断言 -->
      <el-tab-pane label="断言" name="assertions">
        <div class="assertions-section">
          <div class="section-header">
            <el-button type="primary" size="small" icon="Plus" @click="addAssertion">
              添加断言
            </el-button>
            <el-button size="small" icon="Delete" @click="clearAssertions">
              清空
            </el-button>
          </div>
          <div class="assertions-list">
            <div
              v-for="(assertion, index) in localPostRequest.assertions"
              :key="index"
              class="assertion-item"
            >
              <div class="assertion-header">
                <el-switch v-model="assertion.enabled" @change="handleChange" />
                <span class="assertion-index">断言 {{ index + 1 }}</span>
                <el-button
                  type="danger"
                  size="small"
                  icon="Delete"
                  circle
                  @click="deleteAssertion(index)"
                />
              </div>
              <el-form label-width="100px" size="small">
                <el-row :gutter="20">
                  <el-col :span="12">
                    <el-form-item label="断言类型">
                      <el-select v-model="assertion.type" @change="handleChange">
                        <el-option label="响应状态码" value="statusCode" />
                        <el-option label="响应时间" value="responseTime" />
                        <el-option label="响应体" value="responseBody" />
                        <el-option label="响应头" value="responseHeaders" />
                        <el-option label="JSON Schema" value="jsonSchema" />
                      </el-select>
                    </el-form-item>
                  </el-col>
                  <el-col :span="12">
                    <el-form-item label="操作符">
                      <el-select v-model="assertion.operator" @change="handleChange">
                        <el-option label="等于" value="equals" />
                        <el-option label="不等于" value="notEquals" />
                        <el-option label="包含" value="contains" />
                        <el-option label="大于" value="greaterThan" />
                        <el-option label="小于" value="lessThan" />
                        <el-option label="不为空" value="notNull" />
                        <el-option label="匹配JSON Schema" value="matchesSchema" />
                      </el-select>
                    </el-form-item>
                  </el-col>
                </el-row>
                <el-form-item v-if="assertion.type === 'responseBody' || assertion.type === 'responseHeaders'" label="路径">
                  <el-input
                    v-model="assertion.actual"
                    placeholder="例如: $.data.id 或 Content-Type"
                    @change="handleChange"
                  />
                  <div class="path-hint">
                    <el-tag size="small">支持JSONPath和普通路径</el-tag>
                  </div>
                </el-form-item>
                <el-form-item v-if="assertion.type !== 'jsonSchema'" label="期望值">
                  <el-input
                    v-model="assertion.expected"
                    :type="assertion.type === 'statusCode' ? 'number' : 'text'"
                    placeholder="输入期望值"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item v-if="assertion.type === 'jsonSchema'" label="JSON Schema">
                  <el-input
                    v-model="assertion.expected"
                    type="textarea"
                    :rows="6"
                    placeholder="输入JSON Schema"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item label="描述">
                  <el-input
                    v-model="assertion.description"
                    placeholder="添加断言描述"
                    @change="handleChange"
                  />
                </el-form-item>
              </el-form>
            </div>
          </div>
        </div>
      </el-tab-pane>

      <!-- 参数提取 -->
      <el-tab-pane label="参数提取" name="extractors">
        <div class="extractors-section">
          <div class="section-header">
            <el-button type="primary" size="small" icon="Plus" @click="addExtractor">
              添加提取器
            </el-button>
            <el-button size="small" icon="Delete" @click="clearExtractors">
              清空
            </el-button>
          </div>
          <div class="extractors-list">
            <div
              v-for="(extractor, index) in localPostRequest.extractors"
              :key="index"
              class="extractor-item"
            >
              <div class="extractor-header">
                <el-switch v-model="extractor.enabled" @change="handleChange" />
                <span class="extractor-index">提取器 {{ index + 1 }}</span>
                <el-button
                  type="danger"
                  size="small"
                  icon="Delete"
                  circle
                  @click="deleteExtractor(index)"
                />
              </div>
              <el-form label-width="100px" size="small">
                <el-row :gutter="20">
                  <el-col :span="12">
                    <el-form-item label="提取类型">
                      <el-select v-model="extractor.type" @change="handleChange">
                        <el-option label="JSONPath" value="jsonpath" />
                        <el-option label="正则表达式" value="regex" />
                        <el-option label="XPath" value="xpath" />
                        <el-option label="响应头" value="header" />
                        <el-option label="响应状态码" value="statusCode" />
                      </el-select>
                    </el-form-item>
                  </el-col>
                  <el-col :span="12">
                    <el-form-item label="目标位置">
                      <el-select v-model="extractor.target" @change="handleChange">
                        <el-option label="环境变量" value="environment" />
                        <el-option label="全局变量" value="global" />
                        <el-option label="测试变量" value="test" />
                      </el-select>
                    </el-form-item>
                  </el-col>
                </el-row>
                <el-form-item label="变量名">
                  <el-input
                    v-model="extractor.variableName"
                    placeholder="提取后保存的变量名"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item v-if="extractor.type === 'jsonpath'" label="JSONPath">
                  <el-input
                    v-model="extractor.source"
                    placeholder="例如: $.data.id"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item v-if="extractor.type === 'regex'" label="正则表达式">
                  <el-input
                    v-model="extractor.source"
                    placeholder="例如: token=(\w+)"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item v-if="extractor.type === 'xpath'" label="XPath">
                  <el-input
                    v-model="extractor.source"
                    placeholder="例如: //div[@class='content']"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item v-if="extractor.type === 'header'" label="响应头">
                  <el-input
                    v-model="extractor.source"
                    placeholder="例如: Content-Type"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item label="默认值">
                  <el-input
                    v-model="extractor.defaultValue"
                    placeholder="提取失败时的默认值"
                    @change="handleChange"
                  />
                </el-form-item>
                <el-form-item label="描述">
                  <el-input
                    v-model="extractor.description"
                    placeholder="添加提取器描述"
                    @change="handleChange"
                  />
                </el-form-item>
              </el-form>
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
  postRequest: {
    type: Object,
    default: () => ({
      assertions: [],
      extractors: []
    })
  }
})

const emit = defineEmits(['update:postRequest'])

const localPostRequest = reactive({ ...props.postRequest })
const activeSubTab = ref('assertions')

// 监听props变化
watch(() => props.postRequest, (newPostRequest) => {
  Object.assign(localPostRequest, newPostRequest)
}, { deep: true })

// 断言操作
const addAssertion = () => {
  localPostRequest.assertions.push({
    enabled: true,
    type: 'statusCode',
    operator: 'equals',
    actual: '',
    expected: '200',
    description: ''
  })
  handleChange()
}

const deleteAssertion = (index) => {
  localPostRequest.assertions.splice(index, 1)
  handleChange()
}

const clearAssertions = () => {
  localPostRequest.assertions = []
  handleChange()
}

// 提取器操作
const addExtractor = () => {
  localPostRequest.extractors.push({
    enabled: true,
    type: 'jsonpath',
    target: 'environment',
    variableName: '',
    source: '',
    defaultValue: '',
    description: ''
  })
  handleChange()
}

const deleteExtractor = (index) => {
  localPostRequest.extractors.splice(index, 1)
  handleChange()
}

const clearExtractors = () => {
  localPostRequest.extractors = []
  handleChange()
}

// 处理变化
const handleChange = () => {
  emit('update:postRequest', { ...localPostRequest })
}
</script>

<style scoped>
.post-request-tab {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.section-header {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.assertions-list,
.extractors-list {
  overflow-y: auto;
  padding-right: 5px;
}

.assertion-item,
.extractor-item {
  background: #fafafa;
  border: 1px solid #e4e7ed;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 15px;
}

.assertion-header,
.extractor-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid #e4e7ed;
}

.assertion-index,
.extractor-index {
  font-weight: 600;
  color: #409eff;
}

.path-hint {
  margin-top: 5px;
}
</style>