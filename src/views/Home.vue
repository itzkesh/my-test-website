<template>
  <!-- HERO SECTION -->
  <section class="hero">
    <div class="overlay">
      <div class="hero-content">
        <h1>Everything You Need, Delivered Fast</h1>

        <p>
          Shop the latest electronics, fashion, gadgets, beauty products,
          home essentials and more at unbeatable prices.
        </p>

        <div class="hero-buttons">
          <button class="shop-btn">Shop Now</button>
          <button class="deals-btn">View Deals</button>
        </div>
      </div>
    </div>
  </section>

  <!-- SERVICES -->
  <section class="services">
    <div class="service-card">
      <i class="fas fa-shipping-fast"></i>
      <h3>Fast Delivery</h3>
      <p>Quick and reliable delivery nationwide.</p>
    </div>

    <div class="service-card">
      <i class="fas fa-lock"></i>
      <h3>Secure Payments</h3>
      <p>100% safe and trusted payment methods.</p>
    </div>

    <div class="service-card">
      <i class="fas fa-headset"></i>
      <h3>24/7 Support</h3>
      <p>Friendly customer support always available.</p>
    </div>

    <div class="service-card">
      <i class="fas fa-tags"></i>
      <h3>Best Deals</h3>
      <p>Affordable prices on premium products.</p>
    </div>
  </section>

  <!-- PRODUCT SECTION -->
  <section class="products-section">
    <div class="section-header">
      <h2>Trending Products</h2>
      <a href="#">View All</a>
    </div>

    <div class="products-grid">
      <!-- PRODUCT -->
      <div class="product-card">
        <span class="badge">HOT</span>

        <img
          src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />

        <div class="product-info">
          <h3>Nike Sneakers</h3>

          <div class="ratings">
            ⭐⭐⭐⭐⭐ <span>(120 Reviews)</span>
          </div>

          <p class="price">$120</p>

          <button>Add To Cart</button>
        </div>
      </div>

      <!-- PRODUCT -->
      <div class="product-card">
        <span class="badge">SALE</span>

        <img
          src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />

        <div class="product-info">
          <h3>Smart Watch</h3>

          <div class="ratings">
            ⭐⭐⭐⭐☆ <span>(85 Reviews)</span>
          </div>

          <p class="price">$250</p>

          <button>Add To Cart</button>
        </div>
      </div>

      <!-- PRODUCT -->
      <div class="product-card">
        <span class="badge">NEW</span>

        <img
          src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />

        <div class="product-info">
          <h3>Wireless Headset</h3>

          <div class="ratings">
            ⭐⭐⭐⭐⭐ <span>(210 Reviews)</span>
          </div>

          <p class="price">$90</p>

          <button>Add To Cart</button>
        </div>
      </div>

      <!-- PRODUCT -->
      <div class="product-card">
        <span class="badge">HOT</span>

        <img
          src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />

        <div class="product-info">
          <h3>iPhone 15</h3>

          <div class="ratings">
            ⭐⭐⭐⭐⭐ <span>(450 Reviews)</span>
          </div>

          <p class="price">$999</p>

          <button>Add To Cart</button>
        </div>
      </div>
    </div>
  </section>

  <!-- BANNER -->
  <section class="banner">
    <div class="banner-text">
      <h2>Mega Sale Up To 50% Off</h2>

      <p>
        Get the best discounts on your favorite products this week only.
      </p>

      <button>Explore Offers</button>
    </div>
  </section>

  <!-- CATEGORIES -->
  <section class="categories">
    <div class="section-header">
      <h2>Shop By Category</h2>
      <a href="#">Explore</a>
    </div>

    <div class="category-grid">
      <div class="category-card">
        <img
          src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />
        <h3>Electronics</h3>
      </div>

      <div class="category-card">
        <img
          src="https://images.unsplash.com/photo-1523381210434-271e8be1f52b?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />
        <h3>Fashion</h3>
      </div>

      <div class="category-card">
        <img
          src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />
        <h3>Home Essentials</h3>
      </div>

      <div class="category-card">
        <img
          src="https://images.unsplash.com/photo-1512436991641-6745cdb1723f?q=80&w=1200&auto=format&fit=crop"
          alt=""
        />
        <h3>Beauty</h3>
      </div>
    </div>
  </section>

  <!-- NEWSLETTER -->
  <section class="newsletter">
    <div class="newsletter-content">
      <h2>Subscribe To Our Newsletter</h2>

      <p>
        Get updates on new arrivals, discounts and special offers.
      </p>

      <div class="newsletter-form">
        <input type="email" placeholder="Enter your email" />
        <button>Subscribe</button>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* HERO */

.hero {
  background-image: url('https://images.unsplash.com/photo-1607082348824-0a96f2a4b9da?q=80&w=1400&auto=format&fit=crop');
  background-size: cover;
  background-position: center;
  height: 90vh;
  position: relative;
}

.overlay {
  background: rgba(0, 0, 0, 0.6);
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-content {
  color: white;
  text-align: center;
  max-width: 750px;
  padding: 20px;
}

.hero-content h1 {
  font-size: 65px;
  margin-bottom: 20px;
}

.hero-content p {
  font-size: 20px;
  line-height: 1.8;
  margin-bottom: 30px;
}

.hero-buttons {
  display: flex;
  justify-content: center;
  gap: 15px;
}

.shop-btn,
.deals-btn {
  padding: 15px 35px;
  border: none;
  cursor: pointer;
  border-radius: 6px;
  font-size: 16px;
  font-weight: bold;
}

.shop-btn {
  background: #ff9900;
}

.deals-btn {
  background: white;
}

.shop-btn:hover {
  background: #e68a00;
}

/* SERVICES */

.services {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  padding: 50px 40px;
  background: white;
}

.service-card {
  background: #f8f8f8;
  padding: 30px;
  text-align: center;
  border-radius: 10px;
  transition: 0.3s;
}

.service-card:hover {
  transform: translateY(-10px);
}

.service-card i {
  font-size: 40px;
  color: #ff9900;
  margin-bottom: 15px;
}

.service-card h3 {
  margin-bottom: 10px;
}

/* SECTION HEADER */

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.section-header a {
  text-decoration: none;
  color: #ff9900;
  font-weight: bold;
}

/* PRODUCTS */

.products-section {
  padding: 70px 40px;
  background: #f3f3f3;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
  gap: 25px;
}

.product-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  position: relative;
  transition: 0.3s;
}

.product-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

.badge {
  position: absolute;
  top: 15px;
  left: 15px;
  background: #ff9900;
  color: black;
  padding: 6px 12px;
  border-radius: 30px;
  font-size: 13px;
  font-weight: bold;
}

.product-card img {
  width: 100%;
  height: 260px;
  object-fit: cover;
}

.product-info {
  padding: 20px;
}

.ratings {
  margin: 10px 0;
  color: #ff9900;
}

.ratings span {
  color: gray;
  font-size: 14px;
}

.price {
  font-size: 24px;
  font-weight: bold;
  color: #b12704;
  margin-bottom: 15px;
}

.product-info button {
  width: 100%;
  padding: 12px;
  border: none;
  background: #ff9900;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
}

.product-info button:hover {
  background: #e68a00;
}

/* BANNER */

.banner {
  background-image: url('https://images.unsplash.com/photo-1607082350899-7e105aa886ae?q=80&w=1400&auto=format&fit=crop');
  background-size: cover;
  background-position: center;
  padding: 100px 40px;
  position: relative;
}

.banner::before {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.6);
}

.banner-text {
  position: relative;
  z-index: 1;
  color: white;
  max-width: 600px;
}

.banner-text h2 {
  font-size: 50px;
  margin-bottom: 20px;
}

.banner-text p {
  margin-bottom: 25px;
  line-height: 1.7;
}

.banner-text button {
  padding: 14px 30px;
  border: none;
  background: #ff9900;
  font-weight: bold;
  cursor: pointer;
  border-radius: 5px;
}

/* CATEGORIES */

.categories {
  padding: 70px 40px;
  background: white;
}

.category-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 25px;
}

.category-card {
  background: #f8f8f8;
  border-radius: 12px;
  overflow: hidden;
  text-align: center;
  transition: 0.3s;
}

.category-card:hover {
  transform: scale(1.03);
}

.category-card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
}

.category-card h3 {
  padding: 20px;
}

/* NEWSLETTER */

.newsletter {
  background: #131921;
  padding: 80px 20px;
}

.newsletter-content {
  max-width: 700px;
  margin: auto;
  text-align: center;
  color: white;
}

.newsletter-content h2 {
  font-size: 40px;
  margin-bottom: 20px;
}

.newsletter-content p {
  margin-bottom: 30px;
}

.newsletter-form {
  display: flex;
  gap: 10px;
  justify-content: center;
}

.newsletter-form input {
  width: 70%;
  padding: 15px;
  border: none;
  border-radius: 5px;
}

.newsletter-form button {
  padding: 15px 30px;
  border: none;
  background: #ff9900;
  font-weight: bold;
  border-radius: 5px;
  cursor: pointer;
}

/* MOBILE */

@media (max-width: 768px) {
  .hero-content h1 {
    font-size: 42px;
  }

  .hero-content p {
    font-size: 16px;
  }

  .hero-buttons {
    flex-direction: column;
  }

  .newsletter-form {
    flex-direction: column;
  }

  .newsletter-form input {
    width: 100%;
  }

  .banner-text h2 {
    font-size: 35px;
  }
}
</style>