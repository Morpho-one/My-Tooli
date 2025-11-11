<template>
  <div class="home-page">
    <!-- Navbar -->
   <!-- Navbar -->
<nav class="navbar custom-navbar bg-white ">
  <div class="navbar-inner">

    
    <!-- Left: Logo -->
    <a class="navbar-brand d-flex align-items-center m-0" href="#">
      <img src="@/assets/PrimaryLogo.svg" alt="Toolii Logo" class="brand-logo" />
    </a>

    <!-- Right: Nav Links -->
    <div class="nav-links">
      <a href="#" class="nav-link-custom text-decoration-none">Security</a>
      <a href="#" class="nav-link-custom text-decoration-none">Login</a>
      <button class="sign-up-btn">Sign Up</button>
    </div>
  </div>
</nav>

<!-- Left image -->
 <div class="container mt-5">
  <div class="row align-items-center"  style="display: flex;">
    <!-- Left image -->
    <div class="col-md-6 text-center">
      <div class="avatar-wrapper">
        <img src="@/assets/Shadow-avatar.png" alt="Avatar" class="img-fluid hero-avatar" />
      </div>
    </div>
            <!-- Right heading -->
  <div class="col-md-6 position-relative" style="bottom:1vw;">
    <h1 class="fw-bold display-5 hero-heading">
      Streamline Your <br />
      Medical <br />
      Document Upload
    </h1>

    <p class="mt-4 fs-6 lh-lg fw-medium" style="color: #202224; font-family: 'Poppins', sans-serif;">
  Automatically allocate medical documents to patient’s file or the doctor’s <br> inbox
  with our AI-powered software in just 15 seconds. Medical Document Reception tool
  provides a modern, efficient, and secure solution to medical document management.
</p>



   




<div class="d-flex gap-3 mt-4">
  <!-- Get Started Button -->
  <button 
    type="button"
    @click="onSignupClick"
    class="btn btn-primary fw-semibold px-4 py-2 shadow"
    style="background: linear-gradient(to bottom, #756fff 0%, #756fff 30%, #756fff 100%);">
    Get Started
  </button>

  <!-- Learn More Button -->
  <button
    type="button"
    @click="() => window.open('https://medicaldocumentupload.com.au/', '_blank')"
    class="btn fw-semibold px-4 py-2"
    style="color: #756fff; border: 2px solid #756fff; background-color: #fff;"
    onmouseover="this.style.backgroundColor='#f5f2ff';"
    onmouseout="this.style.backgroundColor='#fff';">
    Learn More
  </button>
</div>

<div  class="d-flex gap-2 mt-5 "  style="margin-left: -40px;">

 <img src="@/assets/CyberCert.svg" alt="google"  style="width: 140px; height: 80px;"  />
 <img src="@/assets/Best.svg" alt="google" style="width: 220px; height: 80px; margin-left:-25px"  />
 <img src="@/assets/CSCAU.svg" alt="google" style="width: 140px; height: 80px; margin-left:-20px"  />

</div>
</div>

            <div>

              
            </div>
            </div>
            </div>


   
  </div>
</template>

<script>
import $ from "jquery";

export default {
  name: "Home",
  mounted() {
    // Example jQuery behavior: hover animation on Sign Up button
    $(".sign-up-btn").hover(
      function () {
        $(this).css("box-shadow", "0 4px 12px rgba(108, 99, 255, 0.4)");
      },
      function () {
        $(this).css("box-shadow", "none");
      }
    );
  },
};
</script>

<style scoped>
/* Typography & base */
.home-page {
  font-family: "Segoe UI", Roboto, sans-serif;
  color: #333;
}

/* Navbar */

.brand-logo {
  height: 28px;
}
.small-text {
  font-size: 0.85rem;
}
/* Links (Security, Login) */
.nav-link-custom {
  color: #000000;
  font-weight: 500;
  font-size: 1rem;
  cursor: pointer;
  transition: color 0.3s ease;
  text-decoration: none !important; /* ensure no underline */
}
.nav-link-custom:hover {
  color: #6849a3;
}

.nav-links {
 display: flex !important;
  align-items: center !important;
  gap: 1.5rem;
  text-decoration: none !important; /* ensure no underline */
  position:relative;
  right:4vw

}

.navbar-inner {
  display: flex !important;
  justify-content: space-between !important;
  align-items: center !important;
  width: 100%;
  padding: 0 2rem;
}

.navbar {
  width: 100%;
  position: relative;
  top: 0;
  left: 0;
  z-index: 1000;
}
.sign-up-btn {
  background: linear-gradient(to bottom, #756fff 0%, #756fff 30%, #756fff 100%);
  color: #ffffff;
  padding: 8px 22px;
  border: none;
  border-radius: 0.5rem;
  font-family: "Poppins", "Segoe UI", sans-serif;
  font-weight: 600; /* semi-bold */
  box-shadow: 0 4px 10px rgba(117, 111, 255, 0.4);
  transition: opacity 0.3s ease, transform 0.2s ease;
  cursor: pointer;
}
.sign-up-btn:hover {
  opacity: 0.9;
  transform: translateY(-1px);
}

/* Hero Section */
.hero-section {
  padding: 6rem 0;
  background: #fff;
}
.hero-avatar {
  max-width: 750px;
  height: 610px;
  border-radius: 32px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
  background: linear-gradient(145deg, #f2e6ff, #e3d7ff);
  margin-top:10vh;
  position:relative;
  left:-18vw;
}
.hero-heading {
  color: #525761;             /* custom color */
  font-weight: 600;           /* semibold */
  font-size: 3.75rem;         /* 3.75rem = 60px */
  line-height: 1.2;
}
.hero-description {
  color: #555;
  font-size: 1rem;
  max-width: 540px;
}
.btn-primary {
  background-color: #6c63ff;
  border-color: #6c63ff;
}
.btn-outline-primary {
  color: #6c63ff;
  border-color: #6c63ff;
}
.btn-outline-primary:hover {
  background-color: #6c63ff;
  color: #fff;
}

/* Trusted Logos */
.trusted-logos img {
  height: 40px;
  opacity: 0.8;
  transition: opacity 0.2s ease;
}
.trusted-logos img:hover {
  opacity: 1;
}

.avatar-wrapper {
  position: relative;
  top: 2px; /* moves the avatar upward */
}
</style>
