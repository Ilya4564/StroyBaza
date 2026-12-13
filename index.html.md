<!DOCTYPE html>  
<html lang="ru">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Стройбаза — Магазин стройматериалов</title>  
<style>  
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }  
  body { background-color: #f1f5f9; background-image: radial-gradient(at 100% 0%, rgba(245, 158, 11, 0.12) 0px, transparent 50%); color: #0f172a; padding-bottom: 30px; }  
  header { background: #ffffff; padding: 12px 14px; box-shadow: 0 4px 16px rgba(15, 23, 42, 0.08); position: sticky; top: 0; z-index: 100; border-bottom: 2px solid #e2e8f0; }  
  .top-bar { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 10px; }  
  .brand { display: flex; align-items: center; gap: 8px; font-size: 18px; font-weight: 800; color: #0f172a; flex-shrink: 0; }  
  .brand-icon { width: 34px; height: 34px; background: linear-gradient(135deg, #1e293b, #0f172a); color: #f59e0b; border-radius: 9px; display: flex; align-items: center; justify-content: center; font-size: 18px; box-shadow: 0 3px 0 #f59e0b; }  
  .header-right { display: flex; align-items: center; gap: 8px; }  
  .phones { text-align: right; font-size: 12.5px; line-height: 1.35; }  
  .phones a { display: block; color: #0f172a; font-weight: 700; text-decoration: none; white-space: nowrap; }  
  .call-link { color: #d97706 !important; text-decoration: underline !important; font-size: 11.5px; font-weight: 700; cursor: pointer; margin-top: 2px; white-space: nowrap; }  
  .dots-btn { width: 38px; height: 38px; flex-shrink: 0; background: linear-gradient(180deg, #334155, #1e293b); color: #f59e0b; border: none; border-radius: 9px; font-size: 20px; font-weight: bold; cursor: pointer; box-shadow: 0 3px 0 #0f172a; display: flex; align-items: center; justify-content: center; }  
  .top-actions { display: grid; grid-template-columns: 1fr 1.2fr 1fr; gap: 8px; margin-bottom: 10px; }  
  .t-btn { padding: 9px 6px; border-radius: 8px; font-weight: 700; font-size: 13px; text-align: center; cursor: pointer; border: 1px solid #cbd5e1; background: #f8fafc; color: #1e293b; }  
  .t-btn.accent { background: linear-gradient(180deg, #f59e0b, #d97706); color: #0f172a; border-color: #b45309; }  
  .t-btn.cart-btn { background: #1e293b; color: #fff; border-color: #0f172a; }  
  .dropdown-menu { display: none; background: #1e293b; border-radius: 10px; overflow: hidden; margin-bottom: 10px; box-shadow: 0 10px 25px rgba(15,23,42,0.25); }  
  .dropdown-menu.open { display: block; }  
  .dropdown-menu a { display: block; color: #f8fafc; text-align: center; padding: 13px; font-size: 15px; font-weight: 600; text-decoration: none; border-bottom: 1px solid rgba(255,255,255,0.08); cursor: pointer; }  
  .dropdown-menu a:hover, .dropdown-menu a.active { background: #f59e0b; color: #0f172a; font-weight: 700; }  
  .search-wrap { position: relative; }  
  .search-wrap input { width: 100%; padding: 10px 36px 10px 12px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 14px; outline: none; background: #f8fafc; }  
  .search-icon { position: absolute; right: 12px; top: 50%; transform: translateY(-50%); color: #64748b; }  
  .btn-3d { background: linear-gradient(180deg, #fbbf24, #f59e0b); color: #0f172a; border: none; padding: 11px 18px; font-size: 14px; font-weight: 800; border-radius: 10px; cursor: pointer; box-shadow: 0 4px 0 #b45309; transition: 0.1s; display: inline-block; text-align: center; }  
  .btn-3d:active { transform: translateY(3px); box-shadow: 0 1px 0 #b45309; }  
  main { max-width: 900px; margin: 16px auto; padding: 0 14px; }  
  .page { display: none; }  
  .page.active { display: block; }  
  .hero-banner { background: linear-gradient(135deg, #0f172a 0%, #1e293b 65%, #065f46 130%); color: #fff; border-radius: 16px; padding: 36px 22px; margin-bottom: 20px; box-shadow: 0 12px 28px rgba(15,23,42,0.18); border-left: 5px solid #f59e0b; }  
  .hero-banner h1 { font-size: 25px; font-weight: 800; margin-bottom: 10px; }  
  .hero-banner p { font-size: 14px; color: #cbd5e1; margin-bottom: 18px; }  
  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 14px; }  
  .card { background: #fff; border-radius: 12px; padding: 16px; box-shadow: 0 3px 10px rgba(15,23,42,0.05); border: 1px solid #e2e8f0; display: flex; flex-direction: column; justify-content: space-between; }  
  .card h3 { font-size: 17px; margin-bottom: 6px; color: #0f172a; }  
  .card p { font-size: 13px; color: #64748b; margin-bottom: 12px; }  
  .price { font-size: 19px; font-weight: 800; color: #059669; margin-bottom: 12px; }  
  .cart-item { display: flex; justify-content: space-between; align-items: center; padding: 12px 0; border-bottom: 1px solid #e2e8f0; gap: 10px; }  
  .qty-box { display: flex; align-items: center; gap: 8px; }  
  .qty-btn { width: 28px; height: 28px; border-radius: 6px; border: 1px solid #cbd5e1; background: #f8fafc; font-weight: bold; cursor: pointer; }  
  .total-box { background: #f8fafc; padding: 16px; border-radius: 12px; margin-top: 16px; border: 1px solid #cbd5e1; }  
  .dark-footer { background: #0f172a; color: #cbd5e1; padding: 26px 18px; border-radius: 16px; margin-top: 24px; border-top: 4px solid #f59e0b; }  
  .dark-footer h3 { color: #f59e0b; font-size: 17px; margin-bottom: 12px; }  
  .dark-footer a { color: #fff; font-size: 18px; font-weight: 800; text-decoration: none; display: block; margin-bottom: 6px; }  
  .dark-footer .label { color: #94a3b8; font-size: 13px; margin-top: 12px; }  
  .footer-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 20px; padding-top: 20px; border-top: 1px solid #1e293b; font-size: 14px; }  
  .footer-cols li { list-style: none; margin-bottom: 8px; color: #e2e8f0; cursor: pointer; }  
  .modal { display: none; position: fixed; inset: 0; background: rgba(15,23,42,0.7); backdrop-filter: blur(3px); justify-content: center; align-items: center; z-index: 300; }  
  .modal.open { display: flex; }  
  .modal-box { background: #fff; padding: 24px; border-radius: 14px; width: 90%; max-width: 380px; position: relative; }  
  .close { position: absolute; top: 10px; right: 14px; font-size: 24px; cursor: pointer; color: #64748b; }  
  .field { margin-bottom: 12px; }  
  .field label { display: block; font-size: 13px; font-weight: 700; margin-bottom: 4px; }  
  .field input { width: 100%; padding: 10px; border: 1px solid #cbd5e1; border-radius: 8px; }  
</style>  
</head>  
<body>  
<header>  
  <div class="top-bar">  
    <div class="brand">  
      <div class="brand-icon">🏗️</div>  
      <span>Стройбаза</span>  
    </div>  
    <div class="header-right">  
      <div class="phones">  
        <a href="tel:+79108885811">8 910 888-58-11</a>  
        <a href="tel:+79040682803">8 904 068-28-03</a>  
        <span class="call-link" onclick="openModal()">Заказать звонок</span>  
      </div>  
      <button class="dots-btn" onclick="toggleMenu()" title="Меню">⋮</button>  
    </div>  
  </div>  
  <div class="top-actions">  
    <button class="t-btn" onclick="showTab('catalog')">Каталог</button>  
    <button class="t-btn cart-btn" onclick="showTab('cart')">🛒 Корзина (<span id="cartCount">0</span>)</button>  
    <button class="t-btn accent" onclick="openModal()">Звонок</button>  
  </div>  
  <nav id="dropMenu" class="dropdown-menu">  
    <a class="nav-link active" onclick="showTab('home', this)">Главная</a>  
    <a class="nav-link" onclick="showTab('catalog', this)">Каталог</a>  
    <a class="nav-link" onclick="showTab('cart', this)">Корзина</a>  
    <a class="nav-link" onclick="showTab('delivery', this)">Доставка и разгрузка</a>  
    <a class="nav-link" onclick="showTab('contacts', this)">Контакты и о магазине</a>  
  </nav>  
  <div class="search-wrap">  
    <input type="text" id="search" onkeyup="searchItems()" placeholder="Поиск по товарам">  
    <span class="search-icon">🔍</span>  
  </div>  
</header>  
  
<main>  
  <div id="home" class="page active">  
    <div class="hero-banner">  
      <h1>Кольца ЖБИ и стройматериалы</h1>  
      <p>Добавляйте нужные товары в корзину, чтобы сразу узнать примерную стоимость заказа.</p>  
      <button class="btn-3d" onclick="showTab('catalog')">Выбрать товары</button>  
    </div>  
    <div class="grid">  
      <div class="card"><h3>🧱 Кирпич и блоки</h3><p>Кладочные материалы и цемент М500.</p><button class="btn-3d" onclick="showTab('catalog')">В каталог</button></div>  
      <div class="card"><h3>🛢️ Кольца ЖБИ</h3><p>Колодезные кольца, крышки и днища.</p><button class="btn-3d" onclick="showTab('catalog')">В каталог</button></div>  
      <div class="card"><h3>🪵 Утеплитель и дерево</h3><p>Минвата, доска обрезная, фанера.</p><button class="btn-3d" onclick="showTab('catalog')">В каталог</button></div>  
    </div>  
  </div>  
  
  <div id="catalog" class="page">  
    <h2 style="margin-bottom: 14px;">Каталог товаров</h2>  
    <div class="grid" id="productGrid">  
      <div class="card"><div><h3>Цемент М500 (50 кг)</h3><p>Высокопрочный портландцемент.</p></div><div><div class="price">450 ₽</div><button class="btn-3d" style="width:100%" onclick="addToCart('Цемент М500 (50 кг)', 450, this)">В корзину</button></div></div>  
      <div class="card"><div><h3>Кольцо ЖБИ КС 10-9</h3><p>Железобетонное стеновое кольцо.</p></div><div><div class="price">3 200 ₽</div><button class="btn-3d" style="width:100%" onclick="addToCart('Кольцо ЖБИ КС 10-9', 3200, this)">В корзину</button></div></div>  
      <div class="card"><div><h3>Кирпич облицовочный</h3><p>Керамический красный, 1 шт.</p></div><div><div class="price">28 ₽</div><button class="btn-3d" style="width:100%" onclick="addToCart('Кирпич облицовочный', 28, this)">В корзину</button></div></div>  
      <div class="card"><div><h3>Утеплитель минвата</h3><p>Плиты 50 мм, упаковка 6 кв.м.</p></div><div><div class="price">1 150 ₽</div><button class="btn-3d" style="width:100%" onclick="addToCart('Утеплитель минвата', 1150, this)">В корзину</button></div></div>  
      <div class="card"><div><h3>Гипсокартон ГКЛВ</h3><p>Влагостойкий лист 12.5 мм.</p></div><div><div class="price">520 ₽</div><button class="btn-3d" style="width:100%" onclick="addToCart('Гипсокартон ГКЛВ', 520, this)">В корзину</button></div></div>  
      <div class="card"><div><h3>Линолеум бытовой (1 м²)</h3><p>Износостойкий, ширина 3 м.</p></div><div><div class="price">690 ₽</div><button class="btn-3d" style="width:100%" onclick="addToCart('Линолеум бытовой (1 м²)', 690, this)">В корзину</button></div></div>  
    </div>  
  </div>  
  <div id="cart" class="page card">  
    <h2 style="margin-bottom: 12px;">🛒 Ваша корзина</h2>  
    <div id="cartItems"><p style="color:#64748b;">Корзина пока пуста. Выберите товары в каталоге.</p></div>  
    <div class="total-box" id="cartSummary" style="display:none;">  
      <div style="font-size: 18px; font-weight: 800; margin-bottom: 6px;">Примерная сумма: <span id="cartTotal" style="color:#059669;">0</span> ₽</div>  
      <p style="font-size: 12.5px; color: #64748b; margin-bottom: 14px;">* Точная стоимость с учетом доставки и разгрузки уточняется менеджером при звонке.</p>  
      <button class="btn-3d" style="width:100%;" onclick="openModal()">Заказать обратный звонок по заказу</button>  
    </div>  
  </div>  
  
  <div id="delivery" class="page card">  
    <h2 style="margin-bottom: 10px;">Доставка и разгрузка</h2>  
    <p style="font-size: 15px; color: #334155;">Осуществляем доставку стройматериалов и колец ЖБИ манипулятором или грузовым транспортом. Стоимость уточняйте при звонке.</p>  
    <br><button class="btn-3d" onclick="openModal()">Заказать звонок для расчета</button>  
  </div>  
  
  <div id="contacts" class="page card">  
    <h2 style="margin-bottom: 12px;">Контакты магазина</h2>  
    <p style="font-size: 16px; color: #0f172a;">📍 <b>Адрес:</b> ул. Пролетарская, д. 1Г</p>  
    <p style="font-size: 16px; color: #0f172a;">📞 <b>Телефоны:</b> 8 (910) 888-58-11, 8 (904) 068-28-03</p>  
    <p style="font-size: 16px; color: #0f172a;">🕒 <b>Режим работы:</b> Пн–Пт 8:00–18:00, Сб–Вс 8:00–16:00</p>  
    <br><button class="btn-3d" onclick="openModal()">Заказать обратный звонок</button>  
  </div>  
  
  <footer class="dark-footer">  
    <h3>Контакты</h3>  
    <a href="tel:+79108885811">8 910 888-58-11</a>  
    <a href="tel:+79040682803">8 904 068-28-03</a>  
    <div class="label">Адрес</div>  
    <div>ул. Пролетарская, 1Г</div>  
    <div class="label">Часы работы</div>  
    <div>Пн–Пт 8:00–18:00<br>Сб–Вс 8:00–16:00</div>  
    <div class="footer-cols">  
      <div><h3>Каталог</h3><ul><li onclick="showTab('catalog')">Керамическая плитка</li><li onclick="showTab('catalog')">Линолеум</li><li onclick="showTab('catalog')">Утеплитель</li><li onclick="showTab('catalog')">Кольца ЖБИ</li></ul></div>  
      <div><h3>Покупателям</h3><ul><li onclick="showTab('delivery')">Доставка и разгрузка</li><li onclick="showTab('contacts')">О магазине</li><li onclick="showTab('cart')">Корзина</li></ul></div>  
    </div>  
  </footer>  
</main>  
  
<div id="modal" class="modal" onclick="if(event.target===this) closeModal()">  
  <div class="modal-box">  
    <span class="close" onclick="closeModal()">&times;</span>  
    <h2 style="margin-bottom: 10px; font-size: 20px;">Заказать обратный звонок</h2>  
    <p id="modalOrderInfo" style="font-size: 13px; color: #059669; font-weight: 700; margin-bottom: 12px;"></p>  
    <form onsubmit="sendForm(event)">  
      <div class="field"><label>Имя *</label><input type="text" id="fname" required placeholder="Введите имя"></div>  
      <div class="field"><label>Фамилия *</label><input type="text" id="lname" required placeholder="Введите фамилию"></div>  
      <div class="field"><label>Телефон *</label><input type="tel" id="phone" required placeholder="8 900 000-00-00"></div>  
      <button type="submit" class="btn-3d" style="width: 100%; margin-top: 6px;">Заказать обратный звонок</button>  
    </form>  
  </div>  
</div>  
  
<script>  
  let cart = [];  
  function toggleMenu() { document.getElementById('dropMenu').classList.toggle('open'); }  
  function showTab(id, el) {  
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));  
    document.querySelectorAll('.nav-link').forEach(a => a.classList.remove('active'));  
    document.getElementById(id).classList.add('active');  
    if (el) el.classList.add('active');  
    document.getElementById('dropMenu').classList.remove('open');  
    window.scrollTo({ top: 0, behavior: 'smooth' });  
  }  
  function searchItems() {  
    const val = document.getElementById('search').value.toLowerCase();  
    if (val.length > 0) showTab('catalog');  
    document.querySelectorAll('#productGrid .card').forEach(card => {  
      card.style.display = card.querySelector('h3').textContent.toLowerCase().includes(val) ? 'flex' : 'none';  
    });  
  }  
  function addToCart(name, price, btn) {  
    const found = cart.find(item => item.name === name);  
    if (found) { found.qty++; } else { cart.push({ name, price, qty: 1 }); }  
    updateCart();  
    const oldText = btn.textContent;  
    btn.textContent = '✓ Добавлено';  
    setTimeout(() => btn.textContent = oldText, 800);  
  }  
  function changeQty(index, delta) {  
    cart[index].qty += delta;  
    if (cart[index].qty <= 0) cart.splice(index, 1);  
    updateCart();  
  }  
  function updateCart() {  
    const list = document.getElementById('cartItems');  
    const summary = document.getElementById('cartSummary');  
    let total = 0, count = 0;  
    cart.forEach(i => { total += i.price * i.qty; count += i.qty; });  
    document.getElementById('cartCount').textContent = count;  
    if (cart.length === 0) {  
      list.innerHTML = '<p style="color:#64748b;">Корзина пока пуста. Выберите товары в каталоге.</p>';  
      summary.style.display = 'none';  
      return;  
    }  
    summary.style.display = 'block';  
    document.getElementById('cartTotal').textContent = total.toLocaleString('ru-RU');  
    list.innerHTML = '';  
    cart.forEach((item, idx) => {  
      list.innerHTML += '<div class="cart-item"><div><b>' + item.name + '</b><br><span style="font-size:13px;color:#64748b;">' + item.price + ' ₽ × ' + item.qty + ' = <b>' + (item.price * item.qty) + ' ₽</b></span></div><div class="qty-box"><button class="qty-btn" onclick="changeQty(' + idx + ',-1)">-</button><b>' + item.qty + '</b><button class="qty-btn" onclick="changeQty(' + idx + ',1)">&#43;</button></div></div>';  
    });  
  }  
  function openModal() {  
    const info = document.getElementById('modalOrderInfo');  
    const total = cart.reduce((s, i) => s + i.price * i.qty, 0);  
    info.textContent = cart.length > 0 ? 'В корзине товаров на примерную сумму: ' + total.toLocaleString('ru-RU') + ' ₽' : '';  
    document.getElementById('modal').classList.add('open');  
  }  
  function closeModal() { document.getElementById('modal').classList.remove('open'); }  
  function sendForm(e) {  
    e.preventDefault();  
    const total = cart.reduce((s, i) => s + i.price * i.qty, 0);  
    const orderText = cart.length > 0 ? '\nПримерная сумма заказа: ' + total.toLocaleString('ru-RU') + ' ₽.' : '';  
    alert('Спасибо, ' + document.getElementById('fname').value + ' ' + document.getElementById('lname').value + '! Мы скоро перезвоним на ' + document.getElementById('phone').value + orderText);  
    e.target.reset();  
    closeModal();  
  }  
</script>  
</body>  
</html>  
