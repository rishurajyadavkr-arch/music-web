<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RISHU_X_MUSIC // CYBER AUDIO TERMINAL</title>
  <script src="https://tailwindcss.com"></script>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --neon-green: #00ff41;
      --neon-cyan: #00f3ff;
      --bg-dark: #05080a;
      --panel-bg: rgba(10, 18, 24, 0.88);
    }
    body {
      background-color: var(--bg-dark);
      color: var(--neon-green);
      font-family: 'Fira Code', monospace;
      background-image: 
        linear-gradient(rgba(0, 255, 65, 0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 255, 65, 0.04) 1px, transparent 1px);
      background-size: 24px 24px;
      overflow-x: hidden;
    }
    .cyber-title {
      font-family: 'Orbitron', sans-serif;
      text-shadow: 0 0 10px rgba(0, 255, 65, 0.7), 0 0 20px rgba(0, 243, 255, 0.4);
    }
    .cyber-border {
      border: 1px solid rgba(0, 255, 65, 0.35);
      box-shadow: 0 0 15px rgba(0, 255, 65, 0.08);
      background: var(--panel-bg);
      backdrop-filter: blur(8px);
    }
    .cyber-btn {
      border: 1px solid var(--neon-green);
      transition: all 0.2s ease;
      cursor: pointer;
    }
    .cyber-btn:hover {
      background: var(--neon-green);
      color: #000;
      box-shadow: 0 0 12px var(--neon-green);
    }
    .cyan-accent {
      color: var(--neon-cyan);
      border-color: var(--neon-cyan);
    }
    .cyan-accent:hover {
      background: var(--neon-cyan);
      color: #000;
      box-shadow: 0 0 12px var(--neon-cyan);
    }
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: #05080a; }
    ::-webkit-scrollbar-thumb { background: #00ff41; }
    input[type="range"] { accent-color: #00ff41; cursor: pointer; }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between pb-32">

  <!-- TOP HEADER -->
  <header class="border-b border-green-500/40 bg-black/90 sticky top-0 z-40 px-4 md:px-6 py-4 flex flex-wrap items-center justify-between gap-4">
    <div class="flex items-center gap-3">
      <div class="w-3 h-3 rounded-full bg-green-400 animate-ping"></div>
      <h1 class="cyber-title text-xl md:text-3xl font-black tracking-wider text-green-400">
        RISHU_X_MUSIC
      </h1>
      <span class="text-[10px] md:text-xs border border-cyan-400 text-cyan-400 px-2 py-0.5 rounded">v2.0.77</span>
    </div>

    <!-- ACTIVE USER SWITCHER -->
    <div class="flex items-center gap-3 text-xs md:text-sm">
      <div class="flex items-center gap-2">
        <span class="text-gray-400 hidden sm:inline">ACTIVE_NODE:</span>
        <select id="currentUserSelect" onchange="switchActiveUser()" class="bg-black border border-green-500 text-green-400 px-2 py-1 focus:outline-none cursor-pointer"></select>
      </div>
      <span id="roleBadge" class="px-2 py-1 font-bold uppercase tracking-wider text-xs"></span>
    </div>
  </header>

  <!-- MAIN WORKSPACE -->
  <main class="max-w-7xl w-full mx-auto px-4 md:px-6 py-6 grid grid-cols-1 lg:grid-cols-3 gap-6">
    
    <!-- LEFT/CENTER: AUDIO STREAM & PLAYLIST -->
    <section class="lg:col-span-2 space-y-6">
      
      <!-- SYSTEM STATUS & ADD TRACK BUTTON -->
      <div class="cyber-border p-4 rounded flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <p class="text-xs text-cyan-400">// SYSTEM_STATUS: ONLINE [VERCEL_EDGE]</p>
          <p class="text-xs md:text-sm text-gray-300 mt-1">Welcome to <span class="text-green-400 font-bold">RISHU_X_MUSIC</span>. Select any track below or inject your own audio stream.</p>
        </div>
        <button onclick="toggleAddMusicModal()" class="cyber-btn px-4 py-2 text-xs md:text-sm font-bold uppercase tracking-wider shrink-0">
          + Inject_Track
        </button>
      </div>

      <!-- TRACKLIST -->
      <div class="cyber-border rounded overflow-hidden">
        <div class="bg-green-950/30 px-4 py-3 border-b border-green-500/30 flex justify-between items-center">
          <h2 class="text-xs md:text-sm font-bold tracking-widest uppercase text-cyan-400">[ AUDIO_DATABASE ]</h2>
          <span id="trackCount" class="text-xs text-gray-400">0 TRACKS</span>
        </div>
        
        <div class="divide-y divide-green-500/20" id="playlistContainer"></div>
      </div>

    </section>

    <!-- RIGHT SIDEBAR: ADMIN PROMOTION & TERMINAL LOGS -->
    <aside class="space-y-6">
      
      <!-- NODE PERMISSIONS / PROMOTE TO ADMIN -->
      <div class="cyber-border rounded p-5">
        <div class="flex items-center justify-between border-b border-green-500/30 pb-3 mb-4">
          <h2 class="text-xs md:text-sm font-bold uppercase tracking-widest text-cyan-400">[ NODE_PERMISSIONS ]</h2>
          <span class="text-[10px] bg-green-500/20 text-green-400 px-2 py-0.5 rounded">ADMIN_CTRL</span>
        </div>

        <p class="text-xs text-gray-400 mb-4">
          Admins can promote any member to <span class="text-cyan-400 font-bold">ADMIN</span> or purge tracks from the database.
        </p>

        <!-- REGISTER NEW MEMBER -->
        <form onsubmit="addNewMember(event)" class="flex gap-2 mb-5">
          <input type="text" id="newMemberName" placeholder="Add member handle..." required
            class="w-full bg-black/80 border border-green-500/50 px-3 py-1.5 text-xs text-green-300 focus:outline-none focus:border-cyan-400" />
          <button type="submit" class="cyber-btn cyan-accent px-3 py-1.5 text-xs font-bold uppercase">
            Add
          </button>
        </form>

        <!-- MEMBER LIST -->
        <div class="space-y-2.5" id="memberListContainer"></div>
      </div>

      <!-- LIVE SYSTEM LOGS -->
      <div class="cyber-border rounded p-4">
        <h3 class="text-xs font-bold uppercase tracking-widest text-gray-400 mb-2">[ TERMINAL_LOGS ]</h3>
        <div id="systemLogs" class="text-[11px] font-mono text-green-400/80 space-y-1 max-h-40 overflow-y-auto">
          <div>> Booting RISHU_X_MUSIC kernel... OK</div>
          <div>> Audio synthesizer initialized... OK</div>
        </div>
      </div>

    </aside>
  </main>

  <!-- INJECT MUSIC MODAL -->
  <div id="addMusicModal" class="fixed inset-0 bg-black/85 backdrop-blur-sm hidden items-center justify-center z-50 p-4">
    <div class="cyber-border max-w-md w-full p-6 rounded relative">
      <button onclick="toggleAddMusicModal()" class="absolute top-4 right-4 text-gray-400 hover:text-red-400 font-bold cursor-pointer">✕</button>
      <h2 class="cyber-title text-lg font-bold text-cyan-400 mb-1">INJECT_NEW_AUDIO</h2>
      <p class="text-xs text-gray-400 mb-4">Upload an audio file from your device OR paste a direct MP3 URL.</p>

      <form onsubmit="handleAddTrack(event)" class="space-y-4 text-xs">
        <div>
          <label class="block text-green-400 mb-1">TRACK_TITLE *</label>
          <input type="text" id="trackTitle" required placeholder="e.g. Cybernetic Override"
            class="w-full bg-black border border-green-500/50 p-2 text-green-300 focus:outline-none focus:border-cyan-400" />
        </div>

        <div>
          <label class="block text-green-400 mb-1">ARTIST / HANDLE *</label>
          <input type="text" id="trackArtist" required placeholder="e.g. RISHU_X"
            class="w-full bg-black border border-green-500/50 p-2 text-green-300 focus:outline-none focus:border-cyan-400" />
        </div>

        <div>
          <label class="block text-cyan-400 mb-1">OPTION A: UPLOAD LOCAL AUDIO FILE (MP3/WAV)</label>
          <input type="file" id="trackFile" accept="audio/*"
            class="w-full bg-black border border-cyan-500/50 p-1.5 text-gray-300 file:bg-cyan-500 file:text-black file:border-0 file:px-2 file:py-1 file:mr-2 file:font-bold cursor-pointer" />
        </div>

        <div>
          <label class="block text-green-400 mb-1">OPTION B: DIRECT STREAM URL (.mp3)</label>
          <input type="url" id="trackUrl" placeholder="https://example.com"
            class="w-full bg-black border border-green-500/50 p-2 text-green-300 focus:outline-none focus:border-cyan-400" />
        </div>

        <button type="submit" class="w-full cyber-btn py-2.5 font-bold uppercase tracking-widest mt-2">
          EXECUTE_UPLOAD
        </button>
      </form>
    </div>
  </div>

  <!-- BOTTOM FIXED CYBER AUDIO PLAYER -->
  <footer class="fixed bottom-0 inset-x-0 bg-black/95 border-t border-green-500/50 px-4 md:px-8 py-3 z-40">
    <audio id="audioPlayer" preload="metadata"></audio>
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-3">
      
      <!-- NOW PLAYING -->
      <div class="flex items-center gap-3 w-full md:w-1/3">
        <div class="w-10 h-10 border border-cyan-400 bg-cyan-950/30 flex items-center justify-center text-cyan-400 font-bold shrink-0" id="visualizerBox">
          ▶
        </div>
        <div class="truncate">
          <div id="nowPlayingTitle" class="text-sm font-bold text-green-400 truncate">NO_TRACK_SELECTED</div>
          <div id="nowPlayingArtist" class="text-xs text-cyan-400 truncate">IDLE_MODE</div>
        </div>
      </div>

      <!-- CONTROLS & SEEK BAR -->
      <div class="flex flex-col items-center w-full md:w-1/3 gap-1">
        <div class="flex items-center gap-5">
          <button onclick="prevTrack()" class="text-gray-400 hover:text-cyan-400 text-xs md:text-sm font-bold cursor-pointer">|&lt; PREV</button>
          <button onclick="togglePlayPause()" id="playPauseBtn" class="cyber-btn px-4 py-1 text-xs font-bold uppercase">
            PLAY
          </button>
