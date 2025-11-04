<template>
  <footer class="footer">
    <div class="footer-container">
      <div class="footer-sections">
        <div class="footer-section">
          <h3>EDITIONS</h3>
          <ul>
            <li><a href="#">English</a></li>
            <li><a href="#">Deutsch</a></li>
            <li><a href="#">Español</a></li>
            <li><a href="#">Français</a></li>
            <li><a href="#">Português</a></li>
            <li><a href="#">UK</a></li>
          </ul>
        </div>
        
        <div class="footer-section">
          <h3>RESOURCES</h3>
          <ul>
            <li><a href="#">Video</a></li>
            <li><a href="#">Events</a></li>
            <li><a href="#">Specialties</a></li>
            <li><a href="#">Topics</a></li>
          </ul>
        </div>

        <div class="footer-section">
          <h3>ACCOUNT</h3>
          <ul>
            <li><a href="#">About You</a></li>
            <li><a href="#">Scribe</a></li>
            <li><a href="#">Professional Information</a></li>
            <li><a href="#">Newsletters & Alerts</a></li>
            <li><a href="#">Your Watch List</a></li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <div class="footer-logo">
          <img src="https://img.medscapestatic.com/pi/logos/mscp-logo.png" alt="Medscape Logo">
        </div>
        <div class="footer-legal">
          <p>&copy; 2025 WebMD, LLC. All rights reserved.</p>
          <div class="footer-links">
            <a href="#">Privacy Policy</a>
            <a href="#">Terms of Use</a>
            <a href="#">Cookie Policy</a>
            <a href="#">About Medscape</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer'
}
</script>

<style scoped>
.footer {
  background-color: #2c3e50;
  color: #fff;
  padding: 50px 20px 30px;
  margin-top: auto;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
}

.footer-sections {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 40px;
  margin-bottom: 40px;
}

.footer-section h3 {
  font-size: 14px;
  font-weight: 700;
  margin-bottom: 15px;
  color: #fff;
}

.footer-section ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-section li {
  margin-bottom: 10px;
}

.footer-section a {
  color: #b0c4d8;
  text-decoration: none;
  font-size: 14px;
  transition: color 0.2s;
}

.footer-section a:hover {
  color: #fff;
}

.footer-bottom {
  border-top: 1px solid #4a5f7a;
  padding-top: 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.footer-logo img {
  height: 30px;
  filter: brightness(0) invert(1);
}

.footer-legal {
  text-align: right;
}

.footer-legal p {
  font-size: 12px;
  color: #b0c4d8;
  margin: 0 0 10px 0;
}

.footer-links {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.footer-links a {
  color: #b0c4d8;
  text-decoration: none;
  font-size: 12px;
}

.footer-links a:hover {
  color: #fff;
  text-decoration: underline;
}

@media (max-width: 768px) {
  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }

  .footer-legal {
    text-align: center;
  }

  .footer-links {
    justify-content: center;
  }
}
</style>
