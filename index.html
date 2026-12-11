<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="BentoCal" />
  <meta name="theme-color" content="#1e1b4b" />
  <link id="apple-touch-icon-link" rel="apple-touch-icon" sizes="180x180" href="" />
  <link id="favicon-link" rel="icon" type="image/png" href="" />
  <title>BentoCal - Menú Semanal, Tracker y Compra Anime</title>
  <script>
    // Genera el icono oficial de BentoCal (180x180) para iPhone / Pantalla de inicio
    (function generateAppIcon() {
      try {
        const canvas = document.createElement('canvas');
        canvas.width = 180;
        canvas.height = 180;
        const ctx = canvas.getContext('2d');
        const grad = ctx.createLinearGradient(0, 0, 180, 180);
        grad.addColorStop(0, '#f43f5e');
        grad.addColorStop(0.5, '#db2777');
        grad.addColorStop(1, '#1e1b4b');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, 180, 180);

        ctx.font = '96px serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText('🍱', 90, 82);

        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 24px sans-serif';
        ctx.fillText('BentoCal', 90, 150);

        const dataUrl = canvas.toDataURL('image/png');
        const appleLink = document.getElementById('apple-touch-icon-link');
        const favLink = document.getElementById('favicon-link');
        if (appleLink) appleLink.href = dataUrl;
        if (favLink) favLink.href = dataUrl;
      } catch (e) {}
    })();
  </script>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            cream: '#FAF9F6',
            sage: {
              50: '#F2F6F3',
              100: '#E1ECE4',
              200: '#C5D9CB',
              600: '#2E6F40',
              700: '#245833',
              800: '#1D4629',
              900: '#16351F'
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Anula cualquier contenedor estrecho si GitHub Pages lo envuelve en markdown-body */
    .markdown-body, .container-lg, .px-3.my-5 {
      max-width: 100% !important;
      width: 100% !important;
      padding: 0 !important;
      margin: 0 !important;
    }
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      max-width: 100%;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      -webkit-text-size-adjust: 100%;
    }
    html {
      font-size: 16px;
    }
    body {
      background-color: #FBF7F4;
      background-image:
        radial-gradient(circle at 10% 15%, rgba(244, 63, 94, 0.14) 0%, transparent 36%),
        radial-gradient(circle at 90% 10%, rgba(99, 102, 241, 0.14) 0%, transparent 38%),
        radial-gradient(circle at 85% 88%, rgba(16, 185, 129, 0.12) 0%, transparent 35%),
        radial-gradient(#cbd5e1 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 100% 100%, 20px 20px;
      color: #1F2937;
      font-family: 'Inter', sans-serif;
      padding-bottom: env(safe-area-inset-bottom);
    }
    header.sticky {
      padding-top: env(safe-area-inset-top);
    }
    @media screen and (max-width: 768px) {
      input[type="text"],
      input[type="number"],
      select {
        font-size: 16px !important;
      }
    }
    .anime-hero-banner {
      background: linear-gradient(135deg, #1e1b4b 0%, #312e81 45%, #881337 100%);
      position: relative;
      overflow: hidden;
    }
    .anime-hero-banner::before {
      content: "";
      position: absolute;
      inset: 0;
      opacity: 0.14;
      background-image: repeating-radial-gradient(circle at 100% 0%, transparent 0, transparent 14px, rgba(255,255,255,0.45) 15px, transparent 16px);
      pointer-events: none;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-emerald-100 selection:text-emerald-900">

  <!-- Barra de navegación superior -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-rose-200/70 shadow-2xs">
    <div class="max-w-6xl mx-auto px-3.5 sm:px-6 py-3 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-rose-500 via-pink-600 to-indigo-800 text-white flex items-center justify-center shadow-sm text-xl select-none">
          🍱
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="font-extrabold text-xl sm:text-2xl tracking-tight text-indigo-950">Bento<span class="text-rose-600">Cal</span></h1>
            <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-rose-50 text-rose-700 border border-rose-200">
              弁当 · Cesta & Macros
            </span>
          </div>
          <p class="text-xs text-gray-500 hidden sm:block">Tu dojo semanal de menús, calorías y compra inteligente</p>
        </div>
      </div>

      <!-- Indicador rápido de presupuesto y súper activo -->
      <div class="flex items-center gap-1.5 sm:gap-3">
        <div id="header-super-badge" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-sage-50 border border-sage-200 text-xs sm:text-sm font-bold text-sage-800">
          <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
          <span id="header-super-name">Mercadona</span>
        </div>
        <div class="px-3 py-2 rounded-xl bg-amber-50 border border-amber-200 text-xs sm:text-sm font-extrabold text-amber-900">
          <span class="hidden sm:inline">Presupuesto: </span><span id="header-budget-display">65,00 €</span>
        </div>
      </div>
    </div>

    <!-- Pestañas de navegación principal -->
    <nav class="max-w-6xl mx-auto px-3 sm:px-6 flex gap-1 sm:gap-2 overflow-x-auto no-scrollbar">
      <button type="button" onclick="switchTab('config')" id="tab-btn-config" class="tab-btn flex items-center gap-2 px-4 py-3.5 text-sm sm:text-base font-bold border-b-2 border-emerald-600 text-emerald-700 whitespace-nowrap transition cursor-pointer">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"/></svg>
        1. Perfil
      </button>
      <button type="button" onclick="switchTab('menu')" id="tab-btn-menu" class="tab-btn flex items-center gap-2 px-4 py-3.5 text-sm sm:text-base font-bold border-b-2 border-transparent text-gray-500 hover:text-gray-800 whitespace-nowrap transition cursor-pointer">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
        2. Menú y Tracker
        <span id="menu-count-badge" class="hidden px-2 py-0.5 text-xs rounded-full bg-emerald-100 text-emerald-800 font-bold">7d</span>
      </button>
      <button type="button" onclick="switchTab('shopping')" id="tab-btn-shopping" class="tab-btn flex items-center gap-2 px-4 py-3.5 text-sm sm:text-base font-bold border-b-2 border-transparent text-gray-500 hover:text-gray-800 whitespace-nowrap transition cursor-pointer">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/></svg>
        3. Cesta
        <span id="shopping-count-badge" class="px-2 py-0.5 text-xs rounded-full bg-sage-100 text-sage-800 font-bold">0</span>
      </button>
    </nav>
  </header>

  <!-- Contenedor principal -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-3 sm:px-6 py-4 sm:py-8">

    <!-- Cabecera decorativa temática Anime -->
    <div class="anime-hero-banner rounded-3xl p-4 sm:p-5 mb-6 text-white shadow-md flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
      <div class="flex items-center gap-3.5 relative z-10">
        <div class="w-12 h-12 rounded-2xl bg-white/15 backdrop-blur-xs border border-white/25 flex items-center justify-center text-2xl shrink-0">
          🍙
        </div>
        <div>
          <div class="flex items-center gap-2">
            <span class="text-[10px] uppercase tracking-widest font-bold px-2 py-0.5 rounded-full bg-rose-500/85 text-white">BentoCal · 栄養トラッカー</span>
          </div>
          <p class="text-sm sm:text-base font-bold mt-1">Prepara tu Bento semanal, domina tus macros y optimiza tu cesta</p>
        </div>
      </div>
      <div class="relative z-10 flex items-center gap-2 text-xs font-semibold bg-white/10 border border-white/20 px-3 py-1.5 rounded-xl shrink-0">
        <span>✨ Modo Entrenamiento Nutricional</span>
      </div>
    </div>

    <!-- ==================== SECCIÓN 1: CONFIGURACIÓN ==================== -->
    <section id="section-config" class="animate-fade-in space-y-6">
      <div class="bg-white/95 rounded-3xl p-5 sm:p-8 shadow-xs border border-sage-200/70">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-sage-100">
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-sage-900">Configura tu compra, calorías y cocina</h2>
            <p class="text-sm text-gray-500 mt-1">BentoCal ajustará recetas, electrodomésticos, macros y precios reales a tu supermercado.</p>
          </div>
          <button type="button" onclick="loadDemoData()" class="self-start sm:self-auto px-3.5 py-2 rounded-xl text-xs font-semibold bg-sage-50 hover:bg-sage-100 text-sage-700 border border-sage-200 transition cursor-pointer">
            ⚡ Cargar menú de ejemplo rápido
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 pt-6">
          <!-- Columna izquierda: Supermercado y Presupuesto -->
          <div class="lg:col-span-6 space-y-6">
            <div>
              <label class="block text-sm font-bold text-gray-800 mb-2.5">¿En qué supermercado vas a comprar?</label>
              <div id="supermarket-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5"></div>
              <p id="supermarket-note" class="text-xs text-gray-500 mt-2 bg-sage-50/80 p-2.5 rounded-xl border border-sage-100">
                Precios calibrados con referencias habituales de <strong>Hacendado / Mercadona</strong>.
              </p>
            </div>

            <!-- Presupuesto semanal -->
            <div class="bg-cream rounded-2xl p-4 sm:p-5 border border-sage-200/70">
              <div class="flex items-center justify-between mb-2">
                <label for="budget-slider" class="text-sm font-bold text-gray-800">Presupuesto semanal máximo</label>
                <div class="flex items-center gap-1 bg-white px-3 py-1 rounded-xl border border-sage-200 shadow-2xs">
                  <input type="number" id="budget-input" min="20" max="300" step="5" value="65" class="w-14 text-right font-extrabold text-emerald-700 text-base focus:outline-none" />
                  <span class="font-bold text-gray-500 text-sm">€</span>
                </div>
              </div>
              <input type="range" id="budget-slider" min="20" max="250" step="5" value="65" class="w-full accent-emerald-600 cursor-pointer h-2 bg-sage-200 rounded-lg" />
              <div class="flex justify-between text-[11px] text-gray-400 mt-1.5 font-medium">
                <span>20 € (Ahorro)</span>
                <span>75 € (Estándar)</span>
                <span>150 €+ (Amplio)</span>
              </div>
            </div>

            <!-- Comensales y Comidas del día -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="bg-white rounded-2xl p-4 border border-sage-200/80">
                <span class="block text-xs font-bold uppercase tracking-wider text-gray-400 mb-3">Comensales</span>
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div>
                      <p class="text-sm font-semibold text-gray-800">Adultos</p>
                      <p class="text-[11px] text-gray-400">Ración completa</p>
                    </div>
                    <div class="flex items-center gap-2">
                      <button type="button" onclick="updateCount('adults', -1)" class="w-8 h-8 rounded-xl bg-sage-50 hover:bg-sage-100 text-sage-800 font-bold border border-sage-200 cursor-pointer">-</button>
                      <span id="adults-count" class="w-6 text-center font-bold text-sm">2</span>
                      <button type="button" onclick="updateCount('adults', 1)" class="w-8 h-8 rounded-xl bg-sage-50 hover:bg-sage-100 text-sage-800 font-bold border border-sage-200 cursor-pointer">+</button>
                    </div>
                  </div>
                  <div class="flex items-center justify-between">
                    <div>
                      <p class="text-sm font-semibold text-gray-800">Niños</p>
                      <p class="text-[11px] text-gray-400">Media ración</p>
                    </div>
                    <div class="flex items-center gap-2">
                      <button type="button" onclick="updateCount('children', -1)" class="w-8 h-8 rounded-xl bg-sage-50 hover:bg-sage-100 text-sage-800 font-bold border border-sage-200 cursor-pointer">-</button>
                      <span id="children-count" class="w-6 text-center font-bold text-sm">0</span>
                      <button type="button" onclick="updateCount('children', 1)" class="w-8 h-8 rounded-xl bg-sage-50 hover:bg-sage-100 text-sage-800 font-bold border border-sage-200 cursor-pointer">+</button>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white rounded-2xl p-4 border border-sage-200/80">
                <span class="block text-xs font-bold uppercase tracking-wider text-gray-400 mb-3">Comidas a planificar</span>
                <div class="space-y-2" id="meal-type-options">
                  <button type="button" onclick="setMealType('all')" data-meal="all" class="meal-type-btn w-full text-left px-3 py-2 rounded-xl text-xs font-semibold border border-emerald-600 bg-emerald-50 text-emerald-900 transition cursor-pointer">
                    🌅 Desayuno, Comida y Cena
                  </button>
                  <button type="button" onclick="setMealType('both')" data-meal="both" class="meal-type-btn w-full text-left px-3 py-2 rounded-xl text-xs font-semibold border border-gray-200 text-gray-600 hover:bg-gray-50 transition cursor-pointer">
                    🍽️ Comida y Cena (14 platos)
                  </button>
                  <button type="button" onclick="setMealType('lunch')" data-meal="lunch" class="meal-type-btn w-full text-left px-3 py-2 rounded-xl text-xs font-semibold border border-gray-200 text-gray-600 hover:bg-gray-50 transition cursor-pointer">
                    ☀️ Solo Comidas (7 platos)
                  </button>
                  <button type="button" onclick="setMealType('dinner')" data-meal="dinner" class="meal-type-btn w-full text-left px-3 py-2 rounded-xl text-xs font-semibold border border-gray-200 text-gray-600 hover:bg-gray-50 transition cursor-pointer">
                    🌙 Solo Cenas (7 platos)
                  </button>
                </div>
              </div>
            </div>

            <!-- Objetivos nutricionales diarios editables -->
            <div class="bg-emerald-50/60 rounded-2xl p-4 sm:p-5 border border-emerald-200/80">
              <div class="flex items-center justify-between mb-3">
                <div>
                  <span class="block text-xs font-bold uppercase tracking-wider text-emerald-800">Objetivos Nutricionales Diarios</span>
                  <p class="text-[11px] text-gray-500">Se usarán para diseñar tu menú y en el tracker de calorías.</p>
                </div>
                <span class="text-lg">🥗</span>
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div class="bg-white p-3 rounded-xl border border-emerald-200/80">
                  <label for="target-calories-input" class="block text-[11px] font-bold text-gray-500 mb-1">Calorías / día</label>
                  <div class="flex items-center justify-between gap-1">
                    <input type="number" id="target-calories-input" min="1000" max="5000" step="50" value="2000"
                      class="w-full font-extrabold text-sage-900 text-base focus:outline-none" />
                    <span class="text-xs font-bold text-orange-600 shrink-0">kcal</span>
                  </div>
                </div>
                <div class="bg-white p-3 rounded-xl border border-emerald-200/80">
                  <label for="target-protein-input" class="block text-[11px] font-bold text-gray-500 mb-1">Proteínas / día</label>
                  <div class="flex items-center justify-between gap-1">
                    <input type="number" id="target-protein-input" min="30" max="350" step="5" value="120"
                      class="w-full font-extrabold text-sage-900 text-base focus:outline-none" />
                    <span class="text-xs font-bold text-emerald-700 shrink-0">g</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Columna derecha: Preferencias, Alergias y Electrodomésticos -->
          <div class="lg:col-span-6 space-y-6">
            <div>
              <label class="block text-sm font-bold text-gray-800 mb-2">Estilo de alimentación y preferencias</label>
              <div id="diet-chips" class="flex flex-wrap gap-2"></div>
            </div>

            <div>
              <label for="excluded-foods" class="block text-sm font-bold text-gray-800 mb-1.5">Alergias o ingredientes a evitar</label>
              <input type="text" id="excluded-foods" placeholder="Ej: sin marisco, no me gusta el brócoli, sin lactosa..." class="w-full px-4 py-2.5 rounded-xl border border-sage-200 bg-cream/50 text-sm focus:outline-none focus:border-emerald-500 focus:bg-white transition" />
            </div>

            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="block text-sm font-bold text-gray-800">Electrodomésticos disponibles (Filtro estricto)</label>
                <span class="text-[11px] font-semibold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-md">Solo usará los marcados</span>
              </div>
              <div id="appliances-chips" class="flex flex-wrap gap-2"></div>
            </div>

            <!-- Botón principal de generación -->
            <div class="pt-2">
              <button type="button" id="generate-btn" onclick="generateWeeklyPlan()" class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-indigo-900 via-rose-700 to-emerald-700 hover:opacity-95 text-white font-bold text-base shadow-md hover:shadow-lg transition flex items-center justify-center gap-2.5 cursor-pointer">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                </svg>
                <span>Generar Menú Semanal y Lista</span>
              </button>
              <p class="text-center text-xs text-gray-400 mt-2">
                Calcula platos equilibrados, calorías, proteínas y agrupa los productos por pasillos del súper.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECCIÓN 2: MENÚ SEMANAL Y TRACKER ==================== -->
    <section id="section-menu" class="hidden animate-fade-in space-y-6">
      <div id="menu-empty-state" class="bg-white/95 rounded-3xl p-10 text-center border border-sage-200/70 shadow-xs">
        <div class="w-16 h-16 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mx-auto mb-4 text-3xl">
          🍱
        </div>
        <h3 class="text-lg font-bold text-gray-900">Aún no has generado tu menú semanal</h3>
        <p class="text-sm text-gray-500 max-w-md mx-auto mt-1 mb-5">Configura tu presupuesto, supermercado y objetivos nutricionales en la primera pestaña para obtener tus recetas y llevar el control diario.</p>
        <button type="button" onclick="switchTab('config')" class="px-5 py-2.5 rounded-xl bg-emerald-600 text-white font-semibold text-sm hover:bg-emerald-700 transition cursor-pointer">
          Ir a Configurar Perfil
        </button>
      </div>

      <div id="menu-content" class="hidden space-y-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white/95 p-4 sm:p-5 rounded-2xl border border-sage-200/70 shadow-2xs">
          <div>
            <h2 class="text-lg sm:text-xl font-bold text-sage-900">Tu Menú y Tracker Diario</h2>
            <p id="menu-summary-subtitle" class="text-xs sm:text-sm text-gray-500">Marca las comidas consumidas o añade productos extra para llevar tu cuenta de kcal y proteínas.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="generateWeeklyPlan()" class="px-3.5 py-2 rounded-xl bg-sage-50 hover:bg-sage-100 text-sage-800 border border-sage-200 text-xs font-semibold flex items-center gap-1.5 transition cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
              Regenerar todo
            </button>
            <button type="button" onclick="switchTab('shopping')" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold flex items-center gap-1.5 shadow-2xs transition cursor-pointer">
              <span>Ver Lista de la Compra</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
            </button>
          </div>
        </div>

        <div id="day-filter-bar" class="flex gap-1.5 overflow-x-auto no-scrollbar pb-1"></div>
        <div id="menu-days-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-5"></div>
      </div>
    </section>

    <!-- ==================== SECCIÓN 3: LISTA DE LA COMPRA ==================== -->
    <section id="section-shopping" class="hidden animate-fade-in space-y-6">
      <div class="bg-white/95 rounded-3xl p-5 sm:p-6 border border-sage-200/70 shadow-xs">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <div class="flex items-center gap-2">
              <h2 class="text-lg sm:text-xl font-bold text-sage-900">Lista de la Compra</h2>
              <span id="shopping-super-pill" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">Mercadona</span>
            </div>
            <p class="text-xs sm:text-sm text-gray-500 mt-0.5">Ordenada por pasillos. Pulsa un precio para ajustarlo o abre el producto en la tienda.</p>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="copyShoppingListToClipboard()" class="px-3.5 py-2 rounded-xl bg-sage-50 hover:bg-sage-100 text-sage-800 border border-sage-200 text-xs font-semibold flex items-center gap-1.5 transition cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"/></svg>
              Copiar para WhatsApp
            </button>
            <button type="button" onclick="clearCheckedItems()" class="px-3.5 py-2 rounded-xl bg-white hover:bg-red-50 text-gray-600 hover:text-red-600 border border-gray-200 text-xs font-semibold transition cursor-pointer">
              Limpiar tachados
            </button>
          </div>
        </div>

        <div class="mt-5 pt-4 border-t border-sage-100">
          <div class="flex flex-wrap items-end justify-between gap-2 mb-2">
            <div>
              <span class="text-xs font-medium text-gray-500 block">Coste estimado de la cesta</span>
              <span id="shopping-total-price" class="text-2xl sm:text-3xl font-extrabold text-sage-900">0,00 €</span>
              <span id="shopping-budget-diff" class="text-xs font-semibold ml-2 px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700">Dentro de presupuesto</span>
            </div>
            <div class="text-right">
              <span class="text-xs text-gray-500">En el carrito: <strong id="shopping-checked-price" class="text-gray-800">0,00 €</strong></span>
              <span class="block text-[11px] text-gray-400"><span id="shopping-checked-count">0</span> de <span id="shopping-total-count">0</span> productos</span>
            </div>
          </div>
          <div class="w-full h-3 bg-sage-100 rounded-full overflow-hidden">
            <div id="budget-progress-bar" class="h-full bg-emerald-500 transition-all duration-300 rounded-full" style="width: 0%"></div>
          </div>
        </div>
      </div>

      <form onsubmit="addManualShoppingItem(event)" class="bg-white/95 rounded-2xl p-4 border border-sage-200/70 shadow-2xs flex flex-col sm:flex-row gap-2.5">
        <input type="text" id="manual-item-name" required placeholder="Añadir artículo extra (ej. Papel higiénico, Café molido...)" class="flex-1 px-3.5 py-2.5 rounded-xl border border-sage-200 text-sm focus:outline-none focus:border-emerald-500" />
        <select id="manual-item-aisle" class="px-3 py-2.5 rounded-xl border border-sage-200 text-sm bg-white text-gray-700 focus:outline-none focus:border-emerald-500">
          <option value="Otros y Hogar">🧹 Otros y Hogar</option>
          <option value="Frutería y Verduras">🥬 Frutería y Verduras</option>
          <option value="Carnicería y Pescadería">🥩 Carnicería y Pescadería</option>
          <option value="Lácteos y Huevos">🥛 Lácteos y Huevos</option>
          <option value="Despensa y Pasta">🍝 Despensa y Pasta</option>
          <option value="Panadería y Desayuno">🥖 Panadería y Desayuno</option>
          <option value="Congelados">❄️ Congelados</option>
        </select>
        <div class="flex gap-2">
          <input type="number" id="manual-item-price" step="0.05" min="0.10" placeholder="Precio €" value="2.50" class="w-24 px-3 py-2.5 rounded-xl border border-sage-200 text-sm text-right font-semibold focus:outline-none focus:border-emerald-500" />
          <button type="submit" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm whitespace-nowrap transition cursor-pointer">
            + Añadir
          </button>
        </div>
      </form>

      <div id="shopping-aisles-container" class="space-y-4"></div>
    </section>

  </main>

  <!-- ==================== MODAL: VER RECETA ==================== -->
  <div id="recipe-modal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-xs items-center justify-center p-4" onclick="if(event.target === this) closeModal('recipe-modal')">
    <div class="bg-white rounded-3xl max-w-lg w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-sage-100 animate-fade-in">
      <div class="p-5 sm:p-6 border-b border-sage-100 flex items-start justify-between gap-3 sticky top-0 bg-white/95 backdrop-blur-xs z-10">
        <div>
          <span id="recipe-modal-badge" class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 mb-1.5">Lunes · Comida</span>
          <h3 id="recipe-modal-title" class="text-lg sm:text-xl font-extrabold text-sage-900">Título de la receta</h3>
        </div>
        <button type="button" onclick="closeModal('recipe-modal')" class="p-2 rounded-xl bg-gray-100 hover:bg-gray-200 text-gray-600 transition cursor-pointer" aria-label="Cerrar">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div class="p-5 sm:p-6 space-y-5">
        <div class="flex flex-wrap gap-2 text-xs font-semibold text-gray-600">
          <span id="recipe-modal-time" class="px-3 py-1.5 rounded-xl bg-sage-50 border border-sage-200">⏱ 25 min</span>
          <span id="recipe-modal-appliance" class="px-3 py-1.5 rounded-xl bg-sage-50 border border-sage-200">🍳 Vitro / Inducción</span>
          <span id="recipe-modal-cost" class="px-3 py-1.5 rounded-xl bg-amber-50 border border-amber-200 text-amber-900">💶 ~3,40 €</span>
          <span id="recipe-modal-nutrition" class="px-3 py-1.5 rounded-xl bg-orange-50 border border-orange-200 text-orange-900">🔥 520 kcal · 💪 32 g prot.</span>
        </div>

        <div>
          <h4 class="text-sm font-bold text-sage-900 mb-2">Ingredientes necesarios</h4>
          <ul id="recipe-modal-ingredients" class="space-y-1.5 text-sm text-gray-700"></ul>
        </div>

        <div>
          <h4 class="text-sm font-bold text-sage-900 mb-2">Preparación paso a paso</h4>
          <ol id="recipe-modal-steps" class="space-y-2.5 text-sm text-gray-700 list-decimal list-inside"></ol>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: CAMBIAR PLATO (3 ALTERNATIVAS) ==================== -->
  <div id="swap-modal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-xs items-center justify-center p-4" onclick="if(event.target === this) closeModal('swap-modal')">
    <div class="bg-white rounded-3xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-sage-100 animate-fade-in">
      <div class="p-5 sm:p-6 border-b border-sage-100 flex items-start justify-between gap-3">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-600">Sustituir plato</span>
          <h3 id="swap-modal-subtitle" class="text-lg font-extrabold text-sage-900">Elige una de estas 3 alternativas</h3>
        </div>
        <button type="button" onclick="closeModal('swap-modal')" class="p-2 rounded-xl bg-gray-100 hover:bg-gray-200 text-gray-600 transition cursor-pointer" aria-label="Cerrar">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="swap-options-container" class="p-5 sm:p-6 space-y-3"></div>
    </div>
  </div>

  <!-- ==================== OVERLAY DE CARGA ==================== -->
  <div id="loading-overlay" class="hidden fixed inset-0 z-50 bg-indigo-950/60 backdrop-blur-xs items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-7 max-w-sm w-full text-center shadow-2xl space-y-4">
      <div class="w-12 h-12 border-4 border-rose-200 border-t-rose-600 rounded-full animate-spin mx-auto"></div>
      <div>
        <h3 id="loading-title" class="font-bold text-lg text-indigo-950">Preparando tu Bento semanal...</h3>
        <p id="loading-subtitle" class="text-xs text-gray-500 mt-1">Calculando precios reales de supermercado, calorías y proteínas.</p>
      </div>
    </div>
  </div>

  <!-- ==================== TOAST / NOTIFICACIÓN ==================== -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <script>
    // =========================================================================
    // 1. DATOS DE SUPERMERCADOS DE ESPAÑA Y PRECIOS ORIENTATIVOS REALES
    // =========================================================================
    const SUPERMARKETS = [
      {
        id: 'mercadona',
        name: 'Mercadona',
        brand: 'Hacendado / Bosque Verde',
        priceFactor: 1.00,
        color: 'border-emerald-600 bg-emerald-50/70 text-emerald-950',
        dot: 'bg-emerald-600',
        searchUrl: 'https://tienda.mercadona.es/search-results?query=',
        note: 'Precios calibrados con referencias habituales de Hacendado / Mercadona.'
      },
      {
        id: 'lidl',
        name: 'Lidl',
        brand: 'Milbona / Dulano / Chef Select',
        priceFactor: 0.94,
        color: 'border-blue-600 bg-blue-50/70 text-blue-950',
        dot: 'bg-blue-600',
        searchUrl: 'https://www.lidl.es/es/search?query=',
        note: 'Precios ajustados a marcas propias de Lidl (aprox. 5-6% más económico en básicos).'
      },
      {
        id: 'carrefour',
        name: 'Carrefour',
        brand: 'Carrefour Classic / De Nuestra Tierra',
        priceFactor: 1.04,
        color: 'border-sky-600 bg-sky-50/70 text-sky-950',
        dot: 'bg-sky-600',
        searchUrl: 'https://www.carrefour.es/?q=',
        note: 'Precios orientativos de Carrefour estándar (sin descuentos acumulados de ChequeAhorro).'
      },
      {
        id: 'alimerka',
        name: 'Alimerka',
        brand: 'Alimerka / Selección',
        priceFactor: 1.02,
        color: 'border-amber-600 bg-amber-50/70 text-amber-950',
        dot: 'bg-amber-600',
        searchUrl: 'https://www.alimerkaonline.es/tienda/buscar?q=',
        note: 'Precios calibrados con frescos y marca propia de Alimerka.'
      },
      {
        id: 'dia',
        name: 'Dia',
        brand: 'Dia / Al Punto / Mari Marinera',
        priceFactor: 0.96,
        color: 'border-rose-600 bg-rose-50/70 text-rose-950',
        dot: 'bg-rose-600',
        searchUrl: 'https://www.dia.es/search?q=',
        note: 'Precios orientativos de tiendas Dia y su surtido de marca propia.'
      },
      {
        id: 'eroski',
        name: 'Eroski',
        brand: 'Eroski Basic / SeleQtia',
        priceFactor: 1.01,
        color: 'border-red-600 bg-red-50/70 text-red-950',
        dot: 'bg-red-600',
        searchUrl: 'https://supermercado.eroski.es/es/search/results/?q=',
        note: 'Precios orientativos de Eroski en frescos y despensa.'
      }
    ];

    const DIET_OPTIONS = [
      'Equilibrada y mediterránea',
      'Económica (máximo ahorro)',
      'Rápida (menos de 20 min)',
      'Alta en proteínas',
      'Vegetariana',
      'Sin gluten',
      'Baja en calorías'
    ];

    const APPLIANCE_OPTIONS = [
      'Vitro / Inducción',
      'Horno',
      'Microondas',
      'Freidora de aire (Airfryer)',
      'Robot de cocina (Thermomix / Monsieur)',
      'Olla express'
    ];

    const AISLE_ICONS = {
      'Frutería y Verduras': '🥬',
      'Carnicería y Pescadería': '🥩',
      'Lácteos y Huevos': '🥛',
      'Despensa y Pasta': '🍝',
      'Panadería y Desayuno': '🥖',
      'Congelados': '❄️',
      'Otros y Hogar': '🧹'
    };

    const STORAGE_KEY = 'bentocal_state_v1';

    // =========================================================================
    // 2. ESTADO GLOBAL DE LA APLICACIÓN
    // =========================================================================
    let appState = {
      activeTab: 'config',
      selectedDayFilter: 'all',
      config: {
        supermarketId: 'mercadona',
        budget: 65,
        adults: 2,
        children: 0,
        mealType: 'all',
        targetCalories: 2000,
        targetProtein: 120,
        preferences: ['Equilibrada y mediterránea'],
        excludedFoods: '',
        appliances: ['Vitro / Inducción', 'Horno', 'Microondas']
      },
      weeklyMenu: [],
      shoppingList: [],
      extraItems: []
    };

    let currentSwapContext = null;
    let currentSwapAlternatives = [];

    // =========================================================================
    // 3. INICIALIZACIÓN Y PERSISTENCIA LOCAL
    // =========================================================================
    function initApp() {
      loadState();
      renderSupermarketCards();
      renderDietChips();
      renderApplianceChips();
      syncConfigInputsWithState();
      updateHeaderBadges();

      if (appState.weeklyMenu && appState.weeklyMenu.length > 0) {
        renderWeeklyMenu();
      }
      renderShoppingList();
      switchTab(appState.activeTab || 'config');
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        console.warn('No se pudo guardar en localStorage:', e);
      }
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          appState = {
            ...appState,
            ...parsed,
            config: { ...appState.config, ...(parsed.config || {}) }
          };
        }
      } catch (e) {
        console.warn('Error leyendo localStorage:', e);
      }
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const toast = document.createElement('div');
      const bg = type === 'error' ? 'bg-red-600' : type === 'info' ? 'bg-indigo-900' : 'bg-emerald-700';
      toast.className = `${bg} text-white text-xs sm:text-sm font-semibold px-4 py-3 rounded-2xl shadow-lg animate-fade-in max-w-xs`;
      toast.textContent = message;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transition = 'opacity 0.25s';
        setTimeout(() => toast.remove(), 260);
      }, 3200);
    }

    function formatEuro(amount) {
      return Number(amount || 0).toFixed(2).replace('.', ',') + ' €';
    }

    function getCurrentSupermarket() {
      return SUPERMARKETS.find(s => s.id === appState.config.supermarketId) || SUPERMARKETS[0];
    }

    // =========================================================================
    // 4. NAVEGACIÓN Y CONTROLES DE CONFIGURACIÓN
    // =========================================================================
    function switchTab(tabName) {
      appState.activeTab = tabName;
      ['config', 'menu', 'shopping'].forEach(t => {
        const section = document.getElementById(`section-${t}`);
        const btn = document.getElementById(`tab-btn-${t}`);
        if (!section || !btn) return;
        if (t === tabName) {
          section.classList.remove('hidden');
          btn.classList.add('border-emerald-600', 'text-emerald-700');
          btn.classList.remove('border-transparent', 'text-gray-500');
        } else {
          section.classList.add('hidden');
          btn.classList.remove('border-emerald-600', 'text-emerald-700');
          btn.classList.add('border-transparent', 'text-gray-500');
        }
      });
      saveState();
    }

    function renderSupermarketCards() {
      const grid = document.getElementById('supermarket-grid');
      if (!grid) return;
      grid.innerHTML = SUPERMARKETS.map(s => {
        const selected = s.id === appState.config.supermarketId;
        return `
          <button type="button" onclick="selectSupermarket('${s.id}')"
            class="p-3.5 rounded-2xl border-2 text-left transition flex flex-col justify-between cursor-pointer ${
              selected ? s.color + ' shadow-xs' : 'border-gray-200 bg-white hover:border-sage-300 text-gray-700'
            }">
            <div class="flex items-center justify-between w-full mb-1">
              <span class="font-bold text-base">${s.name}</span>
              <span class="w-3 h-3 rounded-full ${selected ? s.dot : 'bg-gray-200'}"></span>
            </div>
            <span class="text-xs opacity-75 truncate w-full">${s.brand.split('/')[0].trim()}</span>
          </button>
        `;
      }).join('');

      const current = getCurrentSupermarket();
      const noteEl = document.getElementById('supermarket-note');
      if (noteEl) {
        noteEl.innerHTML = `Precios calibrados con referencias habituales de <strong>${current.brand}</strong> (${current.name}).`;
      }
    }

    function selectSupermarket(id) {
      const prevSuper = getCurrentSupermarket();
      appState.config.supermarketId = id;
      const newSuper = getCurrentSupermarket();

      const ratio = newSuper.priceFactor / prevSuper.priceFactor;
      appState.shoppingList.forEach(item => {
        item.price = Number((item.price * ratio).toFixed(2));
      });
      appState.weeklyMenu.forEach(day => {
        if (day.breakfast) day.breakfast.estimatedCost = Number((day.breakfast.estimatedCost * ratio).toFixed(2));
        if (day.lunch) day.lunch.estimatedCost = Number((day.lunch.estimatedCost * ratio).toFixed(2));
        if (day.dinner) day.dinner.estimatedCost = Number((day.dinner.estimatedCost * ratio).toFixed(2));
      });

      renderSupermarketCards();
      updateHeaderBadges();
      renderWeeklyMenu();
      renderShoppingList();
      saveState();
      showToast(`Supermercado cambiado a ${newSuper.name}`);
    }

    function renderDietChips() {
      const container = document.getElementById('diet-chips');
      if (!container) return;
      container.innerHTML = DIET_OPTIONS.map(opt => {
        const active = appState.config.preferences.includes(opt);
        return `
          <button type="button" onclick="toggleChip('preferences', '${opt}')"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold border transition cursor-pointer ${
              active
                ? 'bg-emerald-600 text-white border-emerald-600 shadow-2xs'
                : 'bg-cream text-gray-700 border-sage-200 hover:bg-sage-50'
            }">
            ${active ? '✓ ' : ''}${opt}
          </button>
        `;
      }).join('');
    }

    function renderApplianceChips() {
      const container = document.getElementById('appliances-chips');
      if (!container) return;
      container.innerHTML = APPLIANCE_OPTIONS.map(opt => {
        const active = appState.config.appliances.includes(opt);
        return `
          <button type="button" onclick="toggleChip('appliances', '${opt}')"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold border transition cursor-pointer ${
              active
                ? 'bg-sage-800 text-white border-sage-800 shadow-2xs'
                : 'bg-white text-gray-600 border-gray-200 hover:bg-gray-50'
            }">
            ${active ? '✓ ' : ''}${opt}
          </button>
        `;
      }).join('');
    }

    function toggleChip(field, value) {
      const list = appState.config[field];
      const idx = list.indexOf(value);
      if (idx >= 0) {
        if (field === 'appliances' && list.length === 1) {
          showToast('Debes dejar al menos un electrodoméstico seleccionado', 'error');
          return;
        }
        list.splice(idx, 1);
      } else {
        list.push(value);
      }
      if (field === 'preferences') renderDietChips();
      if (field === 'appliances') renderApplianceChips();
      saveState();
    }

    function updateCount(who, delta) {
      const current = appState.config[who];
      const min = who === 'adults' ? 1 : 0;
      const next = Math.max(min, Math.min(10, current + delta));
      appState.config[who] = next;
      const countEl = document.getElementById(`${who}-count`);
      if (countEl) countEl.textContent = next;
      saveState();
    }

    function setMealType(type) {
      appState.config.mealType = type;
      document.querySelectorAll('.meal-type-btn').forEach(btn => {
        if (btn.dataset.meal === type) {
          btn.className = 'meal-type-btn w-full text-left px-3 py-2 rounded-xl text-xs font-semibold border border-emerald-600 bg-emerald-50 text-emerald-900 transition cursor-pointer';
        } else {
          btn.className = 'meal-type-btn w-full text-left px-3 py-2 rounded-xl text-xs font-semibold border border-gray-200 text-gray-600 hover:bg-gray-50 transition cursor-pointer';
        }
      });
      saveState();
    }

    function syncConfigInputsWithState() {
      const slider = document.getElementById('budget-slider');
      const input = document.getElementById('budget-input');
      const excluded = document.getElementById('excluded-foods');
      const kcalInput = document.getElementById('target-calories-input');
      const protInput = document.getElementById('target-protein-input');

      if (slider) slider.value = appState.config.budget;
      if (input) input.value = appState.config.budget;
      if (excluded) excluded.value = appState.config.excludedFoods || '';
      if (kcalInput) kcalInput.value = appState.config.targetCalories || 2000;
      if (protInput) protInput.value = appState.config.targetProtein || 120;

      const adultsEl = document.getElementById('adults-count');
      const childrenEl = document.getElementById('children-count');
      if (adultsEl) adultsEl.textContent = appState.config.adults;
      if (childrenEl) childrenEl.textContent = appState.config.children;
      setMealType(appState.config.mealType);

      if (slider && input) {
        slider.addEventListener('input', (e) => {
          const val = Number(e.target.value);
          input.value = val;
          appState.config.budget = val;
          updateHeaderBadges();
          renderShoppingList();
          saveState();
        });

        input.addEventListener('change', (e) => {
          let val = Number(e.target.value);
          if (isNaN(val) || val < 15) val = 15;
          if (val > 500) val = 500;
          input.value = val;
          slider.value = Math.min(250, val);
          appState.config.budget = val;
          updateHeaderBadges();
          renderShoppingList();
          saveState();
        });
      }

      if (excluded) {
        excluded.addEventListener('input', (e) => {
          appState.config.excludedFoods = e.target.value;
          saveState();
        });
      }

      if (kcalInput) {
        kcalInput.addEventListener('change', (e) => {
          let val = Number(e.target.value);
          if (isNaN(val) || val < 800) val = 800;
          if (val > 6000) val = 6000;
          kcalInput.value = val;
          appState.config.targetCalories = val;
          renderWeeklyMenu();
          saveState();
        });
      }

      if (protInput) {
        protInput.addEventListener('change', (e) => {
          let val = Number(e.target.value);
          if (isNaN(val) || val < 20) val = 20;
          if (val > 400) val = 400;
          protInput.value = val;
          appState.config.targetProtein = val;
          renderWeeklyMenu();
          saveState();
        });
      }
    }

    function updateHeaderBadges() {
      const sup = getCurrentSupermarket();
      const nameEl = document.getElementById('header-super-name');
      const budgetEl = document.getElementById('header-budget-display');
      const pillEl = document.getElementById('shopping-super-pill');
      if (nameEl) nameEl.textContent = sup.name;
      if (budgetEl) budgetEl.textContent = formatEuro(appState.config.budget);
      if (pillEl) pillEl.textContent = sup.name;
    }

    // =========================================================================
    // 5. INTEGRACIÓN CON GEMINI PARA GENERAR MENÚS, TRACKER Y ALTERNATIVAS
    // =========================================================================
    async function callGeminiJSON(promptText, maxTokens = 8192, useGoogleSearch = false) {
      const apiKey = "";
      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

      const payload = {
        contents: [{ parts: [{ text: promptText }] }],
        generationConfig: {
          temperature: 0.5,
          maxOutputTokens: maxTokens
        }
      };

      if (useGoogleSearch) {
        payload.tools = [{ google_search: {} }];
      } else {
        payload.generationConfig.responseMimeType = "application/json";
      }

      const delays = [1000, 2000];
      for (let attempt = 0; attempt <= delays.length; attempt++) {
        try {
          const response = await fetch(url, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }

          const data = await response.json();
          const rawText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!rawText) throw new Error('Respuesta vacía');
          const jsonMatch = rawText.match(/\{[\s\S]*\}/);
          const cleanJson = (jsonMatch ? jsonMatch[0] : rawText).replace(/^```json\s*/i, '').replace(/```\s*$/, '').trim();
          return JSON.parse(cleanJson);
        } catch (err) {
          if (attempt === delays.length) throw err;
          await new Promise(res => setTimeout(res, delays[attempt]));
        }
      }
    }

    function setLoading(isLoading, title = 'Preparando tu Bento semanal...', subtitle = 'Ajustando recetas, macros y precios reales.') {
      const overlay = document.getElementById('loading-overlay');
      const titleEl = document.getElementById('loading-title');
      const subEl = document.getElementById('loading-subtitle');
      if (!overlay) return;
      if (titleEl) titleEl.textContent = title;
      if (subEl) subEl.textContent = subtitle;
      if (isLoading) {
        overlay.classList.remove('hidden');
        overlay.classList.add('flex');
      } else {
        overlay.classList.add('hidden');
        overlay.classList.remove('flex');
      }
    }

    async function generateWeeklyPlan() {
      const sup = getCurrentSupermarket();
      const { budget, adults, children, mealType, targetCalories, targetProtein, preferences, excludedFoods, appliances } = appState.config;

      const includeBreakfast = mealType === 'all';
      const includeLunch = mealType === 'all' || mealType === 'both' || mealType === 'lunch';
      const includeDinner = mealType === 'all' || mealType === 'both' || mealType === 'dinner';

      const mealDesc =
        mealType === 'all' ? 'DESAYUNO, COMIDA y CENA de lunes a domingo (7 días completos)' :
        mealType === 'both' ? 'COMIDA y CENA de lunes a domingo (7 días completos)' :
        mealType === 'lunch' ? 'SOLO COMIDAS de lunes a domingo (7 días completos)' :
        'SOLO CENAS de lunes a domingo (7 días completos)';

      const prompt = `Eres un nutricionista y experto en compras de supermercado en España.
Genera un menú semanal completo para los 7 días de la semana (Lunes, Martes, Miércoles, Jueves, Viernes, Sábado y Domingo) con las siguientes condiciones ESTRICTAS:
- Supermercado: ${sup.name} (${sup.brand}). Usa precios reales de venta al público de España en euros.
- Presupuesto semanal máximo total de la cesta: ${budget} €.
- Comensales: ${adults} adultos y ${children} niños.
- Comidas a generar: ${mealDesc}.
- Objetivo nutricional diario por adulto: aproximadamente ${targetCalories} kcal y ${targetProtein} g de proteínas en total al día.
- Preferencias: ${preferences.join(', ') || 'Equilibrada'}.
- Ingredientes prohibidos o alergias: ${excludedFoods || 'Ninguno'}.
- ELECTRODOMÉSTICOS PERMITIDOS (OBLIGATORIO RESPETAR AL 100%): ${appliances.join(', ')}. PROHIBIDO usar cualquier receta que requiera un electrodoméstico que NO esté en esta lista.

Devuelve ÚNICAMENTE un objeto JSON válido con esta estructura exacta (incluye obligatoriamente los 7 días):
{
  "days": [
    {
      "day": "Lunes",
      "breakfast": ${includeBreakfast ? `{
        "title": "Nombre del desayuno",
        "prepTime": "10 min",
        "appliance": "Uno de: ${appliances.join(' / ')}",
        "estimatedCost": 1.80,
        "calories": 420,
        "protein": 24,
        "ingredients": [
          { "name": "Nombre producto del súper (ej. Pan integral de molde)", "quantity": "2 rebanadas", "aisle": "Panadería y Desayuno", "packagePrice": 1.35 }
        ],
        "steps": ["Paso 1", "Paso 2"]
      }` : 'null'},
      "lunch": ${includeLunch ? `{
        "title": "Nombre del plato de comida",
        "prepTime": "25 min",
        "appliance": "Uno de: ${appliances.join(' / ')}",
        "estimatedCost": 3.50,
        "calories": 680,
        "protein": 48,
        "ingredients": [
          { "name": "Nombre producto del súper (ej. Pechuga de pollo fileteada)", "quantity": "300 g", "aisle": "Carnicería y Pescadería", "packagePrice": 4.20 }
        ],
        "steps": ["Paso 1", "Paso 2"]
      }` : 'null'},
      "dinner": ${includeDinner ? `{
        "title": "Nombre del plato de cena",
        "prepTime": "15 min",
        "appliance": "Uno de: ${appliances.join(' / ')}",
        "estimatedCost": 2.80,
        "calories": 520,
        "protein": 38,
        "ingredients": [
          { "name": "Nombre producto del súper", "quantity": "200 g", "aisle": "Lácteos y Huevos", "packagePrice": 2.40 }
        ],
        "steps": ["Paso 1", "Paso 2"]
      }` : 'null'}
    }
  ]
}
Asegúrate de incluir los 7 objetos en "days" (Lunes, Martes, Miércoles, Jueves, Viernes, Sábado, Domingo) con pasos concisos pero completos, y usa exactamente estas categorías en "aisle": "Frutería y Verduras", "Carnicería y Pescadería", "Lácteos y Huevos", "Despensa y Pasta", "Panadería y Desayuno", "Congelados", "Otros y Hogar".`;

      setLoading(true, `Creando Bento semanal en ${sup.name}...`, `Adaptando recetas y calorías para ${adults} adulto(s)...`);

      try {
        const result = await callGeminiJSON(prompt, 8192, false);
        const fallbackDays = buildFallbackMenuData();
        const generatedDays = Array.isArray(result?.days) ? result.days : [];

        const weekNames = ['Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado', 'Domingo'];
        const completeWeek = weekNames.map((dayName, idx) => {
          const found = generatedDays.find(d => d.day && d.day.toLowerCase().startsWith(dayName.slice(0, 3).toLowerCase())) || generatedDays[idx];
          const fb = fallbackDays[idx];
          const bSlot = includeBreakfast ? { ...adaptMealToAppliances(found?.breakfast || fb.breakfast, appliances), consumed: false } : null;
          const lSlot = includeLunch ? { ...adaptMealToAppliances(found?.lunch || fb.lunch, appliances), consumed: false } : null;
          const dSlot = includeDinner ? { ...adaptMealToAppliances(found?.dinner || fb.dinner, appliances), consumed: false } : null;
          return {
            day: dayName,
            breakfast: bSlot,
            lunch: lSlot,
            dinner: dSlot,
            extraIntake: []
          };
        });

        appState.weeklyMenu = completeWeek;
        rebuildShoppingListFromMenu();
        renderWeeklyMenu();
        renderShoppingList();
        saveState();
        switchTab('menu');
        showToast(`¡Menú de 7 días y lista de ${sup.name} generados!`);
      } catch (err) {
        console.error('Error generando menú, aplicando respaldo local:', err);
        loadDemoData(true);
      } finally {
        setLoading(false);
      }
    }

    // =========================================================================
    // 6. ADAPTACIÓN ESTRICTA DE ELECTRODOMÉSTICOS Y DATOS LOCALES DE RESPALDO
    // =========================================================================
    function adaptMealToAppliances(meal, allowedAppliances) {
      if (!meal) return null;
      const allowed = Array.isArray(allowedAppliances) && allowedAppliances.length > 0
        ? allowedAppliances
        : ['Vitro / Inducción'];

      const hasVitro = allowed.includes('Vitro / Inducción');
      const hasAirfryer = allowed.includes('Freidora de aire (Airfryer)');
      const hasMicro = allowed.includes('Microondas');
      const hasOven = allowed.includes('Horno');
      const hasRobot = allowed.includes('Robot de cocina (Thermomix / Monsieur)');
      const hasPressure = allowed.includes('Olla express');

      const currentApp = (meal.appliance || '').toLowerCase();
      const isAlreadyAllowed = allowed.some(a => {
        const key = a.split('(')[0].trim().toLowerCase();
        return currentApp.includes(key) || key.includes(currentApp);
      });

      if (isAlreadyAllowed && meal.appliance) {
        return meal;
      }

      const cloned = JSON.parse(JSON.stringify(meal));
      if (hasAirfryer && !hasVitro) {
        cloned.appliance = 'Freidora de aire (Airfryer)';
        cloned.steps = [
          'Precalienta la freidora de aire a 185°C durante 3 minutos.',
          'Coloca los ingredientes sazonados con un toque de aceite en la cesta y cocina 12-16 minutos removiendo a mitad de tiempo.',
          ...(hasMicro ? ['Si incluye guarnición de arroz o vasito precocido, caliéntalo 1 minuto en el microondas y sirve junto.'] : ['Emplata caliente y acompaña con guarnición fresca.'])
        ];
      } else if (hasMicro && !hasVitro && !hasAirfryer) {
        cloned.appliance = 'Microondas';
        cloned.steps = [
          'Introduce los ingredientes en un recipiente apto para microondas o estuche de vapor con una cucharada de agua y sal.',
          'Cocina a máxima potencia (800W) durante 5-7 minutos, deja reposar 1 minuto tapado y aliña al gusto antes de servir.'
        ];
      } else if (hasOven && !hasVitro) {
        cloned.appliance = 'Horno';
        cloned.steps = [
          'Precalienta el horno a 200°C con calor arriba y abajo.',
          'Dispón todos los ingredientes en una bandeja con papel vegetal y hornea durante 20-25 minutos hasta que estén dorados.'
        ];
      } else if (hasRobot) {
        cloned.appliance = 'Robot de cocina';
        cloned.steps = [
          'Introduce los ingredientes en el vaso del robot de cocina siguiendo el orden de dureza.',
          'Programa 18 minutos a 100°C velocidad cuchara (giro inverso) y sirve recién hecho.'
        ];
      } else if (hasPressure) {
        cloned.appliance = 'Olla express';
        cloned.steps = [
          'Incorpora los ingredientes y el líquido base en la olla rápida y cierra la tapa.',
          'Cocina 8 minutos desde que suba la válvula, deja despresurizar y sirve.'
        ];
      } else {
        cloned.appliance = allowed[0];
      }

      return cloned;
    }

    function loadDemoData(fromFallback = false) {
      appState.weeklyMenu = buildFallbackMenuData();
      rebuildShoppingListFromMenu();
      renderWeeklyMenu();
      renderShoppingList();
      saveState();
      switchTab('menu');
      showToast(
        fromFallback
          ? 'Menú semanal generado con precios reales de tu supermercado'
          : 'Menú semanal de ejemplo cargado con éxito'
      );
    }

    function buildFallbackMenuData() {
      const f = getCurrentSupermarket().priceFactor;
      const p = (val) => Number((val * f).toFixed(2));
      const { mealType, appliances } = appState.config;
      const includeBreakfast = mealType === 'all';
      const includeLunch = mealType === 'all' || mealType === 'both' || mealType === 'lunch';
      const includeDinner = mealType === 'all' || mealType === 'both' || mealType === 'dinner';

      const breakfastsPool = [
        {
          title: 'Tostadas integrales con tomate triturado, AOVE y pavo',
          prepTime: '5 min',
          appliance: 'Microondas',
          estimatedCost: p(1.45),
          calories: 390,
          protein: 24,
          ingredients: [
            { name: 'Pan integral de molde', quantity: '2 rebanadas', aisle: 'Panadería y Desayuno', packagePrice: p(1.35) },
            { name: 'Pechuga de pavo lonchas', quantity: '60 g', aisle: 'Carnicería y Pescadería', packagePrice: p(2.25) },
            { name: 'Tomate natural triturado', quantity: '2 cucharadas', aisle: 'Despensa y Pasta', packagePrice: p(0.95) }
          ],
          steps: ['Tuesta ligeramente el pan y unta el tomate triturado con un hilo de aceite de oliva.', 'Añade las lonchas de pechuga de pavo por encima y acompaña con café o infusión.']
        },
        {
          title: 'Porridge de avena proteico con plátano y canela',
          prepTime: '5 min',
          appliance: 'Microondas',
          estimatedCost: p(1.20),
          calories: 430,
          protein: 22,
          ingredients: [
            { name: 'Copos de avena suaves', quantity: '60 g', aisle: 'Panadería y Desayuno', packagePrice: p(1.10) },
            { name: 'Leche semidesnatada', quantity: '200 ml', aisle: 'Lácteos y Huevos', packagePrice: p(0.95) },
            { name: 'Plátano de Canarias', quantity: '1 unidad', aisle: 'Frutería y Verduras', packagePrice: p(1.85) }
          ],
          steps: ['Mezcla los copos de avena con la leche en un bol y calienta 2 minutos en el microondas.', 'Remueve hasta que espese y corona con el plátano en rodajas y canela.']
        },
        {
          title: 'Yogur griego natural con nueces y frutos rojos',
          prepTime: '3 min',
          appliance: 'Microondas',
          estimatedCost: p(1.65),
          calories: 410,
          protein: 20,
          ingredients: [
            { name: 'Yogur griego natural pack 4', quantity: '2 unidades', aisle: 'Lácteos y Huevos', packagePrice: p(1.80) },
            { name: 'Nueces naturales peladas', quantity: '25 g', aisle: 'Panadería y Desayuno', packagePrice: p(2.40) },
            { name: 'Arándanos frescos tarrina', quantity: '50 g', aisle: 'Frutería y Verduras', packagePrice: p(1.95) }
          ],
          steps: ['Vierte los yogures griegos en un bol amplio.', 'Añade por encima los arándanos lavados y las nueces troceadas.']
        }
      ];

      const rawDays = [
        {
          day: 'Lunes',
          lunch: {
            title: 'Pechuga de pollo con patatas asadas y pimientos',
            prepTime: '20 min',
            appliance: 'Freidora de aire (Airfryer)',
            estimatedCost: p(3.85),
            calories: 650,
            protein: 52,
            ingredients: [
              { name: 'Pechuga de pollo fileteada', quantity: '400 g', aisle: 'Carnicería y Pescadería', packagePrice: p(4.20) },
              { name: 'Patatas malla 3 kg', quantity: '400 g', aisle: 'Frutería y Verduras', packagePrice: p(3.40) },
              { name: 'Pimiento rojo y verde', quantity: '2 unidades', aisle: 'Frutería y Verduras', packagePrice: p(1.85) }
            ],
            steps: ['Corta las patatas en gajos y los pimientos en tiras con un poco de aceite y sal.', 'Cocina 15 minutos a 190°C; añade la pechuga sazonada los últimos 8 minutos.']
          },
          dinner: {
            title: 'Tortilla jugosa de calabacín y cebolla',
            prepTime: '15 min',
            appliance: 'Vitro / Inducción',
            estimatedCost: p(2.15),
            calories: 460,
            protein: 28,
            ingredients: [
              { name: 'Huevos frescos talla L (12 uds)', quantity: '4 huevos', aisle: 'Lácteos y Huevos', packagePrice: p(2.45) },
              { name: 'Calabacín verde', quantity: '1 unidad', aisle: 'Frutería y Verduras', packagePrice: p(1.10) },
              { name: 'Cebolla dulce malla', quantity: '1 unidad', aisle: 'Frutería y Verduras', packagePrice: p(1.50) }
            ],
            steps: ['Pocha el calabacín y la cebolla picados hasta que estén tiernos.', 'Mezcla con los huevos batidos y cuaja en sartén o molde 3 minutos por lado.']
          }
        },
        {
          day: 'Martes',
          lunch: {
            title: 'Lentejas estofadas con zanahoria y arroz',
            prepTime: '25 min',
            appliance: 'Vitro / Inducción',
            estimatedCost: p(2.40),
            calories: 620,
            protein: 34,
            ingredients: [
              { name: 'Lenteja pardina cocida tarro', quantity: '1 tarro (570g)', aisle: 'Despensa y Pasta', packagePrice: p(1.05) },
              { name: 'Zanahorias bolsa 1 kg', quantity: '2 unidades', aisle: 'Frutería y Verduras', packagePrice: p(0.95) },
              { name: 'Arroz redondo 1 kg', quantity: '80 g', aisle: 'Despensa y Pasta', packagePrice: p(1.30) }
            ],
            steps: ['Sofríe cebolla y zanahoria en rodajas.', 'Añade las lentejas aclaradas, el arroz y agua; cuece 15 minutos.']
          },
          dinner: {
            title: 'Filetes de merluza al vapor con brócoli',
            prepTime: '15 min',
            appliance: 'Microondas',
            estimatedCost: p(3.90),
            calories: 410,
            protein: 42,
            ingredients: [
              { name: 'Filetes de merluza sin piel', quantity: '350 g', aisle: 'Congelados', packagePrice: p(4.50) },
              { name: 'Brócoli fresco pella', quantity: '300 g', aisle: 'Frutería y Verduras', packagePrice: p(1.45) }
            ],
            steps: ['Coloca la merluza y los ramilletes de brócoli en un estuche de vapor o bol tapado.', 'Cocina 6 minutos a máxima potencia, añade aceite de oliva virgen y limón.']
          }
        },
        {
          day: 'Miércoles',
          lunch: {
            title: 'Macarrones integrales con atún y tomate natural',
            prepTime: '18 min',
            appliance: 'Vitro / Inducción',
            estimatedCost: p(2.65),
            calories: 670,
            protein: 38,
            ingredients: [
              { name: 'Macarrones integrales 500g', quantity: '200 g', aisle: 'Despensa y Pasta', packagePrice: p(1.15) },
              { name: 'Atún claro al natural pack 3', quantity: '2 latas', aisle: 'Despensa y Pasta', packagePrice: p(2.60) },
              { name: 'Tomate frito estilo casero', quantity: '200 g', aisle: 'Despensa y Pasta', packagePrice: p(1.20) }
            ],
            steps: ['Cuece la pasta siguiendo los minutos del envase.', 'Mezcla con el atún escurrido, el tomate y orégano al gusto.']
          },
          dinner: {
            title: 'Revuelto de champiñones con taquitos de jamón',
            prepTime: '12 min',
            appliance: 'Vitro / Inducción',
            estimatedCost: p(2.70),
            calories: 440,
            protein: 32,
            ingredients: [
              { name: 'Champiñón laminado bandeja', quantity: '250 g', aisle: 'Frutería y Verduras', packagePrice: p(1.65) },
              { name: 'Taquitos de jamón serrano', quantity: '100 g', aisle: 'Carnicería y Pescadería', packagePrice: p(1.95) }
            ],
            steps: ['Saltea los champiñones hasta que suelten el agua y doren.', 'Añade los taquitos de jamón y 3 huevos batidos; remueve suavemente hasta cuajar.']
          }
        },
        {
          day: 'Jueves',
          lunch: {
            title: 'Arroz salteado con verduras y tiras de pollo',
            prepTime: '20 min',
            appliance: 'Vitro / Inducción',
            estimatedCost: p(3.30),
            calories: 640,
            protein: 45,
            ingredients: [
              { name: 'Vasitos de arroz basmati microondas', quantity: '2 vasitos', aisle: 'Despensa y Pasta', packagePrice: p(1.75) },
              { name: 'Calabacín y zanahoria', quantity: '250 g', aisle: 'Frutería y Verduras', packagePrice: p(1.20) }
            ],
            steps: ['Dora las tiras de pollo y las verduras cortadas en dados pequeños.', 'Incorpora el arroz cocido y saltea 2 minutos a fuego vivo.']
          },
          dinner: {
            title: 'Crema suave de calabaza con queso fresco',
            prepTime: '20 min',
            appliance: 'Vitro / Inducción',
            estimatedCost: p(2.10),
            calories: 380,
            protein: 20,
            ingredients: [
              { name: 'Calabaza troceada bandeja', quantity: '500 g', aisle: 'Frutería y Verduras', packagePrice: p(1.75) },
              { name: 'Queso fresco batido 0%', quantity: '150 g', aisle: 'Lácteos y Huevos', packagePrice: p(1.35) }
            ],
            steps: ['Cuece la calabaza con una patata pequeña y agua durante 15 minutos.', 'Tritura hasta obtener una crema fina y sirve con una cucharada de queso fresco.']
          }
        },
        {
          day: 'Viernes',
          lunch: {
            title: 'Salmón asado con espárragos trigueros',
            prepTime: '15 min',
            appliance: 'Freidora de aire (Airfryer)',
            estimatedCost: p(5.40),
            calories: 660,
            protein: 46,
            ingredients: [
              { name: 'Lomos de salmón fresco bandeja', quantity: '2 lomos', aisle: 'Carnicería y Pescadería', packagePrice: p(5.95) },
              { name: 'Espárragos trigueros manojo', quantity: '1 manojo', aisle: 'Frutería y Verduras', packagePrice: p(2.20) }
            ],
            steps: ['Salpimienta los lomos de salmón y coloca los espárragos alrededor.', 'Cocina 11 minutos a 185°C hasta que el salmón quede jugoso por dentro.']
          },
          dinner: {
            title: 'Tostas crujientes de pan integral con aguacate y huevo',
            prepTime: '10 min',
            appliance: 'Microondas',
            estimatedCost: p(2.35),
            calories: 470,
            protein: 24,
            ingredients: [
              { name: 'Pan de hogaza integral rebanado', quantity: '4 rebanadas', aisle: 'Panadería y Desayuno', packagePrice: p(1.55) },
              { name: 'Aguacates malla 2 uds', quantity: '1 unidad', aisle: 'Frutería y Verduras', packagePrice: p(2.30) }
            ],
            steps: ['Unta el aguacate machacado con unas gotas de limón sobre el pan tostado.', 'Corona con huevo cocido o escalfado en microondas (45 segundos en taza con agua).']
          }
        },
        {
          day: 'Sábado',
          lunch: {
            title: 'Garbanzos salteados con espinacas y huevo duro',
            prepTime: '15 min',
            appliance: 'Vitro / Inducción',
            estimatedCost: p(2.25),
            calories: 590,
            protein: 32,
            ingredients: [
              { name: 'Garbanzo cocido tarro', quantity: '1 tarro', aisle: 'Despensa y Pasta', packagePrice: p(1.05) },
              { name: 'Espinacas frescas bolsa', quantity: '200 g', aisle: 'Frutería y Verduras', packagePrice: p(1.25) }
            ],
            steps: ['Saltea ajo laminado con las espinacas frescas durante 2 minutos.', 'Añade los garbanzos escurridos, pimentón dulce y sirve con huevo duro picado.']
          },
          dinner: {
            title: 'Fajitas caseras de pollo, pimiento y queso',
            prepTime: '15 min',
            appliance: 'Freidora de aire (Airfryer)',
            estimatedCost: p(3.15),
            calories: 560,
            protein: 39,
            ingredients: [
              { name: 'Tortillas de trigo pack 8', quantity: '4 tortillas', aisle: 'Panadería y Desayuno', packagePrice: p(1.40) },
              { name: 'Queso rallado mozzarella', quantity: '60 g', aisle: 'Lácteos y Huevos', packagePrice: p(1.55) }
            ],
            steps: ['Saltea tiras de pollo con pimiento y cebolla.', 'Rellena las tortillas con queso y dora 3 minutos.']
          }
        },
        {
          day: 'Domingo',
          lunch: {
            title: 'Contramuslos de pollo con patatas panadera',
            prepTime: '30 min',
            appliance: 'Horno',
            estimatedCost: p(3.95),
            calories: 690,
            protein: 48,
            ingredients: [
              { name: 'Contramuslos de pollo bandeja', quantity: '500 g', aisle: 'Carnicería y Pescadería', packagePrice: p(3.60) },
              { name: 'Limones malla', quantity: '1 limón', aisle: 'Frutería y Verduras', packagePrice: p(1.40) }
            ],
            steps: ['Dispón las patatas en rodajas finas y los contramuslos encima con zumo de limón y hierbas.', 'Cocina 25-30 minutos a 200°C hasta que la piel quede dorada.']
          },
          dinner: {
            title: 'Ensalada templada de queso de cabra, nueces y manzana',
            prepTime: '10 min',
            appliance: 'Microondas',
            estimatedCost: p(2.85),
            calories: 430,
            protein: 21,
            ingredients: [
              { name: 'Brotes tiernos ensalada bolsa', quantity: '1 bolsa', aisle: 'Frutería y Verduras', packagePrice: p(1.15) },
              { name: 'Rulo de queso de cabra', quantity: '80 g', aisle: 'Lácteos y Huevos', packagePrice: p(2.10) },
              { name: 'Manzana Fuji', quantity: '1 unidad', aisle: 'Frutería y Verduras', packagePrice: p(1.60) }
            ],
            steps: ['Monta una base de brotes tiernos con manzana en láminas.', 'Añade el queso de cabra templado 20 segundos y aliña con vinagreta suave.']
          }
        }
      ];

      return rawDays.map((d, idxDay) => {
        const bMeal = includeBreakfast ? { ...adaptMealToAppliances(breakfastsPool[idxDay % breakfastsPool.length], appliances), consumed: false } : null;
        const lMeal = includeLunch ? { ...adaptMealToAppliances(d.lunch, appliances), consumed: false } : null;
        const dMeal = includeDinner ? { ...adaptMealToAppliances(d.dinner, appliances), consumed: false } : null;
        return {
          day: d.day,
          breakfast: bMeal,
          lunch: lMeal,
          dinner: dMeal,
          extraIntake: []
        };
      });
    }

    // =========================================================================
    // 7. RENDERIZADO DEL MENÚ SEMANAL, TRACKER NUTRICIONAL, RECETAS Y CAMBIO
    // =========================================================================
    function filterMenuDay(day) {
      appState.selectedDayFilter = day;
      renderWeeklyMenu();
    }

    function renderWeeklyMenu() {
      const emptyState = document.getElementById('menu-empty-state');
      const content = document.getElementById('menu-content');
      const badge = document.getElementById('menu-count-badge');

      if (!appState.weeklyMenu || appState.weeklyMenu.length === 0) {
        if (emptyState) emptyState.classList.remove('hidden');
        if (content) content.classList.add('hidden');
        if (badge) badge.classList.add('hidden');
        return;
      }

      if (emptyState) emptyState.classList.add('hidden');
      if (content) content.classList.remove('hidden');
      if (badge) {
        badge.classList.remove('hidden');
        badge.textContent = `${appState.weeklyMenu.length} días`;
      }

      const { targetCalories, targetProtein } = appState.config;
      const subtitleEl = document.getElementById('menu-summary-subtitle');
      if (subtitleEl) {
        subtitleEl.textContent = `Meta diaria: ${targetCalories} kcal · ${targetProtein}g proteínas · Marca comidas consumidas o añade productos extra.`;
      }

      const filterBar = document.getElementById('day-filter-bar');
      const days = ['all', ...appState.weeklyMenu.map(d => d.day)];
      if (filterBar) {
        filterBar.innerHTML = days.map(d => {
          const active = appState.selectedDayFilter === d;
          return `
            <button type="button" onclick="filterMenuDay('${d}')"
              class="px-3.5 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap border transition cursor-pointer ${
                active
                  ? 'bg-sage-800 text-white border-sage-800'
                  : 'bg-white text-gray-600 border-sage-200 hover:bg-sage-50'
              }">
              ${d === 'all' ? 'Toda la semana' : d}
            </button>
          `;
        }).join('');
      }

      const grid = document.getElementById('menu-days-grid');
      if (!grid) return;

      const filtered = appState.selectedDayFilter === 'all'
        ? appState.weeklyMenu
        : appState.weeklyMenu.filter(d => d.day === appState.selectedDayFilter);

      grid.innerHTML = filtered.map((dayObj) => {
        const realIdx = appState.weeklyMenu.findIndex(d => d.day === dayObj.day);
        const dayCost = (dayObj.breakfast?.estimatedCost || 0) + (dayObj.lunch?.estimatedCost || 0) + (dayObj.dinner?.estimatedCost || 0);

        const extras = Array.isArray(dayObj.extraIntake) ? dayObj.extraIntake : [];
        const extrasKcal = extras.reduce((sum, item) => sum + (Number(item.calories) || 0), 0);
        const extrasProt = extras.reduce((sum, item) => sum + (Number(item.protein) || 0), 0);

        const plannedKcal = (dayObj.breakfast?.calories || 0) + (dayObj.lunch?.calories || 0) + (dayObj.dinner?.calories || 0);
        const plannedProt = (dayObj.breakfast?.protein || 0) + (dayObj.lunch?.protein || 0) + (dayObj.dinner?.protein || 0);

        const consumedKcal =
          (dayObj.breakfast?.consumed ? (dayObj.breakfast.calories || 0) : 0) +
          (dayObj.lunch?.consumed ? (dayObj.lunch.calories || 0) : 0) +
          (dayObj.dinner?.consumed ? (dayObj.dinner.calories || 0) : 0) +
          extrasKcal;

        const consumedProt =
          (dayObj.breakfast?.consumed ? (dayObj.breakfast.protein || 0) : 0) +
          (dayObj.lunch?.consumed ? (dayObj.lunch.protein || 0) : 0) +
          (dayObj.dinner?.consumed ? (dayObj.dinner.protein || 0) : 0) +
          extrasProt;

        const goalKcal = targetCalories || 2000;
        const goalProt = targetProtein || 120;
        const kcalPct = Math.min(100, Math.round((consumedKcal / Math.max(1, goalKcal)) * 100));
        const protPct = Math.min(100, Math.round((consumedProt / Math.max(1, goalProt)) * 100));

        return `
          <div class="bg-white/95 rounded-3xl border border-sage-200/80 shadow-xs overflow-hidden flex flex-col">
            <div class="px-5 py-3.5 bg-sage-50/90 border-b border-sage-100 space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <span class="font-extrabold text-base text-sage-900">${dayObj.day}</span>
                  <span class="text-[11px] text-gray-500 font-medium">(Plan: ${plannedKcal} kcal · ${plannedProt}g)</span>
                </div>
                <span class="text-xs font-semibold text-sage-700 bg-white px-2.5 py-1 rounded-full border border-sage-200/70 shrink-0">
                  ~${formatEuro(dayCost)}
                </span>
              </div>

              <!-- Resumen Tracker Diario Consumido vs Objetivo -->
              <div class="bg-white rounded-2xl p-3 border border-sage-200/70 space-y-2">
                <div class="grid grid-cols-2 gap-3 text-xs">
                  <div>
                    <div class="flex justify-between items-center mb-1">
                      <span class="font-semibold text-gray-600">🔥 Consumido</span>
                      <span class="font-extrabold ${consumedKcal > goalKcal ? 'text-amber-600' : 'text-sage-900'}">${consumedKcal} / ${goalKcal} kcal</span>
                    </div>
                    <div class="w-full h-2 bg-gray-100 rounded-full overflow-hidden">
                      <div class="h-full ${consumedKcal > goalKcal ? 'bg-amber-500' : 'bg-orange-500'} rounded-full transition-all duration-300" style="width: ${kcalPct}%"></div>
                    </div>
                  </div>
                  <div>
                    <div class="flex justify-between items-center mb-1">
                      <span class="font-semibold text-gray-600">💪 Proteína</span>
                      <span class="font-extrabold text-emerald-700">${consumedProt} / ${goalProt} g</span>
                    </div>
                    <div class="w-full h-2 bg-gray-100 rounded-full overflow-hidden">
                      <div class="h-full bg-emerald-500 rounded-full transition-all duration-300" style="width: ${protPct}%"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="p-4 sm:p-5 space-y-3.5 flex-1 flex flex-col justify-between">
              <div class="space-y-3.5">
                ${dayObj.breakfast ? renderMealSlotCard(realIdx, 'breakfast', 'Desayuno', dayObj.breakfast) : ''}
                ${dayObj.lunch ? renderMealSlotCard(realIdx, 'lunch', 'Comida', dayObj.lunch) : ''}
                ${dayObj.dinner ? renderMealSlotCard(realIdx, 'dinner', 'Cena', dayObj.dinner) : ''}
              </div>

              <!-- Buscador y registro de productos/comidas extra consumidas -->
              <div class="pt-3 border-t border-sage-200/70 space-y-2.5">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold text-sage-900">➕ Añadir producto o comida extra consumida</span>
                  <span class="text-[10px] font-semibold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-full">Búsqueda auto kcal/prot</span>
                </div>
                <form onsubmit="addDailyFoodTrackerItem(event, ${realIdx})" class="flex gap-1.5">
                  <input type="text" id="tracker-input-${realIdx}" required
                    placeholder="Ej: 1 plátano, 200g yogur griego, bocadillo jamón..."
                    class="flex-1 min-w-0 px-3 py-2 rounded-xl border border-sage-200 text-xs focus:outline-none focus:border-emerald-500 bg-sage-50/50" />
                  <button type="submit" id="tracker-btn-${realIdx}"
                    class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs shrink-0 transition cursor-pointer">
                    🔍 Buscar y sumar
                  </button>
                </form>

                ${extras.length > 0 ? `
                  <div class="space-y-1.5 pt-1">
                    ${extras.map((ex, exIdx) => `
                      <div class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-emerald-50/70 border border-emerald-200/70 text-xs">
                        <div class="min-w-0 flex-1">
                          <div class="font-semibold text-sage-900 truncate">${ex.name}</div>
                          <div class="text-[11px] text-gray-500">${ex.serving || '1 ración'} · <strong class="text-orange-700">${ex.calories} kcal</strong> · <strong class="text-emerald-700">${ex.protein}g prot.</strong></div>
                        </div>
                        <button type="button" onclick="removeDailyFoodTrackerItem(${realIdx}, ${exIdx})" title="Eliminar registro"
                          class="p-1 text-gray-400 hover:text-red-600 transition cursor-pointer">
                          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                        </button>
                      </div>
                    `).join('')}
                  </div>
                ` : ''}
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderMealSlotCard(dayIndex, slot, label, meal) {
      const badgeColors = {
        breakfast: 'bg-sky-50 text-sky-800 border-sky-200',
        lunch: 'bg-amber-50 text-amber-800 border-amber-200',
        dinner: 'bg-indigo-50 text-indigo-800 border-indigo-200'
      };
      const badgeColor = badgeColors[slot] || 'bg-sage-50 text-sage-800 border-sage-200';
      const isConsumed = Boolean(meal.consumed);

      return `
        <div class="p-4 rounded-2xl border transition group ${isConsumed ? 'border-emerald-400 bg-emerald-50/40' : 'border-sage-100 hover:border-emerald-300 bg-cream/60 hover:bg-white'}">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <div class="flex items-center gap-2">
              <span class="text-xs font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-lg border ${badgeColor}">${label}</span>
              <button type="button" onclick="toggleMealConsumed(${dayIndex}, '${slot}')"
                class="px-3 py-1 rounded-full text-xs font-bold border transition cursor-pointer flex items-center gap-1 ${
                  isConsumed
                    ? 'bg-emerald-600 text-white border-emerald-600 shadow-2xs'
                    : 'bg-white text-gray-700 border-gray-300 hover:border-emerald-500 hover:text-emerald-700'
                }">
                ${isConsumed ? '✓ Consumido' : '○ Consumido'}
              </button>
            </div>
            <div class="flex items-center gap-1.5 text-xs text-gray-500">
              <span>⏱ ${meal.prepTime || '20 min'}</span>
              <span>·</span>
              <span class="font-bold text-emerald-700">${formatEuro(meal.estimatedCost)}</span>
            </div>
          </div>

          <h4 onclick="openRecipeModal(${dayIndex}, '${slot}')" class="font-bold text-base sm:text-lg text-sage-900 group-hover:text-emerald-700 cursor-pointer leading-snug mb-2 transition">
            ${meal.title}
          </h4>

          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span class="px-2.5 py-1 rounded-lg bg-orange-50 text-orange-800 font-bold">🔥 ${meal.calories || 450} kcal</span>
            <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-800 font-bold">💪 ${meal.protein || 25} g prot.</span>
            <span class="text-gray-500 truncate">🍳 ${meal.appliance || 'Cocina'}</span>
          </div>

          <div class="flex items-center justify-between gap-2 pt-2.5 border-t border-sage-100/80">
            <span class="text-xs text-gray-500 truncate max-w-[40%]">${(meal.ingredients || []).length} ingred.</span>
            <div class="flex items-center gap-2 shrink-0">
              <button type="button" onclick="openRecipeModal(${dayIndex}, '${slot}')" class="px-3.5 py-2 rounded-xl bg-sage-100 hover:bg-sage-200 text-sage-900 font-bold text-xs sm:text-sm transition cursor-pointer">
                Ver receta
              </button>
              <button type="button" onclick="openSwapMealModal(${dayIndex}, '${slot}')" class="px-3.5 py-2 rounded-xl bg-white hover:bg-amber-50 text-amber-800 border border-amber-200 font-bold text-xs sm:text-sm transition flex items-center gap-1 cursor-pointer">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4"/></svg>
                Cambiar
              </button>
            </div>
          </div>
        </div>
      `;
    }

    function toggleMealConsumed(dayIndex, slot) {
      const dayObj = appState.weeklyMenu[dayIndex];
      if (!dayObj || !dayObj[slot]) return;
      dayObj[slot].consumed = !dayObj[slot].consumed;
      renderWeeklyMenu();
      saveState();
      if (dayObj[slot].consumed) {
        showToast(`Sumadas ${dayObj[slot].calories || 450} kcal y ${dayObj[slot].protein || 25}g de proteína al ${dayObj.day}`);
      }
    }

    function estimateLocalNutrition(query) {
      const q = query.toLowerCase();
      let calories = 220;
      let protein = 10;
      let serving = '1 ración estándar';

      if (/plátano|banana/.test(q)) { calories = 105; protein = 1; serving = '1 unidad mediana'; }
      else if (/manzana|pera|naranja/.test(q)) { calories = 80; protein = 1; serving = '1 pieza'; }
      else if (/yogur.*prot|proteico/.test(q)) { calories = 110; protein = 15; serving = '1 envase (125g)'; }
      else if (/yogur/.test(q)) { calories = 95; protein = 5; serving = '1 envase (125g)'; }
      else if (/huevo/.test(q)) { calories = 155; protein = 13; serving = '2 huevos medianos'; }
      else if (/pollo|pechuga/.test(q)) { calories = 240; protein = 44; serving = '200g cocinados'; }
      else if (/atún/.test(q)) { calories = 110; protein = 24; serving = '1 lata escurrida'; }
      else if (/tostada|pan/.test(q)) { calories = 180; protein = 6; serving = '2 rebanadas'; }
      else if (/café con leche/.test(q)) { calories = 75; protein = 4; serving = '1 taza (200ml)'; }
      else if (/bocadillo/.test(q)) { calories = 430; protein = 22; serving = '1 bocadillo mediano'; }
      else if (/hamburguesa/.test(q)) { calories = 550; protein = 30; serving = '1 unidad'; }
      else if (/pizza/.test(q)) { calories = 620; protein = 26; serving = '2-3 porciones'; }
      else if (/chocolate|galleta|bollo|croissant/.test(q)) { calories = 280; protein = 4; serving = '1 ración'; }
      else if (/batido.*prot|whey/.test(q)) { calories = 130; protein = 24; serving = '1 cazo (30g)'; }

      const numMatch = q.match(/(\d+)\s*(g|gr|gramos|ml)/);
      if (numMatch) {
        const qty = Number(numMatch[1]);
        if (qty > 0 && qty <= 1000) {
          serving = `${qty}${numMatch[2]}`;
        }
      }

      return { name: query.charAt(0).toUpperCase() + query.slice(1), serving, calories, protein };
    }

    async function addDailyFoodTrackerItem(e, dayIndex) {
      e.preventDefault();
      const input = document.getElementById(`tracker-input-${dayIndex}`);
      const btn = document.getElementById(`tracker-btn-${dayIndex}`);
      if (!input || !btn) return;

      const query = input.value.trim();
      if (!query) return;

      const superName = getCurrentSupermarket().name;
      const originalBtnText = btn.innerHTML;
      btn.disabled = true;
      btn.innerHTML = 'Buscando...';

      const prompt = `Busca en Google la información nutricional real (calorías en kcal y proteínas en gramos) para el siguiente producto o comida consumida en España (teniendo en cuenta ${superName} si aplica): "${query}".
Devuelve ÚNICAMENTE un objeto JSON válido con este formato exacto:
{
  "name": "Nombre limpio y descriptivo del alimento o comida",
  "serving": "Cantidad o ración calculada (ej. 1 unidad, 150g, 1 plato)",
  "calories": 250,
  "protein": 18
}`;

      let itemData = null;
      try {
        const res = await callGeminiJSON(prompt, 1024, true);
        if (res && typeof res.calories === 'number') {
          itemData = {
            name: res.name || query,
            serving: res.serving || '1 ración',
            calories: Math.max(0, Math.round(res.calories)),
            protein: Math.max(0, Math.round(Number(res.protein) || 0))
          };
        }
      } catch (err) {
        try {
          const fallbackRes = await callGeminiJSON(prompt, 1024, false);
          if (fallbackRes && typeof fallbackRes.calories === 'number') {
            itemData = {
              name: fallbackRes.name || query,
              serving: fallbackRes.serving || '1 ración',
              calories: Math.max(0, Math.round(fallbackRes.calories)),
              protein: Math.max(0, Math.round(Number(fallbackRes.protein) || 0))
            };
          }
        } catch (err2) {
          itemData = estimateLocalNutrition(query);
        }
      }

      if (!itemData) {
        itemData = estimateLocalNutrition(query);
      }

      if (!Array.isArray(appState.weeklyMenu[dayIndex].extraIntake)) {
        appState.weeklyMenu[dayIndex].extraIntake = [];
      }
      appState.weeklyMenu[dayIndex].extraIntake.push(itemData);

      input.value = '';
      btn.disabled = false;
      btn.innerHTML = originalBtnText;

      renderWeeklyMenu();
      saveState();
      showToast(`Añadido: ${itemData.name} (+${itemData.calories} kcal, +${itemData.protein}g prot.)`);
    }

    function removeDailyFoodTrackerItem(dayIndex, extraIdx) {
      const dayObj = appState.weeklyMenu[dayIndex];
      if (!dayObj || !Array.isArray(dayObj.extraIntake)) return;
      dayObj.extraIntake.splice(extraIdx, 1);
      renderWeeklyMenu();
      saveState();
      showToast('Registro eliminado del contador diario', 'info');
    }

    function openRecipeModal(dayIndex, slot) {
      const dayObj = appState.weeklyMenu[dayIndex];
      if (!dayObj || !dayObj[slot]) return;
      const meal = dayObj[slot];
      const slotName = slot === 'breakfast' ? 'Desayuno' : slot === 'lunch' ? 'Comida' : 'Cena';

      const badgeEl = document.getElementById('recipe-modal-badge');
      const titleEl = document.getElementById('recipe-modal-title');
      const timeEl = document.getElementById('recipe-modal-time');
      const appEl = document.getElementById('recipe-modal-appliance');
      const costEl = document.getElementById('recipe-modal-cost');
      const nutEl = document.getElementById('recipe-modal-nutrition');
      const ingEl = document.getElementById('recipe-modal-ingredients');
      const stepsEl = document.getElementById('recipe-modal-steps');
      const modal = document.getElementById('recipe-modal');

      if (badgeEl) badgeEl.textContent = `${dayObj.day} · ${slotName}`;
      if (titleEl) titleEl.textContent = meal.title || 'Receta';
      if (timeEl) timeEl.textContent = `⏱ ${meal.prepTime || '20 min'}`;
      if (appEl) appEl.textContent = `🍳 ${meal.appliance || 'Cocina'}`;
      if (costEl) costEl.textContent = `💶 ~${formatEuro(meal.estimatedCost)}`;
      if (nutEl) nutEl.textContent = `🔥 ${meal.calories || 450} kcal · 💪 ${meal.protein || 25} g prot.`;

      if (ingEl) {
        const ingredients = Array.isArray(meal.ingredients) ? meal.ingredients : [];
        ingEl.innerHTML = ingredients.length > 0
          ? ingredients.map(ing => `
              <li class="flex items-center justify-between py-1.5 px-3 rounded-xl bg-sage-50/70">
                <span class="font-medium text-gray-800">${ing.name}</span>
                <span class="text-xs font-bold text-sage-700">${ing.quantity || ''}</span>
              </li>
            `).join('')
          : '<li class="text-xs text-gray-400">Ingredientes incluidos en la lista general.</li>';
      }

      if (stepsEl) {
        const steps = Array.isArray(meal.steps) ? meal.steps : [];
        stepsEl.innerHTML = steps.length > 0
          ? steps.map(step => `<li class="leading-relaxed pl-1">${step}</li>`).join('')
          : '<li class="leading-relaxed pl-1">Prepara los ingredientes limpios y cocina a punto con tu electrodoméstico seleccionado.</li>';
      }

      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }
    }

    function closeModal(modalId) {
      const modal = document.getElementById(modalId);
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeModal('recipe-modal');
        closeModal('swap-modal');
      }
    });

    async function openSwapMealModal(dayIndex, slot) {
      const dayObj = appState.weeklyMenu[dayIndex];
      if (!dayObj || !dayObj[slot]) return;
      currentSwapContext = { dayIndex, slot };
      const currentMeal = dayObj[slot];
      const sup = getCurrentSupermarket();
      const { preferences, excludedFoods, appliances, adults, children } = appState.config;
      const slotName = slot === 'breakfast' ? 'Desayuno' : slot === 'lunch' ? 'Comida' : 'Cena';

      const subEl = document.getElementById('swap-modal-subtitle');
      const container = document.getElementById('swap-options-container');
      const modal = document.getElementById('swap-modal');

      if (subEl) subEl.textContent = `Alternativas para ${dayObj.day} (${slotName})`;
      if (container) {
        container.innerHTML = `
          <div class="py-8 text-center space-y-3">
            <div class="w-9 h-9 border-3 border-emerald-200 border-t-emerald-600 rounded-full animate-spin mx-auto"></div>
            <p class="text-xs text-gray-500 font-medium">Buscando 3 alternativas compatibles con ${appliances.join(', ')}...</p>
          </div>
        `;
      }
      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }

      const prompt = `Propón 3 platos alternativos distintos a "${currentMeal.title}" para el ${slotName} del ${dayObj.day}.
Condiciones ESTRICTAS:
- Supermercado: ${sup.name} (${sup.brand}), presupuesto similar (~${currentMeal.estimatedCost} €), calorías similares (~${currentMeal.calories || 450} kcal) y proteínas (~${currentMeal.protein || 25}g).
- Comensales: ${adults} adultos, ${children} niños.
- Preferencias: ${preferences.join(', ')}. Evitar: ${excludedFoods || 'Ninguno'}.
- ELECTRODOMÉSTICOS PERMITIDOS (OBLIGATORIO): ${appliances.join(', ')}. NO uses ningún otro aparato.

Devuelve ÚNICAMENTE un JSON válido:
{
  "alternatives": [
    {
      "title": "Nombre del plato",
      "prepTime": "20 min",
      "appliance": "Uno de: ${appliances.join(' / ')}",
      "estimatedCost": 3.20,
      "calories": 480,
      "protein": 32,
      "ingredients": [
        { "name": "Producto del súper", "quantity": "250 g", "aisle": "Frutería y Verduras", "packagePrice": 1.60 }
      ],
      "steps": ["Paso 1", "Paso 2"]
    }
  ]
}`;

      try {
        const data = await callGeminiJSON(prompt, 4096, false);
        currentSwapAlternatives = (data.alternatives || []).map(a => adaptMealToAppliances(a, appliances));
      } catch (e) {
        const f = sup.priceFactor;
        currentSwapAlternatives = [
          {
            title: slot === 'breakfast' ? 'Tostadas de queso fresco, aguacate y semillas' : 'Filetes de pavo con calabacín asado',
            prepTime: '15 min',
            appliance: appliances[0],
            estimatedCost: Number((2.90 * f).toFixed(2)),
            calories: 440,
            protein: 34,
            ingredients: [
              { name: 'Pechuga de pavo fileteada', quantity: '350 g', aisle: 'Carnicería y Pescadería', packagePrice: Number((3.40 * f).toFixed(2)) },
              { name: 'Calabacín fresco', quantity: '1 unidad', aisle: 'Frutería y Verduras', packagePrice: Number((1.10 * f).toFixed(2)) }
            ],
            steps: ['Sazona los ingredientes con especias al gusto y un toque de aceite.', `Cocina usando exclusivamente ${appliances[0]} hasta que esté en su punto.`]
          },
          {
            title: slot === 'breakfast' ? 'Bol de kéfir con avena, plátano y crema de cacahuete' : 'Ensalada completa de garbanzos, atún y huevo',
            prepTime: '10 min',
            appliance: appliances[0],
            estimatedCost: Number((2.45 * f).toFixed(2)),
            calories: 510,
            protein: 31,
            ingredients: [
              { name: 'Garbanzos cocidos tarro', quantity: '1 tarro', aisle: 'Despensa y Pasta', packagePrice: Number((1.05 * f).toFixed(2)) },
              { name: 'Atún claro en aceite de oliva', quantity: '2 latas', aisle: 'Despensa y Pasta', packagePrice: Number((2.75 * f).toFixed(2)) }
            ],
            steps: ['Escurre los garbanzos y mézclalos con el atún y tomate troceado.', 'Aliña con aceite de oliva virgen extra y vinagre suave.']
          },
          {
            title: slot === 'breakfast' ? 'Revuelto de 2 huevos con pan integral y fruta' : 'Revuelto de espárragos trigueros y gambas',
            prepTime: '12 min',
            appliance: appliances[0],
            estimatedCost: Number((3.40 * f).toFixed(2)),
            calories: 420,
            protein: 35,
            ingredients: [
              { name: 'Gambas peladas congeladas', quantity: '200 g', aisle: 'Congelados', packagePrice: Number((3.50 * f).toFixed(2)) },
              { name: 'Huevos frescos talla L', quantity: '4 huevos', aisle: 'Lácteos y Huevos', packagePrice: Number((2.45 * f).toFixed(2)) }
            ],
            steps: ['Cocina las gambas junto a los espárragos troceados.', `Incorpora los huevos batidos y cuaja usando ${appliances[0]}.`]
          }
        ].map(a => adaptMealToAppliances(a, appliances));
      }

      if (!container) return;
      container.innerHTML = currentSwapAlternatives.map((alt, idx) => `
        <div class="p-4 rounded-2xl border border-sage-200 hover:border-emerald-500 bg-cream/60 hover:bg-white transition flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="space-y-1">
            <h4 class="font-bold text-sm sm:text-base text-sage-900">${alt.title}</h4>
            <div class="flex flex-wrap items-center gap-2 text-xs text-gray-500">
              <span>⏱ ${alt.prepTime}</span>
              <span>·</span>
              <span>🔥 ${alt.calories || 450} kcal · 💪 ${alt.protein || 25}g</span>
              <span>·</span>
              <span class="font-bold text-emerald-700">${formatEuro(alt.estimatedCost)}</span>
            </div>
          </div>
          <button type="button" onclick="applyMealSwap(${idx})" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs shrink-0 transition cursor-pointer">
            Elegir plato
          </button>
        </div>
      `).join('');
    }

    function applyMealSwap(altIndex) {
      if (!currentSwapContext || !currentSwapAlternatives[altIndex]) return;
      const { dayIndex, slot } = currentSwapContext;
      appState.weeklyMenu[dayIndex][slot] = { ...currentSwapAlternatives[altIndex], consumed: false };
      rebuildShoppingListFromMenu();
      renderWeeklyMenu();
      saveState();
      closeModal('swap-modal');
      showToast('Plato sustituido y lista de la compra actualizada');
    }

    // =========================================================================
    // 8. CONSTRUCCIÓN Y RENDERIZADO DE LA LISTA DE LA COMPRA POR PASILLOS
    // =========================================================================
    function rebuildShoppingListFromMenu() {
      const grouped = new Map();

      appState.weeklyMenu.forEach(dayObj => {
        ['breakfast', 'lunch', 'dinner'].forEach(slot => {
          const meal = dayObj[slot];
          if (!meal || !Array.isArray(meal.ingredients)) return;
          meal.ingredients.forEach(ing => {
            const key = ing.name.trim().toLowerCase();
            if (grouped.has(key)) {
              const existing = grouped.get(key);
              existing.uses += 1;
              existing.quantities.push(ing.quantity);
            } else {
              grouped.set(key, {
                id: 'item_' + Math.random().toString(36).slice(2, 9),
                name: ing.name.trim(),
                aisle: AISLE_ICONS[ing.aisle] ? ing.aisle : 'Despensa y Pasta',
                price: Number(ing.packagePrice || 1.95),
                uses: 1,
                quantities: [ing.quantity],
                checked: false,
                isExtra: false
              });
            }
          });
        });
      });

      const menuItems = Array.from(grouped.values()).map(item => ({
        ...item,
        quantitySummary: item.uses > 1
          ? `${item.uses} recetas (${item.quantities.slice(0, 2).join(' + ')}${item.uses > 2 ? '...' : ''})`
          : item.quantities[0]
      }));

      appState.shoppingList = [...menuItems, ...(appState.extraItems || [])];
    }

    function getCleanSearchQuery(itemName) {
      return itemName
        .replace(/\(.*?\)/g, '')
        .replace(/\b(malla|bandeja|tarro|bolsa|pack|talla\s*[smlxl]|uds|unidades|manojo|tarrina|vasitos)\b/gi, '')
        .replace(/\s+/g, ' ')
        .trim();
    }

    function getProductSearchUrl(itemName) {
      const sup = getCurrentSupermarket();
      const cleanQuery = getCleanSearchQuery(itemName) || itemName;
      return `${sup.searchUrl}${encodeURIComponent(cleanQuery)}`;
    }

    function openProductInSupermarket(event, url, productName) {
      if (event) event.stopPropagation();
      const win = window.open(url, '_blank', 'noopener,noreferrer');
      if (!win || win.closed || typeof win.closed === 'undefined') {
        const ta = document.createElement('textarea');
        ta.value = url;
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand('copy'); } catch (e) {}
        document.body.removeChild(ta);
        showToast(`Enlace de "${productName}" copiado (el visor bloqueó la pestaña externa)`, 'info');
      }
    }

    function getProductVisualBadge(name, aisle) {
      const n = name.toLowerCase();
      let emoji = AISLE_ICONS[aisle] || '🛒';
      let bg = 'bg-sage-100 text-sage-800 border-sage-200';

      if (/pollo|pavo|pechuga|contramuslo/.test(n)) { emoji = '🍗'; bg = 'bg-amber-50 text-amber-800 border-amber-200'; }
      else if (/ternera|cerdo|lomo|jamón|carne/.test(n)) { emoji = '🥩'; bg = 'bg-rose-50 text-rose-800 border-rose-200'; }
      else if (/salmón|merluza|atún|gamba|pescado|bacalao/.test(n)) { emoji = '🐟'; bg = 'bg-sky-50 text-sky-800 border-sky-200'; }
      else if (/huevo/.test(n)) { emoji = '🥚'; bg = 'bg-amber-50 text-amber-800 border-amber-200'; }
      else if (/leche|yogur|queso|kéfir/.test(n)) { emoji = '🧀'; bg = 'bg-yellow-50 text-yellow-800 border-yellow-200'; }
      else if (/patata/.test(n)) { emoji = '🥔'; bg = 'bg-amber-50 text-amber-900 border-amber-200'; }
      else if (/tomate/.test(n)) { emoji = '🍅'; bg = 'bg-red-50 text-red-700 border-red-200'; }
      else if (/zanahoria|calabaza/.test(n)) { emoji = '🥕'; bg = 'bg-orange-50 text-orange-700 border-orange-200'; }
      else if (/brócoli|espinaca|ensalada|brotes|espárrago|calabacín|pimiento/.test(n)) { emoji = '🥦'; bg = 'bg-emerald-50 text-emerald-700 border-emerald-200'; }
      else if (/aguacate/.test(n)) { emoji = '🥑'; bg = 'bg-lime-50 text-lime-800 border-lime-200'; }
      else if (/plátano|manzana|limón|arándano|fruta/.test(n)) { emoji = '🍎'; bg = 'bg-rose-50 text-rose-700 border-rose-200'; }
      else if (/arroz|macarrón|espagueti|pasta/.test(n)) { emoji = '🍝'; bg = 'bg-amber-50 text-amber-800 border-amber-200'; }
      else if (/lenteja|garbanzo|alubia/.test(n)) { emoji = '🫘'; bg = 'bg-stone-100 text-stone-800 border-stone-200'; }
      else if (/pan|tostada|tortilla|avena|nuez|nueces/.test(n)) { emoji = '🥖'; bg = 'bg-orange-50 text-orange-800 border-orange-200'; }

      return `<div class="w-10 h-10 rounded-xl border ${bg} flex items-center justify-center text-lg shrink-0 shadow-2xs select-none">${emoji}</div>`;
    }

    function renderShoppingList() {
      const container = document.getElementById('shopping-aisles-container');
      const countBadge = document.getElementById('shopping-count-badge');
      const items = appState.shoppingList || [];

      if (countBadge) countBadge.textContent = items.length;

      const totalPrice = items.reduce((acc, it) => acc + Number(it.price || 0), 0);
      const checkedItems = items.filter(it => it.checked);
      const checkedPrice = checkedItems.reduce((acc, it) => acc + Number(it.price || 0), 0);
      const budget = Number(appState.config.budget || 65);

      const totalEl = document.getElementById('shopping-total-price');
      const checkedPriceEl = document.getElementById('shopping-checked-price');
      const checkedCountEl = document.getElementById('shopping-checked-count');
      const totalCountEl = document.getElementById('shopping-total-count');
      const diffEl = document.getElementById('shopping-budget-diff');
      const barEl = document.getElementById('budget-progress-bar');

      if (totalEl) totalEl.textContent = formatEuro(totalPrice);
      if (checkedPriceEl) checkedPriceEl.textContent = formatEuro(checkedPrice);
      if (checkedCountEl) checkedCountEl.textContent = checkedItems.length;
      if (totalCountEl) totalCountEl.textContent = items.length;

      const pct = Math.min(100, Math.round((totalPrice / Math.max(1, budget)) * 100));
      if (barEl) {
        barEl.style.width = `${pct}%`;
        barEl.className = `h-full transition-all duration-300 rounded-full ${
          totalPrice > budget ? 'bg-red-500' : totalPrice > budget * 0.9 ? 'bg-amber-500' : 'bg-emerald-500'
        }`;
      }

      if (diffEl) {
        if (totalPrice <= budget) {
          const margin = budget - totalPrice;
          diffEl.textContent = `Ahorras ${formatEuro(margin)} respecto a tu tope`;
          diffEl.className = 'text-xs font-semibold ml-0 sm:ml-2 mt-1 sm:mt-0 inline-block px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700';
        } else {
          const over = totalPrice - budget;
          diffEl.textContent = `Supera en ${formatEuro(over)} tu presupuesto`;
          diffEl.className = 'text-xs font-semibold ml-0 sm:ml-2 mt-1 sm:mt-0 inline-block px-2.5 py-0.5 rounded-full bg-red-50 text-red-700';
        }
      }

      if (!container) return;

      if (items.length === 0) {
        container.innerHTML = `
          <div class="bg-white/95 rounded-3xl p-8 text-center border border-sage-200/70">
            <p class="text-sm text-gray-500">Tu lista de la compra está vacía. Genera un menú semanal o añade artículos manualmente arriba.</p>
          </div>
        `;
        return;
      }

      const byAisle = {};
      items.forEach(item => {
        const aisle = item.aisle || 'Otros y Hogar';
        if (!byAisle[aisle]) byAisle[aisle] = [];
        byAisle[aisle].push(item);
      });

      const supName = getCurrentSupermarket().name;

      container.innerHTML = Object.entries(byAisle).map(([aisle, aisleItems]) => {
        const aisleSubtotal = aisleItems.reduce((sum, i) => sum + Number(i.price || 0), 0);
        const icon = AISLE_ICONS[aisle] || '🛒';

        return `
          <div class="bg-white/95 rounded-3xl border border-sage-200/80 shadow-2xs overflow-hidden">
            <div class="px-5 py-3 bg-sage-50/80 border-b border-sage-100 flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span class="text-base">${icon}</span>
                <h3 class="font-bold text-sm text-sage-900">${aisle}</h3>
                <span class="text-xs text-gray-400 font-medium">(${aisleItems.length})</span>
              </div>
              <span class="text-xs font-bold text-sage-700">${formatEuro(aisleSubtotal)}</span>
            </div>

            <div class="divide-y divide-sage-100">
              ${aisleItems.map(item => {
                const searchUrl = getProductSearchUrl(item.name);
                return `
                  <div class="px-4 sm:px-5 py-3 flex items-center justify-between gap-3 hover:bg-cream/60 transition ${item.checked ? 'opacity-55 bg-gray-50/60' : ''}">
                    <div class="flex items-center gap-3 min-w-0 flex-1">
                      <input type="checkbox" ${item.checked ? 'checked' : ''} onchange="toggleShoppingItem('${item.id}')"
                        class="w-5 h-5 rounded-lg accent-emerald-600 cursor-pointer shrink-0" />
                      ${getProductVisualBadge(item.name, aisle)}
                      <div class="min-w-0 flex-1">
                        <p class="text-sm font-semibold text-gray-800 truncate ${item.checked ? 'line-through text-gray-400' : ''}">
                          ${item.name}
                        </p>
                        <div class="flex flex-wrap items-center gap-2 mt-0.5">
                          <span class="text-xs text-gray-400 truncate">${item.quantitySummary || '1 unidad'}</span>
                          <a href="${searchUrl}" target="_blank" rel="noopener noreferrer"
                            onclick="openProductInSupermarket(event, '${searchUrl.replace(/'/g, "\\'")}', '${item.name.replace(/'/g, "\\'")}')"
                            class="inline-flex items-center gap-1 text-[11px] font-semibold text-emerald-700 hover:text-emerald-900 bg-emerald-50 hover:bg-emerald-100 px-2 py-0.5 rounded-md transition">
                            🔍 Ver en ${supName}
                          </a>
                        </div>
                      </div>
                    </div>

                    <div class="flex items-center gap-2 shrink-0">
                      <div class="flex items-center bg-sage-50 hover:bg-sage-100 px-2.5 py-1 rounded-xl border border-sage-200/80">
                        <input type="number" step="0.05" min="0" value="${Number(item.price).toFixed(2)}"
                          onchange="updateItemPrice('${item.id}', this.value)"
                          aria-label="Editar precio de ${item.name}"
                          class="w-14 text-right text-xs sm:text-sm font-bold text-sage-900 bg-transparent focus:outline-none" />
                        <span class="text-xs font-bold text-gray-500 ml-0.5">€</span>
                      </div>
                      <button type="button" onclick="deleteShoppingItem('${item.id}')" title="Quitar de la lista"
                        class="p-1.5 rounded-lg text-gray-400 hover:text-red-600 hover:bg-red-50 transition cursor-pointer">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                      </button>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    function toggleShoppingItem(id) {
      const item = appState.shoppingList.find(i => i.id === id);
      if (!item) return;
      item.checked = !item.checked;
      renderShoppingList();
      saveState();
    }

    function updateItemPrice(id, rawValue) {
      const val = parseFloat(rawValue);
      if (isNaN(val) || val < 0) return;
      const item = appState.shoppingList.find(i => i.id === id);
      if (!item) return;
      item.price = Number(val.toFixed(2));
      const extra = (appState.extraItems || []).find(i => i.id === id);
      if (extra) extra.price = item.price;
      renderShoppingList();
      saveState();
    }

    function deleteShoppingItem(id) {
      appState.shoppingList = appState.shoppingList.filter(i => i.id !== id);
      appState.extraItems = (appState.extraItems || []).filter(i => i.id !== id);
      renderShoppingList();
      saveState();
      showToast('Artículo eliminado de la lista', 'info');
    }

    function clearCheckedItems() {
      const before = appState.shoppingList.length;
      appState.shoppingList = appState.shoppingList.filter(i => !i.checked);
      appState.extraItems = (appState.extraItems || []).filter(i => !i.checked);
      const removed = before - appState.shoppingList.length;
      renderShoppingList();
      saveState();
      showToast(removed > 0 ? `Eliminados ${removed} productos ya comprados` : 'No había productos tachados', 'info');
    }

    function addManualShoppingItem(e) {
      e.preventDefault();
      const nameInput = document.getElementById('manual-item-name');
      const aisleSelect = document.getElementById('manual-item-aisle');
      const priceInput = document.getElementById('manual-item-price');

      const name = nameInput.value.trim();
      if (!name) return;

      const newItem = {
        id: 'extra_' + Date.now(),
        name,
        aisle: aisleSelect.value,
        price: Math.max(0.05, Number(parseFloat(priceInput.value || 1.5).toFixed(2))),
        quantitySummary: 'Añadido manual',
        checked: false,
        isExtra: true
      };

      if (!appState.extraItems) appState.extraItems = [];
      appState.extraItems.push(newItem);
      appState.shoppingList.push(newItem);

      nameInput.value = '';
      renderShoppingList();
      saveState();
      showToast(`"${name}" añadido a tu lista`);
    }

    function copyShoppingListToClipboard() {
      const items = appState.shoppingList || [];
      if (items.length === 0) {
        showToast('La lista está vacía', 'error');
        return;
      }

      const sup = getCurrentSupermarket();
      const total = items.reduce((s, i) => s + Number(i.price || 0), 0);
      const byAisle = {};
      items.forEach(i => {
        if (!byAisle[i.aisle]) byAisle[i.aisle] = [];
        byAisle[i.aisle].push(i);
      });

      let text = `🍱 *BentoCal · Lista de la Compra (${sup.name})*\n`;
      text += `💶 Total estimado: *${formatEuro(total)}* (Presupuesto: ${formatEuro(appState.config.budget)})\n\n`;

      Object.entries(byAisle).forEach(([aisle, list]) => {
        text += `*${AISLE_ICONS[aisle] || '•'} ${aisle}*\n`;
        list.forEach(item => {
          text += `${item.checked ? '✅' : '⬜'} ${item.name} — ${formatEuro(item.price)}\n`;
        });
        text += '\n';
      });

      const textarea = document.createElement('textarea');
      textarea.value = text;
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast('Lista copiada al portapapeles. ¡Lista para pegar en WhatsApp!');
      } catch (err) {
        showToast('No se pudo copiar automáticamente', 'error');
      }
      document.body.removeChild(textarea);
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
