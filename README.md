<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Dolphin Med's — Avaliação Antropométrica</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            brand: {
              yellow: '#FACC15',
              yellowHover: '#EAB308',
              dark: '#09090B',
              surface: '#111113',
              card: '#18181B',
              border: '#27272A',
              muted: '#A1A1AA'
            }
          },
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          }
        }
      }
    };
  </script>

  <!-- Fonte Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>

  <!-- Firebase SDKs v10.12.2 (Compat para execução direta em arquivo único) -->
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>

  <!--
    Referência de instalação / importação modular Firebase (Dolphin Med's):
    npm install firebase

    // Import the functions you need from the SDKs you need
    import { initializeApp } from "firebase/app";
    // TODO: Add SDKs for Firebase products that you want to use
    // https://firebase.google.com/docs/web/setup#available-libraries

    // Your web app's Firebase configuration
    const firebaseConfig = {
      apiKey: "AIzaSyBq3x-XDb1P27M_ag9Uuer5CC5xUCyDi5k",
      authDomain: "dolphin-med-s.firebaseapp.com",
      projectId: "dolphin-med-s",
      storageBucket: "dolphin-med-s.firebasestorage.app",
      messagingSenderId: "1097186333453",
      appId: "1:1097186333453:web:2a34659e2265fa6ad51644"
    };

    // Initialize Firebase
    const app = initializeApp(firebaseConfig);
  -->

  <style>
    /* ========================================================================
       IDENTIDADE VISUAL DOLPHIN MED'S (AMARELO, PRETO, BRANCO E CINZA)
       ======================================================================== */
    :root {
      --bg-main: #09090B;
      --bg-surface: #111113;
      --bg-card: #18181B;
      --border-gray: #27272A;
      --accent-yellow: #FACC15;
      --accent-yellow-hover: #EAB308;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: var(--bg-main);
      color: #FFFFFF;
      overflow-x: hidden;
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #111113;
    }
    ::-webkit-scrollbar-thumb {
      background: #3F3F46;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #FACC15;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.24s ease-out forwards;
    }

    @keyframes pulseMarker {
      0% { transform: scale(0.92); opacity: 0.9; }
      70% { transform: scale(1.5); opacity: 0; }
      100% { transform: scale(0.92); opacity: 0; }
    }
    .marker-pulse {
      transform-box: fill-box;
      transform-origin: center;
      animation: pulseMarker 2.1s infinite;
    }

    /* Campos brancos/claros de alto contraste ou campos dark padronizados */
    .form-input {
      width: 100%;
      background-color: #FFFFFF;
      color: #09090B;
      border: 1.5px solid #D4D4D8;
      border-radius: 0.65rem;
      padding: 0.65rem 0.85rem;
      font-size: 0.925rem;
      font-weight: 500;
      transition: border-color 0.2s, box-shadow 0.2s;
    }
    .form-input::placeholder {
      color: #71717A;
      font-weight: 400;
    }
    .form-input:focus {
      outline: none;
      border-color: #EAB308;
      box-shadow: 0 0 0 3px rgba(250, 204, 21, 0.28);
    }
    .form-input:disabled,
    .form-input[readonly] {
      background-color: #27272A;
      color: #E4E4E7;
      border-color: #3F3F46;
      cursor: not-allowed;
    }

    /* ========================================================================
       IMPRESSÃO PROFISSIONAL A4 BRANCO (@media print)
       ======================================================================== */
    @page {
      size: A4 portrait;
      margin: 12mm;
    }

    @media print {
      html, body {
        background: #FFFFFF !important;
        color: #000000 !important;
        font-size: 10.2pt !important;
        margin: 0 !important;
        padding: 0 !important;
        width: 100% !important;
        height: auto !important;
        overflow: visible !important;
      }

      #auth-screen,
      #app-shell,
      #toast-container,
      #confirm-modal,
      #anatomy-quick-modal,
      #rules-modal,
      .no-print {
        display: none !important;
      }

      #print-area {
        display: block !important;
        position: static !important;
        width: 100% !important;
        background: #FFFFFF !important;
        color: #000000 !important;
        padding: 0 !important;
        margin: 0 !important;
      }

      #print-area * {
        color: #000000 !important;
        box-shadow: none !important;
      }

      .print-header-bar {
        border-bottom: 3px solid #EAB308 !important;
      }

      .print-yellow-pill {
        background-color: #FEF9C3 !important;
        border: 1.5px solid #EAB308 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .print-table th {
        background-color: #F4F4F5 !important;
        border: 1px solid #A1A1AA !important;
        font-weight: 700 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .print-table td {
        border: 1px solid #D4D4D8 !important;
      }

      .print-card {
        border: 1px solid #A1A1AA !important;
        background-color: #FFFFFF !important;
        page-break-inside: avoid;
      }
    }
  </style>
</head>
<body class="bg-brand-dark text-white min-h-screen flex flex-col">

  <!-- ========================================================================
       NOTIFICAÇÕES TOAST & MODAL DE CONFIRMAÇÃO
       ======================================================================== -->
  <div id="toast-container" class="fixed top-4 right-4 z-[9999] flex flex-col gap-2 max-w-sm w-[calc(100%-2rem)] pointer-events-none"></div>

  <div id="confirm-modal" class="hidden fixed inset-0 z-[9990] bg-black/80 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-brand-card border border-brand-border rounded-2xl max-w-md w-full p-6 shadow-2xl animate-fade-in">
      <div class="flex items-center gap-3 mb-3">
        <div class="w-10 h-10 rounded-xl bg-brand-yellow/15 text-brand-yellow flex items-center justify-center text-lg">
          <i class="fa-solid fa-triangle-exclamation"></i>
        </div>
        <h3 id="confirm-title" class="text-lg font-bold text-white">Confirmar exclusão</h3>
      </div>
      <p id="confirm-msg" class="text-sm text-brand-muted mb-6 leading-relaxed"></p>
      <div class="flex justify-end gap-3">
        <button id="confirm-cancel" class="px-4 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white text-sm font-semibold transition">
          Cancelar
        </button>
        <button id="confirm-ok" class="px-4 py-2.5 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black text-sm font-extrabold transition">
          Confirmar
        </button>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       TELA DE LOGIN GOOGLE OBRIGATÓRIO — DOLPHIN MED'S
       ======================================================================== -->
  <div id="auth-screen" class="min-h-screen flex flex-col items-center justify-center p-4 bg-brand-dark relative overflow-y-auto">
    <div class="absolute top-0 left-1/2 -translate-x-1/2 w-[520px] h-[240px] bg-brand-yellow/10 blur-[120px] pointer-events-none"></div>

    <div class="w-full max-w-lg bg-brand-surface border border-brand-border rounded-3xl p-6 sm:p-8 shadow-2xl relative z-10 my-6">
      <div class="flex flex-col items-center text-center mb-6">
        <div class="w-16 h-16 rounded-2xl bg-brand-yellow text-black flex items-center justify-center text-3xl font-black shadow-lg shadow-brand-yellow/20 mb-4">
          <i class="fa-solid fa-wave-square"></i>
        </div>
        <h1 class="text-2xl sm:text-3xl font-black tracking-tight text-white">
          Dolphin <span class="text-brand-yellow">Med's</span>
        </h1>
        <p class="text-xs sm:text-sm text-brand-muted mt-1">
          Sistema de Avaliação Antropométrica &amp; Composição Corporal
        </p>
        <span class="mt-2 inline-flex items-center gap-1.5 text-[11px] font-semibold px-3 py-1 rounded-full bg-zinc-900 border border-zinc-800 text-zinc-300">
          <i class="fa-solid fa-cloud text-brand-yellow"></i> Projeto: dolphin-med-s
        </span>
      </div>

      <!-- Status da Conexão Firebase -->
      <div id="auth-status-box" class="mb-5 p-3.5 rounded-xl border border-zinc-800 bg-zinc-900/90 text-xs flex items-start gap-3">
        <i id="auth-status-icon" class="fa-solid fa-circle-notch fa-spin text-brand-yellow text-base mt-0.5"></i>
        <div>
          <p id="auth-status-title" class="font-bold text-white">Conectando ao Firebase (dolphin-med-s)...</p>
          <p id="auth-status-desc" class="text-brand-muted mt-0.5">Preparando autenticação Google e armazenamento Firestore.</p>
        </div>
      </div>

      <!-- Botão Único de Entrada via Conta Google -->
      <div class="space-y-4">
        <button id="btn-google-login" onclick="signInWithGoogle()" class="w-full py-3.5 px-5 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-black text-sm sm:text-base tracking-wide flex items-center justify-center gap-3 shadow-lg shadow-brand-yellow/20 transition transform active:scale-[0.99]">
          <svg class="w-5 h-5" viewBox="0 0 24 24">
            <path fill="#09090B" d="M21.35 11.1h-9.17v2.73h6.51c-.33 3.81-3.5 5.44-6.5 5.44C8.36 19.27 5 16.25 5 12c0-4.1 3.2-7.27 7.2-7.27c3.09 0 4.9 1.97 4.9 1.97L19 4.72S16.56 2 12.1 2C6.42 2 2.03 6.8 2.03 12c0 5.05 4.13 10 10.22 10c5.35 0 9.25-3.67 9.25-9.09c0-1.15-.15-1.81-.15-1.81Z"/>
          </svg>
          ENTRAR COM GOOGLE
        </button>

        <div class="bg-brand-card border border-brand-border rounded-2xl p-4 text-xs text-brand-muted space-y-1.5">
          <p class="text-white font-semibold flex items-center gap-2">
            <i class="fa-solid fa-lock text-brand-yellow"></i> Controle de Acesso
          </p>
          <p>• Acesso exclusivo por conta Google autorizada no sistema.</p>
          <p>• Sem modo visitante ou login por senha.</p>
        </div>

        <!-- Bloqueio de Conta Não Autorizada -->
        <div id="access-denied-panel" class="hidden p-4 rounded-xl bg-red-950/60 border border-red-700/70 text-xs text-red-200 space-y-2.5">
          <p class="font-bold text-red-400 text-sm flex items-center gap-2">
            <i class="fa-solid fa-user-slash"></i> Conta Google Não Autorizada
          </p>
          <p id="access-denied-text">Seu e-mail não consta como profissional ativo na Dolphin Med's.</p>
          <button onclick="signOutGoogle()" class="px-3.5 py-2 rounded-lg bg-red-800/80 hover:bg-red-700 text-white font-bold">
            Sair desta conta
          </button>
        </div>

        <div class="pt-2 flex justify-center">
          <button onclick="openRulesModal()" class="text-xs text-brand-yellow hover:underline font-semibold flex items-center gap-1.5">
            <i class="fa-solid fa-shield-halved"></i> Ver Regras Permanentes do Firestore
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       APLICAÇÃO PRINCIPAL (SOMENTE APÓS AUTENTICAÇÃO E AUTORIZAÇÃO)
       ======================================================================== -->
  <div id="app-shell" class="hidden min-h-screen flex flex-col lg:flex-row">

    <!-- Overlay Mobile -->
    <div id="sidebar-overlay" onclick="toggleSidebar(false)" class="hidden fixed inset-0 bg-black/75 z-40 lg:hidden"></div>

    <!-- Menu Lateral (Desktop + Mobile Drawer) -->
    <aside id="sidebar" class="fixed lg:sticky top-0 left-0 z-50 h-screen w-72 bg-brand-surface border-r border-brand-border flex flex-col transition-transform duration-300 -translate-x-full lg:translate-x-0">
      <!-- Topo Marca -->
      <div class="p-4 border-b border-brand-border flex items-center justify-between gap-2">
        <div class="flex items-center gap-3 min-w-0">
          <img id="brand-logo-img" src="" alt="Logo Dolphin Med's" class="hidden w-10 h-10 rounded-xl object-cover bg-white p-0.5 shrink-0" />
          <div id="brand-logo-fallback" class="w-10 h-10 rounded-xl bg-brand-yellow text-black flex items-center justify-center font-black text-lg shrink-0">
            <i class="fa-solid fa-wave-square"></i>
          </div>
          <div class="min-w-0">
            <h2 id="sidebar-brand-name" class="font-black text-sm text-white truncate">Dolphin Med's</h2>
            <p id="sidebar-active-unit" class="text-[11px] text-brand-yellow font-semibold truncate">Todas as Unidades</p>
          </div>
        </div>
        <button onclick="toggleSidebar(false)" class="lg:hidden p-2 rounded-lg text-zinc-400 hover:text-white">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <!-- Links de Navegação -->
      <nav class="flex-1 overflow-y-auto p-3 space-y-5">
        <div>
          <p class="px-3 text-[10px] font-bold uppercase tracking-wider text-zinc-500 mb-1.5">Principal</p>
          <div class="space-y-1">
            <button data-route="dashboard" onclick="navigate('dashboard')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-chart-pie w-5 text-center"></i>
              <span>Painel Principal</span>
            </button>
            <button data-route="anatomy" onclick="navigate('anatomy')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-person-rays w-5 text-center"></i>
              <span>Guia Visual Anatômico</span>
            </button>
          </div>
        </div>

        <!-- ALA MASCULINA -->
        <div id="menu-wing-m">
          <div class="px-3 flex items-center justify-between mb-1.5">
            <p class="text-[10px] font-bold uppercase tracking-wider text-brand-yellow">Ala Masculina</p>
            <i class="fa-solid fa-mars text-xs text-brand-yellow"></i>
          </div>
          <div class="space-y-1">
            <button data-route="students-M" onclick="navigate('students-M')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-users w-5 text-center"></i>
              <span>Alunos (Masculino)</span>
            </button>
            <button data-route="eval-M" onclick="navigate('eval-M')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-ruler-combined w-5 text-center"></i>
              <span>Ficha &amp; Avaliação (M)</span>
            </button>
            <button data-route="history-M" onclick="navigate('history-M')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-clock-rotate-left w-5 text-center"></i>
              <span>Histórico &amp; Comparação (M)</span>
            </button>
          </div>
        </div>

        <!-- ALA FEMININA -->
        <div id="menu-wing-f">
          <div class="px-3 flex items-center justify-between mb-1.5">
            <p class="text-[10px] font-bold uppercase tracking-wider text-brand-yellow">Ala Feminina</p>
            <i class="fa-solid fa-venus text-xs text-brand-yellow"></i>
          </div>
          <div class="space-y-1">
            <button data-route="students-F" onclick="navigate('students-F')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-users w-5 text-center"></i>
              <span>Alunas (Feminino)</span>
            </button>
            <button data-route="eval-F" onclick="navigate('eval-F')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-ruler-combined w-5 text-center"></i>
              <span>Ficha &amp; Avaliação (F)</span>
            </button>
            <button data-route="history-F" onclick="navigate('history-F')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-clock-rotate-left w-5 text-center"></i>
              <span>Histórico &amp; Comparação (F)</span>
            </button>
          </div>
        </div>

        <!-- ADMINISTRAÇÃO -->
        <div id="menu-admin">
          <p class="px-3 text-[10px] font-bold uppercase tracking-wider text-zinc-500 mb-1.5">Gestão &amp; Segurança</p>
          <div class="space-y-1">
            <button data-route="professionals" onclick="navigate('professionals')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-user-shield w-5 text-center"></i>
              <span>Gerenciar Profissionais</span>
            </button>
            <button data-route="units" onclick="navigate('units')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-building w-5 text-center"></i>
              <span>Unidades</span>
            </button>
            <button data-route="settings" onclick="navigate('settings')" class="route-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition">
              <i class="fa-solid fa-sliders w-5 text-center"></i>
              <span>Configurações &amp; Backup</span>
            </button>
          </div>
        </div>
      </nav>

      <!-- Perfil do Usuário Logado -->
      <div class="p-3 border-t border-brand-border bg-black/40">
        <div class="flex items-center gap-3 mb-2.5">
          <img id="profile-avatar" src="https://placehold.co/80x80/FACC15/09090B?text=D" alt="Avatar" class="w-10 h-10 rounded-full border-2 border-brand-yellow object-cover shrink-0" />
          <div class="min-w-0 flex-1">
            <p id="profile-name" class="text-xs font-bold text-white truncate">Usuário</p>
            <p id="profile-role" class="text-[11px] text-brand-yellow font-semibold truncate">Administrador</p>
          </div>
        </div>
        <button onclick="signOutGoogle()" class="w-full py-2 px-3 rounded-xl bg-zinc-800 hover:bg-red-950 hover:text-red-300 border border-zinc-700 text-xs font-semibold text-zinc-200 transition flex items-center justify-center gap-2">
          <i class="fa-solid fa-right-from-bracket"></i> Sair
        </button>
      </div>
    </aside>

    <!-- Conteúdo Principal -->
    <div class="flex-1 flex flex-col min-w-0">
      <header class="sticky top-0 z-30 bg-brand-surface/95 backdrop-blur-md border-b border-brand-border px-4 py-3 flex items-center justify-between gap-3">
        <div class="flex items-center gap-3 min-w-0">
          <button onclick="toggleSidebar(true)" class="lg:hidden p-2.5 rounded-xl bg-brand-card border border-brand-border text-brand-yellow shrink-0">
            <i class="fa-solid fa-bars text-base"></i>
          </button>
          <div class="min-w-0">
            <h1 id="header-title" class="text-base sm:text-lg font-extrabold text-white truncate">Painel Principal</h1>
            <p id="header-subtitle" class="text-xs text-brand-muted hidden sm:block truncate">Dolphin Med's — Avaliação Antropométrica</p>
          </div>
        </div>

        <div class="flex items-center gap-2 shrink-0">
          <div class="flex items-center gap-2 bg-brand-card border border-brand-border rounded-xl px-2.5 py-1.5">
            <i class="fa-solid fa-location-dot text-brand-yellow text-xs"></i>
            <select id="header-unit-select" onchange="switchActiveUnit(this.value)" class="bg-transparent text-xs sm:text-sm font-semibold text-white focus:outline-none max-w-[135px] sm:max-w-[200px]">
              <option value="ALL">Todas as Unidades</option>
            </select>
          </div>
          <button onclick="openRulesModal()" title="Regras Permanentes Firestore" class="p-2.5 rounded-xl bg-brand-card border border-brand-border text-zinc-300 hover:text-brand-yellow transition">
            <i class="fa-solid fa-shield-halved"></i>
          </button>
        </div>
      </header>

      <main id="view-container" class="flex-1 p-4 sm:p-6 max-w-7xl w-full mx-auto space-y-6 pb-20 lg:pb-8"></main>
    </div>
  </div>

  <!-- ========================================================================
       ÁREA DE IMPRESSÃO A4 BRANCA (@media print)
       ======================================================================== -->
  <div id="print-area" class="hidden"></div>

  <!-- ========================================================================
       MODAL RÁPIDO DO GUIA ANATÔMICO
       ======================================================================== -->
  <div id="anatomy-quick-modal" class="hidden fixed inset-0 z-[9980] bg-black/85 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5 overflow-y-auto">
    <div class="bg-brand-surface border border-brand-border rounded-3xl max-w-4xl w-full max-h-[92vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-4 border-b border-brand-border flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <span class="w-8 h-8 rounded-lg bg-brand-yellow text-black flex items-center justify-center font-bold">
            <i class="fa-solid fa-person-rays"></i>
          </span>
          <h3 class="font-bold text-base text-white">Guia Rápido Anatômico — Dolphin Med's</h3>
        </div>
        <button onclick="closeAnatomyModal()" class="p-2 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="anatomy-quick-body" class="p-4 sm:p-6 overflow-y-auto"></div>
    </div>
  </div>

  <!-- ========================================================================
       MODAL DE REGRAS PERMANENTES DO FIRESTORE
       ======================================================================== -->
  <div id="rules-modal" class="hidden fixed inset-0 z-[9985] bg-black/85 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5">
    <div class="bg-brand-surface border border-brand-border rounded-3xl max-w-3xl w-full max-h-[90vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-4 sm:p-5 border-b border-brand-border flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i class="fa-solid fa-shield-halved text-brand-yellow text-xl"></i>
          <h3 class="font-extrabold text-base sm:text-lg text-white">Regras Permanentes do Firestore (dolphin-med-s)</h3>
        </div>
        <button onclick="closeRulesModal()" class="p-2 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="p-4 sm:p-6 overflow-y-auto space-y-4 text-xs sm:text-sm text-zinc-300">
        <p>
          Cole estas regras em <strong class="text-white">Firebase Console &gt; Firestore Database &gt; Regras</strong> e clique em <strong class="text-brand-yellow">Publicar</strong>. Elas são permanentes (sem prazo de 30 dias) e protegem os dados por autenticação Google, status ativo e ala autorizada.
        </p>
        <div class="relative">
          <button onclick="copyRulesText()" class="absolute top-2.5 right-2.5 px-3 py-1.5 rounded-lg bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-xs">
            <i class="fa-solid fa-copy"></i> Copiar Rules
          </button>
          <pre id="rules-pre-code" class="bg-black border border-zinc-800 rounded-xl p-4 pt-11 text-[11px] font-mono text-emerald-300 overflow-x-auto">rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn() {
      return request.auth != null &amp;&amp; request.auth.token.email != null;
    }

    function emailKey() {
      return request.auth.token.email.lower();
    }

    function profPath() {
      return /databases/$(database)/documents/professionals/$(emailKey());
    }

    function isActiveProfessional() {
      return isSignedIn()
        &amp;&amp; exists(profPath())
        &amp;&amp; get(profPath()).data.status == 'ativo';
    }

    function isAdmin() {
      return isActiveProfessional()
        &amp;&amp; get(profPath()).data.role == 'admin';
    }

    function hasWingAccess(wing) {
      return isAdmin()
        || (isActiveProfessional()
            &amp;&amp; (get(profPath()).data.wing == 'ambas'
                || get(profPath()).data.wing == wing));
    }

    match /professionals/{docId} {
      allow read: if isSignedIn();
      allow create: if isSignedIn() &amp;&amp; docId == emailKey();
      allow update, delete: if isAdmin();
    }

    match /settings/{docId} {
      allow read: if isActiveProfessional();
      allow write: if isAdmin();
    }

    match /units/{unitId} {
      allow read: if isActiveProfessional();
      allow write: if isAdmin();
    }

    match /students/{studentId} {
      allow read: if isActiveProfessional() &amp;&amp; hasWingAccess(resource.data.wing);
      allow create: if isActiveProfessional() &amp;&amp; hasWingAccess(request.resource.data.wing);
      allow update, delete: if isActiveProfessional() &amp;&amp; hasWingAccess(resource.data.wing);
    }

    match /assessments/{assessmentId} {
      allow read: if isActiveProfessional() &amp;&amp; hasWingAccess(resource.data.wing);
      allow create: if isActiveProfessional() &amp;&amp; hasWingAccess(request.resource.data.wing);
      allow update, delete: if isActiveProfessional() &amp;&amp; hasWingAccess(resource.data.wing);
    }
  }
}</pre>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       SCRIPT COMPLETO DA PLATAFORMA DOLPHIN MED'S
       ======================================================================== -->
  <script>
    /* ========================================================================
       1. CONFIGURAÇÃO OFICIAL FIREBASE — PROJETO DOLPHIN MED'S
       ======================================================================== */
    // npm install firebase
    // import { initializeApp } from "firebase/app";
    // TODO: Add SDKs for Firebase products that you want to use
    // https://firebase.google.com/docs/web/setup#available-libraries

    // Your web app's Firebase configuration
    const firebaseConfig = {
      apiKey: "AIzaSyBq3x-XDb1P27M_ag9Uuer5CC5xUCyDi5k",
      authDomain: "dolphin-med-s.firebaseapp.com",
      projectId: "dolphin-med-s",
      storageBucket: "dolphin-med-s.firebasestorage.app",
      messagingSenderId: "1097186333453",
      appId: "1:1097186333453:web:2a34659e2265fa6ad51644"
    };

    const BACKUP_SNAPSHOT_KEY = 'dolphin_meds_recovery_snapshot_v1';

    const APP_STATE = {
      auth: null,
      db: null,
      user: null,
      profile: null,
      activeUnit: 'ALL',
      route: 'dashboard',
      settings: {
        academyName: "Dolphin Med's",
        unitName: "Unidade Principal",
        logoDataUrl: '',
        country: 'Brasil'
      },
      units: [],
      professionals: [],
      students: [],
      assessments: [],
      anatomySex: 'M',
      anatomyRegion: 'abdomen',
      selectedEvalStudentId: null,
      selectedHistoryStudentId: null,
      charts: {}
    };

    /* ========================================================================
       2. GUIA VISUAL ANATÔMICO (MASCULINO E FEMININO)
       ======================================================================== */
    const ANATOMY_REGIONS = {
      neck: {
        id: 'neck',
        name: 'Pescoço',
        tag: 'Marinha Americana (US Navy) — Homens e Mulheres',
        placement: 'Posicione a fita logo abaixo da proeminência laríngea (pomo de Adão nos homens) ou no terço médio cervical, mantendo plano horizontal sem inclinar.',
        posture: 'Em pé, postura ereta e natural, olhar voltado para frente, ombros relaxados e braços soltos ao longo do corpo.',
        howToMeasure: [
          'Envolva o pescoço com a fita métrica logo abaixo da laringe.',
          'Garanta que a fita não suba na parte posterior da nuca.',
          'Efetue a leitura em centímetros com casa decimal (ex: 38,5 cm).'
        ],
        avoidErrors: [
          'Evite projetar o queixo para frente ou contrair o pescoço.',
          'Não comprima excessivamente a pele.'
        ],
        posM: { x: 150, y: 84, x1: 134, x2: 166 },
        posF: { x: 150, y: 82, x1: 137, x2: 163 }
      },
      chest: {
        id: 'chest',
        name: 'Tórax',
        tag: 'Perimetria Torácica',
        placement: 'Nos homens, sobre a linha mamilar. Nas mulheres, na altura axilar superior, logo acima do tecido mamário.',
        posture: 'Em pé, pés afastados na largura dos ombros, braços relaxados ao lado do tronco.',
        howToMeasure: [
          'Passe a fita horizontalmente ao redor do tórax.',
          'Peça respiração tranquila e faça a leitura ao final de uma expiração normal.',
          'Registre o valor em centímetros (ex: 98,0 cm).'
        ],
        avoidErrors: [
          'Não pedir inspiração profunda ou expansão forçada do tórax.',
          'Verifique se a fita está nivelada nas costas.'
        ],
        posM: { x: 150, y: 128, x1: 112, x2: 188 },
        posF: { x: 150, y: 124, x1: 118, x2: 182 }
      },
      waist: {
        id: 'waist',
        name: 'Cintura',
        tag: 'Marinha Americana (US Navy) — Mulheres',
        placement: 'Na menor circunferência do tronco, entre a última costela e a crista ilíaca (geralmente acima do umbigo).',
        posture: 'Em pé, abdômen relaxado, respiração normal.',
        howToMeasure: [
          'Identifique o ponto mais estreito lateralmente ao tronco.',
          'Mantenha a fita paralela ao solo sem apertar.',
          'Realize a leitura após expiração normal (ex: 72,5 cm).'
        ],
        avoidErrors: [
          'Não confundir cintura (menor perímetro) com abdômen (linha do umbigo).',
          'Não solicitar que o avaliado "murchar" a barriga.'
        ],
        posM: { x: 150, y: 162, x1: 119, x2: 181 },
        posF: { x: 150, y: 158, x1: 123, x2: 177 }
      },
      abdomen: {
        id: 'abdomen',
        name: 'Abdômen',
        tag: 'Marinha Americana (US Navy) — Homens',
        placement: 'Diretamente sobre a cicatriz umbilical (umbigo), em plano horizontal paralelo ao chão.',
        posture: 'Em pé, relaxado, peso distribuído igualmente nos dois pés.',
        howToMeasure: [
          'Localize o centro do umbigo.',
          'Posicione a fita ao redor da cintura passando exatamente sobre o umbigo.',
          'Leia o valor ao final de uma expiração normal (ex: 84,5 cm).'
        ],
        avoidErrors: [
          'Não deixe a fita escorregar para baixo na região lombar.',
          'Evite pressionar a fita contra a pele.'
        ],
        posM: { x: 150, y: 182, x1: 117, x2: 183 },
        posF: { x: 150, y: 178, x1: 118, x2: 182 }
      },
      hip: {
        id: 'hip',
        name: 'Quadril',
        tag: 'Marinha Americana (US Navy) — Mulheres',
        placement: 'No ponto de maior projeção posterior dos glúteos, mantendo a fita perfeitamente horizontal.',
        posture: 'Em pé, pés unidos, musculatura relaxada, avaliador em visão lateral.',
        howToMeasure: [
          'Observe lateralmente a maior saliência glútea.',
          'Envolva o quadril mantendo a fita nivelada em toda a volta.',
          'Registre em centímetros (ex: 99,0 cm).'
        ],
        avoidErrors: [
          'Não medir com os pés muito afastados.',
          'Evite roupas volumosas sobre o quadril.'
        ],
        posM: { x: 150, y: 208, x1: 114, x2: 186 },
        posF: { x: 150, y: 206, x1: 110, x2: 190 }
      },
      arms: {
        id: 'arms',
        name: 'Braços',
        tag: 'Braço Direito e Esquerdo',
        placement: 'No ponto médio entre o acrômio (ombro) e o olécrano (cotovelo), perpendicular ao eixo do braço.',
        posture: 'Em pé, braços relaxados ao longo do corpo (ou no mesmo padrão adotado em todas as avaliações).',
        howToMeasure: [
          'Meça o ponto médio entre ombro e cotovelo.',
          'Passe a fita ao redor do braço sem comprimir.',
          'Meça separadamente Braço Direito e Braço Esquerdo.'
        ],
        avoidErrors: [
          'Não inclinar a fita na diagonal.',
          'Manter consistência entre avaliações.'
        ],
        posM: { x: 95, y: 148, x1: 84, x2: 106 },
        posF: { x: 100, y: 146, x1: 90, x2: 110 }
      },
      thighs: {
        id: 'thighs',
        name: 'Coxas',
        tag: 'Coxa Direita e Esquerda',
        placement: 'No ponto médio entre a prega inguinal e a borda superior da patela (ou na região medial/proximal padronizada).',
        posture: 'Em pé, pés levemente afastados, peso distribuído igualmente nas duas pernas.',
        howToMeasure: [
          'Localize o ponto médio da coxa.',
          'Posicione a fita horizontalmente ao redor da coxa.',
          'Meça Coxa Direita e Coxa Esquerda separadamente.'
        ],
        avoidErrors: [
          'Não apoiar todo o peso em apenas uma perna.',
          'Evitar apertar a fita sobre a pele.'
        ],
        posM: { x: 131, y: 256, x1: 115, x2: 147 },
        posF: { x: 131, y: 254, x1: 114, x2: 148 }
      },
      calves: {
        id: 'calves',
        name: 'Panturrilhas',
        tag: 'Panturrilha Direita e Esquerda',
        placement: 'No maior perímetro do músculo da panturrilha (gastrocnêmio), em plano perpendicular à perna.',
        posture: 'Em pé, pés afastados cerca de 20 cm, calcanhares apoiados no chão.',
        howToMeasure: [
          'Deslize a fita para encontrar a maior circunferência da panturrilha.',
          'Mantenha a fita reta ao redor da perna.',
          'Meça Panturrilha Direita e Esquerda.'
        ],
        avoidErrors: [
          'Não deixar o avaliado ficar na ponta dos pés.',
          'Não comprimir o tecido muscular.'
        ],
        posM: { x: 131, y: 332, x1: 120, x2: 142 },
        posF: { x: 131, y: 330, x1: 121, x2: 141 }
      }
    };

    /* ========================================================================
       3. UTILITÁRIOS (FORMATO BRASILEIRO DD/MM/AAAA E VÍRGULA DECIMAL)
       ======================================================================== */
    function toast(msg, type = 'info') {
      const box = document.getElementById('toast-container');
      const el = document.createElement('div');
      const map = {
        success: 'border-emerald-500 bg-zinc-900 text-white',
        error: 'border-red-500 bg-zinc-900 text-white',
        warning: 'border-brand-yellow bg-zinc-900 text-white',
        info: 'border-zinc-600 bg-zinc-900 text-white'
      };
      const icons = {
        success: '<i class="fa-solid fa-circle-check text-emerald-400"></i>',
        error: '<i class="fa-solid fa-circle-xmark text-red-400"></i>',
        warning: '<i class="fa-solid fa-triangle-exclamation text-brand-yellow"></i>',
        info: '<i class="fa-solid fa-circle-info text-brand-yellow"></i>'
      };
      el.className = `pointer-events-auto border-l-4 ${map[type] || map.info} rounded-xl p-3.5 shadow-2xl flex items-center gap-3 text-xs sm:text-sm animate-fade-in`;
      el.innerHTML = `<span class="text-base">${icons[type] || icons.info}</span><span class="flex-1 font-medium">${msg}</span>`;
      box.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s';
        setTimeout(() => el.remove(), 260);
      }, 3800);
    }

    function confirmDialog(title, msg) {
      return new Promise((resolve) => {
        const modal = document.getElementById('confirm-modal');
        document.getElementById('confirm-title').textContent = title;
        document.getElementById('confirm-msg').textContent = msg;
        modal.classList.remove('hidden');
        const okBtn = document.getElementById('confirm-ok');
        const cancelBtn = document.getElementById('confirm-cancel');
        const done = (val) => {
          modal.classList.add('hidden');
          okBtn.onclick = null;
          cancelBtn.onclick = null;
          resolve(val);
        };
        okBtn.onclick = () => done(true);
        cancelBtn.onclick = () => done(false);
      });
    }

    function parseNumBR(raw) {
      if (raw === null || raw === undefined || String(raw).trim() === '') return null;
      if (typeof raw === 'number') return Number.isFinite(raw) ? raw : null;
      const n = parseFloat(String(raw).trim().replace(/\s+/g, '').replace(',', '.'));
      return Number.isFinite(n) ? n : null;
    }

    function fmtNumBR(val, decimals = 1, fallback = 'Não informado') {
      if (val === null || val === undefined || val === '' || !Number.isFinite(Number(val))) return fallback;
      return Number(val).toLocaleString('pt-BR', {
        minimumFractionDigits: decimals,
        maximumFractionDigits: decimals
      });
    }

    function fmtDateBR(iso) {
      if (!iso) return 'Não informado';
      if (iso.includes('/')) return iso;
      const parts = iso.split('T')[0].split('-');
      if (parts.length !== 3) return iso;
      return `${parts[2]}/${parts[1]}/${parts[0]}`;
    }

    function todayISO() {
      const d = new Date();
      const local = new Date(d.getTime() - d.getTimezoneOffset() * 60000);
      return local.toISOString().split('T')[0];
    }

    function calcAge(birthISO, refISO = null) {
      if (!birthISO) return null;
      const b = new Date(birthISO + 'T00:00:00');
      const r = refISO ? new Date(refISO + 'T00:00:00') : new Date();
      if (isNaN(b.getTime())) return null;
      let age = r.getFullYear() - b.getFullYear();
      const m = r.getMonth() - b.getMonth();
      if (m < 0 || (m === 0 && r.getDate() < b.getDate())) age--;
      return age >= 0 ? age : null;
    }

    function esc(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    /* ========================================================================
       4. AUTENTICAÇÃO GOOGLE REAL (FIREBASE AUTH) & AUTORIZAÇÃO FIRESTORE
       ======================================================================== */
    function setAuthBanner(mode, title, desc) {
      const icon = document.getElementById('auth-status-icon');
      document.getElementById('auth-status-title').textContent = title;
      document.getElementById('auth-status-desc').textContent = desc;
      if (mode === 'ok') {
        icon.className = 'fa-solid fa-circle-check text-emerald-400 text-base mt-0.5';
      } else if (mode === 'err') {
        icon.className = 'fa-solid fa-circle-exclamation text-red-400 text-base mt-0.5';
      } else {
        icon.className = 'fa-solid fa-circle-notch fa-spin text-brand-yellow text-base mt-0.5';
      }
    }

    function initDolphinFirebase() {
      try {
        // Initialize Firebase
        const app = !firebase.apps.length
          ? firebase.initializeApp(firebaseConfig)
          : firebase.app();
        APP_STATE.app = app;
        APP_STATE.auth = firebase.auth(app);
        APP_STATE.db = firebase.firestore(app);
        APP_STATE.db.enablePersistence({ synchronizeTabs: true }).catch(() => {});

        setAuthBanner('ok', 'Firebase Conectado (dolphin-med-s)', 'Faça login com sua conta Google autorizada para acessar.');

        APP_STATE.auth.onAuthStateChanged(async (user) => {
          if (user) {
            await authorizeAndEnter(user);
          } else {
            APP_STATE.user = null;
            APP_STATE.profile = null;
            document.getElementById('app-shell').classList.add('hidden');
            document.getElementById('auth-screen').classList.remove('hidden');
          }
        });
      } catch (err) {
        console.error(err);
        setAuthBanner('err', 'Erro ao iniciar Firebase', err.message);
      }
    }

    async function signInWithGoogle() {
      document.getElementById('access-denied-panel').classList.add('hidden');
      const provider = new firebase.auth.GoogleAuthProvider();
      provider.setCustomParameters({ prompt: 'select_account' });
      try {
        await APP_STATE.auth.setPersistence(firebase.auth.Auth.Persistence.LOCAL);
        await APP_STATE.auth.signInWithPopup(provider);
      } catch (err) {
        console.error(err);
        let msg = err.message;
        if (err.code === 'auth/unauthorized-domain') {
          msg = 'Domínio não autorizado no Firebase Authentication (Settings > Authorized domains).';
        }
        toast(msg, 'error');
      }
    }

    async function signOutGoogle() {
      if (APP_STATE.auth) {
        await APP_STATE.auth.signOut();
      }
      document.getElementById('access-denied-panel').classList.add('hidden');
      toast('Sessão encerrada.', 'info');
    }

    async function authorizeAndEnter(user) {
      APP_STATE.user = user;
      const emailKey = user.email.toLowerCase().trim();
      setAuthBanner('loading', 'Verificando permissões...', `Validando ${emailKey} na Dolphin Med's`);

      try {
        const profRef = APP_STATE.db.collection('professionals').doc(emailKey);
        const snap = await profRef.get();

        if (!snap.exists) {
          const existingAny = await APP_STATE.db.collection('professionals').limit(1).get();
          if (existingAny.empty) {
            // Primeiro profissional a autenticar torna-se o Administrador Principal
            const bootstrapAdmin = {
              name: user.displayName || 'Administrador Dolphin Med\'s',
              email: emailKey,
              phone: '',
              roleTitle: 'Administrador Principal',
              role: 'admin',
              wing: 'ambas',
              unitId: 'ALL',
              status: 'ativo',
              photoURL: user.photoURL || '',
              createdAt: new Date().toISOString()
            };
            await profRef.set(bootstrapAdmin);
            APP_STATE.profile = bootstrapAdmin;
            toast('Conta configurada como Administrador Principal da Dolphin Med\'s.', 'success');
          } else {
            document.getElementById('access-denied-text').textContent =
              `O e-mail ${emailKey} não está autorizado. Peça ao Administrador para cadastrar seu e-mail Google em Gerenciar Profissionais.`;
            document.getElementById('access-denied-panel').classList.remove('hidden');
            setAuthBanner('err', 'Acesso Não Autorizado', `${emailKey} sem permissão.`);
            return;
          }
        } else {
          const pData = snap.data();
          if (pData.status !== 'ativo') {
            document.getElementById('access-denied-text').textContent =
              `O acesso de ${emailKey} está INATIVO. Entre em contato com o Administrador.`;
            document.getElementById('access-denied-panel').classList.remove('hidden');
            setAuthBanner('err', 'Profissional Inativo', 'Acesso bloqueado.');
            return;
          }
          if (user.photoURL && pData.photoURL !== user.photoURL) {
            await profRef.update({ photoURL: user.photoURL });
            pData.photoURL = user.photoURL;
          }
          APP_STATE.profile = pData;
        }

        await loadCloudWorkspace();
        applyWorkspaceChrome();
        document.getElementById('auth-screen').classList.add('hidden');
        document.getElementById('app-shell').classList.remove('hidden');
        navigate('dashboard');
      } catch (err) {
        console.error(err);
        setAuthBanner('err', 'Erro de Acesso ao Firestore', err.message);
        toast('Erro ao validar permissão: ' + err.message, 'error');
      }
    }

    /* ========================================================================
       5. CARREGAMENTO DE DADOS FIRESTORE & SNAPSHOT DE RECUPERAÇÃO
       ======================================================================== */
    async function loadCloudWorkspace() {
      const db = APP_STATE.db;
      const prof = APP_STATE.profile;
      const isAdmin = prof.role === 'admin';

      const setSnap = await db.collection('settings').doc('dolphin_meds').get();
      if (setSnap.exists) {
        APP_STATE.settings = { ...APP_STATE.settings, ...setSnap.data() };
      } else {
        APP_STATE.settings.academyName = "Dolphin Med's";
      }

      const uSnap = await db.collection('units').get();
      APP_STATE.units = uSnap.docs.map(d => ({ id: d.id, ...d.data() }));
      if (APP_STATE.units.length === 0 && isAdmin) {
        const defaultUnit = {
          name: "Unidade Sede Dolphin Med's",
          address: '',
          city: '',
          state: '',
          country: 'Brasil',
          phone: '',
          createdAt: new Date().toISOString()
        };
        const uRef = await db.collection('units').add(defaultUnit);
        APP_STATE.units.push({ id: uRef.id, ...defaultUnit });
      }

      if (!isAdmin && prof.unitId && prof.unitId !== 'ALL') {
        APP_STATE.activeUnit = prof.unitId;
      } else {
        APP_STATE.activeUnit = APP_STATE.units.length === 1 ? APP_STATE.units[0].id : 'ALL';
      }

      const pSnap = await db.collection('professionals').get();
      APP_STATE.professionals = pSnap.docs.map(d => ({ id: d.id, ...d.data() }));

      if (isAdmin || prof.wing === 'ambas') {
        const sSnap = await db.collection('students').get();
        APP_STATE.students = sSnap.docs.map(d => ({ id: d.id, ...d.data() }));
        const aSnap = await db.collection('assessments').get();
        APP_STATE.assessments = aSnap.docs.map(d => ({ id: d.id, ...d.data() }));
      } else {
        const sSnap = await db.collection('students').where('wing', '==', prof.wing).get();
        APP_STATE.students = sSnap.docs.map(d => ({ id: d.id, ...d.data() }));
        const aSnap = await db.collection('assessments').where('wing', '==', prof.wing).get();
        APP_STATE.assessments = aSnap.docs.map(d => ({ id: d.id, ...d.data() }));
      }

      APP_STATE.students.sort((a, b) => (a.name || '').localeCompare(b.name || ''));
      APP_STATE.assessments.sort((a, b) => (b.date || '').localeCompare(a.date || ''));

      saveLocalRecoverySnapshot();
    }

    function saveLocalRecoverySnapshot() {
      try {
        localStorage.setItem(BACKUP_SNAPSHOT_KEY, JSON.stringify({
          savedAt: new Date().toISOString(),
          settings: APP_STATE.settings,
          units: APP_STATE.units,
          professionals: APP_STATE.professionals,
          students: APP_STATE.students,
          assessments: APP_STATE.assessments
        }));
      } catch (_) {}
    }

    function applyWorkspaceChrome() {
      const prof = APP_STATE.profile;
      const isAdmin = prof.role === 'admin';

      document.getElementById('profile-avatar').src =
        APP_STATE.user.photoURL || prof.photoURL || 'https://placehold.co/80x80/FACC15/09090B?text=D';
      document.getElementById('profile-name').textContent = prof.name || APP_STATE.user.displayName;
      const wingLabel = prof.wing === 'ambas' ? 'Ambas as Alas' : (prof.wing === 'masculina' ? 'Ala Masculina' : 'Ala Feminina');
      document.getElementById('profile-role').textContent = isAdmin ? 'Administrador Principal' : `${prof.roleTitle || 'Profissional'} • ${wingLabel}`;

      const brandName = APP_STATE.settings.academyName || "Dolphin Med's";
      document.getElementById('sidebar-brand-name').textContent = brandName;

      const logoImg = document.getElementById('brand-logo-img');
      const logoFallback = document.getElementById('brand-logo-fallback');
      if (APP_STATE.settings.logoDataUrl) {
        logoImg.src = APP_STATE.settings.logoDataUrl;
        logoImg.classList.remove('hidden');
        logoFallback.classList.add('hidden');
      } else {
        logoImg.classList.add('hidden');
        logoFallback.classList.remove('hidden');
      }

      const mMenu = document.getElementById('menu-wing-m');
      const fMenu = document.getElementById('menu-wing-f');
      const admMenu = document.getElementById('menu-admin');

      if (isAdmin || prof.wing === 'ambas') {
        mMenu.classList.remove('hidden');
        fMenu.classList.remove('hidden');
      } else if (prof.wing === 'masculina') {
        mMenu.classList.remove('hidden');
        fMenu.classList.add('hidden');
      } else {
        mMenu.classList.add('hidden');
        fMenu.classList.remove('hidden');
      }

      admMenu.classList.toggle('hidden', !isAdmin);
      renderUnitDropdown();
    }

    function renderUnitDropdown() {
      const sel = document.getElementById('header-unit-select');
      const prof = APP_STATE.profile;
      const isAdmin = prof.role === 'admin';
      const lockedUnit = (!isAdmin && prof.unitId && prof.unitId !== 'ALL') ? prof.unitId : null;

      let opts = '';
      if (!lockedUnit) {
        opts += `<option value="ALL" class="bg-zinc-900 text-white">Todas as Unidades (${APP_STATE.units.length})</option>`;
      }
      APP_STATE.units.forEach(u => {
        if (lockedUnit && u.id !== lockedUnit) return;
        opts += `<option value="${u.id}" class="bg-zinc-900 text-white">${esc(u.name)}</option>`;
      });
      sel.innerHTML = opts;
      sel.value = APP_STATE.activeUnit;
      updateActiveUnitLabel();
    }

    function updateActiveUnitLabel() {
      const u = APP_STATE.units.find(x => x.id === APP_STATE.activeUnit);
      document.getElementById('sidebar-active-unit').textContent = u ? u.name : 'Todas as Unidades';
    }

    function switchActiveUnit(unitId) {
      APP_STATE.activeUnit = unitId;
      updateActiveUnitLabel();
      navigate(APP_STATE.route);
    }

    function getStudents(wing = null) {
      return APP_STATE.students.filter(s => {
        const wOk = wing ? s.wing === wing : true;
        const uOk = APP_STATE.activeUnit === 'ALL' ? true : s.unitId === APP_STATE.activeUnit;
        return wOk && uOk;
      });
    }

    function getAssessments(wing = null) {
      return APP_STATE.assessments.filter(a => {
        const wOk = wing ? a.wing === wing : true;
        const uOk = APP_STATE.activeUnit === 'ALL' ? true : a.unitId === APP_STATE.activeUnit;
        return wOk && uOk;
      });
    }

    /* ========================================================================
       6. ROTEAMENTO E NAVEGAÇÃO
       ======================================================================== */
    function toggleSidebar(open) {
      document.getElementById('sidebar').classList.toggle('-translate-x-full', !open);
      document.getElementById('sidebar-overlay').classList.toggle('hidden', !open);
    }

    function routeAllowed(r) {
      const prof = APP_STATE.profile;
      if (!prof) return false;
      if (prof.role === 'admin') return true;
      if (['professionals', 'units', 'settings'].includes(r)) return false;
      if (r.endsWith('-M') && prof.wing === 'feminina') return false;
      if (r.endsWith('-F') && prof.wing === 'masculina') return false;
      return true;
    }

    function navigate(r, params = {}) {
      if (!routeAllowed(r)) {
        toast('Acesso não autorizado para esta seção.', 'error');
        return;
      }
      APP_STATE.route = r;
      toggleSidebar(false);

      document.querySelectorAll('.route-btn').forEach(btn => {
        const active = btn.dataset.route === r;
        btn.classList.toggle('bg-brand-yellow', active);
        btn.classList.toggle('text-black', active);
        btn.classList.toggle('font-extrabold', active);
        btn.classList.toggle('text-zinc-300', !active);
        btn.classList.toggle('hover:bg-zinc-800/80', !active);
      });

      Object.values(APP_STATE.charts).forEach(ch => { if (ch && ch.destroy) ch.destroy(); });
      APP_STATE.charts = {};

      const titleEl = document.getElementById('header-title');
      const subEl = document.getElementById('header-subtitle');
      const target = document.getElementById('view-container');

      switch (r) {
        case 'dashboard':
          titleEl.textContent = 'Painel Principal';
          subEl.textContent = "Dolphin Med's — Visão geral de alunos, avaliações e reavaliações";
          renderDashboard(target);
          break;
        case 'anatomy':
          titleEl.textContent = 'Guia Visual Anatômico';
          subEl.textContent = 'Pontos de medição corporal com postura e prevenção de erros';
          renderAnatomy(target, false);
          break;
        case 'students-M':
          titleEl.textContent = 'Ala Masculina — Cadastro de Alunos';
          subEl.textContent = 'Gerenciamento de alunos (sexo masculino)';
          renderStudents(target, 'masculina');
          break;
        case 'students-F':
          titleEl.textContent = 'Ala Feminina — Cadastro de Alunas';
          subEl.textContent = 'Gerenciamento de alunas (sexo feminino)';
          renderStudents(target, 'feminina');
          break;
        case 'eval-M':
          titleEl.textContent = 'Ala Masculina — Ficha Antropométrica';
          subEl.textContent = 'Cálculo automático de IMC e % Gordura (Marinha Americana / Dobras)';
          if (params.studentId) APP_STATE.selectedEvalStudentId = params.studentId;
          renderEvaluation(target, 'masculina');
          break;
        case 'eval-F':
          titleEl.textContent = 'Ala Feminina — Ficha Antropométrica';
          subEl.textContent = 'Cálculo automático de IMC e % Gordura (Marinha Americana / Dobras)';
          if (params.studentId) APP_STATE.selectedEvalStudentId = params.studentId;
          renderEvaluation(target, 'feminina');
          break;
        case 'history-M':
          titleEl.textContent = 'Ala Masculina — Histórico & Comparação';
          subEl.textContent = 'Avaliações anteriores, comparativo e impressão A4';
          if (params.studentId) APP_STATE.selectedHistoryStudentId = params.studentId;
          renderHistory(target, 'masculina', params.assessmentId || null);
          break;
        case 'history-F':
          titleEl.textContent = 'Ala Feminina — Histórico & Comparação';
          subEl.textContent = 'Avaliações anteriores, comparativo e impressão A4';
          if (params.studentId) APP_STATE.selectedHistoryStudentId = params.studentId;
          renderHistory(target, 'feminina', params.assessmentId || null);
          break;
        case 'professionals':
          titleEl.textContent = 'Gerenciar Profissionais';
          subEl.textContent = 'Contas Google autorizadas, funções, alas e unidades';
          renderProfessionals(target);
          break;
        case 'units':
          titleEl.textContent = 'Unidades da Academia';
          subEl.textContent = "Cadastro de unidades da Dolphin Med's";
          renderUnits(target);
          break;
        case 'settings':
          titleEl.textContent = 'Configurações & Backup';
          subEl.textContent = "Dados institucionais, logotipo, exportação e restauração";
          renderSettings(target);
          break;
      }
    }

    /* ========================================================================
       7. PAINEL PRINCIPAL (DASHBOARD)
       ======================================================================== */
    function renderDashboard(el) {
      const prof = APP_STATE.profile;
      const isAdmin = prof.role === 'admin';
      const allStudents = getStudents();
      const maleStudents = getStudents('masculina');
      const femaleStudents = getStudents('feminina');
      const allAssessments = getAssessments();

      const now = new Date();
      const upcomingReevals = [];
      allStudents.forEach(st => {
        const list = allAssessments.filter(a => a.studentId === st.id);
        if (list.length > 0) {
          const last = new Date(list[0].date + 'T00:00:00');
          const diffDays = Math.floor((now - last) / 86400000);
          if (diffDays >= 30) {
            upcomingReevals.push({ student: st, date: list[0].date, days: diffDays });
          }
        }
      });
      upcomingReevals.sort((a, b) => b.days - a.days);

      const canM = isAdmin || prof.wing === 'ambas' || prof.wing === 'masculina';
      const canF = isAdmin || prof.wing === 'ambas' || prof.wing === 'feminina';

      el.innerHTML = `
        <div class="animate-fade-in space-y-6">
          <!-- Atalhos Rápidos -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
            ${canM ? `
              <button onclick="navigate('eval-M')" class="p-4 rounded-2xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold flex items-center justify-between shadow-lg transition text-left">
                <div>
                  <span class="text-[11px] uppercase tracking-wider opacity-80 block">Ala Masculina</span>
                  <span class="text-sm sm:text-base">Nova Avaliação (M)</span>
                </div>
                <i class="fa-solid fa-plus-circle text-2xl"></i>
              </button>
            ` : ''}
            ${canF ? `
              <button onclick="navigate('eval-F')" class="p-4 rounded-2xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold flex items-center justify-between shadow-lg transition text-left">
                <div>
                  <span class="text-[11px] uppercase tracking-wider opacity-80 block">Ala Feminina</span>
                  <span class="text-sm sm:text-base">Nova Avaliação (F)</span>
                </div>
                <i class="fa-solid fa-plus-circle text-2xl"></i>
              </button>
            ` : ''}
            <button onclick="navigate('anatomy')" class="p-4 rounded-2xl bg-brand-card hover:border-brand-yellow/60 border border-brand-border text-white font-bold flex items-center justify-between transition text-left">
              <div>
                <span class="text-[11px] text-brand-yellow uppercase tracking-wider block">Aprendizagem</span>
                <span class="text-sm sm:text-base">Guia Anatômico</span>
              </div>
              <i class="fa-solid fa-person-rays text-2xl text-brand-yellow"></i>
            </button>
            ${isAdmin ? `
              <button onclick="navigate('professionals')" class="p-4 rounded-2xl bg-brand-card hover:border-brand-yellow/60 border border-brand-border text-white font-bold flex items-center justify-between transition text-left">
                <div>
                  <span class="text-[11px] text-brand-muted uppercase tracking-wider block">Equipe</span>
                  <span class="text-sm sm:text-base">Profissionais (${APP_STATE.professionals.length})</span>
                </div>
                <i class="fa-solid fa-user-shield text-2xl text-brand-yellow"></i>
              </button>
            ` : ''}
          </div>

          <!-- KPIs -->
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
            <div class="bg-brand-card border border-brand-border rounded-2xl p-4 sm:p-5">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs text-brand-muted font-semibold">Total de Alunos(as)</span>
                <span class="w-8 h-8 rounded-lg bg-brand-yellow/15 text-brand-yellow flex items-center justify-center"><i class="fa-solid fa-users"></i></span>
              </div>
              <p class="text-2xl sm:text-3xl font-black text-white">${allStudents.length}</p>
              <p class="text-[11px] text-zinc-400 mt-1">${APP_STATE.units.length} unidade(s) cadastrada(s)</p>
            </div>

            <div class="bg-brand-card border border-brand-border rounded-2xl p-4 sm:p-5">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs text-brand-muted font-semibold">Alunos (Masculino)</span>
                <span class="w-8 h-8 rounded-lg bg-zinc-800 text-brand-yellow flex items-center justify-center"><i class="fa-solid fa-mars"></i></span>
              </div>
              <p class="text-2xl sm:text-3xl font-black text-white">${canM ? maleStudents.length : '—'}</p>
              <p class="text-[11px] text-zinc-400 mt-1">Ala Masculina</p>
            </div>

            <div class="bg-brand-card border border-brand-border rounded-2xl p-4 sm:p-5">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs text-brand-muted font-semibold">Alunas (Feminino)</span>
                <span class="w-8 h-8 rounded-lg bg-zinc-800 text-brand-yellow flex items-center justify-center"><i class="fa-solid fa-venus"></i></span>
              </div>
              <p class="text-2xl sm:text-3xl font-black text-white">${canF ? femaleStudents.length : '—'}</p>
              <p class="text-[11px] text-zinc-400 mt-1">Ala Feminina</p>
            </div>

            <div class="bg-brand-card border border-brand-border rounded-2xl p-4 sm:p-5">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs text-brand-muted font-semibold">Avaliações Realizadas</span>
                <span class="w-8 h-8 rounded-lg bg-brand-yellow/15 text-brand-yellow flex items-center justify-center"><i class="fa-solid fa-file-medical"></i></span>
              </div>
              <p class="text-2xl sm:text-3xl font-black text-brand-yellow">${allAssessments.length}</p>
              <p class="text-[11px] text-zinc-400 mt-1">${APP_STATE.professionals.length} profissional(is)</p>
            </div>
          </div>

          <!-- Avaliações Recentes e Reavaliações -->
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="bg-brand-card border border-brand-border rounded-2xl p-5">
              <h3 class="font-bold text-base text-white flex items-center gap-2 mb-4">
                <i class="fa-solid fa-clock-rotate-left text-brand-yellow"></i> Avaliações Recentes
              </h3>
              ${allAssessments.length === 0 ? `
                <p class="text-sm text-brand-muted py-8 text-center">Nenhuma avaliação registrada até o momento.</p>
              ` : `
                <div class="space-y-2.5">
                  ${allAssessments.slice(0, 6).map(a => {
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-brand-border pb-4">
              <div>
                <span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-brand-yellow text-black">${ord}ª Avaliação • ${fmtDateBR(a.date)}</span>
                <h3 class="text-lg font-extrabold text-white mt-1.5">${esc(a.studentName)}</h3>
                <p class="text-xs text-brand-muted">Unidade: ${esc(a.unitName || APP_STATE.settings.unitName || "Dolphin Med's")} • Responsável: ${esc(a.professionalName)}</p>
              </div>
              <div class="flex items-center gap-2">
                            <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-brand-yellow/15 text-brand-yellow uppercase">${a.wing === 'masculina' ? 'Masc' : 'Fem'}</span>
                            <p class="font-bold text-sm text-white truncate">${esc(a.studentName)}</p>
                          </div>
                          <p class="text-xs text-brand-muted mt-0.5">
                            ${fmtDateBR(a.date)} • IMC: <strong class="text-white">${fmtNumBR(a.imc, 2)}</strong>
                            ${a.bodyFat != null ? ` • %GC: <strong class="text-brand-yellow">${fmtNumBR(a.bodyFat, 1)}%</strong>` : ''}
                          </p>
                        </div>
                        <i class="fa-solid fa-chevron-right text-zinc-500 text-xs"></i>
                      </div>
                    `;
                  }).join('')}
                </div>
              `}
            </div>

            <div class="bg-brand-card border border-brand-border rounded-2xl p-5">
              <div class="flex items-center justify-between mb-4">
                <h3 class="font-bold text-base text-white flex items-center gap-2">
                  <i class="fa-solid fa-calendar-check text-brand-yellow"></i> Próximas Reavaliações (+30 dias)
                </h3>
                <span class="text-xs px-2.5 py-0.5 rounded-full bg-brand-yellow/15 text-brand-yellow font-bold">${upcomingReevals.length}</span>
              </div>
              ${upcomingReevals.length === 0 ? `
                <p class="text-sm text-brand-muted py-8 text-center">Nenhuma reavaliação pendente acima de 30 dias.</p>
              ` : `
                <div class="space-y-2.5">
                  ${upcomingReevals.slice(0, 6).map(item => {
                    const eRoute = item.student.wing === 'masculina' ? 'eval-M' : 'eval-F';
                    return `
                      <div class="p-3 rounded-xl bg-brand-surface border border-brand-border flex items-center justify-between gap-3">
                        <div class="min-w-0">
                          <p class="font-bold text-sm text-white truncate">${esc(item.student.name)}</p>
                          <p class="text-xs text-brand-muted">Última: ${fmtDateBR(item.date)} (<span class="text-brand-yellow font-semibold">${item.days} dias</span>)</p>
                        </div>
                        <button onclick="navigate('${eRoute}', { studentId: '${item.student.id}' })" class="px-3 py-1.5 rounded-lg bg-brand-yellow hover:bg-brand-yellowHover text-black font-bold text-xs shrink-0">
                          Avaliar
                        </button>
                      </div>
                    `;
                  }).join('')}
                </div>
              `}
            </div>
          </div>
        </div>
      `;
    }

    /* ========================================================================
       8. GUIA VISUAL ANATÔMICO INTERATIVO
       ======================================================================== */
    function renderAnatomy(container, isModal = false) {
      const sex = APP_STATE.anatomySex;
      const regKey = APP_STATE.anatomyRegion;
      const reg = ANATOMY_REGIONS[regKey] || ANATOMY_REGIONS.abdomen;

      container.innerHTML = `
        <div class="animate-fade-in space-y-5">
          <div class="bg-brand-card border border-brand-border rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <h3 class="font-bold text-sm sm:text-base text-white">Guia Interativo de Medições Corporais</h3>
              <p class="text-xs text-brand-muted">Clique nos marcadores sobre a silhueta ou escolha uma região para ver detalhes.</p>
            </div>
            <div class="flex rounded-xl bg-black p-1 border border-brand-border self-start sm:self-auto">
              <button onclick="setAnatomySex('M', ${isModal})" class="px-4 py-2 rounded-lg text-xs sm:text-sm font-bold flex items-center gap-2 ${sex === 'M' ? 'bg-brand-yellow text-black' : 'text-zinc-300'}">
                <i class="fa-solid fa-mars"></i> Masculino
              </button>
              <button onclick="setAnatomySex('F', ${isModal})" class="px-4 py-2 rounded-lg text-xs sm:text-sm font-bold flex items-center gap-2 ${sex === 'F' ? 'bg-brand-yellow text-black' : 'text-zinc-300'}">
                <i class="fa-solid fa-venus"></i> Feminino
              </button>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
            <div class="lg:col-span-5 bg-brand-card border border-brand-border rounded-2xl p-4 flex flex-col items-center">
              <span class="text-[11px] font-bold uppercase tracking-wider text-brand-yellow mb-2">
                ${sex === 'M' ? 'Silhueta Masculina' : 'Silhueta Feminina'} — ${reg.name}
              </span>
              <div class="w-full max-w-[280px] bg-brand-surface border border-zinc-800 rounded-2xl p-3">
                ${renderAnatomySvg(sex, regKey, isModal)}
              </div>
              <div class="flex flex-wrap justify-center gap-1.5 mt-4">
                ${Object.keys(ANATOMY_REGIONS).map(k => {
                  const item = ANATOMY_REGIONS[k];
                  const active = k === regKey;
                  return `<button onclick="setAnatomyRegion('${k}', ${isModal})" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold transition ${active ? 'bg-brand-yellow text-black font-bold' : 'bg-zinc-800 text-zinc-300 hover:bg-zinc-700'}">${item.name}</button>`;
                }).join('')}
              </div>
            </div>

            <div class="lg:col-span-7 bg-brand-card border border-brand-border rounded-2xl p-5 sm:p-6 space-y-4">
              <div class="border-b border-brand-border pb-3">
                <span class="inline-block text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-brand-yellow/15 text-brand-yellow mb-1">${reg.tag}</span>
                <h4 class="text-xl font-extrabold text-white">${reg.name}</h4>
              </div>

              <div class="bg-brand-surface border border-brand-border rounded-xl p-3.5 text-sm">
                <p class="text-xs font-bold uppercase text-brand-yellow mb-1">Local Exato da Fita Métrica</p>
                <p class="text-zinc-200 leading-relaxed">${reg.placement}</p>
              </div>

              <div class="bg-brand-surface border border-brand-border rounded-xl p-3.5 text-sm">
                <p class="text-xs font-bold uppercase text-brand-yellow mb-1">Postura do Avaliado(a)</p>
                <p class="text-zinc-200 leading-relaxed">${reg.posture}</p>
              </div>

              <div class="bg-brand-surface border border-brand-border rounded-xl p-3.5 text-sm">
                <p class="text-xs font-bold uppercase text-brand-yellow mb-1.5">Como Realizar a Medição</p>
                <ol class="list-decimal list-inside space-y-1 text-zinc-200">
                  ${reg.howToMeasure.map(s => `<li>${s}</li>`).join('')}
                </ol>
              </div>

              <div class="bg-amber-950/30 border border-brand-yellow/40 rounded-xl p-3.5 text-sm">
                <p class="text-xs font-bold uppercase text-brand-yellow mb-1.5">Cuidados para Evitar Erros</p>
                <ul class="list-disc list-inside space-y-1 text-zinc-200">
                  ${reg.avoidErrors.map(w => `<li>${w}</li>`).join('')}
                </ul>
              </div>
            </div>
          </div>
        </div>
      `;
    }

    function renderAnatomySvg(sex, activeKey, isModal) {
      const isM = sex === 'M';
      const silhouette = isM
        ? `<ellipse cx="150" cy="44" rx="22" ry="27" fill="#27272A" stroke="#71717A" stroke-width="2"/>
           <path d="M135 70 L134 88 L166 88 L165 70 Z" fill="#27272A" stroke="#71717A" stroke-width="2"/>
           <path d="M134 88 C108 92, 90 102, 84 125 L70 196 C68 205, 78 208, 82 198 L99 135 L108 135
                    L114 176 L112 208 L113 280 L118 366 C119 375, 134 375, 136 366 L144 275 L150 225
                    L156 275 L164 366 C166 375, 181 375, 182 366 L187 280 L188 208 L186 176 L192 135
                    L201 135 L218 198 C222 208, 232 205, 230 196 L216 125 C210 102, 192 92, 166 88 Z"
                 fill="#27272A" stroke="#71717A" stroke-width="2" stroke-linejoin="round"/>`
        : `<ellipse cx="150" cy="44" rx="20" ry="25" fill="#27272A" stroke="#71717A" stroke-width="2"/>
           <path d="M139 68 L138 86 L162 86 L161 68 Z" fill="#27272A" stroke="#71717A" stroke-width="2"/>
           <path d="M138 86 C116 90, 100 100, 94 122 L80 192 C78 201, 87 204, 91 194 L105 134 L112 134
                    L122 158 C122 168, 110 190, 110 208 C110 225, 114 252, 117 280 L121 366 C122 374, 135 374, 137 366
                    L145 272 L150 224 L155 272 L163 366 C165 374, 178 374, 179 366 L183 280 C186 252, 190 225, 190 208
                    C190 190, 178 168, 178 158 L188 134 L195 134 L209 194 C213 204, 222 201, 220 192 L206 122
                    C200 100, 184 90, 162 86 Z"
                 fill="#27272A" stroke="#71717A" stroke-width="2" stroke-linejoin="round"/>`;

      const points = Object.keys(ANATOMY_REGIONS).map(k => {
        const item = ANATOMY_REGIONS[k];
        const p = isM ? item.posM : item.posF;
        const on = k === activeKey;
        return `
          <g class="cursor-pointer" onclick="setAnatomyRegion('${k}', ${isModal})">
            <line x1="${p.x1}" y1="${p.y}" x2="${p.x2}" y2="${p.y}" stroke="${on ? '#FACC15' : '#D4D4D8'}" stroke-width="${on ? '3' : '1.8'}" stroke-dasharray="${on ? 'none' : '3 2'}" />
            ${on ? `<circle cx="${p.x}" cy="${p.y}" r="11" fill="none" stroke="#FACC15" stroke-width="2" class="marker-pulse" />` : ''}
            <circle cx="${p.x}" cy="${p.y}" r="${on ? '6.5' : '5'}" fill="${on ? '#FACC15' : '#111113'}" stroke="#FACC15" stroke-width="2" />
          </g>
        `;
      }).join('');

      return `<svg viewBox="40 10 220 380" class="w-full h-auto max-h-[370px] select-none">${silhouette}${points}</svg>`;
    }

    function setAnatomySex(s, isModal) {
      APP_STATE.anatomySex = s;
      renderAnatomy(isModal ? document.getElementById('anatomy-quick-body') : document.getElementById('view-container'), isModal);
    }

    function setAnatomyRegion(r, isModal) {
      APP_STATE.anatomyRegion = r;
      renderAnatomy(isModal ? document.getElementById('anatomy-quick-body') : document.getElementById('view-container'), isModal);
    }

    function openAnatomyModal(sex = 'M', region = 'abdomen') {
      APP_STATE.anatomySex = sex;
      APP_STATE.anatomyRegion = region;
      document.getElementById('anatomy-quick-modal').classList.remove('hidden');
      renderAnatomy(document.getElementById('anatomy-quick-body'), true);
    }

    function closeAnatomyModal() {
      document.getElementById('anatomy-quick-modal').classList.add('hidden');
    }

    /* ========================================================================
       9. CADASTRO DE ALUNOS / ALUNAS (SEPARAÇÃO POR ALA)
       ======================================================================== */
    function renderStudents(el, wing) {
      const isM = wing === 'masculina';
      const singular = isM ? 'Aluno' : 'Aluna';
      const plural = isM ? 'Alunos' : 'Alunas';
      const evalRoute = isM ? 'eval-M' : 'eval-F';
      const histRoute = isM ? 'history-M' : 'history-F';
      const list = getStudents(wing);

      el.innerHTML = `
        <div class="animate-fade-in space-y-6">
          <div class="bg-brand-card border border-brand-border rounded-2xl p-5">
            <div class="flex items-center justify-between mb-4">
              <h3 id="st-form-heading" class="font-bold text-base text-white flex items-center gap-2">
                <i class="fa-solid fa-user-plus text-brand-yellow"></i> Cadastrar ${singular} (${isM ? 'Ala Masculina' : 'Ala Feminina'})
              </h3>
              <button type="button" id="st-cancel-btn" onclick="navigate('${isM ? 'students-M' : 'students-F'}')" class="hidden text-xs px-3 py-1.5 rounded-lg bg-zinc-800 text-zinc-200">
                Cancelar
              </button>
            </div>

            <form onsubmit="saveStudentRecord(event, '${wing}')" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
              <input type="hidden" id="st-id" value="" />
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Nome Completo *</label>
                <input type="text" id="st-name" required class="form-input" placeholder="Nome completo" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Sexo</label>
                <input type="text" readonly value="${isM ? 'Masculino' : 'Feminino'}" class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Data de Nascimento *</label>
                <input type="date" id="st-birth" required class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Telefone</label>
                <input type="tel" id="st-phone" class="form-input" placeholder="(00) 90000-0000" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Unidade *</label>
                <select id="st-unit" required class="form-input">
                  ${APP_STATE.units.map(u => `<option value="${u.id}" ${u.id === APP_STATE.activeUnit ? 'selected' : ''}>${esc(u.name)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Data do Cadastro</label>
                <input type="date" id="st-regdate" value="${todayISO()}" class="form-input" />
              </div>
              <div class="sm:col-span-2 lg:col-span-3 flex justify-end">
                <button type="submit" class="px-6 py-2.5 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-sm">
                  <i class="fa-solid fa-floppy-disk mr-1"></i> Salvar ${singular}
                </button>
              </div>
            </form>
          </div>

          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <h3 class="font-bold text-base text-white">${plural} Cadastrados (${list.length})</h3>
              <div class="relative w-full sm:w-72">
                <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-zinc-500 text-xs"></i>
                <input type="text" id="st-search" oninput="filterStudentsList('${wing}')" placeholder="Pesquisar ${singular.toLowerCase()}..." class="form-input pl-9 text-xs sm:text-sm" />
              </div>
            </div>
            <div id="st-cards" class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
              ${studentCardsMarkup(list, evalRoute, histRoute)}
            </div>
          </div>
        </div>
      `;
    }

    function studentCardsMarkup(list, evalRoute, histRoute) {
      if (!list.length) {
        return `<div class="col-span-full text-center py-8 text-sm text-brand-muted">Nenhum cadastro encontrado.</div>`;
      }
      return list.map(s => {
        const u = APP_STATE.units.find(x => x.id === s.unitId);
        const age = calcAge(s.birthDate);
        const count = APP_STATE.assessments.filter(a => a.studentId === s.id).length;
        return `
          <div class="bg-brand-surface border border-brand-border rounded-2xl p-4 flex flex-col justify-between gap-3">
            <div>
              <div class="flex items-start justify-between gap-2">
                <div>
                  <h4 class="font-bold text-white text-sm sm:text-base">${esc(s.name)}</h4>
                  <p class="text-xs text-brand-muted mt-0.5">
                    Nasc: ${fmtDateBR(s.birthDate)} ${age !== null ? `(${age} anos)` : ''} • Tel: ${s.phone ? esc(s.phone) : 'Não informado'}
                  </p>
                </div>
                <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-lg bg-zinc-800 text-brand-yellow shrink-0">${count} aval.</span>
              </div>
              <p class="text-[11px] text-zinc-400 mt-2">
                <i class="fa-solid fa-building text-brand-yellow mr-1"></i> ${u ? esc(u.name) : 'Unidade'} • Cadastro: ${fmtDateBR(s.createdAt)}
              </p>
            </div>
            <div class="flex flex-wrap gap-2 pt-2 border-t border-brand-border">
              <button onclick="navigate('${evalRoute}', { studentId: '${s.id}' })" class="flex-1 py-2 px-3 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-bold text-xs">
                <i class="fa-solid fa-ruler-combined mr-1"></i> Avaliar
              </button>
              <button onclick="navigate('${histRoute}', { studentId: '${s.id}' })" class="flex-1 py-2 px-3 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white font-semibold text-xs">
                <i class="fa-solid fa-clock-rotate-left text-brand-yellow mr-1"></i> Histórico
              </button>
              <button onclick="startEditStudent('${s.id}')" class="p-2 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-200 text-xs" title="Editar">
                <i class="fa-solid fa-pen"></i>
              </button>
              <button onclick="removeStudent('${s.id}')" class="p-2 rounded-xl bg-zinc-800 hover:bg-red-950 text-red-400 text-xs" title="Excluir">
                <i class="fa-solid fa-trash"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function filterStudentsList(wing) {
      const q = (document.getElementById('st-search').value || '').toLowerCase().trim();
      const isM = wing === 'masculina';
      const filtered = getStudents(wing).filter(s =>
        (s.name || '').toLowerCase().includes(q) || (s.phone || '').toLowerCase().includes(q)
      );
      document.getElementById('st-cards').innerHTML = studentCardsMarkup(filtered, isM ? 'eval-M' : 'eval-F', isM ? 'history-M' : 'history-F');
    }

    async function saveStudentRecord(e, wing) {
      e.preventDefault();
      const id = document.getElementById('st-id').value;
      const payload = {
        name: document.getElementById('st-name').value.trim(),
        sex: wing === 'masculina' ? 'M' : 'F',
        wing,
        birthDate: document.getElementById('st-birth').value,
        phone: document.getElementById('st-phone').value.trim(),
        unitId: document.getElementById('st-unit').value,
        createdAt: document.getElementById('st-regdate').value || todayISO(),
        updatedAt: new Date().toISOString()
      };
      if (!payload.name || !payload.birthDate || !payload.unitId) {
        toast('Preencha nome, data de nascimento e unidade.', 'warning');
        return;
      }
      try {
        if (id) {
          await APP_STATE.db.collection('students').doc(id).update(payload);
          const idx = APP_STATE.students.findIndex(x => x.id === id);
          if (idx >= 0) APP_STATE.students[idx] = { id, ...payload };
          toast('Cadastro atualizado!', 'success');
        } else {
          const ref = await APP_STATE.db.collection('students').add(payload);
          APP_STATE.students.push({ id: ref.id, ...payload });
          APP_STATE.students.sort((a, b) => a.name.localeCompare(b.name));
          toast('Cadastro salvo com sucesso!', 'success');
        }
        saveLocalRecoverySnapshot();
        navigate(wing === 'masculina' ? 'students-M' : 'students-F');
      } catch (err) {
        toast('Erro ao salvar: ' + err.message, 'error');
      }
    }

    function startEditStudent(id) {
      const s = APP_STATE.students.find(x => x.id === id);
      if (!s) return;
      document.getElementById('st-id').value = s.id;
      document.getElementById('st-name').value = s.name;
      document.getElementById('st-birth').value = s.birthDate;
      document.getElementById('st-phone').value = s.phone || '';
      document.getElementById('st-unit').value = s.unitId;
      document.getElementById('st-regdate').value = s.createdAt || todayISO();
      document.getElementById('st-form-heading').innerHTML = `<i class="fa-solid fa-pen text-brand-yellow"></i> Editando: ${esc(s.name)}`;
      document.getElementById('st-cancel-btn').classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    async function removeStudent(id) {
      const s = APP_STATE.students.find(x => x.id === id);
      if (!s) return;
      const ok = await confirmDialog('Confirmar Exclusão', `Deseja realmente excluir o cadastro de "${s.name}"?`);
      if (!ok) return;
      try {
        await APP_STATE.db.collection('students').doc(id).delete();
        APP_STATE.students = APP_STATE.students.filter(x => x.id !== id);
        saveLocalRecoverySnapshot();
        toast('Cadastro excluído.', 'info');
        navigate(s.wing === 'masculina' ? 'students-M' : 'students-F');
      } catch (err) {
        toast('Erro ao excluir: ' + err.message, 'error');
      }
    }

    /* ========================================================================
       10. FICHA ANTROPOMÉTRICA, IMC, US NAVY & DOBRAS CUTÂNEAS
       ======================================================================== */
    function renderEvaluation(el, wing) {
      const isM = wing === 'masculina';
      const students = getStudents(wing);

      if (!students.length) {
        el.innerHTML = `
          <div class="bg-brand-card border border-brand-yellow/40 rounded-2xl p-6 text-center space-y-3">
            <i class="fa-solid fa-user-plus text-3xl text-brand-yellow"></i>
            <h3 class="font-bold text-lg text-white">Nenhum(a) ${isM ? 'aluno' : 'aluna'} cadastrado(a)</h3>
            <p class="text-sm text-brand-muted">Cadastre primeiro o(a) ${isM ? 'aluno' : 'aluna'} na ala correspondente para lançar a avaliação.</p>
            <button onclick="navigate('${isM ? 'students-M' : 'students-F'}')" class="px-5 py-2.5 rounded-xl bg-brand-yellow text-black font-extrabold text-sm">
              Ir para Cadastro
            </button>
          </div>
        `;
        return;
      }

      const selId = (APP_STATE.selectedEvalStudentId && students.some(s => s.id === APP_STATE.selectedEvalStudentId))
        ? APP_STATE.selectedEvalStudentId
        : students[0].id;
      APP_STATE.selectedEvalStudentId = selId;
      const st = students.find(s => s.id === selId);
      const unitObj = APP_STATE.units.find(u => u.id === st.unitId);
      const age = calcAge(st.birthDate, todayISO());

      el.innerHTML = `
        <form onsubmit="finalizeAssessment(event, '${wing}')" class="animate-fade-in space-y-6">
          <!-- Dados Gerais -->
          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-brand-border pb-3">
              <h3 class="font-bold text-base text-white flex items-center gap-2">
                <i class="fa-solid fa-id-card text-brand-yellow"></i> Dados Gerais da Ficha
              </h3>
              <button type="button" onclick="openAnatomyModal('${isM ? 'M' : 'F'}', '${isM ? 'abdomen' : 'waist'}')" class="px-3 py-1.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 border border-brand-yellow/40 text-brand-yellow text-xs font-bold">
                <i class="fa-solid fa-person-rays mr-1"></i> Guia Anatômico
              </button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">${isM ? 'Aluno' : 'Aluna'} *</label>
                <select id="ev-student" onchange="onEvalStudentSelect(this.value, '${wing}')" required class="form-input">
                  ${students.map(s => `<option value="${s.id}" ${s.id === selId ? 'selected' : ''}>${esc(s.name)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Nascimento / Idade</label>
                <input type="text" id="ev-birth-info" readonly value="${fmtDateBR(st.birthDate)} ${age !== null ? `(${age} anos)` : ''}" class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Sexo</label>
                <input type="text" readonly value="${isM ? 'Masculino' : 'Feminino'}" class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Data da Avaliação *</label>
                <input type="date" id="ev-date" value="${todayISO()}" onchange="recalcEval('${wing}')" required class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Unidade</label>
                <input type="text" id="ev-unit-info" readonly value="${unitObj ? esc(unitObj.name) : 'Unidade'}" class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Profissional Responsável</label>
                <input type="text" readonly value="${esc(APP_STATE.profile.name)}" class="form-input" />
              </div>
            </div>
          </div>

          <!-- Medidas Corporais -->
          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-4">
            <div class="border-b border-brand-border pb-3">
              <h3 class="font-bold text-base text-white flex items-center gap-2">
                <i class="fa-solid fa-ruler text-brand-yellow"></i> Medidas Corporais (Peso, Altura e Circunferências em cm)
              </h3>
              <p class="text-xs text-brand-muted mt-0.5">
                Use decimais com vírgula (ex: 82,5). Campos com <span class="text-brand-yellow font-semibold">US Navy</span> alimentam o cálculo da Marinha Americana.
              </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 bg-brand-surface p-4 rounded-xl border border-brand-border">
              <div>
                <label class="block text-xs font-semibold text-zinc-200 mb-1">Peso Corporal (kg) *</label>
                <input type="text" inputmode="decimal" id="ev-weight" oninput="recalcEval('${wing}')" required class="form-input" placeholder="Ex: 78,4" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-brand-yellow mb-1">Altura (cm) * <span class="text-[10px] text-zinc-400">(IMC &amp; US Navy)</span></label>
                <input type="text" inputmode="decimal" id="ev-height" oninput="recalcEval('${wing}')" required class="form-input" placeholder="Ex: 175,0" />
              </div>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3.5">
              <div>
                <label class="block text-xs font-semibold text-brand-yellow mb-1">Pescoço (cm) <span class="text-[10px] text-zinc-400">(US Navy)</span></label>
                <input type="text" inputmode="decimal" id="ev-neck" oninput="recalcEval('${wing}')" class="form-input" placeholder="Ex: 38,5" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Tórax (cm)</label>
                <input type="text" inputmode="decimal" id="ev-chest" class="form-input" placeholder="Ex: 100,0" />
              </div>
              <div>
                <label class="block text-xs font-semibold ${!isM ? 'text-brand-yellow' : 'text-zinc-300'} mb-1">Cintura (cm) ${!isM ? '<span class="text-[10px] text-zinc-400">(US Navy)</span>' : ''}</label>
                <input type="text" inputmode="decimal" id="ev-waist" oninput="recalcEval('${wing}')" class="form-input" placeholder="Ex: 74,5" />
              </div>
              <div>
                <label class="block text-xs font-semibold ${isM ? 'text-brand-yellow' : 'text-zinc-300'} mb-1">Abdômen (cm) ${isM ? '<span class="text-[10px] text-zinc-400">(US Navy)</span>' : ''}</label>
                <input type="text" inputmode="decimal" id="ev-abdomen" oninput="recalcEval('${wing}')" class="form-input" placeholder="Ex: 82,5" />
              </div>
              <div>
                <label class="block text-xs font-semibold ${!isM ? 'text-brand-yellow' : 'text-zinc-300'} mb-1">Quadril (cm) ${!isM ? '<span class="text-[10px] text-zinc-400">(US Navy)</span>' : ''}</label>
                <input type="text" inputmode="decimal" id="ev-hip" oninput="recalcEval('${wing}')" class="form-input" placeholder="Ex: 98,0" />
              </div>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3.5 pt-1">
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Braço Direito (cm)</label>
                <input type="text" inputmode="decimal" id="ev-arm-r" class="form-input" placeholder="Ex: 35,0" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Braço Esquerdo (cm)</label>
                <input type="text" inputmode="decimal" id="ev-arm-l" class="form-input" placeholder="Ex: 34,8" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Coxa Direita (cm)</label>
                <input type="text" inputmode="decimal" id="ev-thigh-r" class="form-input" placeholder="Ex: 56,5" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Coxa Esquerda (cm)</label>
                <input type="text" inputmode="decimal" id="ev-thigh-l" class="form-input" placeholder="Ex: 56,0" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Panturrilha Dir. (cm)</label>
                <input type="text" inputmode="decimal" id="ev-calf-r" class="form-input" placeholder="Ex: 37,0" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Panturrilha Esq. (cm)</label>
                <input type="text" inputmode="decimal" id="ev-calf-l" class="form-input" placeholder="Ex: 37,0" />
              </div>
            </div>
          </div>

          <!-- Composição Corporal (% Gordura) e IMC -->
          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-5">
            <div class="border-b border-brand-border pb-3">
              <h3 class="font-bold text-base text-white flex items-center gap-2">
                <i class="fa-solid fa-calculator text-brand-yellow"></i> Composição Corporal (% Gordura) &amp; IMC Automático
              </h3>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Método de Percentual de Gordura</label>
                <select id="ev-bf-method" onchange="onBfMethodChange('${wing}')" class="form-input">
                  <option value="us_navy" selected>Marinha Americana (US Navy — Circunferências)</option>
                  <option value="pollock3">Adipômetro — Pollock 3 Dobras (Siri)</option>
                  <option value="pollock7">Adipômetro — Pollock 7 Dobras (Siri)</option>
                  <option value="faulkner4">Adipômetro — Faulkner 4 Dobras</option>
                  <option value="manual">Registro Manual / Equipamento Externo</option>
                  <option value="none">Não informar % de gordura</option>
                </select>
              </div>
              <div id="ev-bf-hint" class="bg-brand-surface border border-brand-border rounded-xl p-3 text-xs text-zinc-300 flex items-center">
                ${isM
                  ? 'US Navy Masculino: usa Altura (cm), Abdômen (cm) e Pescoço (cm).'
                  : 'US Navy Feminino: usa Altura (cm), Cintura (cm), Quadril (cm) e Pescoço (cm).'}
              </div>
            </div>

            <div id="ev-caliper-box" class="hidden bg-brand-surface border border-brand-border rounded-xl p-4 space-y-3">
              <p class="text-xs font-bold uppercase text-brand-yellow">Dobras Cutâneas (mm)</p>
              <div id="ev-caliper-fields" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3"></div>
            </div>

            <div id="ev-manual-bf-box" class="hidden bg-brand-surface border border-brand-border rounded-xl p-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-200 mb-1">% de Gordura Obtido</label>
                <input type="text" inputmode="decimal" id="ev-bf-manual-val" oninput="recalcEval('${wing}')" class="form-input" placeholder="Ex: 16,5" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-200 mb-1">Origem / Equipamento</label>
                <input type="text" id="ev-bf-manual-src" class="form-input" placeholder="Ex: Bioimpedância / Avaliação Externa" />
              </div>
            </div>

            <!-- Exibição Separada: IMC vs % Gordura -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="bg-black/60 border border-zinc-800 rounded-2xl p-4 flex items-center justify-between">
                <div>
                  <span class="text-[11px] font-bold uppercase text-zinc-400 block">IMC Calculado</span>
                  <p id="ev-live-imc" class="text-3xl font-black text-white mt-1">--</p>
                  <span class="text-xs text-brand-muted">Peso ÷ (Altura em m)²</span>
                </div>
                <i class="fa-solid fa-weight-scale text-2xl text-brand-yellow"></i>
              </div>

              <div class="bg-black/60 border border-brand-yellow/40 rounded-2xl p-4 flex items-center justify-between">
                <div>
                  <span class="text-[11px] font-bold uppercase text-brand-yellow block">Percentual de Gordura (%GC)</span>
                  <p id="ev-live-bf" class="text-3xl font-black text-brand-yellow mt-1">--</p>
                  <span id="ev-live-bf-sub" class="text-xs text-zinc-300">Aguardando dados</span>
                </div>
                <i class="fa-solid fa-percent text-2xl text-brand-yellow"></i>
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-zinc-300 mb-1">Observações</label>
              <textarea id="ev-notes" rows="3" class="form-input" placeholder="Observações gerais da avaliação..."></textarea>
            </div>

            <div class="pt-2 flex justify-end">
              <button type="submit" class="w-full sm:w-auto py-4 px-8 rounded-2xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-black text-base shadow-xl shadow-brand-yellow/20 transition flex items-center justify-center gap-3">
                <i class="fa-solid fa-circle-check text-xl"></i> FINALIZAR AVALIAÇÃO
              </button>
            </div>
          </div>
        </form>
      `;
    }

    function onEvalStudentSelect(studentId, wing) {
      APP_STATE.selectedEvalStudentId = studentId;
      const s = APP_STATE.students.find(x => x.id === studentId);
      if (!s) return;
      const d = document.getElementById('ev-date').value;
      const age = calcAge(s.birthDate, d);
      document.getElementById('ev-birth-info').value = `${fmtDateBR(s.birthDate)} ${age !== null ? `(${age} anos)` : ''}`;
      const u = APP_STATE.units.find(x => x.id === s.unitId);
      document.getElementById('ev-unit-info').value = u ? u.name : 'Unidade';
      recalcEval(wing);
    }

    function onBfMethodChange(wing) {
      const method = document.getElementById('ev-bf-method').value;
      const isM = wing === 'masculina';
      const calBox = document.getElementById('ev-caliper-box');
      const calFields = document.getElementById('ev-caliper-fields');
      const manBox = document.getElementById('ev-manual-bf-box');
      const hint = document.getElementById('ev-bf-hint');

      calBox.classList.add('hidden');
      manBox.classList.add('hidden');

      if (method === 'us_navy') {
        hint.textContent = isM
          ? 'US Navy Masculino: usa Altura (cm), Abdômen (cm) e Pescoço (cm).'
          : 'US Navy Feminino: usa Altura (cm), Cintura (cm), Quadril (cm) e Pescoço (cm).';
      } else if (method === 'pollock3') {
        hint.textContent = isM
          ? 'Pollock 3 Dobras Masculino: Peitoral, Abdominal e Coxa (mm) + Idade.'
          : 'Pollock 3 Dobras Feminino: Tríceps, Suprailíaca e Coxa (mm) + Idade.';
        const items = isM
          ? [['dc-chest', 'Peitoral (mm)'], ['dc-abd', 'Abdominal (mm)'], ['dc-thigh', 'Coxa (mm)']]
          : [['dc-tri', 'Tríceps (mm)'], ['dc-sup', 'Suprailíaca (mm)'], ['dc-thigh', 'Coxa (mm)']];
        calFields.innerHTML = items.map(([id, lbl]) => `
          <div><label class="block text-xs font-semibold text-zinc-300 mb-1">${lbl}</label><input type="text" inputmode="decimal" id="${id}" oninput="recalcEval('${wing}')" class="form-input" placeholder="mm" /></div>
        `).join('');
        calBox.classList.remove('hidden');
      } else if (method === 'pollock7') {
        hint.textContent = 'Pollock 7 Dobras: 7 dobras cutâneas (mm) + Idade.';
        const items7 = [
          ['dc-chest', 'Peitoral (mm)'], ['dc-ax', 'Axilar Média (mm)'], ['dc-tri', 'Tríceps (mm)'],
          ['dc-sub', 'Subescapular (mm)'], ['dc-abd', 'Abdominal (mm)'], ['dc-sup', 'Suprailíaca (mm)'], ['dc-thigh', 'Coxa (mm)']
        ];
        calFields.innerHTML = items7.map(([id, lbl]) => `
          <div><label class="block text-xs font-semibold text-zinc-300 mb-1">${lbl}</label><input type="text" inputmode="decimal" id="${id}" oninput="recalcEval('${wing}')" class="form-input" placeholder="mm" /></div>
        `).join('');
        calBox.classList.remove('hidden');
      } else if (method === 'faulkner4') {
        hint.textContent = 'Faulkner 4 Dobras: Tríceps, Subescapular, Suprailíaca e Abdominal (mm).';
        const items4 = [
          ['dc-tri', 'Tríceps (mm)'], ['dc-sub', 'Subescapular (mm)'], ['dc-sup', 'Suprailíaca (mm)'], ['dc-abd', 'Abdominal (mm)']
        ];
        calFields.innerHTML = items4.map(([id, lbl]) => `
          <div><label class="block text-xs font-semibold text-zinc-300 mb-1">${lbl}</label><input type="text" inputmode="decimal" id="${id}" oninput="recalcEval('${wing}')" class="form-input" placeholder="mm" /></div>
        `).join('');
        calBox.classList.remove('hidden');
      } else if (method === 'manual') {
        hint.textContent = 'Informe o percentual obtido por equipamento ou avaliação externa.';
        manBox.classList.remove('hidden');
      } else {
        hint.textContent = 'Será registrado como "Não informado".';
      }
      recalcEval(wing);
    }

    function calculateEvalPayload(wing) {
      const isM = wing === 'masculina';
      const weight = parseNumBR(document.getElementById('ev-weight')?.value);
      const heightCm = parseNumBR(document.getElementById('ev-height')?.value);
      const neck = parseNumBR(document.getElementById('ev-neck')?.value);
      const chest = parseNumBR(document.getElementById('ev-chest')?.value);
      const waist = parseNumBR(document.getElementById('ev-waist')?.value);
      const abdomen = parseNumBR(document.getElementById('ev-abdomen')?.value);
      const hip = parseNumBR(document.getElementById('ev-hip')?.value);

      let imc = null;
      if (weight && weight > 0 && heightCm && heightCm > 0) {
        const hm = heightCm / 100;
        imc = Number((weight / (hm * hm)).toFixed(2));
      }

      const method = document.getElementById('ev-bf-method')?.value || 'us_navy';
      let bodyFat = null;
      let methodLabel = 'Não informado';
      let statusText = 'Aguardando medidas';

      if (method === 'us_navy') {
        methodLabel = 'Marinha Americana (US Navy)';
        if (isM) {
          if (heightCm && abdomen && neck && (abdomen - neck) > 0) {
            const bf = 495 / (1.0324 - 0.19077 * Math.log10(abdomen - neck) + 0.15456 * Math.log10(heightCm)) - 450;
            if (bf > 1 && bf < 75) {
              bodyFat = Number(bf.toFixed(1));
              statusText = 'US Navy (Altura, Abdômen, Pescoço)';
            }
          } else {
            statusText = 'Requer Altura, Abdômen e Pescoço';
          }
        } else {
          if (heightCm && waist && neck && hip && (waist + hip - neck) > 0) {
            const bf = 495 / (1.29579 - 0.35004 * Math.log10(waist + hip - neck) + 0.22100 * Math.log10(heightCm)) - 450;
            if (bf > 1 && bf < 75) {
              bodyFat = Number(bf.toFixed(1));
              statusText = 'US Navy (Altura, Cintura, Quadril, Pescoço)';
            }
          } else {
            statusText = 'Requer Altura, Cintura, Quadril e Pescoço';
          }
        }
      } else if (method === 'pollock3' || method === 'pollock7') {
        const sId = document.getElementById('ev-student')?.value;
        const evD = document.getElementById('ev-date')?.value;
        const st = APP_STATE.students.find(x => x.id === sId);
        const age = st ? calcAge(st.birthDate, evD) : null;
        if (!age) {
          statusText = 'Idade necessária';
        } else if (method === 'pollock3') {
          methodLabel = 'Jackson & Pollock 3 Dobras (Siri)';
          const f1 = parseNumBR(document.getElementById(isM ? 'dc-chest' : 'dc-tri')?.value);
          const f2 = parseNumBR(document.getElementById(isM ? 'dc-abd' : 'dc-sup')?.value);
          const f3 = parseNumBR(document.getElementById('dc-thigh')?.value);
          if (f1 && f2 && f3) {
            const sum = f1 + f2 + f3;
            const dc = isM
              ? 1.10938 - 0.0008267 * sum + 0.0000016 * sum * sum - 0.0002574 * age
              : 1.0994921 - 0.0009929 * sum + 0.0000023 * sum * sum - 0.0001392 * age;
            bodyFat = Number(((495 / dc) - 450).toFixed(1));
            statusText = `Soma 3 dobras: ${fmtNumBR(sum, 1)} mm`;
          } else {
            statusText = 'Preencha as 3 dobras';
          }
        } else {
          methodLabel = 'Jackson & Pollock 7 Dobras (Siri)';
          const vals = ['dc-chest', 'dc-ax', 'dc-tri', 'dc-sub', 'dc-abd', 'dc-sup', 'dc-thigh'].map(id => parseNumBR(document.getElementById(id)?.value));
          if (vals.every(v => v && v > 0)) {
            const sum = vals.reduce((a, b) => a + b, 0);
            const dc = isM
              ? 1.112 - 0.00043499 * sum + 0.00000055 * sum * sum - 0.00028826 * age
              : 1.097 - 0.00046971 * sum + 0.00000056 * sum * sum - 0.00012828 * age;
            bodyFat = Number(((495 / dc) - 450).toFixed(1));
            statusText = `Soma 7 dobras: ${fmtNumBR(sum, 1)} mm`;
          } else {
            statusText = 'Preencha as 7 dobras';
          }
        }
      } else if (method === 'faulkner4') {
        methodLabel = 'Faulkner 4 Dobras';
        const vals = ['dc-tri', 'dc-sub', 'dc-sup', 'dc-abd'].map(id => parseNumBR(document.getElementById(id)?.value));
        if (vals.every(v => v && v > 0)) {
          const sum = vals.reduce((a, b) => a + b, 0);
          bodyFat = Number(((sum * 0.153) + 5.783).toFixed(1));
          statusText = `Soma 4 dobras: ${fmtNumBR(sum, 1)} mm`;
        } else {
          statusText = 'Preencha as 4 dobras';
        }
      } else if (method === 'manual') {
        const mv = parseNumBR(document.getElementById('ev-bf-manual-val')?.value);
        const ms = (document.getElementById('ev-bf-manual-src')?.value || '').trim();
        methodLabel = ms ? `Externo (${ms})` : 'Registro Manual';
        if (mv !== null && mv >= 0 && mv <= 80) {
          bodyFat = Number(mv.toFixed(1));
          statusText = methodLabel;
        } else {
          statusText = 'Informe % de gordura';
        }
      } else {
        methodLabel = 'Não informado';
        statusText = 'Não informado';
      }

      return {
        weight,
        heightCm,
        imc,
        bodyFat,
        bodyFatMethod: method,
        bodyFatMethodLabel: methodLabel,
        statusText,
        measurements: {
          neck,
          chest,
          waist,
          abdomen,
          hip,
          armR: parseNumBR(document.getElementById('ev-arm-r')?.value),
          armL: parseNumBR(document.getElementById('ev-arm-l')?.value),
          thighR: parseNumBR(document.getElementById('ev-thigh-r')?.value),
          thighL: parseNumBR(document.getElementById('ev-thigh-l')?.value),
          calfR: parseNumBR(document.getElementById('ev-calf-r')?.value),
          calfL: parseNumBR(document.getElementById('ev-calf-l')?.value)
        }
      };
    }

    function recalcEval(wing) {
      const r = calculateEvalPayload(wing);
      const imcEl = document.getElementById('ev-live-imc');
      const bfEl = document.getElementById('ev-live-bf');
      const subEl = document.getElementById('ev-live-bf-sub');
      if (imcEl) imcEl.textContent = r.imc !== null ? `${fmtNumBR(r.imc, 2)} kg/m²` : '--';
      if (bfEl) bfEl.textContent = r.bodyFat !== null ? `${fmtNumBR(r.bodyFat, 1)}%` : '--';
      if (subEl) subEl.textContent = r.statusText;
    }

    async function finalizeAssessment(e, wing) {
      e.preventDefault();
      const sId = document.getElementById('ev-student').value;
      const date = document.getElementById('ev-date').value;
      const notes = (document.getElementById('ev-notes').value || '').trim();
      const st = APP_STATE.students.find(x => x.id === sId);
      if (!st || !date) {
        toast('Selecione o aluno(a) e a data da avaliação.', 'warning');
        return;
      }

      const calc = calculateEvalPayload(wing);
      if (!calc.weight || calc.weight <= 0 || !calc.heightCm || calc.heightCm <= 0) {
        toast('Informe Peso (kg) e Altura (cm) válidos.', 'error');
        return;
      }

      const uObj = APP_STATE.units.find(x => x.id === st.unitId) || APP_STATE.units[0] || {};
      const record = {
        studentId: st.id,
        studentName: st.name,
        studentBirthDate: st.birthDate,
        studentAge: calcAge(st.birthDate, date),
        sex: st.sex,
        wing,
        unitId: st.unitId,
        unitName: uObj.name || "Dolphin Med's",
        date,
        professionalName: APP_STATE.profile.name,
        professionalEmail: APP_STATE.profile.email,
        weight: calc.weight,
        heightCm: calc.heightCm,
        imc: calc.imc,
        bodyFat: calc.bodyFat,
        bodyFatMethod: calc.bodyFatMethod,
        bodyFatMethodLabel: calc.bodyFatMethodLabel,
        measurements: calc.measurements,
        notes: notes || 'Não informado',
        createdAt: new Date().toISOString()
      };

      try {
        const ref = await APP_STATE.db.collection('assessments').add(record);
        const saved = { id: ref.id, ...record };
        APP_STATE.assessments.unshift(saved);
        APP_STATE.assessments.sort((a, b) => (b.date || '').localeCompare(a.date || ''));
        saveLocalRecoverySnapshot();
        toast('Avaliação finalizada e salva no histórico!', 'success');
        navigate(wing === 'masculina' ? 'history-M' : 'history-F', { studentId: st.id, assessmentId: saved.id });
      } catch (err) {
        toast('Erro ao salvar avaliação: ' + err.message, 'error');
      }
    }

    /* ========================================================================
       11. HISTÓRICO, COMPARAÇÃO DE RESULTADOS E GRÁFICOS
       ======================================================================== */
    function renderHistory(el, wing, selectedAssessmentId = null) {
      const isM = wing === 'masculina';
      const students = getStudents(wing);

      if (!students.length) {
        el.innerHTML = `<div class="bg-brand-card border border-brand-border rounded-2xl p-8 text-center text-brand-muted">Nenhum registro nesta ala/unidade.</div>`;
        return;
      }

      const stId = (APP_STATE.selectedHistoryStudentId && students.some(s => s.id === APP_STATE.selectedHistoryStudentId))
        ? APP_STATE.selectedHistoryStudentId
        : students[0].id;
      APP_STATE.selectedHistoryStudentId = stId;

      const asc = APP_STATE.assessments
        .filter(a => a.studentId === stId)
        .sort((a, b) => (a.date || '').localeCompare(b.date || '') || (a.createdAt || '').localeCompare(b.createdAt || ''));

      const current = selectedAssessmentId
        ? asc.find(a => a.id === selectedAssessmentId) || asc[asc.length - 1]
        : asc[asc.length - 1];

      el.innerHTML = `
        <div class="animate-fade-in space-y-6">
          <div class="bg-brand-card border border-brand-border rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div class="flex-1">
              <label class="block text-xs font-bold uppercase text-brand-yellow mb-1">Selecionar ${isM ? 'Aluno' : 'Aluna'}</label>
              <select onchange="onHistoryStudentSelect(this.value, '${wing}')" class="form-input font-bold">
                ${students.map(s => {
                  const cnt = APP_STATE.assessments.filter(a => a.studentId === s.id).length;
                  return `<option value="${s.id}" ${s.id === stId ? 'selected' : ''}>${esc(s.name)} (${cnt})</option>`;
                }).join('')}
              </select>
            </div>
            <button onclick="navigate('${isM ? 'eval-M' : 'eval-F'}', { studentId: '${stId}' })" class="px-5 py-3 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-xs sm:text-sm shrink-0">
              <i class="fa-solid fa-plus mr-1"></i> Nova Avaliação
            </button>
          </div>

          ${!asc.length ? `
            <div class="bg-brand-card border border-brand-border rounded-2xl p-8 text-center text-brand-muted">
              Nenhuma avaliação registrada para este perfil.
            </div>
          ` : `
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
              <div class="lg:col-span-4 bg-brand-card border border-brand-border rounded-2xl p-4 space-y-2.5">
                <h3 class="font-bold text-sm text-white border-b border-brand-border pb-2">Avaliações (${asc.length})</h3>
                <div class="space-y-2 max-h-[420px] overflow-y-auto pr-1">
                  ${asc.map((a, idx) => {
                    const active = current && a.id === current.id;
                    return `
                      <div onclick="navigate('${isM ? 'history-M' : 'history-F'}', { studentId: '${stId}', assessmentId: '${a.id}' })"
                           class="p-3 rounded-xl border cursor-pointer transition ${active ? 'bg-brand-yellow/15 border-brand-yellow' : 'bg-brand-surface border-brand-border hover:border-zinc-600'}">
                        <div class="flex justify-between items-center">
                          <span class="text-xs font-extrabold ${active ? 'text-brand-yellow' : 'text-white'}">${idx + 1}ª Avaliação</span>
                          <span class="text-xs text-zinc-300 font-semibold">${fmtDateBR(a.date)}</span>
                        </div>
                        <p class="text-[11px] text-brand-muted mt-1">
                          Peso: <strong class="text-white">${fmtNumBR(a.weight, 1)} kg</strong> • IMC: <strong class="text-white">${fmtNumBR(a.imc, 2)}</strong>
                          ${a.bodyFat != null ? ` • %GC: <strong class="text-brand-yellow">${fmtNumBR(a.bodyFat, 1)}%</strong>` : ''}
                        </p>
                      </div>
                    `;
                  }).join('')}
                </div>
              </div>

              <div class="lg:col-span-8 bg-brand-card border border-brand-border rounded-2xl p-5">
                ${renderAssessmentSheetCard(current, asc)}
              </div>
            </div>

            ${asc.length >= 2 ? renderComparisonBlock(asc) : ''}
          `}
        </div>
      `;

      if (asc.length >= 2) {
        setTimeout(() => {
          renderComparisonRows(asc);
          renderCharts(asc);
        }, 40);
      }
    }

    function onHistoryStudentSelect(stId, wing) {
      APP_STATE.selectedHistoryStudentId = stId;
      navigate(wing === 'masculina' ? 'history-M' : 'history-F', { studentId: stId });
    }

    function renderAssessmentSheetCard(a, asc) {
      if (!a) return '';
      const ord = asc.findIndex(x => x.id === a.id) + 1;
      const m = a.measurements || {};
      const items = [
        ['Pescoço', m.neck], ['Tórax', m.chest], ['Cintura', m.waist], ['Abdômen', m.abdomen],
        ['Quadril', m.hip], ['Braço Direito', m.armR], ['Braço Esquerdo', m.armL],
        ['Coxa Direita', m.thighR], ['Coxa Esquerda', m.thighL], ['Panturrilha Direita', m.calfR], ['Panturrilha Esquerda', m.calfL]
      ];
      return `
        <div class="space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-3 border-b border-brand-border pb-4">
            <div>
              <span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-brand-yellow text-black">${ord}ª Avaliação • ${fmtDateBR(a.date)}</span>
              <h3 class="text-lg font-extrabold text-white mt-1.5">${esc(a.studentName)}</h3>
              <p class="text-xs text-brand-muted">Unidade: ${esc(a.unitName)} • Responsável: ${esc(a.professionalName)}</p>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="printSheetA4('${a.id}')" class="px-4 py-2.5 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-xs sm:text-sm">
                <i class="fa-solid fa-print mr-1"></i> IMPRIMIR FICHA
              </button>
              <button onclick="removeAssessment('${a.id}')" class="p-2.5 rounded-xl bg-zinc-800 hover:bg-red-950 text-red-400 text-xs" title="Excluir">
                <i class="fa-solid fa-trash"></i>
              </button>
            </div>
          </div>

          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
            <div class="bg-brand-surface border border-brand-border rounded-xl p-3">
              <span class="text-[11px] text-brand-muted block">Peso</span>
              <strong class="text-lg font-black text-white">${fmtNumBR(a.weight, 1)} kg</strong>
            </div>
            <div class="bg-brand-surface border border-brand-border rounded-xl p-3">
              <span class="text-[11px] text-brand-muted block">Altura</span>
              <strong class="text-lg font-black text-white">${fmtNumBR(a.heightCm, 1)} cm</strong>
            </div>
            <div class="bg-brand-surface border border-brand-border rounded-xl p-3">
              <span class="text-[11px] text-brand-muted block">IMC</span>
              <strong class="text-lg font-black text-white">${fmtNumBR(a.imc, 2)}</strong>
            </div>
            <div class="bg-brand-surface border border-brand-yellow/40 rounded-xl p-3">
              <span class="text-[11px] text-brand-yellow block">% Gordura</span>
              <strong class="text-lg font-black text-brand-yellow">${a.bodyFat != null ? fmtNumBR(a.bodyFat, 1) + '%' : 'Não informado'}</strong>
            </div>
          </div>

          <p class="text-xs text-zinc-300"><strong>Método:</strong> ${esc(a.bodyFatMethodLabel || 'Não informado')}</p>

          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
            ${items.map(([lbl, val]) => `
              <div class="bg-brand-surface border border-brand-border rounded-xl px-3 py-2 flex justify-between text-xs">
                <span class="text-zinc-400">${lbl}</span>
                <strong class="text-white">${val != null ? fmtNumBR(val, 1) + ' cm' : 'Não informado'}</strong>
              </div>
            `).join('')}
          </div>

          <div class="bg-brand-surface border border-brand-border rounded-xl p-3 text-xs">
            <span class="font-bold text-brand-yellow block mb-1">Observações:</span>
            <p class="text-zinc-300 whitespace-pre-line">${esc(a.notes || 'Não informado')}</p>
          </div>
        </div>
      `;
    }

    function renderComparisonBlock(asc) {
      window._cmpList = asc;
      const iPrev = asc.length - 2;
      const iCurr = asc.length - 1;
      return `
        <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-brand-border pb-3">
            <div>
              <h3 class="font-bold text-base text-white flex items-center gap-2">
                <i class="fa-solid fa-code-compare text-brand-yellow"></i> Comparação de Resultados
              </h3>
              <p class="text-xs text-brand-muted">Indica aumento, redução ou manutenção sem juízo automático de valor.</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <select id="cmp-prev" onchange="renderComparisonRows(window._cmpList)" class="form-input text-xs py-1.5">
                ${asc.map((a, i) => `<option value="${i}" ${i === iPrev ? 'selected' : ''}>Anterior: ${i + 1}ª (${fmtDateBR(a.date)})</option>`).join('')}
              </select>
              <select id="cmp-curr" onchange="renderComparisonRows(window._cmpList)" class="form-input text-xs py-1.5">
                ${asc.map((a, i) => `<option value="${i}" ${i === iCurr ? 'selected' : ''}>Atual: ${i + 1}ª (${fmtDateBR(a.date)})</option>`).join('')}
              </select>
            </div>
          </div>

          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="border-b border-brand-border text-zinc-400 text-xs uppercase">
                  <th class="py-2 px-3">Medida</th>
                  <th class="py-2 px-3">Anterior</th>
                  <th class="py-2 px-3">Atual</th>
                  <th class="py-2 px-3">Diferença</th>
                  <th class="py-2 px-3">Variação</th>
                </tr>
              </thead>
              <tbody id="cmp-tbody" class="divide-y divide-brand-border/60"></tbody>
            </table>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
            <div class="bg-brand-surface border border-brand-border rounded-2xl p-4">
              <h4 class="text-xs font-bold uppercase text-brand-yellow mb-3">Peso (kg) e % Gordura</h4>
              <div class="h-60"><canvas id="cmp-chart-1"></canvas></div>
            </div>
            <div class="bg-brand-surface border border-brand-border rounded-2xl p-4">
              <h4 class="text-xs font-bold uppercase text-brand-yellow mb-3">Cintura, Abdômen, Quadril e Tórax (cm)</h4>
              <div class="h-60"><canvas id="cmp-chart-2"></canvas></div>
            </div>
          </div>
        </div>
      `;
    }

    function renderComparisonRows(asc) {
      if (!asc || asc.length < 2) return;
      const p = asc[parseInt(document.getElementById('cmp-prev')?.value ?? asc.length - 2, 10)];
      const c = asc[parseInt(document.getElementById('cmp-curr')?.value ?? asc.length - 1, 10)];
      if (!p || !c) return;
      const pm = p.measurements || {};
      const cm = c.measurements || {};

      const rows = [
        ['Peso', p.weight, c.weight, 'kg', 1],
        ['IMC', p.imc, c.imc, '', 2],
        ['% Gordura', p.bodyFat, c.bodyFat, '%', 1],
        ['Cintura', pm.waist, cm.waist, 'cm', 1],
        ['Abdômen', pm.abdomen, cm.abdomen, 'cm', 1],
        ['Quadril', pm.hip, cm.hip, 'cm', 1],
        ['Tórax', pm.chest, cm.chest, 'cm', 1],
        ['Braço Direito', pm.armR, cm.armR, 'cm', 1],
        ['Braço Esquerdo', pm.armL, cm.armL, 'cm', 1],
        ['Coxa Direita', pm.thighR, cm.thighR, 'cm', 1],
        ['Coxa Esquerda', pm.thighL, cm.thighL, 'cm', 1],
        ['Panturrilha Direita', pm.calfR, cm.calfR, 'cm', 1],
        ['Panturrilha Esquerda', pm.calfL, cm.calfL, 'cm', 1]
      ];

      const tbody = document.getElementById('cmp-tbody');
      if (!tbody) return;
      tbody.innerHTML = rows.map(([lbl, v1, v2, unit, dec]) => {
        const ok = v1 != null && v2 != null;
        let diffTxt = '—';
        let badge = '<span class="text-zinc-500 text-xs">Não informado</span>';
        if (ok) {
          const d = Number((v2 - v1).toFixed(dec));
          if (d > 0) {
            diffTxt = `+${fmtNumBR(d, dec)} ${unit}`;
            badge = `<span class="px-2 py-0.5 rounded bg-brand-yellow/15 text-brand-yellow text-xs font-semibold">Aumento</span>`;
          } else if (d < 0) {
            diffTxt = `${fmtNumBR(d, dec)} ${unit}`;
            badge = `<span class="px-2 py-0.5 rounded bg-sky-500/15 text-sky-300 text-xs font-semibold">Redução</span>`;
          } else {
            diffTxt = `0,0 ${unit}`;
            badge = `<span class="px-2 py-0.5 rounded bg-zinc-800 text-zinc-300 text-xs font-semibold">Igual</span>`;
          }
        }
        return `
          <tr>
            <td class="py-2 px-3 font-semibold text-white">${lbl}</td>
            <td class="py-2 px-3 text-zinc-300">${v1 != null ? fmtNumBR(v1, dec) + ' ' + unit : 'Não informado'}</td>
            <td class="py-2 px-3 text-white font-bold">${v2 != null ? fmtNumBR(v2, dec) + ' ' + unit : 'Não informado'}</td>
            <td class="py-2 px-3 font-bold text-white">${diffTxt}</td>
            <td class="py-2 px-3">${badge}</td>
          </tr>
        `;
      }).join('');
    }

    function renderCharts(asc) {
      const labels = asc.map((a, i) => `${i + 1}ª (${fmtDateBR(a.date)})`);
      const c1 = document.getElementById('cmp-chart-1');
      if (c1) {
        APP_STATE.charts.c1 = new Chart(c1, {
          type: 'line',
          data: {
            labels,
            datasets: [
              { label: 'Peso (kg)', data: asc.map(a => a.weight), borderColor: '#FACC15', tension: 0.3, yAxisID: 'y' },
              { label: '% Gordura', data: asc.map(a => a.bodyFat ?? null), borderColor: '#38BDF8', tension: 0.3, spanGaps: true, yAxisID: 'y1' }
            ]
          },
          options: {
            responsive: true, maintainAspectRatio: false,
            plugins: { legend: { labels: { color: '#E4E4E7' } } },
            scales: {
              x: { ticks: { color: '#A1A1AA' }, grid: { color: '#27272A' } },
              y: { position: 'left', ticks: { color: '#FACC15' }, grid: { color: '#27272A' } },
              y1: { position: 'right', ticks: { color: '#38BDF8' }, grid: { drawOnChartArea: false } }
            }
          }
        });
      }
      const c2 = document.getElementById('cmp-chart-2');
      if (c2) {
        APP_STATE.charts.c2 = new Chart(c2, {
          type: 'line',
          data: {
            labels,
            datasets: [
              { label: 'Cintura', data: asc.map(a => a.measurements?.waist ?? null), borderColor: '#FACC15', tension: 0.3, spanGaps: true },
              { label: 'Abdômen', data: asc.map(a => a.measurements?.abdomen ?? null), borderColor: '#FB923C', tension: 0.3, spanGaps: true },
              { label: 'Quadril', data: asc.map(a => a.measurements?.hip ?? null), borderColor: '#A78BFA', tension: 0.3, spanGaps: true },
              { label: 'Tórax', data: asc.map(a => a.measurements?.chest ?? null), borderColor: '#34D399', tension: 0.3, spanGaps: true }
            ]
          },
          options: {
            responsive: true, maintainAspectRatio: false,
            plugins: { legend: { labels: { color: '#E4E4E7' } } },
            scales: {
              x: { ticks: { color: '#A1A1AA' }, grid: { color: '#27272A' } },
              y: { ticks: { color: '#E4E4E7' }, grid: { color: '#27272A' } }
            }
          }
        });
      }
    }

    async function removeAssessment(id) {
      const a = APP_STATE.assessments.find(x => x.id === id);
      if (!a) return;
      const ok = await confirmDialog('Excluir Avaliação', `Deseja excluir a avaliação de ${fmtDateBR(a.date)}?`);
      if (!ok) return;
      try {
        await APP_STATE.db.collection('assessments').doc(id).delete();
        APP_STATE.assessments = APP_STATE.assessments.filter(x => x.id !== id);
        saveLocalRecoverySnapshot();
        toast('Avaliação removida.', 'info');
        navigate(a.wing === 'masculina' ? 'history-M' : 'history-F', { studentId: a.studentId });
      } catch (err) {
        toast('Erro: ' + err.message, 'error');
      }
    }

    /* ========================================================================
       12. IMPRESSÃO A4 BRANCA
       ======================================================================== */
    function printSheetA4(id) {
      const a = APP_STATE.assessments.find(x => x.id === id);
      if (!a) return;
      const unit = APP_STATE.units.find(u => u.id === a.unitId) || APP_STATE.units[0] || {};
      const asc = APP_STATE.assessments
        .filter(x => x.studentId === a.studentId)
        .sort((x, y) => (x.date || '').localeCompare(y.date || '') || (x.createdAt || '').localeCompare(y.createdAt || ''));
      const idx = asc.findIndex(x => x.id === a.id);
      const prev = idx > 0 ? asc[idx - 1] : null;
      const m = a.measurements || {};
      const pm = prev ? (prev.measurements || {}) : {};

      const diff = (v1, v2, dec = 1, suf = '') => {
        if (!prev || v1 == null || v2 == null) return '—';
        const d = Number((v1 - v2).toFixed(dec));
        return `${d > 0 ? '+' : ''}${fmtNumBR(d, dec)}${suf}`;
      };

      const circList = [
        ['Pescoço (cm)', m.neck, pm.neck],
        ['Tórax (cm)', m.chest, pm.chest],
        ['Cintura (cm)', m.waist, pm.waist],
        ['Abdômen (cm)', m.abdomen, pm.abdomen],
        ['Quadril (cm)', m.hip, pm.hip],
        ['Braço Direito (cm)', m.armR, pm.armR],
        ['Braço Esquerdo (cm)', m.armL, pm.armL],
        ['Coxa Direita (cm)', m.thighR, pm.thighR],
        ['Coxa Esquerda (cm)', m.thighL, pm.thighL],
        ['Panturrilha Direita (cm)', m.calfR, pm.calfR],
        ['Panturrilha Esquerda (cm)', m.calfL, pm.calfL]
      ];

      document.getElementById('print-area').innerHTML = `
        <div style="font-family: Inter, Arial, sans-serif; color: #000; background: #fff;">
          <div class="print-header-bar" style="display:flex; justify-content:space-between; align-items:center; padding-bottom:10px; margin-bottom:14px;">
            <div style="display:flex; align-items:center; gap:12px;">
              ${APP_STATE.settings.logoDataUrl ? `<img src="${APP_STATE.settings.logoDataUrl}" style="width:54px;height:54px;object-fit:contain;border:1px solid #D4D4D8;border-radius:8px;padding:2px;" />` : ''}
              <div>
                <h1 style="margin:0;font-size:17pt;font-weight:800;">${esc(APP_STATE.settings.academyName || "Dolphin Med's")}</h1>
                <p style="margin:2px 0 0;font-size:9pt;font-weight:700;">Unidade: ${esc(unit.name || a.unitName || APP_STATE.settings.unitName || '')}</p>
                <p style="margin:1px 0 0;font-size:8.2pt;">
                  ${esc(unit.address || '')} ${unit.city ? '• ' + esc(unit.city) : ''}${unit.state ? '/' + esc(unit.state) : ''}
                  ${unit.phone ? ' • Tel: ' + esc(unit.phone) : ''}
                </p>
              </div>
            </div>
            <div style="text-align:right;">
              <span class="print-yellow-pill" style="display:inline-block;padding:4px 10px;border-radius:6px;font-size:8pt;font-weight:700;text-transform:uppercase;">Ficha Antropométrica</span>
              <p style="margin:4px 0 0;font-size:9pt;font-weight:700;">${idx + 1}ª Avaliação • ${fmtDateBR(a.date)}</p>
            </div>
          </div>

          <div class="print-card" style="border-radius:6px;padding:9px 12px;margin-bottom:12px;font-size:9pt;">
            <strong>Aluno(a):</strong> ${esc(a.studentName)} &nbsp;|&nbsp;
            <strong>Sexo:</strong> ${a.sex === 'M' ? 'Masculino' : 'Feminino'} &nbsp;|&nbsp;
            <strong>Nascimento:</strong> ${fmtDateBR(a.studentBirthDate)} (${a.studentAge ?? '—'} anos)<br/>
            <strong>Profissional Responsável:</strong> ${esc(a.professionalName)}
          </div>

          <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px;text-align:center;">
            <div class="print-card" style="border-radius:6px;padding:7px;">
              <div style="font-size:7.5pt;font-weight:700;">PESO</div>
              <div style="font-size:12.5pt;font-weight:800;">${fmtNumBR(a.weight, 1)} kg</div>
              ${prev ? `<div style="font-size:7.5pt;">Dif: ${diff(a.weight, prev.weight, 1, ' kg')}</div>` : ''}
            </div>
            <div class="print-card" style="border-radius:6px;padding:7px;">
              <div style="font-size:7.5pt;font-weight:700;">ALTURA</div>
              <div style="font-size:12.5pt;font-weight:800;">${fmtNumBR(a.heightCm, 1)} cm</div>
            </div>
            <div class="print-card" style="border-radius:6px;padding:7px;">
              <div style="font-size:7.5pt;font-weight:700;">IMC</div>
              <div style="font-size:12.5pt;font-weight:800;">${fmtNumBR(a.imc, 2)}</div>
              ${prev ? `<div style="font-size:7.5pt;">Dif: ${diff(a.imc, prev.imc, 2)}</div>` : ''}
            </div>
            <div class="print-card print-yellow-pill" style="border-radius:6px;padding:7px;">
              <div style="font-size:7.5pt;font-weight:700;">% GORDURA</div>
              <div style="font-size:12.5pt;font-weight:800;">${a.bodyFat != null ? fmtNumBR(a.bodyFat, 1) + '%' : 'Não inf.'}</div>
              ${prev && a.bodyFat != null && prev.bodyFat != null ? `<div style="font-size:7.5pt;">Dif: ${diff(a.bodyFat, prev.bodyFat, 1, '%')}</div>` : ''}
            </div>
          </div>

          <p style="font-size:8.5pt;margin:0 0 10px;"><strong>Método de Composição Corporal:</strong> ${esc(a.bodyFatMethodLabel || 'Não informado')}</p>

          <table class="print-table" style="width:100%;border-collapse:collapse;font-size:8.8pt;margin-bottom:12px;">
            <thead>
              <tr>
                <th style="padding:5px 8px;text-align:left;">Circunferência</th>
                <th style="padding:5px 8px;text-align:center;">Atual</th>
                ${prev ? `<th style="padding:5px 8px;text-align:center;">Anterior (${fmtDateBR(prev.date)})</th><th style="padding:5px 8px;text-align:center;">Diferença</th>` : ''}
              </tr>
            </thead>
            <tbody>
              ${circList.map(([lbl, v1, v2]) => `
                <tr>
                  <td style="padding:4px 8px;font-weight:600;">${lbl}</td>
                  <td style="padding:4px 8px;text-align:center;">${v1 != null ? fmtNumBR(v1, 1) + ' cm' : 'Não informado'}</td>
                  ${prev ? `
                    <td style="padding:4px 8px;text-align:center;">${v2 != null ? fmtNumBR(v2, 1) + ' cm' : 'Não informado'}</td>
                    <td style="padding:4px 8px;text-align:center;font-weight:700;">${diff(v1, v2, 1, ' cm')}</td>
                  ` : ''}
                </tr>
              `).join('')}
            </tbody>
          </table>

          <div class="print-card" style="border-radius:6px;padding:8px 12px;margin-bottom:28px;min-height:48px;font-size:8.8pt;">
            <strong>Observações:</strong> ${esc(a.notes || 'Não informado')}
          </div>

          <div style="display:grid;grid-template-columns:1fr 1fr;gap:32px;margin-top:30px;text-align:center;font-size:8.5pt;">
            <div><div style="border-top:1px solid #000;padding-top:4px;font-weight:700;">${esc(a.professionalName)}</div><div>Profissional Avaliador(a)</div></div>
            <div><div style="border-top:1px solid #000;padding-top:4px;font-weight:700;">${esc(a.studentName)}</div><div>Aluno(a)</div></div>
          </div>
        </div>
      `;

      setTimeout(() => window.print(), 100);
    }

    /* ========================================================================
       13. PROFISSIONAIS, UNIDADES E CONFIGURAÇÕES / BACKUP
       ======================================================================== */
    function renderProfessionals(el) {
      el.innerHTML = `
        <div class="animate-fade-in space-y-6">
          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-4">
            <h3 class="font-bold text-base text-white flex items-center gap-2">
              <i class="fa-solid fa-user-plus text-brand-yellow"></i> Autorizar / Editar Profissional (Conta Google)
            </h3>
            <form onsubmit="saveProf(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Nome Completo *</label>
                <input type="text" id="pr-name" required class="form-input" placeholder="Nome completo" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">E-mail Google *</label>
                <input type="email" id="pr-email" required class="form-input" placeholder="usuario@gmail.com" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Telefone</label>
                <input type="tel" id="pr-phone" class="form-input" placeholder="(00) 90000-0000" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Função *</label>
                <input type="text" id="pr-role-title" required class="form-input" placeholder="Ex: Avaliador / Nutricionista" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Ala Autorizada *</label>
                <select id="pr-wing" required class="form-input">
                  <option value="masculina">Masculina</option>
                  <option value="feminina">Feminina</option>
                  <option value="ambas">Ambas</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Unidade Autorizada *</label>
                <select id="pr-unit" required class="form-input">
                  <option value="ALL">Todas as Unidades</option>
                  ${APP_STATE.units.map(u => `<option value="${u.id}">${esc(u.name)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Perfil *</label>
                <select id="pr-role" required class="form-input">
                  <option value="professional">Profissional</option>
                  <option value="admin">Administrador</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Status *</label>
                <select id="pr-status" required class="form-input">
                  <option value="ativo">Ativo</option>
                  <option value="inativo">Inativo</option>
                </select>
              </div>
              <div class="flex items-end">
                <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-sm">
                  <i class="fa-solid fa-check mr-1"></i> Salvar Profissional
                </button>
              </div>
            </form>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            ${APP_STATE.professionals.map(p => {
              const self = p.email === APP_STATE.profile.email;
              const u = APP_STATE.units.find(x => x.id === p.unitId);
              return `
                <div class="bg-brand-card border border-brand-border rounded-2xl p-4 flex flex-col justify-between gap-3">
                  <div>
                    <div class="flex items-start justify-between gap-2">
                      <div>
                        <h4 class="font-bold text-white text-sm sm:text-base">${esc(p.name)} ${self ? '<span class="text-xs text-brand-yellow">(Você)</span>' : ''}</h4>
                        <p class="text-xs text-brand-muted">${esc(p.email)}</p>
                      </div>
                      <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full uppercase ${p.status === 'ativo' ? 'bg-emerald-500/15 text-emerald-400' : 'bg-red-500/15 text-red-400'}">${p.status}</span>
                    </div>
                    <p class="text-xs text-zinc-300 mt-2">
                      Função: <strong>${esc(p.roleTitle || (p.role === 'admin' ? 'Administrador' : 'Profissional'))}</strong> •
                      Ala: <strong class="text-brand-yellow">${esc(p.wing)}</strong> •
                      Unidade: <strong>${p.unitId === 'ALL' ? 'Todas' : esc(u?.name || 'Unidade')}</strong>
                    </p>
                  </div>
                  <div class="flex gap-2 pt-2 border-t border-brand-border">
                    <button onclick="fillProfForm('${esc(p.email)}')" class="flex-1 py-2 px-3 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white text-xs font-semibold">Editar</button>
                    ${!self ? `<button onclick="removeProf('${esc(p.email)}')" class="py-2 px-3 rounded-xl bg-zinc-800 hover:bg-red-950 text-red-400 text-xs"><i class="fa-solid fa-trash"></i></button>` : ''}
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    async function saveProf(e) {
      e.preventDefault();
      const email = document.getElementById('pr-email').value.trim().toLowerCase();
      const payload = {
        name: document.getElementById('pr-name').value.trim(),
        email,
        phone: document.getElementById('pr-phone').value.trim(),
        roleTitle: document.getElementById('pr-role-title').value.trim(),
        wing: document.getElementById('pr-wing').value,
        unitId: document.getElementById('pr-unit').value,
        role: document.getElementById('pr-role').value,
        status: document.getElementById('pr-status').value,
        updatedAt: new Date().toISOString()
      };
      try {
        await APP_STATE.db.collection('professionals').doc(email).set(payload, { merge: true });
        const idx = APP_STATE.professionals.findIndex(x => x.email === email);
        if (idx >= 0) APP_STATE.professionals[idx] = { ...APP_STATE.professionals[idx], ...payload };
        else APP_STATE.professionals.push({ id: email, ...payload });
        saveLocalRecoverySnapshot();
        toast('Profissional salvo!', 'success');
        navigate('professionals');
      } catch (err) {
        toast('Erro: ' + err.message, 'error');
      }
    }

    function fillProfForm(email) {
      const p = APP_STATE.professionals.find(x => x.email === email);
      if (!p) return;
      document.getElementById('pr-name').value = p.name || '';
      document.getElementById('pr-email').value = p.email || '';
      document.getElementById('pr-email').readOnly = true;
      document.getElementById('pr-phone').value = p.phone || '';
      document.getElementById('pr-role-title').value = p.roleTitle || '';
      document.getElementById('pr-wing').value = p.wing || 'ambas';
      document.getElementById('pr-unit').value = p.unitId || 'ALL';
      document.getElementById('pr-role').value = p.role || 'professional';
      document.getElementById('pr-status').value = p.status || 'ativo';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    async function removeProf(email) {
      const ok = await confirmDialog('Remover Profissional', `Deseja remover ${email}?`);
      if (!ok) return;
      try {
        await APP_STATE.db.collection('professionals').doc(email).delete();
        APP_STATE.professionals = APP_STATE.professionals.filter(x => x.email !== email);
        saveLocalRecoverySnapshot();
        toast('Profissional removido.', 'info');
        navigate('professionals');
      } catch (err) {
        toast('Erro: ' + err.message, 'error');
      }
    }

    function renderUnits(el) {
      el.innerHTML = `
        <div class="animate-fade-in space-y-6">
          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-4">
            <h3 class="font-bold text-base text-white flex items-center gap-2">
              <i class="fa-solid fa-building text-brand-yellow"></i> Cadastrar / Editar Unidade
            </h3>
            <form onsubmit="saveUnitRecord(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
              <input type="hidden" id="un-id" value="" />
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Nome da Unidade *</label>
                <input type="text" id="un-name" required class="form-input" placeholder="Ex: Unidade Matriz" />
              </div>
              <div class="sm:col-span-2">
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Endereço Completo *</label>
                <input type="text" id="un-addr" required class="form-input" placeholder="Rua, número, bairro" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Cidade *</label>
                <input type="text" id="un-city" required class="form-input" placeholder="Cidade" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Estado (UF) *</label>
                <input type="text" id="un-uf" maxlength="2" required class="form-input uppercase" placeholder="UF" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Telefone</label>
                <input type="tel" id="un-phone" class="form-input" placeholder="(00) 0000-0000" />
              </div>
              <div class="sm:col-span-2 lg:col-span-3 flex justify-end">
                <button type="submit" class="px-6 py-2.5 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-sm">
                  <i class="fa-solid fa-floppy-disk mr-1"></i> Salvar Unidade
                </button>
              </div>
            </form>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            ${APP_STATE.units.map(u => {
              const stCount = APP_STATE.students.filter(s => s.unitId === u.id).length;
              const evCount = APP_STATE.assessments.filter(a => a.unitId === u.id).length;
              const prCount = APP_STATE.professionals.filter(p => p.unitId === 'ALL' || p.unitId === u.id).length;
              return `
                <div class="bg-brand-card border border-brand-border rounded-2xl p-5 flex flex-col justify-between gap-4">
                  <div>
                    <div class="flex items-center justify-between gap-2">
                      <h4 class="font-extrabold text-white text-base">${esc(u.name)}</h4>
                      <span class="text-xs font-bold px-2.5 py-0.5 rounded bg-brand-yellow/15 text-brand-yellow">${stCount} alunos • ${evCount} aval.</span>
                    </div>
                    <p class="text-xs text-zinc-300 mt-2">${esc(u.address || '')}</p>
                    <p class="text-xs text-brand-muted mt-0.5">${esc(u.city || '')} ${u.state ? '- ' + esc(u.state) : ''} • Tel: ${esc(u.phone || 'Não informado')}</p>
                    <p class="text-[11px] text-zinc-400 mt-2">Profissionais vinculados: <strong>${prCount}</strong></p>
                  </div>
                  <div class="flex gap-2 pt-3 border-t border-brand-border">
                    <button onclick="fillUnitForm('${u.id}')" class="flex-1 py-2 px-3 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white text-xs font-semibold">Editar</button>
                    ${APP_STATE.units.length > 1 ? `<button onclick="removeUnit('${u.id}')" class="py-2 px-3 rounded-xl bg-zinc-800 hover:bg-red-950 text-red-400 text-xs"><i class="fa-solid fa-trash"></i></button>` : ''}
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    async function saveUnitRecord(e) {
      e.preventDefault();
      const id = document.getElementById('un-id').value;
      const data = {
        name: document.getElementById('un-name').value.trim(),
        address: document.getElementById('un-addr').value.trim(),
        city: document.getElementById('un-city').value.trim(),
        state: document.getElementById('un-uf').value.trim().toUpperCase(),
        phone: document.getElementById('un-phone').value.trim(),
        country: APP_STATE.settings.country || 'Brasil',
        updatedAt: new Date().toISOString()
      };
      try {
        if (id) {
          await APP_STATE.db.collection('units').doc(id).update(data);
          const idx = APP_STATE.units.findIndex(x => x.id === id);
          if (idx >= 0) APP_STATE.units[idx] = { id, ...data };
          toast('Unidade atualizada!', 'success');
        } else {
          data.createdAt = new Date().toISOString();
          const ref = await APP_STATE.db.collection('units').add(data);
          APP_STATE.units.push({ id: ref.id, ...data });
          toast('Unidade cadastrada!', 'success');
        }
        saveLocalRecoverySnapshot();
        renderUnitDropdown();
        navigate('units');
      } catch (err) {
        toast('Erro: ' + err.message, 'error');
      }
    }

    function fillUnitForm(id) {
      const u = APP_STATE.units.find(x => x.id === id);
      if (!u) return;
      document.getElementById('un-id').value = u.id;
      document.getElementById('un-name').value = u.name || '';
      document.getElementById('un-addr').value = u.address || '';
      document.getElementById('un-city').value = u.city || '';
      document.getElementById('un-uf').value = u.state || '';
      document.getElementById('un-phone').value = u.phone || '';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    async function removeUnit(id) {
      const ok = await confirmDialog('Excluir Unidade', 'Deseja excluir esta unidade?');
      if (!ok) return;
      try {
        await APP_STATE.db.collection('units').doc(id).delete();
        APP_STATE.units = APP_STATE.units.filter(x => x.id !== id);
        if (APP_STATE.activeUnit === id) APP_STATE.activeUnit = 'ALL';
        saveLocalRecoverySnapshot();
        renderUnitDropdown();
        toast('Unidade excluída.', 'info');
        navigate('units');
      } catch (err) {
        toast('Erro: ' + err.message, 'error');
      }
    }

    function renderSettings(el) {
      const s = APP_STATE.settings;
      el.innerHTML = `
        <div class="animate-fade-in space-y-6">
          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-4">
            <h3 class="font-bold text-base text-white flex items-center gap-2">
              <i class="fa-solid fa-sliders text-brand-yellow"></i> Configuração da Academia
            </h3>
            <form onsubmit="saveAcademySettings(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Nome da Academia *</label>
                <input type="text" id="cfg-name" required value="${esc(s.academyName || "Dolphin Med's")}" class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Nome da Unidade Padrão *</label>
                <input type="text" id="cfg-unit-name" required value="${esc(s.unitName || "Unidade Principal")}" class="form-input" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-300 mb-1">País</label>
                <input type="text" id="cfg-country" value="${esc(s.country || 'Brasil')}" class="form-input" />
              </div>
              <div class="sm:col-span-2">
                <label class="block text-xs font-semibold text-zinc-300 mb-1">Logotipo</label>
                <div class="flex flex-col sm:flex-row gap-3 items-start sm:items-center">
                  <input type="file" accept="image/*" onchange="onLogoUpload(event)" class="text-xs text-zinc-300 file:mr-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-brand-yellow file:text-black" />
                  <input type="text" id="cfg-logo" value="${esc(s.logoDataUrl || '')}" class="form-input text-xs" placeholder="URL ou imagem carregada" />
                </div>
              </div>
              <div class="sm:col-span-2 flex justify-end">
                <button type="submit" class="px-6 py-2.5 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-sm">
                  <i class="fa-solid fa-floppy-disk mr-1"></i> Salvar Configurações
                </button>
              </div>
            </form>
          </div>

          <div class="bg-brand-card border border-brand-border rounded-2xl p-5 space-y-4">
            <h3 class="font-bold text-base text-white flex items-center gap-2">
              <i class="fa-solid fa-database text-brand-yellow"></i> Backup, Exportação e Recuperação
            </h3>
            <div class="flex flex-wrap gap-3">
              <button onclick="downloadBackup()" class="px-5 py-3 rounded-xl bg-brand-yellow hover:bg-brand-yellowHover text-black font-extrabold text-xs sm:text-sm">
                <i class="fa-solid fa-download mr-1"></i> Exportar Backup JSON
              </button>
              <label class="px-5 py-3 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white font-bold text-xs sm:text-sm cursor-pointer">
                <i class="fa-solid fa-upload text-brand-yellow mr-1"></i> Importar Backup JSON
                <input type="file" accept=".json,application/json" onchange="restoreBackupFile(event)" class="hidden" />
              </label>
              <button onclick="restoreFromLocalSnapshot()" class="px-5 py-3 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-200 font-bold text-xs sm:text-sm">
                <i class="fa-solid fa-rotate-left text-brand-yellow mr-1"></i> Recuperar Cópia Local
              </button>
            </div>
          </div>
        </div>
      `;
    }

    function onLogoUpload(e) {
      const f = e.target.files[0];
      if (!f) return;
      const reader = new FileReader();
      reader.onload = ev => {
        const img = new Image();
        img.onload = () => {
          const cv = document.createElement('canvas');
          const max = 220;
          let w = img.width, h = img.height;
          if (w > max || h > max) {
            if (w > h) { h = Math.round((h * max) / w); w = max; }
            else { w = Math.round((w * max) / h); h = max; }
          }
          cv.width = w; cv.height = h;
          cv.getContext('2d').drawImage(img, 0, 0, w, h);
          document.getElementById('cfg-logo').value = cv.toDataURL('image/png', 0.85);
          toast('Logo carregado. Clique em Salvar Configurações.', 'success');
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(f);
    }

    async function saveAcademySettings(e) {
      e.preventDefault();
      const payload = {
        academyName: document.getElementById('cfg-name').value.trim(),
        unitName: document.getElementById('cfg-unit-name').value.trim(),
        country: document.getElementById('cfg-country').value.trim(),
        logoDataUrl: document.getElementById('cfg-logo').value.trim(),
        updatedAt: new Date().toISOString()
      };
      try {
        await APP_STATE.db.collection('settings').doc('dolphin_meds').set(payload, { merge: true });
        APP_STATE.settings = { ...APP_STATE.settings, ...payload };
        saveLocalRecoverySnapshot();
        applyWorkspaceChrome();
        toast('Configurações salvas!', 'success');
      } catch (err) {
        toast('Erro: ' + err.message, 'error');
      }
    }

    function downloadBackup() {
      const data = {
        exportedAt: new Date().toISOString(),
        project: 'dolphin-med-s',
        settings: APP_STATE.settings,
        units: APP_STATE.units,
        professionals: APP_STATE.professionals,
        students: APP_STATE.students,
        assessments: APP_STATE.assessments
      };
      const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `dolphin-meds-backup-${todayISO()}.json`;
      a.click();
      URL.revokeObjectURL(url);
      toast('Backup JSON exportado!', 'success');
    }

    async function applyBackupPayload(data) {
      const db = APP_STATE.db;
      if (data.settings) await db.collection('settings').doc('dolphin_meds').set(data.settings, { merge: true });
      if (Array.isArray(data.units)) {
        for (const u of data.units) {
          const { id, ...rest } = u;
          if (id) await db.collection('units').doc(id).set(rest, { merge: true });
        }
      }
      if (Array.isArray(data.professionals)) {
        for (const p of data.professionals) {
          if (p.email) await db.collection('professionals').doc(p.email.toLowerCase()).set(p, { merge: true });
        }
      }
      if (Array.isArray(data.students)) {
        for (const s of data.students) {
          const { id, ...rest } = s;
          if (id) await db.collection('students').doc(id).set(rest, { merge: true });
        }
      }
      if (Array.isArray(data.assessments)) {
        for (const a of data.assessments) {
          const { id, ...rest } = a;
          if (id) await db.collection('assessments').doc(id).set(rest, { merge: true });
        }
      }
      await loadCloudWorkspace();
      applyWorkspaceChrome();
      toast('Dados restaurados com sucesso!', 'success');
      navigate('dashboard');
    }

    async function restoreBackupFile(e) {
      const f = e.target.files[0];
      if (!f) return;
      const ok = await confirmDialog('Restaurar Backup', 'Deseja importar e restaurar este arquivo JSON para o Firestore?');
      if (!ok) return;
      const reader = new FileReader();
      reader.onload = async ev => {
        try {
          await applyBackupPayload(JSON.parse(ev.target.result));
        } catch (err) {
          toast('Falha ao importar: ' + err.message, 'error');
        }
      };
      reader.readAsText(f);
    }

    async function restoreFromLocalSnapshot() {
      const raw = localStorage.getItem(BACKUP_SNAPSHOT_KEY);
      if (!raw) {
        toast('Nenhuma cópia local disponível.', 'warning');
        return;
      }
      const ok = await confirmDialog('Recuperar Cópia Local', 'Deseja sincronizar a cópia local salva neste dispositivo para o Firestore?');
      if (!ok) return;
      try {
        await applyBackupPayload(JSON.parse(raw));
      } catch (err) {
        toast('Erro na recuperação: ' + err.message, 'error');
      }
    }

    /* ========================================================================
       14. MODAL DE REGRAS FIRESTORE
       ======================================================================== */
    function openRulesModal() {
      document.getElementById('rules-modal').classList.remove('hidden');
    }

    function closeRulesModal() {
      document.getElementById('rules-modal').classList.add('hidden');
    }

    function copyRulesText() {
      const txt = document.getElementById('rules-pre-code').textContent;
      const ta = document.createElement('textarea');
      ta.value = txt;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      ta.remove();
      toast('Regras permanentes copiadas!', 'success');
    }

    /* ========================================================================
       15. INICIALIZAÇÃO
       ======================================================================== */
    window.addEventListener('DOMContentLoaded', initDolphinFirebase);
  </script>
</body>
</html>
