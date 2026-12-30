```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ArenaX — Multi-Game Tournament Arena</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            arena: {
              bg: '#090d16',
              card: '#111827',
              card2: '#161f33',
              border: '#1f2a44'
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #090d16;
      color: #f1f5f9;
    }
    .game-card {
      transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }
    .game-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 18px 36px -14px rgba(0, 0, 0, 0.7);
    }
    .nav-pill.active {
      background: linear-gradient(135deg, #4f46e5, #7c3aed);
      color: #ffffff;
      box-shadow: 0 4px 14px -2px rgba(99, 102, 241, 0.5);
    }
    /* Chess styling */
    .chess-board {
      display: grid;
      grid-template-columns: repeat(8, 1fr);
      aspect-ratio: 1 / 1;
      width: 100%;
      max-width: 440px;
      user-select: none;
    }
    .chess-sq {
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      cursor: pointer;
      font-size: clamp(1.35rem, 4.8vw, 2.35rem);
      line-height: 1;
      transition: background-color 0.12s ease;
    }
    .chess-sq.light { background-color: #e2e8f0; color: #0f172a; }
    .chess-sq.dark { background-color: #475569; color: #0f172a; }
    .chess-sq.selected { background-color: #818cf8 !important; box-shadow: inset 0 0 0 3px #eef2ff; }
    .chess-sq.hint::after {
      content: '';
      width: 28%;
      height: 28%;
      border-radius: 999px;
      background: rgba(16, 185, 129, 0.75);
      position: absolute;
    }
    .chess-sq.capture-hint {
      box-shadow: inset 0 0 0 4px rgba(244, 63, 94, 0.85);
    }
    .chess-piece-white {
      color: #ffffff;
      text-shadow: 0 1px 2px rgba(15,23,42,0.9), 0 0 3px rgba(15,23,42,0.75);
    }
    .chess-piece-black {
      color: #0b1120;
      text-shadow: 0 0 2px rgba(255,255,255,0.45);
    }
    /* Ludo styling */
    .ludo-grid {
      display: grid;
      grid-template-columns: repeat(15, 1fr);
      grid-template-rows: repeat(15, 1fr);
      aspect-ratio: 1 / 1;
      width: 100%;
      max-width: 450px;
      background: #e2e8f0;
      gap: 1px;
      border: 3px solid #334155;
      border-radius: 12px;
      overflow: hidden;
    }
    .ludo-cell {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 9px;
      background: #f8fafc;
    }
    .ludo-token {
      width: 72%;
      height: 72%;
      border-radius: 999px;
      border: 2px solid #ffffff;
      box-shadow: 0 2px 4px rgba(0,0,0,0.45);
      cursor: pointer;
      transition: transform 0.15s ease;
    }
    .ludo-token.movable {
      animation: pulseToken 0.9s infinite alternate;
      cursor: pointer;
      z-index: 10;
    }
    @keyframes pulseToken {
      from { transform: scale(1); box-shadow: 0 0 0 2px rgba(255,255,255,0.9), 0 0 6px #facc15; }
      to { transform: scale(1.18); box-shadow: 0 0 0 3px #facc15, 0 0 12px #facc15; }
    }
    /* Puzzle styling */
    .puzzle-grid {
      display: grid;
      gap: 8px;
      aspect-ratio: 1 / 1;
      width: 100%;
      max-width: 340px;
    }
    .puzzle-tile {
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: clamp(1.2rem, 4.5vw, 1.8rem);
      border-radius: 14px;
      cursor: pointer;
      user-select: none;
      transition: transform 0.12s ease, background 0.15s ease;
    }
    .puzzle-tile:active { transform: scale(0.95); }
    .toast-enter { animation: slideUp 0.22s ease-out; }
    @keyframes slideUp {
      from { opacity: 0; transform: translateY(14px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .modal-panel { animation: scaleIn 0.18s ease-out; }
    @keyframes scaleIn {
      from { opacity: 0; transform: scale(0.95) translateY(8px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Sticky Header -->
  <header class="bg-slate-950/90 backdrop-blur border-b border-arena-border sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0 cursor-pointer" data-go="home">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 via-violet-500 to-fuchsia-500 flex items-center justify-center shrink-0 shadow-lg shadow-indigo-500/30">
          <i data-lucide="gamepad-2" class="w-5 h-5 text-white"></i>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-white truncate">ArenaX</h1>
            <span id="cloudStatusBadge" class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-slate-800 text-slate-300 border border-slate-700">
              <span id="cloudStatusDot" class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
              <span id="cloudStatusText">Local Mode</span>
            </span>
          </div>
          <p class="text-[11px] text-slate-400 truncate">Multi-Game Tournament Hub</p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <div class="hidden sm:flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-amber-500/10 border border-amber-500/25 text-amber-300 text-xs font-bold">
          <i data-lucide="coins" class="w-3.5 h-3.5"></i>
          <span id="headerCoins">250</span> XP
        </div>
        <button id="btnOpenProfile" type="button" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition">
          <i data-lucide="user" class="w-3.5 h-3.5 text-indigo-400"></i>
          <span id="headerPlayerName" class="max-w-[90px] truncate">Player1</span>
        </button>
      </div>
    </div>

    <!-- Navigation Bar -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pb-2.5 overflow-x-auto">
      <nav class="flex items-center gap-1.5 min-w-max" aria-label="Primary navigation">
        <button type="button" data-go="home" class="nav-pill active inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="home" class="w-3.5 h-3.5"></i> Home
        </button>
        <button type="button" data-go="freefire" class="nav-pill inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="flame" class="w-3.5 h-3.5 text-orange-400"></i> Free Fire
        </button>
        <button type="button" data-go="bgmi" class="nav-pill inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="crosshair" class="w-3.5 h-3.5 text-amber-400"></i> BGMI
        </button>
        <button type="button" data-go="chess" class="nav-pill inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="crown" class="w-3.5 h-3.5 text-cyan-400"></i> Chess
        </button>
        <button type="button" data-go="ludo" class="nav-pill inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="dices" class="w-3.5 h-3.5 text-emerald-400"></i> Ludo
        </button>
        <button type="button" data-go="carrace" class="nav-pill inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="car" class="w-3.5 h-3.5 text-rose-400"></i> Car Race
        </button>
        <button type="button" data-go="puzzle" class="nav-pill inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="puzzle" class="w-3.5 h-3.5 text-violet-400"></i> Puzzle Solve
        </button>
        <button type="button" data-go="leaderboard" class="nav-pill inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
          <i data-lucide="trophy" class="w-3.5 h-3.5 text-yellow-400"></i> Leaderboard
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- ==================== VIEW: HOME ==================== -->
    <section id="view-home" class="space-y-6">
      <!-- Hero Banner -->
      <div class="relative overflow-hidden rounded-3xl border border-arena-border bg-gradient-to-br from-indigo-950 via-slate-900 to-fuchsia-950 p-6 sm:p-10 shadow-2xl">
        <div class="relative z-10 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
          <div class="max-w-2xl space-y-3">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-indigo-500/20 text-indigo-300 border border-indigo-400/30">
              <i data-lucide="zap" class="w-3.5 h-3.5"></i> Esports & Arcade Tournament Platform
            </span>
            <h2 class="text-3xl sm:text-4xl font-black tracking-tight text-white leading-tight">
              Play, Compete & Dominate in <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-indigo-400 to-fuchsia-400">6 Epic Games</span>
            </h2>
            <p class="text-sm sm:text-base text-slate-300 leading-relaxed">
              Manage live <strong>Free Fire</strong> &amp; <strong>BGMI</strong> custom room tournaments with auto points tables, or jump straight into playable <strong>Chess</strong>, <strong>Ludo</strong>, <strong>Car Race</strong>, and <strong>Puzzle Solve</strong> right in your browser to earn Arena XP.
            </p>
            <div class="flex flex-wrap gap-2.5 pt-1">
              <button type="button" data-go="freefire" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold bg-gradient-to-r from-orange-500 to-rose-500 hover:opacity-95 text-white shadow-lg shadow-orange-500/25 transition">
                <i data-lucide="flame" class="w-4 h-4"></i> Join Free Fire
              </button>
              <button type="button" data-go="carrace" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold bg-white/10 hover:bg-white/20 text-white border border-white/15 transition">
                <i data-lucide="play" class="w-4 h-4"></i> Play Mini-Games
              </button>
            </div>
          </div>

          <!-- Stats Card -->
          <div class="grid grid-cols-2 gap-3 shrink-0 lg:w-72">
            <div class="rounded-2xl bg-slate-950/60 border border-white/10 p-4">
              <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Active Games</p>
              <p class="text-2xl font-black text-white mt-1">6</p>
              <p class="text-[11px] text-emerald-400 mt-0.5">4 Playable Live</p>
            </div>
            <div class="rounded-2xl bg-slate-950/60 border border-white/10 p-4">
              <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Your XP</p>
              <p id="homeCoins" class="text-2xl font-black text-amber-300 mt-1">250</p>
              <p class="text-[11px] text-slate-400 mt-0.5">Earned locally</p>
            </div>
            <div class="rounded-2xl bg-slate-950/60 border border-white/10 p-4">
              <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Squads</p>
              <p id="homeSquadCount" class="text-2xl font-black text-cyan-300 mt-1">12</p>
              <p class="text-[11px] text-slate-400 mt-0.5">FF & BGMI Rooms</p>
            </div>
            <div class="rounded-2xl bg-slate-950/60 border border-white/10 p-4">
              <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Matches</p>
              <p id="homeMatchCount" class="text-2xl font-black text-fuchsia-300 mt-1">0</p>
              <p class="text-[11px] text-slate-400 mt-0.5">Played this session</p>
            </div>
          </div>
        </div>
        <div class="pointer-events-none absolute -right-24 -top-24 w-72 h-72 rounded-full bg-fuchsia-500/20 blur-3xl"></div>
        <div class="pointer-events-none absolute -left-24 -bottom-24 w-72 h-72 rounded-full bg-cyan-500/15 blur-3xl"></div>
      </div>

      <!-- 6 Game Cards Grid -->
      <div>
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-lg font-extrabold text-white">Choose Your Arena</h3>
          <span class="text-xs text-slate-400">All games & rooms ready</span>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <!-- Free Fire -->
          <div class="game-card rounded-2xl bg-arena-card border border-arena-border hover:border-orange-500/60 overflow-hidden flex flex-col">
            <div class="h-28 bg-gradient-to-br from-orange-600 via-red-600 to-amber-500 p-5 flex items-end justify-between relative">
              <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-black/40 text-white">Tournament Room</span>
              <i data-lucide="flame" class="w-14 h-14 text-white/25 absolute right-4 top-4"></i>
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-4">
              <div>
                <h4 class="text-lg font-bold text-white">Free Fire</h4>
                <p class="text-xs text-slate-400 mt-1">Custom Room ID/Password, Squad Registration, Kill + Placement Points Table & Booyah Tracker.</p>
              </div>
              <button type="button" data-go="freefire" class="w-full py-2.5 rounded-xl text-xs font-bold bg-orange-500/15 hover:bg-orange-500 text-orange-300 hover:text-white border border-orange-500/30 transition">
                Open Tournament Lobby
              </button>
            </div>
          </div>

          <!-- BGMI -->
          <div class="game-card rounded-2xl bg-arena-card border border-arena-border hover:border-amber-500/60 overflow-hidden flex flex-col">
            <div class="h-28 bg-gradient-to-br from-amber-600 via-yellow-600 to-slate-800 p-5 flex items-end justify-between relative">
              <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-black/40 text-white">Tournament Room</span>
              <i data-lucide="crosshair" class="w-14 h-14 text-white/25 absolute right-4 top-4"></i>
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-4">
              <div>
                <h4 class="text-lg font-bold text-white">BGMI</h4>
                <p class="text-xs text-slate-400 mt-1">Erangel / Miramar / Sanhok squad rooms, Finish Points + Rank calculator, and WWCD Leaderboard.</p>
              </div>
              <button type="button" data-go="bgmi" class="w-full py-2.5 rounded-xl text-xs font-bold bg-amber-500/15 hover:bg-amber-500 text-amber-300 hover:text-white border border-amber-500/30 transition">
                Open Tournament Lobby
              </button>
            </div>
          </div>

          <!-- Chess -->
          <div class="game-card rounded-2xl bg-arena-card border border-arena-border hover:border-cyan-500/60 overflow-hidden flex flex-col">
            <div class="h-28 bg-gradient-to-br from-cyan-600 via-sky-700 to-indigo-800 p-5 flex items-end justify-between relative">
              <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-emerald-500/90 text-slate-950">Playable Live</span>
              <i data-lucide="crown" class="w-14 h-14 text-white/25 absolute right-4 top-4"></i>
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-4">
              <div>
                <h4 class="text-lg font-bold text-white">Chess</h4>
                <p class="text-xs text-slate-400 mt-1">Play real 8×8 Chess vs AI Bot or 2-Player Pass & Play with legal move hints, captures & undo.</p>
              </div>
              <button type="button" data-go="chess" class="w-full py-2.5 rounded-xl text-xs font-bold bg-cyan-500/15 hover:bg-cyan-500 text-cyan-300 hover:text-white border border-cyan-500/30 transition">
                Play Chess Now
              </button>
            </div>
          </div>

          <!-- Ludo -->
          <div class="game-card rounded-2xl bg-arena-card border border-arena-border hover:border-emerald-500/60 overflow-hidden flex flex-col">
            <div class="h-28 bg-gradient-to-br from-emerald-600 via-teal-600 to-cyan-700 p-5 flex items-end justify-between relative">
              <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-emerald-500/90 text-slate-950">Playable Live</span>
              <i data-lucide="dices" class="w-14 h-14 text-white/25 absolute right-4 top-4"></i>
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-4">
              <div>
                <h4 class="text-lg font-bold text-white">Ludo</h4>
                <p class="text-xs text-slate-400 mt-1">4-Color classic board game with dice rolls, rolling 6 to unlock tokens, safe zones & cutting opponents.</p>
              </div>
              <button type="button" data-go="ludo" class="w-full py-2.5 rounded-xl text-xs font-bold bg-emerald-500/15 hover:bg-emerald-500 text-emerald-300 hover:text-white border border-emerald-500/30 transition">
                Play Ludo Now
              </button>
            </div>
          </div>

          <!-- Car Race -->
          <div class="game-card rounded-2xl bg-arena-card border border-arena-border hover:border-rose-500/60 overflow-hidden flex flex-col">
            <div class="h-28 bg-gradient-to-br from-rose-600 via-pink-600 to-purple-700 p-5 flex items-end justify-between relative">
              <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-emerald-500/90 text-slate-950">Playable Live</span>
              <i data-lucide="car" class="w-14 h-14 text-white/25 absolute right-4 top-4"></i>
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-4">
              <div>
                <h4 class="text-lg font-bold text-white">Car Race</h4>
                <p class="text-xs text-slate-400 mt-1">High-speed highway dodger! Dodge traffic, grab turbo coins, beat your high score with sound effects.</p>
              </div>
              <button type="button" data-go="carrace" class="w-full py-2.5 rounded-xl text-xs font-bold bg-rose-500/15 hover:bg-rose-500 text-rose-300 hover:text-white border border-rose-500/30 transition">
                Start Racing
              </button>
            </div>
          </div>

          <!-- Puzzle Solve -->
          <div class="game-card rounded-2xl bg-arena-card border border-arena-border hover:border-violet-500/60 overflow-hidden flex flex-col">
            <div class="h-28 bg-gradient-to-br from-violet-600 via-purple-600 to-indigo-700 p-5 flex items-end justify-between relative">
              <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-emerald-500/90 text-slate-950">Playable Live</span>
              <i data-lucide="puzzle" class="w-14 h-14 text-white/25 absolute right-4 top-4"></i>
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-4">
              <div>
                <h4 class="text-lg font-bold text-white">Puzzle Solve</h4>
                <p class="text-xs text-slate-400 mt-1">3×3 & 4×4 Speed Sliding Number Puzzle with timer, move counter, guaranteed-solvable shuffles & best times.</p>
              </div>
              <button type="button" data-go="puzzle" class="w-full py-2.5 rounded-xl text-xs font-bold bg-violet-500/15 hover:bg-violet-500 text-violet-300 hover:text-white border border-violet-500/30 transition">
                Solve Puzzle
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Note on local play -->
      <div class="rounded-2xl bg-slate-900/70 border border-arena-border p-4 text-xs text-slate-400 flex items-start gap-3">
        <i data-lucide="info" class="w-4 h-4 text-indigo-400 shrink-0 mt-0.5"></i>
        <p id="homeSyncNote">Connected to <strong>Firebase Cloud Firestore (x-tournament-d7032)</strong>. Registered squads, live points tables, Arena XP, and leaderboard scores sync automatically across devices when Firestore is enabled.</p>
      </div>
    </section>

    <!-- ==================== VIEW: FREE FIRE ==================== -->
    <section id="view-freefire" class="hidden space-y-5"></section>

    <!-- ==================== VIEW: BGMI ==================== -->
    <section id="view-bgmi" class="hidden space-y-5"></section>

    <!-- ==================== VIEW: CHESS ==================== -->
    <section id="view-chess" class="hidden space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 bg-arena-card border border-arena-border rounded-2xl p-4">
        <div>
          <h2 class="text-xl font-extrabold text-white flex items-center gap-2">
            <i data-lucide="crown" class="w-5 h-5 text-cyan-400"></i> Arena Chess
          </h2>
          <p class="text-xs text-slate-400">Select a piece to see legal moves. Win to earn <strong class="text-amber-300">+100 XP</strong>!</p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <select id="chessModeSelect" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 border border-slate-700 text-white focus:outline-none">
            <option value="ai">Vs Computer (Bot)</option>
            <option value="pvp">2-Player Pass & Play</option>
          </select>
          <button type="button" id="btnChessUndo" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition">Undo</button>
          <button type="button" id="btnChessReset" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-cyan-600 hover:bg-cyan-500 text-white transition">New Game</button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 items-start">
        <div class="lg:col-span-2 bg-arena-card border border-arena-border rounded-2xl p-4 sm:p-6 flex flex-col items-center">
          <div class="w-full max-w-[440px] flex items-center justify-between mb-3 text-xs font-semibold">
            <span id="chessTurnBadge" class="px-3 py-1 rounded-full bg-indigo-500/20 text-indigo-300 border border-indigo-400/30">White's Turn</span>
            <span id="chessStatusText" class="text-slate-400">Game in progress</span>
          </div>
          <div id="chessBoard" class="chess-board rounded-xl overflow-hidden shadow-2xl border-4 border-slate-700"></div>
        </div>

        <div class="space-y-4">
          <div class="bg-arena-card border border-arena-border rounded-2xl p-4">
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Captured Pieces</h3>
            <div class="space-y-2 text-lg">
              <div><span class="text-[11px] font-semibold text-slate-500 block">White captured:</span><span id="chessCapWhite" class="min-h-[24px] block break-words">—</span></div>
              <div><span class="text-[11px] font-semibold text-slate-500 block">Black captured:</span><span id="chessCapBlack" class="min-h-[24px] block break-words">—</span></div>
            </div>
          </div>
          <div class="bg-arena-card border border-arena-border rounded-2xl p-4">
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Recent Moves</h3>
            <div id="chessMoveLog" class="max-h-48 overflow-y-auto text-xs font-mono text-slate-300 space-y-1">No moves yet.</div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW: LUDO ==================== -->
    <section id="view-ludo" class="hidden space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 bg-arena-card border border-arena-border rounded-2xl p-4">
        <div>
          <h2 class="text-xl font-extrabold text-white flex items-center gap-2">
            <i data-lucide="dices" class="w-5 h-5 text-emerald-400"></i> Classic Ludo Arena
          </h2>
          <p class="text-xs text-slate-400">Roll a <strong class="text-white">6</strong> to move out of home. Cut opponents to send them back! Win earns <strong class="text-amber-300">+120 XP</strong>.</p>
        </div>
        <div class="flex items-center gap-2">
          <select id="ludoPlayerCount" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 border border-slate-700 text-white">
            <option value="2">2 Players (Red vs Green)</option>
            <option value="4" selected>4 Players</option>
          </select>
          <button type="button" id="btnLudoReset" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-emerald-600 hover:bg-emerald-500 text-white transition">New Match</button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 items-start">
        <div class="lg:col-span-2 bg-arena-card border border-arena-border rounded-2xl p-3 sm:p-5 flex justify-center">
          <div id="ludoBoard" class="ludo-grid shadow-2xl"></div>
        </div>

        <div class="space-y-4">
          <div class="bg-arena-card border border-arena-border rounded-2xl p-5 text-center space-y-3">
            <div id="ludoTurnBanner" class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-bold bg-rose-500/20 text-rose-300 border border-rose-500/30">
              Red's Turn
            </div>
            <div id="ludoDiceBox" class="w-20 h-20 mx-auto rounded-2xl bg-slate-900 border-2 border-slate-700 flex items-center justify-center text-4xl font-black text-white shadow-inner">
              🎲
            </div>
            <button type="button" id="btnLudoRoll" class="w-full py-2.5 rounded-xl text-sm font-bold bg-gradient-to-r from-emerald-500 to-teal-500 hover:opacity-95 text-white shadow-lg transition">
              Roll Dice
            </button>
            <p id="ludoHintText" class="text-xs text-slate-400">Tap Roll Dice to start your turn.</p>
          </div>

          <div class="bg-arena-card border border-arena-border rounded-2xl p-4">
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Scoreboard</h3>
            <div id="ludoScores" class="space-y-2 text-xs"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW: CAR RACE ==================== -->
    <section id="view-carrace" class="hidden space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 bg-arena-card border border-arena-border rounded-2xl p-4">
        <div>
          <h2 class="text-xl font-extrabold text-white flex items-center gap-2">
            <i data-lucide="car" class="w-5 h-5 text-rose-400"></i> Turbo Highway Race
          </h2>
          <p class="text-xs text-slate-400">Use Arrow Keys / A-D or touch controls below. Collect gold coins & avoid crashes!</p>
        </div>
        <div class="flex items-center gap-2">
          <button type="button" id="btnRaceMute" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 inline-flex items-center gap-1.5">
            <i data-lucide="volume-2" class="w-3.5 h-3.5"></i> <span>Sound On</span>
          </button>
          <button type="button" id="btnRaceStart" class="px-4 py-1.5 rounded-lg text-xs font-bold bg-rose-600 hover:bg-rose-500 text-white transition">Start Race</button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 items-start">
        <div class="lg:col-span-2 bg-arena-card border border-arena-border rounded-2xl p-4 flex flex-col items-center gap-3">
          <div class="w-full max-w-[360px] flex items-center justify-between text-xs font-bold">
            <span class="text-slate-300">Score: <span id="raceScore" class="text-white font-mono">0</span></span>
            <span class="text-amber-300">Coins: <span id="raceCoins" class="font-mono">0</span></span>
            <span class="text-cyan-300">Best: <span id="raceBest" class="font-mono">0</span></span>
          </div>
          <div class="relative w-full max-w-[360px] rounded-2xl overflow-hidden border-2 border-slate-700 shadow-2xl bg-slate-900">
            <canvas id="raceCanvas" width="360" height="520" class="w-full h-auto block"></canvas>
            <div id="raceOverlay" class="absolute inset-0 bg-slate-950/75 flex flex-col items-center justify-center p-6 text-center gap-3">
              <i data-lucide="flag" class="w-10 h-10 text-rose-400"></i>
              <h3 id="raceOverlayTitle" class="text-xl font-black text-white">Ready to Race?</h3>
              <p id="raceOverlaySub" class="text-xs text-slate-300">Dodge incoming traffic and grab coins for bonus XP.</p>
              <button type="button" id="btnRaceOverlayStart" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-rose-600 hover:bg-rose-500 text-white shadow-lg transition">Play Now</button>
            </div>
          </div>
          <!-- Touch Controls -->
          <div class="flex items-center justify-center gap-4 w-full max-w-[360px] pt-1">
            <button type="button" id="btnRaceLeft" class="flex-1 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 active:bg-rose-600 text-white font-bold text-lg border border-slate-700 select-none">◀ Left</button>
            <button type="button" id="btnRaceRight" class="flex-1 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 active:bg-rose-600 text-white font-bold text-lg border border-slate-700 select-none">Right ▶</button>
          </div>
        </div>

        <div class="bg-arena-card border border-arena-border rounded-2xl p-5 space-y-3">
          <h3 class="text-sm font-bold text-white">Race Rewards</h3>
          <ul class="text-xs text-slate-300 space-y-2">
            <li class="flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-amber-400"></span> Every coin collected: +5 Arena XP</li>
            <li class="flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-cyan-400"></span> Distance speed increases every 500 pts</li>
            <li class="flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-rose-400"></span> Beat your personal best for +50 bonus XP</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW: PUZZLE SOLVE ==================== -->
    <section id="view-puzzle" class="hidden space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 bg-arena-card border border-arena-border rounded-2xl p-4">
        <div>
          <h2 class="text-xl font-extrabold text-white flex items-center gap-2">
            <i data-lucide="puzzle" class="w-5 h-5 text-violet-400"></i> Speed Puzzle Solve
          </h2>
          <p class="text-xs text-slate-400">Arrange tiles in order from 1 to N. Solve faster to win <strong class="text-amber-300">+80 XP</strong>!</p>
        </div>
        <div class="flex items-center gap-2">
          <select id="puzzleSizeSelect" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 border border-slate-700 text-white">
            <option value="3">3×3 (Easy)</option>
            <option value="4" selected>4×4 (Classic)</option>
          </select>
          <button type="button" id="btnPuzzleShuffle" class="px-4 py-1.5 rounded-lg text-xs font-bold bg-violet-600 hover:bg-violet-500 text-white transition">Shuffle / New</button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 items-start">
        <div class="lg:col-span-2 bg-arena-card border border-arena-border rounded-2xl p-6 flex flex-col items-center gap-4">
          <div class="flex items-center gap-6 text-sm font-bold">
            <div class="px-3.5 py-1.5 rounded-xl bg-slate-900 border border-slate-700 text-cyan-300 font-mono">
              ⏱ <span id="puzzleTimer">00:00</span>
            </div>
            <div class="px-3.5 py-1.5 rounded-xl bg-slate-900 border border-slate-700 text-violet-300 font-mono">
              Moves: <span id="puzzleMoves">0</span>
            </div>
          </div>
          <div id="puzzleGrid" class="puzzle-grid p-3 rounded-2xl bg-slate-900 border border-slate-700 shadow-2xl"></div>
          <p id="puzzleStatus" class="text-xs text-slate-400">Tap any tile adjacent to the empty slot (or use arrow keys).</p>
        </div>

        <div class="bg-arena-card border border-arena-border rounded-2xl p-5 space-y-3">
          <h3 class="text-sm font-bold text-white">Personal Best Times</h3>
          <div class="space-y-2 text-xs">
            <div class="flex items-center justify-between p-2.5 rounded-xl bg-slate-900 border border-slate-800">
              <span class="text-slate-400">3×3 Best</span>
              <span id="puzzleBest3" class="font-mono font-bold text-emerald-400">—</span>
            </div>
            <div class="flex items-center justify-between p-2.5 rounded-xl bg-slate-900 border border-slate-800">
              <span class="text-slate-400">4×4 Best</span>
              <span id="puzzleBest4" class="font-mono font-bold text-violet-400">—</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW: LEADERBOARD ==================== -->
    <section id="view-leaderboard" class="hidden space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 bg-arena-card border border-arena-border rounded-2xl p-4">
        <div>
          <h2 class="text-xl font-extrabold text-white flex items-center gap-2">
            <i data-lucide="trophy" class="w-5 h-5 text-yellow-400"></i> Global Arena Leaderboard
          </h2>
          <p class="text-xs text-slate-400">Top champions across Free Fire, BGMI, Chess, Ludo, Car Race, and Puzzle Solve.</p>
        </div>
        <select id="lbGameFilter" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 border border-slate-700 text-white">
          <option value="all">All Games</option>
          <option value="Free Fire">Free Fire</option>
          <option value="BGMI">BGMI</option>
          <option value="Chess">Chess</option>
          <option value="Ludo">Ludo</option>
          <option value="Car Race">Car Race</option>
          <option value="Puzzle Solve">Puzzle Solve</option>
        </select>
      </div>

      <div class="bg-arena-card border border-arena-border rounded-2xl overflow-hidden shadow-xl">
        <div class="overflow-x-auto">
          <table class="w-full text-left text-sm">
            <thead class="bg-slate-900/90 border-b border-arena-border text-xs font-bold uppercase tracking-wider text-slate-400">
              <tr>
                <th class="px-4 py-3">Rank</th>
                <th class="px-4 py-3">Player / Squad</th>
                <th class="px-4 py-3">Main Game</th>
                <th class="px-4 py-3 text-center">Wins</th>
                <th class="px-4 py-3 text-right">Arena XP</th>
              </tr>
            </thead>
            <tbody id="leaderboardBody" class="divide-y divide-arena-border/60"></tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <!-- Profile Modal -->
  <div id="profileModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/70 backdrop-blur-xs">
    <div class="modal-panel bg-arena-card border border-arena-border rounded-2xl w-full max-w-sm overflow-hidden shadow-2xl">
      <div class="px-5 py-4 border-b border-arena-border flex items-center justify-between">
        <h3 class="font-bold text-white">Player Profile</h3>
        <button type="button" data-close-modal="profileModal" class="p-1 text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form id="profileForm" class="p-5 space-y-4">
        <div>
          <label for="profileNameInput" class="block text-xs font-semibold text-slate-400 mb-1">Display Name / IGN</label>
          <input id="profileNameInput" type="text" maxlength="20" required class="w-full px-3.5 py-2 rounded-xl bg-slate-900 border border-slate-700 text-white text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>
        <div class="flex items-center justify-between p-3 rounded-xl bg-slate-900 border border-slate-800 text-xs">
          <span class="text-slate-400">Total Arena XP</span>
          <span id="profileXpDisplay" class="font-bold text-amber-300 text-sm">250 XP</span>
        </div>
        <button type="submit" class="w-full py-2.5 rounded-xl text-sm font-bold bg-indigo-600 hover:bg-indigo-500 text-white transition">Save Profile</button>
      </form>
    </div>
  </div>

  <!-- Footer -->
  <footer class="border-t border-arena-border bg-slate-950/80 mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
      <span>ArenaX — Multi-Game Tournament Hub • Free Fire, BGMI, Chess, Ludo, Car Race & Puzzle Solve</span>
      <button type="button" id="btnResetAllData" class="hover:text-rose-400 transition">Reset Saved Data</button>
    </div>
  </footer>

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <script>
    // =========================================================================
    // STORAGE & GLOBAL STATE
    // =========================================================================
    const STORE_KEY = 'arenax_multigame_v1';
    const BR_RANK_POINTS = { 1: 15, 2: 12, 3: 10, 4: 8, 5: 6, 6: 4, 7: 2, 8: 1 };

    function defaultBRRooms() {
      return {
        freefire: {
          title: 'Free Fire Booyah Cup',
          map: 'Bermuda',
          mode: 'Squad (4v4)',
          time: 'Today, 8:00 PM IST',
          roomId: 'FF-8421-904',
          roomPass: 'BOOYAH26',
          prize: '5,000 Arena XP',
          squads: [
            { id: 'ff1', name: 'Headshot Kings', kills: 12, rank: 1, matches: 2 },
            { id: 'ff2', name: 'Crimson Squad', kills: 9, rank: 2, matches: 2 },
            { id: 'ff3', name: 'Blaze Esports', kills: 10, rank: 3, matches: 2 },
            { id: 'ff4', name: 'Shadow Rush', kills: 6, rank: 4, matches: 2 },
            { id: 'ff5', name: 'Gloo Wall Pros', kills: 5, rank: 5, matches: 2 },
            { id: 'ff6', name: 'Zone Hunters', kills: 3, rank: 6, matches: 2 }
          ]
        },
        bgmi: {
          title: 'BGMI Pro Scrims',
          map: 'Erangel',
          mode: 'Squad Classic',
          time: 'Today, 9:30 PM IST',
          roomId: 'BGMI-5510-22',
          roomPass: 'WWCD99',
          prize: '6,000 Arena XP',
          squads: [
            { id: 'bg1', name: 'Soul Strikers', kills: 14, rank: 1, matches: 2 },
            { id: 'bg2', name: 'GodLike Fury', kills: 11, rank: 2, matches: 2 },
            { id: 'bg3', name: 'Clutch Nation', kills: 8, rank: 3, matches: 2 },
            { id: 'bg4', name: 'Erangel Wolves', kills: 7, rank: 4, matches: 2 },
            { id: 'bg5', name: 'M416 Legends', kills: 4, rank: 5, matches: 2 },
            { id: 'bg6', name: 'Pochinki Ops', kills: 2, rank: 7, matches: 2 }
          ]
        }
      };
    }

    function defaultStore() {
      return {
        playerName: 'Player1',
        xp: 250,
        wins: 0,
        matchesPlayed: 0,
        raceBest: 0,
        puzzleBest3: null,
        puzzleBest4: null,
        rooms: defaultBRRooms(),
        leaderboard: [
          { name: 'Rohan_FF', game: 'Free Fire', wins: 14, xp: 1940 },
          { name: 'Aarav_BGMI', game: 'BGMI', wins: 11, xp: 1620 },
          { name: 'GrandMaster_K', game: 'Chess', wins: 18, xp: 1880 },
          { name: 'LudoKing_Sam', game: 'Ludo', wins: 9, xp: 1120 },
          { name: 'NitroDrift', game: 'Car Race', wins: 15, xp: 1470 },
          { name: 'BrainWave_99', game: 'Puzzle Solve', wins: 12, xp: 1310 }
        ]
      };
    }

    let store = defaultStore();
    try {
      const saved = localStorage.getItem(STORE_KEY);
      if (saved) {
        const parsed = JSON.parse(saved);
        if (parsed && parsed.rooms) store = { ...defaultStore(), ...parsed };
      }
    } catch (e) {}

    // =========================================================================
    // FIREBASE CLOUD FIRESTORE SYNC (x-tournament-d7032)
    // =========================================================================
    const FIREBASE_CONFIG = {
      apiKey: "AIzaSyAOxtxS3ADj1xT85MahdALvKgXHfW7zyOQ",
      authDomain: "x-tournament-d7032.firebaseapp.com",
      projectId: "x-tournament-d7032",
      storageBucket: "x-tournament-d7032.firebasestorage.app",
      messagingSenderId: "623213864608",
      appId: "1:623213864608:web:b9b996d9a9eac1e27e0bc5",
      measurementId: "G-XG0E3B0QMG"
    };

    let db = null;
    let cloudOnline = false;
    let cloudPlayers = [];

    function getPlayerDocId() {
      let id = '';
      try { id = localStorage.getItem('arenax_player_uid') || ''; } catch (e) {}
      if (!id) {
        id = 'p_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2, 7);
        try { localStorage.setItem('arenax_player_uid', id); } catch (e) {}
      }
      return id;
    }

    function setCloudStatus(connected, label) {
      cloudOnline = connected;
      const badge = document.getElementById('cloudStatusBadge');
      const dot = document.getElementById('cloudStatusDot');
      const txt = document.getElementById('cloudStatusText');
      if (!badge || !dot || !txt) return;
      if (connected) {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30';
        dot.className = 'w-1.5 h-1.5 rounded-full bg-emerald-400';
        txt.textContent = label || 'Cloud Live';
      } else {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-500/15 text-amber-300 border border-amber-500/30';
        dot.className = 'w-1.5 h-1.5 rounded-full bg-amber-400';
        txt.textContent = label || 'Local Mode';
      }
    }

    function syncPlayerToCloud() {
      if (!db) return;
      try {
        db.collection('players').doc(getPlayerDocId()).set({
          name: store.playerName,
          xp: store.xp,
          wins: store.wins,
          matchesPlayed: store.matchesPlayed,
          raceBest: store.raceBest || 0,
          puzzleBest3: store.puzzleBest3,
          puzzleBest4: store.puzzleBest4,
          game: 'All Games',
          updatedAt: Date.now()
        }, { merge: true }).then(() => {
          setCloudStatus(true, 'Cloud Live');
        }).catch(() => {
          setCloudStatus(false, 'Local Mode');
        });
      } catch (e) {}
    }

    function syncRoomToCloud(gameKey) {
      if (!db || !store.rooms[gameKey]) return;
      try {
        db.collection('rooms').doc(gameKey).set(store.rooms[gameKey]).then(() => {
          setCloudStatus(true, 'Cloud Live');
        }).catch(() => {
          setCloudStatus(false, 'Local Mode');
        });
      } catch (e) {}
    }

    function initFirebaseSync() {
      try {
        if (typeof firebase === 'undefined' || !firebase.initializeApp) {
          setCloudStatus(false, 'Local Mode');
          return;
        }
        if (!firebase.apps.length) {
          firebase.initializeApp(FIREBASE_CONFIG);
        }
        db = firebase.firestore();

        // Listen to Free Fire & BGMI rooms in real time
        ['freefire', 'bgmi'].forEach((gk) => {
          db.collection('rooms').doc(gk).onSnapshot((doc) => {
            setCloudStatus(true, 'Cloud Live');
            if (doc.exists && doc.data() && Array.isArray(doc.data().squads)) {
              store.rooms[gk] = doc.data();
              try { localStorage.setItem(STORE_KEY, JSON.stringify(store)); } catch (e) {}
              updateHeaderStats();
              if (currentView === gk) renderBRView(gk);
            } else {
              // Seed initial room to Firestore on first run
              syncRoomToCloud(gk);
            }
          }, () => {
            setCloudStatus(false, 'Enable Firestore');
          });
        });

        // Listen to live global leaderboard players
        db.collection('players').orderBy('xp', 'desc').limit(30).onSnapshot((snap) => {
          setCloudStatus(true, 'Cloud Live');
          const arr = [];
          snap.forEach((doc) => {
            const d = doc.data();
            if (d && d.name) arr.push({ id: doc.id, name: d.name, game: d.game || 'All Games', wins: d.wins || 0, xp: d.xp || 0 });
          });
          cloudPlayers = arr;
          if (currentView === 'leaderboard') renderLeaderboard();
        }, () => {
          setCloudStatus(false, 'Enable Firestore');
        });

        syncPlayerToCloud();
      } catch (e) {
        setCloudStatus(false, 'Local Mode');
      }
    }

    function saveStore() {
      try { localStorage.setItem(STORE_KEY, JSON.stringify(store)); } catch (e) {}
      if (db) {
        syncPlayerToCloud();
        if (currentView === 'freefire') syncRoomToCloud('freefire');
        if (currentView === 'bgmi') syncRoomToCloud('bgmi');
      }
    }

    function addXP(amount, reason, isWin = false) {
      store.xp += amount;
      if (isWin) store.wins += 1;
      store.matchesPlayed += 1;
      saveStore();
      updateHeaderStats();
      showToast(`+${amount} XP — ${reason}`, 'success');
    }

    function escapeHtml(s) {
      return String(s ?? '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
    }

    function showToast(msg, type = 'info') {
      const c = document.getElementById('toastContainer');
      const el = document.createElement('div');
      const styles = {
        success: 'bg-emerald-600 text-white',
        error: 'bg-rose-600 text-white',
        info: 'bg-slate-800 text-white border border-slate-700'
      };
      el.className = `toast-enter pointer-events-auto px-4 py-2.5 rounded-xl shadow-xl text-xs font-semibold ${styles[type] || styles.info}`;
      el.textContent = msg;
      c.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.2s ease';
        setTimeout(() => el.remove(), 220);
      }, 2800);
    }

    function fireConfetti() {
      if (typeof confetti === 'function') {
        confetti({ particleCount: 90, spread: 70, origin: { y: 0.65 } });
      }
    }

    function copyText(text, label) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => showToast(`${label} copied!`, 'info')).catch(() => fallbackCopy(text, label));
      } else {
        fallbackCopy(text, label);
      }
    }
    function fallbackCopy(text, label) {
      const ta = document.createElement('textarea');
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); showToast(`${label} copied!`, 'info'); } catch (e) {}
      ta.remove();
    }

    function updateHeaderStats() {
      document.getElementById('headerCoins').textContent = store.xp;
      document.getElementById('homeCoins').textContent = store.xp;
      document.getElementById('headerPlayerName').textContent = store.playerName;
      document.getElementById('homeSquadCount').textContent = store.rooms.freefire.squads.length + store.rooms.bgmi.squads.length;
      document.getElementById('homeMatchCount').textContent = store.matchesPlayed;
    }

    // Navigation
    let currentView = 'home';
    function goTo(view) {
      currentView = view;
      document.querySelectorAll('.nav-pill').forEach(b => b.classList.toggle('active', b.dataset.go === view));
      ['home', 'freefire', 'bgmi', 'chess', 'ludo', 'carrace', 'puzzle', 'leaderboard'].forEach(id => {
        const el = document.getElementById('view-' + id);
        if (el) el.classList.toggle('hidden', id !== view);
      });
      if (view === 'freefire') renderBRView('freefire');
      if (view === 'bgmi') renderBRView('bgmi');
      if (view === 'leaderboard') renderLeaderboard();
      if (view === 'carrace') resizeRaceCanvas();
      if (window.lucide) lucide.createIcons();
    }

    document.addEventListener('click', (e) => {
      const goBtn = e.target.closest('[data-go]');
      if (goBtn) { goTo(goBtn.dataset.go); return; }
      const closeBtn = e.target.closest('[data-close-modal]');
      if (closeBtn) {
        const m = document.getElementById(closeBtn.dataset.closeModal);
        if (m) { m.classList.add('hidden'); m.classList.remove('flex'); }
      }
      if (e.target.id === 'profileModal') {
        e.target.classList.add('hidden');
        e.target.classList.remove('flex');
      }
    });

    document.getElementById('btnOpenProfile').addEventListener('click', () => {
      document.getElementById('profileNameInput').value = store.playerName;
      document.getElementById('profileXpDisplay').textContent = store.xp + ' XP';
      const m = document.getElementById('profileModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    });

    document.getElementById('profileForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const val = document.getElementById('profileNameInput').value.trim();
      if (val) {
        store.playerName = val;
        saveStore();
        updateHeaderStats();
        showToast('Profile saved!', 'success');
      }
      const m = document.getElementById('profileModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    });

    document.getElementById('btnResetAllData').addEventListener('click', () => {
      store = defaultStore();
      saveStore();
      updateHeaderStats();
      goTo('home');
      showToast('All Arena data reset to defaults.', 'info');
    });

    // =========================================================================
    // 1 & 2. FREE FIRE & BGMI TOURNAMENT ROOM MANAGER
    // =========================================================================
    function brPoints(sq) {
      return (BR_RANK_POINTS[sq.rank] || 0) + Number(sq.kills || 0);
    }

    function renderBRView(gameKey) {
      const room = store.rooms[gameKey];
      const isFF = gameKey === 'freefire';
      const accent = isFF ? 'orange' : 'amber';
      const titleIcon = isFF ? 'flame' : 'crosshair';
      const winLabel = isFF ? 'BOOYAH!' : 'WWCD!';
      const sorted = [...room.squads].sort((a, b) => brPoints(b) - brPoints(a) || b.kills - a.kills);
      const container = document.getElementById('view-' + gameKey);

      container.innerHTML = `
        <div class="rounded-2xl bg-gradient-to-r ${isFF ? 'from-orange-950 via-slate-900 to-rose-950' : 'from-amber-950 via-slate-900 to-slate-900'} border border-${accent}-500/30 p-5 sm:p-6 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
          <div class="space-y-1.5">
            <div class="flex flex-wrap items-center gap-2">
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-${accent}-500/20 text-${accent}-300 border border-${accent}-400/30">${escapeHtml(room.mode)}</span>
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-white/10 text-slate-200">${escapeHtml(room.map)}</span>
              <span class="text-xs text-slate-400">${escapeHtml(room.time)}</span>
            </div>
            <h2 class="text-2xl font-black text-white flex items-center gap-2">
              <i data-lucide="${titleIcon}" class="w-6 h-6 text-${accent}-400"></i> ${escapeHtml(room.title)}
            </h2>
            <p class="text-xs text-slate-300">Scoring: Rank #1 = 15 pts, #2 = 12, #3 = 10, #4 = 8, #5 = 6, #6 = 4, #7 = 2, #8 = 1 • <strong>1 pt per Finish/Kill</strong></p>
          </div>
          <div class="bg-slate-950/75 border border-white/10 rounded-xl p-3.5 flex flex-col sm:flex-row items-start sm:items-center gap-3 shrink-0">
            <div>
              <p class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Custom Room</p>
              <p class="text-sm font-mono font-bold text-white">ID: ${escapeHtml(room.roomId)}</p>
              <p class="text-xs font-mono text-${accent}-300">Pass: ${escapeHtml(room.roomPass)}</p>
            </div>
            <button type="button" data-copy-room="${gameKey}" class="px-3 py-2 rounded-lg text-xs font-bold bg-${accent}-500 hover:bg-${accent}-400 text-slate-950 transition">Copy Details</button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Register Squad -->
          <div class="bg-arena-card border border-arena-border rounded-2xl p-5 space-y-4">
            <h3 class="text-base font-bold text-white">Register Your Squad</h3>
            <form data-br-form="${gameKey}" class="space-y-3">
              <div>
                <label class="block text-xs font-semibold text-slate-400 mb-1">Squad / Team Name</label>
                <input name="squadName" type="text" required maxlength="28" placeholder="e.g. Alpha Squad" class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-700 text-white text-sm focus:outline-none focus:ring-2 focus:ring-${accent}-500" />
              </div>
              <div class="grid grid-cols-2 gap-2.5">
                <div>
                  <label class="block text-xs font-semibold text-slate-400 mb-1">Kills</label>
                  <input name="kills" type="number" min="0" max="60" value="0" class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-700 text-white text-sm focus:outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-400 mb-1">Rank (#1-12)</label>
                  <input name="rank" type="number" min="1" max="12" value="6" class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-700 text-white text-sm focus:outline-none" />
                </div>
              </div>
              <button type="submit" class="w-full py-2.5 rounded-xl text-xs font-bold bg-${accent}-600 hover:bg-${accent}-500 text-white transition">Add Squad to Room</button>
            </form>
            <button type="button" data-sim-br="${gameKey}" class="w-full py-2 rounded-xl text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition inline-flex items-center justify-center gap-1.5">
              <i data-lucide="zap" class="w-3.5 h-3.5 text-amber-400"></i> Simulate Match Results
            </button>
          </div>

          <!-- Points Table -->
          <div class="lg:col-span-2 bg-arena-card border border-arena-border rounded-2xl overflow-hidden">
            <div class="px-5 py-3.5 border-b border-arena-border flex items-center justify-between">
              <h3 class="text-base font-bold text-white">Live Points Table</h3>
              <span class="text-xs font-semibold text-${accent}-300">${sorted.length} Squads</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-slate-900/90 border-b border-arena-border text-[11px] font-bold uppercase tracking-wider text-slate-400">
                  <tr>
                    <th class="px-4 py-3">#</th>
                    <th class="px-4 py-3">Squad</th>
                    <th class="px-4 py-3 text-center">Kills</th>
                    <th class="px-4 py-3 text-center">Rank</th>
                    <th class="px-4 py-3 text-center">Total Pts</th>
                    <th class="px-4 py-3 text-right">Action</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-arena-border/60">
                  ${sorted.map((sq, i) => `
                    <tr class="hover:bg-slate-800/40 transition">
                      <td class="px-4 py-3 font-bold ${i === 0 ? 'text-amber-400' : 'text-slate-400'}">${i === 0 ? '👑 #1' : '#' + (i + 1)}</td>
                      <td class="px-4 py-3 font-semibold text-white">
                        ${escapeHtml(sq.name)}
                        ${sq.rank === 1 ? `<span class="ml-1.5 px-1.5 py-0.5 rounded text-[10px] font-bold bg-${accent}-500/20 text-${accent}-300">${winLabel}</span>` : ''}
                      </td>
                      <td class="px-4 py-3 text-center font-mono text-slate-300">${sq.kills}</td>
                      <td class="px-4 py-3 text-center font-mono text-slate-300">#${sq.rank}</td>
                      <td class="px-4 py-3 text-center font-mono font-bold text-emerald-400">${brPoints(sq)}</td>
                      <td class="px-4 py-3 text-right">
                        <button type="button" data-br-kill="${gameKey}:${sq.id}" class="px-2 py-1 rounded bg-slate-800 hover:bg-slate-700 text-xs font-bold text-emerald-300 mr-1">+1 Kill</button>
                        <button type="button" data-br-del="${gameKey}:${sq.id}" class="px-2 py-1 rounded bg-slate-800 hover:bg-rose-600/30 text-xs font-bold text-rose-400">×</button>
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        </div>
      `;

      // Bind dynamic BR events
      container.querySelector(`[data-copy-room="${gameKey}"]`).addEventListener('click', () => {
        copyText(`Room ID: ${room.roomId} | Password: ${room.roomPass}`, `${room.title} Room`);
      });

      container.querySelector(`[data-br-form="${gameKey}"]`).addEventListener('submit', (e) => {
        e.preventDefault();
        const fd = new FormData(e.target);
        const name = String(fd.get('squadName') || '').trim();
        if (!name) return;
        const kills = Math.max(0, Number(fd.get('kills')) || 0);
        const rank = Math.min(12, Math.max(1, Number(fd.get('rank')) || 6));
        room.squads.push({ id: gameKey + Date.now(), name, kills, rank, matches: 1 });
        saveStore();
        updateHeaderStats();
        addXP(20, `Registered ${name} in ${room.title}`);
        renderBRView(gameKey);
      });

      container.querySelector(`[data-sim-br="${gameKey}"]`).addEventListener('click', () => {
        const ranks = room.squads.map((_, i) => i + 1).sort(() => Math.random() - 0.5);
        room.squads.forEach((sq, i) => {
          sq.rank = ranks[i];
          sq.kills = Math.floor(Math.random() * 14) + (ranks[i] === 1 ? 4 : 0);
          sq.matches += 1;
        });
        saveStore();
        renderBRView(gameKey);
        const winner = [...room.squads].sort((a,b) => brPoints(b) - brPoints(a))[0];
        showToast(`${winLabel} ${winner.name} leads with ${brPoints(winner)} pts!`, 'success');
        if (window.lucide) lucide.createIcons();
      });

      container.querySelectorAll(`[data-br-kill^="${gameKey}:"]`).forEach(btn => {
        btn.addEventListener('click', () => {
          const id = btn.dataset.brKill.split(':')[1];
          const sq = room.squads.find(x => x.id === id);
          if (sq) { sq.kills += 1; saveStore(); renderBRView(gameKey); }
        });
      });

      container.querySelectorAll(`[data-br-del^="${gameKey}:"]`).forEach(btn => {
        btn.addEventListener('click', () => {
          if (room.squads.length <= 2) { showToast('Need at least 2 squads.', 'error'); return; }
          const id = btn.dataset.brDel.split(':')[1];
          room.squads = room.squads.filter(x => x.id !== id);
          saveStore();
          updateHeaderStats();
          renderBRView(gameKey);
        });
      });

      if (window.lucide) lucide.createIcons();
    }

    // =========================================================================
    // 3. PLAYABLE CHESS (8x8 Legal Moves + AI Bot / PvP)
    // =========================================================================
    const PIECE_GLYPHS = {
      K: '♔', Q: '♕', R: '♖', B: '♗', N: '♘', P: '♙',
      k: '♚', q: '♛', r: '♜', b: '♝', n: '♞', p: '♟'
    };
    const PIECE_VALUES = { p: 1, n: 3, b: 3, r: 5, q: 9, k: 100 };

    let chessState = null;

    function initChess() {
      chessState = {
        board: [
          ['r','n','b','q','k','b','n','r'],
          ['p','p','p','p','p','p','p','p'],
          [null,null,null,null,null,null,null,null],
          [null,null,null,null,null,null,null,null],
          [null,null,null,null,null,null,null,null],
          [null,null,null,null,null,null,null,null],
          ['P','P','P','P','P','P','P','P'],
          ['R','N','B','Q','K','B','N','R']
        ],
        turn: 'w',
        selected: null,
        hints: [],
        capWhite: [],
        capBlack: [],
        history: [],
        moves: [],
        gameOver: false
      };
      renderChess();
    }

    function isWhite(p) { return p && p === p.toUpperCase(); }
    function pieceColor(p) { return p ? (isWhite(p) ? 'w' : 'b') : null; }

    function getLegalMoves(board, r, c) {
      const p = board[r][c];
      if (!p) return [];
      const col = pieceColor(p);
      const t = p.toLowerCase();
      const out = [];
      const add = (nr, nc) => {
        if (nr < 0 || nr > 7 || nc < 0 || nc > 7) return false;
        const target = board[nr][nc];
        if (!target) { out.push({ r: nr, c: nc }); return true; }
        if (pieceColor(target) !== col) out.push({ r: nr, c: nc });
        return false;
      };
      const slide = (dr, dc) => {
        let nr = r + dr, nc = c + dc;
        while (add(nr, nc)) { nr += dr; nc += dc; }
      };

      if (t === 'p') {
        const dir = col === 'w' ? -1 : 1;
        const start = col === 'w' ? 6 : 1;
        if (r + dir >= 0 && r + dir <= 7 && !board[r + dir][c]) {
          out.push({ r: r + dir, c });
          if (r === start && !board[r + dir * 2][c]) out.push({ r: r + dir * 2, c });
        }
        for (const dc of [-1, 1]) {
          const nr = r + dir, nc = c + dc;
          if (nr >= 0 && nr <= 7 && nc >= 0 && nc <= 7 && board[nr][nc] && pieceColor(board[nr][nc]) !== col) {
            out.push({ r: nr, c: nc });
          }
        }
      } else if (t === 'r') {
        slide(1,0); slide(-1,0); slide(0,1); slide(0,-1);
      } else if (t === 'b') {
        slide(1,1); slide(1,-1); slide(-1,1); slide(-1,-1);
      } else if (t === 'q') {
        slide(1,0); slide(-1,0); slide(0,1); slide(0,-1);
        slide(1,1); slide(1,-1); slide(-1,1); slide(-1,-1);
      } else if (t === 'n') {
        [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]].forEach(([dr,dc]) => add(r+dr, c+dc));
      } else if (t === 'k') {
        for (let dr = -1; dr <= 1; dr++) for (let dc = -1; dc <= 1; dc++) if (dr || dc) add(r+dr, c+dc);
      }
      return out;
    }

    function executeChessMove(fr, fc, tr, tc) {
      chessState.history.push(JSON.stringify({
        board: chessState.board, turn: chessState.turn,
        capWhite: chessState.capWhite, capBlack: chessState.capBlack,
        moves: chessState.moves, gameOver: chessState.gameOver
      }));

      const piece = chessState.board[fr][fc];
      const captured = chessState.board[tr][tc];
      chessState.board[tr][tc] = piece;
      chessState.board[fr][fc] = null;

      // Pawn promotion
      if (piece === 'P' && tr === 0) chessState.board[tr][tc] = 'Q';
      if (piece === 'p' && tr === 7) chessState.board[tr][tc] = 'q';

      if (captured) {
        if (chessState.turn === 'w') chessState.capWhite.push(PIECE_GLYPHS[captured]);
        else chessState.capBlack.push(PIECE_GLYPHS[captured]);
      }

      const files = 'abcdefgh';
      chessState.moves.unshift(`${chessState.turn === 'w' ? 'W' : 'B'}: ${files[fc]}${8-fr}→${files[tc]}${8-tr}${captured ? ' x' : ''}`);
      chessState.selected = null;
      chessState.hints = [];

      if (captured && captured.toLowerCase() === 'k') {
        chessState.gameOver = true;
        const winner = chessState.turn === 'w' ? 'White' : 'Black';
        document.getElementById('chessStatusText').textContent = `${winner} captured the King!`;
        if (chessState.turn === 'w') { addXP(100, 'Won Arena Chess!', true); fireConfetti(); }
        else showToast('Black wins the Chess match!', 'info');
      } else {
        chessState.turn = chessState.turn === 'w' ? 'b' : 'w';
      }
      renderChess();

      const mode = document.getElementById('chessModeSelect').value;
      if (!chessState.gameOver && mode === 'ai' && chessState.turn === 'b') {
        setTimeout(aiChessMove, 380);
      }
    }

    function aiChessMove() {
      if (chessState.gameOver || chessState.turn !== 'b') return;
      const all = [];
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const p = chessState.board[r][c];
          if (pieceColor(p) === 'b') {
            for (const m of getLegalMoves(chessState.board, r, c)) {
              const target = chessState.board[m.r][m.c];
              const score = target ? (PIECE_VALUES[target.toLowerCase()] * 10 + Math.random()) : Math.random();
              all.push({ fr: r, fc: c, tr: m.r, tc: m.c, score });
            }
          }
        }
      }
      if (!all.length) return;
      all.sort((a, b) => b.score - a.score);
      const best = all[0];
      executeChessMove(best.fr, best.fc, best.tr, best.tc);
    }

    function renderChess() {
      const boardEl = document.getElementById('chessBoard');
      if (!boardEl || !chessState) return;
      let html = '';
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const p = chessState.board[r][c];
          const isLight = (r + c) % 2 === 0;
          const isSel = chessState.selected && chessState.selected.r === r && chessState.selected.c === c;
          const isHint = chessState.hints.some(h => h.r === r && h.c === c);
          const cls = `chess-sq ${isLight ? 'light' : 'dark'} ${isSel ? 'selected' : ''} ${isHint ? (p ? 'capture-hint' : 'hint') : ''}`;
          const pHtml = p ? `<span class="${isWhite(p) ? 'chess-piece-white' : 'chess-piece-black'}">${PIECE_GLYPHS[p]}</span>` : '';
          html += `<div class="${cls}" data-chess-r="${r}" data-chess-c="${c}">${pHtml}</div>`;
        }
      }
      boardEl.innerHTML = html;

      document.getElementById('chessTurnBadge').textContent = chessState.gameOver
        ? 'Game Over'
        : (chessState.turn === 'w' ? "White's Turn" : "Black's Turn");
      document.getElementById('chessCapWhite').textContent = chessState.capWhite.join(' ') || '—';
      document.getElementById('chessCapBlack').textContent = chessState.capBlack.join(' ') || '—';
      document.getElementById('chessMoveLog').innerHTML = chessState.moves.length
        ? chessState.moves.map(m => `<div>${escapeHtml(m)}</div>`).join('')
        : 'No moves yet.';
    }

    document.getElementById('chessBoard').addEventListener('click', (e) => {
      if (chessState.gameOver) return;
      const sq = e.target.closest('[data-chess-r]');
      if (!sq) return;
      const r = Number(sq.dataset.chessR);
      const c = Number(sq.dataset.chessC);
      const p = chessState.board[r][c];

      if (chessState.selected && chessState.hints.some(h => h.r === r && h.c === c)) {
        executeChessMove(chessState.selected.r, chessState.selected.c, r, c);
        return;
      }
      if (p && pieceColor(p) === chessState.turn) {
        chessState.selected = { r, c };
        chessState.hints = getLegalMoves(chessState.board, r, c);
      } else {
        chessState.selected = null;
        chessState.hints = [];
      }
      renderChess();
    });

    document.getElementById('btnChessReset').addEventListener('click', () => {
      initChess();
      document.getElementById('chessStatusText').textContent = 'Game in progress';
    });

    document.getElementById('btnChessUndo').addEventListener('click', () => {
      if (!chessState.history.length) return;
      const prev = JSON.parse(chessState.history.pop());
      chessState.board = prev.board;
      chessState.turn = prev.turn;
      chessState.capWhite = prev.capWhite;
      chessState.capBlack = prev.capBlack;
      chessState.moves = prev.moves;
      chessState.gameOver = prev.gameOver;
      chessState.selected = null;
      chessState.hints = [];
      renderChess();
    });

    // =========================================================================
    // 4. PLAYABLE LUDO (4-Color Classic Track)
    // =========================================================================
    const LUDO_COLORS = [
      { key: 'red', name: 'Red', hex: '#e11d48', start: 0 },
      { key: 'green', name: 'Green', hex: '#10b981', start: 13 },
      { key: 'yellow', name: 'Yellow', hex: '#f59e0b', start: 26 },
      { key: 'blue', name: 'Blue', hex: '#3b82f6', start: 39 }
    ];
    // Standard 52-cell outer loop [row, col] on 15x15 grid
    const LUDO_PATH = [
      [6,1],[6,2],[6,3],[6,4],[6,5], [5,6],[4,6],[3,6],[2,6],[1,6],[0,6], [0,7],[0,8],
      [1,8],[2,8],[3,8],[4,8],[5,8], [6,9],[6,10],[6,11],[6,12],[6,13],[6,14], [7,14],[8,14],
      [8,13],[8,12],[8,11],[8,10],[8,9], [9,8],[10,8],[11,8],[12,8],[13,8],[14,8], [14,7],[14,6],
      [13,6],[12,6],[11,6],[10,6],[9,6], [8,5],[8,4],[8,3],[8,2],[8,1],[8,0], [7,0],[6,0]
    ];
    const LUDO_SAFE = [0, 8, 13, 21, 26, 34, 39, 47];
    const LUDO_YARDS = {
      red: [[1,1],[1,4],[4,1],[4,4]],
      green: [[1,10],[1,13],[4,10],[4,13]],
      yellow: [[10,10],[10,13],[13,10],[13,13]],
      blue: [[10,1],[10,4],[13,1],[13,4]]
    };
    const LUDO_HOME_LANES = {
      red: [[7,1],[7,2],[7,3],[7,4],[7,5]],
      green: [[1,7],[2,7],[3,7],[4,7],[5,7]],
      yellow: [[7,13],[7,12],[7,11],[7,10],[7,9]],
      blue: [[13,7],[12,7],[11,7],[10,7],[9,7]]
    };

    let ludoState = null;

    function initLudo() {
      const count = Number(document.getElementById('ludoPlayerCount').value) || 4;
      const activePlayers = count === 2 ? [0, 1] : [0, 1, 2, 3];
      ludoState = {
        activePlayers,
        turnIdx: 0,
        dice: null,
        rolled: false,
        winner: null,
        tokens: LUDO_COLORS.map((c, pi) =>
          [0,1,2,3].map(ti => ({ p: pi, id: ti, pos: -1 })) // -1 = yard, 0..50 = track steps, 51..55 = home lane, 56 = finished
        )
      };
      renderLudo();
    }

    function ludoTokenCoord(tok) {
      const col = LUDO_COLORS[tok.p];
      if (tok.pos === -1) return LUDO_YARDS[col.key][tok.id];
      if (tok.pos >= 0 && tok.pos <= 50) return LUDO_PATH[(col.start + tok.pos) % 52];
      if (tok.pos >= 51 && tok.pos <= 55) return LUDO_HOME_LANES[col.key][tok.pos - 51];
      return [7, 7];
    }

    function ludoCanMove(tok, roll) {
      if (tok.pos === 56) return false;
      if (tok.pos === -1) return roll === 6;
      return tok.pos + roll <= 56;
    }

    function nextLudoTurn(keepTurn = false) {
      if (!keepTurn) {
        ludoState.turnIdx = (ludoState.turnIdx + 1) % ludoState.activePlayers.length;
      }
      ludoState.rolled = false;
      ludoState.dice = null;
      renderLudo();
    }

    function rollLudoDice() {
      if (ludoState.winner !== null || ludoState.rolled) return;
      const val = Math.floor(Math.random() * 6) + 1;
      ludoState.dice = val;
      ludoState.rolled = true;
      const curP = ludoState.activePlayers[ludoState.turnIdx];
      const movable = ludoState.tokens[curP].filter(t => ludoCanMove(t, val));
      document.getElementById('ludoDiceBox').textContent = val;

      if (!movable.length) {
        document.getElementById('ludoHintText').textContent = `Rolled ${val} — no valid moves. Next player!`;
        renderLudo();
        setTimeout(() => nextLudoTurn(false), 900);
      } else {
        document.getElementById('ludoHintText').textContent = `Rolled ${val}! Tap a glowing ${LUDO_COLORS[curP].name} token.`;
        renderLudo();
      }
    }

    function moveLudoToken(pi, ti) {
      if (ludoState.winner !== null || !ludoState.rolled) return;
      const curP = ludoState.activePlayers[ludoState.turnIdx];
      if (pi !== curP) return;
      const tok = ludoState.tokens[pi][ti];
      const roll = ludoState.dice;
      if (!ludoCanMove(tok, roll)) return;

      let extraTurn = (roll === 6);
      if (tok.pos === -1) tok.pos = 0;
      else tok.pos += roll;

      if (tok.pos === 56) {
        extraTurn = true;
        showToast(`${LUDO_COLORS[pi].name} got a token HOME!`, 'success');
      } else if (tok.pos >= 0 && tok.pos <= 50) {
        const gIdx = (LUDO_COLORS[pi].start + tok.pos) % 52;
        if (!LUDO_SAFE.includes(gIdx)) {
          for (const op of ludoState.activePlayers) {
            if (op === pi) continue;
            for (const ot of ludoState.tokens[op]) {
              if (ot.pos >= 0 && ot.pos <= 50 && ((LUDO_COLORS[op].start + ot.pos) % 52) === gIdx) {
                ot.pos = -1;
                extraTurn = true;
                showToast(`CUT! ${LUDO_COLORS[pi].name} sent ${LUDO_COLORS[op].name} back to home!`, 'info');
              }
            }
          }
        }
      }

      if (ludoState.tokens[pi].every(t => t.pos === 56)) {
        ludoState.winner = pi;
        addXP(120, `${LUDO_COLORS[pi].name} won Ludo Match!`, true);
        fireConfetti();
        document.getElementById('ludoHintText').textContent = `🏆 ${LUDO_COLORS[pi].name} WINS!`;
        renderLudo();
        return;
      }

      nextLudoTurn(extraTurn);
    }

    function renderLudo() {
      const board = document.getElementById('ludoBoard');
      if (!board || !ludoState) return;
      const curP = ludoState.activePlayers[ludoState.turnIdx];
      const curCol = LUDO_COLORS[curP];

      // Build map of token placements per cell
      const cellTokens = {};
      for (const p of ludoState.activePlayers) {
        for (const t of ludoState.tokens[p]) {
          const [r, c] = ludoTokenCoord(t);
          const k = r + ',' + c;
          if (!cellTokens[k]) cellTokens[k] = [];
          cellTokens[k].push(t);
        }
      }

      let html = '';
      for (let r = 0; r < 15; r++) {
        for (let c = 0; c < 15; c++) {
          let bg = '#f8fafc';
          if (r < 6 && c < 6) bg = '#fecdd3';
          else if (r < 6 && c > 8) bg = '#a7f3d0';
          else if (r > 8 && c > 8) bg = '#fde68a';
          else if (r > 8 && c < 6) bg = '#bfdbfe';
          else if (r >= 6 && r <= 8 && c >= 6 && c <= 8) bg = '#1e293b';
          else if (r === 7 && c >= 1 && c <= 5) bg = '#f43f5e';
          else if (c === 7 && r >= 1 && r <= 5) bg = '#10b981';
          else if (r === 7 && c >= 9 && c <= 13) bg = '#f59e0b';
          else if (c === 7 && r >= 9 && r <= 13) bg = '#3b82f6';

          // Check safe star
          let star = '';
          const pathIdx = LUDO_PATH.findIndex(([pr, pc]) => pr === r && pc === c);
          if (LUDO_SAFE.includes(pathIdx)) star = '<span class="text-slate-400 text-[10px]">★</span>';
          if (r === 7 && c === 7) star = '<span class="text-amber-300 text-xs">🏆</span>';

          const k = r + ',' + c;
          const toks = cellTokens[k] || [];
          let inner = star;
          if (toks.length) {
            const top = toks[toks.length - 1];
            const canM = ludoState.rolled && top.p === curP && ludoCanMove(top, ludoState.dice);
            inner = `<div class="ludo-token ${canM ? 'movable' : ''}" data-ludo-p="${top.p}" data-ludo-t="${top.id}" style="background:${LUDO_COLORS[top.p].hex};" title="${LUDO_COLORS[top.p].name}"></div>`;
          }
          html += `<div class="ludo-cell" style="background:${bg};">${inner}</div>`;
        }
      }
      board.innerHTML = html;

      const banner = document.getElementById('ludoTurnBanner');
      banner.textContent = ludoState.winner !== null ? `${LUDO_COLORS[ludoState.winner].name} Won!` : `${curCol.name}'s Turn`;
      banner.style.background = curCol.hex + '33';
      banner.style.color = curCol.hex;
      banner.style.borderColor = curCol.hex + '66';

      document.getElementById('ludoScores').innerHTML = ludoState.activePlayers.map(p => {
        const done = ludoState.tokens[p].filter(t => t.pos === 56).length;
        const c = LUDO_COLORS[p];
        return `<div class="flex items-center justify-between p-2 rounded-lg bg-slate-900 border border-slate-800">
          <span class="font-bold flex items-center gap-2"><span class="w-3 h-3 rounded-full" style="background:${c.hex}"></span>${c.name}</span>
          <span class="font-mono text-slate-300">${done} / 4 Home</span>
        </div>`;
      }).join('');
    }

    document.getElementById('ludoBoard').addEventListener('click', (e) => {
      const tokEl = e.target.closest('[data-ludo-p]');
      if (!tokEl) return;
      moveLudoToken(Number(tokEl.dataset.ludoP), Number(tokEl.dataset.ludoT));
    });
    document.getElementById('btnLudoRoll').addEventListener('click', rollLudoDice);
    document.getElementById('btnLudoReset').addEventListener('click', initLudo);
    document.getElementById('ludoPlayerCount').addEventListener('change', initLudo);

    // =========================================================================
    // 5. PLAYABLE CAR RACE (Canvas + Touch + Web Audio SFX)
    // =========================================================================
    const raceCanvas = document.getElementById('raceCanvas');
    const rCtx = raceCanvas.getContext('2d');
    let raceAnim = null;
    let raceRunning = false;
    let raceMuted = false;
    let audioCtx = null;
    let raceState = { x: 180, laneDir: 0, speed: 5.5, score: 0, coins: 0, roadOffset: 0, enemies: [], pickups: [], spawnTimer: 0 };

    function playTone(freq, dur, type = 'sine') {
      if (raceMuted) return;
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const o = audioCtx.createOscillator();
        const g = audioCtx.createGain();
        o.type = type;
        o.frequency.value = freq;
        g.gain.setValueAtTime(0.08, audioCtx.currentTime);
        g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
        o.connect(g);
        g.connect(audioCtx.destination);
        o.start();
        o.stop(audioCtx.currentTime + dur);
      } catch (e) {}
    }

    function resizeRaceCanvas() {
      drawRaceFrame();
    }

    function startRace() {
      if (raceAnim) cancelAnimationFrame(raceAnim);
      raceRunning = true;
      raceState = { x: 180, laneDir: 0, speed: 5.2, score: 0, coins: 0, roadOffset: 0, enemies: [], pickups: [], spawnTimer: 0 };
      document.getElementById('raceOverlay').classList.add('hidden');
      document.getElementById('raceBest').textContent = store.raceBest;
      playTone(520, 0.12, 'triangle');
      raceLoop();
    }

    function endRace() {
      raceRunning = false;
      if (raceAnim) cancelAnimationFrame(raceAnim);
      playTone(130, 0.35, 'sawtooth');
      const finalScore = Math.floor(raceState.score);
      let bonus = raceState.coins * 5;
      if (finalScore > store.raceBest) {
        store.raceBest = finalScore;
        bonus += 50;
        fireConfetti();
      }
      if (bonus > 0) addXP(bonus, `Car Race finish (${finalScore} pts)`, bonus >= 50);
      document.getElementById('raceBest').textContent = store.raceBest;
      document.getElementById('raceOverlayTitle').textContent = 'Crash! Race Over';
      document.getElementById('raceOverlaySub').textContent = `Score: ${finalScore} • Coins: ${raceState.coins} • Earned +${bonus} XP`;
      document.getElementById('btnRaceOverlayStart').textContent = 'Race Again';
      document.getElementById('raceOverlay').classList.remove('hidden');
    }

    function raceLoop() {
      if (!raceRunning) return;
      raceState.score += 0.35;
      raceState.speed = 5.2 + Math.min(6, raceState.score / 400);
      raceState.roadOffset = (raceState.roadOffset + raceState.speed) % 44;
      raceState.x = Math.max(46, Math.min(314, raceState.x + raceState.laneDir * 5.8));

      raceState.spawnTimer++;
      if (raceState.spawnTimer % 46 === 0) {
        const lanes = [78, 180, 282];
        const laneX = lanes[Math.floor(Math.random() * lanes.length)];
        const colors = ['#38bdf8', '#a855f7', '#fbbf24', '#94a3b8'];
        raceState.enemies.push({ x: laneX, y: -70, w: 42, h: 68, color: colors[Math.floor(Math.random() * colors.length)] });
      }
      if (raceState.spawnTimer % 68 === 0) {
        const lanes = [78, 180, 282];
        raceState.pickups.push({ x: lanes[Math.floor(Math.random() * lanes.length)], y: -30, r: 12 });
      }

      // Move enemies & collision
      for (const e of raceState.enemies) {
        e.y += raceState.speed;
        if (Math.abs(e.x - raceState.x) < 34 && Math.abs(e.y - 430) < 56) {
          endRace();
          return;
        }
      }
      raceState.enemies = raceState.enemies.filter(e => e.y < 590);

      // Move coins & collect
      for (const p of raceState.pickups) {
        p.y += raceState.speed * 0.9;
        if (Math.abs(p.x - raceState.x) < 32 && Math.abs(p.y - 430) < 42) {
          p.collected = true;
          raceState.coins += 1;
          raceState.score += 25;
          playTone(880, 0.08, 'sine');
        }
      }
      raceState.pickups = raceState.pickups.filter(p => !p.collected && p.y < 560);

      document.getElementById('raceScore').textContent = Math.floor(raceState.score);
      document.getElementById('raceCoins').textContent = raceState.coins;
      drawRaceFrame();
      raceAnim = requestAnimationFrame(raceLoop);
    }

    function drawRaceFrame() {
      // Asphalt
      rCtx.fillStyle = '#1e293b';
      rCtx.fillRect(0, 0, 360, 520);
      // Shoulders
      rCtx.fillStyle = '#0f172a';
      rCtx.fillRect(0, 0, 24, 520);
      rCtx.fillRect(336, 0, 24, 520);
      rCtx.fillStyle = '#f43f5e';
      rCtx.fillRect(22, 0, 4, 520);
      rCtx.fillRect(334, 0, 4, 520);

      // Lane dashes
      rCtx.fillStyle = '#e2e8f0';
      for (let y = raceState.roadOffset - 44; y < 520; y += 44) {
        rCtx.fillRect(128, y, 4, 24);
        rCtx.fillRect(228, y, 4, 24);
      }

      // Coins
      for (const p of raceState.pickups) {
        rCtx.beginPath();
        rCtx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        rCtx.fillStyle = '#fbbf24';
        rCtx.fill();
        rCtx.strokeStyle = '#fff';
        rCtx.lineWidth = 2;
        rCtx.stroke();
      }

      // Enemy cars
      for (const e of raceState.enemies) {
        rCtx.fillStyle = e.color;
        rCtx.beginPath();
        rCtx.roundRect(e.x - e.w/2, e.y - e.h/2, e.w, e.h, 8);
        rCtx.fill();
        rCtx.fillStyle = '#0f172a';
        rCtx.fillRect(e.x - 14, e.y - 16, 28, 16);
      }

      // Player car
      const px = raceState.x, py = 430;
      rCtx.fillStyle = '#f43f5e';
      rCtx.beginPath();
      rCtx.roundRect(px - 21, py - 34, 42, 68, 9);
      rCtx.fill();
      rCtx.fillStyle = '#fff';
      rCtx.fillRect(px - 3, py - 34, 6, 68);
      rCtx.fillStyle = '#0ea5e9';
      rCtx.fillRect(px - 15, py - 14, 30, 16);
    }

    document.getElementById('btnRaceStart').addEventListener('click', startRace);
    document.getElementById('btnRaceOverlayStart').addEventListener('click', startRace);
    document.getElementById('btnRaceMute').addEventListener('click', () => {
      raceMuted = !raceMuted;
      document.getElementById('btnRaceMute').querySelector('span').textContent = raceMuted ? 'Muted' : 'Sound On';
    });

    const leftBtn = document.getElementById('btnRaceLeft');
    const rightBtn = document.getElementById('btnRaceRight');
    ['mousedown', 'touchstart'].forEach(ev => {
      leftBtn.addEventListener(ev, (e) => { e.preventDefault(); raceState.laneDir = -1; });
      rightBtn.addEventListener(ev, (e) => { e.preventDefault(); raceState.laneDir = 1; });
    });
    ['mouseup', 'mouseleave', 'touchend', 'touchcancel'].forEach(ev => {
      leftBtn.addEventListener(ev, () => { if (raceState.laneDir === -1) raceState.laneDir = 0; });
      rightBtn.addEventListener(ev, () => { if (raceState.laneDir === 1) raceState.laneDir = 0; });
    });

    document.addEventListener('keydown', (e) => {
      if (currentView === 'carrace' && raceRunning) {
        if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') raceState.laneDir = -1;
        if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') raceState.laneDir = 1;
      }
      if (currentView === 'puzzle' && ['ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.key)) {
        e.preventDefault();
        handlePuzzleKey(e.key);
      }
    });
    document.addEventListener('keyup', (e) => {
      if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A' || e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
        raceState.laneDir = 0;
      }
    });

    // =========================================================================
    // 6. PLAYABLE PUZZLE SOLVE (3x3 / 4x4 Sliding Puzzle)
    // =========================================================================
    let puzzleState = { size: 4, tiles: [], moves: 0, seconds: 0, timer: null, solved: false };

    function fmtTime(sec) {
      const m = String(Math.floor(sec / 60)).padStart(2, '0');
      const s = String(sec % 60).padStart(2, '0');
      return `${m}:${s}`;
    }

    function initPuzzle() {
      if (puzzleState.timer) clearInterval(puzzleState.timer);
      const size = Number(document.getElementById('puzzleSizeSelect').value) || 4;
      const total = size * size;
      const tiles = [];
      for (let i = 1; i < total; i++) tiles.push(i);
      tiles.push(0);

      // Guaranteed solvable shuffle using random valid slides
      let empty = total - 1;
      let prev = -1;
      for (let s = 0; s < size * size * 18; s++) {
        const er = Math.floor(empty / size), ec = empty % size;
        const nbrs = [];
        if (er > 0) nbrs.push(empty - size);
        if (er < size - 1) nbrs.push(empty + size);
        if (ec > 0) nbrs.push(empty - 1);
        if (ec < size - 1) nbrs.push(empty + 1);
        const filtered = nbrs.filter(n => n !== prev);
        const pick = filtered[Math.floor(Math.random() * filtered.length)];
        [tiles[empty], tiles[pick]] = [tiles[pick], tiles[empty]];
        prev = empty;
        empty = pick;
      }

      puzzleState = { size, tiles, moves: 0, seconds: 0, timer: null, solved: false };
      puzzleState.timer = setInterval(() => {
        if (!puzzleState.solved && currentView === 'puzzle') {
          puzzleState.seconds++;
          document.getElementById('puzzleTimer').textContent = fmtTime(puzzleState.seconds);
        }
      }, 1000);
      renderPuzzle();
    }

    function movePuzzleTile(idx) {
      if (puzzleState.solved) return;
      const { size, tiles } = puzzleState;
      const empty = tiles.indexOf(0);
      const r1 = Math.floor(idx / size), c1 = idx % size;
      const r2 = Math.floor(empty / size), c2 = empty % size;
      if (Math.abs(r1 - r2) + Math.abs(c1 - c2) !== 1) return;

      [tiles[empty], tiles[idx]] = [tiles[idx], tiles[empty]];
      puzzleState.moves++;

      // Check solved
      let ok = true;
      for (let i = 0; i < tiles.length - 1; i++) {
        if (tiles[i] !== i + 1) { ok = false; break; }
      }
      if (ok) {
        puzzleState.solved = true;
        if (puzzleState.timer) clearInterval(puzzleState.timer);
        const key = size === 3 ? 'puzzleBest3' : 'puzzleBest4';
        if (store[key] === null || puzzleState.seconds < store[key]) {
          store[key] = puzzleState.seconds;
        }
        addXP(80, `Solved ${size}×${size} Puzzle in ${fmtTime(puzzleState.seconds)}!`, true);
        fireConfetti();
        document.getElementById('puzzleStatus').textContent = `🎉 Solved in ${puzzleState.moves} moves and ${fmtTime(puzzleState.seconds)}!`;
      }
      renderPuzzle();
    }

    function handlePuzzleKey(key) {
      const { size, tiles } = puzzleState;
      const empty = tiles.indexOf(0);
      const er = Math.floor(empty / size), ec = empty % size;
      let target = -1;
      if (key === 'ArrowUp' && er < size - 1) target = empty + size;
      if (key === 'ArrowDown' && er > 0) target = empty - size;
      if (key === 'ArrowLeft' && ec < size - 1) target = empty + 1;
      if (key === 'ArrowRight' && ec > 0) target = empty - 1;
      if (target >= 0) movePuzzleTile(target);
    }

    function renderPuzzle() {
      const grid = document.getElementById('puzzleGrid');
      const { size, tiles } = puzzleState;
      grid.style.gridTemplateColumns = `repeat(${size}, 1fr)`;
      grid.innerHTML = tiles.map((val, i) => {
        if (val === 0) return `<div class="rounded-xl bg-slate-950/60"></div>`;
        const isCorrect = val === i + 1;
        return `<div data-pz-idx="${i}" class="puzzle-tile ${isCorrect ? 'bg-gradient-to-br from-emerald-500 to-teal-600 text-white' : 'bg-gradient-to-br from-violet-600 to-indigo-600 text-white'} shadow-lg">${val}</div>`;
      }).join('');
      document.getElementById('puzzleMoves').textContent = puzzleState.moves;
      document.getElementById('puzzleTimer').textContent = fmtTime(puzzleState.seconds);
      document.getElementById('puzzleBest3').textContent = store.puzzleBest3 !== null ? fmtTime(store.puzzleBest3) : '—';
      document.getElementById('puzzleBest4').textContent = store.puzzleBest4 !== null ? fmtTime(store.puzzleBest4) : '—';
    }

    document.getElementById('puzzleGrid').addEventListener('click', (e) => {
      const t = e.target.closest('[data-pz-idx]');
      if (t) movePuzzleTile(Number(t.dataset.pzIdx));
    });
    document.getElementById('btnPuzzleShuffle').addEventListener('click', initPuzzle);
    document.getElementById('puzzleSizeSelect').addEventListener('change', initPuzzle);

    // =========================================================================
    // 7. GLOBAL LEADERBOARD
    // =========================================================================
    function renderLeaderboard() {
      const filter = document.getElementById('lbGameFilter').value;
      const myId = getPlayerDocId();
      const liveRows = cloudPlayers.map(p => ({
        ...p,
        isYou: p.id === myId,
        name: p.id === myId ? (p.name + ' (You)') : p.name
      }));
      const hasMe = liveRows.some(p => p.isYou);
      const base = liveRows.length ? liveRows : store.leaderboard;
      const list = [
        ...base,
        ...(hasMe ? [] : [{ name: store.playerName + ' (You)', game: 'All Games', wins: store.wins, xp: store.xp, isYou: true }])
      ].filter(p => filter === 'all' || p.game === filter || p.isYou)
       .sort((a, b) => b.xp - a.xp);

      document.getElementById('leaderboardBody').innerHTML = list.map((p, i) => `
        <tr class="${p.isYou ? 'bg-indigo-500/15' : 'hover:bg-slate-800/40'} transition">
          <td class="px-4 py-3 font-black ${i === 0 ? 'text-amber-400' : (i === 1 ? 'text-slate-300' : (i === 2 ? 'text-orange-400' : 'text-slate-500'))}">#${i + 1}</td>
          <td class="px-4 py-3 font-bold text-white">${escapeHtml(p.name)}</td>
          <td class="px-4 py-3 text-xs text-slate-300">${escapeHtml(p.game)}</td>
          <td class="px-4 py-3 text-center font-mono text-slate-300">${p.wins}</td>
          <td class="px-4 py-3 text-right font-mono font-bold text-amber-300">${p.xp} XP</td>
        </tr>
      `).join('');
    }
    document.getElementById('lbGameFilter').addEventListener('change', renderLeaderboard);

    // =========================================================================
    // INIT
    // =========================================================================
    updateHeaderStats();
    initFirebaseSync();
    initChess();
    initLudo();
    initPuzzle();
    document.getElementById('raceBest').textContent = store.raceBest;
    if (window.lucide) lucide.createIcons();
  </script>
</body>
</html>
```
