<template>
  <div>
    <!-- Hero Section -->
    <section id="home" class="pt-[70px] pb-[15px] px-6 min-h-screen flex items-center bg-[#221F1F]">
      <div class="container mx-auto">
        <div class="flex flex-col md:flex-row items-center justify-between gap-[20px] pl-4 md:pl-[90px]">
          <div class="flex-1 text-center md:text-left hero-content">
            <p class="text-[#FFFFFF] font-medium text-[20px] md:text-[28px] leading-none animate-text">
              Привет, я Женя
            </p>
            <h1 class="font-extrabold text-[48px] md:text-[100px] leading-[56px] md:leading-[116px] text-[#A6BBCC] mb-6 animate-text" style="animation-delay: 0.2s">
              Full stack <br /> 
              Developer
            </h1>
            <a 
              href="#contact" 
              class="inline-block bg-[#F54D22] text-white px-6 py-3 md:px-8 md:py-4 font-extrabold text-[18px] md:text-[26px] rounded-lg hover:bg-[#d43d18] transition min-h-[44px] animate-btn"
              style="animation-delay: 0.4s"
            >
              Мои контакты
            </a>
          </div>
          
          <!-- Изображение -->
          <div class="flex-1 flex justify-center mt-6 md:mt-0 animate-image" style="animation-delay: 0.3s">
            <img src="./../assets/icon/hero1.png" alt="hero1" class="max-w-[80%] md:max-w-full h-auto floating">
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'HomePage'
}
</script>

<style scoped>
/* Анимация появления текста */
.animate-text {
  animation: fadeInUp 0.8s ease-out both;
}

.animate-btn {
  animation: fadeInUp 0.8s ease-out both;
}

.animate-image {
  animation: fadeInScale 1s ease-out both;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInScale {
  from {
    opacity: 0;
    transform: scale(0.8);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

/* Плавающая анимация для изображения */
.floating {
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-15px);
  }
}

/* Пульсация для кнопки */
.animate-btn:hover {
  animation: pulse 0.5s ease-in-out;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}
</style>
