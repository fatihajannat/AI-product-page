<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LUXÉ — Riviera Leather Tote</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --cream:#F7F4EF;--warm:#FDFCFA;--ink:#1A1714;--muted:#6B6560;--faint:#B5B0AB;
  --accent:#C4923A;--accent-l:#F5ECD8;--accent-d:#8B5E1A;
  --red:#C94040;--border:rgba(26,23,20,0.1);--soft:rgba(26,23,20,0.06)
}
body{font-family:'DM Sans',sans-serif;background:var(--cream);color:var(--ink);-webkit-font-smoothing:antialiased}

nav{position:sticky;top:0;z-index:100;background:rgba(247,244,239,0.94);backdrop-filter:blur(14px);border-bottom:1px solid var(--border);padding:0 48px;height:64px;display:flex;align-items:center;justify-content:space-between}
.logo{font-family:'Cormorant Garamond',serif;font-size:22px;font-weight:600;letter-spacing:.12em;color:var(--ink);text-decoration:none}
.logo span{color:var(--accent)}
.nav-links{display:flex;gap:32px;list-style:none}
.nav-links a{font-size:12px;font-weight:400;letter-spacing:.09em;color:var(--muted);text-decoration:none;text-transform:uppercase;transition:color .2s}
.nav-links a:hover{color:var(--ink)}
.nav-actions{display:flex;align-items:center;gap:18px}
.nav-btn{background:none;border:none;cursor:pointer;color:var(--muted);display:flex;align-items:center;transition:color .2s;position:relative}
.nav-btn:hover{color:var(--ink)}
.nav-btn svg{width:20px;height:20px;stroke:currentColor;fill:none;stroke-width:1.5}
.cart-pip::after{content:'2';position:absolute;top:-5px;right:-7px;background:var(--accent);color:#fff;font-size:10px;width:15px;height:15px;border-radius:50%;display:flex;align-items:center;justify-content:center;line-height:15px;text-align:center}

.breadcrumb{padding:18px 48px 0;display:flex;align-items:center;gap:7px;font-size:12px;color:var(--faint);letter-spacing:.03em}
.breadcrumb a{color:var(--faint);text-decoration:none}
.breadcrumb a:hover{color:var(--muted)}

.product-grid{display:grid;grid-template-columns:1fr 1fr;max-width:1260px;margin:26px auto 80px;padding:0 48px;gap:0}

/* IMAGE CARD */
.img-card{background:var(--warm);border:1px solid var(--border);border-radius:20px 0 0 20px;overflow:hidden;display:flex;flex-direction:column}
.main-wrap{position:relative;overflow:hidden;min-height:460px;cursor:zoom-in}
.main-wrap svg,.main-wrap canvas{width:100%;height:100%;display:block;transition:transform .6s ease}
.main-wrap:hover svg,.main-wrap:hover canvas{transform:scale(1.04)}
.badge-new{position:absolute;top:18px;left:18px;background:var(--ink);color:#fff;font-size:10px;font-weight:500;letter-spacing:.12em;text-transform:uppercase;padding:5px 12px;border-radius:100px}
.badge-sale{position:absolute;top:18px;right:18px;background:var(--red);color:#fff;font-size:11px;font-weight:500;padding:5px 12px;border-radius:100px}
.thumbs{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border);border-top:1px solid var(--border)}
.thumb{background:var(--warm);aspect-ratio:1;overflow:hidden;cursor:pointer;position:relative;transition:opacity .2s}
.thumb:not(.active){opacity:.65}
.thumb:not(.active):hover{opacity:1}
.thumb.active::after{content:'';position:absolute;inset:0;border:2.5px solid var(--accent)}
.thumb svg{width:100%;height:100%;display:block;transition:transform .4s ease}
.thumb:hover svg{transform:scale(1.1)}

/* DETAIL CARD */
.det-card{background:var(--warm);border:1px solid var(--border);border-left:none;border-radius:0 20px 20px 0;padding:42px 46px;display:flex;flex-direction:column}
.brand-tag{font-size:11px;font-weight:500;letter-spacing:.16em;text-transform:uppercase;color:var(--accent);margin-bottom:10px}
.pname{font-family:'Cormorant Garamond',serif;font-size:38px;font-weight:300;line-height:1.15;margin-bottom:6px}
.psub{font-family:'Cormorant Garamond',serif;font-style:italic;font-size:18px;color:var(--muted);font-weight:300;margin-bottom:18px}
.rating-row{display:flex;align-items:center;gap:10px;margin-bottom:24px}
.stars{color:var(--accent);font-size:14px;letter-spacing:2px}
.rcount{font-size:13px;color:var(--muted);border-left:1px solid var(--border);padding-left:10px}
.div{height:1px;background:var(--soft);margin:0 0 22px}
.desc{font-size:14px;line-height:1.78;color:var(--muted);margin-bottom:24px}
.price-row{display:flex;align-items:baseline;gap:12px;margin-bottom:7px}
.price-now{font-family:'Cormorant Garamond',serif;font-size:40px;font-weight:600}
.price-was{font-size:17px;color:var(--faint);text-decoration:line-through;font-weight:300}
.disc-pill{background:#FDECEA;color:var(--red);font-size:12px;font-weight:500;padding:3px 10px;border-radius:100px}
.save-note{font-size:13px;color:#3A8A3A;margin-bottom:24px}
.sec-lbl{font-size:11px;font-weight:500;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);margin-bottom:11px}
.colors{display:flex;gap:10px;margin-bottom:24px}
.csw{width:27px;height:27px;border-radius:50%;cursor:pointer;position:relative;transition:transform .2s;border:none}
.csw:hover{transform:scale(1.12)}
.csw.active::after{content:'';position:absolute;inset:-3px;border-radius:50%;border:1.5px solid var(--ink)}
.sizes{display:flex;gap:8px;margin-bottom:28px;flex-wrap:wrap}
.sz{min-width:46px;height:36px;border:1px solid var(--border);background:none;border-radius:8px;font-family:'DM Sans',sans-serif;font-size:13px;color:var(--muted);cursor:pointer;padding:0 13px;transition:all .15s}
.sz:hover{border-color:var(--ink);color:var(--ink)}
.sz.active{background:var(--ink);border-color:var(--ink);color:#fff}
.qty-row{display:flex;align-items:center;gap:18px;margin-bottom:24px}
.qty-ctrl{display:flex;align-items:center;border:1px solid var(--border);border-radius:10px;overflow:hidden}
.qbtn{width:40px;height:40px;background:none;border:none;font-size:18px;color:var(--ink);cursor:pointer;transition:background .15s;display:flex;align-items:center;justify-content:center}
.qbtn:hover{background:var(--cream)}
.qnum{width:40px;text-align:center;font-size:15px;font-weight:500;border-left:1px solid var(--border);border-right:1px solid var(--border);height:40px;line-height:40px}
.stock{font-size:13px;color:#3A8A3A;display:flex;align-items:center;gap:6px}
.sdot{width:7px;height:7px;background:#3A8A3A;border-radius:50%;flex-shrink:0}
.cta-stack{display:flex;flex-direction:column;gap:11px;margin-bottom:28px}
.btn-p{width:100%;height:54px;background:var(--ink);color:#fff;border:none;border-radius:12px;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:500;letter-spacing:.08em;text-transform:uppercase;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:10px;transition:all .2s}
.btn-p:hover{background:#2F2B27;transform:translateY(-1px)}
.btn-p svg{width:18px;height:18px;stroke:#fff;fill:none;stroke-width:1.8}
.btn-s{width:100%;height:54px;background:var(--accent-l);color:var(--accent-d);border:none;border-radius:12px;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:500;letter-spacing:.08em;text-transform:uppercase;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:10px;transition:all .2s}
.btn-s:hover{background:#ECD9B0;transform:translateY(-1px)}
.btn-s svg{width:18px;height:18px;stroke:var(--accent-d);fill:none;stroke-width:1.8}
.util-row{display:flex;gap:16px;margin-bottom:26px}
.util{display:flex;align-items:center;gap:6px;background:none;border:none;font-family:'DM Sans',sans-serif;font-size:12px;color:var(--muted);cursor:pointer;transition:color .2s;letter-spacing:.03em}
.util:hover{color:var(--ink)}
.util svg{width:15px;height:15px;stroke:currentColor;fill:none;stroke-width:1.5}
.features{border-top:1px solid var(--soft);padding-top:22px;display:grid;grid-template-columns:1fr 1fr;gap:14px}
.fi{display:flex;align-items:flex-start;gap:10px}
.ficon{width:32px;height:32px;background:var(--cream);border-radius:8px;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.ficon svg{width:16px;height:16px;stroke:var(--accent);fill:none;stroke-width:1.8}
.ft{font-size:12px;line-height:1.45}
.ft strong{display:block;font-weight:500;color:var(--ink);font-size:12px}
.ft span{color:var(--muted)}
</style>
</head>
<body>

<nav>
  <a href="#" class="logo">LUX<span>É</span></a>
  <ul class="nav-links">
    <li><a href="#">New In</a></li>
    <li><a href="#">Collections</a></li>
    <li><a href="#">Men</a></li>
    <li><a href="#">Women</a></li>
    <li><a href="#">Accessories</a></li>
    <li><a href="#">Sale</a></li>
  </ul>
  <div class="nav-actions">
    <button class="nav-btn" aria-label="Search">
      <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><line x1="16.5" y1="16.5" x2="22" y2="22"/></svg>
    </button>
    <button class="nav-btn" aria-label="Account">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 20c0-4 3.6-7 8-7s8 3 8 7"/></svg>
    </button>
    <button class="nav-btn cart-pip" aria-label="Cart">
      <svg viewBox="0 0 24 24"><path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 01-8 0"/></svg>
    </button>
  </div>
</nav>

<div class="breadcrumb">
  <a href="#">Home</a>
  <svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18l6-6-6-6"/></svg>
  <a href="#">Women</a>
  <svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18l6-6-6-6"/></svg>
  <a href="#">Handbags</a>
  <svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18l6-6-6-6"/></svg>
  <span>Riviera Tote</span>
</div>

<div class="product-grid">

  <!-- LEFT: IMAGE CARD -->
  <div class="img-card">
    <div class="main-wrap" id="mainWrap">
      <!-- Product illustration 1: caramel tote bag -->
      <svg id="mainSvg" viewBox="0 0 500 520" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" style="min-height:460px">
        <defs>
          <linearGradient id="bg1" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#F5ECD8"/>
            <stop offset="100%" stop-color="#E8D5B0"/>
          </linearGradient>
          <linearGradient id="bag1" x1="0%" y1="0%" x2="60%" y2="100%">
            <stop offset="0%" stop-color="#D4A660"/>
            <stop offset="100%" stop-color="#A07030"/>
          </linearGradient>
          <linearGradient id="bagside" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#8B5E1A"/>
            <stop offset="100%" stop-color="#C4923A"/>
          </linearGradient>
          <linearGradient id="shadow1" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="rgba(0,0,0,0.18)"/>
            <stop offset="100%" stop-color="rgba(0,0,0,0)"/>
          </linearGradient>
          <filter id="softShadow"><feDropShadow dx="0" dy="12" stdDeviation="18" flood-color="rgba(90,50,0,0.22)"/></filter>
        </defs>
        <rect width="500" height="520" fill="url(#bg1)"/>
        <!-- subtle texture lines -->
        <line x1="0" y1="80" x2="500" y2="80" stroke="rgba(196,146,58,0.15)" stroke-width="1"/>
        <line x1="0" y1="200" x2="500" y2="200" stroke="rgba(196,146,58,0.1)" stroke-width="1"/>
        <line x1="0" y1="380" x2="500" y2="380" stroke="rgba(196,146,58,0.1)" stroke-width="1"/>
        <!-- bag body -->
        <g filter="url(#softShadow)">
          <path d="M120 200 Q115 195 110 200 L90 390 Q88 410 110 415 L390 415 Q412 410 410 390 L390 200 Q385 195 380 200 Z" fill="url(#bag1)"/>
          <!-- bag gusset / side depth -->
          <path d="M390 200 L410 210 L430 400 Q432 415 410 415 L390 415 Z" fill="url(#bagside)" opacity=".7"/>
          <!-- bag flap / top fold -->
          <path d="M110 200 Q115 175 130 170 L370 170 Q385 175 390 200 Z" fill="#C4923A"/>
          <path d="M110 200 Q115 183 130 180 L370 180 Q385 183 390 200 Z" fill="#D4A660" opacity=".5"/>
          <!-- stitching line -->
          <path d="M120 205 L380 205" stroke="#E8C880" stroke-width="1.2" stroke-dasharray="6,4" fill="none"/>
          <path d="M108 390 L392 390" stroke="#E8C880" stroke-width="1" stroke-dasharray="6,4" fill="none"/>
          <!-- front pocket -->
          <rect x="175" y="265" width="150" height="105" rx="8" fill="rgba(0,0,0,0.08)"/>
          <rect x="178" y="268" width="144" height="99" rx="6" fill="none" stroke="#E8C880" stroke-width="1" stroke-dasharray="5,4"/>
          <!-- pocket clasp -->
          <ellipse cx="250" cy="265" rx="12" ry="6" fill="#B8860B"/>
          <rect x="247" y="259" width="6" height="8" rx="2" fill="#D4AF37"/>
          <!-- brass hardware - D-rings -->
          <ellipse cx="158" cy="195" rx="10" ry="7" fill="none" stroke="#D4AF37" stroke-width="3"/>
          <ellipse cx="342" cy="195" rx="10" ry="7" fill="none" stroke="#D4AF37" stroke-width="3"/>
          <!-- handles -->
          <path d="M148 192 Q148 120 200 115 Q250 110 300 115 Q352 120 352 192" fill="none" stroke="#A07030" stroke-width="13" stroke-linecap="round"/>
          <path d="M148 192 Q148 122 200 117 Q250 112 300 117 Q352 122 352 192" fill="none" stroke="#C4923A" stroke-width="8" stroke-linecap="round"/>
          <!-- handle stitching -->
          <path d="M158 190 Q158 130 205 125 Q250 120 295 125 Q342 130 342 190" fill="none" stroke="#E8C880" stroke-width="1.2" stroke-dasharray="5,5"/>
        </g>
        <!-- brand tag -->
        <rect x="210" y="310" width="80" height="28" rx="4" fill="#8B5E1A" opacity=".9"/>
        <text x="250" y="328" text-anchor="middle" fill="#F5ECD8" font-family="Georgia,serif" font-size="11" letter-spacing="2">LUXÉ</text>
        <!-- subtle logo watermark in bg -->
        <text x="250" y="480" text-anchor="middle" fill="rgba(196,146,58,0.18)" font-family="Georgia,serif" font-size="48" letter-spacing="8" font-weight="bold">LUXÉ</text>
      </svg>
      <span class="badge-new">New Season</span>
      <span class="badge-sale">−30%</span>
    </div>

    <div class="thumbs">
      <!-- Thumb 1: caramel (active) -->
      <div class="thumb active" onclick="switchView(this,1)" title="Caramel view">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <rect width="120" height="120" fill="#F0E2C4"/>
          <path d="M25 52 Q24 50 22 52 L16 95 Q15 100 22 101 L98 101 Q105 100 104 95 L98 52 Q97 50 95 52 Z" fill="#C4923A"/>
          <path d="M25 52 Q25 45 30 43 L90 43 Q95 45 95 52 Z" fill="#D4A660"/>
          <path d="M34 51 L86 51" stroke="#E8C880" stroke-width="1" stroke-dasharray="4,3" fill="none"/>
          <path d="M33 51 Q33 26 48 24 Q60 22 72 24 Q87 26 87 51" fill="none" stroke="#A07030" stroke-width="5" stroke-linecap="round"/>
          <path d="M33 51 Q33 27 48 25 Q60 23 72 25 Q87 27 87 51" fill="none" stroke="#C4923A" stroke-width="3" stroke-linecap="round"/>
        </svg>
      </div>
      <!-- Thumb 2: close-up handle -->
      <div class="thumb" onclick="switchView(this,2)" title="Handle detail">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <rect width="120" height="120" fill="#EDE4D0"/>
          <path d="M20 80 Q20 30 60 24 Q100 30 100 80" fill="none" stroke="#8B5E1A" stroke-width="20" stroke-linecap="round"/>
          <path d="M20 80 Q20 32 60 26 Q100 32 100 80" fill="none" stroke="#C4923A" stroke-width="12" stroke-linecap="round"/>
          <path d="M20 80 Q20 34 60 28 Q100 34 100 80" fill="none" stroke="#E8C880" stroke-width="1.5" stroke-dasharray="5,5"/>
          <ellipse cx="20" cy="82" rx="8" ry="6" fill="none" stroke="#D4AF37" stroke-width="3"/>
          <ellipse cx="100" cy="82" rx="8" ry="6" fill="none" stroke="#D4AF37" stroke-width="3"/>
        </svg>
      </div>
      <!-- Thumb 3: interior view -->
      <div class="thumb" onclick="switchView(this,3)" title="Interior">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <rect width="120" height="120" fill="#E8DCC8"/>
          <ellipse cx="60" cy="40" rx="48" ry="18" fill="#A07030"/>
          <path d="M12 40 L8 100 Q8 112 60 112 Q112 112 112 100 L108 40 Z" fill="#C9956C"/>
          <ellipse cx="60" cy="40" rx="48" ry="18" fill="#B87840" opacity=".5"/>
          <!-- suede lining hint -->
          <path d="M18 45 L14 98 Q14 108 60 108 Q106 108 106 98 L102 45 Z" fill="#D4A87C" opacity=".6"/>
          <path d="M20 50 L16 96 Q16 105 60 105 Q104 105 104 96 L100 50 Z" fill="#E8C8A0" opacity=".4"/>
          <text x="60" y="82" text-anchor="middle" fill="rgba(139,94,26,0.6)" font-family="Georgia,serif" font-size="9" letter-spacing="2">SUEDE</text>
        </svg>
      </div>
      <!-- Thumb 4: midnight colour -->
      <div class="thumb" onclick="switchView(this,4)" title="Midnight colour">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <rect width="120" height="120" fill="#2C2420"/>
          <path d="M25 52 Q24 50 22 52 L16 95 Q15 100 22 101 L98 101 Q105 100 104 95 L98 52 Q97 50 95 52 Z" fill="#3D3028"/>
          <path d="M25 52 Q25 45 30 43 L90 43 Q95 45 95 52 Z" fill="#4A3830"/>
          <path d="M34 51 L86 51" stroke="#8B7355" stroke-width="1" stroke-dasharray="4,3" fill="none"/>
          <path d="M33 51 Q33 26 48 24 Q60 22 72 24 Q87 26 87 51" fill="none" stroke="#2C2420" stroke-width="5" stroke-linecap="round"/>
          <path d="M33 51 Q33 27 48 25 Q60 23 72 25 Q87 27 87 51" fill="none" stroke="#4A3830" stroke-width="3" stroke-linecap="round"/>
          <ellipse cx="38" cy="50" rx="6" ry="4" fill="none" stroke="#D4AF37" stroke-width="2"/>
          <ellipse cx="82" cy="50" rx="6" ry="4" fill="none" stroke="#D4AF37" stroke-width="2"/>
        </svg>
      </div>
    </div>
  </div>

  <!-- RIGHT: DETAIL CARD -->
  <div class="det-card">
    <div class="brand-tag">Luxé Maison · Exclusive</div>
    <h1 class="pname">Riviera<br>Leather Tote</h1>
    <div class="psub">Full-grain Italian leather, handcrafted</div>
    <div class="rating-row">
      <div class="stars">★★★★★</div>
      <div class="rcount">4.9 · 214 reviews</div>
    </div>
    <div class="div"></div>
    <p class="desc">Crafted from the finest full-grain Italian leather, the Riviera Tote is a statement of effortless elegance. Hand-stitched by Florentine artisans, it features solid brass hardware, a champagne suede-lined interior, and a removable zip pouch. Designed to last a lifetime.</p>

    <div class="price-row">
      <span class="price-now">$189</span>
      <span class="price-was">$270</span>
      <span class="disc-pill">30% OFF</span>
    </div>
    <div class="save-note">You save $81 · Sale ends Sunday midnight</div>

    <div class="sec-lbl" id="colorLbl">Color — <span style="color:var(--ink);font-weight:500">Caramel</span></div>
    <div class="colors">
      <button class="csw active" style="background:#C4923A" title="Caramel" onclick="pickColor(this,'Caramel')"></button>
      <button class="csw" style="background:#2C2825" title="Midnight" onclick="pickColor(this,'Midnight')"></button>
      <button class="csw" style="background:#8B5A5A" title="Rosewood" onclick="pickColor(this,'Rosewood')"></button>
      <button class="csw" style="background:#B5B0AB" title="Stone" onclick="pickColor(this,'Stone')"></button>
      <button class="csw" style="background:#4A6741" title="Forest" onclick="pickColor(this,'Forest')"></button>
    </div>

    <div class="sec-lbl">Size</div>
    <div class="sizes">
      <button class="sz" onclick="pickSize(this)">XS</button>
      <button class="sz active" onclick="pickSize(this)">S</button>
      <button class="sz" onclick="pickSize(this)">M</button>
      <button class="sz" onclick="pickSize(this)">L</button>
      <button class="sz" onclick="pickSize(this)">XL</button>
    </div>

    <div class="qty-row">
      <div class="qty-ctrl">
        <button class="qbtn" onclick="chQty(-1)">−</button>
        <div class="qnum" id="qn">1</div>
        <button class="qbtn" onclick="chQty(1)">+</button>
      </div>
      <div class="stock"><div class="sdot"></div>Only 6 left in stock</div>
    </div>

    <div class="cta-stack">
      <button class="btn-p" id="cartBtn" onclick="addCart()">
        <svg viewBox="0 0 24 24"><path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 01-8 0"/></svg>
        Add to Cart
      </button>
      <button class="btn-s">
        <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><polyline points="12 8 12 12 14 14"/></svg>
        Buy Now · Express Checkout
      </button>
    </div>

    <div class="util-row">
      <button class="util" id="wishBtn" onclick="toggleWish()">
        <svg viewBox="0 0 24 24"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg>
        Save to Wishlist
      </button>
      <button class="util">
        <svg viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
        Share
      </button>
      <button class="util">
        <svg viewBox="0 0 24 24"><path d="M10 13a5 5 0 007.54.54l3-3a5 5 0 00-7.07-7.07l-1.72 1.71"/><path d="M14 11a5 5 0 00-7.54-.54l-3 3a5 5 0 007.07 7.07l1.71-1.71"/></svg>
        Copy link
      </button>
    </div>

    <div class="features">
      <div class="fi">
        <div class="ficon"><svg viewBox="0 0 24 24"><rect x="1" y="3" width="15" height="13" rx="2"/><path d="M16 8h4l3 3v5h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg></div>
        <div class="ft"><strong>Free Shipping</strong><span>On orders over $100</span></div>
      </div>
      <div class="fi">
        <div class="ficon"><svg viewBox="0 0 24 24"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 102.13-9.36L1 10"/></svg></div>
        <div class="ft"><strong>Easy Returns</strong><span>30-day return policy</span></div>
      </div>
      <div class="fi">
        <div class="ficon"><svg viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg></div>
        <div class="ft"><strong>Secure Payment</strong><span>SSL encrypted checkout</span></div>
      </div>
      <div class="fi">
        <div class="ficon"><svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></div>
        <div class="ft"><strong>2-Year Warranty</strong><span>Craftsmanship guaranteed</span></div>
      </div>
    </div>
  </div>
</div>

<script>
// SVG content for each view
const views = {
  1: `<svg id="mainSvg" viewBox="0 0 500 520" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" style="min-height:460px;width:100%;height:100%;display:block;transition:transform .6s ease"><defs><linearGradient id="bg1" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#F5ECD8"/><stop offset="100%" stop-color="#E8D5B0"/></linearGradient><linearGradient id="bag1" x1="0%" y1="0%" x2="60%" y2="100%"><stop offset="0%" stop-color="#D4A660"/><stop offset="100%" stop-color="#A07030"/></linearGradient><linearGradient id="bagside" x1="0%" y1="0%" x2="100%" y2="0%"><stop offset="0%" stop-color="#8B5E1A"/><stop offset="100%" stop-color="#C4923A"/></linearGradient><filter id="sh"><feDropShadow dx="0" dy="12" stdDeviation="18" flood-color="rgba(90,50,0,0.22)"/></filter></defs><rect width="500" height="520" fill="url(#bg1)"/><line x1="0" y1="80" x2="500" y2="80" stroke="rgba(196,146,58,0.15)" stroke-width="1"/><line x1="0" y1="200" x2="500" y2="200" stroke="rgba(196,146,58,0.1)" stroke-width="1"/><line x1="0" y1="380" x2="500" y2="380" stroke="rgba(196,146,58,0.1)" stroke-width="1"/><g filter="url(#sh)"><path d="M120 200 Q115 195 110 200 L90 390 Q88 410 110 415 L390 415 Q412 410 410 390 L390 200 Q385 195 380 200 Z" fill="url(#bag1)"/><path d="M390 200 L410 210 L430 400 Q432 415 410 415 L390 415 Z" fill="url(#bagside)" opacity=".7"/><path d="M110 200 Q115 175 130 170 L370 170 Q385 175 390 200 Z" fill="#C4923A"/><path d="M110 200 Q115 183 130 180 L370 180 Q385 183 390 200 Z" fill="#D4A660" opacity=".5"/><path d="M120 205 L380 205" stroke="#E8C880" stroke-width="1.2" stroke-dasharray="6,4" fill="none"/><path d="M108 390 L392 390" stroke="#E8C880" stroke-width="1" stroke-dasharray="6,4" fill="none"/><rect x="175" y="265" width="150" height="105" rx="8" fill="rgba(0,0,0,0.08)"/><rect x="178" y="268" width="144" height="99" rx="6" fill="none" stroke="#E8C880" stroke-width="1" stroke-dasharray="5,4"/><ellipse cx="250" cy="265" rx="12" ry="6" fill="#B8860B"/><rect x="247" y="259" width="6" height="8" rx="2" fill="#D4AF37"/><ellipse cx="158" cy="195" rx="10" ry="7" fill="none" stroke="#D4AF37" stroke-width="3"/><ellipse cx="342" cy="195" rx="10" ry="7" fill="none" stroke="#D4AF37" stroke-width="3"/><path d="M148 192 Q148 120 200 115 Q250 110 300 115 Q352 120 352 192" fill="none" stroke="#A07030" stroke-width="13" stroke-linecap="round"/><path d="M148 192 Q148 122 200 117 Q250 112 300 117 Q352 122 352 192" fill="none" stroke="#C4923A" stroke-width="8" stroke-linecap="round"/><path d="M158 190 Q158 130 205 125 Q250 120 295 125 Q342 130 342 190" fill="none" stroke="#E8C880" stroke-width="1.2" stroke-dasharray="5,5"/></g><rect x="210" y="310" width="80" height="28" rx="4" fill="#8B5E1A" opacity=".9"/><text x="250" y="328" text-anchor="middle" fill="#F5ECD8" font-family="Georgia,serif" font-size="11" letter-spacing="2">LUXÉ</text><text x="250" y="490" text-anchor="middle" fill="rgba(196,146,58,0.15)" font-family="Georgia,serif" font-size="52" letter-spacing="8" font-weight="bold">LUXÉ</text></svg>`,

  2: `<svg id="mainSvg" viewBox="0 0 500 520" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" style="min-height:460px;width:100%;height:100%;display:block;transition:transform .6s ease"><defs><linearGradient id="hbg" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#EDE0C4"/><stop offset="100%" stop-color="#D9C8A0"/></linearGradient></defs><rect width="500" height="520" fill="url(#hbg)"/><text x="250" y="480" text-anchor="middle" fill="rgba(196,146,58,0.12)" font-family="Georgia,serif" font-size="38" letter-spacing="6">HANDLE DETAIL</text><path d="M60 420 Q60 100 250 60 Q440 100 440 420" fill="none" stroke="#7A4F18" stroke-width="52" stroke-linecap="round"/><path d="M60 420 Q60 105 250 65 Q440 105 440 420" fill="none" stroke="#C4923A" stroke-width="36" stroke-linecap="round"/><path d="M60 420 Q60 110 250 70 Q440 110 440 420" fill="none" stroke="#D4A660" stroke-width="20" stroke-linecap="round"/><path d="M68 415 Q68 118 250 78 Q432 118 432 415" fill="none" stroke="#E8C880" stroke-width="1.8" stroke-dasharray="10,8"/><ellipse cx="60" cy="425" rx="30" ry="22" fill="none" stroke="#D4AF37" stroke-width="5"/><rect x="48" y="403" width="12" height="16" rx="3" fill="#D4AF37"/><ellipse cx="440" cy="425" rx="30" ry="22" fill="none" stroke="#D4AF37" stroke-width="5"/><rect x="440" y="403" width="12" height="16" rx="3" fill="#D4AF37"/><text x="250" y="280" text-anchor="middle" fill="rgba(139,94,26,0.4)" font-family="Georgia,serif" font-size="13" letter-spacing="3">FULL-GRAIN LEATHER</text></svg>`,

  3: `<svg id="mainSvg" viewBox="0 0 500 520" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" style="min-height:460px;width:100%;height:100%;display:block;transition:transform .6s ease"><defs><linearGradient id="ibg" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#E8DCC8"/><stop offset="100%" stop-color="#D9C8A8"/></linearGradient><linearGradient id="int" x1="0%" y1="0%" x2="0%" y2="100%"><stop offset="0%" stop-color="#C9956C"/><stop offset="100%" stop-color="#A87040"/></linearGradient></defs><rect width="500" height="520" fill="url(#ibg)"/><ellipse cx="250" cy="120" rx="210" ry="78" fill="#A07030"/><path d="M40 120 L20 430 Q18 470 250 470 Q482 470 480 430 L460 120 Z" fill="url(#int)"/><ellipse cx="250" cy="120" rx="210" ry="78" fill="#B87840" opacity=".4"/><path d="M52 128 L34 422 Q32 460 250 460 Q468 460 466 422 L448 128 Z" fill="#D4A87C" opacity=".55"/><path d="M65 136 L48 414 Q46 450 250 450 Q454 450 452 414 L435 136 Z" fill="#E8C8A0" opacity=".45"/><rect x="130" y="220" width="240" height="160" rx="10" fill="rgba(139,94,26,0.12)"/><rect x="133" y="223" width="234" height="154" rx="8" fill="none" stroke="rgba(212,175,55,0.5)" stroke-width="1.5" stroke-dasharray="7,5"/><text x="250" y="295" text-anchor="middle" fill="rgba(139,94,26,0.55)" font-family="Georgia,serif" font-size="12" letter-spacing="3">SUEDE LINING</text><text x="250" y="315" text-anchor="middle" fill="rgba(139,94,26,0.4)" font-family="Georgia,serif" font-size="10" letter-spacing="2">CHAMPAGNE</text><rect x="200" y="340" width="100" height="24" rx="5" fill="rgba(139,94,26,0.15)"/><text x="250" y="357" text-anchor="middle" fill="rgba(139,94,26,0.6)" font-family="Georgia,serif" font-size="10" letter-spacing="2">ZIP POUCH</text><text x="250" y="490" text-anchor="middle" fill="rgba(196,146,58,0.15)" font-family="Georgia,serif" font-size="38" letter-spacing="6">INTERIOR</text></svg>`,

  4: `<svg id="mainSvg" viewBox="0 0 500 520" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" style="min-height:460px;width:100%;height:100%;display:block;transition:transform .6s ease"><defs><linearGradient id="dbg" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#2C2420"/><stop offset="100%" stop-color="#1A1410"/></linearGradient><linearGradient id="dbag" x1="0%" y1="0%" x2="60%" y2="100%"><stop offset="0%" stop-color="#4A3828"/><stop offset="100%" stop-color="#2C2018"/></linearGradient><filter id="glow"><feDropShadow dx="0" dy="8" stdDeviation="14" flood-color="rgba(212,175,55,0.15)"/></filter></defs><rect width="500" height="520" fill="url(#dbg)"/><line x1="0" y1="80" x2="500" y2="80" stroke="rgba(212,175,55,0.08)" stroke-width="1"/><line x1="0" y1="380" x2="500" y2="380" stroke="rgba(212,175,55,0.06)" stroke-width="1"/><g filter="url(#glow)"><path d="M120 200 Q115 195 110 200 L90 390 Q88 410 110 415 L390 415 Q412 410 410 390 L390 200 Q385 195 380 200 Z" fill="url(#dbag)"/><path d="M390 200 L410 210 L430 400 Q432 415 410 415 L390 415 Z" fill="#3A2C1C" opacity=".7"/><path d="M110 200 Q115 175 130 170 L370 170 Q385 175 390 200 Z" fill="#3D3028"/><path d="M120 205 L380 205" stroke="#8B7355" stroke-width="1.2" stroke-dasharray="6,4" fill="none"/><path d="M108 390 L392 390" stroke="#8B7355" stroke-width="1" stroke-dasharray="6,4" fill="none"/><rect x="175" y="265" width="150" height="105" rx="8" fill="rgba(0,0,0,0.3)"/><rect x="178" y="268" width="144" height="99" rx="6" fill="none" stroke="rgba(212,175,55,0.4)" stroke-width="1" stroke-dasharray="5,4"/><ellipse cx="250" cy="265" rx="12" ry="6" fill="#8B6914"/><rect x="247" y="259" width="6" height="8" rx="2" fill="#D4AF37"/><ellipse cx="158" cy="195" rx="10" ry="7" fill="none" stroke="#D4AF37" stroke-width="3"/><ellipse cx="342" cy="195" rx="10" ry="7" fill="none" stroke="#D4AF37" stroke-width="3"/><path d="M148 192 Q148 120 200 115 Q250 110 300 115 Q352 120 352 192" fill="none" stroke="#2C2018" stroke-width="13" stroke-linecap="round"/><path d="M148 192 Q148 122 200 117 Q250 112 300 117 Q352 122 352 192" fill="none" stroke="#3D3028" stroke-width="8" stroke-linecap="round"/><path d="M158 190 Q158 130 205 125 Q250 120 295 125 Q342 130 342 190" fill="none" stroke="#8B7355" stroke-width="1.2" stroke-dasharray="5,5"/></g><rect x="210" y="310" width="80" height="28" rx="4" fill="rgba(212,175,55,0.2)"/><text x="250" y="328" text-anchor="middle" fill="#D4AF37" font-family="Georgia,serif" font-size="11" letter-spacing="2">LUXÉ</text><text x="250" y="490" text-anchor="middle" fill="rgba(212,175,55,0.1)" font-family="Georgia,serif" font-size="52" letter-spacing="8" font-weight="bold">LUXÉ</text></svg>`
};

let qty = 1;

function switchView(thumb, n) {
  document.querySelectorAll('.thumb').forEach(t => t.classList.remove('active'));
  thumb.classList.add('active');
  const wrap = document.getElementById('mainWrap');
  const old = document.getElementById('mainSvg');
  if (old) { old.style.opacity='0'; old.style.transform='scale(0.97)'; }
  setTimeout(() => {
    const tmp = document.createElement('div');
    tmp.innerHTML = views[n];
    const newSvg = tmp.firstChild;
    newSvg.style.opacity = '0';
    newSvg.style.transform = 'scale(1.02)';
    newSvg.style.transition = 'opacity .35s ease, transform .35s ease';
    if (old) old.replaceWith(newSvg);
    else wrap.insertBefore(newSvg, wrap.firstChild);
    requestAnimationFrame(() => { newSvg.style.opacity='1'; newSvg.style.transform='scale(1)'; });
  }, 180);
}

function pickColor(el, name) {
  document.querySelectorAll('.csw').forEach(s => s.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('colorLbl').innerHTML = 'Color — <span style="color:var(--ink);font-weight:500">' + name + '</span>';
  if (name === 'Midnight') switchView(document.querySelectorAll('.thumb')[3], 4);
  else switchView(document.querySelectorAll('.thumb')[0], 1);
}

function pickSize(el) {
  document.querySelectorAll('.sz').forEach(b => b.classList.remove('active'));
  el.classList.add('active');
}

function chQty(d) {
  qty = Math.max(1, Math.min(10, qty + d));
  document.getElementById('qn').textContent = qty;
}

function addCart() {
  const btn = document.getElementById('cartBtn');
  btn.style.background = '#3A8A3A';
  btn.innerHTML = '<svg viewBox="0 0 24 24" style="width:18px;height:18px;stroke:white;fill:none;stroke-width:2.2"><polyline points="20 6 9 17 4 12"/></svg> Added to Cart!';
  setTimeout(() => {
    btn.style.background = '';
    btn.innerHTML = '<svg viewBox="0 0 24 24" style="width:18px;height:18px;stroke:white;fill:none;stroke-width:1.8"><path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 01-8 0"/></svg> Add to Cart';
  }, 2200);
}

let wished = false;
function toggleWish() {
  wished = !wished;
  const btn = document.getElementById('wishBtn');
  const svg = btn.querySelector('svg path');
  if (wished) {
    svg.style.fill = '#C94040'; svg.style.stroke = '#C94040';
    btn.style.color = '#C94040';
    btn.lastChild.textContent = ' Saved!';
  } else {
    svg.style.fill = 'none'; svg.style.stroke = 'currentColor';
    btn.style.color = '';
    btn.lastChild.textContent = ' Save to Wishlist';
  }
}
</script>
</body>
</html>

