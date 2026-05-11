<template>
  <footer class="footer">

    <div class="footer-container">

      <!-- BRAND -->
      <div class="footer-brand">
        <h2>ShopSphere</h2>
        <p>
          Your trusted e-commerce platform for quality products,
          fast delivery, and secure shopping.
        </p>
      </div>

      <!-- QUICK LINKS -->
      <div class="footer-links">
        <h3>Quick Links</h3>

        <router-link to="/">Home</router-link>
        <router-link to="/about">About</router-link>
        <router-link to="/contact">Contact</router-link>
      </div>

      <!-- SUPPORT -->
      <div class="footer-support">
        <h3>Support</h3>
        <p>Email: shopsphere@gmail.com</p>
        <p>Phone: +234 704 380 1435</p>
        <p>24/7 Customer Support</p>
      </div>

    </div>

    <!-- BOTTOM BAR -->
    <div class="footer-bottom">
      <p>© 2026 ShopSphere. All Rights Reserved.</p>
    </div>

  </footer>
</template>

<style scoped>

/* FOOTER MAIN */
.footer {
  background: #131921;
  color: white;
  margin-top: 60px;
}

/* CONTAINER */
.footer-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 40px;
  padding: 50px;
}

/* BRAND */
.footer-brand h2 {
  color: #ff9900;
  margin-bottom: 10px;
}

.footer-brand p {
  color: #ccc;
  line-height: 1.6;
}

/* LINKS */
.footer-links h3,
.footer-support h3 {
  margin-bottom: 15px;
  color: #ff9900;
}

.footer-links a {
  display: block;
  color: #ccc;
  text-decoration: none;
  margin-bottom: 8px;
  transition: 0.3s;
}

.footer-links a:hover {
  color: #ff9900;
}

/* SUPPORT */
.footer-support p {
  margin-bottom: 8px;
  color: #ccc;
}

/* BOTTOM BAR */
.footer-bottom {
  background: #0d1117;
  text-align: center;
  padding: 15px;
  border-top: 1px solid #222;
  font-size: 14px;
  color: #aaa;
}

/* MOBILE */
@media (max-width: 768px) {
  .footer-container {
    padding: 30px 20px;
    text-align: center;
  }
}

</style>