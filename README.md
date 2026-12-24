<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="DealHub helps you discover useful products, standout finds, and deals across tech, home, lifestyle, gaming, and more.">
<title>DealHub — Discover Your Next Favorite</title>
<style>
:root{--ink:#172033;--muted:#697386;--blue:#315efb;--blue2:#2448d8;--line:#e8ebf2;--soft:#f5f7fb;--white:#fff;--dark:#111827;--green:#14845b;--radius:18px;--shadow:0 14px 40px rgba(24,39,75,.08)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:#fff;color:var(--ink);font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;line-height:1.5}a{color:inherit;text-decoration:none}button,input,select{font:inherit}.container{width:min(1160px,calc(100% - 40px));margin:auto}
.announcement{background:#101827;color:#dbe4ff;text-align:center;padding:9px 16px;font-size:12px;letter-spacing:.02em}.announcement strong{color:#fff}
header{position:sticky;top:0;z-index:20;background:rgba(255,255,255,.94);backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
.nav{height:76px;display:flex;align-items:center;justify-content:space-between;gap:24px}.logo{font-size:25px;font-weight:850;letter-spacing:-1.2px}.logo span{color:var(--blue)}.navlinks{display:flex;align-items:center;gap:28px;color:#596275;font-size:14px;font-weight:600}.navlinks a:hover{color:var(--blue)}.navright{display:flex;align-items:center;gap:12px}.search{position:relative}.search input{width:220px;border:1px solid var(--line);background:var(--soft);border-radius:999px;padding:11px 15px 11px 38px;outline:none;font-size:13px}.search:before{content:"⌕";position:absolute;left:14px;top:6px;font-size:22px;color:#8791a4}.mobile-menu{display:none;border:0;background:transparent;font-size:24px}
.hero{padding:66px 0 56px;background:radial-gradient(ellipse at 78% 18%,rgba(49,94,251,.13),transparent 35%),linear-gradient(180deg,#f7f9ff,#fff)}
.hero-grid{display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:54px}.eyebrow{display:inline-flex;align-items:center;gap:8px;background:#eaf0ff;color:#2448d8;padding:7px 12px;border-radius:999px;font-size:11px;font-weight:800;letter-spacing:.08em;text-transform:uppercase}.dot{width:7px;height:7px;border-radius:50%;background:var(--blue)}
h1{font-size:clamp(42px,5.5vw,66px);line-height:1.04;letter-spacing:-3px;margin:19px 0 18px;max-width:650px}h1 span{color:var(--blue)}.hero-copy{font-size:17px;color:var(--muted);max-width:510px;margin:0 0 28px}.actions{display:flex;gap:12px;flex-wrap:wrap}.btn{display:inline-flex;align-items:center;justify-content:center;border:0;border-radius:999px;padding:13px 20px;font-weight:750;font-size:14px;cursor:pointer;transition:.2s}.btn-primary{background:var(--blue);color:white;box-shadow:0 8px 18px rgba(49,94,251,.2)}.btn-primary:hover{background:var(--blue2);transform:translateY(-1px)}.btn-secondary{background:white;border:1px solid var(--line);color:var(--ink)}.btn-secondary:hover{border-color:#b8c5ff;color:var(--blue)}
.hero-art{position:relative;min-height:390px;display:grid;place-items:center}.hero-panel{width:min(100%,460px);height:350px;border-radius:28px;background:linear-gradient(140deg,#172554,#315efb);padding:25px;position:relative;overflow:hidden;box-shadow:0 25px 60px rgba(49,94,251,.22);color:white}.hero-panel:before,.hero-panel:after{content:"";position:absolute;border:1px solid rgba(255,255,255,.18);border-radius:50%}.hero-panel:before{width:360px;height:360px;right:-130px;top:-160px}.hero-panel:after{width:270px;height:270px;left:-130px;bottom:-150px}.panel-top{display:flex;justify-content:space-between;align-items:center;font-size:12px;color:#dce5ff}.panel-title{font-size:29px;line-height:1.1;font-weight:800;letter-spacing:-1px;max-width:250px;margin-top:28px}.panel-sub{color:#dce5ff;font-size:13px;margin-top:10px}.floating-card{position:absolute;background:white;color:var(--ink);border-radius:16px;padding:13px 15px;box-shadow:var(--shadow);display:flex;align-items:center;gap:11px;font-size:12px;font-weight:750}.floating-card small{display:block;color:var(--muted);font-weight:500}.float-one{right:-15px;top:75px}.float-two{left:-12px;bottom:44px}.float-icon{width:40px;height:40px;border-radius:12px;display:grid;place-items:center;background:#edf1ff;font-size:21px}
.trust{border-top:1px solid var(--line);border-bottom:1px solid var(--line);padding:17px 0}.trust-inner{display:flex;justify-content:center;gap:48px;flex-wrap:wrap;color:#778195;font-size:12px;font-weight:700;letter-spacing:.04em}.trust-inner span{display:flex;gap:8px;align-items:center}
section{padding:68px 0}.section-head{display:flex;align-items:end;justify-content:space-between;gap:20px;margin-bottom:25px}.kicker{font-size:11px;color:var(--blue);font-weight:850;letter-spacing:.12em;text-transform:uppercase}.section-head h2{font-size:32px;letter-spacing:-1.2px;margin:6px 0 0}.section-head p{color:var(--muted);font-size:14px;margin:6px 0 0}.text-link{color:var(--blue);font-weight:750;font-size:13px}
.category-grid{display:grid;grid-template-columns:repeat(6,1fr);gap:13px}.category{border:1px solid var(--line);border-radius:16px;padding:20px 12px;text-align:center;transition:.2s;background:white}.category:hover,.category.active{border-color:#b9c7ff;background:#f6f8ff;transform:translateY(-2px)}.category-icon{width:52px;height:52px;border-radius:15px;background:#f0f3ff;display:grid;place-items:center;font-size:25px;margin:0 auto 11px}.category strong{display:block;font-size:13px}.category small{color:var(--muted);font-size:11px}
.products-section{background:#f8f9fc}.toolbar{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:22px}.chip{border:1px solid var(--line);background:white;color:#596275;padding:8px 14px;border-radius:999px;font-size:12px;font-weight:700;cursor:pointer}.chip.active,.chip:hover{background:#eaf0ff;border-color:#c8d4ff;color:#2448d8}.sort{margin-left:auto;border:1px solid var(--line);background:white;border-radius:999px;padding:9px 13px;color:#596275;font-size:12px}
.product-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}.product{background:white;border:1px solid var(--line);border-radius:17px;overflow:hidden;transition:.2s;display:flex;flex-direction:column}.product:hover{transform:translateY(-4px);box-shadow:var(--shadow)}.product-image{height:190px;background:linear-gradient(135deg,#eef2ff,#f8f9fc);display:grid;place-items:center;position:relative;overflow:hidden}.product-image img{width:100%;height:100%;object-fit:cover}.placeholder-art{font-size:62px;filter:drop-shadow(0 12px 12px rgba(20,30,60,.13))}.tag{position:absolute;top:12px;left:12px;background:white;border-radius:999px;padding:5px 9px;font-size:10px;font-weight:800;color:#3152ce}.product-body{padding:16px;display:flex;flex-direction:column;flex:1}.product-category{font-size:10px;text-transform:uppercase;letter-spacing:.1em;color:#8791a4;font-weight:800}.product h3{font-size:15px;margin:5px 0 6px;letter-spacing:-.2px}.product p{font-size:12px;color:var(--muted);margin:0 0 14px;min-height:36px}.product-bottom{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-top:auto}.price{font-weight:850;font-size:15px}.price small{display:block;color:#929bad;font-size:10px;font-weight:500}.shop-btn{background:#edf1ff;color:#2448d8;border-radius:999px;padding:9px 12px;font-size:11px;font-weight:800}.shop-btn:hover{background:var(--blue);color:white}.empty{grid-column:1/-1;text-align:center;padding:45px;color:var(--muted)}
.promo{padding:0 0 68px}.promo-box{background:linear-gradient(115deg,#172554,#315efb);border-radius:24px;padding:38px 44px;color:white;display:flex;align-items:center;justify-content:space-between;gap:24px;overflow:hidden;position:relative}.promo-box:after{content:"";position:absolute;width:300px;height:300px;border:1px solid rgba(255,255,255,.18);border-radius:50%;right:20%;top:-210px}.promo-box h2{font-size:29px;letter-spacing:-1px;margin:0 0 7px}.promo-box p{color:#dce5ff;margin:0;font-size:14px}.promo-box .btn{background:white;color:#2448d8;position:relative;z-index:1;white-space:nowrap}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:55px;align-items:center}.about-visual{background:#f0f3ff;border-radius:22px;min-height:280px;display:grid;place-items:center;font-size:90px}.about-copy h2{font-size:32px;letter-spacing:-1.2px;margin:7px 0 12px}.about-copy p{color:var(--muted);font-size:14px}.benefits{display:grid;gap:12px;margin-top:20px}.benefit{display:flex;gap:11px;align-items:center;font-size:13px;font-weight:700}.check{width:25px;height:25px;border-radius:50%;background:#e8f7f0;color:var(--green);display:grid;place-items:center;font-size:13px}
.disclosure{background:#f8f9fc;border:1px solid var(--line);border-radius:14px;padding:16px 18px;color:#697386;font-size:11px;line-height:1.6;margin-top:28px}
footer{background:#101827;color:#dbe2f1;padding:42px 0 22px}.footer-top{display:flex;justify-content:space-between;gap:30px;flex-wrap:wrap;padding-bottom:28px}.footer-brand{max-width:330px}.footer-brand .logo{color:white}.footer-brand p{font-size:12px;color:#aab4c7}.footer-links{display:flex;gap:55px}.footer-col strong{display:block;color:white;font-size:12px;margin-bottom:12px}.footer-col a{display:block;color:#aab4c7;font-size:12px;margin:8px 0}.footer-bottom{border-top:1px solid #2b3445;padding-top:18px;display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap;color:#8792a6;font-size:10px}
@media(max-width:900px){.hero-grid{gap:25px}.category-grid{grid-template-columns:repeat(3,1fr)}.product-grid{grid-template-columns:repeat(2,1fr)}.navlinks{gap:15px}.search input{width:175px}}
@media(max-width:650px){.container{width:min(100% - 28px,1160px)}.nav{height:65px}.navlinks{display:none}.mobile-menu{display:block}.search input{width:145px}.hero{padding:48px 0 38px}.hero-grid{grid-template-columns:1fr}.hero-art{min-height:320px}.hero-panel{height:290px}.float-one{right:0}.float-two{left:0;bottom:20px}h1{letter-spacing:-2px}.trust-inner{gap:16px}.trust-inner span{font-size:10px}section{padding:50px 0}.section-head{align-items:start;flex-direction:column}.section-head h2{font-size:27px}.category-grid{grid-template-columns:repeat(3,1fr);gap:9px}.category{padding:15px 5px}.category-icon{width:45px;height:45px}.product-grid{gap:11px}.product-image{height:145px}.product-body{padding:12px}.product h3{font-size:13px}.product p{font-size:11px}.product-bottom{align-items:start;flex-direction:column}.shop-btn{width:100%;text-align:center}.promo-box{padding:28px 23px;align-items:start;flex-direction:column}.promo-box h2{font-size:25px}.about-grid{grid-template-columns:1fr;gap:25px}.about-visual{min-height:200px}.footer-links{gap:25px}}
</style>
</head>
<body>
<div class="announcement">✨ Fresh finds, useful products, and deals worth discovering — <strong>all in one hub.</strong></div>
<header>
  <div class="container nav">
    <a class="logo" href="#">Deal<span>Hub</span>.</a>
    <nav class="navlinks"><a href="#home">Home</a><a href="#categories">Categories</a><a href="#products">Products</a><a href="#about">About</a></nav>
    <div class="navright">
      <label class="search"><input id="searchInput" type="search" placeholder="Search products..." aria-label="Search products"></label>
      <button class="mobile-menu" id="menuBtn" aria-label="Scroll to categories">☰</button>
    </div>
  </div>
</header>
<main>
<section class="hero" id="home">
  <div class="container hero-grid">
    <div>
      <div class="eyebrow"><span class="dot"></span> YOUR EVERYDAY DISCOVERY DESTINATION</div>
      <h1>Good finds.<br><span>Great choices.</span></h1>
      <p class="hero-copy">Explore hand-picked products across tech, gaming, home, lifestyle, and more. Find something useful, discover something new, and shop with confidence.</p>
      <div class="actions"><a class="btn btn-primary" href="#products">Explore products&nbsp; →</a><a class="btn btn-secondary" href="#categories">Browse categories</a></div>
    </div>
    <div class="hero-art">
      <div class="hero-panel"><div class="panel-top"><strong>DEALHUB PICKS</strong><span>CURATED FOR YOU ↗</span></div><div class="panel-title">A smarter way to discover what you love.</div><div class="panel-sub">Useful finds. Fresh inspiration. One place to explore.</div></div>
      <div class="floating-card float-one"><div class="float-icon">🎧</div><div>Tech & gadgets<small>Explore the latest finds</small></div></div>
      <div class="floating-card float-two"><div class="float-icon">🏡</div><div>Home essentials<small>Make every day better</small></div></div>
    </div>
  </div>
</section>
<div class="trust"><div class="container trust-inner"><span>✦ HAND-PICKED FINDS</span><span>✓ EASY TO EXPLORE</span><span>⌂ MULTIPLE CATEGORIES</span><span>♡ NEW PICKS ADDED</span></div></div>
<section id="categories"><div class="container">
  <div class="section-head"><div><div class="kicker">Explore by interest</div><h2>Find your category</h2><p>A little inspiration for whatever you're shopping for.</p></div><a class="text-link" href="#products">View all products →</a></div>
  <div class="category-grid" id="categoryGrid">
    <button class="category active" data-category="All"><span class="category-icon">✨</span><strong>Everything</strong><small>All picks</small></button>
    <button class="category" data-category="Tech"><span class="category-icon">💻</span><strong>Tech</strong><small>Smart finds</small></button>
    <button class="category" data-category="Gaming"><span class="category-icon">🎮</span><strong>Gaming</strong><small>Level up</small></button>
    <button class="category" data-category="Home"><span class="category-icon">🏡</span><strong>Home</strong><small>Everyday living</small></button>
    <button class="category" data-category="Fashion"><span class="category-icon">👟</span><strong>Fashion</strong><small>Style picks</small></button>
    <button class="category" data-category="Lifestyle"><span class="category-icon">🌿</span><strong>Lifestyle</strong><small>Daily essentials</small></button>
  </div>
</div></section>
<section class="products-section" id="products"><div class="container">
  <div class="section-head"><div><div class="kicker">The DealHub edit</div><h2>Featured products</h2><p>Explore the latest picks. Product details and prices are placeholders until you add your items.</p></div></div>
  <div class="toolbar" id="filterBar">
    <button class="chip active" data-filter="All">All</button><button class="chip" data-filter="Tech">Tech</button><button class="chip" data-filter="Gaming">Gaming</button><button class="chip" data-filter="Home">Home</button><button class="chip" data-filter="Fashion">Fashion</button><button class="chip" data-filter="Lifestyle">Lifestyle</button>
    <select class="sort" id="sortSelect" aria-label="Sort products"><option value="featured">Sort: Featured</option><option value="az">Name: A to Z</option></select>
  </div>
  <div class="product-grid" id="productGrid"></div>
  <div class="disclosure"><strong>Affiliate disclosure:</strong> DealHub may earn a commission when you purchase through links on this website, at no additional cost to you. As an affiliate, we may receive compensation from qualifying purchases. Product availability, descriptions, and prices should be confirmed on the retailer's website.</div>
</div></section>
<div class="promo"><div class="container"><div class="promo-box"><div><h2>Your next great find is waiting.</h2><p>Browse the collection and discover something worth adding to your cart.</p></div><a class="btn" href="#products">Shop the picks&nbsp; →</a></div></div></div>
<section id="about"><div class="container about-grid">
  <div class="about-visual">🛍️</div>
  <div class="about-copy"><div class="kicker">A little about us</div><h2>Shopping inspiration, made simple.</h2><p>DealHub brings interesting products together in one easy-to-browse place. From everyday essentials to fun upgrades, our goal is to help you discover items you may love.</p><div class="benefits"><div class="benefit"><span class="check">✓</span> Browse a variety of product categories</div><div class="benefit"><span class="check">✓</span> Find product details in one place</div><div class="benefit"><span class="check">✓</span> Visit retailers directly to complete your purchase</div></div></div>
</div></section>
</main>
<footer><div class="container">
  <div class="footer-top"><div class="footer-brand"><a class="logo" href="#">Deal<span>Hub</span>.</a><p>Discover useful products, fresh finds, and inspiration for everyday shopping.</p></div><div class="footer-links"><div class="footer-col"><strong>Explore</strong><a href="#home">Home</a><a href="#categories">Categories</a><a href="#products">Products</a></div><div class="footer-col"><strong>Information</strong><a href="#about">About DealHub</a><a href="#disclosure">Affiliate disclosure</a><a href="mailto:hello@yourdomain.com">Contact</a></div></div></div>
  <div class="footer-bottom"><span>© <span id="year"></span> DealHub. All rights reserved.</span><span>Some links may be affiliate links.</span></div>
</div></footer>
<script>
// Replace each example product with your own item, description, image URL, and affiliate URL.
const products = [
 {name:"Wireless Headphones",category:"Tech",description:"A placeholder for a great everyday audio pick.",price:"Add price",icon:"🎧",tag:"Popular",url:"#"},
 {name:"Compact Bluetooth Speaker",category:"Tech",description:"Portable sound for home, work, or weekends.",price:"Add price",icon:"🔊",tag:"Featured",url:"#"},
 {name:"Gaming Keyboard",category:"Gaming",description:"A placeholder pick for a cleaner gaming setup.",price:"Add price",icon:"⌨️",tag:"Gamer pick",url:"#"},
 {name:"RGB Gaming Mouse",category:"Gaming",description:"An accessory idea for your desk and setup.",price:"Add price",icon:"🖱️",tag:"Trending",url:"#"},
 {name:"LED Desk Lamp",category:"Home",description:"A simple upgrade for your workspace or bedside.",price:"Add price",icon:"💡",tag:"Everyday find",url:"#"},
 {name:"Insulated Water Bottle",category:"Lifestyle",description:"A reusable everyday essential to take anywhere.",price:"Add price",icon:"🥤",tag:"Staff pick",url:"#"},
 {name:"Everyday Sneakers",category:"Fashion",description:"A placeholder for a comfortable style pick.",price:"Add price",icon:"👟",tag:"Style pick",url:"#"},
 {name:"Desk Organizer",category:"Home",description:"Keep your everyday workspace neat and tidy.",price:"Add price",icon:"🗂️",tag:"Useful find",url:"#"}
];
let activeFilter="All";
const grid=document.getElementById("productGrid");
function render(){
 const query=document.getElementById("searchInput").value.trim().toLowerCase();
 let list=products.filter(p=>(activeFilter==="All"||p.category===activeFilter)&&(p.name+" "+p.description+" "+p.category).toLowerCase().includes(query));
 if(document.getElementById("sortSelect").value==="az")list.sort((a,b)=>a.name.localeCompare(b.name));
 grid.innerHTML=list.length?list.map(p=>`<article class="product"><div class="product-image"><span class="tag">${p.tag}</span><div class="placeholder-art" aria-label="${p.name} placeholder image">${p.icon}</div></div><div class="product-body"><div class="product-category">${p.category}</div><h3>${p.name}</h3><p>${p.description}</p><div class="product-bottom"><div class="price">${p.price}<small>Check retailer for current price</small></div><a class="shop-btn" href="${p.url}" ${p.url==="#"?'onclick="event.preventDefault();alert(\\'Add your affiliate URL in the products list in this page’s HTML.\\')"':''} target="_blank" rel="sponsored nofollow noopener">View product ↗</a></div></div></article>`).join(""):'<div class="empty">No products found. Try another search or category.</div>';
}
function setFilter(value){activeFilter=value;document.querySelectorAll("[data-filter]").forEach(b=>b.classList.toggle("active",b.dataset.filter===value));document.querySelectorAll(".category").forEach(b=>b.classList.toggle("active",b.dataset.category===value));render();}
document.querySelectorAll("[data-filter]").forEach(b=>b.addEventListener("click",()=>setFilter(b.dataset.filter)));
document.querySelectorAll(".category").forEach(b=>b.addEventListener("click",()=>{setFilter(b.dataset.category);document.getElementById("products").scrollIntoView({behavior:"smooth"});}));
document.getElementById("searchInput").addEventListener("input",render);
document.getElementById("sortSelect").addEventListener("change",render);
document.getElementById("menuBtn").addEventListener("click",()=>document.getElementById("categories").scrollIntoView({behavior:"smooth"}));
document.getElementById("year").textContent=new Date().getFullYear();
render();
</script>
</body></html>
