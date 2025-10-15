<script setup>
import Button from '@/components/ui/button/Button.vue';
import { ArrowRight, Shield, Users } from 'lucide-vue-next';
import NavBar from '@/components/NavMenu.vue';
const heroImage = '/images/law-firm-hero.jpg';
</script>

<template>
  <section id="beranda" class="relative min-h-screen flex flex-col">
    <div class="absolute inset-0">
      <img
        :src="heroImage"
        alt="Kantor Firma Hukum Professional"
        class="w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-neutral-900/70"></div>
    </div>
    
    <!-- Navbar positioned at top -->
    <NavBar :transparent-bg="true" />
    
    <!-- Hero content centered -->
    <div class="relative flex-1 flex items-center">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-white w-full">
        <div class="max-w-3xl">
        <h1 class="text-4xl md:text-6xl font-bold mb-6 leading-tight">
          Solusi Hukum
          <span class="text-yellow-400 block">Terpercaya</span>
          untuk Indonesia
        </h1>
        
        <p class="text-xl md:text-2xl mb-8 text-gray-200 leading-relaxed">
          Firma hukum terdepan dengan pengalaman lebih dari 15 tahun melayani klien 
          di seluruh Indonesia. Kami menyediakan solusi hukum komprehensif dengan 
          standar internasional.
        </p>
        
        <div class="flex flex-col sm:flex-row gap-4 mb-12">
          <Button class="bg-yellow-400 hover:bg-yellow-500 text-gray-900 font-semibold px-8 py-3 rounded-lg transition-all duration-300 group">
            Konsultasi Sekarang
            <ArrowRight class="ml-2 h-5 w-5 group-hover:translate-x-1 transition-transform" />
          </Button>
          <Button class="border-2 border-yellow-400 text-yellow-400 hover:bg-yellow-400 hover:text-gray-900 font-semibold px-8 py-3 rounded-lg transition-all duration-300">
            Pelajari Layanan Kami
          </Button>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="flex items-center space-x-3">
            <Shield class="h-8 w-8 text-yellow-400 flex-shrink-0" />
            <div>
              <h3 class="font-semibold text-lg">Perlindungan Hukum Terjamin</h3>
              <p class="text-gray-300">Advokat bersertifikat dengan rekam jejak terpercaya</p>
            </div>
          </div>
          <div class="flex items-center space-x-3">
            <Users class="h-8 w-8 text-yellow-400 flex-shrink-0" />
            <div>
              <h3 class="font-semibold text-lg">1000+ Klien Puas</h3>
              <p class="text-gray-300">Dipercaya oleh individu dan perusahaan besar</p>
            </div>
          </div>
        </div>
        </div>
      </div>
    </div>
  </section>
</template>