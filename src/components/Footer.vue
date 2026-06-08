<template>
    <footer class="bg-[#1a1818] py-8 md:py-12 px-6 border-t border-[#333]">
        <div class="container mx-auto px-4 md:px-[90px]">
            <div class="flex flex-col md:flex-row justify-between items-center gap-6 md:gap-8">
                <!-- Имя -->
                <div class="text-center md:text-left">
                    <h3 class="text-[#FFFFFF] font-bold text-[18px] md:text-[24px]">
                        Evgeniy <span class="font-normal">Volozhin</span>
                    </h3>
                    <p class="text-[#A6BBCC] text-[14px] md:text-[16px] mt-1">Full Stack Developer</p>
                </div>

                <!-- Контакты -->
                <div class="flex flex-col items-center md:items-end gap-3">
                    <div class="flex gap-4 md:gap-6">
                        <!-- Telegram -->
                        <a href="https://t.me/+375293853500" target="_blank" rel="noopener noreferrer"
                            class="group flex items-center gap-2 text-[#A6BBCC] hover:text-[#F54D22] transition-all duration-300"
                            aria-label="Telegram">
                            <!-- Lucide Send icon -->
                            <svg class="w-6 h-6 md:w-7 md:h-7 transition-transform duration-300 group-hover:scale-110" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" viewBox="0 0 24 24">
                                <line x1="22" y1="2" x2="11" y2="13"></line>
                                <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
                            </svg>
                            <span class="text-[14px] md:text-[16px]">Telegram</span>
                        </a>

                        <!-- Viber -->
                        <a href="viber://chat?number=%2B375293853500" target="_blank" rel="noopener noreferrer"
                            class="group flex items-center gap-2 text-[#A6BBCC] hover:text-[#F54D22] transition-all duration-300"
                            aria-label="Viber">
                            <!-- Lucide Phone icon -->
                            <svg class="w-6 h-6 md:w-7 md:h-7 transition-transform duration-300 group-hover:scale-110" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" viewBox="0 0 24 24">
                                <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
                            </svg>
                            <span class="text-[14px] md:text-[16px]">Viber</span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </footer>
</template>

<script>
export default {
    name: 'FooterBlock'
}
</script>

<style scoped>
footer {
    animation: fadeInUp 0.6s ease-out;
}

@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
</style>
