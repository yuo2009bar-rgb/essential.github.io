# essential.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>essential.iq – Hoodies</title>
<style>
  :root{--bg:#fff;--ink:#111;--muted:#777;--line:#e6e6e6;--tile:#f2f1ee}
  @media (prefers-color-scheme: dark){:root{--bg:#0d0d0d;--ink:#f3f3f3;--muted:#9a9a9a;--line:#262626;--tile:#1a1a1a}}
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:"Helvetica Neue",Arial,sans-serif;background:var(--bg);color:var(--ink);line-height:1.5}
  a{color:inherit;text-decoration:none}
  header{position:sticky;top:0;z-index:10;background:var(--bg);border-bottom:1px solid var(--line);
    display:grid;grid-template-columns:1fr auto 1fr;align-items:center;padding:16px 24px}
  .logo{font-weight:800;font-size:1.35rem;letter-spacing:.04em;text-align:center}
  nav{display:flex;gap:22px;font-size:.9rem}
  nav a:hover,nav a.active{text-decoration:underline;text-underline-offset:6px}
  .cart{justify-self:end;background:none;border:0;color:inherit;font:inherit;cursor:pointer}
  .hero{padding:12vh 24px 8vh;text-align:center}
  .hero h1{font-size:clamp(2.6rem,10vw,7rem);font-weight:800;letter-spacing:-.02em;line-height:1}
  .hero p{margin-top:16px;color:var(--muted)}
  .hero a{display:inline-block;margin-top:28px;padding:14px 34px;background:var(--ink);color:var(--bg);font-size:.9rem}
  .filters{display:flex;gap:10px;flex-wrap:wrap;padding:0 24px 20px;max-width:1200px;margin:auto}
  .filters button{border:1px solid var(--line);background:none;color:inherit;padding:8px 16px;font:inherit;font-size:.85rem;cursor:pointer}
  .filters button.on{background:var(--ink);color:var(--bg);border-color:var(--ink)}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:20px;padding:0 24px 60px;max-width:1200px;margin:auto}
  .tile{aspect-ratio:4/5;background:var(--tile);display:grid;place-items:center;position:relative}
  .tile svg{width:62%;fill:var(--c)}
  .name{margin-top:10px;display:flex;justify-content:space-between;font-size:.95rem}
  .sub{color:var(--muted);font-size:.85rem}
  .add{margin-top:8px;width:100%;padding:10px;border:1px solid var(--ink);background:none;color:inherit;font:inherit;cursor:pointer}
  .add:hover{background:var(--ink);color:var(--bg)}
  footer{border-top:1px solid var(--line);padding:32px 24px;text-align:center;color:var(--muted);font-size:.85rem}
  button:focus-visible,a:focus-visible{outline:2px solid currentColor;outline-offset:3px}
  @media(max-width:640px){header{grid-template-columns:auto 1fr auto;gap:12px;padding:14px 16px}
    .logo{text-align:left;font-size:1.1rem}nav{display:none}}
</style>
</head>
<body>
<header>
  <nav>
    <a href="#shop" class="active">Hoodies</a>
    <a href="#shop">Sweatpants</a>
    <a href="#shop">Tees</a>
  </nav>
  <a class="logo" href="#">essential.iq</a>
  <button class="cart" id="cart">Cart (0)</button>
</header>

<section class="hero">
  <h1>Hoodies</h1>
  <p>Heavyweight fleece. Relaxed fit. Everyday colors.</p>
  <a href="#shop">Shop now</a>
</section>

<section id="shop">
  <div class="filters" id="filters"></div>
  <div class="grid" id="grid"></div>
</section>

<footer>© 2026 essential.iq</footer>

<script>
  // Edit this list to change products
  const products = [
    {name:"Core Pullover Hoodie", color:"Oat", hex:"#cfc6b4", price:110, type:"Pullover"},
    {name:"Core Pullover Hoodie", color:"Black", hex:"#1b1b1b", price:110, type:"Pullover"},
    {name:"Core Pullover Hoodie", color:"Stone", hex:"#8d8a85", price:110, type:"Pullover"},
    {name:"Zip Hoodie", color:"Charcoal", hex:"#3a3a3c", price:130, type:"Zip"},
    {name:"Zip Hoodie", color:"Clay", hex:"#9b7b68", price:130, type:"Zip"},
    {name:"Oversized Hoodie", color:"Sage", hex:"#8f9a86", price:120, type:"Oversized"},
    {name:"Oversized Hoodie", color:"Cream", hex:"#e8e2d3", price:120, type:"Oversized"},
    {name:"Oversized Hoodie", color:"Navy", hex:"#23304a", price:120, type:"Oversized"}
  ];
  const hoodie = '<svg viewBox="0 0 100 110" aria-hidden="true"><path d="M35 8c4 8 26 8 30 0l22 10 11 34-14 5-3-12v62H19V45l-3 12-14-5 11-34z"/></svg>';
  const types = ["All", ...new Set(products.map(p => p.type))];
  let filter = "All", count = 0;

  const fEl = document.getElementById("filters"), gEl = document.getElementById("grid"), cEl = document.getElementById("cart");

  function render(){
    fEl.innerHTML = types.map(t => `<button class="${t===filter?'on':''}" data-t="${t}">${t}</button>`).join("");
    gEl.innerHTML = products.filter(p => filter==="All" || p.type===filter).map(p => `
      <article>
        <div class="tile" style="--c:${p.hex}">${hoodie}</div>
        <div class="name"><span>${p.name}</span><span>$${p.price}</span></div>
        <div class="sub">${p.color}</div>
        <button class="add">Add to cart</button>
      </article>`).join("");
  }
  fEl.addEventListener("click", e => { if(e.target.dataset.t){ filter = e.target.dataset.t; render(); } });
  gEl.addEventListener("click", e => { if(e.target.classList.contains("add")){ count++; cEl.textContent = `Cart (${count})`; } });
  render();
</script>
</body>
</html>
    