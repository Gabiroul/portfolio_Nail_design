<template>
  <q-page>
    <!-- Header Navigation -->
    <header class="fixed top-0 w-full backdrop-blur-md z-50 border-b border-rose-100"
      style="background-color: oklch(0.98 0.01 20 / 0.8);">
      <div class="container mx-auto px-6">
        <nav class="flex justify-between items-center py-4">
          <!-- Logo -->
          <div class="flex items-center space-x-2">
            <div class="w-10 h-10 bg-gradient-brand rounded-full flex items-center justify-center shadow-lg">
              <q-icon name="auto_awesome" class="text-white text-lg" />
            </div>
            <span class="text-2xl font-bold text-gradient-brand">
              Clarac Nails
            </span>
          </div>

          <!-- Desktop Navigation -->
          <div class="hidden md:flex items-center space-x-8">
            <a href="#inicio" class="nav-link">Início</a>
            <a href="#sobre" class="nav-link">Sobre</a>
            <a href="#servicos" class="nav-link">Serviços</a>
            <a href="#portfolio" class="nav-link">Portfólio</a>
            <a href="#depoimentos" class="nav-link">Depoimentos</a>
            <a href="#contato" class="nav-link">Contato</a>
          </div>

          <!-- CTA Button -->
          <div class="hidden md:block">
            <q-btn @click="agendarHorario"
              class="bg-gradient-brand text-white px-6 py-2 rounded-full font-medium hover:shadow-lg transition-all duration-300"
              no-caps>
              Agende seu Horário
            </q-btn>
          </div>

          <!-- Mobile Menu Button -->
          <q-btn flat round icon="menu" class="md:hidden text-rose-500" @click="toggleMobileMenu" />
        </nav>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-t border-rose-100">
        <div class="px-6 py-4 space-y-4">
          <a href="#inicio" class="block py-2 text-gray-700 hover:text-rose-500">Início</a>
          <a href="#sobre" class="block py-2 text-gray-700 hover:text-rose-500">Sobre</a>
          <a href="#servicos" class="block py-2 text-gray-700 hover:text-rose-500">Serviços</a>
          <a href="#portfolio" class="block py-2 text-gray-700 hover:text-rose-500">Portfólio</a>
          <a href="#depoimentos" class="block py-2 text-gray-700 hover:text-rose-500">Depoimentos</a>
          <a href="#contato" class="block py-2 text-gray-700 hover:text-rose-500">Contato</a>
          <q-btn @click="agendarHorario" class="w-full bg-gradient-brand text-white py-2 rounded-full font-medium"
            no-caps>
            Agende seu Horário
          </q-btn>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="relative min-h-screen flex items-center justify-center overflow-hidden">
      <!-- Background Elements -->
      <div class="absolute inset-0 bg-gradient-nude"></div>
      <div
        class="absolute top-20 right-10 w-72 h-72 bg-gradient-to-br from-rose-300/20 to-pink-400/20 rounded-full blur-3xl">
      </div>
      <div
        class="absolute bottom-20 left-10 w-96 h-96 bg-gradient-to-br from-pink-300/15 to-rose-400/15 rounded-full blur-3xl">
      </div>

      <div class="container mx-auto px-6 relative z-10">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <!-- Content -->
          <div class="text-center md:text-left">
            <h1 class="text-5xl md:text-7xl font-bold mb-6 leading-tight">
              <span class="text-gradient-brand">
                Clara
              </span>
              <br>
              <span class="text-highlight">Evelyn</span>
            </h1>
            <p class="text-xl md:text-2xl text-brand mb-4 font-light">
              Nail Designer Especialista
            </p>
            <p class="text-lg text-gray-500 mb-8 max-w-lg">
              "Transformando suas unhas em obras de arte com técnicas avançadas,
              materiais premium e um toque único de criatividade."
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <q-btn @click="agendarHorario"
                class="bg-gradient-brand text-white px-8 py-3 rounded-full text-lg font-medium hover:shadow-xl transition-all duration-300 transform hover:scale-105"
                no-caps>
                <q-icon name="schedule" class="mr-2" />
                Agende seu Horário
              </q-btn>
              <q-btn @click="verPortfolio" flat
                class="text-rose-500 border-2 border-rose-500 px-8 py-3 rounded-full text-lg font-medium hover:bg-rose-500 hover:text-white transition-all duration-300"
                no-caps>
                <q-icon name="photo_library" class="mr-2" />
                Ver Portfólio
              </q-btn>
            </div>
          </div>

          <!-- Hero Image -->
          <div class="flex justify-center md:justify-end">
            <div class="relative">
              <div
                class="w-80 h-80 md:w-96 md:h-96 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center shadow-2xl overflow-hidden">
                <img src="/nailDesign.png" alt="Nail Design Clara Evelyn"
                  class="w-full h-full object-cover rounded-full" />
              </div>
              <!-- Floating Elements -->
              <div
                class="absolute -top-4 -right-4 w-20 h-20 bg-white rounded-full shadow-lg flex items-center justify-center animate-bounce">
                <q-icon name="favorite" class="text-rose-400 text-2xl" />
              </div>
              <div
                class="absolute -bottom-4 -left-4 w-16 h-16 bg-gradient-to-br from-pink-400 to-rose-500 rounded-full shadow-lg flex items-center justify-center animate-pulse">
                <q-icon name="star" class="text-xl" />
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Scroll Indicator -->
      <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2">
        <div class="animate-bounce">
          <q-icon name="keyboard_arrow_down" class="text-rose-400 text-3xl" />
        </div>
      </div>
    </section>

    <!-- Sobre Mim Section -->
    <section id="sobre" class="py-20 bg-surface-light">
      <div class="container mx-auto px-6">
        <div class="max-w-6xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-4">
              <span class="text-gradient-brand">
                Sobre Mim
              </span>
            </h2>
            <p class="text-xl text-gray-600 max-w-3xl mx-auto">
              Conheça a paixão e experiência por trás de cada trabalho personalizado
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-12 items-center">
            <!-- Image -->
            <div class="flex justify-center">
              <div class="relative">
                <div
                  class="w-80 h-80 bg-gradient-to-br from-rose-100 to-pink-100 rounded-2xl flex items-center justify-center shadow-xl overflow-hidden">
                  <img src="/proficional.png" alt="Clara Evelyn - Nail Designer Profissional"
                    class="w-full h-full object-cover rounded-2xl" />
                </div>
                <!-- Decorative Elements -->
                <div
                  class="absolute -top-6 -right-6 w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full">
                </div>
                <div
                  class="absolute -bottom-6 -left-6 w-8 h-8 bg-gradient-to-br from-pink-400 to-rose-500 rounded-full">
                </div>
              </div>
            </div>

            <!-- Content -->
            <div>
              <h3 class="text-3xl font-bold text-brand mb-6">Clara Evelyn</h3>
              <p class="text-lg text-gray-600 mb-6 leading-relaxed">
                Com mais de 5 anos de experiência no universo do nail design, transformei minha paixão
                pela arte em unhas em uma carreira dedicada à excelência e inovação.
              </p>
              <p class="text-lg text-gray-600 mb-8 leading-relaxed">
                Especializada em técnicas avançadas de alongamento, nail art personalizada e cuidados
                premium para as mãos, cada trabalho é uma obra única que reflete a personalidade e
                estilo de cada cliente.
              </p>

              <!-- Especialidades -->
              <div class="grid grid-cols-2 gap-4 mb-8">
                <div class="flex items-center">
                  <div class="w-3 h-3 bg-rose-400 rounded-full mr-3"></div>
                  <span class="text-gray-700">Nail Art Personalizada</span>
                </div>
                <div class="flex items-center">
                  <div class="w-3 h-3 bg-rose-400 rounded-full mr-3"></div>
                  <span class="text-gray-700">Alongamento Profissional</span>
                </div>
                <div class="flex items-center">
                  <div class="w-3 h-3 bg-rose-400 rounded-full mr-3"></div>
                  <span class="text-gray-700">Técnicas Avançadas</span>
                </div>
                <div class="flex items-center">
                  <div class="w-3 h-3 bg-rose-400 rounded-full mr-3"></div>
                  <span class="text-gray-700">Materiais Premium</span>
                </div>
              </div>

              <!-- Stats -->
              <div class="grid grid-cols-3 gap-6">
                <div class="text-center">
                  <div class="text-3xl font-bold text-rose-500 mb-2">500+</div>
                  <div class="text-sm text-gray-600">Clientes Satisfeitas</div>
                </div>
                <div class="text-center">
                  <div class="text-3xl font-bold text-rose-500 mb-2">5+</div>
                  <div class="text-sm text-gray-600">Anos de Experiência</div>
                </div>
                <div class="text-center">
                  <div class="text-3xl font-bold text-rose-500 mb-2">100%</div>
                  <div class="text-sm text-gray-600">Dedicação</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Serviços Section -->
    <section id="servicos" class="py-20 bg-gradient-to-br from-rose-50 to-pink-50">
      <div class="container mx-auto px-6">
        <div class="max-w-6xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-4">
              <span class="text-gradient-brand">
                Serviços
              </span>
            </h2>
            <p class="text-xl text-gray-600 max-w-3xl mx-auto">
              Experiências únicas e personalizadas para realçar sua beleza natural
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Manicure Tradicional -->
            <div
              class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:scale-105">
              <div
                class="w-16 h-16 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mb-6">
                <q-icon name="healing" class="text-white text-2xl" />
              </div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Manicure Tradicional</h3>
              <p class="text-gray-600 mb-6 leading-relaxed">
                Cuidado completo das unhas e cutículas com técnicas tradicionais e produtos de qualidade superior.
              </p>
              <div class="text-2xl font-bold text-rose-500 mb-4">R$ 35</div>
              <ul class="text-sm text-gray-600 space-y-2">
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Limpeza e cuidado das cutículas
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Modelagem das unhas
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Esmalte de qualidade
                </li>
              </ul>
            </div>

            <!-- Alongamento -->
            <div
              class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:scale-105">
              <div
                class="w-16 h-16 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mb-6">
                <q-icon name="extension" class="text-white text-2xl" />
              </div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Alongamento</h3>
              <p class="text-gray-600 mb-6 leading-relaxed">
                Alongamento profissional com gel, fibra ou tips para unhas perfeitas e duradouras.
              </p>
              <div class="text-2xl font-bold text-rose-500 mb-4">R$ 80</div>
              <ul class="text-sm text-gray-600 space-y-2">
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Técnica avançada de alongamento
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Materiais premium
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Formato personalizado
                </li>
              </ul>
            </div>

            <!-- Nail Art -->
            <div
              class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:scale-105 md:col-span-2 lg:col-span-1">
              <div
                class="w-16 h-16 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mb-6">
                <q-icon name="palette" class="text-white text-2xl" />
              </div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Nail Art Personalizada</h3>
              <p class="text-gray-600 mb-6 leading-relaxed">
                Arte única e personalizada em suas unhas, desde designs delicados até criações mais elaboradas.
              </p>
              <div class="text-2xl font-bold text-rose-500 mb-4">R$ 15 - R$ 50</div>
              <ul class="text-sm text-gray-600 space-y-2">
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Design exclusivo e personalizado
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Técnicas variadas
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Consultoria de design
                </li>
              </ul>
            </div>

            <!-- Spa para Mãos -->
            <div
              class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:scale-105">
              <div
                class="w-16 h-16 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mb-6">
                <q-icon name="spa" class="text-white text-2xl" />
              </div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Spa para Mãos</h3>
              <p class="text-gray-600 mb-6 leading-relaxed">
                Tratamento completo de hidratação e cuidados especiais para mãos sedosas e renovadas.
              </p>
              <div class="text-2xl font-bold text-rose-500 mb-4">R$ 45</div>
              <ul class="text-sm text-gray-600 space-y-2">
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Esfoliação e hidratação
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Massagem relaxante
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Produtos nutritivos
                </li>
              </ul>
            </div>

            <!-- Manutenção -->
            <div
              class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:scale-105">
              <div
                class="w-16 h-16 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mb-6">
                <q-icon name="build" class="text-white text-2xl" />
              </div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Manutenção</h3>
              <p class="text-gray-600 mb-6 leading-relaxed">
                Cuidado contínuo para manter suas unhas sempre perfeitas e saudáveis.
              </p>
              <div class="text-2xl font-bold text-rose-500 mb-4">R$ 30</div>
              <ul class="text-sm text-gray-600 space-y-2">
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Retoque e ajustes
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Limpeza das cutículas
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="text-rose-400 mr-2" size="16px" />
                  Aplicação de base
                </li>
              </ul>
            </div>

            <!-- Pacote Completo -->
            <div
              class="bg-gradient-to-br from-rose-500 to-pink-600 rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:scale-105 text-white md:col-span-2 lg:col-span-1">
              <div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center mb-6">
                <q-icon name="star" class="text-white text-2xl" />
              </div>
              <h3 class="text-2xl font-bold mb-4">Pacote Premium</h3>
              <p class="mb-6 leading-relaxed opacity-90">
                Experiência completa com todos os cuidados: spa, alongamento, nail art e muito mais.
              </p>
              <div class="text-2xl font-bold mb-4">R$ 120</div>
              <ul class="text-sm space-y-2 opacity-90">
                <li class="flex items-center">
                  <q-icon name="check_circle" class="mr-2" size="16px" />
                  Spa completo para as mãos
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="mr-2" size="16px" />
                  Alongamento profissional
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="mr-2" size="16px" />
                  Nail art personalizada
                </li>
                <li class="flex items-center">
                  <q-icon name="check_circle" class="mr-2" size="16px" />
                  Atendimento VIP
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Portfólio Section -->
    <section id="portfolio" class="py-20 bg-surface-light">
      <div class="container mx-auto px-6">
        <div class="max-w-6xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-4">
              <span class="text-gradient-brand">
                Portfólio
              </span>
            </h2>
            <p class="text-xl text-gray-600 max-w-3xl mx-auto">
              Cada unha é uma tela em branco para criar arte única e personalizada
            </p>
          </div>

          <!-- Portfolio Categories -->
          <div class="flex flex-wrap justify-center gap-4 mb-12">
            <q-btn v-for="category in portfolioCategories" :key="category.id"
              :class="selectedCategory === category.id ? 'bg-rose-500 text-white' : 'bg-rose-100 text-rose-500'"
              @click="selectedCategory = category.id"
              class="px-6 py-2 rounded-full font-medium transition-all duration-300" no-caps>
              {{ category.name }}
            </q-btn>
          </div>

          <!-- Portfolio Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="item in filteredPortfolio" :key="item.id"
              class="group relative overflow-hidden rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 transform hover:scale-105 cursor-pointer"
              @click="openPortfolioModal(item)">
              <div class="aspect-square bg-gradient-to-br from-rose-200 to-pink-200 flex items-center justify-center">
                <q-icon name="photo_camera" class="text-rose-400 text-4xl" />
              </div>
              <div
                class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                <div class="absolute bottom-4 left-4 text-white">
                  <h3 class="font-bold text-lg">{{ item.title }}</h3>
                  <p class="text-sm opacity-90">{{ item.description }}</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Instagram CTA -->
          <div class="text-center mt-16">
            <div class="bg-gradient-to-br from-rose-50 to-pink-50 rounded-2xl p-8">
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Veja mais no Instagram</h3>
              <p class="text-gray-600 mb-6">
                Acompanhe diariamente novos trabalhos e tendências em nail design
              </p>
              <q-btn @click="openInstagram"
                class="bg-gradient-to-r from-purple-500 to-pink-500 text-white px-8 py-3 rounded-full font-medium hover:shadow-xl transition-all duration-300 transform hover:scale-105"
                no-caps>
                <q-icon name="camera_alt" class="mr-2" />
                @bellanails_oficial
              </q-btn>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Depoimentos Section -->
    <section id="depoimentos" class="py-20 bg-gradient-to-br from-rose-50 to-pink-50">
      <div class="container mx-auto px-6">
        <div class="max-w-6xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-4">
              <span class="text-gradient-brand">
                Depoimentos
              </span>
            </h2>
            <p class="text-xl text-gray-600 max-w-3xl mx-auto">
              O que nossas clientes falam sobre a experiência Bella Nails
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Depoimento 1 -->
            <div class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300">
              <div class="flex items-center mb-6">
                <div
                  class="w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mr-4">
                  <q-icon name="person" class="text-white text-xl" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-800">Maria Silva</h4>
                  <div class="flex text-yellow-400">
                    <q-icon name="star" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 italic leading-relaxed">
                "Isabella é simplesmente incrível! Suas unhas ficam perfeitas por semanas e
                o atendimento é sempre impecável. Super recomendo!"
              </p>
            </div>

            <!-- Depoimento 2 -->
            <div class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300">
              <div class="flex items-center mb-6">
                <div
                  class="w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mr-4">
                  <q-icon name="person" class="text-white text-xl" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-800">Ana Costa</h4>
                  <div class="flex text-yellow-400">
                    <q-icon name="star" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 italic leading-relaxed">
                "A criatividade da Isabella é impressionante! Cada nail art é uma obra única.
                Nunca saio de lá sem me sentir especial."
              </p>
            </div>

            <!-- Depoimento 3 -->
            <div class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300">
              <div class="flex items-center mb-6">
                <div
                  class="w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mr-4">
                  <q-icon name="person" class="text-white text-xl" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-800">Carla Mendes</h4>
                  <div class="flex text-yellow-400">
                    <q-icon name="star" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 italic leading-relaxed">
                "Profissionalismo e qualidade excepcionais! O ambiente é acolhedor e
                Isabella sempre entende exatamente o que eu quero."
              </p>
            </div>

            <!-- Depoimento 4 -->
            <div class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300">
              <div class="flex items-center mb-6">
                <div
                  class="w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mr-4">
                  <q-icon name="person" class="text-white text-xl" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-800">Juliana Santos</h4>
                  <div class="flex text-yellow-400">
                    <q-icon name="star" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 italic leading-relaxed">
                "Além de fazer um trabalho perfeito, Isabella é super atenciosa e
                cuidadosa. Suas unhas duram muito mais que as de outros lugares!"
              </p>
            </div>

            <!-- Depoimento 5 -->
            <div class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300">
              <div class="flex items-center mb-6">
                <div
                  class="w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mr-4">
                  <q-icon name="person" class="text-white text-xl" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-800">Patricia Lima</h4>
                  <div class="flex text-yellow-400">
                    <q-icon name="star" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 italic leading-relaxed">
                "Sou cliente há 2 anos e posso dizer que Isabella é a melhor!
                Sempre inovando e trazendo as tendências mais atuais."
              </p>
            </div>

            <!-- Depoimento 6 -->
            <div class="bg-white rounded-2xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300">
              <div class="flex items-center mb-6">
                <div
                  class="w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mr-4">
                  <q-icon name="person" class="text-white text-xl" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-800">Fernanda Rocha</h4>
                  <div class="flex text-yellow-400">
                    <q-icon name="star" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 italic leading-relaxed">
                "O cuidado com a higiene e a qualidade dos materiais é impressionante.
                Me sinto segura e sempre saio com as unhas dos sonhos!"
              </p>
            </div>
          </div>

          <!-- Stats -->
          <div class="grid md:grid-cols-4 gap-8 mt-16">
            <div class="text-center">
              <div class="text-4xl font-bold text-rose-500 mb-2">500+</div>
              <div class="text-gray-600">Clientes Satisfeitas</div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-rose-500 mb-2">5</div>
              <div class="text-gray-600">Estrelas Médias</div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-rose-500 mb-2">98%</div>
              <div class="text-gray-600">Taxa de Satisfação</div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-rose-500 mb-2">3sem</div>
              <div class="text-gray-600">Duração Média</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contato Section -->
    <section id="contato" class="py-20 bg-surface-light">
      <div class="container mx-auto px-6">
        <div class="max-w-6xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-4">
              <span class="text-gradient-brand">
                Contato & Agendamento
              </span>
            </h2>
            <p class="text-xl text-gray-600 max-w-3xl mx-auto">
              Agende seu horário e transforme suas unhas em obras de arte
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-12 items-start">
            <!-- Informações de Contato -->
            <div>
              <h3 class="text-2xl font-bold text-gray-800 mb-8">Entre em Contato</h3>

              <!-- Opções de Contato -->
              <div class="space-y-6">
                <!-- WhatsApp -->
                <div
                  class="flex items-center p-6 bg-white rounded-2xl hover:shadow-lg transition-all duration-300 cursor-pointer shadow-md border border-green-100"
                  @click="openWhatsApp">
                  <div class="w-12 h-12 bg-green-500 rounded-full flex items-center justify-center mr-4">
                    <q-icon name="chat" class="text-white text-xl" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-800">WhatsApp</h4>
                    <p class="text-gray-600">Agendamento rápido e prático</p>
                    <p class="text-green-600 font-medium">(11) 99999-9999</p>
                  </div>
                </div>

                <!-- Instagram -->
                <div
                  class="flex items-center p-6 bg-white rounded-2xl hover:shadow-lg transition-all duration-300 cursor-pointer shadow-md border border-purple-100"
                  @click="openInstagram">
                  <div
                    class="w-12 h-12 bg-gradient-to-r from-purple-500 to-pink-500 rounded-full flex items-center justify-center mr-4">
                    <q-icon name="camera_alt" class="text-white text-xl" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-800">Instagram</h4>
                    <p class="text-gray-600">Veja nossos trabalhos diários</p>
                    <p class="text-purple-600 font-medium">@bellanails_oficial</p>
                  </div>
                </div>

                <!-- Telefone -->
                <div
                  class="flex items-center p-6 bg-white rounded-2xl hover:shadow-lg transition-all duration-300 cursor-pointer shadow-md border border-blue-100"
                  @click="callPhone">
                  <div class="w-12 h-12 bg-blue-500 rounded-full flex items-center justify-center mr-4">
                    <q-icon name="phone" class="text-white text-xl" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-800">Telefone</h4>
                    <p class="text-gray-600">Ligue para agendar</p>
                    <p class="text-blue-600 font-medium">(11) 3333-4444</p>
                  </div>
                </div>

                <!-- Localização -->
                <div class="flex items-center p-6 bg-white rounded-2xl shadow-md border border-rose-100">
                  <div class="w-12 h-12 bg-rose-500 rounded-full flex items-center justify-center mr-4">
                    <q-icon name="location_on" class="text-white text-xl" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-800">Localização</h4>
                    <p class="text-gray-600">Rua das Flores, 123 - Centro</p>
                    <p class="text-rose-600 font-medium">São Paulo, SP</p>
                  </div>
                </div>
              </div>

              <!-- Horários -->
              <div class="mt-8 p-6 bg-white rounded-2xl shadow-md border border-rose-100">
                <h4 class="font-bold text-gray-800 mb-4">Horários de Funcionamento</h4>
                <div class="space-y-2 text-gray-600">
                  <div class="flex justify-between">
                    <span>Segunda - Sexta:</span>
                    <span class="font-medium">9h - 18h</span>
                  </div>
                  <div class="flex justify-between">
                    <span>Sábado:</span>
                    <span class="font-medium">8h - 16h</span>
                  </div>
                  <div class="flex justify-between">
                    <span>Domingo:</span>
                    <span class="font-medium text-rose-500">Fechado</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- CTA Principal -->
            <div class="bg-white rounded-2xl p-8 text-center shadow-lg border-2 border-rose-200">

              <!-- <div
                class="w-20 h-20 bg-gradient-to-br from-rose-500 to-pink-600 rounded-full flex items-center justify-center mx-auto mb-6 shadow-md">
                <q-icon name="schedule" class="text-white text-3xl" />
              </div> -->
              <h3 class="text-3xl font-bold mb-4 text-gradient-brand">Pronta para Transformar suas Unhas?</h3>
              <p class="text-lg mb-8 leading-relaxed text-gray-600">
                Agende agora seu horário e experimente a diferença de um trabalho
                profissional com técnicas avançadas e materiais premium.
              </p>

              <!-- Benefícios -->
              <div class="space-y-3 mb-8 text-left">
                <div class="flex items-center text-gray-700">
                  <q-icon name="check_circle" class="mr-3 text-rose-500" />
                  <span>Agendamento rápido e flexível</span>
                </div>
                <div class="flex items-center text-gray-700">
                  <q-icon name="check_circle" class="mr-3 text-rose-500" />
                  <span>Atendimento personalizado</span>
                </div>
                <div class="flex items-center text-gray-700">
                  <q-icon name="check_circle" class="mr-3 text-rose-500" />
                  <span>Materiais de primeira qualidade</span>
                </div>
                <div class="flex items-center text-gray-700">
                  <q-icon name="check_circle" class="mr-3 text-rose-500" />
                  <span>Ambiente higienizado e seguro</span>
                </div>
                <div class="flex items-center text-gray-700">
                  <q-icon name="check_circle" class="mr-3 text-rose-500" />
                  <span>Satisfação 100% garantida</span>
                </div>
              </div>

              <q-btn @click="agendarHorario"
                class="bg-gradient-brand text-white px-8 py-4 rounded-full text-lg font-bold hover:shadow-xl transition-all duration-300 transform hover:scale-105 w-full"
                no-caps>
                <q-icon name="chat" class="mr-2" />
                Agendar no WhatsApp
              </q-btn>

              <p class="text-sm text-gray-500 mt-4">
                Resposta em até 2 horas • 100% gratuito
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gradient-to-br from-rose-100 to-pink-100 py-12"
      style="background: linear-gradient(135deg, oklch(0.95 0.03 15), oklch(0.95 0.035 25));">
      <div class="container mx-auto px-6">
        <div class="max-w-6xl mx-auto">
          <div class="grid md:grid-cols-4 gap-8">
            <!-- Logo e Descrição -->
            <div class="md:col-span-2">
              <div class="flex items-center space-x-2 mb-4">
                <div class="w-10 h-10 bg-gradient-brand rounded-full flex items-center justify-center shadow-lg">
                  <q-icon name="auto_awesome" class="text-white text-lg" />
                </div>
                <span class="text-2xl font-bold text-gradient-brand">
                  Bella Nails
                </span>
              </div>
              <p class="text-gray-600 leading-relaxed mb-6">
                Transformando suas unhas em obras de arte com técnicas avançadas,
                criatividade única e atendimento personalizado. Sua beleza em primeiro lugar.
              </p>

              <!-- Social Media -->
              <div class="flex space-x-4">
                <q-btn @click="openInstagram" flat round icon="camera_alt"
                  class="bg-gradient-to-r from-purple-400 to-pink-400 text-white hover:shadow-lg transition-all duration-300 shadow-md" />
                <q-btn @click="openWhatsApp" flat round icon="chat"
                  class="bg-green-400 text-white hover:shadow-lg transition-all duration-300 shadow-md" />
                <q-btn flat round icon="video_call"
                  class="bg-red-400 text-white hover:shadow-lg transition-all duration-300 shadow-md" />
              </div>
            </div>

            <!-- Contato -->
            <div>
              <h4 class="font-bold text-lg mb-4 text-brand">Contato</h4>
              <ul class="space-y-2 text-gray-600">
                <li class="flex items-center">
                  <q-icon name="location_on" class="mr-2" />
                  Rua das Flores, 123
                </li>
                <li class="flex items-center">
                  <q-icon name="phone" class="mr-2" />
                  (11) 3333-4444
                </li>
                <li class="flex items-center">
                  <q-icon name="chat" class="mr-2" />
                  (11) 99999-9999
                </li>
                <li class="flex items-center">
                  <q-icon name="camera_alt" class="mr-2" />
                  @bellanails_oficial
                </li>
              </ul>
            </div>

            <!-- Links Rápidos -->
            <div>
              <h4 class="font-bold text-lg mb-4 text-brand">Links Rápidos</h4>
              <ul class="space-y-2 text-gray-600">
                <li><a href="#inicio" class="hover:text-brand transition-colors">Início</a></li>
                <li><a href="#sobre" class="hover:text-brand transition-colors">Sobre</a></li>
                <li><a href="#servicos" class="hover:text-brand transition-colors">Serviços</a></li>
                <li><a href="#portfolio" class="hover:text-brand transition-colors">Portfólio</a></li>
                <li><a href="#depoimentos" class="hover:text-brand transition-colors">Depoimentos</a></li>
                <li><a href="#contato" class="hover:text-brand transition-colors">Contato</a></li>
              </ul>
            </div>
          </div>

          <!-- Copyright -->
          <div class="border-t border-rose-200 mt-8 pt-8 text-center text-gray-600">
            <p>&copy; 2025 Bella Nails Studio. Todos os direitos reservados.</p>
            <p class="mt-2 text-sm text-brand">Desenvolvido com ❤️ para realçar sua beleza natural.</p>
          </div>
        </div>
      </div>
    </footer>

    <!-- Portfolio Modal -->
    <q-dialog v-model="portfolioModalOpen" maximized>
      <q-card class="bg-white">
        <q-card-section class="flex justify-between items-center bg-gradient-to-r from-rose-500 to-pink-600 text-white">
          <div>
            <h3 class="text-2xl font-bold">{{ selectedPortfolioItem?.title }}</h3>
            <p class="opacity-90">{{ selectedPortfolioItem?.description }}</p>
          </div>
          <q-btn @click="portfolioModalOpen = false" flat round icon="close" class="text-white" />
        </q-card-section>

        <q-card-section class="flex items-center justify-center min-h-96">
          <div
            class="w-96 h-96 bg-gradient-to-br from-rose-200 to-pink-200 rounded-2xl flex items-center justify-center">
            <q-icon name="photo_camera" class="text-rose-400 text-6xl" />
          </div>
        </q-card-section>
      </q-card>
    </q-dialog>

    <!-- Components -->
    <MeuContato />
    <ServicosInfo />
  </q-page>
</template>

<script setup>
import { ref, computed } from 'vue'
import MeuContato from 'src/components/meu-contato.vue'
import ServicosInfo from 'src/components/servicos-info.vue'

// Reactive data
const mobileMenuOpen = ref(false)
const portfolioModalOpen = ref(false)
const selectedPortfolioItem = ref(null)
const selectedCategory = ref('todos')

// Portfolio data
const portfolioCategories = ref([
  { id: 'todos', name: 'Todos' },
  { id: 'nail-art', name: 'Nail Art' },
  { id: 'alongamento', name: 'Alongamento' },
  { id: 'francesinha', name: 'Francesinha' },
  { id: 'tendencias', name: 'Tendências' }
])

const portfolioItems = ref([
  {
    id: 1,
    title: 'Nail Art Floral Delicada',
    description: 'Design exclusivo com flores pintadas à mão',
    category: 'nail-art',
    image: '/portfolio/floral-1.jpg'
  },
  {
    id: 2,
    title: 'Alongamento Natural',
    description: 'Técnica em gel com acabamento natural',
    category: 'alongamento',
    image: '/portfolio/alongamento-1.jpg'
  },
  {
    id: 3,
    title: 'Francesinha Moderna',
    description: 'Clássico renovado com toque contemporâneo',
    category: 'francesinha',
    image: '/portfolio/francesa-1.jpg'
  },
  {
    id: 4,
    title: 'Nail Art Geométrica',
    description: 'Padrões geométricos em tons nude e dourado',
    category: 'nail-art',
    image: '/portfolio/geometrica-1.jpg'
  },
  {
    id: 5,
    title: 'Alongamento Stiletto',
    description: 'Formato stiletto com nail art personalizada',
    category: 'alongamento',
    image: '/portfolio/stiletto-1.jpg'
  },
  {
    id: 6,
    title: 'Tendência Chrome',
    description: 'Efeito espelhado com acabamento chrome',
    category: 'tendencias',
    image: '/portfolio/chrome-1.jpg'
  }
])

// Computed
const filteredPortfolio = computed(() => {
  if (selectedCategory.value === 'todos') {
    return portfolioItems.value
  }
  return portfolioItems.value.filter(item => item.category === selectedCategory.value)
})

// Methods
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function agendarHorario() {
  const message = "Olá! Gostaria de agendar um horário para cuidar das minhas unhas. Pode me ajudar? 💅✨"
  const phone = "5511999999999" // Substitua pelo número real
  const url = `https://wa.me/${phone}?text=${encodeURIComponent(message)}`
  window.open(url, '_blank')
}

function openWhatsApp() {
  agendarHorario()
}

function openInstagram() {
  window.open('https://instagram.com/bellanails_oficial', '_blank')
}

function callPhone() {
  window.open('tel:+551133334444', '_self')
}

function verPortfolio() {
  document.getElementById('portfolio').scrollIntoView({ behavior: 'smooth' })
}

function openPortfolioModal(item) {
  selectedPortfolioItem.value = item
  portfolioModalOpen.value = true
}

// Smooth scroll for navigation links
document.addEventListener('click', (e) => {
  if (e.target.getAttribute('href')?.startsWith('#')) {
    e.preventDefault()
    const targetId = e.target.getAttribute('href').substring(1)
    const targetElement = document.getElementById(targetId)
    if (targetElement) {
      targetElement.scrollIntoView({ behavior: 'smooth' })
      mobileMenuOpen.value = false
    }
  }
})
</script>

<style scoped>
/* Base Styles */
.nav-link {
  color: #374151;
  font-weight: 500;
  transition: color 0.3s ease;
  position: relative;
  text-decoration: none;
}

.nav-link:hover {
  color: #f43f5e;
}

.nav-link:hover::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(to right, #f43f5e, #ec4899);
  border-radius: 1px;
}

/* Layout Classes */
.container {
  width: 100%;
  margin: 0 auto;
  padding: 0 1.5rem;
}

@media (min-width: 640px) {
  .container {
    max-width: 640px;
  }
}

@media (min-width: 768px) {
  .container {
    max-width: 768px;
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
  }
}

@media (min-width: 1280px) {
  .container {
    max-width: 1280px;
  }
}

@media (min-width: 1536px) {
  .container {
    max-width: 1536px;
  }
}

/* Utility Classes */
.fixed {
  position: fixed;
}

.top-0 {
  top: 0;
}

.w-full {
  width: 100%;
}

.z-50 {
  z-index: 50;
}

.flex {
  display: flex;
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.space-x-2>*+* {
  margin-left: 0.5rem;
}

.space-x-4>*+* {
  margin-left: 1rem;
}

.space-x-8>*+* {
  margin-left: 2rem;
}

.space-y-2>*+* {
  margin-top: 0.5rem;
}

.space-y-4>*+* {
  margin-top: 1rem;
}

.space-y-6>*+* {
  margin-top: 1.5rem;
}

.py-4 {
  padding-top: 1rem;
  padding-bottom: 1rem;
}

.py-20 {
  padding-top: 5rem;
  padding-bottom: 5rem;
}

.px-6 {
  padding-left: 1.5rem;
  padding-right: 1.5rem;
}

.mb-4 {
  margin-bottom: 1rem;
}

.mb-6 {
  margin-bottom: 1.5rem;
}

.mb-8 {
  margin-bottom: 2rem;
}

.mb-16 {
  margin-bottom: 4rem;
}

.text-center {
  text-align: center;
}

.text-2xl {
  font-size: 1.5rem;
  line-height: 2rem;
}

.text-4xl {
  font-size: 2.25rem;
  line-height: 2.5rem;
}

.text-5xl {
  font-size: 3rem;
  line-height: 1;
}

.text-7xl {
  font-size: 4.5rem;
  line-height: 1;
}

.font-bold {
  font-weight: 700;
}

.font-medium {
  font-weight: 500;
}

.leading-tight {
  line-height: 1.25;
}

.leading-relaxed {
  line-height: 1.625;
}

/* Grid System */
.grid {
  display: grid;
  gap: 2rem;
}

@media (min-width: 768px) {
  .md\:grid-cols-2 {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .md\:text-5xl {
    font-size: 3rem;
    line-height: 1;
  }

  .md\:text-7xl {
    font-size: 4.5rem;
    line-height: 1;
  }

  .md\:text-left {
    text-align: left;
  }

  .md\:justify-start {
    justify-content: flex-start;
  }

  .md\:justify-end {
    justify-content: flex-end;
  }

  .md\:flex {
    display: flex;
  }

  .md\:hidden {
    display: none;
  }

  .md\:block {
    display: block;
  }

  .md\:col-span-2 {
    grid-column: span 2 / span 2;
  }
}

@media (min-width: 1024px) {
  .lg\:grid-cols-3 {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .lg\:col-span-1 {
    grid-column: span 1 / span 1;
  }
}

/* Spacing */
.gap-4 {
  gap: 1rem;
}

.gap-8 {
  gap: 2rem;
}

.gap-12 {
  gap: 3rem;
}

/* Backgrounds */
.bg-white {
  background-color: white;
}

.bg-gradient-to-br {
  background-image: linear-gradient(to bottom right, var(--tw-gradient-stops));
}

.bg-gradient-to-r {
  background-image: linear-gradient(to right, var(--tw-gradient-stops));
}

/* Border Radius */
.rounded-full {
  border-radius: 9999px;
}

.rounded-2xl {
  border-radius: 1rem;
}

/* Position */
.relative {
  position: relative;
}

.absolute {
  position: absolute;
}

/* Size */
.w-10 {
  width: 2.5rem;
}

.h-10 {
  height: 2.5rem;
}

.w-80 {
  width: 20rem;
}

.h-80 {
  height: 20rem;
}

.w-96 {
  width: 24rem;
}

.h-96 {
  height: 24rem;
}

.min-h-screen {
  min-height: 100vh;
}

.max-w-3xl {
  max-width: 48rem;
}

.max-w-6xl {
  max-width: 72rem;
}

.mx-auto {
  margin-left: auto;
  margin-right: auto;
}

/* Overflow */
.overflow-hidden {
  overflow: hidden;
}

/* Shadow */
.shadow-xl {
  box-shadow: 0 20px 25px -5px rgba(82, 33, 33, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}

.shadow-2xl {
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
}

/* Transitions */
.transition-all {
  transition: all 0.3s ease;
}

.duration-300 {
  transition-duration: 0.3s;
}

/* Hover Effects */
.hover\:shadow-lg:hover {
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

.hover\:shadow-xl:hover {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}

.hover\:scale-105:hover {
  transform: scale(1.05);
}

/* Hide on mobile */
.hidden {
  display: none;
}

@media (min-width: 768px) {
  .md\:flex {
    display: flex;
  }

  .md\:hidden {
    display: none;
  }

  .md\:block {
    display: block;
  }
}

/* Text Colors */
.text-gray-700 {
  color: #374151;
}

.text-gray-800 {
  color: #1f2937;
}

.text-gray-600 {
  color: #4b5563;
}

.text-white {
  color: white;
}

/* Gradient Text */
.bg-clip-text {
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* Animations */
@keyframes float {

  0%,
  100% {
    transform: translateY(0px);
  }

  50% {
    transform: translateY(-10px);
  }
}

@keyframes bounce {

  0%,
  100% {
    transform: translateY(-25%);
    animation-timing-function: cubic-bezier(0.8, 0, 1, 1);
  }

  50% {
    transform: none;
    animation-timing-function: cubic-bezier(0, 0, 0.2, 1);
  }
}

@keyframes pulse {
  50% {
    opacity: .5;
  }
}

.animate-bounce {
  animation: bounce 1s infinite;
}

.animate-pulse {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

.animate-float {
  animation: float 3s ease-in-out infinite;
}

/* Custom Gradient Stops */
:root {
  --rose-50: #fff1f2;
  --rose-100: #ffe4e6;
  --rose-400: #fb7185;
  --rose-500: #f43f5e;
  --rose-600: #e11d48;
  --pink-50: #fdf2f8;
  --pink-100: #fce7f3;
  --pink-400: #f472b6;
  --pink-500: #ec4899;
  --pink-600: #db2777;
}

/* Scroll suave */
html {
  scroll-behavior: smooth;
}

/* Header com backdrop blur */
header {
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  background-color: rgba(255, 255, 255, 0.8);
  border-bottom: 1px solid #fce7f3;
}

/* Responsividade adicional */
@media (max-width: 768px) {
  .text-5xl {
    font-size: 2.5rem;
  }

  .text-7xl {
    font-size: 3.5rem;
  }
}

/* Flex direction responsive */
.flex-col {
  flex-direction: column;
}

@media (min-width: 640px) {
  .sm\:flex-row {
    flex-direction: row;
  }
}

/* Aspect ratio */
.aspect-square {
  aspect-ratio: 1 / 1;
}

/* Inset */
.inset-0 {
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
}

/* Group hover effects */
.group:hover .group-hover\:opacity-100 {
  opacity: 1;
}

/* Additional positioning */
.bottom-8 {
  bottom: 2rem;
}

.left-1\/2 {
  left: 50%;
}

.transform {
  transform: var(--tw-transform);
}

.-translate-x-1\/2 {
  --tw-translate-x: -50%;
  transform: translateX(-50%);
}

/* Border */
.border-t {
  border-top-width: 1px;
}

.border-gray-800 {
  border-color: #1f2937;
}

/* Padding adjustments */
.p-6 {
  padding: 1.5rem;
}

.p-8 {
  padding: 2rem;
}

.py-2 {
  padding-top: 0.5rem;
  padding-bottom: 0.5rem;
}

.py-3 {
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
}

.py-4 {
  padding-top: 1rem;
  padding-bottom: 1rem;
}

.py-12 {
  padding-top: 3rem;
  padding-bottom: 3rem;
}

.px-8 {
  padding-left: 2rem;
  padding-right: 2rem;
}

/* Width utilities */
.w-12 {
  width: 3rem;
}

.h-12 {
  height: 3rem;
}

.w-16 {
  width: 4rem;
}

.h-16 {
  height: 4rem;
}

.w-20 {
  width: 5rem;
}

.h-20 {
  height: 5rem;
}

.w-72 {
  width: 18rem;
}

.h-72 {
  height: 18rem;
}

/* Text sizes */
.text-sm {
  font-size: 0.875rem;
  line-height: 1.25rem;
}

.text-lg {
  font-size: 1.125rem;
  line-height: 1.75rem;
}

.text-xl {
  font-size: 1.25rem;
  line-height: 1.75rem;
}

.text-3xl {
  font-size: 1.875rem;
  line-height: 2.25rem;
}

/* Font weights */
.font-light {
  font-weight: 300;
}

/* Blur utilities */
.blur-3xl {
  filter: blur(64px);
}

/* Top/bottom positioning */
.top-20 {
  top: 5rem;
}

.bottom-20 {
  bottom: 5rem;
}

.right-10 {
  right: 2.5rem;
}

.left-10 {
  left: 2.5rem;
}

/* Negative margins */
.-top-4 {
  top: -1rem;
}

.-right-4 {
  right: -1rem;
}

.-bottom-4 {
  bottom: -1rem;
}

.-left-4 {
  left: -1rem;
}

.-top-6 {
  top: -1.5rem;
}

.-right-6 {
  right: -1.5rem;
}

.-bottom-6 {
  bottom: -1.5rem;
}

.-left-6 {
  left: -1.5rem;
}

/* Additional grid columns */
@media (min-width: 768px) {
  .md\:grid-cols-4 {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

/* Full width */
.w-full {
  width: 100%;
}

/* Min height */
.min-h-96 {
  min-height: 24rem;
}

/* Opacity */
.opacity-75 {
  opacity: 0.75;
}

.opacity-90 {
  opacity: 0.9;
}

/* Z-index */
.z-10 {
  z-index: 10;
}

/* Background colors with opacity */
.bg-white\/80 {
  background-color: rgba(255, 255, 255, 0.8);
}

.bg-white\/20 {
  background-color: rgba(255, 255, 255, 0.2);
}

/* Text decoration */
.no-underline {
  text-decoration: none;
}

/* Cursor */
.cursor-pointer {
  cursor: pointer;
}

/* Hover colors */
.hover\:text-rose-500:hover {
  color: #f43f5e;
}

.hover\:bg-gray-100:hover {
  background-color: #f3f4f6;
}

/* Bottom border */
.border-b {
  border-bottom-width: 1px;
}

/* Additional utilities for proper styling */
.block {
  display: block;
}

.inline-flex {
  display: inline-flex;
}

.justify-end {
  justify-content: flex-end;
}

.self-center {
  align-self: center;
}

.rounded-lg {
  border-radius: 0.5rem;
}

.text-base {
  font-size: 1rem;
  line-height: 1.5rem;
}
</style>