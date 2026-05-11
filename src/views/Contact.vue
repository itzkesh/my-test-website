<template>
  <section class="contact-page">

    <!-- HERO -->
    <div class="contact-hero">
      <div class="overlay">
        <div class="hero-content">
          <h1>Get In Touch With ShopSphere</h1>
          <p>
            We are always ready to assist you with orders, support,
            partnerships and general inquiries.
          </p>
        </div>
      </div>
    </div>

    <!-- CONTACT SECTION -->
    <div class="contact-container">

      <!-- LEFT SIDE -->
      <div class="contact-info">

        <!-- IMAGE -->
        <div class="contact-image">
          <img
            src="https://images.unsplash.com/photo-1521791136064-7986c2920216?q=80&w=1200&auto=format&fit=crop"
            alt="Support Team"
          />
        </div>

        <!-- INFO CARDS -->
        <div class="info-card">
          <div class="icon"><i class="fas fa-envelope"></i></div>
          <div>
            <h3>Email Address</h3>
            <p>shopsphere@gmail.com</p>
          </div>
        </div>

        <div class="info-card">
          <div class="icon"><i class="fas fa-phone"></i></div>
          <div>
            <h3>Phone Number</h3>
            <p>+234 704 380 1435</p>
          </div>
        </div>

        <div class="info-card">
          <div class="icon"><i class="fas fa-location-dot"></i></div>
          <div>
            <h3>Office Address</h3>
            <p>Port Harcourt, Rivers State, Nigeria</p>
          </div>
        </div>

        <!-- EXTRA INFO BOX -->
        <div class="extra-box">
          <h3>We respond within 24 hours</h3>
          <p>
            Our support team is always active to ensure you get fast
            and reliable responses to all inquiries.
          </p>
        </div>

      </div>

      <!-- RIGHT SIDE -->
      <div class="contact-form-box">

        <!-- IMAGE -->
        <div class="form-image">
          <img
            src="https://images.unsplash.com/photo-1556740749-887f6717d7e4?q=80&w=1200&auto=format&fit=crop"
            alt="Customer Service"
          />
        </div>

        <h2>Send Us A Message</h2>

        <form>
          <div class="input-group">
            <input type="text" placeholder="Full Name" />
            <input type="email" placeholder="Email Address" />
          </div>

          <input type="text" placeholder="Subject" />

          <textarea rows="7" placeholder="Write your message here..."></textarea>

          <button type="submit">Send Message</button>
        </form>

      </div>

    </div>

    <!-- MAP SECTION -->
    <section class="map-section">

      <h2>Our Location</h2>

      <iframe
        src="https://maps.google.com/maps?q=Port%20Harcourt,%20Nigeria&t=&z=13&ie=UTF8&iwloc=&output=embed"
        width="100%"
        height="450"
        style="border:0;"
        loading="lazy">
      </iframe>

    </section>

  </section>
</template>

<style scoped>

/* PAGE */
.contact-page {
  background: #f4f4f4;
}

/* HERO */
.contact-hero {
  background: url('https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?q=80&w=1400&auto=format&fit=crop');
  background-size: cover;
  height: 60vh;
}

.overlay {
  background: rgba(0,0,0,0.65);
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.hero-content {
  text-align: center;
  color: white;
  padding: 20px;
}

.hero-content h1 {
  font-size: 55px;
}

/* LAYOUT */
.contact-container {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 40px;
  padding: 70px 50px;
}

/* LEFT */
.contact-image img {
  width: 100%;
  border-radius: 12px;
  margin-bottom: 20px;
}

.info-card {
  background: white;
  padding: 20px;
  display: flex;
  gap: 15px;
  border-radius: 12px;
  margin-bottom: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.05);
}

.icon {
  width: 55px;
  height: 55px;
  background: #ff9900;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.icon i {
  color: black;
  font-size: 20px;
}

/* EXTRA BOX */
.extra-box {
  background: #131921;
  color: white;
  padding: 25px;
  border-radius: 12px;
  margin-top: 20px;
}

/* RIGHT */
.contact-form-box {
  background: white;
  padding: 30px;
  border-radius: 12px;
}

.form-image img {
  width: 100%;
  border-radius: 12px;
  margin-bottom: 20px;
}

.input-group {
  display: flex;
  gap: 10px;
}

input,
textarea {
  width: 100%;
  padding: 14px;
  margin-top: 10px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

button {
  margin-top: 15px;
  padding: 14px;
  background: #ff9900;
  border: none;
  width: 100%;
  font-weight: bold;
  cursor: pointer;
  border-radius: 8px;
}

button:hover {
  background: #e68a00;
}

/* MAP */
.map-section {
  padding: 0 50px 70px;
}

.map-section h2 {
  margin-bottom: 20px;
}

/* MOBILE */
@media (max-width: 900px) {
  .contact-container {
    grid-template-columns: 1fr;
    padding: 30px;
  }

  .hero-content h1 {
    font-size: 35px;
  }

  .input-group {
    flex-direction: column;
  }
}

</style>