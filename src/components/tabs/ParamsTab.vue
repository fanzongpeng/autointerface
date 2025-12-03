<template>
  <div class="params-tab">
    <div class="tab-header">
      <el-button type="primary" size="small" icon="Plus" @click="addParam">
        添加参数
      </el-button>
      <el-button size="small" icon="Delete" @click="clearParams">
        清空
      </el-button>
    </div>
    <div class="params-table">
      <el-table :data="params" border size="small">
        <el-table-column type="selection" width="55" />
        <el-table-column prop="enabled" label="启用" width="60">
          <template #default="{ row }">
            <el-switch v-model="row.enabled" size="small" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="key" label="Key" min-width="150">
          <template #default="{ row }">
            <el-input v-model="row.key" placeholder="参数名" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="value" label="Value" min-width="200">
          <template #default="{ row }">
            <el-input v-model="row.value" placeholder="参数值" @change="handleChange" />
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
              @click="deleteParam($index)"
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
  params: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['update:params'])

const localParams = ref([...props.params])

// 监听props变化
watch(() => props.params, (newParams) => {
  localParams.value = [...newParams]
}, { deep: true })

// 添加参数
const addParam = () => {
  localParams.value.push({
    key: '',
    value: '',
    description: '',
    enabled: true
  })
  emit('update:params', localParams.value)
}

// 删除参数
const deleteParam = (index) => {
  localParams.value.splice(index, 1)
  emit('update:params', localParams.value)
}

// 清空参数
const clearParams = () => {
  localParams.value = []
  emit('update:params', localParams.value)
}

// 处理变化
const handleChange = () => {
  emit('update:params', localParams.value)
}
</script>

<style scoped>
.params-tab {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.tab-header {
  margin-bottom: 15px;
  display: flex;
  gap: 10px;
}

.params-table {
  flex: 1;
  overflow: auto;
}
</style>