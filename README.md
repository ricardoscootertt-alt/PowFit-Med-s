<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dolphin Med's | Plataforma de Avaliação Antropométrica</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fontes Google: Inter -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Ícones Lucide -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- Chart.js para gráficos de evolução -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <style>
    /* Configurações de base e identidade visual Dolphin Med's */
    :root {
      --primary-yellow: #FACC15;
      --primary-yellow-hover: #EAB308;
      --bg-black: #09090B;
      --card-dark: #141417;
      --card-border: #27272A;
      --text-white: #FAFAFA;
      --text-gray: #A1A1AA;
    }

    * {
      font-family: 'Inter', sans-serif;
      box-sizing: border-box;
    }

    body {
      background-color: var(--bg-black);
      color: var(--text-white);
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }

    /* Scrollbar customizada */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #09090B;
    }
    ::-webkit-scrollbar-thumb {
      background: #27272A;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #FACC15;
    }

    /* Animações suaves */
    .fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Inputs e Campos em alto contraste */
    .dm-input {
      background-color: #18181B;
      border: 1px solid #3F3F46;
      color: #FFFFFF;
      border-radius: 0.65rem;
      padding: 0.65rem 0.85rem;
      width: 100%;
      transition: all 0.2s;
      font-size: 0.925rem;
    }
    .dm-input:focus {
      outline: none;
      border-color: #FACC15;
      box-shadow: 0 0 0 2px rgba(250, 204, 21, 0.2);
    }
    .dm-input::placeholder {
      color: #71717A;
    }

    /* Botões padrão */
    .btn-yellow {
      background-color: #FACC15;
      color: #09090B;
      font-weight: 700;
      border-radius: 0.65rem;
      padding: 0.65rem 1.25rem;
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      cursor: pointer;
    }
    .btn-yellow:hover {
      background-color: #EAB308;
      transform: translateY(-1px);
    }
    .btn-yellow:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      transform: none;
    }

    .btn-dark {
      background-color: #27272A;
      color: #FAFAFA;
      font-weight: 600;
      border-radius: 0.65rem;
      padding: 0.65rem 1.15rem;
      border: 1px solid #3F3F46;
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      cursor: pointer;
    }
    .btn-dark:hover {
      background-color: #3F3F46;
      border-color: #52525B;
    }

    /* Pontos clicáveis no Guia Anatômico SVG */
    .anatomy-hotspot {
      cursor: pointer;
      transition: all 0.25s ease;
    }
    .anatomy-hotspot:hover circle {
      fill: #FACC15;
      r: 9;
    }
    .anatomy-hotspot.active circle {
      fill: #FACC15;
      stroke: #FFFFFF;
      stroke-width: 3;
      r: 10;
    }

    /* =========================================================================
       REGRAS DE IMPRESSÃO A4 BRANCA (ECONOMIA DE TINTA E LAYOUT PROFISSIONAL)
       ========================================================================= */
    #print-area {
      display: none;
    }

    @media print {
      @page {
        size: A4 portrait;
        margin: 12mm;
      }

      body {
        background: #FFFFFF !important;
        color: #000000 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      /* Oculta toda a interface web escura */
      #auth-screen,
      #unauthorized-screen,
      #app-shell,
      #toast-container,
      #modal-backdrop {
        display: none !important;
      }

      /* Exibe apenas a folha A4 preparada */
      #print-area {
        display: block !important;
        width: 100%;
        background: #FFFFFF !important;
        color: #111827 !important;
        font-size: 11pt;
        line-height: 1.4;
      }

      .print-box {
        border: 1px solid #D1D5DB;
        border-radius: 6px;
        padding: 10px 14px;
        margin-bottom: 12px;
        page-break-inside: avoid;
      }

      .print-header-bar {
        border-bottom: 3px solid #EAB308;
        padding-bottom: 10px;
        margin-bottom: 14px;
        display: flex;
        justify-content: space-between;
        align-items: center;
      }

      .print-section-title {
        font-size: 10pt;
        font-weight: 800;
        text-transform: uppercase;
        letter-spacing: 0.05em;
        color: #111827;
        border-left: 4px solid #EAB308;
        padding-left: 8px;
        margin-bottom: 8px;
        background-color: #F9FAFB;
        padding-top: 3px;
        padding-bottom: 3px;
      }

      .print-table {
        width: 100%;
        border-collapse: collapse;
        margin-bottom: 8px;
      }
      .print-table th,
      .print-table td {
        border: 1px solid #D1D5DB;
        padding: 6px 8px;
        text-align: left;
        font-size: 9.5pt;
      }
      .print-table th {
        background-color: #F3F4F6;
        font-weight: 700;
        color: #111827;
      }
    }
  </style>
</head>
<body>

  <!-- =========================================================================
       NOTIFICAÇÕES FLUTUANTES (SUBSTITUI ALERT() NATIVO)
       ========================================================================= -->
  <div id="toast-container" class="fixed top-4 right-4 z-[9999] flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- =========================================================================
       MODAL DE CONFIRMAÇÃO CUSTOMIZADO (SUBSTITUI CONFIRM() NATIVO)
       ========================================================================= -->
  <div id="modal-backdrop" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-[9990] hidden items-center justify-center p-4">
    <div class="bg-zinc-900 border border-zinc-700 rounded-2xl max-w-md w-full p-6 shadow-2xl fade-in">
      <div class="flex items-center gap-3 mb-3">
        <div class="w-10 h-10 rounded-xl bg-yellow-400/15 text-yellow-400 flex items-center justify-center">
          <i data-lucide="alert-triangle" class="w-5 h-5"></i>
        </div>
        <h3 id="modal-title" class="text-lg font-bold text-white">Confirmação</h3>
      </div>
      <p id="modal-message" class="text-zinc-300 text-sm mb-6 leading-relaxed">Deseja prosseguir?</p>
      <div class="flex justify-end gap-3">
        <button id="modal-cancel" class="btn-dark text-sm">Cancelar</button>
        <button id="modal-confirm" class="btn-yellow text-sm">Confirmar</button>
      </div>
    </div>
  </div>

  <!-- =========================================================================
       TELA 1: LOGIN OBRIGATÓRIO COM GOOGLE (BLOQUEIO TOTAL SEM AUTENTICAÇÃO)
       ========================================================================= -->
  <section id="auth-screen" class="min-h-screen flex flex-col items-center justify-center p-4 bg-zinc-950 relative overflow-hidden">
    <!-- Detalhe visual de fundo -->
    <div class="absolute -top-32 -left-32 w-96 h-96 bg-yellow-400/10 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute -bottom-32 -right-32 w-96 h-96 bg-yellow-400/5 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-md w-full bg-zinc-900/90 border border-zinc-800 rounded-3xl p-8 shadow-2xl text-center relative z-10 fade-in">
      <div class="w-16 h-16 rounded-2xl bg-yellow-400 text-zinc-950 flex items-center justify-center mx-auto mb-5 shadow-lg shadow-yellow-400/20">
        <i data-lucide="activity" class="w-9 h-9 stroke-[2.5]"></i>
      </div>
      <h1 class="text-3xl font-extrabold tracking-tight text-white mb-1">Dolphin <span class="text-yellow-400">Med's</span></h1>
      <p class="text-xs uppercase tracking-widest text-zinc-400 font-semibold mb-6">Plataforma de Avaliação Antropométrica</p>

      <div class="bg-zinc-950/80 border border-zinc-800 rounded-2xl p-4 mb-6 text-left">
        <p class="text-sm text-zinc-300 leading-relaxed">
          Acesso restrito a profissionais autorizados. Utilize sua conta <strong>Google</strong> institucional ou pessoal cadastrada pelo administrador da academia.
        </p>
      </div>

      <button id="btn-google-login" type="button" class="w-full bg-white hover:bg-zinc-100 text-zinc-950 font-bold py-3.5 px-5 rounded-xl flex items-center justify-center gap-3 transition shadow-lg cursor-pointer">
        <!-- SVG Oficial Google -->
        <svg class="w-5 h-5" viewBox="0 0 24 24">
          <path fill="#4285F4" d="M23.745 12.27c0-.7-.06-1.4-.19-2.07H12v4.51h6.6c-.29 1.52-1.14 2.82-2.4 3.68v3.05h3.88c2.27-2.09 3.665-5.17 3.665-9.17Z"/>
          <path fill="#34A853" d="M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.88-3.05c-1.08.72-2.45 1.16-4.05 1.16-3.12 0-5.77-2.11-6.72-4.96H1.29v3.14C3.26 21.3 7.31 24 12 24Z"/>
          <path fill="#FBBC05" d="M5.28 14.24c-.24-.72-.38-1.49-.38-2.24s.14-1.52.38-2.24V6.62H1.29C.47 8.24 0 10.06 0 12s.47 3.76 1.29 5.38l3.99-3.14Z"/>
          <path fill="#EA4335" d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.95 1.19 15.24 0 12 0 7.31 0 3.26 2.7 1.29 6.62l3.99 3.14c.95-2.85 3.6-4.96 6.72-4.96Z"/>
        </svg>
        <span>ENTRAR COM GOOGLE</span>
      </button>

      <div id="auth-loading" class="hidden mt-4 text-sm text-yellow-400 flex items-center justify-center gap-2">
        <i data-lucide="loader-2" class="w-4 h-4 animate-spin"></i>
        <span>Verificando credenciais e permissões...</span>
      </div>

      <div id="auth-error-box" class="hidden mt-4 p-3 rounded-xl bg-red-500/10 border border-red-500/30 text-red-300 text-xs text-left"></div>

      <p class="mt-6 text-xs text-zinc-500">
        Protegido por Firebase Authentication & Cloud Firestore Security.
      </p>
    </div>
  </section>

  <!-- =========================================================================
       TELA 2: BLOQUEIO DE E-MAIL NÃO AUTORIZADO PELO ADMINISTRADOR
       ========================================================================= -->
  <section id="unauthorized-screen" class="hidden min-h-screen flex-col items-center justify-center p-4 bg-zinc-950">
    <div class="max-w-md w-full bg-zinc-900 border border-red-500/40 rounded-3xl p-8 text-center shadow-2xl">
      <div class="w-16 h-16 rounded-2xl bg-red-500/15 text-red-400 flex items-center justify-center mx-auto mb-4">
        <i data-lucide="shield-alert" class="w-9 h-9"></i>
      </div>
      <h2 class="text-2xl font-bold text-white mb-2">Acesso Não Autorizado</h2>
      <p class="text-sm text-zinc-300 mb-4">
        O e-mail <strong id="unauth-email" class="text-yellow-400"></strong> não possui autorização ativa para acessar o sistema <strong>Dolphin Med's</strong>.
      </p>
      <p class="text-xs text-zinc-400 mb-6">
        Solicite ao Administrador Principal da academia que cadastre seu e-mail Google na seção <em>Gerenciar Profissionais</em> e ative seu perfil.
      </p>
      <button id="btn-unauth-logout" class="btn-yellow w-full">
        <i data-lucide="log-out" class="w-4 h-4"></i>
        Sair e Trocar Conta Google
      </button>
    </div>
  </section>

  <!-- =========================================================================
       TELA 3: APLICATIVO PRINCIPAL (SHELL RESPONSIVO)
       ========================================================================= -->
  <div id="app-shell" class="hidden min-h-screen flex flex-col lg:flex-row">

    <!-- MENU LATERAL DESKTOP (SIDEBAR) -->
    <aside id="sidebar" class="hidden lg:flex lg:flex-col lg:w-72 bg-zinc-900 border-r border-zinc-800 fixed inset-y-0 left-0 z-40">
      <!-- Logo & Nome -->
      <div class="p-6 border-b border-zinc-800 flex items-center gap-3">
        <div id="sidebar-logo-container" class="w-10 h-10 rounded-xl bg-yellow-400 text-zinc-950 flex items-center justify-center font-black shrink-0 overflow-hidden">
          <i data-lucide="activity" class="w-6 h-6 stroke-[2.5]"></i>
        </div>
        <div class="overflow-hidden">
          <h1 class="text-lg font-extrabold text-white leading-tight truncate">Dolphin <span class="text-yellow-400">Med's</span></h1>
          <p id="sidebar-gym-name" class="text-xs text-zinc-400 truncate">Avaliação Antropométrica</p>
        </div>
      </div>

      <!-- Seletor de Unidade Ativa -->
      <div class="px-4 pt-4">
        <label class="block text-[11px] font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Unidade Ativa</label>
        <select id="active-unit-selector" class="dm-input text-xs font-semibold bg-zinc-950 border-zinc-700"></select>
      </div>

      <!-- Links de Navegação -->
      <nav class="flex-1 overflow-y-auto p-4 space-y-1.5" id="desktop-nav">
        <button data-view="dashboard" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
          <i data-lucide="layout-dashboard" class="w-4 h-4 text-yellow-400"></i>
          <span>Painel Principal</span>
        </button>

        <div class="pt-3 pb-1 px-3 text-[11px] font-bold uppercase tracking-wider text-zinc-500">Alas de Avaliação</div>

        <button id="nav-ala-masculina" data-view="ala-masculina" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
          <i data-lucide="user-check" class="w-4 h-4 text-blue-400"></i>
          <span>Ala Masculina</span>
        </button>

        <button id="nav-ala-feminina" data-view="ala-feminina" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
          <i data-lucide="user-check" class="w-4 h-4 text-pink-400"></i>
          <span>Ala Feminina</span>
        </button>

        <div class="pt-3 pb-1 px-3 text-[11px] font-bold uppercase tracking-wider text-zinc-500">Capacitação & Apoio</div>

        <button data-view="guia-anatomico" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
          <i data-lucide="scan-line" class="w-4 h-4 text-yellow-400"></i>
          <span>Guia Visual Anatômico</span>
        </button>

        <!-- Seção Exclusiva do Administrador Principal -->
        <div id="admin-menu-section">
          <div class="pt-3 pb-1 px-3 text-[11px] font-bold uppercase tracking-wider text-zinc-500">Administração</div>

          <button data-view="profissionais" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
            <i data-lucide="users" class="w-4 h-4 text-yellow-400"></i>
            <span>Gerenciar Profissionais</span>
          </button>

          <button data-view="unidades" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
            <i data-lucide="building-2" class="w-4 h-4 text-yellow-400"></i>
            <span>Unidades da Academia</span>
          </button>

          <button data-view="configuracoes" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
            <i data-lucide="settings" class="w-4 h-4 text-yellow-400"></i>
            <span>Configurações & Backup</span>
          </button>

          <button data-view="firebase-docs" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-zinc-300 hover:bg-zinc-800 transition">
            <i data-lucide="shield-check" class="w-4 h-4 text-emerald-400"></i>
            <span>Segurança Firebase</span>
          </button>
        </div>
      </nav>

      <!-- Perfil do Usuário Logado -->
      <div class="p-4 border-t border-zinc-800 bg-zinc-950/60">
        <div class="flex items-center gap-3 mb-3">
          <img id="user-photo" src="https://placehold.co/80x80/18181B/FACC15?text=DM" onerror="this.src='https://placehold.co/80x80/18181B/FACC15?text=DM'" alt="Foto do Usuário" class="w-10 h-10 rounded-full border-2 border-yellow-400 object-cover" />
          <div class="overflow-hidden flex-1">
            <p id="user-name" class="text-sm font-bold text-white truncate">Profissional</p>
            <p id="user-role-badge" class="text-[11px] font-semibold text-yellow-400 truncate">Administrador</p>
          </div>
        </div>
        <button id="btn-logout" class="w-full btn-dark text-xs py-2 text-red-300 hover:text-red-200 hover:border-red-500/40">
          <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
          <span>Sair da Conta</span>
        </button>
      </div>
    </aside>

    <!-- CABEÇALHO MOBILE / TABLET -->
    <header class="lg:hidden bg-zinc-900 border-b border-zinc-800 sticky top-0 z-30 px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div id="mobile-logo-container" class="w-9 h-9 rounded-xl bg-yellow-400 text-zinc-950 flex items-center justify-center font-black overflow-hidden">
          <i data-lucide="activity" class="w-5 h-5 stroke-[2.5]"></i>
        </div>
        <div>
          <span class="font-extrabold text-white text-base">Dolphin <span class="text-yellow-400">Med's</span></span>
          <p id="mobile-unit-label" class="text-[11px] text-zinc-400 leading-none">Unidade Matriz</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <img id="mobile-user-photo" src="https://placehold.co/80x80/18181B/FACC15?text=DM" onerror="this.src='https://placehold.co/80x80/18181B/FACC15?text=DM'" alt="Avatar" class="w-8 h-8 rounded-full border border-yellow-400 object-cover" />
        <button id="btn-mobile-menu" class="p-2 rounded-xl bg-zinc-800 text-white hover:bg-zinc-700">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </header>

    <!-- DRAWER MOBILE -->
    <div id="mobile-drawer" class="fixed inset-0 bg-black/80 z-50 hidden lg:hidden">
      <div class="w-72 bg-zinc-900 h-full p-5 flex flex-col border-r border-zinc-800 overflow-y-auto">
        <div class="flex items-center justify-between mb-5">
          <span class="font-extrabold text-lg text-white">Dolphin <span class="text-yellow-400">Med's</span></span>
          <button id="btn-close-mobile-menu" class="p-2 rounded-lg bg-zinc-800 text-zinc-300">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>

        <div class="mb-4">
          <label class="block text-[11px] font-bold uppercase text-zinc-400 mb-1">Unidade Ativa</label>
          <select id="mobile-unit-selector" class="dm-input text-xs"></select>
        </div>

        <div id="mobile-nav-links" class="space-y-1.5 flex-1"></div>

        <button id="btn-mobile-logout" class="mt-6 btn-dark text-xs text-red-300 w-full">
          <i data-lucide="log-out" class="w-4 h-4"></i>
          <span>Sair da Conta</span>
        </button>
      </div>
    </div>

    <!-- ÁREA DE CONTEÚDO PRINCIPAL -->
    <main class="flex-1 lg:ml-72 p-4 sm:p-6 lg:p-8 max-w-7xl w-full mx-auto">

      <!-- =====================================================================
           VIEW 1: PAINEL PRINCIPAL (DASHBOARD)
           ===================================================================== -->
      <div id="view-dashboard" class="app-view space-y-6 fade-in">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
          <div>
            <span class="inline-block text-xs font-bold uppercase tracking-wider text-yellow-400 mb-1">Visão Geral da Unidade</span>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-white">Painel Principal</h2>
            <p id="dash-subtitle" class="text-sm text-zinc-400 mt-1">Acompanhe indicadores antropométricos, alunos ativos e reavaliações.</p>
          </div>
          <div class="flex flex-wrap gap-2.5">
            <button id="quick-ala-masc" onclick="navigateTo('ala-masculina')" class="btn-yellow text-sm">
              <i data-lucide="plus-circle" class="w-4 h-4"></i>
              <span>Ala Masculina</span>
            </button>
            <button id="quick-ala-fem" onclick="navigateTo('ala-feminina')" class="btn-dark text-sm border-yellow-400/40 text-yellow-400">
              <i data-lucide="plus-circle" class="w-4 h-4"></i>
              <span>Ala Feminina</span>
            </button>
          </div>
        </div>

        <!-- KPIs / Cards de Estatísticas -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="bg-zinc-900 border border-zinc-800 p-5 rounded-2xl">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-bold uppercase text-zinc-400">Total de Alunos</span>
              <div class="w-9 h-9 rounded-xl bg-yellow-400/15 text-yellow-400 flex items-center justify-center">
                <i data-lucide="users" class="w-5 h-5"></i>
              </div>
            </div>
            <p id="kpi-total-students" class="text-3xl font-extrabold text-white">0</p>
            <p class="text-xs text-zinc-400 mt-1">Cadastrados na unidade ativa</p>
          </div>

          <div class="bg-zinc-900 border border-zinc-800 p-5 rounded-2xl">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-bold uppercase text-zinc-400">Ala Masculina / Feminina</span>
              <div class="w-9 h-9 rounded-xl bg-blue-400/15 text-blue-400 flex items-center justify-center">
                <i data-lucide="split" class="w-5 h-5"></i>
              </div>
            </div>
            <p class="text-3xl font-extrabold text-white">
              <span id="kpi-male-count" class="text-blue-400">0</span>
              <span class="text-zinc-600 text-xl">/</span>
              <span id="kpi-female-count" class="text-pink-400">0</span>
            </p>
            <p class="text-xs text-zinc-400 mt-1">Homens / Mulheres</p>
          </div>

          <div class="bg-zinc-900 border border-zinc-800 p-5 rounded-2xl">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-bold uppercase text-zinc-400">Avaliações Realizadas</span>
              <div class="w-9 h-9 rounded-xl bg-emerald-400/15 text-emerald-400 flex items-center justify-center">
                <i data-lucide="clipboard-check" class="w-5 h-5"></i>
              </div>
            </div>
            <p id="kpi-total-evals" class="text-3xl font-extrabold text-white">0</p>
            <p class="text-xs text-zinc-400 mt-1">Fichas salvas no histórico</p>
          </div>

          <div class="bg-zinc-900 border border-zinc-800 p-5 rounded-2xl">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-bold uppercase text-zinc-400">Equipe & Unidades</span>
              <div class="w-9 h-9 rounded-xl bg-purple-400/15 text-purple-400 flex items-center justify-center">
                <i data-lucide="building" class="w-5 h-5"></i>
              </div>
            </div>
            <p class="text-3xl font-extrabold text-white">
              <span id="kpi-pros-count">0</span>
              <span class="text-zinc-600 text-xl">/</span>
              <span id="kpi-units-count">1</span>
            </p>
            <p class="text-xs text-zinc-400 mt-1">Profissionais ativos / Unidades</p>
          </div>
        </div>

        <!-- Avaliações Recentes e Próximas Reavaliações -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bg-zinc-900 border border-zinc-800 rounded-2xl p-6">
            <div class="flex items-center justify-between mb-4">
              <h3 class="text-lg font-bold text-white flex items-center gap-2">
                <i data-lucide="history" class="w-5 h-5 text-yellow-400"></i>
                <span>Avaliações Recentes</span>
              </h3>
            </div>
            <div id="dash-recent-evals" class="space-y-3">
              <p class="text-sm text-zinc-500">Nenhuma avaliação registrada ainda.</p>
            </div>
          </div>

          <div class="bg-zinc-900 border border-zinc-800 rounded-2xl p-6">
            <div class="flex items-center justify-between mb-4">
              <h3 class="text-lg font-bold text-white flex items-center gap-2">
                <i data-lucide="calendar-clock" class="w-5 h-5 text-yellow-400"></i>
                <span>Próximas Reavaliações (Ciclo 30 dias)</span>
              </h3>
            </div>
            <div id="dash-upcoming-evals" class="space-y-3">
              <p class="text-sm text-zinc-500">Nenhum aluno com reavaliação pendente.</p>
            </div>
          </div>
        </div>
      </div>

      <!-- =====================================================================
           VIEW 2: ALA MASCULINA / ALA FEMININA (ESTRUTURA SEPARADA POR SEXO)
           ===================================================================== -->
      <div id="view-ala" class="app-view hidden space-y-6 fade-in">
        <!-- Cabeçalho da Ala -->
        <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <div class="flex items-center gap-2 mb-1">
              <span id="ala-badge" class="px-2.5 py-0.5 rounded-full text-xs font-bold uppercase bg-blue-500/20 text-blue-300">ALA MASCULINA</span>
              <span id="ala-unit-tag" class="text-xs text-zinc-400">Unidade Matriz</span>
            </div>
            <h2 id="ala-title" class="text-2xl font-extrabold text-white">Gestão de Alunos e Avaliações</h2>
            <p class="text-sm text-zinc-400">Cadastros, fichas antropométricas, histórico individual e evolução.</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button id="btn-show-new-student" class="btn-yellow text-sm">
              <i data-lucide="user-plus" class="w-4 h-4"></i>
              <span id="btn-new-student-label">Cadastrar Aluno</span>
            </button>
          </div>
        </div>

        <!-- Sub-abas da Ala: Lista de Alunos | Cadastro/Edição | Ficha Antropométrica | Histórico & Comparação -->
        <div class="flex flex-wrap gap-2 border-b border-zinc-800 pb-3">
          <button id="tab-students-list" class="ala-subtab px-4 py-2 rounded-xl text-sm font-bold bg-yellow-400 text-zinc-950">
            1. Lista de Alunos
          </button>
          <button id="tab-student-form" class="ala-subtab px-4 py-2 rounded-xl text-sm font-bold bg-zinc-900 text-zinc-300 hover:bg-zinc-800">
            2. Cadastro / Editar
          </button>
          <button id="tab-evaluation-form" class="ala-subtab px-4 py-2 rounded-xl text-sm font-bold bg-zinc-900 text-zinc-300 hover:bg-zinc-800">
            3. Nova Avaliação Antropométrica
          </button>
          <button id="tab-student-history" class="ala-subtab px-4 py-2 rounded-xl text-sm font-bold bg-zinc-900 text-zinc-300 hover:bg-zinc-800">
            4. Histórico & Comparação
          </button>
        </div>

        <!-- SUB-ABA 1: LISTA DE ALUNOS DA ALA -->
        <div id="panel-students-list" class="ala-panel space-y-4">
          <div class="bg-zinc-900 border border-zinc-800 p-4 rounded-2xl flex flex-col sm:flex-row gap-3">
            <div class="relative flex-1">
              <i data-lucide="search" class="w-4 h-4 text-zinc-400 absolute left-3.5 top-3.5"></i>
              <input id="search-student-input" type="text" placeholder="Pesquisar por nome ou telefone..." class="dm-input pl-10" />
            </div>
          </div>

          <div id="students-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
            <!-- Cards gerados via JS -->
          </div>
        </div>

        <!-- SUB-ABA 2: FORMULÁRIO DE CADASTRO / EDIÇÃO DE ALUNO -->
        <div id="panel-student-form" class="ala-panel hidden">
          <form id="student-form" class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl max-w-2xl space-y-4">
            <input type="hidden" id="student-id" />
            <h3 id="student-form-title" class="text-lg font-bold text-white border-b border-zinc-800 pb-3">Cadastrar Novo Aluno</h3>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="sm:col-span-2">
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Nome Completo *</label>
                <input id="student-name" type="text" required placeholder="Ex: Carlos Eduardo Silva" class="dm-input" />
              </div>

              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Sexo (Ala Vinculada) *</label>
                <input id="student-sex-display" type="text" readonly class="dm-input bg-zinc-950 text-yellow-400 font-bold cursor-not-allowed" />
              </div>

              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Data de Nascimento *</label>
                <input id="student-dob" type="date" required class="dm-input" />
              </div>

              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Telefone / WhatsApp *</label>
                <input id="student-phone" type="tel" required placeholder="(84) 99999-9999" class="dm-input" />
              </div>

              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Unidade *</label>
                <select id="student-unit" required class="dm-input"></select>
              </div>
            </div>

            <div class="flex justify-end gap-3 pt-4 border-t border-zinc-800">
              <button type="button" id="btn-cancel-student" class="btn-dark">Cancelar</button>
              <button type="submit" class="btn-yellow">
                <i data-lucide="save" class="w-4 h-4"></i>
                <span>Salvar Cadastro</span>
              </button>
            </div>
          </form>
        </div>

        <!-- SUB-ABA 3: FICHA ANTROPOMÉTRICA PROFISSIONAL -->
        <div id="panel-evaluation-form" class="ala-panel hidden">
          <form id="evaluation-form" class="space-y-6">
            <!-- Bloco 1: Identificação do Aluno e Avaliação -->
            <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
              <h3 class="text-base font-extrabold uppercase tracking-wider text-yellow-400 mb-4 flex items-center gap-2">
                <i data-lucide="user" class="w-4 h-4"></i>
                <span>1. Dados Gerais da Avaliação</span>
              </h3>
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Aluno(a) Avaliado(a) *</label>
                  <select id="eval-student-select" required class="dm-input"></select>
                </div>
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Idade na Avaliação</label>
                  <input id="eval-age-display" type="text" readonly class="dm-input bg-zinc-950 text-zinc-300" value="-- anos" />
                </div>
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Data da Avaliação *</label>
                  <input id="eval-date" type="date" required class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Profissional Responsável *</label>
                  <select id="eval-pro-select" required class="dm-input"></select>
                </div>
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Unidade</label>
                  <input id="eval-unit-display" type="text" readonly class="dm-input bg-zinc-950 text-zinc-300" />
                </div>
              </div>
            </div>

            <!-- Bloco 2: Peso, Altura e Cálculo Automático de IMC -->
            <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
              <h3 class="text-base font-extrabold uppercase tracking-wider text-yellow-400 mb-4 flex items-center gap-2">
                <i data-lucide="scale" class="w-4 h-4"></i>
                <span>2. Peso, Altura e Índice de Massa Corporal (IMC)</span>
              </h3>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 items-end">
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Peso Corporal (kg) *</label>
                  <input id="eval-weight" type="number" step="0.1" min="20" max="350" required placeholder="Ex: 80.5" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Altura (cm) *</label>
                  <input id="eval-height" type="number" step="0.5" min="100" max="250" required placeholder="Ex: 175" class="dm-input" />
                </div>
                <div class="bg-zinc-950 border border-yellow-400/40 rounded-xl p-3.5 flex items-center justify-between">
                  <div>
                    <span class="block text-[11px] font-bold uppercase text-zinc-400">IMC Automático</span>
                    <span id="live-bmi-value" class="text-2xl font-black text-yellow-400">--</span>
                  </div>
                  <span id="live-bmi-class" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-zinc-800 text-zinc-300">Aguardando</span>
                </div>
              </div>
            </div>

            <!-- Bloco 3: Circunferências Corporais (cm) -->
            <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
                <h3 class="text-base font-extrabold uppercase tracking-wider text-yellow-400 flex items-center gap-2">
                  <i data-lucide="ruler" class="w-4 h-4"></i>
                  <span>3. Circunferências Corporais (cm)</span>
                </h3>
                <button type="button" onclick="navigateTo('guia-anatomico')" class="text-xs text-yellow-400 hover:underline flex items-center gap-1">
                  <i data-lucide="help-circle" class="w-3.5 h-3.5"></i>
                  <span>Dúvidas? Abrir Guia Visual Anatômico</span>
                </button>
              </div>

              <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4">
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Pescoço (cm) <span class="text-yellow-400">*</span></label>
                  <input id="m-neck" type="number" step="0.1" placeholder="Ex: 38.5" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Tórax (cm)</label>
                  <input id="m-chest" type="number" step="0.1" placeholder="Ex: 98.0" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Cintura (cm) <span class="text-yellow-400">*</span></label>
                  <input id="m-waist" type="number" step="0.1" placeholder="Ex: 82.5" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Abdômen (cm) <span class="text-yellow-400">*</span></label>
                  <input id="m-abdomen" type="number" step="0.1" placeholder="Ex: 86.0" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Quadril (cm) <span class="text-yellow-400">*</span></label>
                  <input id="m-hip" type="number" step="0.1" placeholder="Ex: 96.5" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Braço Direito (cm)</label>
                  <input id="m-arm-r" type="number" step="0.1" placeholder="Ex: 34.0" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Braço Esquerdo (cm)</label>
                  <input id="m-arm-l" type="number" step="0.1" placeholder="Ex: 33.8" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Coxa Direita (cm)</label>
                  <input id="m-thigh-r" type="number" step="0.1" placeholder="Ex: 56.5" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Coxa Esquerda (cm)</label>
                  <input id="m-thigh-l" type="number" step="0.1" placeholder="Ex: 56.2" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Panturrilha Direita (cm)</label>
                  <input id="m-calf-r" type="number" step="0.1" placeholder="Ex: 37.5" class="dm-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-zinc-300 mb-1">Panturrilha Esquerda (cm)</label>
                  <input id="m-calf-l" type="number" step="0.1" placeholder="Ex: 37.4" class="dm-input" />
                </div>
              </div>
              <p class="text-[11px] text-zinc-400 mt-3">* Pescoço, Abdômen (Homens) e Cintura/Quadril/Pescoço (Mulheres) são utilizados no cálculo da Marinha Americana (US Navy).</p>
            </div>

            <!-- Bloco 4: Composição Corporal & Percentual de Gordura -->
            <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
              <h3 class="text-base font-extrabold uppercase tracking-wider text-yellow-400 mb-4 flex items-center gap-2">
                <i data-lucide="percent" class="w-4 h-4"></i>
                <span>4. Composição Corporal (% de Gordura)</span>
              </h3>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Protocolo / Método de Avaliação</label>
                  <select id="bf-method" class="dm-input">
                    <option value="us_navy">Método da Marinha Americana (US Navy - Circunferências)</option>
                    <option value="pollock_3">Adipômetro - Protocolo Jackson & Pollock (3 Dobras)</option>
                    <option value="manual">Registro Manual Externo (Bioimpedância / DEXA)</option>
                    <option value="none">Não avaliar percentual de gordura nesta sessão</option>
                  </select>
                </div>

                <div class="bg-zinc-950 border border-yellow-400/40 rounded-xl p-3.5 flex items-center justify-between">
                  <div>
                    <span class="block text-[11px] font-bold uppercase text-zinc-400">% Gordura Calculado</span>
                    <span id="live-bf-value" class="text-2xl font-black text-yellow-400">--</span>
                  </div>
                  <span id="live-bf-method-badge" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-zinc-800 text-zinc-300">US Navy</span>
                </div>
              </div>

              <!-- Explicação dinâmica do método US Navy -->
              <div id="bf-us-navy-info" class="bg-zinc-950/70 border border-zinc-800 rounded-xl p-4 text-xs text-zinc-300 space-y-1">
                <p class="font-bold text-yellow-400">Fórmula Oficial da Marinha Americana (Hodgdon & Beckett):</p>
                <p id="us-navy-formula-desc">Para Homens: utiliza Altura (cm), Abdômen (cm) e Pescoço (cm) já preenchidos acima.</p>
              </div>

              <!-- Campos de Dobras Cutâneas (Jackson & Pollock 3 Dobras) -->
              <div id="bf-pollock-fields" class="hidden grid-cols-1 sm:grid-cols-3 gap-4 mt-4 pt-4 border-t border-zinc-800">
                <div>
                  <label id="fold-1-label" class="block text-xs font-bold text-zinc-300 mb-1">Dobra Peitoral (mm)</label>
                  <input id="fold-1" type="number" step="0.1" placeholder="Ex: 12.0" class="dm-input" />
                </div>
                <div>
                  <label id="fold-2-label" class="block text-xs font-bold text-zinc-300 mb-1">Dobra Abdominal (mm)</label>
                  <input id="fold-2" type="number" step="0.1" placeholder="Ex: 18.5" class="dm-input" />
                </div>
                <div>
                  <label id="fold-3-label" class="block text-xs font-bold text-zinc-300 mb-1">Dobra Coxa (mm)</label>
                  <input id="fold-3" type="number" step="0.1" placeholder="Ex: 15.0" class="dm-input" />
                </div>
              </div>

              <!-- Campo Manual -->
              <div id="bf-manual-fields" class="hidden mt-4 pt-4 border-t border-zinc-800 max-w-xs">
                <label class="block text-xs font-bold text-zinc-300 mb-1">Percentual Obtido (%) *</label>
                <input id="bf-manual-input" type="number" step="0.1" min="2" max="70" placeholder="Ex: 16.4" class="dm-input" />
              </div>
            </div>

            <!-- Bloco 5: Observações Clínicas/Técnicas -->
            <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-2">Observações do Avaliador (Opcional)</label>
              <textarea id="eval-notes" rows="3" placeholder="Ex: Aluno em jejum de 3 horas, postura adequada, objetivo de hipertrofia..." class="dm-input"></textarea>
            </div>

            <!-- Botão Destacado FINALIZAR AVALIAÇÃO -->
            <div class="flex flex-col sm:flex-row justify-end gap-3">
              <button type="submit" class="btn-yellow text-base py-3.5 px-8 shadow-lg shadow-yellow-400/20">
                <i data-lucide="check-circle-2" class="w-5 h-5"></i>
                <span>FINALIZAR AVALIAÇÃO</span>
              </button>
            </div>
          </form>
        </div>

        <!-- SUB-ABA 4: HISTÓRICO INDIVIDUAL & COMPARAÇÃO DE RESULTADOS -->
        <div id="panel-student-history" class="ala-panel hidden space-y-6">
          <div class="bg-zinc-900 border border-zinc-800 p-5 rounded-2xl flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div class="flex-1 max-w-md">
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Consultar Histórico do Aluno(a)</label>
              <select id="history-student-select" class="dm-input"></select>
            </div>
            <div id="history-actions-bar" class="hidden flex flex-wrap gap-2">
              <button id="btn-copy-selected-eval" class="btn-dark text-sm">
                <i data-lucide="copy" class="w-4 h-4"></i>
                <span>Copiar Ficha</span>
              </button>
              <button id="btn-delete-selected-eval" class="btn-dark text-sm text-red-300 hover:border-red-500/40">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
                <span>Excluir Ficha</span>
              </button>
              <button id="btn-print-selected-eval" class="btn-yellow text-sm">
                <i data-lucide="printer" class="w-4 h-4"></i>
                <span>IMPRIMIR FICHA (A4)</span>
              </button>
            </div>
          </div>

          <!-- Lista de Avaliações do Aluno -->
          <div id="student-evals-timeline" class="grid grid-cols-1 md:grid-cols-3 gap-4"></div>

          <!-- Detalhes da Ficha Selecionada + Comparação com Avaliação Anterior -->
          <div id="selected-eval-detail" class="hidden space-y-6">
            <!-- Comparativo Anterior vs Atual -->
            <div id="comparison-card" class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
              <h3 class="text-lg font-extrabold text-white mb-1 flex items-center gap-2">
                <i data-lucide="git-compare" class="w-5 h-5 text-yellow-400"></i>
                <span>Comparação de Resultados (Anterior vs. Atual)</span>
              </h3>
              <p id="comparison-subtitle" class="text-xs text-zinc-400 mb-4"></p>

              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="border-b border-zinc-800 text-zinc-400 text-xs uppercase">
                      <th class="py-2.5 px-3">Medida / Indicador</th>
                      <th class="py-2.5 px-3">Anterior</th>
                      <th class="py-2.5 px-3">Atual</th>
                      <th class="py-2.5 px-3">Variação</th>
                      <th class="py-2.5 px-3">Status</th>
                    </tr>
                  </thead>
                  <tbody id="comparison-table-body" class="divide-y divide-zinc-800/70"></tbody>
                </table>
              </div>

              <!-- Gráfico de Evolução -->
              <div class="mt-6 bg-zinc-950 border border-zinc-800 rounded-xl p-4">
                <h4 class="text-xs font-bold uppercase text-zinc-400 mb-3">Gráfico de Evolução (Peso, IMC e % Gordura)</h4>
                <div class="h-64 w-full">
                  <canvas id="evolution-chart"></canvas>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =====================================================================
           VIEW 3: GUIA VISUAL ANATÔMICO (APRENDIZAGEM INTERATIVA)
           ===================================================================== -->
      <div id="view-guia-anatomico" class="app-view hidden space-y-6 fade-in">
        <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-yellow-400">Capacitação Técnica</span>
            <h2 class="text-2xl font-extrabold text-white">Guia Visual Anatômico de Medição</h2>
            <p class="text-sm text-zinc-400">Clique nos pontos marcados no modelo anatômico para visualizar o posicionamento exato da fita métrica.</p>
          </div>
          <div class="flex bg-zinc-950 p-1 rounded-xl border border-zinc-800">
            <button id="guide-sex-m" class="px-4 py-2 rounded-lg text-xs font-bold bg-yellow-400 text-zinc-950 transition">Modelo Masculino</button>
            <button id="guide-sex-f" class="px-4 py-2 rounded-lg text-xs font-bold text-zinc-400 hover:text-white transition">Modelo Feminino</button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Coluna Esquerda: Ilustração Anatômica Interativa SVG -->
          <div class="lg:col-span-5 bg-zinc-900 border border-zinc-800 rounded-2xl p-6 flex flex-col items-center justify-center">
            <p class="text-xs text-zinc-400 mb-3">Toque ou clique nos pontos amarelos no corpo:</p>
            <svg id="anatomy-svg" viewBox="0 0 260 520" class="w-full max-w-[260px] h-auto select-none">
              <!-- Silhueta Anatômica Didática -->
              <defs>
                <linearGradient id="bodyGrad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#3F3F46" />
                  <stop offset="100%" stop-color="#27272A" />
                </linearGradient>
              </defs>
              <!-- Cabeça e Pescoço -->
              <circle cx="130" cy="42" r="24" fill="url(#bodyGrad)" stroke="#52525B" stroke-width="2" />
              <rect x="118" y="64" width="24" height="22" rx="6" fill="url(#bodyGrad)" stroke="#52525B" stroke-width="2" />
              <!-- Tronco (adapta largura do quadril via JS para M/F) -->
              <path id="svg-torso-path" d="M 85 88 L 175 88 L 166 185 L 172 255 L 88 255 L 94 185 Z" fill="url(#bodyGrad)" stroke="#52525B" stroke-width="2" />
              <!-- Braços -->
              <path d="M 85 90 L 54 175 L 44 250 L 62 254 L 74 182 L 90 120 Z" fill="url(#bodyGrad)" stroke="#52525B" stroke-width="2" />
              <path d="M 175 90 L 206 175 L 216 250 L 198 254 L 186 182 L 170 120 Z" fill="url(#bodyGrad)" stroke="#52525B" stroke-width="2" />
              <!-- Pernas -->
              <path d="M 90 255 L 86 375 L 92 490 L 114 490 L 122 375 L 126 265 Z" fill="url(#bodyGrad)" stroke="#52525B" stroke-width="2" />
              <path d="M 170 255 L 174 375 L 168 490 L 146 490 L 138 375 L 134 265 Z" fill="url(#bodyGrad)" stroke="#52525B" stroke-width="2" />

              <!-- Linhas Tracejadas Indicativas da Fita Métrica -->
              <line id="tape-line-neck" x1="114" y1="76" x2="146" y2="76" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />
              <line id="tape-line-chest" x1="90" y1="128" x2="170" y2="128" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />
              <line id="tape-line-waist" x1="94" y1="175" x2="166" y2="175" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />
              <line id="tape-line-abdomen" x1="91" y1="205" x2="169" y2="205" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />
              <line id="tape-line-hip" x1="86" y1="242" x2="174" y2="242" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />
              <line id="tape-line-arm" x1="56" y1="145" x2="80" y2="152" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />
              <line id="tape-line-thigh" x1="88" y1="310" x2="124" y2="310" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />
              <line id="tape-line-calf" x1="88" y1="415" x2="118" y2="415" stroke="#FACC15" stroke-width="2.5" stroke-dasharray="4 2" />

              <!-- Hotspots Clicáveis -->
              <g class="anatomy-hotspot active" data-part="neck" transform="translate(130, 76)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
              <g class="anatomy-hotspot" data-part="chest" transform="translate(130, 128)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
              <g class="anatomy-hotspot" data-part="waist" transform="translate(130, 175)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
              <g class="anatomy-hotspot" data-part="abdomen" transform="translate(130, 205)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
              <g class="anatomy-hotspot" data-part="hip" transform="translate(130, 242)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
              <g class="anatomy-hotspot" data-part="arm" transform="translate(68, 148)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
              <g class="anatomy-hotspot" data-part="thigh" transform="translate(106, 310)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
              <g class="anatomy-hotspot" data-part="calf" transform="translate(103, 415)">
                <circle r="7" fill="#FACC15" stroke="#09090B" stroke-width="2" />
              </g>
            </svg>

            <!-- Botões rápidos das regiões -->
            <div class="flex flex-wrap justify-center gap-1.5 mt-4">
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-yellow-400 text-zinc-950" data-part="neck">Pescoço</button>
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-zinc-800 text-zinc-300" data-part="chest">Tórax</button>
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-zinc-800 text-zinc-300" data-part="waist">Cintura</button>
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-zinc-800 text-zinc-300" data-part="abdomen">Abdômen</button>
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-zinc-800 text-zinc-300" data-part="hip">Quadril</button>
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-zinc-800 text-zinc-300" data-part="arm">Braços</button>
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-zinc-800 text-zinc-300" data-part="thigh">Coxas</button>
              <button class="guide-pill px-2.5 py-1 rounded-lg text-xs font-bold bg-zinc-800 text-zinc-300" data-part="calf">Panturrilhas</button>
            </div>
          </div>

          <!-- Coluna Direita: Explicação Técnica Detalhada -->
          <div class="lg:col-span-7 bg-zinc-900 border border-zinc-800 rounded-2xl p-6 flex flex-col justify-between">
            <div class="space-y-5">
              <div class="border-b border-zinc-800 pb-4">
                <span class="text-xs font-bold uppercase tracking-wider text-yellow-400">Ponto Anatômico Selecionado</span>
                <h3 id="guide-part-title" class="text-2xl font-extrabold text-white mt-1">Circunferência do Pescoço</h3>
              </div>

              <div class="bg-zinc-950 border border-zinc-800 rounded-xl p-4">
                <h4 class="text-xs font-bold uppercase text-yellow-400 mb-1 flex items-center gap-1.5">
                  <i data-lucide="map-pin" class="w-4 h-4"></i>
                  <span>Local Exato da Fita Métrica</span>
                </h4>
                <p id="guide-part-location" class="text-sm text-zinc-200 leading-relaxed"></p>
              </div>

              <div class="bg-zinc-950 border border-zinc-800 rounded-xl p-4">
                <h4 class="text-xs font-bold uppercase text-emerald-400 mb-1 flex items-center gap-1.5">
                  <i data-lucide="check-square" class="w-4 h-4"></i>
                  <span>Como Realizar a Medição</span>
                </h4>
                <p id="guide-part-howto" class="text-sm text-zinc-200 leading-relaxed"></p>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="bg-zinc-950 border border-zinc-800 rounded-xl p-4">
                  <h4 class="text-xs font-bold uppercase text-blue-400 mb-1 flex items-center gap-1.5">
                    <i data-lucide="user-check" class="w-4 h-4"></i>
                    <span>Postura do Aluno</span>
                  </h4>
                  <p id="guide-part-posture" class="text-xs text-zinc-300 leading-relaxed"></p>
                </div>

                <div class="bg-zinc-950 border border-red-500/30 rounded-xl p-4">
                  <h4 class="text-xs font-bold uppercase text-red-400 mb-1 flex items-center gap-1.5">
                    <i data-lucide="alert-octagon" class="w-4 h-4"></i>
                    <span>Cuidados para Evitar Erros</span>
                  </h4>
                  <p id="guide-part-errors" class="text-xs text-zinc-300 leading-relaxed"></p>
                </div>
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-zinc-800 flex items-center justify-between text-xs text-zinc-400">
              <span>Padrão Internacional ISAK / Marinha Americana</span>
              <span class="text-yellow-400 font-semibold">Precisão: 0,1 cm</span>
            </div>
          </div>
        </div>
      </div>

      <!-- =====================================================================
           VIEW 4: GERENCIAR PROFISSIONAIS (EXCLUSIVO ADMINISTRADOR PRINCIPAL)
           ===================================================================== -->
      <div id="view-profissionais" class="app-view hidden space-y-6 fade-in">
        <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
          <span class="text-xs font-bold uppercase tracking-wider text-yellow-400">Controle de Acesso</span>
          <h2 class="text-2xl font-extrabold text-white">Gerenciar Profissionais</h2>
          <p class="text-sm text-zinc-400">Autorize os e-mails Google dos avaliadores e defina suas alas e unidades permitidas.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Formulário de Cadastro de Profissional -->
          <form id="pro-form" class="lg:col-span-5 bg-zinc-900 border border-zinc-800 p-6 rounded-2xl space-y-4 h-fit">
            <input type="hidden" id="pro-id" />
            <h3 id="pro-form-title" class="text-base font-bold text-white border-b border-zinc-800 pb-3">Autorizar Novo Profissional</h3>

            <div>
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Nome Completo *</label>
              <input id="pro-name" type="text" required placeholder="Ex: Dra. Mariana Costa" class="dm-input" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">E-mail Google Autorizado *</label>
              <input id="pro-email" type="email" required placeholder="avaliador@gmail.com" class="dm-input" />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Telefone</label>
                <input id="pro-phone" type="tel" placeholder="(84) 98888-7777" class="dm-input" />
              </div>
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Função / Cargo</label>
                <input id="pro-role-title" type="text" placeholder="Ex: Avaliador Físico" class="dm-input" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Ala Autorizada *</label>
                <select id="pro-wing" required class="dm-input">
                  <option value="ambas">Ambas (Masculina e Feminina)</option>
                  <option value="masculina">Somente Ala Masculina</option>
                  <option value="feminina">Somente Ala Feminina</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Unidade Autorizada *</label>
                <select id="pro-unit" required class="dm-input"></select>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Status de Acesso *</label>
              <select id="pro-status" required class="dm-input">
                <option value="ativo">Ativo (Acesso Liberado)</option>
                <option value="inativo">Inativo (Acesso Bloqueado)</option>
              </select>
            </div>

            <div class="flex justify-end gap-2 pt-3 border-t border-zinc-800">
              <button type="button" id="btn-cancel-pro" class="btn-dark text-xs">Limpar</button>
              <button type="submit" class="btn-yellow text-xs">
                <i data-lucide="user-check" class="w-4 h-4"></i>
                <span>Salvar Profissional</span>
              </button>
            </div>
          </form>

          <!-- Lista de Profissionais -->
          <div class="lg:col-span-7 space-y-3" id="pros-list"></div>
        </div>
      </div>

      <!-- =====================================================================
           VIEW 5: UNIDADES DA ACADEMIA (MULTI-UNIDADES)
           ===================================================================== -->
      <div id="view-unidades" class="app-view hidden space-y-6 fade-in">
        <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
          <span class="text-xs font-bold uppercase tracking-wider text-yellow-400">Expansão & Filiais</span>
          <h2 class="text-2xl font-extrabold text-white">Cadastro de Unidades</h2>
          <p class="text-sm text-zinc-400">Gerencie múltiplas unidades da academia com dados e relatórios separados.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <form id="unit-form" class="lg:col-span-5 bg-zinc-900 border border-zinc-800 p-6 rounded-2xl space-y-4 h-fit">
            <input type="hidden" id="unit-id" />
            <h3 class="text-base font-bold text-white border-b border-zinc-800 pb-3">Cadastrar / Editar Unidade</h3>

            <div>
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Nome da Unidade *</label>
              <input id="unit-name" type="text" required placeholder="Ex: Unidade Ponta Negra" class="dm-input" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Endereço Completo *</label>
              <input id="unit-address" type="text" required placeholder="Av. Engenheiro Roberto Freire, 1200" class="dm-input" />
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Cidade *</label>
                <input id="unit-city" type="text" required placeholder="Natal" class="dm-input" />
              </div>
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Estado (UF) *</label>
                <input id="unit-state" type="text" maxlength="2" required placeholder="RN" class="dm-input uppercase" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Telefone da Unidade *</label>
              <input id="unit-phone" type="tel" required placeholder="(84) 3200-0000" class="dm-input" />
            </div>

            <div class="flex justify-end gap-2 pt-3 border-t border-zinc-800">
              <button type="submit" class="btn-yellow text-xs">
                <i data-lucide="building-2" class="w-4 h-4"></i>
                <span>Salvar Unidade</span>
              </button>
            </div>
          </form>

          <div class="lg:col-span-7 space-y-3" id="units-list"></div>
        </div>
      </div>

      <!-- =====================================================================
           VIEW 6: CONFIGURAÇÕES DA ACADEMIA & BACKUP
           ===================================================================== -->
      <div id="view-configuracoes" class="app-view hidden space-y-6 fade-in">
        <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
          <span class="text-xs font-bold uppercase tracking-wider text-yellow-400">Identidade Institucional & Dados</span>
          <h2 class="text-2xl font-extrabold text-white">Configurações da Academia e Backup</h2>
          <p class="text-sm text-zinc-400">Estes dados aparecem no cabeçalho das fichas antropométricas impressas em PDF.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <form id="gym-settings-form" class="lg:col-span-7 bg-zinc-900 border border-zinc-800 p-6 rounded-2xl space-y-4">
            <h3 class="text-base font-bold text-white border-b border-zinc-800 pb-3">Dados da Matriz / Marca</h3>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Nome da Academia *</label>
                <input id="cfg-gym-name" type="text" required placeholder="Dolphin Med's Academia" class="dm-input" />
              </div>
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Nome da Unidade Principal *</label>
                <input id="cfg-unit-name" type="text" required placeholder="Unidade Matriz" class="dm-input" />
              </div>

              <!-- UPLOAD DE LOGOTIPO DIRETO DA GALERIA -->
              <div class="sm:col-span-2 bg-zinc-950 border border-zinc-800 rounded-xl p-4">
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-2">Logotipo da Academia (Galeria de Fotos)</label>
                <div class="flex flex-col sm:flex-row items-center gap-4">
                  <div id="cfg-logo-preview-box" class="w-20 h-20 rounded-xl bg-zinc-900 border border-zinc-700 flex items-center justify-center overflow-hidden shrink-0">
                    <i data-lucide="image" class="w-7 h-7 text-zinc-500"></i>
                  </div>
                  <div class="flex-1 w-full space-y-2">
                    <input id="cfg-logo-file" type="file" accept="image/*" class="hidden" />
                    <div class="flex flex-wrap gap-2">
                      <button type="button" onclick="document.getElementById('cfg-logo-file').click()" class="btn-dark text-xs py-2 px-3.5 border-yellow-400/40 text-yellow-400">
                        <i data-lucide="image-plus" class="w-4 h-4"></i>
                        <span>Escolher da Galeria</span>
                      </button>
                      <button type="button" id="btn-remove-logo" class="hidden btn-dark text-xs py-2 px-3 text-red-300 hover:border-red-500/40">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        <span>Remover</span>
                      </button>
                    </div>
                    <p class="text-[11px] text-zinc-400">Formatos: PNG, JPG ou WEBP. A imagem é otimizada automaticamente para o banco e impressão A4.</p>
                  </div>
                </div>
              </div>

              <div class="sm:col-span-2">
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Endereço Completo *</label>
                <input id="cfg-address" type="text" required placeholder="Rua Principal, 500 - Centro" class="dm-input" />
              </div>
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Cidade *</label>
                <input id="cfg-city" type="text" required placeholder="Tibau do Sul" class="dm-input" />
              </div>
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Estado (UF) *</label>
                  <input id="cfg-state" type="text" maxlength="2" required placeholder="RN" class="dm-input uppercase" />
                </div>
                <div>
                  <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">País *</label>
                  <input id="cfg-country" type="text" required value="Brasil" class="dm-input" />
                </div>
              </div>
              <div>
                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Telefone Institucional *</label>
                <input id="cfg-phone" type="tel" required placeholder="(84) 99999-0000" class="dm-input" />
              </div>
            </div>

            <div class="pt-4 border-t border-zinc-800 flex justify-end">
              <button type="submit" class="btn-yellow">
                <i data-lucide="save" class="w-4 h-4"></i>
                <span>Salvar Configurações</span>
              </button>
            </div>
          </form>

          <!-- Painel de Backup, Exportação e Restauração -->
          <div class="lg:col-span-5 bg-zinc-900 border border-zinc-800 p-6 rounded-2xl space-y-4 h-fit">
            <h3 class="text-base font-bold text-white border-b border-zinc-800 pb-3 flex items-center gap-2">
              <i data-lucide="database-backup" class="w-5 h-5 text-yellow-400"></i>
              <span>Backup & Recuperação de Dados</span>
            </h3>
            <p class="text-xs text-zinc-400 leading-relaxed">
              Exporte uma cópia completa (JSON) de todas as unidades, profissionais, alunos e avaliações armazenados na nuvem ou restaure um backup anterior.
            </p>

            <button id="btn-export-backup" class="btn-yellow w-full text-sm">
              <i data-lucide="download" class="w-4 h-4"></i>
              <span>Exportar Backup Completo (.JSON)</span>
            </button>

            <div class="pt-3 border-t border-zinc-800">
              <label class="block text-xs font-bold uppercase text-zinc-400 mb-2">Importar / Restaurar Backup (.JSON)</label>
              <input id="input-import-backup" type="file" accept=".json" class="dm-input text-xs" />
            </div>
          </div>
        </div>
      </div>

      <!-- =====================================================================
           VIEW 7: GUIA DE SEGURANÇA E REGRAS FIREBASE (DOCUMENTAÇÃO TÉCNICA)
           ===================================================================== -->
      <div id="view-firebase-docs" class="app-view hidden space-y-6 fade-in">
        <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl">
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-400">Infraestrutura & Segurança</span>
          <h2 class="text-2xl font-extrabold text-white">Configuração Firebase & Regras de Segurança</h2>
          <p class="text-sm text-zinc-400">Instruções para ativar o Login Google, domínios autorizados e regras de proteção no Cloud Firestore.</p>
        </div>

        <div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl space-y-4 text-sm text-zinc-300">
          <h3 class="font-bold text-yellow-400 text-base">1. Como configurar no Console do Firebase (dolphin-med-s)</h3>
          <ol class="list-decimal list-inside space-y-2 text-xs sm:text-sm">
            <li>Acesse <strong>console.firebase.google.com</strong> e abra o projeto <code>dolphin-med-s</code>.</li>
            <li>Vá em <strong>Authentication &gt; Sign-in method</strong> e ative o provedor <strong>Google</strong>.</li>
            <li>Em <strong>Authentication &gt; Settings &gt; Authorized domains</strong>, adicione o domínio onde este arquivo HTML está hospedado (ex: <code>localhost</code> ou seu domínio próprio).</li>
            <li>Vá em <strong>Firestore Database</strong>, crie o banco em modo de produção e cole as regras abaixo na aba <strong>Regras (Rules)</strong>.</li>
          </ol>

          <h3 class="font-bold text-yellow-400 text-base pt-3">2. Regras de Segurança Permanentes do Cloud Firestore</h3>
          <pre class="bg-zinc-950 border border-zinc-800 p-4 rounded-xl text-xs text-emerald-300 overflow-x-auto leading-relaxed">rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    function isOwner() {
      return request.auth != null &amp;&amp; (
        !exists(/databases/$(database)/documents/dolphin_meds_meta/owner) ||
        get(/databases/$(database)/documents/dolphin_meds_meta/owner).data.email == request.auth.token.email
      );
    }

    function isActivePro() {
      return request.auth != null &amp;&amp;
        exists(/databases/$(database)/documents/dolphin_meds_pros/$(request.auth.token.email)) &amp;&amp;
        get(/databases/$(database)/documents/dolphin_meds_pros/$(request.auth.token.email)).data.status == 'ativo';
    }

    function hasAccess() {
      return isOwner() || isActivePro();
    }

    match /dolphin_meds_meta/{doc} {
      allow read: if request.auth != null;
      allow write: if isOwner();
    }

    match /dolphin_meds_pros/{email} {
      allow read: if request.auth != null;
      allow write: if isOwner();
    }

    match /{collection}/{doc} {
      allow read, write: if hasAccess() &amp;&amp; collection in [
        'dolphin_meds_units',
        'dolphin_meds_students',
        'dolphin_meds_evaluations'
      ];
    }
  }
}</pre>
        </div>
      </div>

    </main>
  </div>

  <!-- =========================================================================
       ÁREA EXCLUSIVA PARA IMPRESSÃO A4 BRANCA (OCULTA NA TELA, VISÍVEL NO PRINT)
       ========================================================================= -->
  <div id="print-area"></div>

  <!-- =========================================================================
       FIREBASE SDK + LÓGICA COMPLETA DA PLATAFORMA DOLPHIN MED'S
       ========================================================================= -->
  <script type="module">
    // npm install firebase
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    // TODO: Add SDKs for Firebase products that you want to use
    // https://firebase.google.com/docs/web/setup#available-libraries
    import {
      getAuth,
      GoogleAuthProvider,
      signInWithPopup,
      signInWithRedirect,
      getRedirectResult,
      signOut,
      onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc,
      addDoc,
      updateDoc,
      deleteDoc,
      collection,
      onSnapshot
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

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
    const auth = getAuth(app);
    const db = getFirestore(app);
    const googleProvider = new GoogleAuthProvider();
    googleProvider.setCustomParameters({ prompt: "select_account" });

    // =========================================================================
    // ESTADO GLOBAL DA APLICAÇÃO
    // =========================================================================
    const state = {
      user: null,
      profile: null,
      activeUnitId: "matriz",
      currentAla: "Masculino",
      pendingLogoDataUrl: "",
      gymConfig: {
        gymName: "Dolphin Med's Academia",
        unitName: "Unidade Matriz",
        logoUrl: "",
        address: "Endereço não configurado",
        city: "Tibau do Sul",
        state: "RN",
        country: "Brasil",
        phone: "(84) 0000-0000"
      },
      units: [],
      pros: [],
      students: [],
      evaluations: [],
      selectedEvalId: null,
      chartInstance: null,
      unsubscribers: []
    };

    // =========================================================================
    // UTILITÁRIOS DE UI (TOASTS, MODAL, FORMATAÇÃO BRASILEIRA)
    // =========================================================================
    function showToast(message, type = "info") {
      const container = document.getElementById("toast-container");
      const toast = document.createElement("div");
      const colors = {
        success: "bg-zinc-900 border-emerald-500 text-emerald-300",
        error: "bg-zinc-900 border-red-500 text-red-300",
        warning: "bg-zinc-900 border-yellow-400 text-yellow-300",
        info: "bg-zinc-900 border-zinc-700 text-white"
      };
      toast.className = `pointer-events-auto border-l-4 ${colors[type] || colors.info} p-4 rounded-xl shadow-2xl text-sm font-medium fade-in flex items-center justify-between gap-3`;
      toast.innerHTML = `<span>${message}</span>`;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = "0";
        toast.style.transition = "opacity 0.3s";
        setTimeout(() => toast.remove(), 300);
      }, 4000);
    }

    function showConfirmModal(title, message) {
      return new Promise((resolve) => {
        const backdrop = document.getElementById("modal-backdrop");
        document.getElementById("modal-title").textContent = title;
        document.getElementById("modal-message").textContent = message;
        backdrop.classList.remove("hidden");
        backdrop.classList.add("flex");

        const cleanup = (result) => {
          backdrop.classList.add("hidden");
          backdrop.classList.remove("flex");
          resolve(result);
        };

        document.getElementById("modal-confirm").onclick = () => cleanup(true);
        document.getElementById("modal-cancel").onclick = () => cleanup(false);
      });
    }

    function formatDateBR(isoDate) {
      if (!isoDate) return "Não informado";
      const parts = isoDate.split("-");
      if (parts.length !== 3) return isoDate;
      return `${parts[2]}/${parts[1]}/${parts[0]}`;
    }

    function formatNumberBR(num, decimals = 1) {
      if (num === null || num === undefined || isNaN(num)) return "Não informado";
      return Number(num).toLocaleString("pt-BR", {
        minimumFractionDigits: decimals,
        maximumFractionDigits: decimals
      });
    }

    function calculateAge(dobString) {
      if (!dobString) return null;
      const dob = new Date(dobString + "T00:00:00");
      const diff = Date.now() - dob.getTime();
      const ageDate = new Date(diff);
      return Math.abs(ageDate.getUTCFullYear() - 1970);
    }

    // =========================================================================
    // CÁLCULOS CIENTÍFICOS (IMC & MÉTODO DA MARINHA AMERICANA - US NAVY)
    // =========================================================================
    function calculateBMI(weightKg, heightCm) {
      if (!weightKg || !heightCm || heightCm <= 0) return null;
      const heightM = heightCm / 100;
      const bmi = weightKg / (heightM * heightM);
      let classification = "Peso Normal";
      if (bmi < 18.5) classification = "Abaixo do Peso";
      else if (bmi < 25) classification = "Peso Normal";
      else if (bmi < 30) classification = "Sobrepeso";
      else if (bmi < 35) classification = "Obesidade Grau I";
      else if (bmi < 40) classification = "Obesidade Grau II";
      else classification = "Obesidade Grau III";

      return { value: bmi, classification };
    }

    function calculateUSNavyBodyFat(sex, heightCm, neckCm, abdomenCm, waistCm, hipCm) {
      if (!heightCm || !neckCm) return null;

      if (sex === "Masculino") {
        if (!abdomenCm || abdomenCm <= neckCm) return null;
        const logDiff = Math.log10(abdomenCm - neckCm);
        const logHeight = Math.log10(heightCm);
        const density = 1.0324 - 0.19077 * logDiff + 0.15456 * logHeight;
        const bf = 495 / density - 450;
        return bf > 1 && bf < 70 ? bf : null;
      } else {
        if (!waistCm || !hipCm || (waistCm + hipCm) <= neckCm) return null;
        const logDiff = Math.log10(waistCm + hipCm - neckCm);
        const logHeight = Math.log10(heightCm);
        const density = 1.29579 - 0.35004 * logDiff + 0.22100 * logHeight;
        const bf = 495 / density - 450;
        return bf > 1 && bf < 70 ? bf : null;
      }
    }

    function calculatePollock3(sex, age, f1, f2, f3) {
      if (!age || !f1 || !f2 || !f3) return null;
      const sum = f1 + f2 + f3;
      let density = 0;
      if (sex === "Masculino") {
        density = 1.10938 - (0.0008267 * sum) + (0.0000016 * sum * sum) - (0.0002574 * age);
      } else {
        density = 1.0994921 - (0.0009929 * sum) + (0.0000023 * sum * sum) - (0.0001392 * age);
      }
      const bf = (495 / density) - 450;
      return bf > 1 && bf < 70 ? bf : null;
    }

    // =========================================================================
    // AUTENTICAÇÃO GOOGLE & VERIFICAÇÃO DE PERMISSÃO NO FIRESTORE
    // =========================================================================
    let isLoggingIn = false;

    function formatAuthErrorMessage(error) {
      const code = error?.code || "erro";
      if (code === "auth/network-request-failed") {
        const isEmbedded = window.self !== window.top;
        return (
          "Falha de rede com o Google (auth/network-request-failed). Verifique sua conexão com a internet, desative bloqueadores de anúncios/VPN/DNS privado temporariamente" +
          (isEmbedded ? " e tente abrir a página diretamente no navegador (fora de visualizador/iframe)." : ".")
        );
      }
      if (code === "auth/unauthorized-domain") {
        return `Domínio (${window.location.hostname}) não autorizado no Firebase Console. Adicione este domínio em Authentication > Settings > Authorized domains.`;
      }
      return `Erro ao autenticar com Google (${code}): ${error?.message || "Erro desconhecido"}`;
    }

    async function handleGoogleSignIn() {
      if (isLoggingIn) return;
      isLoggingIn = true;

      const btnLogin = document.getElementById("btn-google-login");
      const loadingEl = document.getElementById("auth-loading");
      const errEl = document.getElementById("auth-error-box");

      if (!navigator.onLine) {
        if (errEl) {
          errEl.classList.remove("hidden");
          errEl.textContent = "Sem conexão com a internet no momento. Reconecte-se para entrar com o Google.";
        }
        isLoggingIn = false;
        return;
      }

      if (btnLogin) btnLogin.disabled = true;
      if (loadingEl) loadingEl.classList.remove("hidden");
      if (errEl) {
        errEl.classList.add("hidden");
        errEl.textContent = "";
      }

      try {
        await signInWithPopup(auth, googleProvider);
      } catch (error) {
        console.error("Google Sign-In error:", error);

        const popupOnlyFallbackCodes = [
          "auth/popup-blocked",
          "auth/operation-not-supported-in-this-environment"
        ];

        if (popupOnlyFallbackCodes.includes(error.code)) {
          try {
            if (errEl) {
              errEl.classList.remove("hidden");
              errEl.textContent = "Pop-up bloqueado neste ambiente. Redirecionando para o login Google...";
            }
            await signInWithRedirect(auth, googleProvider);
            return;
          } catch (redirErr) {
            error = redirErr;
          }
        }

        if (loadingEl) loadingEl.classList.add("hidden");
        if (errEl) {
          errEl.classList.remove("hidden");
          errEl.textContent = formatAuthErrorMessage(error);
        }
      } finally {
        isLoggingIn = false;
        if (btnLogin) btnLogin.disabled = false;
      }
    }

    const googleLoginBtn = document.getElementById("btn-google-login");
    if (googleLoginBtn) {
      googleLoginBtn.addEventListener("click", handleGoogleSignIn);
    }

    // Garante que o resultado de redirecionamento (se usado) seja processado
    getRedirectResult(auth).catch((err) => {
      const errEl = document.getElementById("auth-error-box");
      if (err && errEl) {
        errEl.classList.remove("hidden");
        errEl.textContent = formatAuthErrorMessage(err);
      }
    });

    async function handleLogout() {
      state.unsubscribers.forEach((unsub) => unsub());
      state.unsubscribers = [];
      await signOut(auth);
      showToast("Sessão encerrada com segurança.", "info");
    }

    document.getElementById("btn-logout").addEventListener("click", handleLogout);
    document.getElementById("btn-mobile-logout").addEventListener("click", handleLogout);
    document.getElementById("btn-unauth-logout").addEventListener("click", handleLogout);

    onAuthStateChanged(auth, async (user) => {
      const authScreen = document.getElementById("auth-screen");
      const unauthScreen = document.getElementById("unauthorized-screen");
      const appShell = document.getElementById("app-shell");
      document.getElementById("auth-loading").classList.add("hidden");

      if (!user) {
        state.user = null;
        state.profile = null;
        authScreen.classList.remove("hidden");
        unauthScreen.classList.add("hidden");
        appShell.classList.add("hidden");
        return;
      }

      state.user = user;
      const email = user.email.toLowerCase();

      try {
        const ownerRef = doc(db, "dolphin_meds_meta", "owner");
        const ownerSnap = await getDoc(ownerRef);

        if (!ownerSnap.exists()) {
          await setDoc(ownerRef, {
            email: email,
            name: user.displayName || "Administrador Principal",
            createdAt: new Date().toISOString()
          });
          await setDoc(doc(db, "dolphin_meds_units", "matriz"), {
            name: "Unidade Matriz",
            address: "Endereço Principal",
            city: "Tibau do Sul",
            state: "RN",
            phone: "(84) 0000-0000"
          });
          state.profile = {
            name: user.displayName || "Administrador Principal",
            email: email,
            role: "admin",
            wing: "ambas",
            unitId: "all",
            status: "ativo"
          };
        } else if (ownerSnap.data().email === email) {
          state.profile = {
            name: user.displayName || ownerSnap.data().name,
            email: email,
            role: "admin",
            wing: "ambas",
            unitId: "all",
            status: "ativo"
          };
        } else {
          const proRef = doc(db, "dolphin_meds_pros", email);
          const proSnap = await getDoc(proRef);
          if (!proSnap.exists() || proSnap.data().status !== "ativo") {
            authScreen.classList.add("hidden");
            appShell.classList.add("hidden");
            unauthScreen.classList.remove("hidden");
            unauthScreen.classList.add("flex");
            document.getElementById("unauth-email").textContent = email;
            return;
          }
          const pData = proSnap.data();
          state.profile = {
            name: pData.name,
            email: email,
            role: "pro",
            wing: pData.wing || "ambas",
            unitId: pData.unitId || "matriz",
            status: pData.status
          };
        }

        authScreen.classList.add("hidden");
        unauthScreen.classList.add("hidden");
        appShell.classList.remove("hidden");

        setupUserInterface();
        initRealtimeListeners();
      } catch (err) {
        console.error(err);
        showToast("Erro ao validar permissões no Firestore: " + err.message, "error");
      }
    });

    // =========================================================================
    // CONFIGURAÇÃO DA INTERFACE CONFORME PERMISSÕES DO USUÁRIO
    // =========================================================================
    function setupUserInterface() {
      const { user, profile } = state;
      const photoUrl = user.photoURL || "https://placehold.co/80x80/18181B/FACC15?text=DM";
      document.getElementById("user-photo").src = photoUrl;
      document.getElementById("mobile-user-photo").src = photoUrl;
      document.getElementById("user-name").textContent = profile.name;
      document.getElementById("user-role-badge").textContent =
        profile.role === "admin"
          ? "Administrador Principal"
          : `Profissional • Ala ${profile.wing.toUpperCase()}`;

      const adminSection = document.getElementById("admin-menu-section");
      if (profile.role !== "admin") {
        adminSection.classList.add("hidden");
      } else {
        adminSection.classList.remove("hidden");
      }

      const btnMasc = document.getElementById("nav-ala-masculina");
      const btnFem = document.getElementById("nav-ala-feminina");
      const quickMasc = document.getElementById("quick-ala-masc");
      const quickFem = document.getElementById("quick-ala-fem");

      if (profile.wing === "masculina") {
        btnFem.classList.add("hidden");
        quickFem.classList.add("hidden");
      } else if (profile.wing === "feminina") {
        btnMasc.classList.add("hidden");
        quickMasc.classList.add("hidden");
      } else {
        btnMasc.classList.remove("hidden");
        btnFem.classList.remove("hidden");
        quickMasc.classList.remove("hidden");
        quickFem.classList.remove("hidden");
      }

      const mobileNav = document.getElementById("mobile-nav-links");
      mobileNav.innerHTML = document.getElementById("desktop-nav").innerHTML;
      mobileNav.querySelectorAll(".nav-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          navigateTo(btn.dataset.view);
          document.getElementById("mobile-drawer").classList.add("hidden");
        });
      });

      lucide.createIcons();
    }

    function updateBrandLogos() {
      const logoUrl = state.gymConfig.logoUrl;
      const sidebarLogo = document.getElementById("sidebar-logo-container");
      const mobileLogo = document.getElementById("mobile-logo-container");

      if (logoUrl) {
        sidebarLogo.innerHTML = `<img src="${logoUrl}" alt="Logo" class="w-full h-full object-cover" />`;
        mobileLogo.innerHTML = `<img src="${logoUrl}" alt="Logo" class="w-full h-full object-cover" />`;
      } else {
        sidebarLogo.innerHTML = `<i data-lucide="activity" class="w-6 h-6 stroke-[2.5]"></i>`;
        mobileLogo.innerHTML = `<i data-lucide="activity" class="w-5 h-5 stroke-[2.5]"></i>`;
        lucide.createIcons();
      }
    }

    // =========================================================================
    // LISTENERS EM TEMPO REAL (CLOUD FIRESTORE)
    // =========================================================================
    function initRealtimeListeners() {
      state.unsubscribers.forEach((u) => u());
      state.unsubscribers = [];

      // 1. Configurações da Academia
      const unsubConfig = onSnapshot(doc(db, "dolphin_meds_meta", "gym_config"), (snap) => {
        if (snap.exists()) {
          state.gymConfig = { ...state.gymConfig, ...snap.data() };
          document.getElementById("sidebar-gym-name").textContent = state.gymConfig.gymName;
          updateBrandLogos();
          fillSettingsForm();
        }
      });

      // 2. Unidades
      const unsubUnits = onSnapshot(collection(db, "dolphin_meds_units"), (snap) => {
        state.units = snap.docs.map((d) => ({ id: d.id, ...d.data() }));
        if (state.units.length === 0) {
          state.units = [{ id: "matriz", name: "Unidade Matriz", city: "Tibau do Sul", state: "RN", address: "", phone: "" }];
        }
        if (state.profile.role === "pro" && state.profile.unitId !== "all") {
          state.activeUnitId = state.profile.unitId;
        } else if (!state.units.some((u) => u.id === state.activeUnitId)) {
          state.activeUnitId = state.units[0].id;
        }
        populateUnitSelectors();
        renderUnitsList();
        refreshAllViews();
      });

      // 3. Profissionais
      const unsubPros = onSnapshot(collection(db, "dolphin_meds_pros"), (snap) => {
        state.pros = snap.docs.map((d) => ({ id: d.id, ...d.data() }));
        renderProsList();
        populateProfessionalSelect();
        refreshDashboard();
      });

      // 4. Alunos
      const unsubStudents = onSnapshot(collection(db, "dolphin_meds_students"), (snap) => {
        state.students = snap.docs.map((d) => ({ id: d.id, ...d.data() }));
        refreshAllViews();
      });

      // 5. Avaliações
      const unsubEvals = onSnapshot(collection(db, "dolphin_meds_evaluations"), (snap) => {
        state.evaluations = snap.docs.map((d) => ({ id: d.id, ...d.data() }));
        refreshAllViews();
      });

      state.unsubscribers.push(unsubConfig, unsubUnits, unsubPros, unsubStudents, unsubEvals);
    }

    // =========================================================================
    // NAVEGAÇÃO ENTRE TELAS E SUB-ABAS
    // =========================================================================
    window.navigateTo = function (viewName) {
      if (viewName === "ala-masculina" && state.profile.wing === "feminina") {
        showToast("Seu perfil tem acesso exclusivo à Ala Feminina.", "error");
        return;
      }
      if (viewName === "ala-feminina" && state.profile.wing === "masculina") {
        showToast("Seu perfil tem acesso exclusivo à Ala Masculina.", "error");
        return;
      }

      document.querySelectorAll(".app-view").forEach((v) => v.classList.add("hidden"));
      document.querySelectorAll(".nav-btn").forEach((b) => b.classList.remove("bg-zinc-800", "text-yellow-400"));

      document.querySelectorAll(`.nav-btn[data-view="${viewName}"]`).forEach((b) => {
        b.classList.add("bg-zinc-800", "text-yellow-400");
      });

      if (viewName === "ala-masculina" || viewName === "ala-feminina") {
        state.currentAla = viewName === "ala-masculina" ? "Masculino" : "Feminino";
        document.getElementById("view-ala").classList.remove("hidden");
        configureAlaView();
        switchAlaSubtab("students-list");
      } else {
        const target = document.getElementById(`view-${viewName}`);
        if (target) target.classList.remove("hidden");
      }
      lucide.createIcons();
    };

    document.querySelectorAll("#desktop-nav .nav-btn").forEach((btn) => {
      btn.addEventListener("click", () => navigateTo(btn.dataset.view));
    });

    document.getElementById("btn-mobile-menu").addEventListener("click", () => {
      document.getElementById("mobile-drawer").classList.remove("hidden");
    });
    document.getElementById("btn-close-mobile-menu").addEventListener("click", () => {
      document.getElementById("mobile-drawer").classList.add("hidden");
    });

    // =========================================================================
    // SELETORES DE UNIDADE ATIVA
    // =========================================================================
    function populateUnitSelectors() {
      const availableUnits =
        state.profile.role === "admin" || state.profile.unitId === "all"
          ? state.units
          : state.units.filter((u) => u.id === state.profile.unitId);

      const optionsHtml = availableUnits.map((u) => `<option value="${u.id}">${u.name}</option>`).join("");
      ["active-unit-selector", "mobile-unit-selector", "student-unit"].forEach((id) => {
        const el = document.getElementById(id);
        if (el) {
          el.innerHTML = optionsHtml;
          el.value = state.activeUnitId;
        }
      });

      const proUnitEl = document.getElementById("pro-unit");
      if (proUnitEl) {
        proUnitEl.innerHTML =
          `<option value="all">Todas as Unidades</option>` +
          state.units.map((u) => `<option value="${u.id}">${u.name}</option>`).join("");
      }

      const activeUnitObj = state.units.find((u) => u.id === state.activeUnitId);
      document.getElementById("mobile-unit-label").textContent = activeUnitObj ? activeUnitObj.name : "Unidade";
    }

    function handleUnitChange(newUnitId) {
      state.activeUnitId = newUnitId;
      document.getElementById("active-unit-selector").value = newUnitId;
      document.getElementById("mobile-unit-selector").value = newUnitId;
      const activeUnitObj = state.units.find((u) => u.id === newUnitId);
      document.getElementById("mobile-unit-label").textContent = activeUnitObj ? activeUnitObj.name : "Unidade";
      refreshAllViews();
      showToast(`Unidade alterada para: ${activeUnitObj?.name || newUnitId}`, "info");
    }

    document.getElementById("active-unit-selector").addEventListener("change", (e) => handleUnitChange(e.target.value));
    document.getElementById("mobile-unit-selector").addEventListener("change", (e) => handleUnitChange(e.target.value));

    // =========================================================================
    // PAINEL PRINCIPAL (DASHBOARD)
    // =========================================================================
    function refreshDashboard() {
      const unitStudents = state.students.filter((s) => s.unitId === state.activeUnitId);
      const maleStudents = unitStudents.filter((s) => s.sex === "Masculino");
      const femaleStudents = unitStudents.filter((s) => s.sex === "Feminino");
      const unitEvals = state.evaluations.filter((e) => e.unitId === state.activeUnitId);

      document.getElementById("kpi-total-students").textContent = unitStudents.length;
      document.getElementById("kpi-male-count").textContent = maleStudents.length;
      document.getElementById("kpi-female-count").textContent = femaleStudents.length;
      document.getElementById("kpi-total-evals").textContent = unitEvals.length;
      document.getElementById("kpi-pros-count").textContent = state.pros.filter((p) => p.status === "ativo").length;
      document.getElementById("kpi-units-count").textContent = state.units.length;

      const allowedEvals = unitEvals
        .filter((ev) => {
          if (state.profile.wing === "masculina") return ev.sex === "Masculino";
          if (state.profile.wing === "feminina") return ev.sex === "Feminino";
          return true;
        })
        .sort((a, b) => (b.date || "").localeCompare(a.date || ""))
        .slice(0, 5);

      const recentBox = document.getElementById("dash-recent-evals");
      if (allowedEvals.length === 0) {
        recentBox.innerHTML = `<p class="text-sm text-zinc-500">Nenhuma avaliação registrada nesta unidade.</p>`;
      } else {
        recentBox.innerHTML = allowedEvals
          .map(
            (ev) => `
          <div class="flex items-center justify-between p-3 rounded-xl bg-zinc-950 border border-zinc-800">
            <div>
              <p class="text-sm font-bold text-white">${ev.studentName}</p>
              <p class="text-xs text-zinc-400">${formatDateBR(ev.date)} • IMC: <strong class="text-yellow-400">${formatNumberBR(ev.bmi, 2)}</strong> ${ev.bodyFat ? `• %G: <strong>${formatNumberBR(ev.bodyFat, 1)}%</strong>` : ""}</p>
            </div>
            <span class="px-2 py-1 rounded-lg text-[11px] font-bold ${ev.sex === "Masculino" ? "bg-blue-500/15 text-blue-300" : "bg-pink-500/15 text-pink-300"}">
              ${ev.sex === "Masculino" ? "MASC" : "FEM"}
            </span>
          </div>
        `
          )
          .join("");
      }

      const upcomingBox = document.getElementById("dash-upcoming-evals");
      const reminders = [];
      unitStudents.forEach((st) => {
        if (state.profile.wing === "masculina" && st.sex !== "Masculino") return;
        if (state.profile.wing === "feminina" && st.sex !== "Feminino") return;
        const stEvals = unitEvals.filter((e) => e.studentId === st.id).sort((a, b) => b.date.localeCompare(a.date));
        if (stEvals.length > 0) {
          const lastDate = new Date(stEvals[0].date + "T00:00:00");
          const nextDate = new Date(lastDate.getTime() + 30 * 24 * 60 * 60 * 1000);
          reminders.push({ student: st, nextDate: nextDate.toISOString().split("T")[0] });
        }
      });

      if (reminders.length === 0) {
        upcomingBox.innerHTML = `<p class="text-sm text-zinc-500">Nenhuma reavaliação programada ainda.</p>`;
      } else {
        upcomingBox.innerHTML = reminders
          .slice(0, 5)
          .map(
            (r) => `
          <div class="flex items-center justify-between p-3 rounded-xl bg-zinc-950 border border-zinc-800">
            <div>
              <p class="text-sm font-bold text-white">${r.student.name}</p>
              <p class="text-xs text-zinc-400">Sugestão de retorno: <strong class="text-yellow-400">${formatDateBR(r.nextDate)}</strong></p>
            </div>
            <button onclick="openNewEvaluationFor('${r.student.id}', '${r.student.sex}')" class="btn-dark text-xs py-1.5 px-3">Avaliar</button>
          </div>
        `
          )
          .join("");
      }
    }

    // =========================================================================
    // ALAS SEPARADAS (MASCULINA & FEMININA): CADASTRO, FICHA E HISTÓRICO
    // =========================================================================
    function configureAlaView() {
      const isMale = state.currentAla === "Masculino";
      const badge = document.getElementById("ala-badge");
      badge.textContent = isMale ? "ALA MASCULINA" : "ALA FEMININA";
      badge.className = isMale
        ? "px-2.5 py-0.5 rounded-full text-xs font-bold uppercase bg-blue-500/20 text-blue-300"
        : "px-2.5 py-0.5 rounded-full text-xs font-bold uppercase bg-pink-500/20 text-pink-300";

      const unitObj = state.units.find((u) => u.id === state.activeUnitId);
      document.getElementById("ala-unit-tag").textContent = unitObj ? unitObj.name : "Unidade";
      document.getElementById("ala-title").textContent = isMale
        ? "Ala Masculina — Alunos & Avaliações"
        : "Ala Feminina — Alunas & Avaliações";
      document.getElementById("btn-new-student-label").textContent = isMale ? "Cadastrar Aluno" : "Cadastrar Aluna";
      document.getElementById("student-sex-display").value = state.currentAla;

      document.getElementById("us-navy-formula-desc").textContent = isMale
        ? "Para Homens: utiliza Altura (cm), Circunferência Abdominal (cm) e Circunferência do Pescoço (cm)."
        : "Para Mulheres: utiliza Altura (cm), Circunferência da Cintura (cm), Circunferência do Quadril (cm) e Pescoço (cm).";

      document.getElementById("fold-1-label").textContent = isMale ? "Dobra Peitoral (mm)" : "Dobra Tríceps (mm)";
      document.getElementById("fold-2-label").textContent = isMale ? "Dobra Abdominal (mm)" : "Dobra Suprailíaca (mm)";
      document.getElementById("fold-3-label").textContent = "Dobra Coxa (mm)";

      renderStudentsList();
      populateStudentSelects();
    }

    function switchAlaSubtab(tabName) {
      document.querySelectorAll(".ala-subtab").forEach((btn) => {
        btn.classList.remove("bg-yellow-400", "text-zinc-950");
        btn.classList.add("bg-zinc-900", "text-zinc-300");
      });
      const activeBtn = document.getElementById(`tab-${tabName}`);
      if (activeBtn) {
        activeBtn.classList.remove("bg-zinc-900", "text-zinc-300");
        activeBtn.classList.add("bg-yellow-400", "text-zinc-950");
      }

      document.querySelectorAll(".ala-panel").forEach((p) => p.classList.add("hidden"));
      const targetPanel = document.getElementById(`panel-${tabName}`);
      if (targetPanel) {
        targetPanel.classList.remove("hidden");
      }
      lucide.createIcons();
    }

    document.getElementById("tab-students-list").addEventListener("click", () => switchAlaSubtab("students-list"));
    document.getElementById("tab-student-form").addEventListener("click", () => {
      resetStudentForm();
      switchAlaSubtab("student-form");
    });
    document.getElementById("tab-evaluation-form").addEventListener("click", () => {
      prepareEvaluationForm();
      switchAlaSubtab("evaluation-form");
    });
    document.getElementById("tab-student-history").addEventListener("click", () => {
      switchAlaSubtab("student-history");
      renderStudentHistory();
    });

    document.getElementById("btn-show-new-student").addEventListener("click", () => {
      resetStudentForm();
      switchAlaSubtab("student-form");
    });
    document.getElementById("btn-cancel-student").addEventListener("click", () => switchAlaSubtab("students-list"));

    function resetStudentForm() {
      document.getElementById("student-id").value = "";
      document.getElementById("student-name").value = "";
      document.getElementById("student-dob").value = "";
      document.getElementById("student-phone").value = "";
      document.getElementById("student-sex-display").value = state.currentAla;
      document.getElementById("student-unit").value = state.activeUnitId;
      document.getElementById("student-form-title").textContent =
        state.currentAla === "Masculino" ? "Cadastrar Novo Aluno" : "Cadastrar Nova Aluna";
    }

    document.getElementById("student-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      const id = document.getElementById("student-id").value;
      const payload = {
        name: document.getElementById("student-name").value.trim(),
        sex: state.currentAla,
        dob: document.getElementById("student-dob").value,
        phone: document.getElementById("student-phone").value.trim(),
        unitId: document.getElementById("student-unit").value,
        updatedAt: new Date().toISOString()
      };

      try {
        if (id) {
          await updateDoc(doc(db, "dolphin_meds_students", id), payload);
          showToast("Cadastro atualizado com sucesso!", "success");
        } else {
          payload.createdAt = new Date().toISOString().split("T")[0];
          await addDoc(collection(db, "dolphin_meds_students"), payload);
          showToast("Cadastro realizado com sucesso!", "success");
        }
        resetStudentForm();
        switchAlaSubtab("students-list");
      } catch (err) {
        showToast("Erro ao salvar aluno: " + err.message, "error");
      }
    });

    function renderStudentsList() {
      const search = (document.getElementById("search-student-input").value || "").toLowerCase();
      const filtered = state.students.filter(
        (s) =>
          s.sex === state.currentAla &&
          s.unitId === state.activeUnitId &&
          (s.name.toLowerCase().includes(search) || (s.phone || "").includes(search))
      );

      const grid = document.getElementById("students-grid");
      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-full bg-zinc-900 border border-zinc-800 rounded-2xl p-8 text-center text-zinc-400 text-sm">Nenhum cadastro encontrado nesta ala/unidade.</div>`;
        return;
      }

      grid.innerHTML = filtered
        .map((st) => {
          const evalCount = state.evaluations.filter((e) => e.studentId === st.id).length;
          const age = calculateAge(st.dob);
          return `
          <div class="bg-zinc-900 border border-zinc-800 hover:border-yellow-400/50 rounded-2xl p-5 flex flex-col justify-between transition">
            <div>
              <div class="flex items-start justify-between gap-2 mb-2">
                <h4 class="font-bold text-white text-base leading-snug">${st.name}</h4>
                <span class="px-2 py-0.5 rounded-md text-[11px] font-bold bg-zinc-800 text-yellow-400">${evalCount} aval.</span>
              </div>
              <p class="text-xs text-zinc-400">Nascimento: ${formatDateBR(st.dob)} (${age ?? "--"} anos)</p>
              <p class="text-xs text-zinc-400 mt-0.5">Telefone: ${st.phone || "Não informado"}</p>
            </div>

            <div class="space-y-2 mt-4 pt-3 border-t border-zinc-800">
              <div class="grid grid-cols-3 gap-2">
                <button type="button" onclick="openNewEvaluationFor('${st.id}', '${st.sex}')" class="btn-yellow text-xs py-2 px-2">Avaliar</button>
                <button type="button" onclick="openHistoryFor('${st.id}')" class="btn-dark text-xs py-2 px-2">Histórico</button>
                <button type="button" onclick="editStudent('${st.id}')" class="btn-dark text-xs py-2 px-2">Editar</button>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <button type="button" onclick="copyStudentById('${st.id}')" class="btn-dark text-xs py-1.5 px-2">
                  <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                  <span>Copiar</span>
                </button>
                <button type="button" onclick="deleteStudentById('${st.id}')" class="btn-dark text-xs py-1.5 px-2 text-red-300 hover:border-red-500/40">
                  <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                  <span>Excluir</span>
                </button>
              </div>
            </div>
          </div>
        `;
        })
        .join("");

      lucide.createIcons();
    }

    document.getElementById("search-student-input").addEventListener("input", renderStudentsList);

    window.editStudent = function (id) {
      const st = state.students.find((s) => s.id === id);
      if (!st) return;
      document.getElementById("student-id").value = st.id;
      document.getElementById("student-name").value = st.name;
      document.getElementById("student-dob").value = st.dob;
      document.getElementById("student-phone").value = st.phone;
      document.getElementById("student-unit").value = st.unitId;
      document.getElementById("student-form-title").textContent = "Editar Cadastro";
      switchAlaSubtab("student-form");
    };

    window.copyStudentById = async function (id) {
      const st = state.students.find((s) => s.id === id);
      if (!st) return;

      const copyPayload = {
        name: `${st.name} (Cópia)`,
        sex: st.sex,
        dob: st.dob || "",
        phone: st.phone || "",
        unitId: st.unitId || state.activeUnitId,
        createdAt: new Date().toISOString().split("T")[0],
        updatedAt: new Date().toISOString()
      };

      try {
        await addDoc(collection(db, "dolphin_meds_students"), copyPayload);
        showToast("Cadastro copiado com sucesso!", "success");
      } catch (err) {
        showToast("Erro ao copiar cadastro: " + err.message, "error");
      }
    };

    window.deleteStudentById = async function (id) {
      const st = state.students.find((s) => s.id === id);
      if (!st) return;

      const ok = await showConfirmModal(
        "Excluir Cadastro",
        `Deseja realmente excluir "${st.name}"? As avaliações vinculadas a este cadastro também serão removidas.`
      );
      if (!ok) return;

      try {
        const linkedEvals = state.evaluations.filter((e) => e.studentId === id);
        for (const ev of linkedEvals) {
          await deleteDoc(doc(db, "dolphin_meds_evaluations", ev.id));
        }
        await deleteDoc(doc(db, "dolphin_meds_students", id));
        showToast("Cadastro excluído com sucesso!", "info");
      } catch (err) {
        showToast("Erro ao excluir cadastro: " + err.message, "error");
      }
    };

    function populateStudentSelects() {
      const wingStudents = state.students.filter(
        (s) => s.sex === state.currentAla && s.unitId === state.activeUnitId
      );
      const opts =
        wingStudents.length === 0
          ? `<option value="">Cadastre um aluno primeiro</option>`
          : wingStudents.map((s) => `<option value="${s.id}">${s.name}</option>`).join("");

      document.getElementById("eval-student-select").innerHTML = opts;
      document.getElementById("history-student-select").innerHTML = opts;
    }

    window.openNewEvaluationFor = function (studentId, sex) {
      if (sex) {
        state.currentAla = sex === "Masculino" ? "Masculino" : "Feminino";
      }
      const targetView = state.currentAla === "Masculino" ? "ala-masculina" : "ala-feminina";
      document.querySelectorAll(".app-view").forEach((v) => v.classList.add("hidden"));
      document.querySelectorAll(".nav-btn").forEach((b) => b.classList.remove("bg-zinc-800", "text-yellow-400"));
      document.querySelectorAll(`.nav-btn[data-view="${targetView}"]`).forEach((b) => {
        b.classList.add("bg-zinc-800", "text-yellow-400");
      });
      document.getElementById("view-ala").classList.remove("hidden");
      configureAlaView();
      prepareEvaluationForm(studentId);
      switchAlaSubtab("evaluation-form");
    };

    window.openHistoryFor = function (studentId) {
      const st = state.students.find((s) => s.id === studentId);
      if (st && st.sex) {
        state.currentAla = st.sex;
        const targetView = st.sex === "Masculino" ? "ala-masculina" : "ala-feminina";
        document.querySelectorAll(".app-view").forEach((v) => v.classList.add("hidden"));
        document.querySelectorAll(".nav-btn").forEach((b) => b.classList.remove("bg-zinc-800", "text-yellow-400"));
        document.querySelectorAll(`.nav-btn[data-view="${targetView}"]`).forEach((b) => {
          b.classList.add("bg-zinc-800", "text-yellow-400");
        });
        document.getElementById("view-ala").classList.remove("hidden");
        configureAlaView();
      }
      switchAlaSubtab("student-history");
      if (studentId) {
        document.getElementById("history-student-select").value = studentId;
      }
      renderStudentHistory();
    };

    // =========================================================================
    // FICHA ANTROPOMÉTRICA & CÁLCULOS AO VIVO
    // =========================================================================
    function populateProfessionalSelect(selectedName = null) {
      const selectEl = document.getElementById("eval-pro-select");
      if (!selectEl) return;

      const optionsMap = new Map();

      if (state.profile) {
        optionsMap.set(state.profile.email.toLowerCase(), {
          name: state.profile.name,
          email: state.profile.email.toLowerCase(),
          roleTitle: state.profile.role === "admin" ? "Administrador Principal" : "Avaliador"
        });
      }

      state.pros
        .filter((p) => p.status === "ativo")
        .forEach((p) => {
          const key = (p.email || p.id || p.name).toLowerCase();
          if (!optionsMap.has(key)) {
            optionsMap.set(key, {
              name: p.name,
              email: key,
              roleTitle: p.roleTitle || "Avaliador Físico"
            });
          }
        });

      const list = Array.from(optionsMap.values());
      selectEl.innerHTML = list
        .map((item) => `<option value="${item.name}">${item.name} (${item.roleTitle})</option>`)
        .join("");

      const defaultName = selectedName || (state.profile ? state.profile.name : "");
      if (defaultName && Array.from(selectEl.options).some((opt) => opt.value === defaultName)) {
        selectEl.value = defaultName;
      }
    }

    function prepareEvaluationForm(preselectStudentId = null) {
      populateStudentSelects();
      populateProfessionalSelect();
      if (preselectStudentId) {
        const studentSelect = document.getElementById("eval-student-select");
        if (studentSelect) {
          studentSelect.value = preselectStudentId;
        }
      }
      document.getElementById("eval-date").value = new Date().toISOString().split("T")[0];
      const unitObj = state.units.find((u) => u.id === state.activeUnitId);
      document.getElementById("eval-unit-display").value = unitObj ? unitObj.name : "Unidade Matriz";
      updateLiveCalculations();
    }

    function updateLiveCalculations() {
      const studentId = document.getElementById("eval-student-select")?.value;
      const student = state.students.find((s) => s.id === studentId);
      const age = student ? calculateAge(student.dob) : null;
      const ageInput = document.getElementById("eval-age-display");
      if (ageInput) {
        ageInput.value = age ? `${age} anos` : "-- anos";
      }

      const weight = parseFloat(document.getElementById("eval-weight").value);
      const height = parseFloat(document.getElementById("eval-height").value);
      const bmiEl = document.getElementById("live-bmi-value");
      const bmiClassEl = document.getElementById("live-bmi-class");
      const bmiRes = calculateBMI(weight, height);

      if (bmiRes) {
        bmiEl.textContent = formatNumberBR(bmiRes.value, 2);
        bmiClassEl.textContent = bmiRes.classification;
      } else {
        bmiEl.textContent = "--";
        bmiClassEl.textContent = "Aguardando";
      }

      const parseOpt = (id) => {
        const val = parseFloat(document.getElementById(id)?.value);
        return isNaN(val) ? null : val;
      };

      const neck = parseOpt("m-neck");
      const waist = parseOpt("m-waist");
      const abdomen = parseOpt("m-abdomen");
      const hip = parseOpt("m-hip");

      const method = document.getElementById("bf-method")?.value || "us_navy";
      const bfEl = document.getElementById("live-bf-value");
      const bfBadgeEl = document.getElementById("live-bf-method-badge");
      const usNavyInfo = document.getElementById("bf-us-navy-info");
      const pollockFields = document.getElementById("bf-pollock-fields");
      const manualFields = document.getElementById("bf-manual-fields");

      if (usNavyInfo) usNavyInfo.classList.toggle("hidden", method !== "us_navy");
      if (pollockFields) {
        pollockFields.classList.toggle("hidden", method !== "pollock_3");
        pollockFields.classList.toggle("grid", method === "pollock_3");
      }
      if (manualFields) manualFields.classList.toggle("hidden", method !== "manual");

      let previewBf = null;
      const targetSex = student?.sex || state.currentAla;

      if (method === "us_navy") {
        if (bfBadgeEl) bfBadgeEl.textContent = "US Navy";
        previewBf = calculateUSNavyBodyFat(targetSex, height, neck, abdomen, waist, hip);
      } else if (method === "pollock_3") {
        if (bfBadgeEl) bfBadgeEl.textContent = "Pollock 3";
        previewBf = calculatePollock3(targetSex, age, parseOpt("fold-1"), parseOpt("fold-2"), parseOpt("fold-3"));
      } else if (method === "manual") {
        if (bfBadgeEl) bfBadgeEl.textContent = "Manual";
        previewBf = parseOpt("bf-manual-input");
      } else {
        if (bfBadgeEl) bfBadgeEl.textContent = "Sem %G";
      }

      if (bfEl) {
        bfEl.textContent = previewBf !== null ? `${formatNumberBR(previewBf, 1)}%` : "--";
      }
    }

    [
      "eval-student-select",
      "eval-weight",
      "eval-height",
      "m-neck",
      "m-waist",
      "m-abdomen",
      "m-hip",
      "bf-method",
      "fold-1",
      "fold-2",
      "fold-3",
      "bf-manual-input"
    ].forEach((id) => {
      const el = document.getElementById(id);
      if (el) {
        el.addEventListener("input", updateLiveCalculations);
        el.addEventListener("change", updateLiveCalculations);
      }
    });

    document.getElementById("evaluation-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      const studentId = document.getElementById("eval-student-select").value;
      const student = state.students.find((s) => s.id === studentId);
      if (!student) {
        showToast("Selecione um aluno(a) cadastrado(a) antes de finalizar.", "error");
        return;
      }

      const weight = parseFloat(document.getElementById("eval-weight").value);
      const height = parseFloat(document.getElementById("eval-height").value);
      const bmiRes = calculateBMI(weight, height);
      if (!bmiRes) {
        showToast("Informe peso e altura válidos para calcular o IMC.", "error");
        return;
      }

      const parseOpt = (id) => {
        const val = parseFloat(document.getElementById(id).value);
        return isNaN(val) ? null : val;
      };

      const measurements = {
        neck: parseOpt("m-neck"),
        chest: parseOpt("m-chest"),
        waist: parseOpt("m-waist"),
        abdomen: parseOpt("m-abdomen"),
        hip: parseOpt("m-hip"),
        armR: parseOpt("m-arm-r"),
        armL: parseOpt("m-arm-l"),
        thighR: parseOpt("m-thigh-r"),
        thighL: parseOpt("m-thigh-l"),
        calfR: parseOpt("m-calf-r"),
        calfL: parseOpt("m-calf-l")
      };

      const age = calculateAge(student.dob);
      const method = document.getElementById("bf-method").value;
      let bodyFat = null;
      let bodyFatMethod = "Não informado";

      if (method === "us_navy") {
        bodyFat = calculateUSNavyBodyFat(
          student.sex,
          height,
          measurements.neck,
          measurements.abdomen,
          measurements.waist,
          measurements.hip
        );
        if (bodyFat) bodyFatMethod = "Marinha Americana (US Navy)";
      } else if (method === "pollock_3") {
        bodyFat = calculatePollock3(student.sex, age, parseOpt("fold-1"), parseOpt("fold-2"), parseOpt("fold-3"));
        if (bodyFat) bodyFatMethod = "Jackson & Pollock (3 Dobras)";
      } else if (method === "manual") {
        bodyFat = parseOpt("bf-manual-input");
        if (bodyFat) bodyFatMethod = "Registro Manual Externo";
      }

      const unitObj = state.units.find((u) => u.id === state.activeUnitId);
      const selectedProName =
        document.getElementById("eval-pro-select").value || state.profile.name;
      const selectedProObj = state.pros.find((p) => p.name === selectedProName);

      const evalDoc = {
        studentId: student.id,
        studentName: student.name,
        studentDob: student.dob,
        sex: student.sex,
        ageAtEval: age,
        date: document.getElementById("eval-date").value,
        unitId: state.activeUnitId,
        unitName: unitObj ? unitObj.name : "Unidade Matriz",
        professionalName: selectedProName,
        professionalEmail: selectedProObj ? selectedProObj.email : state.profile.email,
        weight: weight,
        height: height,
        bmi: Number(bmiRes.value.toFixed(2)),
        bmiClassification: bmiRes.classification,
        bodyFat: bodyFat ? Number(bodyFat.toFixed(1)) : null,
        bodyFatMethod: bodyFatMethod,
        measurements: measurements,
        notes: document.getElementById("eval-notes").value.trim() || "Não informado",
        createdAt: new Date().toISOString()
      };

      try {
        const docRef = await addDoc(collection(db, "dolphin_meds_evaluations"), evalDoc);
        showToast("Ficha antropométrica finalizada e salva com sucesso!", "success");
        document.getElementById("evaluation-form").reset();
        state.selectedEvalId = docRef.id;
        openHistoryFor(student.id);
      } catch (err) {
        showToast("Erro ao salvar avaliação: " + err.message, "error");
      }
    });

    // =========================================================================
    // HISTÓRICO INDIVIDUAL, COMPARAÇÃO E GRÁFICO DE EVOLUÇÃO
    // =========================================================================
    document.getElementById("history-student-select").addEventListener("change", renderStudentHistory);

    function renderStudentHistory() {
      const studentId = document.getElementById("history-student-select").value;
      const timeline = document.getElementById("student-evals-timeline");
      const detailBox = document.getElementById("selected-eval-detail");
      const actionsBar = document.getElementById("history-actions-bar");

      const studentEvals = state.evaluations
        .filter((e) => e.studentId === studentId)
        .sort((a, b) => (a.date || "").localeCompare(b.date || ""));

      if (studentEvals.length === 0) {
        timeline.innerHTML = `<div class="col-span-full bg-zinc-900 border border-zinc-800 p-6 rounded-2xl text-sm text-zinc-400">Nenhuma avaliação registrada para este aluno(a).</div>`;
        detailBox.classList.add("hidden");
        actionsBar.classList.add("hidden");
        return;
      }

      if (!state.selectedEvalId || !studentEvals.some((e) => e.id === state.selectedEvalId)) {
        state.selectedEvalId = studentEvals[studentEvals.length - 1].id;
      }

      actionsBar.classList.remove("hidden");
      detailBox.classList.remove("hidden");

      timeline.innerHTML = studentEvals
        .map((ev, idx) => {
          const isSelected = ev.id === state.selectedEvalId;
          const label = idx === 0 ? "Avaliação Inicial" : `${idx + 1}ª Avaliação`;
          return `
          <div onclick="selectEvaluation('${ev.id}')" class="cursor-pointer rounded-2xl p-4 border transition ${
            isSelected ? "bg-yellow-400/10 border-yellow-400" : "bg-zinc-900 border-zinc-800 hover:border-zinc-600"
          }">
            <div class="flex items-center justify-between mb-1">
              <span class="text-xs font-extrabold uppercase text-yellow-400">${label}</span>
              <span class="text-xs text-zinc-400">${formatDateBR(ev.date)}</span>
            </div>
            <p class="text-sm font-bold text-white">Peso: ${formatNumberBR(ev.weight, 1)} kg • IMC: ${formatNumberBR(ev.bmi, 2)}</p>
            <p class="text-xs text-zinc-400 mt-0.5">% Gordura: ${ev.bodyFat ? formatNumberBR(ev.bodyFat, 1) + "%" : "Não informado"}</p>
            <div class="flex items-center justify-end gap-2 mt-3 pt-2 border-t border-zinc-800/80" onclick="event.stopPropagation()">
              <button type="button" onclick="copyEvaluationById('${ev.id}')" class="btn-dark text-[11px] py-1 px-2.5">
                <i data-lucide="copy" class="w-3 h-3"></i>
                <span>Copiar</span>
              </button>
              <button type="button" onclick="deleteEvaluationById('${ev.id}')" class="btn-dark text-[11px] py-1 px-2.5 text-red-300 hover:border-red-500/40">
                <i data-lucide="trash-2" class="w-3 h-3"></i>
                <span>Excluir</span>
              </button>
            </div>
          </div>
        `;
        })
        .join("");

      lucide.createIcons();
      renderComparisonAndChart(studentEvals);
    }

    window.selectEvaluation = function (evalId) {
      state.selectedEvalId = evalId;
      renderStudentHistory();
    };

    function renderComparisonAndChart(studentEvals) {
      const currentIndex = studentEvals.findIndex((e) => e.id === state.selectedEvalId);
      const currentEval = studentEvals[currentIndex];
      const prevEval = currentIndex > 0 ? studentEvals[currentIndex - 1] : null;

      document.getElementById("comparison-subtitle").textContent = prevEval
        ? `Comparando avaliação de ${formatDateBR(prevEval.date)} com ${formatDateBR(currentEval.date)}`
        : `Avaliação Inicial realizada em ${formatDateBR(currentEval.date)} (sem avaliação anterior para comparar).`;

      const rows = [
        { label: "Peso Corporal (kg)", prev: prevEval?.weight, curr: currentEval.weight, unit: "kg", dec: 1 },
        { label: "IMC (kg/m²)", prev: prevEval?.bmi, curr: currentEval.bmi, unit: "", dec: 2 },
        { label: "Percentual de Gordura (%)", prev: prevEval?.bodyFat, curr: currentEval.bodyFat, unit: "%", dec: 1 },
        { label: "Pescoço (cm)", prev: prevEval?.measurements?.neck, curr: currentEval.measurements?.neck, unit: "cm", dec: 1 },
        { label: "Tórax (cm)", prev: prevEval?.measurements?.chest, curr: currentEval.measurements?.chest, unit: "cm", dec: 1 },
        { label: "Cintura (cm)", prev: prevEval?.measurements?.waist, curr: currentEval.measurements?.waist, unit: "cm", dec: 1 },
        { label: "Abdômen (cm)", prev: prevEval?.measurements?.abdomen, curr: currentEval.measurements?.abdomen, unit: "cm", dec: 1 },
        { label: "Quadril (cm)", prev: prevEval?.measurements?.hip, curr: currentEval.measurements?.hip, unit: "cm", dec: 1 },
        { label: "Braço Direito (cm)", prev: prevEval?.measurements?.armR, curr: currentEval.measurements?.armR, unit: "cm", dec: 1 },
        { label: "Braço Esquerdo (cm)", prev: prevEval?.measurements?.armL, curr: currentEval.measurements?.armL, unit: "cm", dec: 1 },
        { label: "Coxa Direita (cm)", prev: prevEval?.measurements?.thighR, curr: currentEval.measurements?.thighR, unit: "cm", dec: 1 },
        { label: "Coxa Esquerda (cm)", prev: prevEval?.measurements?.thighL, curr: currentEval.measurements?.thighL, unit: "cm", dec: 1 },
        { label: "Panturrilha Direita (cm)", prev: prevEval?.measurements?.calfR, curr: currentEval.measurements?.calfR, unit: "cm", dec: 1 },
        { label: "Panturrilha Esquerda (cm)", prev: prevEval?.measurements?.calfL, curr: currentEval.measurements?.calfL, unit: "cm", dec: 1 }
      ];

      const tbody = document.getElementById("comparison-table-body");
      tbody.innerHTML = rows
        .map((r) => {
          const prevStr = r.prev !== null && r.prev !== undefined ? `${formatNumberBR(r.prev, r.dec)} ${r.unit}` : "—";
          const currStr = r.curr !== null && r.curr !== undefined ? `${formatNumberBR(r.curr, r.dec)} ${r.unit}` : "Não informado";
          let diffStr = "—";
          let statusBadge = `<span class="text-xs text-zinc-500">Base</span>`;

          if (r.prev !== null && r.prev !== undefined && r.curr !== null && r.curr !== undefined) {
            const diff = Number((r.curr - r.prev).toFixed(r.dec));
            if (diff > 0) {
              diffStr = `+${formatNumberBR(diff, r.dec)} ${r.unit}`;
              statusBadge = `<span class="px-2 py-0.5 rounded text-xs font-semibold bg-blue-500/15 text-blue-300">Aumento</span>`;
            } else if (diff < 0) {
              diffStr = `${formatNumberBR(diff, r.dec)} ${r.unit}`;
              statusBadge = `<span class="px-2 py-0.5 rounded text-xs font-semibold bg-amber-500/15 text-amber-300">Redução</span>`;
            } else {
              diffStr = `0,0 ${r.unit}`;
              statusBadge = `<span class="px-2 py-0.5 rounded text-xs font-semibold bg-zinc-800 text-zinc-300">Manteve</span>`;
            }
          }

          return `
          <tr>
            <td class="py-2.5 px-3 font-medium text-zinc-200">${r.label}</td>
            <td class="py-2.5 px-3 text-zinc-400">${prevStr}</td>
            <td class="py-2.5 px-3 font-bold text-white">${currStr}</td>
            <td class="py-2.5 px-3 font-semibold text-yellow-400">${diffStr}</td>
            <td class="py-2.5 px-3">${statusBadge}</td>
          </tr>
        `;
        })
        .join("");

      const ctx = document.getElementById("evolution-chart").getContext("2d");
      if (state.chartInstance) state.chartInstance.destroy();

      state.chartInstance = new Chart(ctx, {
        type: "line",
        data: {
          labels: studentEvals.map((e) => formatDateBR(e.date)),
          datasets: [
            {
              label: "Peso (kg)",
              data: studentEvals.map((e) => e.weight),
              borderColor: "#FACC15",
              backgroundColor: "rgba(250, 204, 21, 0.15)",
              tension: 0.3,
              fill: true
            },
            {
              label: "IMC",
              data: studentEvals.map((e) => e.bmi),
              borderColor: "#60A5FA",
              tension: 0.3
            },
            {
              label: "% Gordura",
              data: studentEvals.map((e) => e.bodyFat),
              borderColor: "#34D399",
              tension: 0.3
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { labels: { color: "#D4D4D8", font: { size: 11 } } }
          },
          scales: {
            x: { ticks: { color: "#A1A1AA" }, grid: { color: "#27272A" } },
            y: { ticks: { color: "#A1A1AA" }, grid: { color: "#27272A" } }
          }
        }
      });
    }

    // =========================================================================
    // IMPRESSÃO PROFISSIONAL EM FOLHA A4 BRANCA (PDF)
    // =========================================================================
    document.getElementById("btn-print-selected-eval").addEventListener("click", () => {
      const ev = state.evaluations.find((e) => e.id === state.selectedEvalId);
      if (!ev) return;

      const studentEvals = state.evaluations
        .filter((e) => e.studentId === ev.studentId)
        .sort((a, b) => (a.date || "").localeCompare(b.date || ""));
      const idx = studentEvals.findIndex((e) => e.id === ev.id);
      const prev = idx > 0 ? studentEvals[idx - 1] : null;

      const cfg = state.gymConfig;
      const unitObj = state.units.find((u) => u.id === ev.unitId);
      const m = ev.measurements || {};

      const fmtVal = (v, u = "cm") => (v !== null && v !== undefined ? `${formatNumberBR(v, 1)} ${u}` : "Não informado");
      const fmtDiff = (curr, old, u = "cm", dec = 1) => {
        if (curr === null || curr === undefined || old === null || old === undefined) return "—";
        const d = Number((curr - old).toFixed(dec));
        return d > 0 ? `+${formatNumberBR(d, dec)} ${u}` : `${formatNumberBR(d, dec)} ${u}`;
      };

      const logoHtml = cfg.logoUrl
        ? `<img src="${cfg.logoUrl}" alt="Logo" style="height:52px; max-width:120px; object-fit:contain;" />`
        : `<div style="width:44px; height:44px; background:#FACC15; color:#09090B; font-weight:900; display:flex; align-items:center; justify-content:center; border-radius:8px; font-size:18pt;">DM</div>`;

      document.getElementById("print-area").innerHTML = `
        <div class="print-header-bar">
          <div style="display:flex; align-items:center; gap:12px;">
            ${logoHtml}
            <div>
              <div style="font-size:15pt; font-weight:900; color:#111827;">${cfg.gymName}</div>
              <div style="font-size:9pt; color:#4B5563;">${unitObj ? unitObj.name : cfg.unitName} • ${unitObj?.address || cfg.address} • ${unitObj?.city || cfg.city}/${unitObj?.state || cfg.state}</div>
              <div style="font-size:8.5pt; color:#6B7280;">Tel: ${unitObj?.phone || cfg.phone}</div>
            </div>
          </div>
          <div style="text-align:right;">
            <div style="font-size:11pt; font-weight:800; color:#111827;">FICHA ANTROPOMÉTRICA</div>
            <div style="font-size:9pt; color:#4B5563;">Data: <strong>${formatDateBR(ev.date)}</strong></div>
            <div style="font-size:8.5pt; color:#6B7280;">Ala ${ev.sex === "Masculino" ? "Masculina" : "Feminina"}</div>
          </div>
        </div>

        <div class="print-box">
          <div class="print-section-title">1. Identificação do Avaliado</div>
          <table class="print-table">
            <tr>
              <th>Nome Completo</th>
              <td>${ev.studentName}</td>
              <th>Sexo</th>
              <td>${ev.sex}</td>
            </tr>
            <tr>
              <th>Data de Nascimento</th>
              <td>${formatDateBR(ev.studentDob)} (${ev.ageAtEval ?? "--"} anos)</td>
              <th>Profissional Responsável</th>
              <td>${ev.professionalName}</td>
            </tr>
          </table>
        </div>

        <div class="print-box">
          <div class="print-section-title">2. Composição Corporal e Índices</div>
          <table class="print-table">
            <thead>
              <tr>
                <th>Indicador</th>
                <th>Resultado Atual</th>
                <th>Avaliação Anterior</th>
                <th>Diferença</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td><strong>Peso Corporal</strong></td>
                <td>${formatNumberBR(ev.weight, 1)} kg</td>
                <td>${prev ? formatNumberBR(prev.weight, 1) + " kg" : "—"}</td>
                <td>${fmtDiff(ev.weight, prev?.weight, "kg", 1)}</td>
              </tr>
              <tr>
                <td><strong>Altura</strong></td>
                <td>${formatNumberBR(ev.height, 1)} cm</td>
                <td>${prev ? formatNumberBR(prev.height, 1) + " cm" : "—"}</td>
                <td>—</td>
              </tr>
              <tr>
                <td><strong>IMC</strong></td>
                <td><strong>${formatNumberBR(ev.bmi, 2)} kg/m²</strong> (${ev.bmiClassification})</td>
                <td>${prev ? formatNumberBR(prev.bmi, 2) + " kg/m²" : "—"}</td>
                <td>${fmtDiff(ev.bmi, prev?.bmi, "", 2)}</td>
              </tr>
              <tr>
                <td><strong>Percentual de Gordura</strong></td>
                <td><strong>${ev.bodyFat ? formatNumberBR(ev.bodyFat, 1) + "%" : "Não informado"}</strong> (${ev.bodyFatMethod})</td>
                <td>${prev?.bodyFat ? formatNumberBR(prev.bodyFat, 1) + "%" : "—"}</td>
                <td>${fmtDiff(ev.bodyFat, prev?.bodyFat, "%", 1)}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="print-box">
          <div class="print-section-title">3. Perimetria / Circunferências Corporais (cm)</div>
          <table class="print-table">
            <thead>
              <tr>
                <th>Região</th>
                <th>Atual</th>
                <th>Anterior</th>
                <th>Diferença</th>
                <th>Região</th>
                <th>Atual</th>
                <th>Anterior</th>
                <th>Diferença</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Pescoço</td><td>${fmtVal(m.neck)}</td><td>${prev ? fmtVal(prev.measurements?.neck) : "—"}</td><td>${fmtDiff(m.neck, prev?.measurements?.neck)}</td>
                <td>Tórax</td><td>${fmtVal(m.chest)}</td><td>${prev ? fmtVal(prev.measurements?.chest) : "—"}</td><td>${fmtDiff(m.chest, prev?.measurements?.chest)}</td>
              </tr>
              <tr>
                <td>Cintura</td><td>${fmtVal(m.waist)}</td><td>${prev ? fmtVal(prev.measurements?.waist) : "—"}</td><td>${fmtDiff(m.waist, prev?.measurements?.waist)}</td>
                <td>Abdômen</td><td>${fmtVal(m.abdomen)}</td><td>${prev ? fmtVal(prev.measurements?.abdomen) : "—"}</td><td>${fmtDiff(m.abdomen, prev?.measurements?.abdomen)}</td>
              </tr>
              <tr>
                <td>Quadril</td><td>${fmtVal(m.hip)}</td><td>${prev ? fmtVal(prev.measurements?.hip) : "—"}</td><td>${fmtDiff(m.hip, prev?.measurements?.hip)}</td>
                <td>Braço Dir.</td><td>${fmtVal(m.armR)}</td><td>${prev ? fmtVal(prev.measurements?.armR) : "—"}</td><td>${fmtDiff(m.armR, prev?.measurements?.armR)}</td>
              </tr>
              <tr>
                <td>Braço Esq.</td><td>${fmtVal(m.armL)}</td><td>${prev ? fmtVal(prev.measurements?.armL) : "—"}</td><td>${fmtDiff(m.armL, prev?.measurements?.armL)}</td>
                <td>Coxa Dir.</td><td>${fmtVal(m.thighR)}</td><td>${prev ? fmtVal(prev.measurements?.thighR) : "—"}</td><td>${fmtDiff(m.thighR, prev?.measurements?.thighR)}</td>
              </tr>
              <tr>
                <td>Coxa Esq.</td><td>${fmtVal(m.thighL)}</td><td>${prev ? fmtVal(prev.measurements?.thighL) : "—"}</td><td>${fmtDiff(m.thighL, prev?.measurements?.thighL)}</td>
                <td>Panturrilha Dir.</td><td>${fmtVal(m.calfR)}</td><td>${prev ? fmtVal(prev.measurements?.calfR) : "—"}</td><td>${fmtDiff(m.calfR, prev?.measurements?.calfR)}</td>
              </tr>
              <tr>
                <td>Panturrilha Esq.</td><td>${fmtVal(m.calfL)}</td><td>${prev ? fmtVal(prev.measurements?.calfL) : "—"}</td><td>${fmtDiff(m.calfL, prev?.measurements?.calfL)}</td>
                <td colspan="4"></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="print-box">
          <div class="print-section-title">4. Observações Técnicas</div>
          <p style="font-size:9.5pt; color:#1F2937; margin:0;">${ev.notes || "Não informado"}</p>
        </div>

        <div style="margin-top:34px; display:flex; justify-content:space-between; gap:30px; page-break-inside:avoid;">
          <div style="flex:1; text-align:center; border-top:1px solid #374151; padding-top:6px; font-size:9pt;">
            <strong>${ev.professionalName}</strong><br/>Profissional Avaliador Responsável
          </div>
          <div style="flex:1; text-align:center; border-top:1px solid #374151; padding-top:6px; font-size:9pt;">
            <strong>${ev.studentName}</strong><br/>Assinatura do Avaliado(a)
          </div>
        </div>
      `;

      window.print();
    });

    // =========================================================================
    // GUIA VISUAL ANATÔMICO INTERATIVO
    // =========================================================================
    const anatomyGuideData = {
      neck: {
        title: "Circunferência do Pescoço",
        location: "Logo abaixo da proeminência laríngea (pomo de Adão), perpendicular ao eixo longitudinal do pescoço.",
        howto: "Passe a fita métrica ao redor do pescoço mantendo-a horizontal e nivelada na frente e atrás, sem comprimir a pele.",
        posture: "Aluno em pé, olhar dirigido para frente (plano de Frankfurt) e ombros relaxados.",
        errors: "Evitar que o aluno incline a cabeça para baixo ou contraia a musculatura cervical durante a leitura."
      },
      chest: {
        title: "Circunferência do Tórax",
        location: "Na altura da linha mamilar (homens) ou logo acima do busto/linha axilar média (mulheres).",
        howto: "Envolva o tronco horizontalmente passando a fita sobre as escápulas nas costas. Faça a leitura ao final de uma expiração normal.",
        posture: "Em pé, braços ligeiramente afastados para passar a fita e depois relaxados ao longo do corpo.",
        errors: "Não realizar a leitura durante inspiração profunda ou com os braços elevados, pois altera o perímetro torácico."
      },
      waist: {
        title: "Circunferência da Cintura",
        location: "No ponto de menor circunferência natural do tronco, geralmente entre a última costela e a crista ilíaca.",
        howto: "Posicione a fita horizontalmente no ponto mais estreito do abdômen superior. Leia ao final de uma expiração normal.",
        posture: "Abdômen relaxado, pés juntos e peso distribuído igualmente entre as duas pernas.",
        errors: "Não apertar a fita comprimindo o tecido subcutâneo e impedir que o aluno 'prenda' ou encolha a barriga."
      },
      abdomen: {
        title: "Circunferência Abdominal (Usada no Método US Navy Masculino)",
        location: "Exatamente sobre a cicatriz umbilical (umbigo), em plano perfeitamente horizontal.",
        howto: "Contorne o abdômen na altura do umbigo verificando no espelho ou lateralmente se a fita não caiu nas costas.",
        posture: "Postura ereta, respiração normal e musculatura abdominal completamente relaxada.",
        errors: "Confundir cintura (ponto mais estreito) com abdômen (linha umbilical). No protocolo US Navy masculino usa-se o abdômen."
      },
      hip: {
        title: "Circunferência do Quadril (Usada no Método US Navy Feminino)",
        location: "Na região de maior protuberância posterior dos glúteos, vista lateralmente.",
        howto: "Posicione-se ao lado do avaliado para identificar o ponto máximo dos glúteos e passe a fita horizontalmente ao redor do quadril.",
        posture: "Pés unidos (calcanhares juntos) e glúteos relaxados.",
        errors: "Medir com os pés afastados ou deixar a fita inclinada na parte frontal."
      },
      arm: {
        title: "Circunferência do Braço (Direito e Esquerdo)",
        location: "No ponto médio entre o acrômio (ombro) e o olécrano (cotovelo).",
        howto: "Com o braço estendido e relaxado ao lado do corpo, envolva o braço perpendicularmente ao seu eixo.",
        posture: "Ombros relaxados, palma da mão voltada para a coxa.",
        errors: "Não flexionar o bíceps (exceto se o protocolo específico solicitar braço contraído)."
      },
      thigh: {
        title: "Circunferência da Coxa (Direita e Esquerda)",
        location: "Logo abaixo da prega glútea (coxa proximal) ou no ponto médio entre a prega inguinal e a patela.",
        howto: "Passe a fita horizontalmente ao redor da coxa mantendo sempre o mesmo ponto anatômico nas reavaliações.",
        posture: "Pés afastados na largura dos ombros, peso distribuído por igual.",
        errors: "Transferir o peso corporal apenas para a perna medida, o que gera contração muscular."
      },
      calf: {
        title: "Circunferência da Panturrilha (Direita e Esquerda)",
        location: "No ponto de maior perímetro da perna (ventre muscular do gastrocnêmio).",
        howto: "Deslize a fita para cima e para baixo na panturrilha até localizar a maior circunferência horizontal.",
        posture: "Em pé, peso distribuído igualmente nos dois pés.",
        errors: "Não realizar a medição sentado ou apoiando o pé em banco, pois altera o tônus muscular."
      }
    };

    function selectAnatomyPart(partKey) {
      const data = anatomyGuideData[partKey];
      if (!data) return;

      document.getElementById("guide-part-title").textContent = data.title;
      document.getElementById("guide-part-location").textContent = data.location;
      document.getElementById("guide-part-howto").textContent = data.howto;
      document.getElementById("guide-part-posture").textContent = data.posture;
      document.getElementById("guide-part-errors").textContent = data.errors;

      document.querySelectorAll(".anatomy-hotspot").forEach((el) => {
        el.classList.toggle("active", el.dataset.part === partKey);
      });
      document.querySelectorAll(".guide-pill").forEach((btn) => {
        if (btn.dataset.part === partKey) {
          btn.classList.remove("bg-zinc-800", "text-zinc-300");
          btn.classList.add("bg-yellow-400", "text-zinc-950");
        } else {
          btn.classList.remove("bg-yellow-400", "text-zinc-950");
          btn.classList.add("bg-zinc-800", "text-zinc-300");
        }
      });
    }

    document.querySelectorAll(".anatomy-hotspot, .guide-pill").forEach((el) => {
      el.addEventListener("click", () => selectAnatomyPart(el.dataset.part));
    });

    document.getElementById("guide-sex-m").addEventListener("click", () => {
      document.getElementById("svg-torso-path").setAttribute("d", "M 85 88 L 175 88 L 166 185 L 172 255 L 88 255 L 94 185 Z");
      document.getElementById("guide-sex-m").className = "px-4 py-2 rounded-lg text-xs font-bold bg-yellow-400 text-zinc-950 transition";
      document.getElementById("guide-sex-f").className = "px-4 py-2 rounded-lg text-xs font-bold text-zinc-400 hover:text-white transition";
    });

    document.getElementById("guide-sex-f").addEventListener("click", () => {
      document.getElementById("svg-torso-path").setAttribute("d", "M 92 88 L 168 88 L 156 178 L 178 255 L 82 255 L 104 178 Z");
      document.getElementById("guide-sex-f").className = "px-4 py-2 rounded-lg text-xs font-bold bg-yellow-400 text-zinc-950 transition";
      document.getElementById("guide-sex-m").className = "px-4 py-2 rounded-lg text-xs font-bold text-zinc-400 hover:text-white transition";
    });

    selectAnatomyPart("neck");

    // =========================================================================
    // GERENCIAMENTO DE PROFISSIONAIS (ADMIN)
    // =========================================================================
    document.getElementById("pro-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      if (state.profile.role !== "admin") return;

      const email = document.getElementById("pro-email").value.trim().toLowerCase();
      const payload = {
        name: document.getElementById("pro-name").value.trim(),
        email: email,
        phone: document.getElementById("pro-phone").value.trim(),
        roleTitle: document.getElementById("pro-role-title").value.trim() || "Avaliador Físico",
        wing: document.getElementById("pro-wing").value,
        unitId: document.getElementById("pro-unit").value,
        status: document.getElementById("pro-status").value,
        updatedAt: new Date().toISOString()
      };

      try {
        await setDoc(doc(db, "dolphin_meds_pros", email), payload);
        showToast(`Profissional ${payload.name} salvo e autorizado!`, "success");
        document.getElementById("pro-form").reset();
      } catch (err) {
        showToast("Erro ao salvar profissional: " + err.message, "error");
      }
    });

    document.getElementById("btn-cancel-pro").addEventListener("click", () => {
      document.getElementById("pro-form").reset();
    });

    function renderProsList() {
      const container = document.getElementById("pros-list");
      if (state.pros.length === 0) {
        container.innerHTML = `<div class="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl text-sm text-zinc-400">Nenhum profissional colaborador cadastrado ainda.</div>`;
        return;
      }

      container.innerHTML = state.pros
        .map((p) => {
          const unitObj = state.units.find((u) => u.id === p.unitId);
          return `
          <div class="bg-zinc-900 border border-zinc-800 p-5 rounded-2xl flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <div class="flex items-center gap-2 mb-1">
                <h4 class="font-bold text-white">${p.name}</h4>
                <span class="px-2 py-0.5 rounded text-[11px] font-bold uppercase ${
                  p.status === "ativo" ? "bg-emerald-500/20 text-emerald-300" : "bg-red-500/20 text-red-300"
                }">${p.status}</span>
              </div>
              <p class="text-xs text-yellow-400 font-medium">${p.email}</p>
              <p class="text-xs text-zinc-400 mt-1">Função: ${p.roleTitle || "Avaliador"} • Ala: <strong>${p.wing.toUpperCase()}</strong> • Unidade: ${
            p.unitId === "all" ? "Todas" : unitObj?.name || p.unitId
          }</p>
            </div>
            <div class="flex gap-2">
              <button onclick="editPro('${p.email}')" class="btn-dark text-xs py-1.5 px-3">Editar</button>
              <button onclick="deletePro('${p.email}')" class="btn-dark text-xs py-1.5 px-3 text-red-300 hover:border-red-500/40">Remover</button>
            </div>
          </div>
        `;
        })
        .join("");
    }

    window.editPro = function (email) {
      const p = state.pros.find((item) => item.email === email);
      if (!p) return;
      document.getElementById("pro-name").value = p.name;
      document.getElementById("pro-email").value = p.email;
      document.getElementById("pro-phone").value = p.phone || "";
      document.getElementById("pro-role-title").value = p.roleTitle || "";
      document.getElementById("pro-wing").value = p.wing;
      document.getElementById("pro-unit").value = p.unitId;
      document.getElementById("pro-status").value = p.status;
    };

    window.deletePro = async function (email) {
      const ok = await showConfirmModal("Remover Profissional", `Deseja remover o acesso de ${email}?`);
      if (!ok) return;
      try {
        await deleteDoc(doc(db, "dolphin_meds_pros", email));
        showToast("Profissional removido.", "info");
      } catch (err) {
        showToast("Erro ao remover: " + err.message, "error");
      }
    };

    // =========================================================================
    // CADASTRO DE UNIDADES (ADMIN)
    // =========================================================================
    document.getElementById("unit-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      if (state.profile.role !== "admin") return;

      const id = document.getElementById("unit-id").value;
      const payload = {
        name: document.getElementById("unit-name").value.trim(),
        address: document.getElementById("unit-address").value.trim(),
        city: document.getElementById("unit-city").value.trim(),
        state: document.getElementById("unit-state").value.trim().toUpperCase(),
        phone: document.getElementById("unit-phone").value.trim()
      };

      try {
        if (id) {
          await updateDoc(doc(db, "dolphin_meds_units", id), payload);
        } else {
          await addDoc(collection(db, "dolphin_meds_units"), payload);
        }
        document.getElementById("unit-form").reset();
        document.getElementById("unit-id").value = "";
        showToast("Unidade salva com sucesso!", "success");
      } catch (err) {
        showToast("Erro ao salvar unidade: " + err.message, "error");
      }
    });

    function renderUnitsList() {
      const container = document.getElementById("units-list");
      container.innerHTML = state.units
        .map((u) => {
          const stCount = state.students.filter((s) => s.unitId === u.id).length;
          const evCount = state.evaluations.filter((e) => e.unitId === u.id).length;
          return `
          <div class="bg-zinc-900 border border-zinc-800 p-5 rounded-2xl flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <h4 class="font-bold text-white text-base">${u.name}</h4>
              <p class="text-xs text-zinc-400">${u.address} • ${u.city}/${u.state} • ${u.phone}</p>
              <p class="text-xs text-yellow-400 mt-1 font-semibold">${stCount} alunos • ${evCount} avaliações</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="editUnit('${u.id}')" class="btn-dark text-xs py-1.5 px-3">Editar</button>
              <button type="button" onclick="copyUnit('${u.id}')" class="btn-dark text-xs py-1.5 px-3">Copiar</button>
              <button type="button" onclick="deleteUnit('${u.id}')" class="btn-dark text-xs py-1.5 px-3 text-red-300 hover:border-red-500/40">Excluir</button>
            </div>
          </div>
        `;
        })
        .join("");
    }

    window.editUnit = function (id) {
      const u = state.units.find((item) => item.id === id);
      if (!u) return;
      document.getElementById("unit-id").value = u.id;
      document.getElementById("unit-name").value = u.name;
      document.getElementById("unit-address").value = u.address;
      document.getElementById("unit-city").value = u.city;
      document.getElementById("unit-state").value = u.state;
      document.getElementById("unit-phone").value = u.phone;
    };

    window.copyUnit = async function (id) {
      if (state.profile.role !== "admin") return;
      const u = state.units.find((item) => item.id === id);
      if (!u) return;

      const copyPayload = {
        name: `${u.name} (Cópia)`,
        address: u.address || "",
        city: u.city || "",
        state: u.state || "",
        phone: u.phone || ""
      };

      try {
        await addDoc(collection(db, "dolphin_meds_units"), copyPayload);
        showToast("Unidade copiada com sucesso!", "success");
      } catch (err) {
        showToast("Erro ao copiar unidade: " + err.message, "error");
      }
    };

    window.deleteUnit = async function (id) {
      if (state.profile.role !== "admin") return;

      const u = state.units.find((item) => item.id === id);
      const ok = await showConfirmModal(
        "Excluir Unidade",
        `Deseja realmente excluir a unidade "${u?.name || id}"? Esta ação removerá o registro da unidade.`
      );
      if (!ok) return;

      try {
        await deleteDoc(doc(db, "dolphin_meds_units", id));
        if (state.activeUnitId === id) {
          const fallbackUnit = state.units.find((item) => item.id !== id);
          if (fallbackUnit) {
            handleUnitChange(fallbackUnit.id);
          }
        }
        showToast("Unidade excluída com sucesso!", "info");
      } catch (err) {
        showToast("Erro ao excluir unidade: " + err.message, "error");
      }
    };

    async function copyEvaluationById(evalId) {
      const ev = state.evaluations.find((e) => e.id === evalId);
      if (!ev) return;

      const m = ev.measurements || {};
      const fmtM = (v) => (v !== null && v !== undefined ? `${formatNumberBR(v, 1)} cm` : "Não informado");
      const summaryText = [
        `FICHA ANTROPOMÉTRICA - ${state.gymConfig.gymName}`,
        `Aluno(a): ${ev.studentName} (${ev.sex}) • Data: ${formatDateBR(ev.date)}`,
        `Unidade: ${ev.unitName} • Profissional: ${ev.professionalName}`,
        `Peso: ${formatNumberBR(ev.weight, 1)} kg • Altura: ${formatNumberBR(ev.height, 1)} cm`,
        `IMC: ${formatNumberBR(ev.bmi, 2)} (${ev.bmiClassification})`,
        `% Gordura: ${ev.bodyFat ? formatNumberBR(ev.bodyFat, 1) + "%" : "Não informado"} (${ev.bodyFatMethod})`,
        `Pescoço: ${fmtM(m.neck)} | Tórax: ${fmtM(m.chest)} | Cintura: ${fmtM(m.waist)} | Abdômen: ${fmtM(m.abdomen)} | Quadril: ${fmtM(m.hip)}`,
        `Braço D/E: ${fmtM(m.armR)} / ${fmtM(m.armL)} | Coxa D/E: ${fmtM(m.thighR)} / ${fmtM(m.thighL)} | Panturrilha D/E: ${fmtM(m.calfR)} / ${fmtM(m.calfL)}`,
        `Observações: ${ev.notes || "Não informado"}`
      ].join("\n");

      try {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          await navigator.clipboard.writeText(summaryText);
        }
        const clonedEval = {
          ...ev,
          date: new Date().toISOString().split("T")[0],
          createdAt: new Date().toISOString()
        };
        delete clonedEval.id;
        const docRef = await addDoc(collection(db, "dolphin_meds_evaluations"), clonedEval);
        state.selectedEvalId = docRef.id;
        showToast("Ficha copiada para a área de transferência e duplicada no histórico!", "success");
        renderStudentHistory();
      } catch (err) {
        showToast("Erro ao copiar ficha: " + err.message, "error");
      }
    }

    async function deleteEvaluationById(evalId) {
      const ev = state.evaluations.find((e) => e.id === evalId);
      if (!ev) return;

      const ok = await showConfirmModal(
        "Excluir Ficha Antropométrica",
        `Deseja excluir permanentemente a avaliação de ${ev.studentName} realizada em ${formatDateBR(ev.date)}?`
      );
      if (!ok) return;

      try {
        await deleteDoc(doc(db, "dolphin_meds_evaluations", ev.id));
        if (state.selectedEvalId === ev.id) {
          state.selectedEvalId = null;
        }
        showToast("Ficha excluída com sucesso!", "info");
        renderStudentHistory();
      } catch (err) {
        showToast("Erro ao excluir ficha: " + err.message, "error");
      }
    }

    window.copyEvaluationById = copyEvaluationById;
    window.deleteEvaluationById = deleteEvaluationById;

    // Copiar ficha antropométrica selecionada (resumo formatado + duplicação no histórico)
    document.getElementById("btn-copy-selected-eval").addEventListener("click", async () => {
      if (!state.selectedEvalId) return;
      await copyEvaluationById(state.selectedEvalId);
    });

    // Excluir ficha antropométrica selecionada
    document.getElementById("btn-delete-selected-eval").addEventListener("click", async () => {
      if (!state.selectedEvalId) return;
      await deleteEvaluationById(state.selectedEvalId);
    });

    // Exportar Backup JSON
    document.getElementById("btn-export-backup").addEventListener("click", () => {
      const backupData = {
        exportedAt: new Date().toISOString(),
        platform: "Dolphin Med's",
        gymConfig: state.gymConfig,
        units: state.units,
        pros: state.pros,
        students: state.students,
        evaluations: state.evaluations
      };
      const blob = new Blob([JSON.stringify(backupData, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `dolphin_meds_backup_${new Date().toISOString().split("T")[0]}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast("Backup JSON exportado com sucesso!", "success");
    });

    // Importar / Restaurar Backup JSON
    document.getElementById("input-import-backup").addEventListener("change", async (e) => {
      const file = e.target.files[0];
      if (!file) return;

      const ok = await showConfirmModal(
        "Restaurar Backup",
        "Deseja importar os dados deste arquivo JSON para o banco de dados na nuvem?"
      );
      if (!ok) {
        e.target.value = "";
        return;
      }

      try {
        const text = await file.text();
        const data = JSON.parse(text);

        if (data.gymConfig) await setDoc(doc(db, "dolphin_meds_meta", "gym_config"), data.gymConfig);
        if (Array.isArray(data.units)) {
          for (const u of data.units) await setDoc(doc(db, "dolphin_meds_units", u.id), u);
        }
        if (Array.isArray(data.pros)) {
          for (const p of data.pros) await setDoc(doc(db, "dolphin_meds_pros", p.email), p);
        }
        if (Array.isArray(data.students)) {
          for (const s of data.students) await setDoc(doc(db, "dolphin_meds_students", s.id), s);
        }
        if (Array.isArray(data.evaluations)) {
          for (const ev of data.evaluations) await setDoc(doc(db, "dolphin_meds_evaluations", ev.id), ev);
        }

        showToast("Backup restaurado com sucesso!", "success");
      } catch (err) {
        showToast("Arquivo de backup inválido: " + err.message, "error");
      }
      e.target.value = "";
    });

    function fillSettingsForm() {
      const cfg = state.gymConfig || {};
      const setVal = (id, v) => {
        const el = document.getElementById(id);
        if (el && v !== undefined && v !== null) el.value = v;
      };
      setVal("cfg-gym-name", cfg.gymName);
      setVal("cfg-unit-name", cfg.unitName);
      setVal("cfg-address", cfg.address);
      setVal("cfg-city", cfg.city);
      setVal("cfg-state", cfg.state);
      setVal("cfg-country", cfg.country || "Brasil");
      setVal("cfg-phone", cfg.phone);

      state.pendingLogoDataUrl = cfg.logoUrl || "";
      renderLogoPreview();
    }

    function renderLogoPreview() {
      const box = document.getElementById("cfg-logo-preview-box");
      const btnRemove = document.getElementById("btn-remove-logo");
      if (!box) return;

      if (state.pendingLogoDataUrl) {
        box.innerHTML = `<img src="${state.pendingLogoDataUrl}" alt="Prévia do Logotipo" class="w-full h-full object-contain" />`;
        if (btnRemove) btnRemove.classList.remove("hidden");
      } else {
        box.innerHTML = `<i data-lucide="image" class="w-7 h-7 text-zinc-500"></i>`;
        if (btnRemove) btnRemove.classList.add("hidden");
        lucide.createIcons();
      }
    }

    const logoFileInput = document.getElementById("cfg-logo-file");
    if (logoFileInput) {
      logoFileInput.addEventListener("change", (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        if (!file.type.startsWith("image/")) {
          showToast("Selecione um arquivo de imagem válido (PNG, JPG ou WEBP).", "error");
          e.target.value = "";
          return;
        }

        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => {
            const maxSide = 320;
            let w = img.width;
            let h = img.height;
            if (w > maxSide || h > maxSide) {
              if (w > h) {
                h = Math.round((h * maxSide) / w);
                w = maxSide;
              } else {
                w = Math.round((w * maxSide) / h);
                h = maxSide;
              }
            }
            const canvas = document.createElement("canvas");
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, w, h);
            state.pendingLogoDataUrl = canvas.toDataURL("image/png", 0.9);
            renderLogoPreview();
            showToast("Imagem carregada da galeria. Clique em Salvar Configurações para aplicar.", "info");
          };
          img.src = ev.target.result;
        };
        reader.readAsDataURL(file);
        e.target.value = "";
      });
    }

    const btnRemoveLogo = document.getElementById("btn-remove-logo");
    if (btnRemoveLogo) {
      btnRemoveLogo.addEventListener("click", () => {
        state.pendingLogoDataUrl = "";
        renderLogoPreview();
      });
    }

    const gymSettingsForm = document.getElementById("gym-settings-form");
    if (gymSettingsForm) {
      gymSettingsForm.addEventListener("submit", async (e) => {
        e.preventDefault();
        if (state.profile?.role !== "admin") {
          showToast("Apenas o Administrador Principal pode alterar as configurações.", "error");
          return;
        }

        const updatedConfig = {
          gymName: document.getElementById("cfg-gym-name").value.trim(),
          unitName: document.getElementById("cfg-unit-name").value.trim(),
          logoUrl: state.pendingLogoDataUrl || "",
          address: document.getElementById("cfg-address").value.trim(),
          city: document.getElementById("cfg-city").value.trim(),
          state: document.getElementById("cfg-state").value.trim().toUpperCase(),
          country: document.getElementById("cfg-country").value.trim() || "Brasil",
          phone: document.getElementById("cfg-phone").value.trim(),
          updatedAt: new Date().toISOString()
        };

        try {
          await setDoc(doc(db, "dolphin_meds_meta", "gym_config"), updatedConfig);
          state.gymConfig = { ...state.gymConfig, ...updatedConfig };
          document.getElementById("sidebar-gym-name").textContent = state.gymConfig.gymName;
          updateBrandLogos();
          showToast("Configurações da academia salvas com sucesso!", "success");
        } catch (err) {
          showToast("Erro ao salvar configurações: " + err.message, "error");
        }
      });
    }

    function refreshAllViews() {
      refreshDashboard();
      renderStudentsList();
      populateStudentSelects();
      renderUnitsList();
    }

    // Inicializa ícones e seleciona aba inicial
    lucide.createIcons();
    document.querySelector('.nav-btn[data-view="dashboard"]').classList.add("bg-zinc-800", "text-yellow-400");
  </script>
</body>
</html>
