<template>
  <section class="about-page">

    <!-- HERO -->
    <div class="about-hero">
      <div class="overlay">
        <div class="hero-content">
          <h1>About ShopSphere</h1>
          <p>
            A trusted e-commerce brand delivering quality, affordability,
            and convenience to your doorstep.
          </p>
        </div>
      </div>
    </div>

    <!-- MAIN CONTENT -->
    <div class="about-container">

      <!-- WHO WE ARE -->
      <div class="intro-section">

        <div class="intro-text">
          <h2>Who We Are</h2>

          <p>
            ShopSphere is a modern online marketplace built to provide
            customers with high-quality products at the most affordable prices.
            We focus on trust, speed, and customer satisfaction.
          </p>

          <p>
            Our mission is to make online shopping simple, fast, and reliable
            for everyone across the world.
          </p>
        </div>

        <!-- IMAGE RIGHT -->
        <div class="intro-image">
          <img
            src="https://images.unsplash.com/photo-1556741533-f6acd647d2fb?q=80&w=1200&auto=format&fit=crop"
            alt="Shopping Experience"
          />
        </div>

      </div>

      <!-- FEATURES -->
      <div class="features-title">
        <h2>Why Choose Us</h2>
        <p>We provide everything you need for a better shopping experience</p>
      </div>

      <div class="features">

        <div class="feature-card">
          <img src="https://cdn-icons-png.flaticon.com/512/2331/2331970.png" />
          <h3>Affordable Prices</h3>
          <p>Best deals on all products without breaking your budget.</p>
        </div>

        <div class="feature-card">
          <img src="https://cdn-icons-png.flaticon.com/512/709/709790.png" />
          <h3>Fast Delivery</h3>
          <p>We deliver your orders quickly and safely.</p>
        </div>

        <div class="feature-card">
          <img src="https://cdn-icons-png.flaticon.com/512/190/190411.png" />
          <h3>Top Quality</h3>
          <p>Only verified and high-quality products are sold.</p>
        </div>

        <div class="feature-card">
          <img src="https://cdn-icons-png.flaticon.com/512/3062/3062634.png" />
          <h3>24/7 Support</h3>
          <p>We are always available to help you anytime.</p>
        </div>

      </div>

      <!-- SECOND IMAGE BANNER -->
      <div class="mid-banner">
        <div class="mid-text">
          <h2>We Bring Shopping Closer To You</h2>
          <p>
            Experience modern ecommerce built for speed, comfort, and trust.
          </p>
        </div>

        <img
          src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?q=80&w=1400&auto=format&fit=crop"
          alt="Online Shopping"
        />
      </div>

    </div>

    <!-- FINAL BANNER -->
    <div class="bottom-banner">
      <h2>ShopSphere is the future of online shopping</h2>
      <p>
        We are committed to giving you the best online shopping experience
        with speed, trust, and quality.
      </p>
    </div>

  </section>
</template>

<style scoped>

/* PAGE */
.about-page {
  background: #f4f4f4;
}

/* HERO */
.about-hero {
  background: url('https://images.unsplash.com/photo-1523275335684-37898b6baf30?q=80&w=1400&auto=format&fit=crop');
  background-size: cover;
  background-position: center;
  height: 60vh;
}

.overlay {
  background: rgba(0,0,0,0.65);
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-content {
  text-align: center;
  color: white;
  padding: 20px;
}

.hero-content h1 {
  font-size: 60px;
  margin-bottom: 15px;
}

.hero-content p {
  max-width: 700px;
  font-size: 18px;
  line-height: 1.8;
}

/* MAIN */
.about-container {
  padding: 70px 50px;
}

/* INTRO */
.intro-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
}

.intro-text h2 {
  font-size: 40px;
  color: #131921;
  margin-bottom: 20px;
}

.intro-text p {
  color: gray;
  line-height: 1.8;
  margin-bottom: 15px;
}

/* IMAGE */
.intro-image img {
  width: 100%;
  height: 400px;
  object-fit: cover;
  border-radius: 15px;
}

/* FEATURES TITLE */
.features-title {
  text-align: center;
  margin: 70px 0 30px;
}

.features-title h2 {
  font-size: 35px;
  color: #131921;
}

.features-title p {
  color: gray;
}

/* FEATURES */
.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 25px;
}

.feature-card {
  background: white;
  padding: 25px;
  text-align: center;
  border-radius: 12px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.08);
  transition: 0.3s;
}

.feature-card:hover {
  transform: translateY(-8px);
}

.feature-card img {
  width: 60px;
  margin-bottom: 15px;
}

/* MID BANNER */
.mid-banner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  align-items: center;
  margin-top: 70px;
}

.mid-banner img {
  width: 100%;
  height: 350px;
  object-fit: cover;
  border-radius: 15px;
}

.mid-text h2 {
  font-size: 40px;
  margin-bottom: 15px;
  color: #131921;
}

.mid-text p {
  color: gray;
  line-height: 1.8;
}

/* BOTTOM BANNER */
.bottom-banner {
  background: #131921;
  color: white;
  text-align: center;
  padding: 80px 20px;
  margin-top: 70px;
}

.bottom-banner h2 {
  font-size: 40px;
  margin-bottom: 15px;
}

.bottom-banner p {
  max-width: 700px;
  margin: auto;
  color: #ccc;
  line-height: 1.8;
}

/* MOBILE */
@media (max-width: 900px) {

  .intro-section,
  .mid-banner {
    grid-template-columns: 1fr;
  }

  .hero-content h1 {
    font-size: 40px;
  }

  .about-container {
    padding: 40px 20px;
  }

  .mid-text h2 {
    font-size: 28px;
  }
}
</style>