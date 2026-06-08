<script setup>
import About from './components/About.vue';
import Header from './components/Header.vue';
import Main from './components/Main.vue';
import Footer from './components/Footer.vue';
</script>

<template>
  <Header/>
  <Main/>
  <About/>
  <Footer/>
</template>

<style>
html {
  scroll-behavior: smooth;
}

/* Анимация появления секций при скролле */
.fade-in-section {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.8s ease-out, transform 0.8s ease-out;
}

.fade-in-section.is-visible {
  opacity: 1;
  transform: translateY(0);
}
</style>
