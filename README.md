# pd-shopsindex.html
const PRODUCTS_URL = 'products.json';
let products = [];
let cart = JSON.parse(localStorage.getItem('pd_cart') || '[]');

const el = id => document.getElementById(id);
const productsWrap = document.getElementById('products');
const cartCount = el('cart-count');
const cartBtn = el('cart-btn');
const cartPanel = el('cart-panel');
const cartItemsWrap = el('cart-items');
const cartTotalEl = el('cart-total');
const searchEl = el('search');
const catFilter = el('category-filter');
const sortEl = el('sort');
const modal = el('product-modal');
const modalBody = el('modal-body');
const yearEl = el('year');

yearEl.textContent = new Date().getFullYear();

function formatPrice(p){ return '₹' + p.toLocaleString('en-IN'); }

function saveCart(){ localStorage.setItem('pd_cart', JSON.stringify(cart)); updateCartUI(); }

function updateCartUI(){
  cartCount.textContent = cart.reduce((s,i)=>s+i.qty,0);
  cartItemsWrap.innerHTML = '';
  if(cart.length===0){
    cartItemsWrap.innerHTML = '<div>कार्ट खाली है।</div>';
    cartTotalEl.textContent = formatPrice(0);
    return;
  }
  let total = 0;
  cart.forEach(item=>{
    const pr = products.find(p=>p.id===item.id);
    const row = document.createElement('div');
    row.className='cart-item';
    row.innerHTML = `
      <img src="${pr.image}" alt="${pr.title}" />
      <div style="flex:1">
        <div style="font-weight:600">${pr.title}</div>
        <div class="muted">${formatPrice(pr.price)} × ${item.qty}</div>
      </div>
      <div class="qty">
        <button class="dec" data-id="${item.id}">−</button>
        <div>${item.qty}</div>
        <button class="inc" data-id="${item.id}">+</button>
      </div>
    `;
    cartItemsWrap.appendChild(row);
    total += pr.price * item.qty;
  });
  cartTotalEl.textContent = formatPrice(total);
  Array.from(document.querySelectorAll('.dec')).forEach(b=>{
    b.addEventListener('click', e=>{
      const id = Number(e.target.dataset.id);
      const idx = cart.findIndex(c=>c.id===id);
      if(idx>-1){
        cart[idx].qty--;
        if(cart[idx].qty<=0) cart.splice(idx,1);
        saveCart();
      }
    });
  });
  Array.from(document.querySelectorAll('.inc')).forEach(b=>{
    b.addEventListener('click', e=>{
      const id = Number(e.target.dataset.id);
      const idx = cart.findIndex(c=>c.id===id);
      if(idx>-1){ cart[idx].qty++; saveCart(); }
    });
  });
}

function addToCart(id){
  const idx = cart.findIndex(c=>c.id===id);
  if(idx>-1) cart[idx].qty++;
  else cart.push({id, qty:1});
  saveCart();
}

function renderProducts(list){
  productsWrap.innerHTML = '';
  list.forEach(p=>{
    const card = document.createElement('div');
    card.className='card';
    card.innerHTML = `
      <img src="${p.image}" alt="${p.title}" />
      <h4>${p.title}</h4>
      <div class="price">${formatPrice(p.price)}</div>
      <div style="display:flex;gap:8px;margin-top:auto">
        <button class="btn view-btn" data-id="${p.id}">View</button>
        <button class="btn add-btn" data-id="${p.id}">Add to cart</button>
      </div>
    `;
    productsWrap.appendChild(card);
  });

  Array.from(document.querySelectorAll('.add-btn')).forEach(b=>{
    b.addEventListener('click', e=> addToCart(Number(e.target.dataset.id)));
  });
  Array.from(document.querySelectorAll('.view-btn')).forEach(b=>{
    b.addEventListener('click', e=> showModal(Number(e.target.dataset.id)));
  });
}

function showModal(id){
  const p = products.find(x=>x.id===id);
  modalBody.innerHTML = `
    <div style="display:flex;gap:12px;flex-wrap:wrap">
      <img src="${p.image}" style="width:280px;height:200px;object-fit:cover;border-radius:6px" alt="">
      <div style="flex:1">
        <h2>${p.title}</h2>
        <div style="margin:8px 0" class="price">${formatPrice(p.price)}</div>
        <p>${p.desc}</p>
        <div style="margin-top:12px">
          <button id="modal-add" class="btn add-btn">Add to cart</button>
        </div>
      </div>
    </div>
  `;
  modal.classList.remove('hidden');
  document.getElementById('modal-add').addEventListener('click', ()=>{
    addToCart(id);
    modal.classList.add('hidden');
  });
}

function applyFilters(){
  const q = searchEl.value.trim().toLowerCase();
  const cat = catFilter.value;
  let filtered = products.filter(p=>{
    if(q && !(p.title.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q))) return false;
    if(cat && p.category!==cat) return false;
    return true;
  });
  const sort = sortEl.value;
  if(sort==='price-asc') filtered.sort((a,b)=>a.price-b.price);
  if(sort==='price-desc') filtered.sort((a,b)=>b.price-a.price);
  renderProducts(filtered);
}

fetch(PRODUCTS_URL).then(r=>r.json()).then(data=>{
  products = data;
  const cats = Array.from(new Set(products.map(p=>p.category)));
  cats.forEach(c=> {
    const opt = document.createElement('option');
    opt.value = c; opt.textContent = c;
    catFilter.appendChild(opt);
  });
  renderProducts(products);
  updateCartUI();
}).catch(err=>{
  productsWrap.innerHTML = '<div>प्रोडक्ट लोड नहीं हुए। products.json देखें।</div>';
  console.error(err);
});

searchEl.addEventListener('input', debounce(applyFilters, 300));
catFilter.addEventListener('change', applyFilters);
sortEl.addEventListener('change', applyFilters);
cartBtn.addEventListener('click', ()=>{ cartPanel.classList.toggle('hidden'); updateCartUI(); });
el('close-cart').addEventListener('click', ()=>cartPanel.classList.add('hidden'));
el('checkout').addEventListener('click', ()=> alert('Checkout function not implemented in this demo.'));
el('modal-close').addEventListener('click', ()=>modal.classList.add('hidden'));
modal.addEventListener('click', e=>{ if(e.target===modal) modal.classList.add('hidden'); });
function debounce(fn, ms=250){ let t; return (...a)=>{ clearTimeout(t); t=setTimeout(()=>fn(...a), ms); }; }
