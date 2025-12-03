<template>
  <div class="body-tab">
    <div class="body-type-selector">
      <el-radio-group v-model="localBody.type" @change="handleTypeChange">
        <el-radio-button label="none">无</el-radio-button>
        <el-radio-button label="raw">原始文本</el-radio-button>
        <el-radio-button label="form-data">Form Data</el-radio-button>
        <el-radio-button label="urlencoded">x-www-form-urlencoded</el-radio-button>
        <el-radio-button label="binary">二进制</el-radio-button>
      </el-radio-group>
    </div>

    <!-- Raw 类型 -->
    <div v-if="localBody.type === 'raw'" class="body-content">
      <div class="raw-options">
        <el-select v-model="rawLanguage" size="small" style="width: 150px">
          <el-option label="Text" value="text" />
          <el-option label="JSON" value="json" />
          <el-option label="XML" value="xml" />
          <el-option label="HTML" value="html" />
          <el-option label="JavaScript" value="javascript" />
        </el-select>
      </div>
      <el-input
        v-model="localBody.raw"
        type="textarea"
        :rows="15"
        placeholder="输入请求体内容"
        @change="handleChange"
      />
    </div>

    <!-- Form Data 类型 -->
    <div v-if="localBody.type === 'form-data'" class="body-content">
      <div class="tab-header">
        <el-button type="primary" size="small" icon="Plus" @click="addFormData">
          添加字段
        </el-button>
        <el-button size="small" icon="Delete" @click="clearFormData">
          清空
        </el-button>
      </div>
      <el-table :data="localBody.formData" border size="small">
        <el-table-column prop="enabled" label="启用" width="60">
          <template #default="{ row }">
            <el-switch v-model="row.enabled" size="small" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="key" label="Key" min-width="150">
          <template #default="{ row }">
            <el-input v-model="row.key" placeholder="字段名" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="value" label="Value" min-width="200">
          <template #default="{ row }">
            <el-input
              v-model="row.value"
              :type="row.type === 'file' ? 'file' : 'text'"
              placeholder="字段值"
              @change="handleChange"
            />
          </template>
        </el-table-column>
        <el-table-column prop="type" label="类型" width="100">
          <template #default="{ row }">
            <el-select v-model="row.type" size="small" @change="handleChange">
              <el-option label="文本" value="text" />
              <el-option label="文件" value="file" />
            </el-select>
          </template>
        </el-table-column>
        <el-table-column prop="description" label="描述" min-width="150">
          <template #default="{ row }">
            <el-input v-model="row.description" placeholder="描述" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column label="操作" width="80">
          <template #default="{ $index }">
            <el-button
              type="danger"
              size="small"
              icon="Delete"
              circle
              @click="deleteFormData($index)"
            />
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- URL Encoded 类型 -->
    <div v-if="localBody.type === 'urlencoded'" class="body-content">
      <div class="tab-header">
        <el-button type="primary" size="small" icon="Plus" @click="addUrlEncoded">
          添加字段
        </el-button>
        <el-button size="small" icon="Delete" @click="clearUrlEncoded">
          清空
        </el-button>
      </div>
      <el-table :data="localBody.urlEncoded" border size="small">
        <el-table-column prop="enabled" label="启用" width="60">
          <template #default="{ row }">
            <el-switch v-model="row.enabled" size="small" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="key" label="Key" min-width="150">
          <template #default="{ row }">
            <el-input v-model="row.key" placeholder="字段名" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="value" label="Value" min-width="200">
          <template #default="{ row }">
            <el-input v-model="row.value" placeholder="字段值" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="description" label="描述" min-width="150">
          <template #default="{ row }">
            <el-input v-model="row.description" placeholder="描述" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column label="操作" width="80">
          <template #default="{ $index }">
            <el-button
              type="danger"
              size="small"
              icon="Delete"
              circle
              @click="deleteUrlEncoded($index)"
            />
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- Binary 类型 -->
    <div v-if="localBody.type === 'binary'" class="body-content">
      <el-upload
        action="#"
        :auto-upload="false"
        :show-file-list="false"
        :on-change="handleFileChange"
      >
        <el-button type="primary" icon="FolderOpened">选择文件</el-button>
      </el-upload>
      <div v-if="localBody.binary" class="file-info">
        <el-tag type="info">{{ localBody.binary.name }}</el-tag>
        <el-button size="small" icon="Delete" @click="clearFile">移除</el-button>
      </div>
    </div>

    <!-- None 类型 -->
    <div v-if="localBody.type === 'none'" class="body-content">
      <div class="empty-body">
        <el-empty description="没有请求体" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, watch } from 'vue'

const props = defineProps({
  body: {
    type: Object,
    default: () => ({
      type: 'none',
      raw: '',
      formData: [],
      urlEncoded: [],
      binary: null
    })
  }
})

const emit = defineEmits(['update:body'])

const localBody = reactive({ ...props.body })
const rawLanguage = ref('json')

// 监听props变化
watch(() => props.body, (newBody) => {
  Object.assign(localBody, newBody)
}, { deep: true })

// 处理类型变化
const handleTypeChange = () => {
  // 初始化对应类型的数据结构
  if (localBody.type === 'form-data' && !localBody.formData) {
    localBody.formData = []
  }
  if (localBody.type === 'urlencoded' && !localBody.urlEncoded) {
    localBody.urlEncoded = []
  }
  emit('update:body', { ...localBody })
}

// 处理变化
const handleChange = () => {
  emit('update:body', { ...localBody })
}

// Form Data 操作
const addFormData = () => {
  localBody.formData.push({
    key: '',
    value: '',
    type: 'text',
    description: '',
    enabled: true
  })
  handleChange()
}

const deleteFormData = (index) => {
  localBody.formData.splice(index, 1)
  handleChange()
}

const clearFormData = () => {
  localBody.formData = []
  handleChange()
}

// URL Encoded 操作
const addUrlEncoded = () => {
  localBody.urlEncoded.push({
    key: '',
    value: '',
    description: '',
    enabled: true
  })
  handleChange()
}

const deleteUrlEncoded = (index) => {
  localBody.urlEncoded.splice(index, 1)
  handleChange()
}

const clearUrlEncoded = () => {
  localBody.urlEncoded = []
  handleChange()
}

// 文件操作
const handleFileChange = (file) => {
  if (file.raw) {
    localBody.binary = file.raw
    handleChange()
  }
}

const clearFile = () => {
  localBody.binary = null
  handleChange()
}
</script>

<style scoped>
.body-tab {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.body-type-selector {
  margin-bottom: 15px;
}

.body-content {
  flex: 1;
  overflow: auto;
}

.raw-options {
  margin-bottom: 10px;
}

.tab-header {
  margin-bottom: 15px;
  display: flex;
  gap: 10px;
}

.file-info {
  margin-top: 10px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.empty-body {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>