<template>
  <div class="dashboard-container">
    <aside class="sidebar">
      <div class="sidebar-header">
        <h2 class="logo">SSAAM LOGO</h2>
      </div>
      
      <div class="profile-section">
        <div class="avatar">
          <span class="avatar-icon">👤</span>
        </div>
        <div class="welcome-text">
          <div>Welcome back,</div>
          <div class="user-name">ADMIN!</div>
        </div>
      </div>
      
      <hr class="divider" />
      
      <nav class="nav-menu">
        <a href="#" class="nav-item active">
          <span class="nav-icon">🏠</span> Dashboard
        </a>
        <a href="#" class="nav-item" @click.prevent="logout">
          <span class="nav-icon">🚪</span> Log Out
        </a>
      </nav>
      
      <div class="sidebar-footer">
        <p>Powered by <span class="highlight">CCS - Creatives Committee</span></p>
      </div>
    </aside>
    
    <main class="main-content">
      <header class="page-header">
        <h1>Dashboard</h1>
      </header>
      
      <hr class="content-divider" />
      
      <section class="content-section">
        <h2 class="section-title">Registered Students</h2>
        
        <div class="table-container">
          <table class="students-table">
            <thead>
              <tr>
                <th>Year Level</th>
                <th>BSCS</th>
                <th>BSIS</th>
                <th>BSIT</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td class="year-label">1st years</td>
                <td>321</td>
                <td>156</td>
                <td>58</td>
              </tr>
              <tr>
                <td class="year-label">2nd years</td>
                <td>213</td>
                <td>135</td>
                <td>0</td>
              </tr>
              <tr>
                <td class="year-label">3rd years</td>
                <td>123</td>
                <td>79</td>
                <td>0</td>
              </tr>
              <tr>
                <td class="year-label">4th years</td>
                <td>32</td>
                <td>58</td>
                <td>0</td>
              </tr>
              <tr class="total-row">
                <td class="year-label">All year levels</td>
                <td>689</td>
                <td>428</td>
                <td>58</td>
              </tr>
            </tbody>
          </table>
        </div>
        
        <div class="total-summary">
          <strong>Total Registered Students:</strong> 1175
        </div>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: 'DashboardPage',
  methods: {
    logout() {
      this.$router.push('/')
    }
  }
}
</script>

<style scoped>
@import '~@/assets/dashboard.css';
</style>