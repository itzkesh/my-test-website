<template>
  <header class="header">

    <!-- LOGO -->
    <div class="logo">
      <h1>ShopSphere</h1>
    </div>

    <!-- SEARCH BAR -->
    <div class="search-box">
      <input
        type="text"
        placeholder="Search products, brands and categories..."
      />
      <button>🔍</button>
    </div>

    <!-- NAV LINKS -->
    <nav class="nav-links">

      <router-link to="/" class="nav-item">Home</router-link>
      <router-link to="/about" class="nav-item">About</router-link>
      <router-link to="/contact" class="nav-item">Contact</router-link>

      <!-- NEW SIGN UP -->
      <router-link to="/signup" class="nav-item signup">
        Sign Up
      </router-link>

    </nav>

    <!-- CART -->
    <div class="actions">
      <button class="cart-btn">🛒 Cart</button>
    </div>

  </header>
</template>

<style scoped>

/* HEADER */
.header {
  background: linear-gradient(135deg, #131921, #232f3e);
  color: white;
  padding: 15px 30px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  position: sticky;
  top: 0;
  z-index: 1000;
}

/* LOGO */
.logo h1 {
  font-size: 24px;
  color: #ff9900;
  font-weight: bold;
}

/* SEARCH BAR */
.search-box {
  flex: 1;
  display: flex;
  max-width: 600px;
  background: white;
  border-radius: 8px;
  overflow: hidden;
}

.search-box input {
  flex: 1;
  padding: 12px;
  border: none;
  outline: none;
  font-size: 14px;
}

.search-box button {
  background: #ff9900;
  border: none;
  padding: 0 18px;
  cursor: pointer;
}

/* NAV */
.nav-links {
  display: flex;
  gap: 20px;
  align-items: center;
}

.nav-item {
  color: white;
  text-decoration: none;
  font-weight: 500;
  transition: 0.3s;
}

.nav-item:hover {
  color: #ff9900;
}

/* SIGN UP SPECIAL STYLE */
.signup {
  background: #ff9900;
  padding: 6px 12px;
  border-radius: 6px;
  color: black;
  font-weight: bold;
}

.signup:hover {
  background: #e68a00;
  color: black;
}

/* CART */
.cart-btn {
  background: #ff9900;
  border: none;
  padding: 10px 15px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.cart-btn:hover {
  background: #e68a00;
  transform: scale(1.05);
}

/* MOBILE */
@media (max-width: 900px) {
  .header {
    flex-direction: column;
    align-items: stretch;
  }

  .search-box {
    width: 100%;
  }

  .nav-links {
    justify-content: center;
    flex-wrap: wrap;
  }
}

</style>