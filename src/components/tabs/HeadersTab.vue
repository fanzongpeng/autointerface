<template>
  <div class="headers-tab">
    <div class="tab-header">
      <el-button type="primary" size="small" icon="Plus" @click="addHeader">
        添加请求头
      </el-button>
      <el-button size="small" icon="Delete" @click="clearHeaders">
        清空
      </el-button>
    </div>
    <div class="headers-table">
      <el-table :data="headers" border size="small">
        <el-table-column type="selection" width="55" />
        <el-table-column prop="enabled" label="启用" width="60">
          <template #default="{ row }">
            <el-switch v-model="row.enabled" size="small" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="key" label="Key" min-width="150">
          <template #default="{ row }">
            <el-select v-model="row.key" filterable allow-create placeholder="选择或输入" @change="handleChange">
              <el-option label="Content-Type" value="Content-Type" />
              <el-option label="Authorization" value="Authorization" />
              <el-option label="Accept" value="Accept" />
              <el-option label="User-Agent" value="User-Agent" />
              <el-option label="Cache-Control" value="Cache-Control" />
              <el-option label="Cookie" value="Cookie" />
              <el-option label="Referer" value="Referer" />
            </el-select>
          </template>
        </el-table-column>
        <el-table-column prop="value" label="Value" min-width="200">
          <template #default="{ row }">
            <el-input v-model="row.value" placeholder="值" @change="handleChange" />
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
              @click="deleteHeader($index)"
            />
          </template>
        </el-table-column>
      </el-table>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  headers: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['update:headers'])

const localHeaders = ref([...props.headers])

// 监听props变化
watch(() => props.headers, (newHeaders) => {
  localHeaders.value = [...newHeaders]
}, { deep: true })

// 添加请求头
const addHeader = () => {
  localHeaders.value.push({
    key: '',
    value: '',
    description: '',
    enabled: true
  })
  emit('update:headers', localHeaders.value)
}

// 删除请求头
const deleteHeader = (index) => {
  localHeaders.value.splice(index, 1)
  emit('update:headers', localHeaders.value)
}

// 清空请求头
const clearHeaders = () => {
  localHeaders.value = []
  emit('update:headers', localHeaders.value)
}

// 处理变化
const handleChange = () => {
  emit('update:headers', localHeaders.value)
}
</script>

<style scoped>
.headers-tab {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.tab-header {
  margin-bottom: 15px;
  display: flex;
  gap: 10px;
}

.headers-table {
  flex: 1;
  overflow: auto;
}
</style>