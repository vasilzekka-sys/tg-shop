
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

let sb, tg, uid = 0, uname = 'Гість', myCredits = 0, myReferrer = null, allProducts = [], allReviews = [], selectedItem = null, currentOrderId = null, inquiryCtx = null, editProdId = null, reviewSeller = { id: 0, name: '' }, activeCat = 'Усі', viewerPhotos = [], viewerIdx = 0;
let favorites = JSON.parse(localStorage.getItem('tg_shop_favs') || '[]');

function switchTab(name) {
  document.querySelectorAll('.tab').forEach(el => el.classList.remove('active'));
  document.querySelectorAll('.nav button').forEach(el => el.classList.remove('active'));
  document.getElementById('tab' + name).classList.add('active');
  document.getElementById('nav' + name).classList.add('active');
  if (name === 'Orders') loadOrders();
}

function setCat(cat, btn) {
  activeCat = cat;
  document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderProducts();
}

function toggleFav(e, id) {
  e.stopPropagation();
  if (favorites.includes(id)) {
    favorites = favorites.filter(x => x !== id);
  } else {
    favorites.push(id);
  }
  localStorage.setItem('tg_shop_favs', JSON.stringify(favorites));
  renderProducts();
}

function shareProduct(id) {
  navigator.clipboard.writeText(`${BOT_LINK}item_${id}`);
  alert('Пряме посилання на товар скопійовано!');
}

async function loadBalance() {
  if (!uid) return;
  if (uid === ADMIN) {
    myCredits = 999;
    document.getElementById('balBtn').innerText = '🪙 ∞';
    return;
  }
  const { data } = await sb.from('users_balance').select('*').eq('user_id', uid).maybeSingle();
  if (!data) {
    await sb.from('users_balance').insert([{ user_id: uid, username: uname, credits: 0 }]);
    myCredits = 0;
  } else {
    myCredits = data.credits || 0;
  }
  document.getElementById('balBtn').innerText = `🪙 ${myCredits} +`;
}

function openTopupModal() {
  document.getElementById('topupBox').innerHTML = `
    <h3 style="margin-top:0">🪙 Баланс: ${uid === ADMIN ? '∞' : myCredits} 🪙</h3>
    <p style="font-size:13px;color:#bae6fd;margin-top:0">1 публікація = <b>1 🪙</b>. Поповніть баланс, щоб виставляти товари та домовлятися з покупцями напряму або через гаранта:</p>
    <button class="btn-full" onclick="selectTopupPack(3, 0.5)">🪙 3 оголошення — 0.5 USDT</button>
    <button class="btn-full btn-green" onclick="selectTopupPack(10, 1.5)">🔥 10 оголошень — 1.5 USDT</button>
    <button class="btn-full btn-red" onclick="document.getElementById('topupModal').style.display='none'">Закрити</button>
  `;
  document.getElementById('topupModal').style.display = 'flex';
}

function selectTopupPack(credits, amount) {
  document.getElementById('topupBox').innerHTML = `
    <h3 style="margin-top:0">💳 Поповнення: +${credits} 🪙 (${amount} USDT)</h3>
    <p style="font-size:13px;color:#bae6fd;margin-bottom:8px">Перекажіть <b>${amount} USDT</b> на TON-гаманець та натисніть «Я оплатив»:</p>
    <div class="ref-link">${WALLET_TON}</div>
    <button class="btn-full" onclick="copyText('${WALLET_TON}', 'Адресу TON')">📋 Скопіювати адресу TON</button>
    <button class="btn-full btn-green" style="margin-top:10px" onclick="markTopupPaid(${credits}, ${amount})">✅ Я оплатив</button>
    <button class="btn-full btn-red" onclick="document.getElementById('topupModal').style.display='none'">Скасувати</button>
  `;
}

async function markTopupPaid(credits, amount) {
  const { data } = await sb.from('topups').insert([{ user_id: uid, username: uname, amount, credits, status: 'pending' }]).select().single();
  await sendTg(ADMIN, `🪙 ЗАЯВКА НА ПОПОВНЕННЯ #${data?.id || ''}\n👤 Користувач: ${uname} (ID ${uid})\n💰 Сума: ${amount} USDT -> +${credits} 🪙\nПідтвердіть у вкладці «📦 Угоди / P2P».`);
  alert('Заявку на поповнення надіслано! Монети з’являться на балансі після перевірки переказу.');
  document.getElementById('topupModal').style.display = 'none';
}

function openAddModal() {
  if (uid !== ADMIN && myCredits < 1) {
    alert('На балансі 0 🪙. Поповніть баланс (3 оголошення за 0.5 USDT), щоб виставити товар!');
    openTopupModal();
    return;
  }
  document.getElementById('addModal').style.display = 'flex';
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
    await loadBalance();
    await load();
    await loadOrders();

    const startParam = tg?.initDataUnsafe?.start_param || '';
    if (startParam.startsWith('item_')) {
      const targetId = Number(startParam.replace('item_', ''));
      if (targetId) setTimeout(() => openGallery(targetId), 300);
    }

    if (uid) {
      document.getElementById('refLinkText').innerText = BOT_LINK + uid;
      const { data: existing } = await sb.from('referrals').select('*').eq('user_id', uid).maybeSingle();
      if (!existing) {
        const refId = (startParam && !startParam.startsWith('item_') && Number(startParam) !== uid) ? Number(startParam) : null;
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

async function sendTg(chatId, text) {
  if (!chatId) return;
  try {
    const url = H + 'api.telegram.org' + `/bot${BOT_TOKEN}/sendMessage`;
    await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ chat_id: chatId, text })
    });
  } catch (e) {}
}

async function load() {
  const { data: revData } = await sb.from('reviews').select('*');
  allReviews = revData || [];

  const { data, error } = await sb.from('products').select('*').order('id', { ascending: false });
  const el = document.getElementById('list');
  if (error) { el.innerText = 'Помилка бази: ' + error.message; return; }
  allProducts = data || [];
  renderProducts();
}

function getSellerRating(sellerName) {
  if (!sellerName) return ' • 🆕 Новий';
  const list = allReviews.filter(r => r.seller_name === sellerName || String(r.seller_id) === String(sellerName));
  if (!list.length) return ' • 🆕 Новий';
  const avg = (list.reduce((s, r) => s + r.rating, 0) / list.length).toFixed(1);
  return ` • <span class="rating">⭐ ${avg} (${list.length})</span>`;
}

function openGallery(productId) {
  const item = allProducts.find(p => p.id === productId);
  if (!item) return;
  const photos = (item.images && item.images.length) ? item.images : (item.image_url ? [item.image_url] : []);
  viewerPhotos = photos;
  viewerIdx = 0;

  document.getElementById('viewerTitle').innerText = `${item.title} — ${item.price} USDT`;
  document.getElementById('viewerDesc').innerText = item.description || '';
  const imgEl = document.getElementById('viewerImg');
  const navEl = document.getElementById('viewerNav');

  if (photos.length) {
    imgEl.style.display = 'block';
    navEl.style.display = photos.length > 1 ? 'flex' : 'none';
    updateViewer();
  } else {
    imgEl.style.display = 'none';
    navEl.style.display = 'none';
  }

  const buyBtn = document.getElementById('viewerBuyBtn');
  if (item.is_approved !== false && !item.is_sold) {
    buyBtn.style.display = 'block';
    buyBtn.onclick = () => {
      document.getElementById('galleryModal').style.display = 'none';
      openOrder(item.id, item.title, item.price, item.seller_id || ADMIN, item.seller_username || 'Адмін');
    };
  } else {
    buyBtn.style.display = 'none';
  }

  document.getElementById('galleryModal').style.display = 'flex';
}

function stepPhoto(dir) {
  if (!viewerPhotos.length) return;
  viewerIdx = (viewerIdx + dir + viewerPhotos.length) % viewerPhotos.length;
  updateViewer();
}

function updateViewer() {
  document.getElementById('viewerImg').src = viewerPhotos[viewerIdx];
  document.getElementById('viewerCounter').innerText = `${viewerIdx + 1} / ${viewerPhotos.length}`;
}
function renderProducts() {
  const el = document.getElementById('list');
  const q = document.getElementById('searchInput').value.toLowerCase();
  const filtered = allProducts.filter(x => {
    if (x.is_sold) return false;
    if (x.is_approved === false && uid !== ADMIN && x.seller_id !== uid) return false;
    if (activeCat === 'Обране' && !favorites.includes(x.id)) return false;
    const matchText = x.title.toLowerCase().includes(q) || (x.description || '').toLowerCase().includes(q);
    const matchCat = (activeCat === 'Усі' || activeCat === 'Обране') || (x.category || 'Інше') === activeCat;
    return matchText && matchCat;
  });
  if (!filtered.length) { el.innerText = activeCat === 'Обране' ? 'Список обраного порожній' : 'Товарів не знайдено'; return; }

  el.innerHTML = filtered.map(x => {
    const canManage = (uid === ADMIN || (uid && x.seller_id === uid));
    const canApprove = (uid === ADMIN && x.is_approved === false);
    const sellerLabel = x.seller_username || 'Адмін';
    const ratingBadge = getSellerRating(sellerLabel);
    const photos = (x.images && x.images.length) ? x.images : (x.image_url ? [x.image_url] : []);
    const mainPhoto = photos[0] || '';
    const isFav = favorites.includes(x.id);
    const countBadge = photos.length > 1 ? `<span class="photo-count">📷 1/${photos.length}</span>` : '';
    const modBadge = x.is_approved === false ? `<div class="badge badge-red">⏳ На перевірці</div>` : `<div class="badge">${x.category || 'Інше'}</div>`;
    const safeTitle = x.title.replace(/'/g, "\\'");

    return `
      <div class="card">
        <div>
          ${mainPhoto ? `<div class="img-wrap" onclick="openGallery(${x.id})"><img src="${mainPhoto}"><button class="fav-btn" onclick="toggleFav(event, ${x.id})">${isFav ? '❤️' : '🤍'}</button>${countBadge}</div>` : ''}
          ${modBadge}
          <h3 class="card-title" onclick="openGallery(${x.id})">${x.title}</h3>
          <div class="card-price">${x.price} USDT</div>
          <div class="seller">${sellerLabel}${ratingBadge}</div>
          <p class="card-desc">${x.description || ''}</p>
        </div>
        <div class="card-btns">
          ${x.is_approved !== false ? `<button onclick="openOrder(${x.id}, '${safeTitle}', ${x.price}, ${x.seller_id || ADMIN}, '${sellerLabel}')">Купити через гаранта</button>` : ''}
          <div class="mini-row">
            <button class="btn-gray" onclick="openInquiry(${x.id}, '${safeTitle}', ${x.seller_id || ADMIN})">💬 Написати</button>
            <button class="btn-gray" style="max-width:42px" onclick="shareProduct(${x.id})">🔗</button>
          </div>
          ${canApprove ? `<button class="btn-green" onclick="approveProduct(${x.id})">✅ Схвалити</button>` : ''}
          ${canManage ? `<div class="mini-row"><button class="btn-gray" onclick="openEditModal(${x.id})">✏️ Змінити</button><button class="btn-red" onclick="del(${x.id})">🗑</button></div>` : ''}
        </div>
      </div>
    `;
  }).join('');
}

function openEditModal(id) {
  const item = allProducts.find(p => p.id === id);
  if (!item) return;
  editProdId = id;
  document.getElementById('editT').value = item.title;
  document.getElementById('editP').value = item.price;
  document.getElementById('editD').value = item.description || '';
  document.getElementById('editModal').style.display = 'flex';
}

async function saveEdit() {
  const title = document.getElementById('editT').value.trim();
  const price = parseFloat(document.getElementById('editP').value);
  const description = document.getElementById('editD').value.trim();
  if (!title || !price) return alert('Введи назву і ціну');
  await sb.from('products').update({ title, price, description }).eq('id', editProdId);
  document.getElementById('editModal').style.display = 'none';
  alert('Оголошення оновлено!');
  load();
}

async function approveProduct(id) {
  await sb.from('products').update({ is_approved: true }).eq('id', id);
  alert('Оголошення схвалено!');
  load();
}

async function save() {
  if (uid !== ADMIN && myCredits < 1) {
    alert('Недостатньо монет (🪙) для публікації!');
    return;
  }
  const title = document.getElementById('t').value.trim();
  const category = document.getElementById('c').value;
  const price = parseFloat(document.getElementById('p').value);
  const description = document.getElementById('d').value.trim();
  const agreed = document.getElementById('agreeRules').checked;
  const files = Array.from(document.getElementById('f').files).slice(0, 3);

  if (!title || !price) return alert('Введи назву і ціну');
  if (!agreed) return alert('Підтвердіть згоду з правилами майданчика (поставте галочку)!');

  const badWords = ['зброя', 'патрон', 'нарко', 'меф', 'шишк', 'альфа', 'амф', 'клад', 'закладк', 'порно', 'паспорт', 'документ', 'дроп', 'обнал', 'взлом', 'схема'];
  const fullText = (title + ' ' + description).toLowerCase();
  if (badWords.some(w => fullText.includes(w))) {
    return alert('🚫 Порушення правил! Публікація заборонених товарів та послуг суворо заборонена.');
  }

  document.getElementById('sBtn').innerText = 'Завантаження фото...';
  const uploadedUrls = [];
  for (let i = 0; i < files.length; i++) {
    const name = `${Date.now()}_${i}.jpg`;
    const { error } = await sb.storage.from('images').upload(name, files[i]);
    if (!error) {
      uploadedUrls.push(sb.storage.from('images').getPublicUrl(name).data.publicUrl);
    }
  }

  const image_url = uploadedUrls[0] || '';
  const autoApprove = (uid === ADMIN);
  await sb.from('products').insert([{ title, category, price, description, image_url, images: uploadedUrls, seller_id: uid, seller_username: uname, is_sold: false, is_approved: autoApprove }]);

  if (uid !== ADMIN) {
    myCredits = Math.max(0, myCredits - 1);
    await sb.from('users_balance').update({ credits: myCredits }).eq('user_id', uid);
    document.getElementById('balBtn').innerText = `🪙 ${myCredits} +`;
  }

  if (!autoApprove) {
    await sendTg(ADMIN, `🛡 НОВЕ ОГОЛОШЕННЯ НА МОДЕРАЦІЮ!\n📦 ${title} — ${price} USDT (${category})\n👤 Автор: ${uname}\nЗайдіть на вітрину, щоб схвалити або видалити.`);
    alert('Оголошення надіслано на перевірку модератору! Списано 1 🪙.');
  }

  document.getElementById('sBtn').innerText = 'Опублікувати (-1 🪙)';
  document.getElementById('addModal').style.display = 'none';
  load();
}

async function del(id) {
  if (!confirm('Видалити оголошення?')) return;
  await sb.from('products').delete().eq('id', id);
  load();
}
function openOrder(productId, title, price, sellerId, sellerName) {
  const fee = Number((0.1 + price * 0.025).toFixed(2));
  const total = Number((price + fee).toFixed(2));
  selectedItem = { productId, title, price, sellerId, sellerName, fee, total };
  document.getElementById('orderTitle').innerText = `Купівля: ${title}`;
  document.getElementById('feeInfo').innerText = `Ціна: ${price} USDT + гарант: ${fee} USDT = Разом: ${total} USDT`;
  document.getElementById('orderModal').style.display = 'flex';
}

function calcP2pFee() {
  const price = parseFloat(document.getElementById('p2pPrice').value);
  const el = document.getElementById('p2pFeeInfo');
  if (!price || price <= 0) { el.innerText = ''; return; }
  const fee = Number((0.1 + price * 0.025).toFixed(2));
  const total = Number((price + fee).toFixed(2));
  el.innerText = `Комісія гаранта: ${fee} USDT • Разом до оплати: ${total} USDT`;
}

function showPaymentModal(orderId, total) {
  const modal = document.getElementById('orderModal');
  const box = modal.querySelector('.modal-box');
  box.innerHTML = `
    <h3 style="margin-top:0">💳 Угода #${orderId}: ${total} USDT</h3>
    <p style="font-size:13px;color:#bae6fd;margin-bottom:10px">Перекажіть <b>${total} USDT</b> на гаманець гаранта та натисніть «Я оплатив»:</p>
    <div class="ref-link">${WALLET_TON}</div>
    <button class="btn-full" onclick="copyText('${WALLET_TON}', 'Адресу TON')">📋 Скопіювати адресу TON</button>
    <button class="btn-full btn-green" style="margin-top:12px" onclick="markPaid(${orderId})">✅ Я оплатив</button>
    <button class="btn-full btn-red" onclick="location.reload()">Закрити</button>
  `;
  modal.style.display = 'flex';
}

async function createP2pOrder() {
  let seller = document.getElementById('p2pSeller').value.trim();
  const title = document.getElementById('p2pTitle').value.trim();
  const price = parseFloat(document.getElementById('p2pPrice').value);
  const terms = document.getElementById('p2pTerms').value.trim();

  if (!seller || !title || !price || !terms) return alert('Заповни всі поля P2P-угоди!');
  if (!seller.startsWith('@')) seller = '@' + seller;

  const btn = document.getElementById('p2pBtn');
  btn.disabled = true;
  btn.innerText = 'Створення...';

  const fee = Number((0.1 + price * 0.025).toFixed(2));
  const total = Number((price + fee).toFixed(2));

  const { data, error } = await sb.from('orders').insert([{
    product_id: 0,
    product_title: `🤝 P2P: ${title}`,
    price,
    fee,
    total,
    seller_id: 0,
    seller_username: seller,
    buyer_id: uid,
    buyer_username: uname,
    referrer_id: myReferrer,
    delivery_info: `Умови P2P: ${terms}`,
    status: 'pending_payment'
  }]).select().single();

  btn.disabled = false;
  btn.innerText = 'Створити та оплатити';

  if (error) return alert('Помилка: ' + error.message);
  document.getElementById('p2pModal').style.display = 'none';
  currentOrderId = data.id;
  showPaymentModal(data.id, total);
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
  btn.innerText = 'Створення угоди...';

  const delivery = `${post}, ${city}, відд. ${branch} (${name}, ${phone})`;
  const { data, error } = await sb.from('orders').insert([{
    product_id: selectedItem.productId,
    product_title: selectedItem.title,
    price: selectedItem.price,
    fee: selectedItem.fee,
    total: selectedItem.total,
    seller_id: selectedItem.sellerId,
    seller_username: selectedItem.sellerName,
    buyer_id: uid,
    buyer_username: uname,
    referrer_id: myReferrer,
    delivery_info: delivery,
    status: 'pending_payment'
  }]).select().single();

  btn.disabled = false;
  btn.innerText = 'Оплатити через гаранта';

  if (error) return alert('Помилка створення угоди: ' + error.message);
  currentOrderId = data.id;
  showPaymentModal(data.id, selectedItem.total);
}

async function markPaid(orderId) {
  await sb.from('orders').update({ status: 'paid_claimed' }).eq('id', orderId);
  await sendTg(ADMIN, `💰 ПОКУПЕЦЬ НАТИСНУВ «Я ОПЛАТИВ» у угоді #${orderId}!\nПеревір гаманець і підтвердь оплату у вкладці «📦 Угоди / P2P».`);
  alert('Сповіщення надіслано гаранту! Слідкуйте за статусом у вкладці «📦 Угоди / P2P».');
  location.reload();
}

async function setPayoutWallet(orderId) {
  const wallet = prompt('Введіть ваш TON-гаманець або номер картки для отримання виплати від гаранта:');
  if (!wallet || !wallet.trim()) return;
  await sb.from('orders').update({ payout_wallet: wallet.trim(), seller_id: uid }).eq('id', orderId);
  alert('Реквізити виплати збережено!');
  loadOrders();
}
async function approveTopup(topupId, userId, addCredits) {
  if (!confirm(`Підтвердити оплату та нарахувати +${addCredits} 🪙 користувачу?`)) return;
  await sb.from('topups').update({ status: 'approved' }).eq('id', topupId);
  const { data } = await sb.from('users_balance').select('*').eq('user_id', userId).maybeSingle();
  const newBal = (data?.credits || 0) + addCredits;
  if (data) {
    await sb.from('users_balance').update({ credits: newBal }).eq('user_id', userId);
  } else {
    await sb.from('users_balance').insert([{ user_id: userId, credits: newBal }]);
  }
  await sendTg(userId, `✅ Ваш баланс поповнено на +${addCredits} 🪙! Поточний баланс: ${newBal} 🪙. Тепер ви можете публікувати оголошення у Megalodon Market.`);
  alert('Монети успішно нараховано!');
  loadOrders();
}

async function loadOrders() {
  if (uid === ADMIN) {
    const { data: topupList } = await sb.from('topups').select('*').eq('status', 'pending').order('id', { ascending: false });
    const tEl = document.getElementById('topupsAdminList');
    if (topupList && topupList.length) {
      tEl.innerHTML = topupList.map(t => `
        <div class="card order-card" style="border-color:#06b6d4">
          <div class="badge">🪙 Заявка на поповнення #${t.id}</div>
          <div style="font-size:13px;margin:4px 0">Користувач: <b>${t.username}</b> • Сума: <b>${t.amount} USDT</b> (+${t.credits} 🪙)</div>
          <button class="btn-green" onclick="approveTopup(${t.id}, ${t.user_id}, ${t.credits})">✅ Нарахувати +${t.credits} 🪙</button>
        </div>
      `).join('');
    } else {
      tEl.innerHTML = '';
    }
  }

  const { data } = await sb.from('orders').select('*').order('id', { ascending: false });
  if (!data) return;

  const isMeSeller = (o) => (o.seller_id && o.seller_id === uid) || (o.seller_username && o.seller_username.toLowerCase() === uname.toLowerCase());

  const myDone = data.filter(o => o.status === 'completed' && (o.buyer_id === uid || isMeSeller(o)));
  const vol = myDone.reduce((sum, o) => sum + Number(o.price || 0), 0);
  document.getElementById('myVolume').innerText = vol.toFixed(2);

  const myOrders = uid === ADMIN ? data : data.filter(o => o.buyer_id === uid || isMeSeller(o));
  const el = document.getElementById('ordersList');
  if (!myOrders.length) { el.innerText = 'Угод поки немає. Натисніть «🤝 + P2P Угода», щоб створити нову!'; return; }

  const statusMap = {
    pending_payment: '⏳ Очікує оплати',
    paid_claimed: '🟡 Очікує підтвердження гаранта',
    escrow_held: '🔵 Оплата в гаранта (Можна передавати)',
    disputed: '⚠️ СПІР (Гарант викликаний у чат)',
    completed: '✅ Завершено (Кошти виплачено)'
  };

  el.innerHTML = myOrders.map(o => {
    const sellerFlag = isMeSeller(o);
    const canAdminConfirm = (uid === ADMIN && (o.status === 'pending_payment' || o.status === 'paid_claimed'));
    const canBuyerComplete = ((uid === o.buyer_id || uid === ADMIN) && (o.status === 'escrow_held' || o.status === 'disputed'));
    const canDispute = ((uid === o.buyer_id || sellerFlag) && o.status === 'escrow_held');
    const canSetWallet = (sellerFlag && o.status !== 'completed');
    const badgeClass = o.status === 'disputed' ? 'badge badge-red' : 'badge';

    return `
      <div class="card order-card">
        <div class="${badgeClass}">${statusMap[o.status] || o.status}</div>
        <h3 style="margin:4px 0">Угода #${o.id}: ${o.product_title}</h3>
        <div style="font-size:13px;margin-bottom:4px">Сума: <b>${o.price} USDT</b> | З гарантом: <b>${o.total} USDT</b></div>
        <div class="seller">Продавець: ${o.seller_username} | Покупець: ${o.buyer_username}</div>
        <div style="font-size:12px;color:#7dd3fc;margin-bottom:6px">📋 ${o.delivery_info}</div>
        ${o.payout_wallet ? `<div style="font-size:12px;color:#2dd4bf;margin-bottom:8px">💳 Реквізити виплати: ${o.payout_wallet}</div>` : ''}
        <button onclick="openChat(${o.id}, '${o.product_title.replace(/'/g, "\\'")}')">💬 Чат угоди</button>
        ${canSetWallet ? `<button class="btn-gray" onclick="setPayoutWallet(${o.id})">💳 ${o.payout_wallet ? 'Змінити реквізити' : 'Реквізити виплати'}</button>` : ''}
        ${canAdminConfirm ? `<button class="btn-green" onclick="adminConfirmPay(${o.id}, ${o.product_id || 0}, ${o.seller_id || 0}, ${o.buyer_id}, '${o.product_title.replace(/'/g, "\\'")}')">💰 Підтвердити оплату</button>` : ''}
        ${canBuyerComplete ? `<button class="btn-green" onclick="buyerComplete(${o.id}, ${o.price}, ${o.referrer_id || 0}, ${o.seller_id || 0}, '${o.seller_username}', '${(o.payout_wallet || 'Не вказано — уточнити в чаті').replace(/'/g, "\\'")}')">🎉 Отримано</button>` : ''}
        ${canDispute ? `<button class="btn-red" onclick="openDispute(${o.id}, '${o.product_title.replace(/'/g, "\\'")}')">⚠️ Викликати гаранта</button>` : ''}
      </div>
    `;
  }).join('');
}

async function adminConfirmPay(orderId, productId, sellerId, buyerId, title) {
  if (!confirm('Підтвердити, що гроші прийшли на твій гаманець?')) return;
  await sb.from('orders').update({ status: 'escrow_held' }).eq('id', orderId);
  if (productId) {
    await sb.from('products').update({ is_sold: true }).eq('id', productId);
    load();
  }
  await sendTg(sellerId, `🔵 Угода #${orderId} (${title}): Гарант підтвердив оплату! Передавайте товар/канал та вкажіть реквізити виплати у вкладці «📦 Угоди / P2P».`);
  await sendTg(buyerId, `🔵 Угода #${orderId} (${title}): Гарант підтвердив вашу оплату! Очікуйте передачу від продавця.`);
  loadOrders();
}

async function openDispute(orderId, title) {
  if (!confirm('Відкрити спір та викликати гаранта в чат угоди?')) return;
  await sb.from('orders').update({ status: 'disputed' }).eq('id', orderId);
  await sendTg(ADMIN, `⚠️ УВАГА! ВІДКРИТО СПІР у угоді #${orderId} (${title})!\nЗайдіть у вкладку «📦 Угоди / P2P» -> «💬 Чат угоди».`);
  alert('Спір відкрито! Гаранта повідомлено, напишіть суть проблеми у чат угоди.');
  loadOrders();
}

async function buyerComplete(orderId, price, refId, sellerId, sellerName, payoutWallet) {
  if (!confirm('Підтвердити отримання? Після цього гарант перекаже гроші продавцю.')) return;
  await sb.from('orders').update({ status: 'completed' }).eq('id', orderId);
  const refBonus = Number((price * 0.005).toFixed(2));
  const refNote = refId ? `\n🎁 Нарахувати рефереру (ID ${refId}): ${refBonus} USDT (0.5%)` : '';
  await sendTg(ADMIN, `🎉 УГОДУ #${orderId} ЗАВЕРШЕНО!\n💵 Виплатити продавцю (${sellerName}): ${price} USDT\n💳 Реквізити виплати: ${payoutWallet}${refNote}`);
  loadOrders();

  if (sellerName && uname.toLowerCase() !== sellerName.toLowerCase()) {
    reviewSeller = { id: sellerId || 0, name: sellerName };
    document.getElementById('reviewModal').style.display = 'flex';
  } else {
    alert('Угоду завершено! Дякуємо за співпрацю.');
  }
}

async function submitReview() {
  const rating = parseInt(document.getElementById('revStars').value);
  const comment = document.getElementById('revText').value.trim();
  await sb.from('reviews').insert([{ seller_id: reviewSeller.id, seller_name: reviewSeller.name, buyer_name: uname, rating, comment }]);
  document.getElementById('reviewModal').style.display = 'none';
  alert('Дякуємо! Ваш відгук враховано у рейтингу продавця.');
  load();
}

async function openChat(orderId, title) {
  inquiryCtx = null;
  currentOrderId = orderId;
  document.getElementById('chatTitle').innerText = `💬 Чат угоди #${orderId}: ${title}`;
  document.getElementById('chatModal').style.display = 'flex';
  loadMessages();
}

async function openInquiry(productId, title, sellerId) {
  currentOrderId = null;
  inquiryCtx = { productId, title, sellerId };
  document.getElementById('chatTitle').innerText = `💬 Питання по товару: ${title}`;
  document.getElementById('chatModal').style.display = 'flex';
  loadMessages();
}

async function loadMessages() {
  const box = document.getElementById('chatBox');
  if (inquiryCtx) {
    const { data } = await sb.from('inquiries').select('*').eq('product_id', inquiryCtx.productId).order('id', { ascending: true });
    if (!data || !data.length) { box.innerHTML = 'Питань по цьому товару поки немає. Напишіть першим!'; return; }
    box.innerHTML = data.map(m => `<div class="msg"><b>${m.sender_name}:</b> ${m.text}</div>`).join('');
    box.scrollTop = box.scrollHeight;
    return;
  }

  const { data } = await sb.from('messages').select('*').eq('order_id', currentOrderId).order('id', { ascending: true });
  if (!data || !data.length) { box.innerHTML = 'Повідомлень поки немає. Напишіть першим!'; return; }
  box.innerHTML = data.map(m => `<div class="msg"><b>${m.sender_name}:</b> ${m.text}</div>`).join('');
  box.scrollTop = box.scrollHeight;
}

async function sendChatMsg() {
  const inp = document.getElementById('chatInput');
  const text = inp.value.trim();
  if (!text) return;
  const roleName = uid === ADMIN ? '🛡 Гарант' : uname;
  inp.value = '';

  if (inquiryCtx) {
    await sb.from('inquiries').insert([{
      product_id: inquiryCtx.productId,
      product_title: inquiryCtx.title,
      seller_id: inquiryCtx.sellerId,
      buyer_id: uid,
      sender_name: roleName,
      text
    }]);
    if (uid !== inquiryCtx.sellerId) {
      await sendTg(inquiryCtx.sellerId, `💬 Нове питання по вашому товару «${inquiryCtx.title}» від ${uname}:\n«${text}»\nВідповісти можна у магазині під товаром (кнопка «💬 Написати»).`);
    }
    loadMessages();
    return;
  }

  await sb.from('messages').insert([{ order_id: currentOrderId, sender_name: roleName, text }]);
  loadMessages();
}

start();
