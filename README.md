<!DOCTYPE html>
<html lang="uk" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>WETRYIT CLOTHING | Streetwear Brand Ukraine</title>

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Syne:wght@700;800&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Space Grotesk', 'sans-serif'],
            heading: ['Syne', 'sans-serif'],
          },
          colors: {
            brand: {
              black: '#0c0d0e',
              card: '#16181a',
              accent: '#3f5243',
              accentHover: '#4e6553',
              olive: '#6b826e',
              light: '#f2f4f3',
              gray: '#8a9097'
            }
          }
        }
      }
    }
  </script>

  <style>
    html { scroll-behavior: smooth; }

    body {
      background-color: #0c0d0e;
      color: #f2f4f3;
      font-family: 'Space Grotesk', sans-serif;
      overflow-x: hidden;
      width: 100%;
      max-width: 100vw;
    }

    .custom-scrollbar::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }

    .custom-scrollbar::-webkit-scrollbar-track {
      background: #16181a;
    }

    .custom-scrollbar::-webkit-scrollbar-thumb {
      background: #3f5243;
      border-radius: 3px;
    }

    .hide-scrollbar::-webkit-scrollbar {
      display: none;
    }

    .hide-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    .graffiti-font {
      font-family: 'Syne', sans-serif;
      letter-spacing: -0.05em;
    }

    .glass-card {
      background: rgba(22, 24, 26, 0.9);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    @keyframes heroFloat {
      0%, 100% {
        transform: translate3d(0,0,0) scale(1);
      }

      50% {
        transform: translate3d(0,-10px,0) scale(1.01);
      }
    }

    @keyframes pulseGlow {
      0%, 100% {
        box-shadow: 0 0 0 rgba(63,82,67,0);
      }

      50% {
        box-shadow: 0 0 30px rgba(63,82,67,0.25);
      }
    }

    .hero-motion {
      animation: heroFloat 6s ease-in-out infinite;
    }

    .glow-pulse {
      animation: pulseGlow 3.5s ease-in-out infinite;
    }

    .scroll-progress {
      position: fixed;
      top: 0;
      left: 0;
      height: 3px;
      width: 0%;
      z-index: 100;
      background: linear-gradient(90deg, #3f5243, #6b826e, #dce7df);
    }
  </style>
</head>

<body class="min-h-screen flex flex-col selection:bg-brand-accent selection:text-white">

  <div class="scroll-progress" id="scroll-progress"></div>

  <!-- HEADER -->
  <header class="sticky top-0 z-40 glass-card border-b border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">

      <a href="#" class="flex items-center gap-2 sm:gap-3 group min-w-0">
        <div class="w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-white flex items-center justify-center p-1 overflow-hidden shadow-lg border-2 border-brand-accent flex-shrink-0">
          <svg viewBox="0 0 100 40" class="w-full h-full fill-brand-accent">
            <text
              x="50%"
              y="65%"
              text-anchor="middle"
              font-family="'Syne', cursive"
              font-weight="900"
              font-size="28"
            >
              wetryit
            </text>
          </svg>
        </div>

        <div class="flex flex-col min-w-0">
          <span class="font-bold text-lg sm:text-xl tracking-wider text-white graffiti-font group-hover:text-brand-olive transition-colors truncate">
            WETRYIT
          </span>

          <span class="text-[8px] sm:text-[10px] tracking-widest text-brand-gray uppercase -mt-1 truncate">
            CLOTHING • UA 🇺🇦
          </span>
        </div>
      </a>

      <nav class="hidden md:flex items-center gap-6 lg:gap-8 text-sm font-medium">
        <a href="#catalog" class="hover:text-brand-olive transition-colors">
          Baggy Pants по кольорах
        </a>

        <a href="#colors" class="hover:text-brand-olive transition-colors flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
          Палітра
        </a>

        <a href="#sizes" class="hover:text-brand-olive transition-colors">
          Підбір Розміру
        </a>
      </nav>

      <div class="flex items-center gap-2 sm:gap-4">

        <a
          href="https://www.instagram.com/wetryit.clo"
          target="_blank"
          rel="noopener"
          class="p-2 sm:p-2.5 rounded-full hover:bg-white/5 transition-colors text-brand-gray hover:text-white"
        >
          <i data-lucide="instagram" class="w-5 h-5"></i>
        </a>

        <button
          type="button"
          onclick="openCart()"
          aria-label="Кошик"
          class="relative p-2 sm:p-2.5 rounded-full hover:bg-white/5 transition-colors text-brand-gray hover:text-white"
        >
          <i data-lucide="shopping-bag" class="w-5 h-5"></i>

          <span
            id="cart-count"
            class="hidden absolute -top-0.5 -right-0.5 min-w-[16px] h-4 px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold items-center justify-center"
          >
            0
          </span>
        </button>

        <button
          type="button"
          class="md:hidden p-2 rounded-xl bg-white/5 text-white hover:bg-white/10 transition-colors"
          onclick="toggleMobileMenu()"
        >
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>

      </div>
    </div>
  </header>

  <!-- MOBILE MENU -->
  <div
    id="mobile-drawer"
    class="hidden md:hidden fixed inset-x-0 top-[64px] z-40 bg-brand-black/95 border-b border-white/10 p-4 space-y-2 shadow-2xl backdrop-blur-xl"
  >
    <a
      href="#catalog"
      onclick="closeMobileMenu()"
      class="block p-3 rounded-lg text-white hover:bg-white/5 transition-colors text-sm font-medium"
    >
      Карусель кольорів
    </a>

    <a
      href="#colors"
      onclick="closeMobileMenu()"
      class="block p-3 rounded-lg text-white hover:bg-white/5 transition-colors text-sm font-medium"
    >
      Вся палітра
    </a>

    <a
      href="#sizes"
      onclick="closeMobileMenu()"
      class="block p-3 rounded-lg text-white hover:bg-white/5 transition-colors text-sm font-medium"
    >
      Підбір розміру
    </a>
  </div>

  <!-- HERO -->
  <section class="relative min-h-[75vh] flex items-center justify-center overflow-hidden border-b border-white/10 bg-gradient-to-b from-brand-black via-[#111315] to-brand-black py-12">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center hero-motion">

      <div class="inline-flex items-center gap-2 px-3.5 py-1.5 sm:px-4 sm:py-2 rounded-full bg-brand-accent/20 border border-brand-accent/40 text-brand-olive text-xs sm:text-sm font-semibold mb-6 uppercase tracking-wider">
        <i data-lucide="sparkles" class="w-4 h-4"></i>
        BAGGY PANTS DROP IN STOCK 🇺🇦
      </div>

      <h1 class="text-4xl sm:text-7xl md:text-8xl font-extrabold tracking-tight text-white mb-6 uppercase graffiti-font leading-none break-words">
        WE TRY IT
        <br>
        <span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-olive via-emerald-200 to-white">
          TOGETHER
        </span>
      </h1>

      <p class="max-w-2xl mx-auto text-brand-gray text-sm sm:text-lg mb-8 font-normal leading-relaxed">
        Авторські широкі Baggy Pants.
        Доступні розміри <strong>S, M, L</strong>.
        Обирай свій ідеальний варіант з унікальної палітри.
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-3 sm:gap-4 max-w-md sm:max-w-none mx-auto">

        <a
          href="#catalog"
          class="w-full sm:w-auto px-8 py-4 rounded-xl bg-brand-accent hover:bg-brand-accentHover glow-pulse text-white font-bold text-base transition-all flex items-center justify-center gap-3 shadow-xl shadow-brand-accent/30 group"
        >
          Обрати штани (2 200 ₴)

          <i
            data-lucide="arrow-down"
            class="w-5 h-5 group-hover:translate-y-1 transition-transform"
          ></i>
        </a>

      </div>
    </div>
  </section>

  <!-- CATALOG -->
  <section id="catalog" class="py-12 sm:py-20 w-full overflow-hidden">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <div class="flex flex-col md:flex-row md:items-end justify-between mb-8 gap-6">

        <div>
          <h2 class="text-3xl sm:text-5xl font-extrabold uppercase tracking-tight text-white mb-2 graffiti-font">
            BAGGY PANTS
          </h2>
        </div>

        <div class="flex items-center gap-2 overflow-x-auto pb-2 custom-scrollbar">

          <button
            onclick="filterColorCategory('all')"
            id="filter-all"
            class="color-filter-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold whitespace-nowrap bg-brand-accent text-white transition-all"
          >
            Усі
          </button>

          <button
            onclick="filterColorCategory('popular')"
            id="filter-popular"
            class="color-filter-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold whitespace-nowrap bg-white/5 text-brand-gray hover:bg-white/10 hover:text-white transition-all"
          >
            Популярні
          </button>

          <button
            onclick="filterColorCategory('unique')"
            id="filter-unique"
            class="color-filter-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold whitespace-nowrap bg-white/5 text-brand-gray hover:bg-white/10 hover:text-white transition-all"
          >
            Унікальні
          </button>

        </div>
      </div>
    </div>

    <div class="relative w-full max-w-full overflow-hidden mb-6">

      <button
        onclick="scrollCarousel(-1)"
        class="hidden sm:flex absolute left-4 top-1/2 -translate-y-1/2 z-30 p-3 rounded-full bg-brand-black/90 text-white border border-white/20 hover:bg-brand-accent transition-all shadow-xl backdrop-blur-md items-center justify-center"
      >
        <i data-lucide="chevron-left" class="w-6 h-6"></i>
      </button>

      <div
        id="carousel-track"
        class="flex gap-4 sm:gap-6 overflow-x-auto snap-x snap-mandatory hide-scrollbar px-4 sm:px-16 py-4 items-center"
      ></div>

      <button
        onclick="scrollCarousel(1)"
        class="hidden sm:flex absolute right-4 top-1/2 -translate-y-1/2 z-30 p-3 rounded-full bg-brand-black/90 text-white border border-white/20 hover:bg-brand-accent transition-all shadow-xl backdrop-blur-md items-center justify-center"
      >
        <i data-lucide="chevron-right" class="w-6 h-6"></i>
      </button>

    </div>
  </section>

  <!-- COLORS -->
  <section id="colors" class="py-12 sm:py-20 bg-brand-card/50 border-y border-white/10">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <div class="text-center max-w-3xl mx-auto mb-8 sm:mb-12">

        <span class="text-brand-olive text-xs uppercase tracking-widest font-bold">
          Детальна палітра
        </span>

        <h2 class="text-3xl sm:text-5xl font-extrabold uppercase text-white mt-2 mb-4 graffiti-font">
          COLORS IN STOCK
        </h2>

        <div class="max-w-md mx-auto relative mt-6">

          <i
            data-lucide="search"
            class="w-4 h-4 absolute left-3.5 top-3.5 text-brand-gray"
          ></i>

          <input
            type="text"
            id="color-search"
            oninput="searchColors()"
            placeholder="Знайти колір..."
            class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-white/5 border border-white/10 text-white text-sm focus:outline-none focus:border-brand-olive transition-colors"
          >

        </div>
      </div>

      <div
        id="full-palette"
        class="grid grid-cols-2 sm:grid-cols-4 md:grid-cols-6 lg:grid-cols-8 gap-3 sm:gap-4"
      ></div>

    </div>
  </section>

  <!-- SIZE -->
  <section id="sizes" class="py-12 sm:py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center">

      <div class="lg:col-span-5 glass-card p-5 sm:p-8 rounded-2xl">

        <div class="flex items-center gap-3 mb-6">

          <div class="p-3 rounded-xl bg-brand-accent/20 text-brand-olive">
            <i data-lucide="calculator" class="w-6 h-6"></i>
          </div>

          <div>
            <h3 class="text-xl sm:text-2xl font-bold uppercase graffiti-font text-white">
              Підбір Розміру
            </h3>

            <p class="text-xs text-brand-gray">
              Дізнайся оптимальний розмір
            </p>
          </div>

        </div>

        <div class="space-y-6">

          <div>

            <div class="flex justify-between text-sm font-medium mb-2">
              <label class="text-gray-300">Зріст (см):</label>

              <span id="height-val" class="text-brand-olive font-bold">
                165 см
              </span>
            </div>

            <input
              type="range"
              id="height-input"
              min="145"
              max="190"
              value="165"
              oninput="calcSize()"
              class="w-full accent-brand-accent bg-white/10 rounded-lg h-2 cursor-pointer"
            >

          </div>

          <div>

            <div class="flex justify-between text-sm font-medium mb-2">
              <label class="text-gray-300">Вага (кг):</label>

              <span id="weight-val" class="text-brand-olive font-bold">
                53 кг
              </span>
            </div>

            <input
              type="range"
              id="weight-input"
              min="40"
              max="85"
              value="53"
              oninput="calcSize()"
              class="w-full accent-brand-accent bg-white/10 rounded-lg h-2 cursor-pointer"
            >

          </div>

          <div class="p-4 sm:p-5 rounded-xl bg-white/5 border border-white/10 text-center">

            <span class="text-[10px] sm:text-xs text-brand-gray uppercase tracking-widest block mb-1">
              Рекомендований розмір:
            </span>

            <div
              id="calc-result-size"
              class="text-3xl sm:text-4xl font-extrabold text-white font-mono my-1"
            >
              SIZE M
            </div>

            <p
              id="calc-result-desc"
              class="text-xs text-brand-olive font-medium"
            >
              Середня оверсайз посадка
            </p>

          </div>

        </div>
      </div>

      <div class="lg:col-span-7">

        <h2 class="text-2xl sm:text-4xl font-extrabold uppercase text-white mb-3 graffiti-font">
          SIZES HIGHLIGHTS
        </h2>

        <p class="text-brand-gray text-xs sm:text-base mb-6 sm:mb-8">
          Baggy Pants мають масивний об'ємний крій.
          Доступні: <strong>S, M, L</strong>.
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">

          <div class="glass-card p-4 rounded-xl text-center border-t-2 border-brand-accent">

            <div class="w-10 h-10 rounded-full bg-brand-accent/20 mx-auto flex items-center justify-center font-bold text-white mb-3">
              S
            </div>

            <h4 class="font-bold text-white text-sm">
              SIZE S
            </h4>

            <p class="text-xs text-brand-gray mt-1">
              Зріст: <strong>155 cm</strong><br>
              Вага: <strong>45 kg</strong>
            </p>

          </div>

          <div class="glass-card p-4 rounded-xl text-center border-t-2 border-brand-accent relative">

            <span class="absolute -top-2.5 right-2 px-2 py-0.5 rounded bg-brand-accent text-[9px] font-bold text-white uppercase">
              Popular
            </span>

            <div class="w-10 h-10 rounded-full bg-brand-accent/20 mx-auto flex items-center justify-center font-bold text-white mb-3">
              M
            </div>

            <h4 class="font-bold text-white text-sm">
              SIZE M
            </h4>

            <p class="text-xs text-brand-gray mt-1">
              Зріст: <strong>165 cm</strong><br>
              Вага: <strong>53 kg</strong>
            </p>

          </div>

          <div class="glass-card p-4 rounded-xl text-center border-t-2 border-brand-accent">

            <div class="w-10 h-10 rounded-full bg-brand-accent/20 mx-auto flex items-center justify-center font-bold text-white mb-3">
              L
            </div>

            <h4 class="font-bold text-white text-sm">
              SIZE L
            </h4>

            <p class="text-xs text-brand-gray mt-1">
              Зріст: <strong>175 cm</strong><br>
              Вага: <strong>65 kg</strong>
            </p>

          </div>

        </div>
      </div>

    </div>
  </section>

  <!-- FOOTER -->
  <footer class="mt-auto border-t border-white/10 bg-brand-black py-8">

    <div class="max-w-7xl mx-auto px-4 text-center">

      <span class="font-bold text-lg text-white graffiti-font block mb-2">
        WETRYIT CLOTHING
      </span>

      <div class="text-xs text-brand-gray">
        © 2026 WETRYIT.CLO. Всі права захищено.
      </div>

    </div>
  </footer>

  <!-- PRODUCT MODAL -->
  <div
    id="product-modal"
    class="fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4 hidden opacity-0 transition-opacity duration-300"
  >

    <div
      class="glass-card max-w-md w-full rounded-2xl overflow-hidden relative max-h-[90vh] flex flex-col border border-white/20 transform scale-95 transition-transform duration-300"
      id="modal-box"
    >

      <button
        onclick="closeModal()"
        aria-label="Закрити"
        class="absolute top-4 right-4 z-10 p-2 rounded-full bg-black/60 text-white hover:bg-black transition-colors"
      >
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>

      <div
        class="p-5 sm:p-8 space-y-5 text-center overflow-y-auto"
        id="modal-content"
      ></div>

    </div>
  </div>

  <!-- CART -->
  <div
    id="cart-modal"
    class="fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4 hidden opacity-0 transition-opacity duration-300"
  >

    <div
      class="glass-card max-w-lg w-full rounded-2xl overflow-hidden relative max-h-[90vh] flex flex-col border border-white/20 transform scale-95 transition-transform duration-300"
      id="cart-box"
    >

      <div class="flex items-center justify-between p-5 sm:p-6 border-b border-white/10">

        <h3 class="text-xl font-extrabold uppercase graffiti-font text-white flex items-center gap-2.5">
          Кошик

          <span
            id="cart-modal-count"
            class="hidden w-6 h-6 rounded-full bg-white text-brand-black text-xs font-extrabold items-center justify-center"
          >
            0
          </span>
        </h3>

        <button
          onclick="closeCart()"
          aria-label="Закрити"
          class="p-2 rounded-full bg-black/40 text-white hover:bg-black transition-colors"
        >
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>

      </div>

      <div
        id="cart-items"
        class="p-5 sm:p-6 space-y-3 overflow-y-auto custom-scrollbar"
      ></div>

      <div class="p-5 sm:p-6 border-t border-white/10 space-y-4">

        <div class=
