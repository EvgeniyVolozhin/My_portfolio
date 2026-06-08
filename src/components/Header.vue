<template>
    <div>
        <header class="bg-[#221F1F] w-full top-0 fixed z-50">
            <div class="container px-4 py-4 md:px-[65px] md:py-[50px]">
                <div class="flex justify-between items-center">
                    <h1 class="text-[#FFFFFF] font-['Inter'] font-bold text-[20px] md:text-[32px] leading-none tracking-normal">
                        Evgeniy<span class="font-normal text-[20px] md:text-[32px] leading-none tracking-normal">Volozhin</span>
                    </h1>
                    <!-- Бургер-кнопка -->
                    <button @click="menuOpen = !menuOpen" class="md:hidden flex flex-col gap-[5px] p-2 min-h-[44px] min-w-[44px] items-center justify-center" aria-label="Меню">
                        <span class="block w-6 h-[2px] bg-white transition" :class="menuOpen ? 'rotate-45 translate-y-[3.5px]' : ''"></span>
                        <span class="block w-6 h-[2px] bg-white transition" :class="menuOpen ? 'opacity-0' : ''"></span>
                        <span class="block w-6 h-[2px] bg-white transition" :class="menuOpen ? '-rotate-45 -translate-y-[3.5px]' : ''"></span>
                    </button>
                    <!-- Десктоп навигация -->
                    <nav class="hidden md:flex gap-[40px]">
                        <a href="#home" class="text-[#FFFFFF] hover:text-[#A6BBCC] transition font-normal text-[27px] leading-none tracking-normal nav-link">Главная</a>
                        <a href="#about" class="text-[#FFFFFF] hover:text-[#A6BBCC] font-normal text-[27px] leading-none tracking-normal transition nav-link">Обо мне</a>
                        <a href="#work" class="text-[#FFFFFF] hover:text-[#A6BBCC] font-normal text-[27px] leading-none tracking-normal transition nav-link">Работы</a>
                    </nav>
                    <div class="hidden md:block">
                        <a href="https://github.com/EvgeniyVolozhin">
                            <img class="w-[68px] h-[63px]" src="./../assets/icon//git.png" alt="">
                        </a>
                    </div>
                </div>
                <!-- Мобильное меню -->
                <div v-show="menuOpen" class="md:hidden mt-4 flex flex-col items-center gap-4 pb-4 mobile-menu">
                    <a @click="menuOpen = false" href="#home" class="text-[#FFFFFF] hover:text-[#A6BBCC] transition font-normal text-[20px]">Главная</a>
                    <a @click="menuOpen = false" href="#about" class="text-[#FFFFFF] hover:text-[#A6BBCC] font-normal text-[20px] transition">Обо мне</a>
                    <a @click="menuOpen = false" href="#work" class="text-[#FFFFFF] hover:text-[#A6BBCC] font-normal text-[20px] transition">Работы</a>
                    <a href="https://github.com/EvgeniyVolozhin">
                        <img class="w-[50px] h-[46px]" src="./../assets/icon//git.png" alt="">
                    </a>
                </div>
            </div>
        </header>
    </div>
</template>

<script>
export default {
    data() {
        return { menuOpen: false }
    }
}
</script>

<style scoped>
/* Анимация для ссылок навигации */
.nav-link {
    position: relative;
}

.nav-link::after {
    content: '';
    position: absolute;
    bottom: -2px;
    left: 0;
    width: 0;
    height: 2px;
    background-color: #F54D22;
    transition: width 0.3s ease;
}

.nav-link:hover::after {
    width: 100%;
}

/* Анимация мобильного меню */
.mobile-menu {
    animation: slideDown 0.3s ease-out;
}

@keyframes slideDown {
    from {
        opacity: 0;
        transform: translateY(-10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
</style>
