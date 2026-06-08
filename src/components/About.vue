<template>
    <div>
        <!-- About Section -->
        <section id="about" class="py-12 md:py-20 px-6 bg-[#221F1F]">
            <div class="container mx-auto px-4 md:px-[90px]">
                <div class="flex flex-col items-center text-center">
                    <div class="flex flex-row items-center gap-4 md:gap-6 mb-8 md:mb-12 w-full scroll-animate">
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                        <h2 class="text-[#A6BBCC] font-extrabold text-[36px] md:text-[75px] leading-[44px] md:leading-[116px] whitespace-nowrap">
                            обо мне
                        </h2>
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                    </div>

                    <p class="text-white font-normal text-[16px] md:text-[24px] leading-[28px] md:leading-[44px] max-w-4xl mx-auto mb-12 md:mb-20 scroll-animate">
                        Превращаю идеи в работающие продукты. Как Full Stack разработчик, создаю красивые интерфейсы и
                        надежную серверную логику. Мой код — это мост между дизайном и функциональностью.
                    </p>

                    <div class="flex flex-row items-center gap-4 md:gap-6 mb-8 md:mb-12 w-full scroll-animate">
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                        <h2 class="text-[#A6BBCC] font-extrabold text-[36px] md:text-[75px] leading-[44px] md:leading-[116px] whitespace-nowrap">
                            Мой stack
                        </h2>
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                    </div>

                    <img class="w-[300px] md:w-[500px] h-auto mb-12 md:mb-20 scroll-animate stack-image" src="./../assets/icon/stack.png" alt="stack">

                    <div class="flex flex-row items-center gap-4 md:gap-6 mb-8 md:mb-12 w-full scroll-animate">
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                        <h2 class="text-[#A6BBCC] font-extrabold text-[36px] md:text-[75px] leading-[44px] md:leading-[116px] whitespace-nowrap">
                            Мои работы
                        </h2>
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 md:gap-6 w-full justify-items-center">
                        <img class="w-full md:w-[500px] h-auto md:h-[500px] object-cover rounded-lg scroll-animate work-card" src="./../assets/1.png" alt="work 1">
                        <img class="w-full md:w-[500px] h-auto md:h-[500px] object-cover rounded-lg scroll-animate work-card" style="animation-delay: 0.1s" src="./../assets/2.png" alt="work 2">
                        <img class="w-full md:w-[500px] h-auto md:h-[500px] object-cover rounded-lg scroll-animate work-card" style="animation-delay: 0.2s" src="./../assets/3.png" alt="work 3">
                        <img class="w-full md:w-[500px] h-auto md:h-[500px] object-cover rounded-lg scroll-animate work-card" style="animation-delay: 0.3s" src="./../assets/4.png" alt="work 4">
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="py-12 md:py-20 px-6 bg-[#221F1F]">
            <div class="container mx-auto px-4 md:px-[90px]">
                <div class="flex flex-col items-center text-center">
                    <div class="flex flex-row items-center gap-4 md:gap-6 mb-8 md:mb-12 w-full scroll-animate">
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                        <h2 class="text-[#A6BBCC] font-extrabold text-[28px] md:text-[75px] leading-[36px] md:leading-[116px] whitespace-nowrap">
                            Связаться со мной
                        </h2>
                        <div class="flex-1 h-[1px] md:h-1 bg-white opacity-100"></div>
                    </div>

                    <p class="text-white font-normal text-[16px] md:text-[24px] leading-[28px] md:leading-[44px] max-w-4xl mx-auto mb-8 md:mb-12 scroll-animate">
                        Буду рад узнать о вашем проекте и том, чем я могу помочь. Пожалуйста, заполните форму, и я
                        свяжусь с вами как можно скорее.
                    </p>

                    <form class="max-w-2xl mx-auto w-full scroll-animate">
                        <div class="mb-4 md:mb-6 text-left">
                            <label class="text-white font-medium text-[16px] md:text-[20px] mb-2 block">Имя</label>
                            <input type="text"
                                class="w-full px-4 py-3 bg-transparent border border-white rounded-lg text-white focus:outline-none focus:border-[#F54D22] transition min-h-[44px]"
                                placeholder="Ваше имя">
                        </div>

                        <div class="mb-4 md:mb-6 text-left">
                            <label class="text-white font-medium text-[16px] md:text-[20px] mb-2 block">Почта</label>
                            <input type="email"
                                class="w-full px-4 py-3 bg-transparent border border-white rounded-lg text-white focus:outline-none focus:border-[#F54D22] transition min-h-[44px]"
                                placeholder="your@email.com">
                        </div>

                        <div class="mb-6 md:mb-8 text-left">
                            <label class="text-white font-medium text-[16px] md:text-[20px] mb-2 block">Сообщение</label>
                            <textarea rows="5"
                                class="w-full px-4 py-3 bg-transparent border border-white rounded-lg text-white focus:outline-none focus:border-[#F54D22] transition"
                                placeholder="Ваше сообщение..."></textarea>
                        </div>

                        <button type="submit"
                            class="bg-[#F54D22] text-white px-6 py-3 md:px-8 md:py-4 font-extrabold text-[16px] md:text-[20px] rounded-lg hover:bg-[#d43d18] transition w-full md:w-auto min-h-[44px] submit-btn"
                            onclick="window.location.href='mailto:eugene.volojin@gmail.com'">
                            Отправить сообщение
                        </button>
                    </form>
                </div>
            </div>
        </section>
    </div>
</template>

<script>
export default {
    name: 'HomePage',
    mounted() {
        this.initScrollAnimation();
    },
    methods: {
        initScrollAnimation() {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('is-visible');
                    }
                });
            }, {
                threshold: 0.1,
                rootMargin: '0px 0px -50px 0px'
            });

            document.querySelectorAll('.scroll-animate').forEach(el => {
                observer.observe(el);
            });
        }
    }
}
</script>

<style scoped>
/* Анимация появления при скролле */
.scroll-animate {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.8s ease-out, transform 0.8s ease-out;
}

.scroll-animate.is-visible {
    opacity: 1;
    transform: translateY(0);
}

/* Анимация для карточек работ */
.work-card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.work-card:hover {
    transform: scale(1.03);
    box-shadow: 0 10px 30px rgba(245, 77, 34, 0.3);
}

/* Анимация для изображения стека */
.stack-image {
    transition: transform 0.5s ease;
}

.stack-image:hover {
    transform: rotate(2deg) scale(1.02);
}

/* Анимация для кнопки отправки */
.submit-btn {
    position: relative;
    overflow: hidden;
}

.submit-btn::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
    transition: left 0.5s ease;
}

.submit-btn:hover::before {
    left: 100%;
}
</style>
