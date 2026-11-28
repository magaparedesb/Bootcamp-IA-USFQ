<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Bosquera · Hongos del bosque</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* ===== Base (mobile first) ===== */
:root{
  --cream:#f4efe3; --cream-2:#ebe3d0; --sand:#d9ccae;
  --brown:#3b2d20; --brown-2:#5a4532; --bark:#7a5c3e;
  --gold:#e5a23a; --gold-2:#f2c068; --olive:#8a8a3a;
  --text:#3a3026; --muted:#7d705f; --white:#fffdf8;
  --radius:16px; --shadow:0 10px 30px rgba(59,45,32,.15);
  --ease:cubic-bezier(.2,.8,.2,1);
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:Inter,system-ui,sans-serif;color:var(--text);background:var(--cream);line-height:1.6;overflow-x:hidden}
img,svg,canvas{display:block;max-width:100%}
a{color:inherit;text-decoration:none}
button{font:inherit;cursor:pointer;border:0;background:none;color:inherit}
h1,h2,h3{font-family:Fraunces,Georgia,serif;line-height:1.15;color:var(--brown)}
.container{width:min(1180px,100% - 2rem);margin-inline:auto}
.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}

/* ===== Barra superior ===== */
.topbar{background:var(--brown);color:var(--sand);font-size:.78rem}
.topbar .container{display:flex;justify-content:space-between;align-items:center;padding:.4rem 0;gap:1rem}
.topbar a:hover{color:var(--gold-2)}
.topbar .links{display:none;gap:1rem}

/* ===== Header ===== */
.header{position:sticky;top:0;z-index:50;background:var(--cream);transition:box-shadow .3s,padding .3s}
.header.scrolled{box-shadow:0 4px 20px rgba(0,0,0,.08)}
.header .container{display:flex;align-items:center;justify-content:space-between;padding:.9rem 0;gap:1rem;transition:padding .3s}
.header.scrolled .container{padding:.5rem 0}
.logo{display:flex;align-items:center;gap:.6rem}
.logo-mark{width:44px;height:44px;border-radius:50%;background:radial-gradient(circle at 35% 30%,var(--gold-2),var(--bark));display:grid;place-items:center;transition:transform .6s var(--ease)}
.logo:hover .logo-mark{transform:rotate(180deg)}
.logo strong{font-family:Fraunces,serif;font-size:1.4rem;color:var(--brown);display:block;line-height:1}
.logo small{font-size:.7rem;color:var(--muted);letter-spacing:.08em;text-transform:uppercase}
.header-actions{display:flex;align-items:center;gap:.5rem}
.cart-btn{position:relative;width:44px;height:44px;border-radius:50%;background:var(--gold);display:grid;place-items:center;color:var(--white);transition:transform .2s}
.cart-btn:hover{transform:scale(1.08)}
.cart-count{position:absolute;top:-4px;right:-4px;background:var(--brown);color:#fff;font-size:.7rem;min-width:20px;height:20px;border-radius:10px;display:grid;place-items:center;padding:0 4px}
.cart-count.bump{animation:bump .4s}
@keyframes bump{50%{transform:scale(1.5)}}
.burger{width:44px;height:44px;display:grid;place-items:center}
.burger span,.burger span::before,.burger span::after{display:block;width:22px;height:2px;background:var(--brown);border-radius:2px;position:relative;transition:transform .3s,background .3s}
.burger span::before,.burger span::after{content:"";position:absolute;left:0}
.burger span::before{top:-7px}.burger span::after{top:7px}
.nav-open .burger span{background:transparent}
.nav-open .burger span::before{transform:translateY(7px) rotate(45deg)}
.nav-open .burger span::after{transform:translateY(-7px) rotate(-45deg)}

/* Nav móvil */
.nav{position:fixed;inset:0 0 0 auto;width:min(80vw,320px);background:var(--brown);padding:5rem 1.5rem 2rem;transform:translateX(100%);transition:transform .4s var(--ease);z-index:40}
.nav-open .nav{transform:none}
.nav ul{list-style:none;display:flex;flex-direction:column;gap:.25rem}
.nav a{display:block;padding:.8rem 1rem;color:var(--cream);border-radius:10px;font-weight:500;transition:background .2s,color .2s}
.nav a:hover,.nav a.active{background:var(--gold);color:var(--brown)}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.45);opacity:0;pointer-events:none;transition:opacity .3s;z-index:35}
.nav-open .overlay{opacity:1;pointer-events:auto}
.search{display:none}

/* ===== Hero ===== */
.hero{position:relative;margin:1rem auto 0;border-radius:var(--radius);overflow:hidden;background:radial-gradient(ellipse at 70% 40%,#7a5a36 0%,#3b2a1b 55%,#1f160e 100%);color:var(--white);min-height:520px}
#constellation{position:absolute;inset:0;width:100%;height:100%}
.slides{position:relative;z-index:2;min-height:520px}
.slide{position:absolute;inset:0;padding:2.5rem 1.5rem 5rem;display:flex;flex-direction:column;justify-content:flex-end;opacity:0;transform:translateY(20px);transition:opacity .8s,transform .8s var(--ease);pointer-events:none}
.slide.active{opacity:1;transform:none;pointer-events:auto}
.slide h1{color:var(--white);font-size:clamp(2rem,8vw,3.6rem);text-transform:uppercase;letter-spacing:.02em}
.slide h1 em{display:block;font-style:normal;color:var(--gold-2);font-size:.55em;letter-spacing:.04em}
.slide p{max-width:42ch;margin:1rem 0 1.5rem;color:#e9dfcb}
.btn{display:inline-flex;align-items:center;gap:.6rem;background:var(--gold);color:var(--brown);font-weight:600;padding:.8rem 1.4rem;border-radius:999px;transition:transform .2s,box-shadow .2s,background .2s;align-self:flex-start;position:relative;overflow:hidden}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 20px rgba(229,162,58,.4);background:var(--gold-2)}
.btn .ripple{position:absolute;border-radius:50%;background:rgba(255,255,255,.6);transform:scale(0);animation:ripple .6s linear;pointer-events:none}
@keyframes ripple{to{transform:scale(4);opacity:0}}
.btn-sm{padding:.5rem 1rem;font-size:.8rem}
.dots{position:absolute;left:1.5rem;bottom:1.5rem;z-index:3;display:flex;gap:.5rem}
.dots button{width:10px;height:10px;border-radius:5px;background:rgba(255,255,255,.4);transition:width .3s,background .3s}
.dots button.active{width:28px;background:var(--gold)}
.progress{position:absolute;left:0;bottom:0;height:3px;background:var(--gold);z-index:3;width:0}

/* ===== Series ===== */
.series{display:grid;gap:1rem;margin-top:-1rem;position:relative;z-index:5;padding:0 .75rem}
.serie{display:flex;gap:1rem;align-items:center;padding:1.25rem;border-radius:var(--radius);background:linear-gradient(135deg,var(--gold-2),var(--gold));color:var(--brown);box-shadow:var(--shadow);transition:transform .3s var(--ease)}
.serie:hover{transform:translateY(-4px)}
.serie .jar{flex:0 0 70px}
.serie h3{font-size:1.1rem;text-transform:uppercase;display:flex;align-items:center;gap:.5rem}
.serie h3 .arrow{width:24px;height:24px;border-radius:50%;background:var(--white);display:grid;place-items:center;font-size:.8rem;transition:transform .3s}
.serie:hover .arrow{transform:translateX(4px)}
.serie p{font-size:.85rem}

/* ===== Secciones ===== */
section{padding:3.5rem 0}
.section-head{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:1rem;margin-bottom:1.75rem;padding-bottom:1rem;border-bottom:1px solid var(--sand)}
.section-head h2{font-size:clamp(1.4rem,5vw,2rem);text-transform:uppercase}
.link-arrow{color:var(--bark);font-weight:600;display:inline-flex;gap:.4rem;align-items:center}
.link-arrow:hover{color:var(--gold)}

.filters{display:flex;gap:.5rem;overflow-x:auto;padding-bottom:.5rem;margin-bottom:1.5rem;scrollbar-width:none}
.filters button{flex:0 0 auto;padding:.5rem 1.1rem;border-radius:999px;border:1px solid var(--sand);background:var(--white);font-size:.85rem;transition:all .25s}
.filters button.active,.filters button:hover{background:var(--brown);color:var(--cream);border-color:var(--brown)}

.products{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem}
.product{background:var(--white);border-radius:var(--radius);padding:1.25rem 1rem;text-align:center;box-shadow:0 2px 10px rgba(0,0,0,.04);transition:transform .35s var(--ease),box-shadow .35s,opacity .4s;transform-style:preserve-3d}
.product:hover{box-shadow:var(--shadow)}
.product.hide{display:none}
.product .thumb{width:100px;height:100px;margin:0 auto 1rem;border-radius:50%;border:4px solid var(--gold);overflow:hidden;background:var(--cream-2);transition:transform .5s var(--ease)}
.product:hover .thumb{transform:scale(1.08) rotate(-4deg)}
.product h3{font-size:1.05rem}
.product .latin{font-size:.65rem;letter-spacing:.1em;text-transform:uppercase;color:var(--gold);font-weight:600}
.product ul{list-style:none;font-size:.8rem;color:var(--muted);margin:.75rem 0 1rem;text-align:left}
.product li{padding-left:1rem;position:relative}
.product li::before{content:"";position:absolute;left:0;top:.6em;width:6px;height:6px;border-radius:50%;background:var(--gold)}
.product .price{font-weight:600;color:var(--brown);display:block;margin-bottom:.6rem}

/* ===== Banners ===== */
.banners{display:grid;gap:1rem}
.banner{position:relative;min-height:190px;border-radius:var(--radius);overflow:hidden;padding:1.5rem;display:flex;flex-direction:column;justify-content:space-between;color:var(--white);isolation:isolate}
.banner::after{content:"";position:absolute;inset:0;background:inherit;z-index:-1;transition:transform .6s var(--ease)}
.banner:hover::after{transform:scale(1.06)}
.banner h3{color:var(--white);text-transform:uppercase;font-size:1.25rem;max-width:14ch}
.banner h3,.banner .btn{position:relative;z-index:1}
.banner .deco{position:absolute;right:-10px;bottom:-10px;width:150px;opacity:.95;z-index:0;transition:transform .6s var(--ease)}
.banner:hover .deco{transform:translateY(-8px) rotate(4deg)}
.b1{background:linear-gradient(135deg,#a0682e,#6b4220)}
.b2{background:linear-gradient(135deg,#9a9a3c,#5f5f22)}
.b3{background:linear-gradient(135deg,#c78a35,#7d5424)}

/* ===== Stats ===== */
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem;text-align:center}
.stat{background:var(--cream-2);border-radius:var(--radius);padding:1.5rem 1rem}
.stat b{font-family:Fraunces,serif;font-size:2.2rem;color:var(--bark);display:block}
.stat span{font-size:.85rem;color:var(--muted)}

/* ===== Newsletter ===== */
.newsbar>*{min-width:0}
.newsbar{background:var(--white);border-radius:var(--radius);padding:1.5rem;display:grid;gap:1.25rem;box-shadow:0 2px 10px rgba(0,0,0,.04)}
.newsbar .label{font-weight:700;text-transform:uppercase;font-size:.85rem;color:var(--muted)}
.newsbar .phone{color:var(--gold);font-family:Fraunces,serif;font-size:1.3rem}
.news-form{display:flex;border:1px solid var(--sand);border-radius:999px;overflow:hidden;background:var(--cream);transition:border-color .2s,box-shadow .2s}
.news-form:focus-within{border-color:var(--gold);box-shadow:0 0 0 4px rgba(229,162,58,.2)}
.news-form input{flex:1;border:0;background:transparent;padding:.75rem 1rem;font:inherit;min-width:0;outline:none}
.news-form button{background:var(--gold);color:var(--brown);padding:0 1.2rem;font-weight:600}
.news-msg{font-size:.8rem;min-height:1.2em;margin-top:.4rem}
.news-msg.ok{color:#4d7a2a}.news-msg.err{color:#b2442a}
.social{display:flex;gap:.5rem;align-items:center}
.social a{width:38px;height:38px;border-radius:10px;background:var(--brown);color:var(--cream);display:grid;place-items:center;font-weight:700;font-size:.85rem;transition:transform .2s,background .2s}
.social a:hover{background:var(--gold);color:var(--brown);transform:translateY(-3px)}

/* ===== Footer ===== */
footer{background:var(--brown);color:var(--sand);padding:3rem 0 1.5rem;margin-top:2rem;font-size:.9rem}
.foot-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1.5rem}
footer h4{color:var(--gold-2);font-size:.8rem;text-transform:uppercase;letter-spacing:.1em;margin-bottom:.75rem}
footer ul{list-style:none;display:grid;gap:.35rem}
footer a:hover{color:var(--gold-2)}
.seals{display:flex;gap:.75rem;flex-wrap:wrap;margin-top:2rem}
.seal{width:62px;height:62px;border-radius:50%;border:2px dashed var(--bark);display:grid;place-items:center;font-size:.55rem;text-align:center;text-transform:uppercase;letter-spacing:.05em;padding:.3rem;transition:transform .5s var(--ease)}
.seal:hover{transform:rotate(360deg);border-color:var(--gold)}
.species{display:flex;flex-wrap:wrap;gap:.5rem 1rem;margin-top:2rem;padding-top:1.5rem;border-top:1px solid var(--brown-2);color:var(--gold-2);font-weight:500}
.copy{margin-top:1.5rem;font-size:.75rem;color:var(--muted)}

/* ===== Utilidades JS ===== */
.reveal{opacity:0;transform:translateY(30px);transition:opacity .8s var(--ease),transform .8s var(--ease)}
.reveal.in{opacity:1;transform:none}
.toast{visibility:hidden;position:fixed;left:50%;bottom:1.25rem;transform:translate(-50%,150%);background:var(--brown);color:var(--cream);padding:.8rem 1.25rem;border-radius:12px;box-shadow:var(--shadow);z-index:100;transition:transform .4s var(--ease);font-size:.9rem;max-width:90vw}
.toast.show{visibility:visible;transform:translate(-50%,0)}
.to-top{position:fixed;right:1rem;bottom:1rem;width:46px;height:46px;border-radius:50%;background:var(--gold);color:var(--brown);font-size:1.2rem;box-shadow:var(--shadow);opacity:0;transform:translateY(20px);transition:all .3s;z-index:60}
.to-top.show{opacity:1;transform:none}
.flyer{position:fixed;width:30px;height:30px;border-radius:50%;background:var(--gold);z-index:200;pointer-events:none;transition:all .7s cubic-bezier(.5,-.3,.7,1)}

/* ===== Tablet ===== */
@media (min-width:640px){
  .topbar .links{display:flex}
  .products{grid-template-columns:repeat(3,1fr)}
  .series{grid-template-columns:1fr 1fr;padding:0 1.5rem}
  .banners{grid-template-columns:1fr 1fr}
  .banners .banner:last-child{grid-column:span 2}
  .stats{grid-template-columns:repeat(4,1fr)}
  .foot-grid{grid-template-columns:repeat(3,1fr)}
  .slide{padding:3rem 3rem 5rem}
  .dots{left:3rem}
  .newsbar{grid-template-columns:auto 1fr;align-items:center}
  .newsbar .social{grid-column:span 2}
}
/* ===== Escritorio ===== */
@media (min-width:1000px){
  .burger,.overlay{display:none}
  .nav{position:static;transform:none;width:auto;padding:0;background:linear-gradient(var(--gold-2),var(--gold));border-radius:12px}
  .nav-wrap{padding-bottom:.5rem}
  .nav ul{flex-direction:row;justify-content:space-between;padding:.25rem}
  .nav a{color:var(--brown);font-size:.82rem;text-transform:uppercase;letter-spacing:.04em;padding:.6rem 1rem}
  .nav a:hover,.nav a.active{background:var(--white)}
  .search{display:flex;border:1px solid var(--sand);border-radius:999px;background:var(--white);overflow:hidden}
  .search input{border:0;padding:.5rem 1rem;font:inherit;outline:none;width:220px;background:transparent}
  .search button{background:var(--gold);width:40px;color:var(--white)}
  .hero,.slides{min-height:460px}
  .slide{justify-content:center;padding:3rem 4rem 4rem;max-width:620px}
  .dots{left:4rem}
  .products{grid-template-columns:repeat(6,1fr)}
  .banners{grid-template-columns:repeat(3,1fr)}
  .banners .banner:last-child{grid-column:auto}
  .newsbar{grid-template-columns:auto 1fr auto}
  .newsbar .social{grid-column:auto}
  .foot-grid{grid-template-columns:repeat(4,1fr)}
}
@media (prefers-reduced-motion:reduce){
  *{animation:none!important;transition:none!important;scroll-behavior:auto!important}
  .reveal{opacity:1;transform:none}
}
</style>
</head>
<body>

<div class="topbar">
  <div class="container">
    <span>Envío gratis desde 50 €</span>
    <div class="links"><a href="#">Iniciar sesión</a><a href="#">Mi cuenta</a><a href="#">ES</a></div>
  </div>
</div>

<header class="header" id="header">
  <div class="container">
    <a href="#" class="logo" aria-label="Bosquera inicio">
      <span class="logo-mark">
        <svg width="26" height="26" viewBox="0 0 26 26" fill="none"><path d="M3 13a10 10 0 0 1 20 0z" fill="#fffdf8"/><rect x="10.5" y="13" width="5" height="9" rx="2.5" fill="#fffdf8"/><circle cx="9" cy="9" r="1.3" fill="#7a5c3e"/><circle cx="15" cy="7.5" r="1.3" fill="#7a5c3e"/><circle cx="18" cy="10.5" r="1" fill="#7a5c3e"/></svg>
      </span>
      <span><strong>bosquera</strong><small>Hongos del bosque</small></span>
    </a>
    <form class="search" role="search" onsubmit="return false">
      <label class="sr-only" for="q">Buscar</label>
      <input id="q" type="search" placeholder="Buscar productos…">
      <button aria-label="Buscar">⌕</button>
    </form>
    <div class="header-actions">
      <button class="cart-btn" id="cartBtn" aria-label="Carrito">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.7 13.4a2 2 0 0 0 2 1.6h9.7a2 2 0 0 0 2-1.6L23 6H6"/></svg>
        <span class="cart-count" id="cartCount">0</span>
      </button>
      <button class="burger" id="burger" aria-label="Abrir menú" aria-expanded="false"><span></span></button>
    </div>
  </div>
  <div class="container nav-wrap">
    <nav class="nav" id="nav" aria-label="Principal">
      <ul>
        <li><a href="#" class="active">Inicio</a></li>
        <li><a href="#nosotros">Nosotros</a></li>
        <li><a href="#productos">Productos</a></li>
        <li><a href="#faq">FAQ</a></li>
        <li><a href="#opiniones">Opiniones</a></li>
        <li><a href="#contacto">Contacto</a></li>
        <li><a href="#articulos">Artículos</a></li>
        <li><a href="#tienda">Tienda</a></li>
      </ul>
    </nav>
  </div>
</header>
<div class="overlay" id="overlay"></div>

<main>
  <div class="container">
    <div class="hero">
      <canvas id="constellation" aria-hidden="true"></canvas>
      <div class="slides" id="slides">
        <article class="slide active">
          <h1>Sabiduría <em>del bosque</em></h1>
          <p>Extractos concentrados de hongos seleccionados, cultivados con paciencia y procesados con cuidado.</p>
          <a href="#productos" class="btn">Descubrir <span>→</span></a>
        </article>
        <article class="slide">
          <h1>Serie pura <em>un hongo, un extracto</em></h1>
          <p>Cada frasco contiene una sola especie, sin mezclas ni rellenos.</p>
          <a href="#productos" class="btn">Ver serie pura <span>→</span></a>
        </article>
        <article class="slide">
          <h1>Fórmulas <em>en sinergia</em></h1>
          <p>Combinaciones de varias especies pensadas para tu rutina diaria.</p>
          <a href="#productos" class="btn">Ver fórmulas <span>→</span></a>
        </article>
      </div>
      <div class="dots" id="dots"></div>
      <div class="progress" id="progress"></div>
    </div>

    <div class="series">
      <a href="#productos" class="serie reveal" data-filter="puro">
        <span class="jar" data-jar="#7a5c3e"></span>
        <div><h3>Serie pura <span class="arrow">›</span></h3><p>Extracto concentrado de una sola especie de hongo.</p></div>
      </a>
      <a href="#productos" class="serie reveal" data-filter="formula">
        <span class="jar" data-jar="#5f5f22"></span>
        <div><h3>Serie fórmula <span class="arrow">›</span></h3><p>Mezclas equilibradas de varias especies.</p></div>
      </a>
    </div>
  </div>

  <section id="productos">
    <div class="container">
      <div class="section-head reveal">
        <h2>Productos Bosquera</h2>
        <a href="#tienda" class="link-arrow">Visita la tienda online →</a>
      </div>
      <div class="filters" id="filters">
        <button class="active" data-f="all">Todos</button>
        <button data-f="puro">Serie pura</button>
        <button data-f="formula">Fórmulas</button>
      </div>
      <div class="products" id="products"></div>
    </div>
  </section>

  <section id="nosotros" style="padding-top:0">
    <div class="container">
      <div class="banners">
        <a href="#" class="banner b1 reveal"><h3>Del bosque a tu mesa</h3><span class="btn btn-sm">Leer más ›</span><span class="deco" data-shroom="#e9c48a|#f4ead6|round"></span></a>
        <a href="#" class="banner b2 reveal"><h3>Los secretos de los hongos</h3><span class="btn btn-sm">Leer más ›</span><span class="deco" data-shroom="#8a3e1f|#e8d5b0|flat"></span></a>
        <a href="#" class="banner b3 reveal"><h3>Distribuidores y tiendas</h3><span class="btn btn-sm">Leer más ›</span><span class="deco" data-shroom="#5a3b22|#e5d2ae|tall"></span></a>
      </div>
    </div>
  </section>

  <section style="padding-top:0">
    <div class="container stats">
      <div class="stat reveal"><b data-count="6">0</b><span>Especies</span></div>
      <div class="stat reveal"><b data-count="12">0</b><span>Productos</span></div>
      <div class="stat reveal"><b data-count="100" data-suffix="%">0</b><span>Ingredientes naturales</span></div>
      <div class="stat reveal"><b data-count="2400" data-suffix="+">0</b><span>Clientes</span></div>
    </div>
  </section>

  <section id="contacto" style="padding-top:0">
    <div class="container">
      <div class="newsbar reveal">
        <div><span class="label">Atención gratuita</span><div class="phone">900 000 000</div></div>
        <form id="newsForm" novalidate>
          <span class="label">Newsletter</span>
          <div class="news-form">
            <label for="email" class="sr-only">Correo</label>
            <input id="email" type="email" placeholder="Tu correo electrónico">
            <button type="submit">Suscribirme</button>
          </div>
          <div class="news-msg" id="newsMsg" role="status"></div>
        </form>
        <div class="social"><span class="label">Síguenos</span><a href="#" aria-label="Facebook">f</a><a href="#" aria-label="Instagram">ig</a><a href="#" aria-label="YouTube">▶</a></div>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="container">
    <div class="foot-grid">
      <div><h4>Bosquera</h4><ul><li><a href="#">Inicio</a></li><li><a href="#nosotros">Nosotros</a></li><li><a href="#productos">Productos</a></li></ul></div>
      <div><h4>Ayuda</h4><ul><li><a href="#">Opiniones</a></li><li><a href="#faq">FAQ</a></li><li><a href="#contacto">Contacto</a></li></ul></div>
      <div><h4>Legal</h4><ul><li><a href="#">Aviso legal</a></li><li><a href="#">Términos</a></li><li><a href="#">Privacidad</a></li></ul></div>
      <div><h4>Tienda</h4><ul><li><a href="#">Online</a></li><li><a href="#">Mapa del sitio</a></li></ul></div>
    </div>
    <div class="seals"><span class="seal">Cultivo propio</span><span class="seal">Vegano</span><span class="seal">Sin aditivos</span><span class="seal">Calidad</span></div>
    <div class="species"><span>Shiitake</span><span>Reishi</span><span>Maitake</span><span>Cordyceps</span><span>Melena de león</span><span>Cola de pavo</span></div>
    <p class="copy">© <span id="year"></span> Bosquera (marca ficticia de demostración). Textos de ejemplo.</p>
  </div>
</footer>

<button class="to-top" id="toTop" aria-label="Volver arriba">↑</button>
<div class="toast" id="toast" role="status"></div>

<script>
(() => {
  const $ = (s, c = document) => c.querySelector(s);
  const $$ = (s, c = document) => [...c.querySelectorAll(s)];
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;

  /* ---- Ilustraciones SVG ---- */
  function shroom(cap, stem, shape = 'round') {
    const caps = {
      round: `<path d="M10 58 Q10 18 50 18 Q90 18 90 58 Z" fill="${cap}"/>`,
      flat:  `<path d="M6 52 Q20 26 50 26 Q80 26 94 52 Q50 60 6 52Z" fill="${cap}"/>`,
      tall:  `<path d="M24 58 Q22 10 50 8 Q78 10 76 58 Z" fill="${cap}"/>`,
      coral: `<g fill="${cap}"><circle cx="35" cy="35" r="16"/><circle cx="60" cy="30" r="18"/><circle cx="50" cy="50" r="16"/><circle cx="72" cy="50" r="12"/><circle cx="28" cy="55" r="11"/></g>`
    };
    return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
      <ellipse cx="50" cy="92" rx="30" ry="4" fill="rgba(0,0,0,.18)"/>
      <path d="M40 56 Q38 80 36 90 L64 90 Q62 80 60 56Z" fill="${stem}"/>
      ${caps[shape] || caps.round}
      <g fill="rgba(255,255,255,.35)"><circle cx="35" cy="36" r="4"/><circle cx="55" cy="28" r="3"/><circle cx="68" cy="42" r="3.5"/></g>
    </svg>`;
  }
  const jar = c => `<svg viewBox="0 0 70 80"><rect x="14" y="4" width="42" height="12" rx="3" fill="#3b2d20"/><rect x="8" y="16" width="54" height="60" rx="10" fill="${c}"/><rect x="14" y="32" width="42" height="26" rx="4" fill="#f4efe3"/><path d="M24 50 Q24 38 35 38 Q46 38 46 50Z" fill="${c}"/><rect x="33" y="48" width="4" height="7" fill="${c}"/></svg>`;
  $$('[data-jar]').forEach(el => el.innerHTML = jar(el.dataset.jar));
  $$('[data-shroom]').forEach(el => { const [c, s, sh] = el.dataset.shroom.split('|'); el.innerHTML = shroom(c, s, sh); });

  /* ---- Productos ---- */
  const products = [
    { name:'Bosquera Brío', latin:'Cordyceps · puro', type:'puro', price:24.9, cap:'#c46a2c', stem:'#e8b27a', shape:'tall', tags:['Extracto puro','Cultivo propio','60 cápsulas'] },
    { name:'Bosquera Raíz', latin:'Maitake · puro', type:'puro', price:22.5, cap:'#8a6a4a', stem:'#e9dcc2', shape:'coral', tags:['Extracto puro','Doble extracción','60 cápsulas'] },
    { name:'Bosquera Vital', latin:'Shiitake · puro', type:'puro', price:19.9, cap:'#6b4123', stem:'#efe2c8', shape:'round', tags:['Extracto puro','Sin aditivos','60 cápsulas'] },
    { name:'Bosquera Calma', latin:'Reishi · puro', type:'puro', price:26.0, cap:'#9b3a1c', stem:'#d9b98a', shape:'flat', tags:['Extracto puro','Cultivo en tronco','60 cápsulas'] },
    { name:'Bosquera Foco', latin:'Fórmula · mezcla', type:'formula', price:29.9, cap:'#f1ead8', stem:'#ddd0b4', shape:'coral', tags:['3 especies','Uso diario','90 cápsulas'] },
    { name:'Bosquera Escudo', latin:'Fórmula · mezcla', type:'formula', price:31.5, cap:'#5a4532', stem:'#efe4cc', shape:'round', tags:['4 especies','Uso diario','90 cápsulas'] }
  ];
  const grid = $('#products');
  grid.innerHTML = products.map((p, i) => `
    <article class="product reveal" data-type="${p.type}" style="transition-delay:${i * 70}ms">
      <div class="thumb">${shroom(p.cap, p.stem, p.shape)}</div>
      <h3>${p.name}</h3>
      <span class="latin">${p.latin}</span>
      <ul>${p.tags.map(t => `<li>${t}</li>`).join('')}</ul>
      <span class="price">${p.price.toFixed(2).replace('.', ',')} €</span>
      <button class="btn btn-sm add" data-name="${p.name}">Añadir</button>
    </article>`).join('');

  /* ---- Filtros ---- */
  function applyFilter(f) {
    $$('#filters button').forEach(b => b.classList.toggle('active', b.dataset.f === f));
    $$('.product').forEach(card => {
      const show = f === 'all' || card.dataset.type === f;
      card.classList.toggle('hide', !show);
      if (show) { card.classList.remove('in'); requestAnimationFrame(() => requestAnimationFrame(() => card.classList.add('in'))); }
    });
  }
  $('#filters').addEventListener('click', e => { const b = e.target.closest('button'); if (b) applyFilter(b.dataset.f); });
  $$('.serie').forEach(s => s.addEventListener('click', () => applyFilter(s.dataset.filter)));

  /* ---- Carrito + animación de vuelo ---- */
  let count = 0;
  const countEl = $('#cartCount'), cartBtn = $('#cartBtn');
  grid.addEventListener('click', e => {
    const b = e.target.closest('.add'); if (!b) return;
    const from = b.getBoundingClientRect(), to = cartBtn.getBoundingClientRect();
    const f = document.createElement('div'); f.className = 'flyer';
    f.style.left = from.left + from.width / 2 - 15 + 'px'; f.style.top = from.top + 'px';
    document.body.appendChild(f);
    requestAnimationFrame(() => { f.style.left = to.left + 7 + 'px'; f.style.top = to.top + 7 + 'px'; f.style.transform = 'scale(.3)'; f.style.opacity = '.6'; });
    setTimeout(() => {
      f.remove(); countEl.textContent = ++count;
      countEl.classList.remove('bump'); void countEl.offsetWidth; countEl.classList.add('bump');
    }, reduce ? 0 : 700);
    toast(`«${b.dataset.name}» añadido al carrito`);
  });
  cartBtn.addEventListener('click', () => toast(count ? `Tienes ${count} producto(s) en el carrito` : 'Tu carrito está vacío'));

  /* ---- Toast ---- */
  let tt;
  function toast(msg) { const t = $('#toast'); t.textContent = msg; t.classList.add('show'); clearTimeout(tt); tt = setTimeout(() => t.classList.remove('show'), 2400); }

  /* ---- Efecto ripple en botones ---- */
  document.addEventListener('click', e => {
    const b = e.target.closest('.btn'); if (!b || reduce) return;
    const r = b.getBoundingClientRect(), s = Math.max(r.width, r.height), span = document.createElement('span');
    span.className = 'ripple'; span.style.cssText = `width:${s}px;height:${s}px;left:${e.clientX - r.left - s / 2}px;top:${e.clientY - r.top - s / 2}px`;
    b.appendChild(span); setTimeout(() => span.remove(), 600);
  });

  /* ---- Menú móvil ---- */
  const burger = $('#burger');
  const toggleNav = open => { document.body.classList.toggle('nav-open', open); burger.setAttribute('aria-expanded', open); document.body.style.overflow = open ? 'hidden' : ''; };
  burger.addEventListener('click', () => toggleNav(!document.body.classList.contains('nav-open')));
  $('#overlay').addEventListener('click', () => toggleNav(false));
  $$('#nav a').forEach(a => a.addEventListener('click', () => {
    $$('#nav a').forEach(x => x.classList.remove('active')); a.classList.add('active'); toggleNav(false);
  }));
  addEventListener('keydown', e => e.key === 'Escape' && toggleNav(false));

  /* ---- Header al hacer scroll + volver arriba ---- */
  const header = $('#header'), toTop = $('#toTop');
  addEventListener('scroll', () => {
    const y = scrollY; header.classList.toggle('scrolled', y > 20); toTop.classList.toggle('show', y > 600);
  }, { passive: true });
  toTop.addEventListener('click', () => scrollTo({ top: 0, behavior: 'smooth' }));

  /* ---- Slider del hero ---- */
  const slides = $$('.slide'), dots = $('#dots'), prog = $('#progress');
  let cur = 0, timer; const DUR = 6000;
  slides.forEach((_, i) => { const d = document.createElement('button'); d.setAttribute('aria-label', `Diapositiva ${i + 1}`); d.onclick = () => go(i); dots.appendChild(d); });
  function go(i) {
    cur = (i + slides.length) % slides.length;
    slides.forEach((s, k) => s.classList.toggle('active', k === cur));
    $$('button', dots).forEach((d, k) => d.classList.toggle('active', k === cur));
    prog.style.transition = 'none'; prog.style.width = '0';
    if (!reduce) requestAnimationFrame(() => requestAnimationFrame(() => { prog.style.transition = `width ${DUR}ms linear`; prog.style.width = '100%'; }));
    clearTimeout(timer); timer = setTimeout(() => go(cur + 1), DUR);
  }
  go(0);
  // swipe táctil
  let sx = 0; const sl = $('#slides');
  sl.addEventListener('touchstart', e => sx = e.touches[0].clientX, { passive: true });
  sl.addEventListener('touchend', e => { const dx = e.changedTouches[0].clientX - sx; if (Math.abs(dx) > 40) go(cur + (dx < 0 ? 1 : -1)); });

  /* ---- Constelación de palabras (canvas) ---- */
  const cv = $('#constellation'), ctx = cv.getContext('2d');
  const words = ['energía', 'descanso', 'enfoque', 'equilibrio', 'vitalidad', 'calma', 'bosque', 'raíz', 'naturaleza', 'ritmo', 'bienestar', 'rutina'];
  let W, H, nodes = [], mouse = { x: -999, y: -999 };
  function size() {
    const r = cv.getBoundingClientRect(), dpr = Math.min(devicePixelRatio || 1, 2);
    W = r.width; H = r.height; cv.width = W * dpr; cv.height = H * dpr; ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    const n = W < 640 ? 7 : words.length;
    nodes = words.slice(0, n).map(w => ({ w, x: W * (W < 1000 ? .1 + Math.random() * .8 : .5 + Math.random() * .45), y: H * (W < 1000 ? .06 + Math.random() * .4 : .1 + Math.random() * .8), vx: (Math.random() - .5) * .25, vy: (Math.random() - .5) * .25 }));
  }
  function draw() {
    ctx.clearRect(0, 0, W, H);
    ctx.font = '500 13px Inter, sans-serif';
    for (const a of nodes) {
      a.x += a.vx; a.y += a.vy;
      if (a.x < 20 || a.x > W - 20) a.vx *= -1;
      if (a.y < 20 || a.y > H - 20) a.vy *= -1;
      const dm = Math.hypot(a.x - mouse.x, a.y - mouse.y);
      if (dm < 120) { a.x += (a.x - mouse.x) / dm; a.y += (a.y - mouse.y) / dm; }
    }
    for (let i = 0; i < nodes.length; i++) for (let j = i + 1; j < nodes.length; j++) {
      const a = nodes[i], b = nodes[j], d = Math.hypot(a.x - b.x, a.y - b.y);
      if (d < 220) { ctx.strokeStyle = `rgba(242,192,104,${.45 * (1 - d / 220)})`; ctx.lineWidth = 1; ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(b.x, b.y); ctx.stroke(); }
    }
    for (const a of nodes) {
      ctx.fillStyle = '#fffdf8'; ctx.beginPath(); ctx.arc(a.x, a.y, 2.5, 0, 7); ctx.fill();
      ctx.fillStyle = 'rgba(255,253,248,.85)'; ctx.fillText(a.w, a.x + 7, a.y - 6);
    }
    if (!reduce) requestAnimationFrame(draw);
  }
  cv.parentElement.addEventListener('pointermove', e => { const r = cv.getBoundingClientRect(); mouse.x = e.clientX - r.left; mouse.y = e.clientY - r.top; });
  cv.parentElement.addEventListener('pointerleave', () => mouse.x = mouse.y = -999);
  let rt; addEventListener('resize', () => { clearTimeout(rt); rt = setTimeout(size, 150); });
  size(); draw();

  /* ---- Aparición al hacer scroll + contadores ---- */
  const io = new IntersectionObserver(entries => entries.forEach(en => {
    if (!en.isIntersecting) return;
    en.target.classList.add('in');
    const c = en.target.querySelector('[data-count]'); if (c) countUp(c);
    io.unobserve(en.target);
  }), { threshold: .15 });
  $$('.reveal').forEach(el => io.observe(el));
  function countUp(el) {
    const end = +el.dataset.count, suf = el.dataset.suffix || '', t0 = performance.now(), d = reduce ? 0 : 1600;
    (function step(t) { const p = d ? Math.min((t - t0) / d, 1) : 1; el.textContent = Math.round(end * (1 - Math.pow(1 - p, 3))).toLocaleString('es') + suf; if (p < 1) requestAnimationFrame(step); })(t0);
  }

  /* ---- Inclinación 3D de tarjetas (solo puntero fino) ---- */
  if (matchMedia('(hover:hover) and (pointer:fine)').matches && !reduce) {
    grid.addEventListener('pointermove', e => {
      const c = e.target.closest('.product'); if (!c) return;
      const r = c.getBoundingClientRect(), x = (e.clientX - r.left) / r.width - .5, y = (e.clientY - r.top) / r.height - .5;
      c.style.transform = `perspective(600px) rotateY(${x * 10}deg) rotateX(${-y * 10}deg) translateY(-4px)`;
    });
    grid.addEventListener('pointerout', e => { const c = e.target.closest('.product'); if (c && !c.contains(e.relatedTarget)) c.style.transform = ''; });
  }

  /* ---- Newsletter ---- */
  $('#newsForm').addEventListener('submit', e => {
    e.preventDefault();
    const v = $('#email').value.trim(), m = $('#newsMsg');
    const ok = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(v);
    m.className = 'news-msg ' + (ok ? 'ok' : 'err');
    m.textContent = ok ? '¡Gracias! Te has suscrito correctamente (demo).' : 'Introduce un correo válido.';
    if (ok) $('#email').value = '';
  });

  $('#year').textContent = new Date().getFullYear();
})();
</script>
</body>
</html># Bootcamp-IA-USFQ
