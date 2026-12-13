```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Raíces Vivas | Podcast sobre Manifestaciones Culturales</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Tipografías artesanales y modernas -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,500;0,9..144,700;0,9..144,800;1,9..144,500&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

  <style>
    /* Variables cromáticas inspiradas en barro, cerámica, ocre, pergamino y jade */
    :root {
      --bg-parchment: #FBF6EE;
      --bg-card: #FFFDF9;
      --terracotta: #B84A27;
      --terracotta-dark: #933619;
      --ochre: #D9822B;
      --jade: #1F5E5B;
      --jade-dark: #174845;
      --ink: #2A1E17;
      --muted: #6B574B;
      --border-clay: #E6D6C3;
    }

    body {
      background-color: var(--bg-parchment);
      color: var(--ink);
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-image: radial-gradient(#DFCBB3 0.75px, transparent 0.75px);
      background-size: 22px 22px;
      padding-bottom: 124px;
      min-height: 100vh;
    }

    h1, h2, h3, .font-serif-display {
      font-family: 'Fraunces', serif;
    }

    /* Guarda geométrica inspirada en textiles tradicionales */
    .textile-border {
      height: 12px;
      width: 100%;
      background-color: var(--terracotta);
      background-image: url("data:image/svg+xml,%3Csvg width='40' height='12' viewBox='0 0 40 12' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 6 L10 0 L20 6 L30 0 L40 6 L30 12 L20 6 L10 12 Z' fill='%23D9822B' fill-opacity='0.88'/%3E%3Ccircle cx='10' cy='6' r='2' fill='%23FBF6EE'/%3E%3Ccircle cx='30' cy='6' r='2' fill='%231F5E5B'/%3E%3C/svg%3E");
      background-repeat: repeat-x;
    }

    /* Tarjetas con relieve cálido artesanal */
    .clay-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-clay);
      box-shadow: 0 10px 25px -5px rgba(42, 30, 23, 0.06), 0 4px 10px -3px rgba(184, 74, 39, 0.04);
      transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
    }

    .clay-card:hover {
      transform: translateY(-2px);
      border-color: #D2B89B;
      box-shadow: 0 16px 32px -8px rgba(42, 30, 23, 0.1), 0 6px 14px -4px rgba(184, 74, 39, 0.08);
    }

    /* Ecualizador animado del reproductor */
    @keyframes eqBounce {
      0%, 100% { height: 22%; }
      50% { height: 95%; }
    }
    .eq-bar {
      width: 3px;
      background-color: var(--ochre);
      border-radius: 999px;
      height: 30%;
    }
    .eq-playing .eq-bar:nth-child(1) { animation: eqBounce 0.7s infinite ease-in-out; }
    .eq-playing .eq-bar:nth-child(2) { animation: eqBounce 0.5s infinite ease-in-out 0.15s; }
    .eq-playing .eq-bar:nth-child(3) { animation: eqBounce 0.85s infinite ease-in-out 0.3s; }
    .eq-playing .eq-bar:nth-child(4) { animation: eqBounce 0.6s infinite ease-in-out 0.1s; }

    /* Barra de progreso del audio */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-runnable-track {
      height: 6px;
      border-radius: 999px;
      background: #E6D6C3;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      margin-top: -5px;
      background-color: var(--terracotta);
      height: 16px;
      width: 16px;
      border-radius: 50%;
      border: 2px solid #FFFDF9;
      box-shadow: 0 1px 4px rgba(0,0,0,0.25);
    }
  </style>
</head>
<body>
  <!-- Guarda textil superior -->
  <div class="textile-border"></div>

  <!-- Encabezado de navegación -->
  <header class="sticky top-0 z-30 bg-[#FBF6EE]/95 backdrop-blur-md border-b border-[#E6D6C3]">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-[#B84A27] to-[#D9822B] flex items-center justify-center text-white shadow-md">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 18.75a6 6 0 006-6v-1.5m-6 7.5a6 6 0 01-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 01-3-3V4.5a3 3 0 116 0v8.25a3 3 0 01-3 3z"/>
          </svg>
        </div>
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-[#1F5E5B]">Archivo Sonoro Cultural</span>
          <h2 id="navPodcastTitle" class="text-lg font-bold leading-tight text-[#2A1E17]">Raíces Vivas</h2>
        </div>
      </div>

      <div class="flex items-center gap-2.5">
        <button type="button" onclick="openSettingsModal()" class="px-3.5 py-2 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] hover:bg-[#F3E9DC] text-sm font-semibold text-[#4A382D] transition flex items-center gap-2">
          <svg class="w-4 h-4 text-[#B84A27]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931z"/>
          </svg>
          <span class="hidden sm:inline">Personalizar Podcast</span>
        </button>

        <a href="#estudio-publicacion" class="px-4 py-2 rounded-xl bg-[#B84A27] hover:bg-[#933619] text-white text-sm font-semibold shadow-sm transition flex items-center gap-2">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/>
          </svg>
          Publicar Episodio
        </a>
      </div>
    </div>
  </header>

  <!-- 1) Encabezado y Portada del Podcast -->
  <section class="max-w-6xl mx-auto px-4 sm:px-6 pt-10 pb-8">
    <div class="clay-card rounded-3xl p-6 sm:p-10 relative overflow-hidden">
      <div class="absolute -right-16 -top-16 w-64 h-64 rounded-full bg-[#D9822B]/10 pointer-events-none"></div>
      <div class="absolute -left-16 -bottom-16 w-56 h-56 rounded-full bg-[#1F5E5B]/10 pointer-events-none"></div>

      <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
        <!-- Emblema artesanal -->
        <div class="lg:col-span-4 flex justify-center">
          <div class="relative w-56 h-56 sm:w-64 sm:h-64 rounded-2xl overflow-hidden shadow-xl border-4 border-[#FFFDF9] bg-gradient-to-br from-[#B84A27] via-[#C86428] to-[#1F5E5B] flex flex-col items-center justify-center text-center p-6 text-white">
            <svg class="w-20 h-20 mb-3 text-[#FDE68A]" viewBox="0 0 64 64" fill="none">
              <circle cx="32" cy="32" r="28" stroke="currentColor" stroke-width="2" stroke-dasharray="4 4"/>
              <path d="M32 12L38 26L52 32L38 38L32 52L26 38L12 32L26 26L32 12Z" fill="currentColor" fill-opacity="0.25" stroke="currentColor" stroke-width="2"/>
              <circle cx="32" cy="32" r="6" fill="#FFFDF9"/>
            </svg>
            <span class="text-xs uppercase tracking-[0.22em] text-[#FDE68A] font-semibold">Podcast Cultural</span>
            <p id="coverTitle" class="font-serif-display text-2xl font-bold mt-1 leading-snug">Raíces Vivas</p>
          </div>
        </div>

        <!-- Información principal -->
        <div class="lg:col-span-8 text-center lg:text-left">
          <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-[#E6F0EF] text-[#1F5E5B] text-xs font-bold uppercase tracking-wider mb-4">
            <span>●</span> <span id="heroTagline">Voces, memoria y expresiones de nuestra identidad</span>
          </div>
          <h1 id="heroTitle" class="text-3xl sm:text-5xl font-extrabold text-[#2A1E17] tracking-tight mb-4">
            Raíces Vivas: Manifestaciones Culturales
          </h1>
          <p id="heroDescription" class="text-base sm:text-lg text-[#5C493E] leading-relaxed mb-6 max-w-2xl mx-auto lg:mx-0">
            Un espacio sonoro dedicado a preservar, compartir y celebrar nuestras tradiciones, música autóctona, relatos orales, gastronomía y expresiones artísticas comunitarias.
          </p>

          <div class="flex flex-wrap items-center justify-center lg:justify-start gap-3">
            <button type="button" onclick="playLatestEpisode()" class="px-6 py-3 rounded-xl bg-[#1F5E5B] hover:bg-[#174845] text-white font-semibold shadow-md transition flex items-center gap-2.5">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
              Escuchar último episodio
            </button>
            <div class="px-4 py-3 rounded-xl bg-[#F4ECE1] text-[#4A382D] text-sm font-semibold">
              <span id="episodeCounter">3</span> episodios publicados
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 2) Estudio de Publicación de Episodios -->
  <section id="estudio-publicacion" class="max-w-6xl mx-auto px-4 sm:px-6 py-6">
    <div class="clay-card rounded-3xl p-6 sm:p-8 border-2 border-[#D9822B]/40">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-6 mb-6 border-b border-[#E6D6C3]">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-[#B84A27]">Estudio de Publicación</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-[#2A1E17] mt-0.5">Subir y Publicar Nuevo Episodio</h2>
        </div>
        <span class="text-xs bg-[#F4ECE1] text-[#6B574B] px-3 py-1.5 rounded-lg font-medium">
          Sube tu archivo de audio (MP3, WAV, M4A, OGG) o pega un enlace
        </span>
      </div>

      <form id="publishForm" class="grid grid-cols-1 md:grid-cols-12 gap-6">
        <!-- Datos del episodio -->
        <div class="md:col-span-7 space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-4 gap-4">
            <div class="sm:col-span-1">
              <label for="epNumber" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1.5">N.º Episodio</label>
              <input type="number" id="epNumber" min="1" value="4" required class="w-full px-3.5 py-2.5 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] focus:outline-none focus:border-[#B84A27] font-semibold">
            </div>
            <div class="sm:col-span-3">
              <label for="epTitle" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1.5">Título del Episodio *</label>
              <input type="text" id="epTitle" placeholder="Ej. Sones tradicionales y danzas de nuestra región" required class="w-full px-4 py-2.5 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] focus:outline-none focus:border-[#B84A27]">
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="epCategory" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1.5">Manifestación Cultural *</label>
              <select id="epCategory" class="w-full px-4 py-2.5 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] focus:outline-none focus:border-[#B84A27] font-medium">
                <option value="Música y Danza">Música y Danza</option>
                <option value="Tradiciones y Festividades">Tradiciones y Festividades</option>
                <option value="Gastronomía">Gastronomía</option>
                <option value="Lenguas y Relatos">Lenguas y Relatos</option>
                <option value="Artesanías">Artesanías</option>
              </select>
            </div>
            <div>
              <label for="epGuests" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1.5">Invitados / Locutores</label>
              <input type="text" id="epGuests" placeholder="Ej. Con María Elena y Don Pedro" class="w-full px-4 py-2.5 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] focus:outline-none focus:border-[#B84A27]">
            </div>
          </div>

          <div>
            <label for="epDescription" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1.5">Descripción y Notas Culturales *</label>
            <textarea id="epDescription" rows="3" required placeholder="Describe de qué trata este episodio, el contexto histórico o cultural y lo que escuchará la audiencia..." class="w-full px-4 py-2.5 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] focus:outline-none focus:border-[#B84A27]"></textarea>
          </div>
        </div>

        <!-- Audio, portada y botón publicar -->
        <div class="md:col-span-5 space-y-4 flex flex-col justify-between bg-[#F6EFE6] p-5 rounded-2xl border border-[#E6D6C3]">
          <div class="space-y-4">
            <div>
              <label class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1.5">1. Archivo de Audio del Podcast *</label>
              <label for="epAudioFile" class="flex flex-col items-center justify-center w-full h-28 border-2 border-dashed border-[#B84A27]/60 rounded-xl bg-[#FFFDF9] hover:bg-[#FDF6EE] cursor-pointer transition p-3 text-center">
                <svg class="w-7 h-7 text-[#B84A27] mb-1" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5"/>
                </svg>
                <span id="audioFileLabel" class="text-sm font-semibold text-[#2A1E17]">Haz clic para subir tu audio (MP3, WAV, M4A, OGG)</span>
                <span class="text-xs text-[#6B574B] mt-0.5">O ingresa una URL de audio abajo</span>
                <input id="epAudioFile" type="file" accept="audio/*,.mp3,.wav,.m4a,.ogg" class="hidden">
              </label>
            </div>

            <div>
              <input type="url" id="epAudioUrl" placeholder="O pega aquí un enlace directo al audio (https://...)" class="w-full px-3.5 py-2 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] text-sm focus:outline-none focus:border-[#B84A27]">
            </div>

            <div>
              <label for="epCoverFile" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1.5">2. Portada del Episodio (Opcional)</label>
              <input type="file" id="epCoverFile" accept="image/*" class="text-xs text-[#5C493E] file:mr-3 file:py-2 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-[#1F5E5B] file:text-white hover:file:bg-[#174845] cursor-pointer">
            </div>
          </div>

          <button type="submit" class="w-full py-3.5 px-6 rounded-xl bg-[#B84A27] hover:bg-[#933619] text-white font-bold shadow-md transition flex items-center justify-center gap-2 text-base mt-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 16.5V9.75m0 0l3 3m-3-3l-3 3M6.75 19.5a4.5 4.5 0 01-1.41-8.775 5.25 5.25 0 0110.233-2.33 3 3 0 013.758 3.848A3.752 3.752 0 0118 19.5H6.75z"/>
            </svg>
            Publicar Episodio Ahora
          </button>
        </div>
      </form>
    </div>
  </section>

  <!-- 3) Catálogo Interactivo de Episodios -->
  <section class="max-w-6xl mx-auto px-4 sm:px-6 pt-8">
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
      <div>
        <h2 class="text-2xl sm:text-3xl font-bold text-[#2A1E17]">Episodios Publicados</h2>
        <p class="text-sm text-[#6B574B]">Filtra por manifestación cultural o busca un tema específico</p>
      </div>

      <div class="relative w-full md:w-72">
        <input type="text" id="searchInput" placeholder="Buscar episodio, invitado o tema..." class="w-full pl-10 pr-4 py-2 rounded-xl border border-[#D8C3AA] bg-[#FFFDF9] text-sm focus:outline-none focus:border-[#B84A27]">
        <svg class="w-4 h-4 text-[#6B574B] absolute left-3.5 top-2.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-5.197-5.197m0 0A7.5 7.5 0 105.196 5.196a7.5 7.5 0 0010.607 10.607z"/>
        </svg>
      </div>
    </div>

    <!-- Filtros por categoría cultural -->
    <div id="categoryFilters" class="flex flex-wrap gap-2 mb-7">
      <button type="button" data-cat="Todas" class="filter-btn active px-4 py-1.5 rounded-full text-sm font-semibold bg-[#2A1E17] text-white transition">Todas</button>
      <button type="button" data-cat="Música y Danza" class="filter-btn px-4 py-1.5 rounded-full text-sm font-semibold bg-[#FFFDF9] border border-[#D8C3AA] text-[#4A382D] hover:bg-[#F3E9DC] transition">Música y Danza</button>
      <button type="button" data-cat="Tradiciones y Festividades" class="filter-btn px-4 py-1.5 rounded-full text-sm font-semibold bg-[#FFFDF9] border border-[#D8C3AA] text-[#4A382D] hover:bg-[#F3E9DC] transition">Tradiciones y Festividades</button>
      <button type="button" data-cat="Gastronomía" class="filter-btn px-4 py-1.5 rounded-full text-sm font-semibold bg-[#FFFDF9] border border-[#D8C3AA] text-[#4A382D] hover:bg-[#F3E9DC] transition">Gastronomía</button>
      <button type="button" data-cat="Lenguas y Relatos" class="filter-btn px-4 py-1.5 rounded-full text-sm font-semibold bg-[#FFFDF9] border border-[#D8C3AA] text-[#4A382D] hover:bg-[#F3E9DC] transition">Lenguas y Relatos</button>
      <button type="button" data-cat="Artesanías" class="filter-btn px-4 py-1.5 rounded-full text-sm font-semibold bg-[#FFFDF9] border border-[#D8C3AA] text-[#4A382D] hover:bg-[#F3E9DC] transition">Artesanías</button>
    </div>

    <div id="episodesList" class="space-y-4"></div>
  </section>

  <!-- Modal para personalizar identidad del podcast -->
  <div id="settingsModal" class="fixed inset-0 z-50 hidden bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-[#FFFDF9] border border-[#E6D6C3] rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-2xl font-bold text-[#2A1E17]">Identidad del Podcast</h3>
        <button type="button" onclick="closeSettingsModal()" class="p-1.5 rounded-lg hover:bg-[#F3E9DC] text-[#6B574B]">✕</button>
      </div>
      <form id="settingsForm" class="space-y-4">
        <div>
          <label for="setPodcastName" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1">Nombre del Podcast</label>
          <input type="text" id="setPodcastName" required class="w-full px-4 py-2.5 rounded-xl border border-[#D8C3AA] bg-white">
        </div>
        <div>
          <label for="setPodcastTagline" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1">Lema o Subtítulo</label>
          <input type="text" id="setPodcastTagline" required class="w-full px-4 py-2.5 rounded-xl border border-[#D8C3AA] bg-white">
        </div>
        <div>
          <label for="setPodcastDesc" class="block text-xs font-bold uppercase tracking-wider text-[#5C493E] mb-1">Descripción General</label>
          <textarea id="setPodcastDesc" rows="3" required class="w-full px-4 py-2.5 rounded-xl border border-[#D8C3AA] bg-white"></textarea>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeSettingsModal()" class="px-4 py-2 rounded-xl border border-[#D8C3AA] font-semibold text-sm">Cancelar</button>
          <button type="submit" class="px-5 py-2 rounded-xl bg-[#1F5E5B] text-white font-semibold text-sm">Guardar Cambios</button>
        </
