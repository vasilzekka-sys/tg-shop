
const H = 'https://';
const ADMIN = 2093020858;
const KEY = 'sb_publishable_4-k0mv2thw5x016eQrEK2A_gsAydxgO';
const BOT_TOKEN = '9278145551:AAFtK03nycnBHcaYVGKiRdeUrAo';
const BOT_LINK = H + 't.me/Magazineddhh_bot?startapp=';

const WALLET_TON = 'UQAbuHVzQbcDVElL0ZFwgX8l5WHFUGtswIGX3fAim2Pmsvh7';
const WALLET_TRC20 = '';

function addLib(u) {
  return new Promise(r => {
    const s = document.createElement('script');
    s.src = H + u;
    s.onload = r;
    s.onerror = r;
    document.head.appendChild(s);
  });
}

let sb, tg, uid = 0, uname = 'Гість', myReferrer = null, allProducts = [], selectedItem = null, currentOrderText = '';

function switchTab(name) {
  document.querySelectorAll('.tab').forEach(el => el.classList.remove('active'));
  document.querySelectorAll('.nav button').forEach(el => el.classList.remove('active'));
  document.getElementById('tab' + name).classList.add('active');
  document.getElementById('nav' + name).classList.add('active');
}

async function start() {
  try {
    const tgPath = 'telegram.org' + '/js/telegram-web-app.js';
    const sbPath = 'cdn.jsdelivr.net' + '/npm/@supabase/supabase-js@2';
    await addLib(tgPath);
    await addLib(sbPath);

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
  const text = document.getElementById('refLinkText').innerText;
  navigator.clipboard.writeText(text);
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
  const filtered = allProducts.filter(x => x.title.toLowerCase().includes(q) || (x.description || '').toLowerCase().includes(q));
  if (!filtered.length) { el.innerText = 'Товарів не знайдено'; return; }

  el.innerHTML = filtered.map(x => {
    const canDelete = (uid === ADMIN || (uid && x.seller_id === uid));
    const sellerLabel = x.seller_username || 'Адмін';
    return `
      <div class="card">
        ${x.image_url ? `<img src="${x.image_url}">` : ''}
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
  await sb.from('products').insert([{ title, price, description, image_url, seller_id: uid, seller_username: uname }]);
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
  selectedItem = { title, price, seller };
  document.getElementById('orderTitle').innerText = `Купівля: ${title} (${price} USDT)`;
  document.getElementById('orderModal').style.display = 'flex';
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

  const refNote = myReferrer ? `\n🎁 Реферер покупця (ID): ${myReferrer}` : '';
  currentOrderText = `🛍 Товар: ${selectedItem.title}\n` +
                     `💰 Сума до оплати: ${selectedItem.price} USDT\n` +
                     `🏷 Продавець: ${selectedItem.seller}\n` +
                     `👤 Покупець: ${uname}${refNote}\n\n` +
                     `🚚 Дані доставки:\n` +
                     `• Отримувач: ${name}\n` +
                     `• Телефон: ${phone}\n` +
                     `• Пошта: ${post}\n` +
                     `• Місто: ${city}\n` +
                     `• Відділення: ${branch}`;

  await fetch(H + `api.telegram.org/bot${BOT_TOKEN}/sendMessage`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ chat_id: ADMIN, text: `📦 НОВА ЗАЯВКА (Очікує переказ)\n\n` + currentOrderText })
  });

  btn.disabled = false;
  btn.innerText = 'Оплатити через гаранта';

  const box = document.getElementById('orderModal').querySelector('.modal-box');
  const trcBlock = WALLET_TRC20 ? `
    <div style="font-size:12px;color:#a1a1aa;margin-top:10px">USDT (TRC20):</div>
    <div class="ref-link">${WALLET_TRC20}</div>
    <button class="btn-full" onclick="copyText('${WALLET_TRC20}', 'Гаманець TRC20')">📋 Скопіювати TRC20</button>
  ` : '';

  box.innerHTML = `
    <h3 style="margin-top:0">💳 Оплата гаранту: ${selectedItem.price} USDT</h3>
    <p style="font-size:13px;color:#ccc;margin-bottom:10px">Перекажіть <b>${selectedItem.price} USDT</b> на гаманець гаранта (мережа TON) та натисніть «Я оплатив»:</p>
    <div style="font-size:12px;color:#a1a1aa">Адреса TON (для USDT / TON):</div>
    <div class="ref-link">${WALLET_TON}</div>
    <button class="btn-full" onclick="copyText('${WALLET_TON}', 'Адресу TON')">📋 Скопіювати адресу TON</button>
    ${trcBlock}
    <button class="btn-full btn-green" style="margin-top:12px" onclick="markPaid()">✅ Я оплатив</button>
    <button class="btn-full btn-red" onclick="location.reload()">Закрити</button>
  `;
}

async function markPaid() {
  await fetch(H + `api.telegram.org/bot${BOT_TOKEN}/sendMessage`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ chat_id: ADMIN, text: `✅ ПОКУПЕЦЬ НАТИСНУВ «Я ОПЛАТИВ»!\n\n` + currentOrderText })
  });
  alert('Заявку про оплату надіслано гаранту! Очікуйте підтвердження.');
  location.reload();
}

start();
