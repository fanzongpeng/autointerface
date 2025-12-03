<template>
  <div id="app">
    <el-container style="height: 100vh">
      <el-header class="header">
        <h1>接口自动化测试平台</h1>
      </el-header>
      <el-main>
        <AddApiPage />
      </el-main>
    </el-container>
  </div>
</template>

<script>
import AddApiPage from './components/AddApiPage.vue'

export default {
  name: 'App',
  components: {
    AddApiPage
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

#app {
  width: 100%;
  height: 100vh;
}

.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  display: flex;
  align-items: center;
  padding: 0 20px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.header h1 {
  font-size: 24px;
  font-weight: 600;
}
</style>
