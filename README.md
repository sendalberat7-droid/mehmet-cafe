<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mehmet Cafe — QR Menü | Seyhan, Adana</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', sans-serif; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-[#FAF7F2] text-[#2C1E16] antialiased pb-24">

  <!-- Demo Bilgi Şeridi -->
  <div class="bg-[#2C1E16] text-[#F5EBE0] text-xs text-center py-1.5 px-3 font-medium">
    DEMO MENÜ — Ürün ve fiyatlar örnek amaçlıdır
  </div>

  <!-- Üst Kapak / Header -->
  <header class="bg-gradient-to-br from-[#3E2723] via-[#4E342E] to-[#2C1E16] text-white">
    <div class="max-w-lg mx-auto px-5 pt-7 pb-6">
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="inline-flex items-center gap-1.5 bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 text-[11px] font-semibold px-2.5 py-0.5 rounded-full mb-2.5">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
            Şimdi Açık · 08:00 – 00:00
          </span>
          <h1 class="text-2xl font-extrabold tracking-tight">Mehmet Cafe</h1>
          <p class="text-[#D7CCC8] text-sm mt-1">Seyhan, Adana · Taze Kahve &amp; Soğuk İçecekler</p>
        </div>
        <div class="w-12 h-12 rounded-2xl bg-[#D4A373]/20 border border-[#D4A373]/40 flex items-center justify-center text-2xl shrink-0">
          ☕
        </div>
      </div>

      <!-- Hızlı Aksiyonlar -->
      <div class="grid grid-cols-2 gap-2.5 mt-5">
        <a href="https://wa.me/905000000000?text=Merhaba%20Mehmet%20Cafe%2C%20bilgi%20almak%20istiyorum." target="_blank" rel="noopener"
           class="flex items-center justify-center gap-2 bg-[#25D366] hover:bg-[#1EBE5D] text-white font-semibold text-sm py-2.5 rounded-xl transition shadow-sm">
          <span>WhatsApp Sipariş</span>
        </a>
        <a href="https://maps.google.com/?q=Seyhan,Adana" target="_blank" rel="noopener"
           class="flex items-center justify-center gap-2 bg-white/10 hover:bg-white/20 text-white border border-white/15 font-semibold text-sm py-2.5 rounded-xl transition">
          <span>Konumu Gör</span>
        </a>
      </div>
    </div>
  </header>

  <!-- Arama & Kategori Çubuğu (Sabit) -->
  <div class="sticky top-0 z-30 bg-[#FAF7F2]/95 backdrop-blur border-b border-[#E6DCD2]">
    <div class="max-w-lg mx-auto px-4 pt-3 pb-2.5">
      <div class="relative">
        <input id="searchInput" type="text" placeholder="Ürün ara... (örn: Latte, Limonata)"
               class="w-full bg-white border border-[#DFD3C3] rounded-xl pl-10 pr-4 py-2.5 text-sm placeholder:text-[#9C8978] focus:outline-none focus:ring-2 focus:ring-[#6F4E37]/30 focus:border-[#6F4E37]" />
        <svg class="w-4 h-4 text-[#8D7B68] absolute left-3.5 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 103.5 10.5a7.5 7.5 0 0013.15 6.15z" />
        </svg>
      </div>

      <div id="categoryTabs" class="flex gap-2 overflow-x-auto no-scrollbar mt-3 pb-0.5">
        <button data-cat="hepsi" class="cat-btn active shrink-0 px-4 py-1.5 rounded-full text-xs font-semibold transition">Tümü</button>
        <button data-cat="sicak" class="cat-btn shrink-0 px-4 py-1.5 rounded-full text-xs font-semibold transition">Sıcak İçecekler</button>
        <button data-cat="soguk" class="cat-btn shrink-0 px-4 py-1.5 rounded-full text-xs font-semibold transition">Soğuk İçecekler</button>
        <button data-cat="tatli" class="cat-btn shrink-0 px-4 py-1.5 rounded-full text-xs font-semibold transition">Tatlılar</button>
      </div>
    </div>
  </div>

  <!-- Menü Listesi -->
  <main class="max-w-lg mx-auto px-4 pt-5">
    <div id="menuList" class="space-y-3"></div>
    <p id="emptyState" class="hidden text-center text-[#8D7B68] text-sm py-12">Aradığınız ürün bulunamadı.</p>
  </main>

  <!-- Alt Bilgi -->
  <footer class="max-w-lg mx-auto px-4 mt-10 text-center text-xs text-[#8D7B68] space-y-1">
    <p class="font-semibold text-[#5C4033]">Mehmet Cafe · Seyhan / Adana</p>
    <p>Wi-Fi: <span class="font-medium text-[#2C1E16]">MehmetCafe_Misafir</span> · Şifre: <span class="font-medium text-[#2C1E16]">mehmet01</span></p>
  </footer>

  <!-- Sabit Alt WhatsApp Butonu -->
  <div class="fixed bottom-4 inset-x-0 px-4 z-40">
    <div class="max-w-lg mx-auto">
      <a href="https://wa.me/905000000000?text=Merhaba%2C%20sipari%C5%9F%20vermek%20istiyorum." target="_blank" rel="noopener"
         class="flex items-center justify-center gap-2 w-full bg-[#2C1E16] hover:bg-[#3E2723] text-[#F5EBE0] font-semibold text-sm py-3.5 rounded-2xl shadow-lg shadow-[#2C1E16]/25 transition">
        <span>Hızlı Sipariş / Masa Rezervasyonu</span>
      </a>
    </div>
  </div>

  <script>
    const menuItems = [
      { id: 1, cat: 'sicak', name: 'Türk Kahvesi', desc: 'Orta, şekerli veya sade, lokum ve su ikramlı.', price: 65, tag: 'Popüler', icon: '☕' },
      { id: 2, cat: 'sicak', name: 'Caffe Latte', desc: 'Çift shot espresso ve kadifemsi sıcak süt.', price: 95, tag: 'Popüler', icon: '🥛' },
      { id: 3, cat: 'sicak', name: 'Americano', desc: 'Yoğun espresso ve sıcak su ile dengeli tat.', price: 80, tag: '', icon: '☕' },
      { id: 4, cat: 'sicak', name: 'Demleme Çay (Büyük)', desc: 'Rize yaprak çayı, ince belli bardakta taze.', price: 30, tag: '', icon: '🍵' },
      { id: 5, cat: 'sicak', name: 'Sahlep', desc: 'Tarçın serpilmiş sıcak kış klasiği.', price: 85, tag: 'Sezonluk', icon: '♨️' },
      { id: 6, cat: 'soguk', name: 'Iced Latte', desc: 'Buz üzerinde soğuk süt ve taze çekilmiş espresso.', price: 105, tag: 'Popüler', icon: '🧊' },
      { id: 7, cat: 'soguk', name: 'Ev Yapımı Limonata', desc: 'Taze nane ve limon dilimleriyle ferahlatıcı.', price: 75, tag: 'Tavsiye', icon: '🍋' },
      { id: 8, cat: 'soguk', name: 'Iced Caramel Macchiato', desc: 'Karamel sos, soğuk süt ve espresso uyumu.', price: 115, tag: '', icon: '🥤' },
      { id: 9, cat: 'soguk', name: 'Çilekli Milkshake', desc: 'Taze çilek, dondurma ve süt ile buz gibi.', price: 120, tag: '', icon: '🍓' },
      { id: 10, cat: 'tatli', name: 'San Sebastian Cheesecake', desc: 'Akışkan çikolata sos eşliğinde.', price: 145, tag: 'Popüler', icon: '🍰' },
      { id: 11, cat: 'tatli', name: 'Brownie', desc: 'Ilık servis, yoğun bitter çikolatalı.', price: 130, tag: '', icon: '🍫' }
    ];

    let activeCat = 'hepsi';
    const menuList = document.getElementById('menuList');
    const emptyState = document.getElementById('emptyState');
    const searchInput = document.getElementById('searchInput');
    const buttons = document.querySelectorAll('.cat-btn');

    function styleTabs() {
      buttons.forEach(btn => {
        if (btn.dataset.cat === activeCat) {
          btn.className = 'cat-btn shrink-0 px-4 py-1.5 rounded-full text-xs font-semibold transition bg-[#3E2723] text-white shadow-sm';
        } else {
          btn.className = 'cat-btn shrink-0 px-4 py-1.5 rounded-full text-xs font-semibold transition bg-white text-[#5C4033] border border-[#DFD3C3] hover:bg-[#F3ECE4]';
        }
      });
    }

    function renderMenu() {
      const q = searchInput.value.trim().toLowerCase();
      const filtered = menuItems.filter(item => {
        const matchCat = activeCat === 'hepsi' || item.cat === activeCat;
        const matchSearch = item.name.toLowerCase().includes(q) || item.desc.toLowerCase().includes(q);
        return matchCat && matchSearch;
      });

      if (filtered.length === 0) {
        menuList.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      menuList.innerHTML = filtered.map(item => `
        <article class="bg-white border border-[#EAE0D5] rounded-2xl p-4 flex items-center gap-3.5 shadow-[0_1px_3px_rgba(44,30,22,0.04)]">
          <div class="w-12 h-12 rounded-xl bg-[#F5EBE0] flex items-center justify-center text-2xl shrink-0">
            ${item.icon}
          </div>
          <div class="flex-1 min-w-0">
            <div class="flex items-center gap-2">
              <h3 class="font-bold text-[15px] text-[#2C1E16] truncate">${item.name}</h3>
              ${item.tag ? `<span class="shrink-0 text-[10px] font-semibold px-2 py-0.5 rounded-full bg-[#D4A373]/20 text-[#6F4E37]">${item.tag}</span>` : ''}
            </div>
            <p class="text-xs text-[#7D6B5D] mt-0.5 leading-snug">${item.desc}</p>
          </div>
          <div class="text-right shrink-0 pl-2">
            <span class="font-extrabold text-[15px] text-[#3E2723]">${item.price} ₺</span>
          </div>
        </article>
      `).join('');
    }

    buttons.forEach(btn => {
      btn.addEventListener('click', () => {
        activeCat = btn.dataset.cat;
        styleTabs();
        renderMenu();
      });
    });

    searchInput.addEventListener('input', renderMenu);
    styleTabs
    renderMenu();
  </script>
</body>
</html>
