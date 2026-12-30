
const H = 'https://';
const ADMIN = 2093020858;
const KEY = 'sb_publishable_4-k0mv2thw5x016eQrEK2A_gsAydxgO';
const BOT_TOKEN = '9278145551:' + 'AAGB2D1t7KY63b_' + 'DjfQP8iqmoS7d9j_7R-w';
const BOT_LINK = H + 't.me/Magazineddhh_bot?startapp=';
const WALLET_TON = 'UQAbuHVzQbcDVElL0ZFwgX8l5WHFUGtswIGX3fAim2Pmsvh7';

function addLib(u) {
  return new Promise(r => {
    const s = document.createElement('script');
    s.src = H + u;
    s.onload = r;
    s.onerror = r;
    document.head.appendChild(s);
  });
}

let sb, tg, uid = 0, uname = 'Гість', myReferrer = null, allProducts = [], selectedItem = null, currentOrderText = '', activeCat = 'Усі';

function switchTab(name) {
  document.querySelectorAll('.tab').forEach(el => el.classList.remove('active'));
  document.querySelectorAll('.nav button').forEach(el => el.classList.remove('active'));
  document.getElementById('tab' + name).classList.add('active');
  document.getElementById('nav' + name).classList.add('active');
}

function setCat(cat, btn) {
  activeCat = cat;
  document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderProducts();
}

async function start() {
  try {
    await addLib('telegram.org' + '/js/telegram-web-app.js');
    await addLib('cdn.jsdelivr.net' + '/npm/@supabase/supabase-js@2');

    tg = window.Telegram?.WebApp;
    if (tg) tg.expand();
    const user = tg?.initDataUnsafe?.user;
    if (user) {
      uid = user.id;
      uname = user.username ? `@${user.username}` : `ID:${uid}`;
    }

    sb = window.supabase.createClient(H + 'bbmyxqltiylkwfbvtjig.supabase.co', KEY);
    await load();

    if (uid) {
      document.getElementById('refLinkText').innerText = BOT_LINK + uid;
      const startParam = tg?.initDataUnsafe?.start_param;
      const { data: existing } = await sb.from('referrals').select('*').eq('user_id', uid).maybeSingle();
      if (!existing) {
        const refId = (startParam && Number(startParam) !== uid) ? Number(startParam) : null;
        await sb.from('referrals').insert([{ user_id: uid, referrer_id: refId }]);
        myReferrer = refId;
      } else {
        myReferrer = existing.referrer_id;
      }
      const { count } = await sb.from('referrals').select('*', { count: 'exact', head: true }).eq('referrer_id', uid);
      document.getElementById('refCount').innerText = count || 0;
    }
  } catch (err) {
    document.getElementById('list').innerText = 'Помилка: ' + err.message;
  }
}

function copyRef() {
  navigator.clipboard.writeText(document.getElementById('refLinkText').innerText);
  alert('Реферальне посилання скопійовано!');
}

function copyText(txt, label) {
  navigator.clipboard.writeText(txt);
  alert(label + ' скопійовано!');
}

async function load() {
  const { data, error } = await sb.from('products').select('*').order('id', { ascending: false });
  const el = document.getElementById('list');
  if (error) { el.innerText = 'Помилка бази: ' + error.message; return; }
  allProducts = data || [];
  renderProducts();
}

function renderProducts() {
  const el = document.getElementById('list');
  const q = document.getElementById('searchInput').value.toLowerCase();
  const filtered = allProducts.filter(x => {
    const matchText = x.title.toLowerCase().includes(q) || (x.description || '').toLowerCase().includes(q);
    const matchCat = activeCat === 'Усі' || (x.category || 'Інше') === activeCat;
    return matchText && matchCat;
  });
  if (!filtered.length) { el.innerText = 'Товарів не знайдено'; return; }

  el.innerHTML = filtered.map(x => {
    const canDelete = (uid === ADMIN || (uid && x.seller_id === uid));
    const sellerLabel = x.seller_username || 'Адмін';
    return `
      <div class="card">
        ${x.image_url ? `<img src="${x.image_url}">` : ''}
        <div class="badge">${x.category || 'Інше'}</div>
        <h3 style="margin:0 0 4px">${x.title} — ${x.price} USDT</h3>
        <div class="seller">Продавець: ${sellerLabel}</div>
        <p style="margin:0 0 10px;color:#ccc">${x.description || ''}</p>
        <button onclick="openOrder('${x.title.replace(/'/g, "\\'")}', ${x.price}, '${sellerLabel}')">Купити</button>
        ${canDelete ? `<button class="btn-red" onclick="del(${x.id})">Видалити</button>` : ''}
      </div>
    `;
  }).join('');
}

async function save() {
  const title = document.getElementById('t').value.trim();
  const category = document.getElementById('c').value;
  const price = parseFloat(document.getElementById('p').value);
  const description = document.getElementById('d').value.trim();
  const file = document.getElementById('f').files[0];
  if (!title || !price) return alert('Введи назву і ціну');
  document.getElementById('sBtn').innerText = 'Завантаження...';
  let image_url = '';
  if (file) {
    const name = Date.now() + '.jpg';
    const { error } = await sb.storage.from('images').upload(name, file);
    if (!error) image_url = sb.storage.from('images').getPublicUrl(name).data.publicUrl;
  }
  await sb.from('products').insert([{ title, category, price, description, image_url, seller_id: uid, seller_username: uname }]);
  document.getElementById('sBtn').innerText = 'Опублікувати';
  document.getElementById('addModal').style.display = 'none';
  load();
}

async function del(id) {
  if (!confirm('Видалити оголошення?')) return;
  await sb.from('products').delete().eq('id', id);
  load();
}

function openOrder(title, price, seller) {
  const fee = Number((0.1 + price * 0.025).toFixed(2));
  const total = Number((price + fee).toFixed(2));
  const refBonus = Number((price * 0.005).toFixed(2));

  selectedItem = { title, price, seller, fee, total, refBonus };
  document.getElementById('orderTitle').innerText = `Купівля: ${title}`;
  document.getElementById('feeInfo').innerText = `Ціна: ${price} USDT + комісія гаранта: ${fee} USDT = Разом: ${total} USDT`;
  document.getElementById('orderModal').style.display = 'flex';
}

async function sendToAdmin(text) {
  try {
    const url = H + 'api.telegram.org' + `/bot${BOT_TOKEN}/sendMessage`;
    const r = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ chat_id: ADMIN, text })
    });
    const j = await r.json();
    if (!j.ok) alert('Помилка відправки в бот: ' + j.description);
  } catch (e) {
    alert('Мережева помилка бота: ' + e.message);
  }
}

async function confirmOrder() {
  const name = document.getElementById('oName').value.trim();
  const phone = document.getElementById('oPhone').value.trim();
  const post = document.getElementById('oPost').value;
  const city = document.getElementById('oCity').value.trim();
  const branch = document.getElementById('oBranch').value.trim();

  if (!name || !phone || !city || !branch) return alert('Заповни всі поля для доставки!');

  const btn = document.getElementById('payBtn');
  btn.disabled = true;
  btn.innerText = 'Оформлення...';

  const refNote = myReferrer
    ? `\n🎁 Реферер покупця (ID ${myReferrer}): бонус ${selectedItem.refBonus} USDT (0.5%)`
    : '';

  currentOrderText = `🛍 Товар: ${selectedItem.title}\n` +
                     `💵 Ціна товару (продавцю): ${selectedItem.price} USDT\n` +
                     `🛡 Комісія гаранта ($0.1 + 2.5%): ${selectedItem.fee} USDT\n` +
                     `💰 РАЗОМ ДО ОПЛАТИ: ${selectedItem.total} USDT\n` +
                     `🏷 Продавець: ${selectedItem.seller}\n` +
                     `👤 Покупець: ${uname}${refNote}\n\n` +
                     `🚚 Дані доставки:\n` +
                     `• Отримувач: ${name}\n` +
                     `• Телефон: ${phone}\n` +
                     `• Пошта: ${post}\n` +
                     `• Місто: ${city}\n` +
                     `• Відділення: ${branch}`;

  await sendToAdmin(`📦 НОВА ЗАЯВКА (Очікує переказ)\n\n` + currentOrderText);

  btn.disabled = false;
  btn.innerText = 'Оплатити через гаранта';

  const box = document.getElementById('orderModal').querySelector('.modal-box');
  box.innerHTML = `
    <h3 style="margin-top:0">💳 До оплати: ${selectedItem.total} USDT</h3>
    <p style="font-size:13px;color:#ccc;margin-bottom:10px">Товар: <b>${selectedItem.price} USDT</b> + гарант: <b>${selectedItem.fee} USDT</b>.<br>Перекажіть <b>${selectedItem.total} USDT</b> на TON-гаманець гаранта та натисніть «Я оплатив»:</p>
    <div style="font-size:12px;color:#a1a1aa">Адреса TON (для USDT / TON):</div>
    <div class="ref-link">${WALLET_TON}</div>
    <button class="btn-full" onclick="copyText('${WALLET_TON}', 'Адресу TON')">📋 Скопіювати адресу TON</button>
    <button class="btn-full btn-green" style="margin-top:12px" onclick="markPaid()">✅ Я оплатив</button>
    <button class="btn-full btn-red" onclick="location.reload()">Закрити</button>
  `;
}

async function markPaid() {
  await sendToAdmin(`✅ ПОКУПЕЦЬ НАТИСНУВ «Я ОПЛАТИВ»!\n\n` + currentOrderText);
  alert('Заявку про оплату надіслано гаранту! Очікуйте підтвердження.');
  location.reload();
}

start();
