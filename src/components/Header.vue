<template>
  <header class="header">
    <div class="header-top">
      <div class="header-container">
        <div class="logo-section">
          <img src="https://img.medscapestatic.com/pi/logos/mscp-logo.png" alt="Medscape Logo" class="logo">
        </div>
        <nav class="main-nav">
          <a href="#" class="nav-link">News & Perspective</a>
          <a href="#" class="nav-link">Tools & Reference</a>
          <a href="#" class="nav-link">CME/CE</a>
          <a href="#" class="nav-link">Video</a>
          <a href="#" class="nav-link">Events</a>
          <a href="#" class="nav-link">Specialties</a>
          <a href="#" class="nav-link">Topics</a>
        </nav>
      </div>
    </div>
    <div class="breadcrumb">
      <div class="header-container">
        <a href="#" class="breadcrumb-link">Medscape Medical News</a>
        <span class="separator">></span>
        <a href="#" class="breadcrumb-link">MedBrief</a>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header'
}
</script>

<style scoped>
.header {
  background-color: #fff;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.header-top {
  border-bottom: 1px solid #e0e0e0;
  padding: 15px 0;
}

.header-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  height: 35px;
}

.main-nav {
  display: flex;
  gap: 25px;
}

.nav-link {
  color: #333;
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  transition: color 0.2s;
}

.nav-link:hover {
  color: #0066cc;
}

.breadcrumb {
  background-color: #f8f8f8;
  padding: 10px 0;
  font-size: 13px;
}

.breadcrumb-link {
  color: #0066cc;
  text-decoration: none;
}

.breadcrumb-link:hover {
  text-decoration: underline;
}

.separator {
  margin: 0 8px;
  color: #666;
}
</style>
