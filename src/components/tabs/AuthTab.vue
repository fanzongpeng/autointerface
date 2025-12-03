<template>
  <div class="auth-tab">
    <div class="auth-type-selector">
      <el-select v-model="localAuth.type" placeholder="选择认证类型" @change="handleTypeChange">
        <el-option label="无" value="none" />
        <el-option label="Basic Auth" value="basic" />
        <el-option label="Bearer Token" value="bearer" />
        <el-option label="API Key" value="apiKey" />
        <el-option label="Digest Auth" value="digest" />
        <el-option label="OAuth 1.0" value="oauth1" />
        <el-option label="OAuth 2.0" value="oauth2" />
      </el-select>
    </div>

    <!-- Basic Auth -->
    <div v-if="localAuth.type === 'basic'" class="auth-content">
      <el-form label-width="100px">
        <el-form-item label="用户名">
          <el-input
            v-model="localAuth.basic.username"
            placeholder="输入用户名"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="密码">
          <el-input
            v-model="localAuth.basic.password"
            type="password"
            placeholder="输入密码"
            show-password
            @change="handleChange"
          />
        </el-form-item>
      </el-form>
    </div>

    <!-- Bearer Token -->
    <div v-if="localAuth.type === 'bearer'" class="auth-content">
      <el-form label-width="100px">
        <el-form-item label="Token">
          <el-input
            v-model="localAuth.bearer.token"
            type="textarea"
            :rows="3"
            placeholder="输入Bearer Token"
            @change="handleChange"
          />
        </el-form-item>
      </el-form>
    </div>

    <!-- API Key -->
    <div v-if="localAuth.type === 'apiKey'" class="auth-content">
      <el-form label-width="100px">
        <el-form-item label="Key">
          <el-input
            v-model="localAuth.apiKey.key"
            placeholder="输入Key名称"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Value">
          <el-input
            v-model="localAuth.apiKey.value"
            placeholder="输入Key值"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="位置">
          <el-select v-model="localAuth.apiKey.in" @change="handleChange">
            <el-option label="Header" value="header" />
            <el-option label="Query" value="query" />
            <el-option label="Cookie" value="cookie" />
          </el-select>
        </el-form-item>
      </el-form>
    </div>

    <!-- Digest Auth -->
    <div v-if="localAuth.type === 'digest'" class="auth-content">
      <el-form label-width="100px">
        <el-form-item label="用户名">
          <el-input
            v-model="localAuth.digest.username"
            placeholder="输入用户名"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="密码">
          <el-input
            v-model="localAuth.digest.password"
            type="password"
            placeholder="输入密码"
            show-password
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Realm">
          <el-input
            v-model="localAuth.digest.realm"
            placeholder="输入Realm"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Nonce">
          <el-input
            v-model="localAuth.digest.nonce"
            placeholder="输入Nonce"
            @change="handleChange"
          />
        </el-form-item>
      </el-form>
    </div>

    <!-- OAuth 1.0 -->
    <div v-if="localAuth.type === 'oauth1'" class="auth-content">
      <el-form label-width="120px">
        <el-form-item label="Consumer Key">
          <el-input
            v-model="localAuth.oauth1.consumerKey"
            placeholder="输入Consumer Key"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Consumer Secret">
          <el-input
            v-model="localAuth.oauth1.consumerSecret"
            placeholder="输入Consumer Secret"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Token">
          <el-input
            v-model="localAuth.oauth1.token"
            placeholder="输入Token"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Token Secret">
          <el-input
            v-model="localAuth.oauth1.tokenSecret"
            placeholder="输入Token Secret"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Signature Method">
          <el-select v-model="localAuth.oauth1.signatureMethod" @change="handleChange">
            <el-option label="HMAC-SHA1" value="HMAC-SHA1" />
            <el-option label="HMAC-SHA256" value="HMAC-SHA256" />
            <el-option label="HMAC-SHA512" value="HMAC-SHA512" />
          </el-select>
        </el-form-item>
      </el-form>
    </div>

    <!-- OAuth 2.0 -->
    <div v-if="localAuth.type === 'oauth2'" class="auth-content">
      <el-form label-width="120px">
        <el-form-item label="Token Type">
          <el-select v-model="localAuth.oauth2.tokenType" @change="handleChange">
            <el-option label="Bearer" value="Bearer" />
            <el-option label="MAC" value="MAC" />
          </el-select>
        </el-form-item>
        <el-form-item label="Access Token">
          <el-input
            v-model="localAuth.oauth2.accessToken"
            type="textarea"
            :rows="3"
            placeholder="输入Access Token"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Token Expires">
          <el-date-picker
            v-model="localAuth.oauth2.expires"
            type="datetime"
            placeholder="选择过期时间"
            @change="handleChange"
          />
        </el-form-item>
        <el-form-item label="Refresh Token">
          <el-input
            v-model="localAuth.oauth2.refreshToken"
            placeholder="输入Refresh Token"
            @change="handleChange"
          />
        </el-form-item>
      </el-form>
    </div>

    <!-- None -->
    <div v-if="localAuth.type === 'none'" class="auth-content">
      <div class="empty-auth">
        <el-empty description="没有认证信息" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  auth: {
    type: Object,
    default: () => ({
      type: 'none',
      basic: { username: '', password: '' },
      bearer: { token: '' },
      apiKey: { key: '', value: '', in: 'header' },
      digest: { username: '', password: '', realm: '', nonce: '' },
      oauth1: { consumerKey: '', consumerSecret: '', token: '', tokenSecret: '', signatureMethod: 'HMAC-SHA1' },
      oauth2: { tokenType: 'Bearer', accessToken: '', expires: null, refreshToken: '' }
    })
  }
})

const emit = defineEmits(['update:auth'])

const localAuth = reactive({ ...props.auth })

// 监听props变化
watch(() => props.auth, (newAuth) => {
  Object.assign(localAuth, newAuth)
}, { deep: true })

// 处理类型变化
const handleTypeChange = () => {
  emit('update:auth', { ...localAuth })
}

// 处理变化
const handleChange = () => {
  emit('update:auth', { ...localAuth })
}
</script>

<style scoped>
.auth-tab {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.auth-type-selector {
  margin-bottom: 20px;
}

.auth-content {
  flex: 1;
  overflow: auto;
}

.empty-auth {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>