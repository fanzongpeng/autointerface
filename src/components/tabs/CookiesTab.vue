<template>
  <div class="cookies-tab">
    <div class="tab-header">
      <el-button type="primary" size="small" icon="Plus" @click="addCookie">
        添加Cookie
      </el-button>
      <el-button size="small" icon="Delete" @click="clearCookies">
        清空
      </el-button>
      <el-button size="small" icon="Download" @click="exportCookies">
        导出
      </el-button>
      <el-button size="small" icon="Upload" @click="importCookies">
        导入
      </el-button>
    </div>
    <div class="cookies-table">
      <el-table :data="cookies" border size="small">
        <el-table-column type="selection" width="55" />
        <el-table-column prop="enabled" label="启用" width="60">
          <template #default="{ row }">
            <el-switch v-model="row.enabled" size="small" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="name" label="名称" min-width="120">
          <template #default="{ row }">
            <el-input v-model="row.name" placeholder="Cookie名称" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="value" label="值" min-width="150">
          <template #default="{ row }">
            <el-input v-model="row.value" placeholder="Cookie值" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="domain" label="域名" min-width="150">
          <template #default="{ row }">
            <el-input v-model="row.domain" placeholder="例如: example.com" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="path" label="路径" min-width="100">
          <template #default="{ row }">
            <el-input v-model="row.path" placeholder="例如: /" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="expires" label="过期时间" min-width="150">
          <template #default="{ row }">
            <el-date-picker
              v-model="row.expires"
              type="datetime"
              placeholder="选择过期时间"
              @change="handleChange"
            />
          </template>
        </el-table-column>
        <el-table-column prop="secure" label="Secure" width="80">
          <template #default="{ row }">
            <el-switch v-model="row.secure" size="small" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="httpOnly" label="HttpOnly" width="80">
          <template #default="{ row }">
            <el-switch v-model="row.httpOnly" size="small" @change="handleChange" />
          </template>
        </el-table-column>
        <el-table-column prop="sameSite" label="SameSite" width="100">
          <template #default="{ row }">
            <el-select v-model="row.sameSite" size="small" @change="handleChange">
              <el-option label="None" value="None" />
              <el-option label="Strict" value="Strict" />
              <el-option label="Lax" value="Lax" />
            </el-select>
          </template>
        </el-table-column>
        <el-table-column label="操作" width="80">
          <template #default="{ $index }">
            <el-button
              type="danger"
              size="small"
              icon="Delete"
              circle
              @click="deleteCookie($index)"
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
  cookies: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['update:cookies'])

const localCookies = ref([...props.cookies])

// 监听props变化
watch(() => props.cookies, (newCookies) => {
  localCookies.value = [...newCookies]
}, { deep: true })

// 添加Cookie
const addCookie = () => {
  localCookies.value.push({
    name: '',
    value: '',
    domain: '',
    path: '/',
    expires: null,
    secure: false,
    httpOnly: false,
    sameSite: 'Lax',
    enabled: true
  })
  emit('update:cookies', localCookies.value)
}

// 删除Cookie
const deleteCookie = (index) => {
  localCookies.value.splice(index, 1)
  emit('update:cookies', localCookies.value)
}

// 清空Cookie
const clearCookies = () => {
  localCookies.value = []
  emit('update:cookies', localCookies.value)
}

// 导出Cookie
const exportCookies = () => {
  const dataStr = JSON.stringify(localCookies.value, null, 2)
  const dataBlob = new Blob([dataStr], { type: 'application/json' })
  const url = URL.createObjectURL(dataBlob)
  const link = document.createElement('a')
  link.href = url
  link.download = 'cookies.json'
  link.click()
  URL.revokeObjectURL(url)
  ElMessage.success('Cookie导出成功')
}

// 导入Cookie
const importCookies = () => {
  const input = document.createElement('input')
  input.type = 'file'
  input.accept = '.json'
  input.onchange = (e) => {
    const file = e.target.files[0]
    if (file) {
      const reader = new FileReader()
      reader.onload = (event) => {
        try {
          const importedCookies = JSON.parse(event.target.result)
          localCookies.value = importedCookies
          emit('update:cookies', localCookies.value)
          ElMessage.success('Cookie导入成功')
        } catch (error) {
          ElMessage.error('Cookie导入失败: JSON格式错误')
        }
      }
      reader.readAsText(file)
    }
  }
  input.click()
}

// 处理变化
const handleChange = () => {
  emit('update:cookies', localCookies.value)
}
</script>

<style scoped>
.cookies-tab {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.tab-header {
  margin-bottom: 15px;
  display: flex;
  gap: 10px;
}

.cookies-table {
  flex: 1;
  overflow: auto;
}
</style>