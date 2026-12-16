<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>1-50 Oyun Portalı</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body { background-color: #0b1120; color: #f8fafc; font-family: system-ui, -apple-system, sans-serif; }
    .slot-card:hover { transform: translateY(-3px); border-color: #3b82f6; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Üst Menü -->
  <header class="bg-slate-900/95 border-b border-slate-800 sticky top-0 z-30 backdrop-blur">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div>
        <h1 class="text-xl font-bold text-white">1–50 OYUN PORTALI</h1>
        <p class="text-xs text-slate-400">Yuvalara oyun kodu kaydet, oynat ve sayfadaki tüm kodu kopyala</p>
      </div>
      <div class="flex flex-wrap items-center gap-2">
        <input id="searchInput" type="text" placeholder="Yuva veya oyun ara..."
          class="bg-slate-800 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white focus:outline-none focus:border-blue-500" />
        <button onclick="openAllCodeModal()"
          class="bg-amber-600 hover:bg-amber-500 text-white text-sm font-semibold px-4 py-2 rounded-lg transition">
          Tüm Kodu Kopyala
        </button>
      </div>
    </div>
  </header>

  <!-- 1-50 Yuva Izgarası -->
  <main class="max-w-7xl mx-auto px-4 py-6 flex-1 w-full">
    <div id="slotsGrid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4"></div>
  </main>

  <!-- Oyun Kodunu Düzenleme / Kaydetme Modalı -->
  <div id="editorModal" class="fixed inset-0 bg-black/80 z-40 hidden items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-2xl w-full p-6 shadow-2xl">
      <div class="flex items-center justify-between mb-4">
        <h2 id="editorTitle" class="text-lg font-bold text-white">Yuva #1 Düzenle</h2>
        <button onclick="closeEditor()" class="text-slate-400 hover:text-white text-lg">✕</button>
      </div>
      <form id="slotForm" class="space-y-4">
        <input type="hidden" id="editSlotNo" />
        <div>
          <label class="block text-xs text-slate-400 mb-1">Oyun Adı</label>
          <input id="editGameName" type="text" placeholder="Örn: 8 Top Bilardo veya Kepçe Sürme"
            class="w-full bg-slate-800 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white" />
        </div>
        <div>
          <label class="block text-xs text-slate-400 mb-1">HTML Oyun Kodu (&lt;!DOCTYPE html&gt;...)</label>
          <textarea id="editGameCode" rows="10" placeholder="Oyunun tek dosyalık HTML/CSS/JS kodunu buraya yapıştır..."
            class="w-full bg-slate-800 border border-slate-700 rounded-lg p-3 text-xs font-mono text-emerald-300 focus:outline-none focus:border-blue-500"></textarea>
        </div>
        <div class="flex flex-wrap items-center justify-between gap-2 pt-2">
          <button type="button" onclick="clearCurrentSlot()"
            class="px-3 py-2 text-xs font-semibold bg-rose-950 hover:bg-rose-900 text-rose-300 border border-rose-800 rounded-lg">
            Yuvayı Temizle
          </button>
          <div class="flex gap-2">
            <button type="button" onclick="closeEditor()" class="px-4 py-2 text-sm text-slate-300 hover:bg-slate-800 rounded-lg">İptal</button>
            <button type="submit" class="px-4 py-2 text-sm font-semibold bg-blue-600 hover:bg-blue-500 text-white rounded-lg">Kaydet ve Aç</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- Oyun Oynatma Modalı -->
  <div id="playerModal" class="fixed inset-0 bg-black/95 z-50 hidden flex-col">
    <div class="bg-slate-900 border-b border-slate-800 px-4 py-2.5 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span id="playerBadge" class="text-xs font-bold bg-blue-600 text-white px-2 py-0.5 rounded">#1</span>
        <span id="playerTitle" class="font-bold text-white">Oyun</span>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="openEditorFromPlayer()" class="bg-slate-800 hover:bg-slate-700 text-xs px-3 py-1.5 rounded text-slate-200">Kodu Düzenle</button>
        <button onclick="closePlayer()" class="bg-rose-600 hover:bg-rose-500 text-xs font-semibold px-3 py-1.5 rounded text-white">Kapat ✕</button>
      </div>
    </div>
    <div class="flex-1 bg-black">
      <iframe id="gameFrame" class="w-full h-full border-0" sandbox="allow-scripts allow-same-origin allow-pointer-lock allow-forms"></iframe>
    </div>
  </div>

  <!-- Sayfadaki Tüm Kodu Görüntüleme ve Kopyalama Modalı -->
  <div id="allCodeModal" class="fixed inset-0 bg-black/85 z-50 hidden items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-4xl w-full p-6 shadow-2xl flex flex-col max-h-[90vh]">
      <div class="flex items-center justify-between mb-3">
        <div>
          <h2 class="text-lg font-bold text-white">Sayfadaki Tüm HTML Kodu</h2>
          <p class="text-xs text-slate-400">Kaydettiğin oyunlar kalıcı olarak gömülüdür; kopyalayıp index.html dosyasına yapıştırabilirsin.</p>
        </div>
        <button onclick="closeAllCodeModal()" class="text-slate-400 hover:text-white text-lg">✕</button>
      </div>
      <textarea id="fullSourceTextarea" readonly rows="18"
        class="w-full flex-1 bg-slate-950 border border-slate-800 rounded-xl p-3 text-xs font-mono text-amber-200 focus:outline-none"></textarea>
      <div class="flex items-center justify-between gap-3 pt-4">
        <span id="copyStatus" class="text-xs text-emerald-400 font-medium"></span>
        <div class="flex gap-2">
          <button onclick="closeAllCodeModal()" class="px-4 py-2 text-sm text-slate-300 hover:bg-slate-800 rounded-lg">Kapat</button>
          <button onclick="copyAllSourceCode()" class="px-5 py-2 text-sm font-semibold bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg">
            Kodu Panoya Kopyala
          </button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // KALICI GÖMÜLÜ OYUN VERİSİ (1'den 50'ye kadar kayıtlı oyunlar burada tutulur)
    // =========================================================================
    const INITIAL_SLOTS = [];

    const STORAGE_KEY = "portal_1_50_slots_v1";
    let currentPlayingSlot = null;

    function loadSlots() {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null");
      const baseMap = new Map();
      if (Array.isArray(INITIAL_SLOTS)) {
        INITIAL_SLOTS.forEach(item => baseMap.set(Number(item.slot), item));
      }
      if (Array.isArray(saved)) {
        saved.forEach(item => baseMap.set(Number(item.slot), item));
      }

      const slots = [];
      for (let i = 1; i <= 50; i++) {
        const existing = baseMap.get(i);
        slots.push({
          slot: i,
          title: existing && existing.title ? existing.title : "",
          code: existing && existing.code ? existing.code : ""
        });
      }
      return slots;
    }

    let slotsData = loadSlots();

    function saveSlotsToStorage() {
      const nonEmpty = slotsData.filter(s => s.title.trim() || s.code.trim());
      localStorage.setItem(STORAGE_KEY, JSON.stringify(nonEmpty));
    }

    function renderSlots() {
      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const grid = document.getElementById("slotsGrid");

      const filtered = slotsData.filter(s => {
        if (!q) return true;
        return String(s.slot).includes(q) || s.title.toLowerCase().includes(q);
      });

      grid.innerHTML = filtered.map(s => {
        const hasCode = Boolean(s.code && s.code.trim());
        const displayName = s.title.trim() || (hasCode ? `Oyun #${s.slot}` : "Boş Yuva");
        return `
          <div class="slot-card bg-slate-900 border ${hasCode ? 'border-slate-700' : 'border-slate-800/80'} rounded-xl p-4 flex flex-col justify-between transition">
            <div>
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-bold px-2 py-0.5 rounded ${hasCode ? 'bg-emerald-600/20 text-emerald-300 border border-emerald-500/30' : 'bg-slate-800 text-slate-400'}">
                  #${s.slot}
                </span>
                <span class="text-[11px] ${hasCode ? 'text-emerald-400' : 'text-slate-500'}">
                  ${hasCode ? 'Hazır' : 'Kod Yok'}
                </span>
              </div>
              <h3 class="font-semibold text-sm text-white truncate mb-3">${escapeHtml(displayName)}</h3>
            </div>
            <div class="flex gap-2">
              <button onclick="openSlot(${s.slot})"
                class="flex-1 text-xs font-semibold py-2 rounded-lg transition ${hasCode ? 'bg-blue-600 hover:bg-blue-500 text-white' : 'bg-slate-800 hover:bg-slate-700 text-slate-200'}">
                ${hasCode ? 'Oyna' : 'Kod Ekle'}
              </button>
              <button onclick="openEditor(${s.slot})"
                class="text-xs font-medium px-2.5 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 transition">
                Düzenle
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function openSlot(slotNo) {
      const item = slotsData.find(s => s.slot === slotNo);
      if (!item) return;
      if (!item.code || !item.code.trim()) {
        openEditor(slotNo);
        return;
      }
      currentPlayingSlot = slotNo;
      document.getElementById("playerBadge").innerText = `#${slotNo}`;
      document.getElementById("playerTitle").innerText = item.title.trim() || `Oyun #${slotNo}`;
      const frame = document.getElementById("gameFrame");
      frame.removeAttribute("src");
      frame.srcdoc = item.code;
      const modal = document.getElementById("playerModal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closePlayer() {
      const frame = document.getElementById("gameFrame");
      frame.src = "about:blank";
      frame.removeAttribute("srcdoc");
      const modal = document.getElementById("playerModal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    function openEditorFromPlayer() {
      const slot = currentPlayingSlot;
      closePlayer();
      if (slot) openEditor(slot);
    }

    function openEditor(slotNo) {
      const item = slotsData.find(s => s.slot === slotNo);
      if (!item) return;
      document.getElementById("editSlotNo").value = slotNo;
      document.getElementById("editorTitle").innerText = `Yuva #${slotNo} Kod Ayarları`;
      document.getElementById("editGameName").value = item.title || "";
      document.getElementById("editGameCode").value = item.code || "";
      const modal = document.getElementById("editorModal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeEditor() {
      const modal = document.getElementById("editorModal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    document.getElementById("slotForm").onsubmit = (e) => {
      e.preventDefault();
      const slotNo = Number(document.getElementById("editSlotNo").value);
      const title = document.getElementById("editGameName").value.trim();
      const code = document.getElementById("editGameCode").value;
      const idx = slotsData.findIndex(s => s.slot === slotNo);
      if (idx !== -1) {
        slotsData[idx] = { slot: slotNo, title, code };
        saveSlotsToStorage();
        renderSlots();
        closeEditor();
        if (code.trim()) openSlot(slotNo);
      }
    };

    function clearCurrentSlot() {
      const slotNo = Number(document.getElementById("editSlotNo").value);
      const idx = slotsData.findIndex(s => s.slot === slotNo);
      if (idx !== -1) {
        slotsData[idx] = { slot: slotNo, title: "", code: "" };
        saveSlotsToStorage();
        renderSlots();
        closeEditor();
      }
    }

    function buildExportableHtml() {
      const embeddedItems = slotsData.filter(s => s.title.trim() || s.code.trim());
      const serialized = JSON.stringify(embeddedItems, null, 2).replace(/<\/script>/gi, "<\\/script>");
      const currentHtml = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
      return currentHtml.replace(
        /const INITIAL_SLOTS = \[[\s\S]*?\];/,
        `const INITIAL_SLOTS = ${serialized};`
      );
    }

    function openAllCodeModal() {
      document.getElementById("copyStatus").innerText = "";
      document.getElementById("fullSourceTextarea").value = buildExportableHtml();
      const modal = document.getElementById("allCodeModal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeAllCodeModal() {
      const modal = document.getElementById("allCodeModal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    async function copyAllSourceCode() {
      const text = document.getElementById("fullSourceTextarea").value;
      const statusEl = document.getElementById("copyStatus");
      try {
        await navigator.clipboard.writeText(text);
        statusEl.innerText = "Tüm sayfa kodu panoya kopyalandı.";
      } catch {
        const ta = document.getElementById("fullSourceTextarea");
        ta.select();
        document.execCommand("copy");
        statusEl.innerText = "Kod seçildi ve kopyalandı.";
      }
    }

    document.getElementById("searchInput").addEventListener("input", renderSlots);
    renderSlots();
  </script>
</body>
</html>
