<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Volt Mobile | New Year Sale</title>
  <style>
    :root{font:16px system-ui,sans-serif;color:#14213d;background:#f0f4fa}
    *{box-sizing:border-box}
    body{margin:0}
    button,input,select{font:inherit;min-height:44px}
    button,select{cursor:pointer}
    button{font-weight:700}
    :focus-visible{outline:3px solid #7951e7;outline-offset:3px}
    h1,h2,h3,p{margin:0 0 .6rem}
    .wrap{width:min(1320px,calc(100% - 32px));margin:auto}
    header{background:#143cba;color:#fff}
    .bar{display:flex;align-items:center;gap:16px;padding:12px 0}
    .logo{font-size:1.35rem;font-weight:850;white-space:nowrap}
    .search{display:flex;flex:1;gap:6px}
    input,select{min-width:0;border:1px solid #aebbd0;border-radius:8px;padding:0 12px;background:#fff;color:#14213d}
    .search input{width:100%}
    .btn{border:1px solid transparent;border-radius:8px;padding:0 14px;background:#ffdf67;color:#14213d}
    .btn:hover{background:#ffcc31}
    .soft{background:#fff;border-color:#b9c6dc}
    .soft:hover,.soft[aria-pressed=true]{background:#e3ecff;color:#163ca6}
    nav{background:#102d89}
    .shortcuts,.brands,.controls,.actions{display:flex;flex-wrap:wrap;gap:8px}
    .shortcuts{padding:5px 0}
    .shortcuts button{background:transparent;color:#fff;border:0;padding:0 12px}
    .shortcuts button:hover{background:#2449ac}
    .brands{margin:16px 0}
    .brands button{flex:1;white-space:nowrap}
    .hero{padding:36px clamp(20px,6vw,76px);border-radius:14px;color:#fff;background:radial-gradient(ellipse at right,#204fd3,transparent 65%),#091633}
    .eyebrow{color:#ffdf67;font-weight:800;letter-spacing:.12em;text-transform:uppercase}
    h1{font-size:clamp(2.25rem,6vw,4.5rem);line-height:1}
    .hero .btn{margin-top:12px}
    #catalog{margin:20px 0 36px}
    .shelf{display:flex;gap:12px;flex-wrap:wrap;justify-content:space-between;align-items:center;padding:16px;background:#fff;border-radius:12px}
    .muted{color:#465771;font-size:.9rem}
    .grid{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:12px;margin-top:12px}
    article{background:#fff;border:1px solid #dce4f0;border-radius:12px;padding:10px;display:flex;flex-direction:column}
    .photo{position:relative;display:grid;place-items:center;min-height:145px;border:0;border-radius:8px;background:#edf2fc;width:100%}
    .phone{display:block;width:56px;height:104px;border:4px solid #151e35;border-radius:12px;background:linear-gradient(145deg,#152b79,#4b7ef8 48%,#d1e3ff);transform:rotate(12deg);box-shadow:-13px 8px 0 #879ac2}
    .badge{position:absolute;left:6px;top:6px;background:#ffe4e6;color:#981629;padding:4px 7px;border-radius:6px;font-size:.75rem}
    article h3{font-size:1.05rem;margin-top:10px}
    article p{margin-bottom:.5rem}
    .price{font-size:1.15rem}
    .prices{margin-top:auto}
    article>.btn{margin-top:6px;width:100%}
    dialog{width:min(500px,calc(100% - 30px));max-height:calc(100dvh - 30px);overflow:auto;border:0;border-radius:16px;padding:20px;color:#14213d}
    dialog::backdrop{background:#07132bb8}
    .dialog-head,.line{display:flex;gap:10px;align-items:center;justify-content:space-between}
    .line{padding:10px 0;border-bottom:1px solid #dce4f0;flex-wrap:wrap}
    .line button{min-width:44px}
    .notice{background:#fff4d2;color:#563600;padding:12px;border-radius:8px}
    #checkout label,#checkout input{display:block;width:100%;margin:8px 0}
    #qr{display:block;width:160px;height:auto;margin:12px 0}
    .more{text-align:center;margin:16px 0}
    footer{background:#10264f;color:#fff;padding:20px 0}
    [hidden]{display:none!important}
    @media(max-width:1050px){.grid{grid-template-columns:repeat(4,minmax(0,1fr))}}
    @media(max-width:760px){.grid{grid-template-columns:repeat(3,minmax(0,1fr))}}
    @media(max-width:560px){.bar{flex-wrap:wrap;justify-content:space-between}.search{order:3;flex-basis:100%}.grid{grid-template-columns:repeat(2,minmax(0,1fr))}}
    @media(max-width:350px){.grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
<header>
  <div class="wrap bar">
    <div class="logo">⚡ Volt Mobile</div>
    <form id="search-form" class="search" role="search">
      <input id="search" type="search" aria-label="Search mobiles" placeholder="Search phones, brands and models">
      <button class="btn">Search</button>
    </form>
    <button class="btn" id="cart-button">Cart (0)</button>
  </div>
  <nav aria-label="Shop shortcuts">
    <div class="wrap shortcuts">
      <button data-quick="all">All mobiles</button>
      <button data-quick="sale">Sale deals</button>
      <button data-quick="budget">Under ₹20,000</button>
      <button data-quick="premium">Premium phones</button>
    </div>
  </nav>
</header>

<main class="wrap">
  <div id="brands" class="brands" role="group" aria-label="Shop by brand"></div>
  <section class="hero" aria-labelledby="sale-title">
    <p class="eyebrow">New Year Sale</p>
    <h1 id="sale-title">Big Mobile Sale</h1>
    <p id="hero-copy"></p>
    <button class="btn" data-quick="sale">Shop sale deals →</button>
  </section>

  <section id="catalog" tabindex="-1" aria-labelledby="catalog-title">
    <div class="shelf">
      <div>
        <h2 id="catalog-title">Deals on Smartphones</h2>
        <p id="count" class="muted" aria-live="polite"></p>
      </div>
      <div class="controls">
        <select id="budget" aria-label="Price range">
          <option value="all">Any price</option>
          <option value="budget">Under ₹20,000</option>
          <option value="premium">₹50,000 and above</option>
        </select>
        <select id="sort" aria-label="Sort phones">
          <option value="featured">Featured</option>
          <option value="sale">Biggest discounts</option>
          <option value="low">Price: low to high</option>
          <option value="high">Price: high to low</option>
        </select>
        <button class="btn soft" data-quick="all">Reset</button>
      </div>
    </div>
    <div class="grid" id="products"></div>
    <div class="more"><button class="btn soft" id="more">Show more phones</button></div>
  </section>
</main>

<footer><div class="wrap">Volt Mobile · Demo storefront</div></footer>

<dialog id="modal" aria-labelledby="modal-title">
  <div class="dialog-head">
    <h2 id="modal-title" tabindex="-1"></h2>
    <form method="dialog"><button class="btn soft" aria-label="Close dialog">✕</button></form>
  </div>
  <div id="modal-body"></div>
</dialog>

<script>
  // [Model, Storage GB, Sale price in ₹, Original price in ₹]
  const INVENTORY = {
    Apple: [
      ['iPhone 16',128,64999,79900], ['iPhone 16 Plus',128,72999,89900],
      ['iPhone 16 Pro',256,108999,129900], ['iPhone 16e',128,48999,59900],
      ['iPhone 15',128,51999,69900], ['iPhone 15 Plus',128,61999,79900],
      ['iPhone 15 Pro',256,93999,109900], ['iPhone 14',128,42999,59900],
      ['iPhone 14 Plus',128,47999,69900], ['iPhone 13',128,35999,49900]
    ],
    Samsung: [
      ['Galaxy S25 Ultra',256,104999,129999], ['Galaxy S25',256,67999,80999],
      ['Galaxy S25+',256,83999,99999], ['Galaxy S24',128,44999,64999],
      ['Galaxy S24 FE',128,32999,54999], ['Galaxy A56',128,34999,41999],
      ['Galaxy A36',128,27999,33999], ['Galaxy A26',128,21999,26999],
      ['Galaxy M36',128,15999,19999], ['Galaxy F16',128,11999,14999]
    ],
    OnePlus: [
      ['OnePlus 13R',256,36999,42999], ['OnePlus 13',256,59999,69999],
      ['OnePlus 12',256,47999,64999], ['OnePlus 12R',128,28999,39999],
      ['Nord 5',256,30999,34999], ['Nord CE5',128,22999,26999],
      ['Nord 4',128,25999,32999], ['Nord CE4',128,19999,24999],
      ['Nord CE4 Lite',128,15999,20999], ['Nord 3',128,20999,33999]
    ],
    Google: [
      ['Pixel 9',256,54999,79999], ['Pixel 9 Pro',256,84999,109999],
      ['Pixel 9 Pro XL',256,94999,124999], ['Pixel 9a',256,36999,49999],
      ['Pixel 8',128,33999,75999], ['Pixel 8 Pro',128,51999,89999],
      ['Pixel 8a',128,27999,41999], ['Pixel 7',128,22999,38999],
      ['Pixel 7 Pro',128,31999,50999], ['Pixel 7a',128,19999,30999]
    ],
    Xiaomi: [
      ['Xiaomi 15',512,54999,64999], ['Xiaomi 15 Ultra',512,94999,109999],
      ['Xiaomi 14',512,45999,59999], ['Xiaomi 14 Civi',256,29999,42999],
      ['Redmi Note 14 Pro+',256,27999,34999], ['Redmi Note 14 Pro',128,20999,26999],
      ['Redmi Note 14',128,15999,19999], ['Redmi Note 13',128,12499,17999],
      ['Redmi 14C',128,8499,10999], ['Redmi 13',128,10999,14999]
    ]
  };

  const $ = id => document.getElementById(id);
  const brands = Object.keys(INVENTORY);
  const products = Array.from({length: 10}, (_, i) => brands.map((brand, j) => {
    const [name, storage, price, original] = INVENTORY[brand][i];
    return {id: i * brands.length + j, brand, name, storage, price, original};
  })).flat();
  const cart = new Map();
  const currency = new Intl.NumberFormat('en-IN', {
    style: 'currency', currency: 'INR', maximumFractionDigits: 0
  });
  const money = n => currency.format(n);
  const discount = p => p.original > p.price
    ? Math.floor(100 * (1 - p.price / p.original)) : 0;
  const escape = text => String(text).replace(/[&<>"']/g, c => ({
    '&':'&amp;', '<':'&lt;', '>':'&gt;', '"':'&quot;', "'":'&#39;'
  })[c]);
  let brand = 'All';
  let limit = 10;

  $('hero-copy').textContent =
    `${products.length} smartphones · Up to ${Math.max(...products.map(discount))}% off sample prices`;
  $('brands').innerHTML = ['All', ...brands].map(b =>
    `<button class="btn soft" data-brand="${escape(b)}">${escape(b === 'All' ? 'All brands' : b)}</button>`
  ).join('');

  function render() {
    const words = $('search').value.toLowerCase().trim().split(/\s+/);
    const budget = $('budget').value;
    const sort = $('sort').value;
    const filtered = products.filter(p =>
      (brand === 'All' || p.brand === brand) &&
      (budget !== 'budget' || p.price < 20000) &&
      (budget !== 'premium' || p.price >= 50000) &&
      words.every(w => `${p.brand} ${p.name} ${p.storage} GB`.toLowerCase().includes(w))
    );
    if (sort === 'low') filtered.sort((a,b) => a.price - b.price);
    if (sort === 'high') filtered.sort((a,b) => b.price - a.price);
    if (sort === 'sale') filtered.sort((a,b) => discount(b) - discount(a));

    $('count').textContent = `Showing ${Math.min(limit, filtered.length)} of ${filtered.length} phones · Sample prices`;
    $('more').hidden = limit >= filtered.length;
    $('brands').querySelectorAll('button').forEach(button =>
      button.setAttribute('aria-pressed', String(button.dataset.brand === brand))
    );
    $('products').innerHTML = filtered.slice(0, limit).map(p => `
      <article>
        <button class="photo" data-detail="${p.id}" aria-label="View ${escape(p.name)} details">
          <span class="phone" aria-hidden="true"></span>
          ${discount(p) ? `<span class="badge">${discount(p)}% OFF</span>` : ''}
        </button>
        <h3>${escape(p.name)}</h3>
        <p class="muted">${escape(p.brand)} · ${p.storage} GB</p>
        <p class="prices"><strong class="price">${money(p.price)}</strong>
          ${p.original > p.price ? `<s class="muted">${money(p.original)}</s>` : ''}</p>
        <button class="btn" data-add="${p.id}" aria-label="Add ${escape(p.name)} to cart">
          ${cart.has(p.id) ? `In cart (${cart.get(p.id)}) · Add` : 'Add to cart'}
        </button>
      </article>
    `).join('') || '<p>No matching phones. Try another search or reset the filters.</p>';
    $('cart-button').textContent = `Cart (${[...cart.values()].reduce((a,b) => a + b, 0)})`;
  }

  function browse(action = 'all', nextBrand = 'All') {
    brand = nextBrand;
    $('search').value = '';
    $('budget').value = ['budget','premium'].includes(action) ? action : 'all';
    $('sort').value = action === 'sale' ? 'sale' : 'featured';
    limit = 10;
    render();
    $('catalog').focus();
  }

  function changeQuantity(id, delta) {
    const next = (cart.get(id) || 0) + delta;
    if (next > 0) cart.set(id, next);
    else cart.delete(id);
    render();
  }

  function total() {
    return products.reduce((sum,p) => sum + p.price * (cart.get(p.id) || 0), 0);
  }

  function show(title, html) {
    $('modal-title').textContent = title;
    $('modal-body').innerHTML = html;
    if (!$('modal').open) $('modal').showModal();
    $('modal-title').focus();
  }

  function showCart() {
    const items = products.filter(p => cart.has(p.id));
    if (!items.length) return show('Your cart', '<p>Your cart is empty.</p>');
    show('Your cart', items.map(p => `
      <div class="line">
        <div><strong>${escape(p.name)}</strong><br>${money(p.price * cart.get(p.id))}</div>
        <div class="actions">
          <button class="btn soft" data-qty="${p.id}" data-delta="-1" aria-label="Remove one ${escape(p.name)}">−</button>
          <span>${cart.get(p.id)}</span>
          <button class="btn soft" data-qty="${p.id}" data-delta="1" aria-label="Add one ${escape(p.name)}">+</button>
        </div>
      </div>
    `).join('') + `<div class="line"><strong>Subtotal: ${money(total())}</strong>
      <button class="btn" id="open-checkout">Checkout →</button></div>`);
  }

  function checkout() {
    if (!cart.size) return showCart();
    show('QR checkout', `
      <p class="notice">Demo only. Do not send money or enter a real UTR. No order is saved.</p>
      <img id="qr" alt="Shop QR preview — do not pay in demo mode" hidden>
      <p id="qr-status" class="muted">QR preview unavailable. Add payment-qr.jpg to the repository.</p>
      <p><strong>Total: ${money(total())}</strong></p>
      <form id="checkout">
        <label for="utr">Demo payment reference (UTR)</label>
        <input id="utr" required inputmode="numeric" pattern="[0-9]{12}" maxlength="12"
               autocomplete="off" placeholder="123456789012" aria-describedby="utr-hint">
        <p id="utr-hint" class="muted">Use a sample 12-digit UTR.</p>
        <button class="btn">Submit demo order</button>
      </form>
    `);
    const qr = $('qr');
    qr.onload = () => { qr.hidden = false; $('qr-status').hidden = true; };
    qr.src = './payment-qr.jpg';
    $('checkout').addEventListener('submit', event => {
      event.preventDefault();
      if (!cart.size) return;
      const amount = total();
      const ref = `DEMO-${Date.now().toString(36).toUpperCase()}`;
      cart.clear();
      render();
      show('Demo order submitted', `
        <p><strong>Payment verification pending</strong></p>
        <p>${ref} · ${money(amount)}</p>
        <p class="muted">On-screen confirmation only. No real order or payment was recorded.</p>
      `);
    });
  }

  $('search-form').addEventListener('submit', event => {
    event.preventDefault();
    $('catalog').focus();
  });
  $('search').addEventListener('input', () => { limit = 10; render(); });
  for (const id of ['budget','sort']) {
    $(id).addEventListener('change', () => { limit = 10; render(); });
  }
  $('more').addEventListener('click', () => { limit += 10; render(); });
  $('cart-button').addEventListener('click', showCart);

  document.addEventListener('click', event => {
    const button = event.target.closest('button');
    if (!button) return;
    const {quick, brand: nextBrand, detail, add, qty, delta} = button.dataset;
    if (quick) browse(quick);
    if (nextBrand) browse('all', nextBrand);
    if (add !== undefined) {
      changeQuantity(Number(add), 1);
      if ($('modal').open) showCart();
      else $('products').querySelector(`[data-add="${Number(add)}"]`)?.focus();
    }
    if (qty !== undefined) {
      changeQuantity(Number(qty), Number(delta));
      showCart();
      $('modal-body').querySelector(`[data-qty="${Number(qty)}"][data-delta="${Number(delta)}"]`)?.focus();
    }
    if (detail !== undefined) {
      const p = products.find(p => p.id === Number(detail));
      if (!p) return;
      show(p.name, `<p>${escape(p.brand)} · ${p.storage} GB storage</p>
        <p><strong>${money(p.price)}</strong> · Sample sale price</p>
        <button class="btn" data-add="${p.id}">Add to cart</button>`);
    }
    if (button.id === 'open-checkout') checkout();
  });

  render();
</script>
</body>
</html>
