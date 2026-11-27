<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SnapSell AI — Turn Any Product Photo Into a Ready-to-Sell Storefront</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen font-sans">
  <div class="max-w-xl mx-auto px-4 py-8">
    <header class="text-center mb-8">
      <span class="inline-block bg-emerald-500/15 text-emerald-400 text-xs font-semibold px-3 py-1 rounded-full mb-3">
        AI VISION PROMO & STOREFRONT GENERATOR
      </span>
      <h1 class="text-3xl font-extrabold tracking-tight text-white">SnapSell AI</h1>
      <p class="text-slate-400 text-sm mt-2">
        Snap or upload a product photo and enter your price—AI writes your captions, video script, and WhatsApp order card in seconds.
      </p>
    </header>

    <form id="generatorForm" class="bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-4 shadow-xl">
      <div>
        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">
          Product Photo (AI Vision will analyze it!)
        </label>
        <input type="file" id="productImage" accept="image/*"
          class="w-full text-sm text-slate-300 file:mr-3 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-emerald-500 file:text-slate-950 hover:file:bg-emerald-400 cursor-pointer" />
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">Product Name *</label>
          <input type="text" id="productName" required placeholder="e.g., Chunky Retro Sneakers"
            class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">Price *</label>
          <input type="text" id="productPrice" required placeholder="e.g., ₦28,000 or $35"
            class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-500" />
        </div>
      </div>

      <div>
        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">Extra Details / Delivery Info</label>
        <textarea id="productDetails" rows="2" placeholder="e.g., Sizes 40-45 available, nationwide delivery, brand new in box"
          class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-500"></textarea>
      </div>

      <div>
        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">WhatsApp Number (with country code)</label>
        <input type="tel" id="whatsappNumber" placeholder="e.g., 2348012345678"
          class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-500" />
      </div>

      <button type="submit" id="submitBtn"
        class="w-full bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold py-3 rounded-xl transition flex items-center justify-center gap-2">
        <span>✨ Generate AI Promo & Store Card</span>
      </button>
    </form>

    <div id="errorBox" class="hidden mt-4 bg-red-500/15 border border-red-500/40 text-red-300 text-sm rounded-xl p-4"></div>

    <section id="resultsSection" class="hidden mt-8 space-y-5">
      <div class="bg-slate-900 border border-slate-800 rounded-2xl overflow-hidden shadow-xl">
        <div class="bg-slate-800/60 px-4 py-2 text-xs font-semibold text-emerald-400 uppercase tracking-wider">
          🛍️ Instant Customer Order Card
        </div>
        <img id="previewImg" class="hidden w-full h-64 object-cover bg-slate-950" alt="Product preview" />
        <div class="p-5">
          <div class="flex items-start justify-between gap-2">
            <h2 id="cardTitle" class="text-xl font-bold text-white"></h2>
            <span id="cardPrice" class="bg-emerald-500/20 text-emerald-300 font-bold px-3 py-1 rounded-lg text-sm"></span>
          </div>
          <p id="cardDescription" class="text-slate-300 text-sm mt-2 leading-relaxed"></p>
          <a id="whatsappOrderLink" target="_blank" rel="noopener"
            class="mt-4 w-full bg-green-500 hover:bg-green-400 text-slate-950 font-bold py-3 rounded-xl flex items-center justify-center gap-2 transition">
            <span>💬 Order on WhatsApp</span>
          </a>
        </div>
      </div>

      <div id="aiCardsContainer" class="space-y-4"></div>
    </section>

    <footer class="text-center text-xs text-slate-500 mt-10">
      Powered by SnapSell AI
    </footer>
  </div>

  <script>
    const form = document.getElementById('generatorForm');
    const submitBtn = document.getElementById('submitBtn');
    const errorBox = document.getElementById('errorBox');
    const resultsSection = document.getElementById('resultsSection');
    const aiCardsContainer = document.getElementById('aiCardsContainer');
    const imageInput = document.getElementById('productImage');
    const previewImg = document.getElementById('previewImg');

    let uploadedImageDataUrl = '';
    imageInput.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        uploadedImageDataUrl = reader.result;
      };
      reader.readAsDataURL(file);
    });

    function createCopyCard(title, content) {
      const div = document.createElement('div');
      div.className = 'bg-slate-900 border border-slate-800 rounded-2xl p-4';
      div.innerHTML = `
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-xs font-bold uppercase tracking-wider text-emerald-400">${title}</h3>
          <button type="button" class="copy-btn text-xs bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-1 rounded-lg font-medium transition">
            Copy
          </button>
        </div>
        <p class="text-sm text-slate-200 whitespace-pre-line leading-relaxed"></p>
      `;
      div.querySelector('p').textContent = content;
      const btn = div.querySelector('.copy-btn');
      btn.addEventListener('click', () => {
        navigator.clipboard.writeText(content);
        btn.textContent = 'Copied!';
        setTimeout(() => (btn.textContent = 'Copy'), 1500);
      });
      return div;
    }

    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      errorBox.classList.add('hidden');
      submitBtn.disabled = true;
      submitBtn.innerHTML = '<span>⏳ Analyzing & Generating Promo...</span>';

      const productName = document.getElementById('productName').value.trim();
      const productPrice = document.getElementById('productPrice').value.trim();
      const productDetails = document.getElementById('productDetails').value.trim();
      const whatsappNumber = document.getElementById('whatsappNumber').value.replace(/\D/g, '');

      try {
        const res = await fetch('/api/generate', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            productName,
            productPrice,
            productDetails,
            imageDataUrl: uploadedImageDataUrl
          })
        });

        const data = await res.json();
        if (!res.ok) throw new Error(data.error || 'Failed to generate promo.');

        document.getElementById('cardTitle').textContent = productName;
        document.getElementById('cardPrice').textContent = productPrice;
        document.getElementById('cardDescription').textContent = data.storeDescription;

        if (uploadedImageDataUrl) {
          previewImg.src = uploadedImageDataUrl;
          previewImg.classList.remove('hidden');
        } else {
          previewImg.classList.add('hidden');
        }

        const orderMsg = encodeURIComponent(`Hi! I want to order "${productName}" (${productPrice}). Is it available?`);
        const waLink = document.getElementById('whatsappOrderLink');
        waLink.href = whatsappNumber
          ? `https://wa.me/${whatsappNumber}?text=${orderMsg}`
          : `https://wa.me/?text=${orderMsg}`;

        aiCardsContainer.innerHTML = '';
        aiCardsContainer.appendChild(createCopyCard('1. Clean & Professional Caption', data.proCaption));
        aiCardsContainer.appendChild(createCopyCard('2. Street-Smart & Hype Caption', data.hypeCaption));
        aiCardsContainer.appendChild(createCopyCard('3. Urgent / Flash Sale Caption', data.urgentCaption));
        aiCardsContainer.appendChild(createCopyCard('4. 15-Second TikTok / Status Video Script', data.videoScript));

        resultsSection.classList.remove('hidden');
        resultsSection.scrollIntoView({ behavior: 'smooth' });
      } catch (err) {
        errorBox.textContent = err.message;
        errorBox.classList.remove('hidden');
      } finally {
        submitBtn.disabled = false;
        submitBtn.innerHTML = '<span>✨ Generate AI Promo & Store Card</span>';
      }
    });
  </script>
</body>
</html>
