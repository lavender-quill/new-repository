<template>
  <div class="auth-container">
    <div class="left-panel">
      <div class="logo-container">
        <img src="~@/assets/jrmsu-logo.png" alt="JRMSU College of Computing Studies" class="logo-image" />
      </div>
      <h1 class="brand-title">SSAAM LOGO</h1>
      <p class="brand-subtitle">Student School Activities Attendance<br>Monitoring</p>
    </div>
    
    <div class="right-panel">
      <div class="form-card">
        <h2 class="form-title">Let's Get Started!</h2>
        <p class="form-description">You are a few clicks away from your profile.<br>Input your JRMSU Student ID to continue.</p>
        
        <div class="tab-buttons">
          <button class="tab-button active">Log In</button>
          <button class="tab-button" @click="$router.push('/register')">
            <span class="icon">👤+</span> Register
          </button>
        </div>
        
        <form @submit.prevent="handleLogin">
          <div class="form-group">
            <label>Student ID</label>
            <div class="input-with-icon">
              <span class="input-icon">👤</span>
              <input 
                type="text" 
                v-model="studentId" 
                placeholder="25-A-12345"
                class="form-input"
              />
            </div>
          </div>
          
          <div class="form-group">
            <label>Password</label>
            <div class="input-with-icon">
              <span class="input-icon">🔑</span>
              <input 
                type="password" 
                v-model="password" 
                placeholder="Your Password (Last Name)"
                class="form-input"
              />
            </div>
          </div>
          
          <button type="submit" class="btn-primary">
            Login →
          </button>
        </form>
        
        <p class="help-text">Need help? <a href="#" class="link">Contact us</a></p>
        
        <p class="powered-by">Powered by <span class="highlight">CCS - Creatives Committee</span></p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LoginPage',
  data() {
    return {
      studentId: '',
      password: ''
    }
  },
  methods: {
    handleLogin() {
      this.$router.push('/dashboard')
    }
  }
}
</script>

<style scoped>
@import '~@/assets/styles.css';
</style>