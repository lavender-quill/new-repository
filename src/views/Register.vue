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
        <div class="header-section">
          <span class="profile-icon">👤+</span>
          <div>
            <h2 class="form-title">Let's Create<br><span class="highlight-text">Your Profile!</span></h2>
            <p class="form-description">Please provide your basic information.</p>
          </div>
        </div>
        
        <div class="step-indicator">{{ stepTitle }}</div>
        
        <div class="tab-buttons">
          <button class="tab-button" @click="$router.push('/')">Log In</button>
          <button class="tab-button active">
            <span class="icon">👤+</span> Register
          </button>
        </div>
        
        <form @submit.prevent="handleNext">
          <div v-if="step === 1">
            <div class="form-group">
              <label>First Name</label>
              <div class="input-with-icon">
                <span class="input-icon">👤</span>
                <input 
                  type="text" 
                  v-model="formData.firstName" 
                  placeholder="Juan"
                  class="form-input"
                  required
                />
              </div>
            </div>
            
            <div class="form-group">
              <label>Middle Name</label>
              <div class="input-with-icon">
                <span class="input-icon">👤</span>
                <input 
                  type="text" 
                  v-model="formData.middleName" 
                  placeholder="Dela"
                  class="form-input"
                />
              </div>
            </div>
            
            <div class="form-group">
              <label>Last Name</label>
              <div class="input-with-icon">
                <span class="input-icon">👤</span>
                <input 
                  type="text" 
                  v-model="formData.lastName" 
                  placeholder="Cruz"
                  class="form-input"
                  required
                />
              </div>
            </div>
            
            <div class="form-group">
              <label>Suffix</label>
              <div class="input-with-icon">
                <span class="input-icon">👤</span>
                <select v-model="formData.suffix" class="form-input">
                  <option value="">Select suffix</option>
                  <option value="Jr.">Jr.</option>
                  <option value="Sr.">Sr.</option>
                  <option value="III">II</option>
                  <option value="III">III</option>
                </select>
              </div>
            </div>
            
            <div class="form-group">
              <label>E-mail</label>
              <div class="input-with-icon">
                <span class="input-icon">✉️</span>
                <input 
                  type="email" 
                  v-model="formData.email" 
                  placeholder="juandelacruz@gmail.com"
                  class="form-input"
                  required
                />
              </div>
            </div>
            
            <div class="progress-bar">
              <div class="progress-fill" :style="{ width: '33%' }"></div>
            </div>
            
            <button type="submit" class="btn-primary">
              Next →
            </button>
          </div>
          
          <div v-if="step === 2">
            <div class="form-group">
              <label>Student ID</label>
              <div class="input-with-icon">
                <span class="input-icon">👤</span>
                <input 
                  type="text" 
                  v-model="formData.studentId" 
                  placeholder="25-A-12345"
                  class="form-input"
                  required
                />
              </div>
            </div>
            
            <div class="form-group">
              <label>RFID Code</label>
              <div class="input-with-icon">
                <span class="input-icon">📡</span>
                <input 
                  type="text" 
                  v-model="formData.rfidCode" 
                  placeholder="12345678"
                  class="form-input"
                  required
                />
              </div>
            </div>
            
            <div class="form-group">
              <label>Year Level</label>
              <div class="input-with-icon">
                <span class="input-icon">🎓</span>
                <select v-model="formData.yearLevel" class="form-input" required>
                  <option value="">Select year level</option>
                  <option value="1st">1st Year</option>
                  <option value="2nd">2nd Year</option>
                  <option value="3rd">3rd Year</option>
                  <option value="4th">4th Year</option>
                </select>
              </div>
            </div>
            
            <div class="form-group">
              <label>Program</label>
              <div class="input-with-icon">
                <span class="input-icon">💼</span>
                <select v-model="formData.program" class="form-input" required>
                  <option value="">Select program</option>
                  <option value="BSCS">BSCS</option>
                  <option value="BSIS">BSIS</option>
                  <option value="BSIT">BSIT</option>
                </select>
              </div>
            </div>
            
            <div class="form-row">
              <div class="form-group">
                <label>Semester</label>
                <div class="input-with-icon">
                  <span class="input-icon">📅</span>
                  <select v-model="formData.semester" class="form-input" required>
                    <option value="">Select</option>
                    <option value="1st">1st Semester</option>
                    <option value="2nd">2nd Semester</option>
                  </select>
                </div>
              </div>
              
              <div class="form-group">
                <label>School Year</label>
                <div class="input-with-icon">
                  <span class="input-icon">📅</span>
                  <select v-model="formData.schoolYear" class="form-input" required>
                    <option value="">Select</option>
                    <option value="2024-2025">2024-2025</option>
                    <option value="2025-2026">2025-2026</option>
                  </select>
                </div>
              </div>
            </div>
            
            <div class="progress-bar">
              <div class="progress-fill" :style="{ width: '66%' }"></div>
            </div>
            
            <div class="button-row">
              <button type="button" class="btn-secondary" @click="step = 1">
                ← Back
              </button>
              <button type="submit" class="btn-primary">
                Next →
              </button>
            </div>
          </div>
          
          <div v-if="step === 3">
            <div class="upload-section">
              <div class="profile-preview">
                <div class="avatar-placeholder">
                  <span class="avatar-icon">👤</span>
                </div>
              </div>
              
              <div class="upload-label">Upload Image</div>
              
              <div class="file-input-wrapper">
                <input type="file" id="file-upload" accept="image/*" @change="handleFileUpload" />
                <label for="file-upload" class="file-input-label">
                  📷 {{ fileName || 'No File Chosen' }}
                </label>
              </div>
            </div>
            
            <div class="progress-bar">
              <div class="progress-fill" :style="{ width: '100%' }"></div>
            </div>
            
            <div class="button-row">
              <button type="button" class="btn-secondary" @click="step = 2">
                ← Back
              </button>
              <button type="button" class="btn-primary" @click="handleRegister">
                Register →
              </button>
            </div>
          </div>
        </form>
        
        <p class="powered-by">Powered by <span class="highlight">CCS - Creatives Committee</span></p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'RegisterPage',
  data() {
    return {
      step: 1,
      fileName: '',
      formData: {
        firstName: '',
        middleName: '',
        lastName: '',
        suffix: '',
        email: '',
        studentId: '',
        rfidCode: '',
        yearLevel: '',
        program: '',
        semester: '',
        schoolYear: ''
      }
    }
  },
  computed: {
    stepTitle() {
      if (this.step === 1) return 'Step 1 - Personal Information'
      if (this.step === 2) return 'Step 2 - School Information'
      if (this.step === 3) return 'Step 3 - Upload Profile Picture'
      return 'Step 1 - Personal Information'
    }
  },
  methods: {
    handleNext() {
      if (this.step < 3) {
        this.step++
      }
    },
    handleFileUpload(event) {
      const file = event.target.files[0]
      if (file) {
        this.fileName = file.name
      }
    },
    handleRegister() {
      this.$router.push('/dashboard')
    }
  }
}
</script>

<style scoped>
@import '~@/assets/styles.css';
@import '~@/assets/register.css';
</style>
