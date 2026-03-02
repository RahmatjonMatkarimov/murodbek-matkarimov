<script setup>
import {
  Instagram,
  Send,
  Phone,
  ArrowRight,
  Layout,
  MessageSquare,
  Zap,
  TrendingUp
} from 'lucide-vue-next';

const services = [
  { title: 'SMM Strategiya', desc: 'Brendingiz uchun mukammal o\'sish rejasini tuzamiz.', icon: Layout },
  { title: 'Target Reklama', desc: 'Minimal budjet bilan maksimal sotuvlarga erishing.', icon: Zap },
  { title: 'Content Maker', desc: 'Ma\'noli va trenddagi kreativ videolar yaratamiz.', icon: TrendingUp },
  { title: 'Community Management', desc: 'Obunachilar bilan doimiy aloqa va ishonch.', icon: MessageSquare },
];

const socialLinks = [
  { name: 'Instagram', icon: Instagram, url: 'https://instagram.com/matkarimvv.m', color: 'bg-gradient-to-tr from-[#f9ce34] via-[#ee2a7b] to-[#6228d7]' },
  { name: 'Telegram', icon: Send, url: 'https://t.me/matkarimvv_m', color: 'bg-[#229ED9]' },
  { name: 'Telefon raqam', icon: Phone, url: 'tel:+998952791599', color: 'bg-green-600' },
];
</script>

<template>
  <div class="min-h-screen font-sans selection:bg-indigo-500 selection:text-white">
    <!-- Animated background -->
    <div class="fixed inset-0 -z-10 bg-slate-950 overflow-hidden">
      <div
        class="absolute top-[10%] left-[50%] w-[500px] h-[500px] bg-indigo-600/20 blur-[120px] rounded-full translate-x-[-50%]">
      </div>
      <div class="absolute bottom-[10%] right-[0%] w-[400px] h-[400px] bg-purple-600/10 blur-[100px] rounded-full">
      </div>
    </div>

    <!-- Main Content -->
    <main class="max-w-2xl mx-auto px-4 sm:px-6 py-12 md:py-20 flex flex-col items-center">

      <!-- Profile Header -->
      <div class="relative group mb-8">
        <div
          class="absolute -inset-1 bg-gradient-premium rounded-full blur opacity-50 group-hover:opacity-100 transition duration-1000 group-hover:duration-200">
        </div>
        <img src="/avatar.png" alt="Matkarimov Murodbek - Professional SMM Mutaxassisi"
          class="relative w-32 h-32 md:w-40 md:h-40 rounded-full border-2 border-white/20 object-cover" />
        <div
          class="absolute bottom-2 right-2 bg-green-500 w-5 h-5 rounded-full border-4 border-slate-900 animate-pulse">
        </div>
      </div>

      <!-- Text Content -->
      <div class="text-center space-y-4 mb-12">
        <h1 class="text-2xl sm:text-3xl md:text-5xl font-bold tracking-tight px-2">
          Salom, Men <span class="inline-block text-gradient italic">Matkarimov Murodbek</span>
        </h1>
        <p class="text-lg sm:text-xl text-slate-400 font-light px-4">
          Professional SMM mutaxassisi & Digital Marketolog
        </p>
        <p class="text-slate-500 max-w-md mx-auto leading-relaxed text-sm sm:text-base px-6">
          Brendingizni ijtimoiy tarmoqlarda yuksaltiraman. Faqatgina "follow" emas, balki "sotuv" uchun ishlaymiz.
        </p>
      </div>


      <!-- Services List -->
      <div class="w-full space-y-4 mb-12 px-2">
        <h2 class="text-xs font-semibold text-slate-500 uppercase tracking-widest mb-6 text-center sm:text-left">
          Xizmatlarim</h2>
        <div class="grid grid-cols-1 gap-4">
          <div v-for="service in services" :key="service.title"
            class="glass-card p-4 sm:p-5 rounded-2xl flex items-start gap-4 hover:border-indigo-500/50 transition-colors group">
            <div class="p-3 bg-indigo-500/10 rounded-xl group-hover:bg-indigo-500/20 transition-colors shrink-0">
              <component :is="service.icon" class="w-5 h-5 sm:w-6 sm:h-6 text-indigo-400" />
            </div>
            <div>
              <h3 class="font-semibold text-white mb-1 text-sm sm:text-base">{{ service.title }}</h3>
              <p class="text-xs sm:text-sm text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Social & Contact Links -->
      <div class="w-full space-y-4 px-2">
        <h2 class="text-xs font-semibold text-slate-500 uppercase tracking-widest mb-6 text-center">Men bilan bog'laning
        </h2>

        <div v-for="link in socialLinks" :key="link.name" class="w-full">
          <a :href="link.url" target="_blank" rel="noopener noreferrer"
            class="group relative flex items-center justify-between w-full p-1 rounded-2xl overflow-hidden active:scale-[0.98] transition-transform">
            <div :class="[link.color]" class="absolute inset-0 opacity-10 group-hover:opacity-20 transition-opacity">
            </div>
            <div
              class="relative flex items-center gap-4 bg-slate-900/50 w-full p-4 rounded-xl border border-white/5 group-hover:border-white/10 transition-all">
              <div :class="[link.color]" class="p-2 rounded-lg text-white shrink-0">
                <component :is="link.icon" class="w-5 h-5 sm:w-6 sm:h-6" />
              </div>
              <span class="font-medium text-base sm:text-lg text-slate-200">{{ link.name }}</span>
              <ArrowRight
                class="ml-auto w-4 h-4 sm:w-5 sm:h-5 text-slate-600 group-hover:text-white transition-all transform translate-x-0 group-hover:translate-x-1" />
            </div>
          </a>
        </div>
      </div>

      <!-- Footer -->
      <footer class="mt-6 text-slate-600 text-[10px] sm:text-sm text-center w-full border-t border-white/5 pt-10">
        &copy; 2026 Matkarimov Murodbek. Barcha huquqlar himoyalangan.
      </footer>
    </main>
  </div>
</template>

<style>
/* Basic animations */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

main>* {
  animation: fadeIn 0.8s ease-out forwards;
}

main>*:nth-child(2) {
  animation-delay: 0.1s;
}

main>*:nth-child(3) {
  animation-delay: 0.2s;
}

main>*:nth-child(4) {
  animation-delay: 0.3s;
}

main>*:nth-child(5) {
  animation-delay: 0.4s;
}

main>*:nth-child(6) {
  animation-delay: 0.5s;
}
</style>
