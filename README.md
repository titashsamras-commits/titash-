<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Food Cafe | Coffee • Momos • Pizza • Wraps</title>
  <meta name="description" content="A professional cafe website: coffee, tea, snacks, momos, desserts, pizza, nuggets, crispy chicken, wraps, fries. Dine-in, takeaway, delivery." />
  <style>
    :root{
      --bg:#0b0c10;
      --card:#11131a;
      --muted:#a7b0c0;
      --text:#eef2ff;
      --brand:#ffb000;
      --brand2:#ff5c7a;
      --line:rgba(255,255,255,.10);
      --shadow: 0 18px 50px rgba(0,0,0,.45);
      --radius:18px;
      --max:1100px;
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial, "Noto Sans", "Helvetica Neue", sans-serif;
      color:var(--text);
      background:
        radial-gradient(1200px 600px at 20% -10%, rgba(255,176,0,.18), transparent 60%),
        radial-gradient(900px 500px at 90% 10%, rgba(255,92,122,.16), transparent 55%),
        linear-gradient(180deg, #07080c, var(--bg));
    }
    a{color:inherit; text-decoration:none}
    img{max-width:100%; display:block}
    .container{max-width:var(--max); margin:0 auto; padding:0 18px}
    .pill{
      display:inline-flex; gap:10px; align-items:center;
      padding:10px 14px; border:1px solid var(--line);
      border-radius:999px; background:rgba(255,255,255,.04);
      color:var(--muted); font-size:14px;
      backdrop-filter: blur(10px);
    }
    .btn{
      display:inline-flex; align-items:center; justify-content:center;
      gap:10px; padding:12px 16px; border-radius:12px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.06);
      color:var(--text); font-weight:650;
      transition:.2s transform, .2s background, .2s border-color;
      cursor:pointer;
    }
    .btn:hover{transform:translateY(-1px); background:rgba(255,255,255,.09); border-color:rgba(255,255,255,.18)}
    .btn.primary{
      background:linear-gradient(135deg, var(--brand), var(--brand2));
      border-color:transparent; color:#0b0c10;
    }
    .btn.primary:hover{background:linear-gradient(135deg, #ffc24a, #ff7a92)}
    .btn.small{padding:10px 12px; border-radius:10px; font-size:14px}
    .grid{display:grid; gap:16px}
    .card{
      background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03));
      border:1px solid var(--line);
      border-radius:var(--radius);
      box-shadow:var(--shadow);
    }
    .section{padding:70px 0}
    .section h2{margin:0 0 10px; font-size:34px; letter-spacing:-.02em}
    .section p.lead{margin:0; color:var(--muted); font-size:16px; line-height:1.6}
    .muted{color:var(--muted)}
    .kpi{display:flex; gap:14px; flex-wrap:wrap; margin-top:18px}
    .kpi .pill{font-weight:600}
    /* Top bar */
    .topbar{
      position:sticky; top:0; z-index:50;
      background:rgba(7,8,12,.65);
      border-bottom:1px solid var(--line);
      backdrop-filter: blur(12px);
    }
    .nav{
      display:flex; align-items:center; justify-content:space-between;
      padding:12px 0;
      gap:14px;
    }
    .brand{
      display:flex; align-items:center; gap:10px; min-width:220px;
    }
    .logo{
      width:38px; height:38px; border-radius:12px;
      background:linear-gradient(135deg, var(--brand), var(--brand2));
      box-shadow:0 10px 30px rgba(255,176,0,.18);
    }
    .brand b{letter-spacing:-.02em}
    .navlinks{display:flex; gap:14px; flex-wrap:wrap; justify-content:center}
    .navlinks a{
      padding:10px 10px; border-radius:10px; color:var(--muted);
      border:1px solid transparent;
    }
    .navlinks a:hover{color:var(--text); border-color:var(--line); background:rgba(255,255,255,.04)}
    .navcta{display:flex; gap:10px; min-width:220px; justify-content:flex-end}
    /* Hero */
    .hero{padding:56px 0 30px}
    .heroWrap{
      display:grid; grid-template-columns: 1.2fr .8fr; gap:18px; align-items:stretch;
    }
    .heroMain{padding:26px}
    .heroMain h1{
      margin:14px 0 10px;
      font-size:48px; line-height:1.05; letter-spacing:-.03em;
    }
    .heroMain p{margin:0; color:var(--muted); font-size:16px; line-height:1.7}
    .heroActions{display:flex; gap:12px; flex-wrap:wrap; margin-top:18px}
    .heroAside{padding:18px; display:flex; flex-direction:column; gap:12px}
    .photo{
      border-radius:16px; overflow:hidden; border:1px solid var(--line);
      background:rgba(255,255,255,.04);
      min-height:160px;
    }
    .photo img{width:100%; height:100%; object-fit:cover}
    .mini{
      padding:14px; border-radius:16px; border:1px solid var(--line);
      background:rgba(255,255,255,.04);
    }
    .mini b{display:block; margin-bottom:6px}
    /* Menu */
    .menuGrid{grid-template-columns: repeat(12, 1fr)}
    .menuCol{grid-column: span 6; padding:18px}
    .menuCol h3{margin:0 0 10px; font-size:18px}
    .items{display:grid; gap:10px}
    .item{
      display:flex; justify-content:space-between; gap:12px;
      padding:12px; border-radius:14px;
      border:1px solid rgba(255,255,255,.08);
      background:rgba(0,0,0,.18);
    }
    .item .name{font-weight:650}
    .item .desc{font-size:13px; color:var(--muted); margin-top:2px}
    .item .price{color:rgba(255,255,255,.85); font-weight:700; white-space:nowrap}
    .tag{font-size:12px; padding:4px 8px; border-radius:999px; border:1px solid var(--line); color:var(--muted)}
    .row{display:flex; gap:8px; flex-wrap:wrap; margin-top:8px}
    /* About */
    .aboutGrid{grid-template-columns: 1fr 1fr; align-items:stretch}
    .aboutCard{padding:22px}
    .aboutList{margin:14px 0 0; padding:0; list-style:none; display:grid; gap:10px}
    .aboutList li{
      padding:12px; border-radius:14px; border:1px solid rgba(255,255,255,.08);
      background:rgba(0,0,0,.18);
      color:rgba(255,255,255,.9);
    }
    /* Gallery */
    .gallery{grid-template-columns: repeat(12, 1fr)}
    .g{grid-column: span 4; border-radius:16px; overflow:hidden; border:1px solid var(--line); background:rgba(255,255,255,.04); min-height:170px}
    .g img{width:100%; height:100%; object-fit:cover}
    /* Reviews */
    .reviews{grid-template-columns: repeat(12, 1fr)}
    .review{grid-column: span 4; padding:18px}
    .stars{letter-spacing:2px; color:var(--brand)}
    /* Contact */
    .contactGrid{grid-template-columns: 1fr 1fr}
    .contactCard{padding:22px}
    .field{display:grid; gap:8px; margin-top:12px}
    input, textarea{
      width:100%; padding:12px 12px; border-radius:12px;
      border:1px solid rgba(255,255,255,.12);
      background:rgba(0,0,0,.25);
      color:var(--text);
      outline:none;
    }
    input:focus, textarea:focus{border-color:rgba(255,176,0,.55)}
    textarea{min-height:110px; resize:vertical}
    .map{
      border-radius:16px; overflow:hidden; border:1px solid var(--line);
      min-height:320px; background:rgba(255,255,255,.04);
    }
    iframe{width:100%; height:100%; border:0}
    /* Footer */
    footer{padding:26px 0 40px; border-top:1px solid var(--line); color:var(--muted)}
    .foot{display:flex; justify-content:space-between; gap:12px; flex-wrap:wrap}
    /* Responsive */
    @media (max-width: 900px){
      .heroWrap{grid-template-columns:1fr}
      .navlinks{display:none}
      .menuCol{grid-column: span 12}
      .aboutGrid{grid-template-columns:1fr}
      .g{grid-column: span 6}
      .review{grid-column: span 12}
      .contactGrid{grid-template-columns:1fr}
      .brand, .navcta{min-width:auto}
    }
    @media (max-width: 520px){
      .heroMain h1{font-size:38px}
      .g{grid-column: span 12}
    }
  </style>
</head>
<body>

  <!-- Top Navigation -->
  <div class="topbar">
    <div class="container">
      <div class="nav">
        <a class="brand" href="#home" aria-label="Home">
          <div class="logo" aria-hidden="true"></div>
          <div>
            <b id="cafeNameNav">Your Cafe Name</b><br/>
            <span class="muted" style="font-size:12px">Coffee • Momos • Pizza • Wraps</span>
          </div>
        </a>

        <nav class="navlinks" aria-label="Primary">
          <a href="#home">Home</a>
          <a href="#menu">Menu</a>
          <a href="#about">About</a>
          <a href="#gallery">Gallery</a>
          <a href="#reviews">Reviews</a>
          <a href="#contact">Contact</a>
        </nav>

        <div class="navcta">
          <a class="btn small" id="whatsBtnTop" href="https://wa.me/91XXXXXXXXXX" target="_blank" rel="noopener">WhatsApp</a>
          <a class="btn small primary" id="orderBtnTop" href="#contact">Order Now</a>
        </div>
      </div>
    </div>
  </div>

  <!-- Hero -->
  <header class="hero" id="home">
    <div class="container">
      <div class="heroWrap">
        <div class="card heroMain">
          <span class="pill">Open today • Dine-in • Takeaway • Delivery</span>
          <h1>Fresh Coffee. Hot Snacks. Good Vibes.</h1>
          <p>
            Your go-to cafe for coffee, tea, momos, pizza, wraps, fries, nuggets, crispy chicken, and desserts—made fresh and served fast.
          </p>

          <div class="heroActions">
            <a class="btn primary" href="#menu">View Menu</a>
            <a class="btn" id="callBtnHero" href="tel:+91XXXXXXXXXX">Call to Order</a>
            <a class="btn" id="whatsBtnHero" href="https://wa.me/91XXXXXXXXXX" target="_blank" rel="noopener">WhatsApp Order</a>
          </div>

          <div class="kpi">
            <span class="pill">Fast service</span>
            <span class="pill">Freshly prepared</span>
            <span class="pill">Cozy seating</span>
          </div>
        </div>

        <aside class="card heroAside">
          <div class="photo" aria-label="Cafe photo">
            <!-- Replace with your image -->
            <img src="https://images.unsplash.com/photo-1511920170033-f8396924c348?auto=format&fit=crop&w=1200&q=70" alt="Coffee on a table" />
          </div>
          <div class="mini">
            <b>Today’s picks</b>
            <div class="row">
              <span class="tag">Cappuccino</span>
              <span class="tag">Fried Momos</span>
              <span class="tag">Chicken Wrap</span>
              <span class="tag">Fries</span>
              <span class="tag">Brownie</span>
            </div>
          </div>
          <div class="mini">
            <b>Location</b>
            <div class="muted" id="addressMini">Your address, City</div>
            <div class="row" style="margin-top:10px">
              <a class="btn small" href="#contact">Get Directions</a>
              <a class="btn small" href="#contact">Hours</a>
            </div>
          </div>
        </aside>
      </div>
    </div>
  </header>

  <!-- Menu -->
  <section class="section" id="menu">
    <div class="container">
      <h2>Menu</h2>
      <p class="lead">Set your prices later—these are sample items. Add photos for a premium look.</p>

      <div class="grid menuGrid" style="margin-top:18px">
        <div class="card menuCol">
          <h3>Coffee</h3>
          <div class="items">
            <div class="item"><div><div class="name">Espresso</div><div class="desc">Strong, classic shot</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Cappuccino</div><div class="desc">Foamy & balanced</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Latte</div><div class="desc">Smooth & milky</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Cold Coffee</div><div class="desc">Chilled & creamy</div></div><div class="price">₹__</div></div>
          </div>

          <h3 style="margin-top:18px">Tea</h3>
          <div class="items">
            <div class="item"><div><div class="name">Masala Chai</div><div class="desc">Spiced Indian tea</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Green Tea</div><div class="desc">Light & refreshing</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Lemon Tea</div><div class="desc">Zesty & warm</div></div><div class="price">₹__</div></div>
          </div>
        </div>

        <div class="card menuCol">
          <h3>Snacks & Sides</h3>
          <div class="items">
            <div class="item"><div><div class="name">Fries</div><div class="desc">Classic salted</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Nuggets</div><div class="desc">Crispy bites</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Crispy Chicken</div><div class="desc">Crunchy & juicy</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Wraps</div><div class="desc">Veg / Chicken options</div></div><div class="price">₹__</div></div>
          </div>

          <h3 style="margin-top:18px">Momos</h3>
          <div class="items">
            <div class="item"><div><div class="name">Veg Momos</div><div class="desc">Steamed, served with chutney</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Chicken Momos</div><div class="desc">Steamed, juicy filling</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Fried Momos</div><div class="desc">Crispy outside</div></div><div class="price">₹__</div></div>
          </div>
        </div>

        <div class="card menuCol">
          <h3>Pizza</h3>
          <div class="items">
            <div class="item"><div><div class="name">Margherita</div><div class="desc">Cheese & basil</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Veg Pizza</div><div class="desc">Loaded veggies</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Chicken Pizza</div><div class="desc">Chicken & cheese</div></div><div class="price">₹__</div></div>
          </div>
        </div>

        <div class="card menuCol">
          <h3>Desserts</h3>
          <div class="items">
            <div class="item"><div><div class="name">Brownie</div><div class="desc">Rich chocolate</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Ice Cream</div><div class="desc">Vanilla / Chocolate</div></div><div class="price">₹__</div></div>
            <div class="item"><div><div class="name">Dessert of the Day</div><div class="desc">Ask at the counter</div></div><div class="price">₹__</div></div>
          </div>

          <div class="mini" style="margin-top:16px">
            <b>Combos (optional)</b>
            <div class="muted">Coffee + Fries • Momo + Cold Coffee • Wrap + Tea</div>
          </div>
        </div>
      </div>

      <p class="muted" style="margin-top:14px">
        Note: Replace ₹__ with your prices. Add veg/non-veg icons if needed.
      </p>
    </div>
  </section>

  <!-- About -->
  <section class="section" id="about">
    <div class="container">
      <div class="grid aboutGrid">
        <div class="card aboutCard">
          <h2>About us</h2>
          <p class="lead">
            We’re a neighborhood cafe serving coffee, tea, and fresh snacks—from momos and pizza to wraps, fries, nuggets, crispy chicken, and desserts.
            Perfect for quick breaks, casual meetups, and takeaway cravings.
          </p>
          <ul class="aboutList">
            <li><b>Freshly prepared</b><div class="muted">Made to order with quality ingredients.</div></li>
            <li><b>Fast service</b><div class="muted">Great for lunch breaks and evening cravings.</div></li>
            <li><b>Friendly vibe</b><div class="muted">Cozy seating and clean space.</div></li>
          </ul>
        </div>

        <div class="card aboutCard">
          <h2>Why people love us</h2>
          <p class="lead">Simple, tasty, consistent—plus great coffee.</p>
          <div class="grid" style="margin-top:14px">
            <div class="mini"><b>Signature taste</b><div class="muted">Balanced flavors, perfect crunch.</div></div>
            <div class="mini"><b>Great value</b><div class="muted">Combos and portion-friendly menu.</div></div>
            <div class="mini"><b>Easy ordering</b><div class="muted">Call or WhatsApp to order quickly.</div></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Gallery -->
  <section class="section" id="gallery">
    <div class="container">
      <h2>Gallery</h2>
      <p class="lead">Replace these with your real photos for the best results.</p>

      <div class="grid gallery" style="margin-top:18px">
        <div class="g"><img alt="Coffee" src="https://images.unsplash.com/photo-1509042239860-f550ce710b93?auto=format&fit=crop&w=1200&q=70"></div>
        <div class="g"><img alt="Tea" src="https://images.unsplash.com/photo-1547825407-2d060104b7f8?auto=format&fit=crop&w=1200&q=70"></div>
        <div class="g"><img alt="Pizza" src="https://images.unsplash.com/photo-1548365328-9f547f1a2b0b?auto=format&fit=crop&w=1200&q=70"></div>
        <div class="g"><img alt="Momos" src="https://images.unsplash.com/photo-1604908554162-45f0b0b8b2a0?auto=format&fit=crop&w=1200&q=70"></div>
        <div class="g"><img alt="Fries" src="https://images.unsplash.com/photo-1541592106381-b31e9677c0e5?auto=format&fit=crop&w=1200&q=70"></div>
        <div class="g"><img alt="Dessert" src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e?auto=format&fit=crop&w=1200&q=70"></div>
      </div>
    </div>
  </section>

  <!-- Reviews -->
  <section class="section" id="reviews">
    <div class="container">
      <h2>Reviews</h2>
      <p class="lead">Add your real Google reviews here.</p>

      <div class="grid reviews" style="margin-top:18px">
        <div class="card review">
          <div class="stars">★★★★★</div>
          <p style="margin:10px 0 0">“Great coffee and super quick service.”</p>
          <div class="muted" style="margin-top:10px">— Customer</div>
        </div>
        <div class="card review">
          <div class="stars">★★★★★</div>
          <p style="margin:10px 0 0">“Momos and fries are a must-try!”</p>
          <div class="muted" style="margin-top:10px">— Customer</div>
        </div>
        <div class="card review">
          <div class="stars">★★★★★</div>
          <p style="margin:10px 0 0">“Perfect spot to hang out—clean and cozy.”</p>
          <div class="muted" style="margin-top:10px">— Customer</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section class="section" id="contact">
    <div class="container">
      <h2>Contact</h2>
      <p class="lead">Call/WhatsApp to order, or send a message.</p>

      <div class="grid contactGrid" style="margin-top:18px">
        <div class="card contactCard">
          <b style="font-size:18px">Visit us</b>
          <div class="muted" style="margin-top:8px" id="addressFull">Your full address, City, State</div>

          <div class="grid" style="margin-top:14px">
            <div class="mini">
              <b>Hours</b>
              <div class="muted" id="hoursText">Mon–Sun: 10:00 AM – 10:00 PM</div>
            </div>
            <div class="mini">
              <b>Phone / WhatsApp</b>
              <div class="muted">
                <a id="phoneLink" href="tel:+91XXXXXXXXXX">+91 XXXXXXXXXX</a><br/>
                <a id="whatsLink" href="https://wa.me/91XXXXXXXXXX" target="_blank" rel="noopener">Chat on WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="heroActions" style="margin-top:14px">
            <a class="btn primary" id="directionsBtn" href="https://maps.google.com/?q=Your+Cafe+Address" target="_blank" rel="noopener">Get Directions</a>
            <a class="btn" id="callBtnContact" href="tel:+91XXXXXXXXXX">Call</a>
            <a class="btn" id="whatsBtnContact" href="https://wa.me/91XXXXXXXXXX" target="_blank" rel="noopener">WhatsApp</a>
          </div>

          <form id="contactForm" class="mini" style="margin-top:16px">
            <b>Send a message</b>
            <div class="field">
              <input name="name" placeholder="Your name" required />
              <input name="phone" placeholder="Phone (optional)" />
              <textarea name="message" placeholder="Message (e.g., order details, feedback)" required></textarea>
              <button class="btn primary" type="submit">Send</button>
              <div class="muted" style="font-size:12px">This form opens your email app (no backend needed).</div>
            </div>
          </form>
        </div>

        <div class="map card" aria-label="Map">
          <!-- Replace src with your Google Maps embed link -->
          <iframe
            title="Map"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            src="https://www.google.com/maps?q=New%20Delhi&output=embed">
          </iframe>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      <div class="foot">
        <div>© <span id="year"></span> <span id="cafeNameFoot">Your Cafe Name</span>. All rights reserved.</div>
        <div class="muted">
          <a href="#menu">Menu</a> • <a href="#contact">Contact</a> •
          <a href="#" id="instaLink">Instagram</a>
        </div>
      </div>
    </div>
  </footer>

  <script>
    // Quick customization (edit these)
    const SITE = {
      cafeName: "Your Cafe Name",
      phoneDisplay: "+91 XXXXXXXXXX",
      phoneTel: "+91XXXXXXXXXX",
      whatsappNumber: "91XXXXXXXXXX",
      addressShort: "Your address, City",
      addressFull: "Your full address, City, State",
      hours: "Mon–Sun: 10:00 AM – 10:00 PM",
      directionsUrl: "https://maps.google.com/?q=Your+Cafe+Address",
      instagramUrl: "https://instagram.com/yourhandle"
    };

    // Apply
    document.getElementById("year").textContent = new Date().getFullYear();
    document.getElementById("cafeNameNav").textContent = SITE.cafeName;
    document.getElementById("cafeNameFoot").textContent = SITE.cafeName;
    document.getElementById("addressMini").textContent = SITE.addressShort;
    document.getElementById("addressFull").textContent = SITE.addressFull;
    document.getElementById("hoursText").textContent = SITE.hours;

    const tel = "tel:" + SITE.phoneTel;
    const wa = "https://wa.me/" + SITE.whatsappNumber;

    ["callBtnHero","callBtnContact","phoneLink"].forEach(id => document.getElementById(id).href = tel);
    ["whatsBtnTop","whatsBtnHero","whatsBtnContact","whatsLink"].forEach(id => document.getElementById(id).href = wa);

    document.getElementById("directionsBtn").href = SITE.directionsUrl;
    const insta = document.getElementById("instaLink");
    insta.href = SITE.instagramUrl;
    insta.target = "_blank";
    insta.rel = "noopener";

    // Contact form: opens email client (mailto)
    document.getElementById("contactForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const data = new FormData(e.target);
      const name = data.get("name");
      const phone = data.get("phone");
      const msg = data.get("message");
      const subject = encodeURIComponent(`Message from ${name} (${SITE.cafeName})`);
      const body = encodeURIComponent(`Name: ${name}\nPhone: ${phone || "-"}\n\nMessage:\n${msg}`);
      // Replace with your email:
      const to = "youremail@example.com";
      window.location.href = `mailto:${to}?subject=${subject}&body=${body}`;
    });
  </script>
</body>
</html>
If you send your cafe name, phone/WhatsApp, address, hours, Instagram, I’ll fill the placeholders and also add a price-ready menu (with your exact items and prices).*__






Online ordering (cart + quantity + totals) and sends the order to WhatsApp (no backend)
Reservation form (sends booking request to WhatsApp)
1) Add this HTML inside the Contact card (in the #contact section), above the “Send a message” form
<div class="mini" style="margin-top:16px" id="order">
  <b>Online Ordering</b>
  <div class="muted" style="margin-top:6px">Add items, then send your order on WhatsApp.</div>

  <div class="grid" style="margin-top:12px">
    <div class="item">
      <div>
        <div class="name">Cappuccino</div>
        <div class="desc">Hot coffee</div>
      </div>
      <div style="display:flex; align-items:center; gap:10px">
        <div class="price" data-price="120">₹120</div>
        <button class="btn small" type="button" onclick="addToCart('Cappuccino',120)">Add</button>
      </div>
    </div>

    <div class="item">
      <div>
        <div class="name">Veg Momos</div>
        <div class="desc">Steamed</div>
      </div>
      <div style="display:flex; align-items:center; gap:10px">
        <div class="price" data-price="140">₹140</div>
        <button class="btn small" type="button" onclick="addToCart('Veg Momos',140)">Add</button>
      </div>
    </div>

    <div class="item">
      <div>
        <div class="name">Chicken Wrap</div>
        <div class="desc">With sauce</div>
      </div>
      <div style="display:flex; align-items:center; gap:10px">
        <div class="price" data-price="180">₹180</div>
        <button class="btn small" type="button" onclick="addToCart('Chicken Wrap',180)">Add</button>
      </div>
    </div>

    <div class="item">
      <div>
        <div class="name">Fries</div>
        <div class="desc">Classic</div>
      </div>
      <div style="display:flex; align-items:center; gap:10px">
        <div class="price" data-price="110">₹110</div>
        <button class="btn small" type="button" onclick="addToCart('Fries',110)">Add</button>
      </div>
    </div>
  </div>

  <div class="mini" style="margin-top:12px">
    <b>Your cart</b>
    <div id="cartList" class="muted" style="margin-top:8px">No items yet.</div>
    <div style="display:flex; justify-content:space-between; margin-top:10px">
      <b>Total</b>
      <b id="cartTotal">₹0</b>
    </div>

    <div class="field" style="margin-top:10px">
      <input id="orderName" placeholder="Your name" required />
      <input id="orderPhone" placeholder="Phone" required />
      <input id="orderAddress" placeholder="Delivery address (or write 'Pickup')" required />
      <textarea id="orderNotes" placeholder="Notes (spice level, no onion, etc.)"></textarea>
    </div>

    <div class="heroActions" style="margin-top:10px">
      <button class="btn" type="button" onclick="clearCart()">Clear</button>
      <button class="btn primary" type="button" onclick="sendOrderWhatsApp()">Send Order on WhatsApp</button>
    </div>
  </div>
</div>

<div class="mini" style="margin-top:16px" id="reservation">
  <b>Reservation</b>
  <div class="muted" style="margin-top:6px">Send a table booking request on WhatsApp.</div>

  <div class="field" style="margin-top:12px">
    <input id="resName" placeholder="Your name" required />
    <input id="resPhone" placeholder="Phone" required />
    <input id="resDate" type="date" required />
    <input id="resTime" type="time" required />
    <input id="resGuests" type="number" min="1" max="30" placeholder="Guests" required />
    <textarea id="resNotes" placeholder="Notes (birthday, window seat, etc.)"></textarea>
  </div>

  <div class="heroActions" style="margin-top:10px">
    <button class="btn primary" type="button" onclick="sendReservationWhatsApp()">Request on WhatsApp</button>
  </div>
</div>
2) Add this JavaScript at the end of your existing <script> (below your current code)
<script>
  // --- Simple cart (WhatsApp checkout) ---
  const cart = new Map(); // name -> {price, qty}

  function addToCart(name, price){
    const item = cart.get(name) || {price, qty:0};
    item.qty += 1;
    cart.set(name, item);
    renderCart();
  }

  function removeFromCart(name){
    if(!cart.has(name)) return;
    const item = cart.get(name);
    item.qty -= 1;
    if(item.qty <= 0) cart.delete(name);
    else cart.set(name, item);
    renderCart();
  }

  function clearCart(){
    cart.clear();
    renderCart();
  }

  function renderCart(){
    const list = document.getElementById("cartList");
    const totalEl = document.getElementById("cartTotal");
    if(!list || !totalEl) return;

    if(cart.size === 0){
      list.innerHTML = "No items yet.";
      totalEl.textContent = "₹0";
      return;
    }

    let total = 0;
    const lines = [];
    cart.forEach((v, k) => {
      const lineTotal = v.price * v.qty;
      total += lineTotal;
      lines.push(`
        <div style="display:flex; justify-content:space-between; gap:10px; padding:8px 0; border-bottom:1px solid rgba(255,255,255,.08)">
          <div>
            <b>${k}</b> <span class="muted">× ${v.qty}</span>
            <div class="muted" style="font-size:12px">₹${v.price} each</div>
          </div>
          <div style="display:flex; align-items:center; gap:8px">
            <b>₹${lineTotal}</b>
            <button class="btn small" type="button" onclick="removeFromCart('${k.replace(/'/g,"\\'")}')">-</button>
            <button class="btn small" type="button" onclick="addToCart('${k.replace(/'/g,"\\'")}', ${v.price})">+</button>
          </div>
        </div>
      `);
    });

    list.innerHTML = lines.join("");
    totalEl.textContent = "₹" + total;
  }

  function sendOrderWhatsApp(){
    if(cart.size === 0){ alert("Please add items to your cart."); return; }

    const name = document.getElementById("orderName").value.trim();
    const phone = document.getElementById("orderPhone").value.trim();
    const address = document.getElementById("orderAddress").value.trim();
    const notes = document.getElementById("orderNotes").value.trim();

    if(!name || !phone || !address){
      alert("Please fill name, phone, and address/pickup.");
      return;
    }

    let total = 0;
    const items = [];
    cart.forEach((v, k) => {
      total += v.price * v.qty;
      items.push(`- ${k} x${v.qty} (₹${v.price} each) = ₹${v.price * v.qty}`);
    });

    const text =
`New Order (${SITE.cafeName})
Name: ${name}
Phone: ${phone}
Address/Pickup: ${address}

Items:
${items.join("\n")}

Total: ₹${total}
Notes: ${notes || "-"}`;

    const url = "https://wa.me/" + SITE.whatsappNumber + "?text=" + encodeURIComponent(text);
    window.open(url, "_blank", "noopener");
  }

  function sendReservationWhatsApp(){
    const name = document.getElementById("resName").value.trim();
    const phone = document.getElementById("resPhone").value.trim();
    const date = document.getElementById("resDate").value;
    const time = document.getElementById("resTime").value;
    const guests = document.getElementById("resGuests").value;
    const notes = document.getElementById("resNotes").value.trim();

    if(!name || !phone || !date || !time || !guests){
      alert("Please fill all reservation details.");
      return;
    }

    const text =
`Reservation Request (${SITE.cafeName})
Name: ${name}
Phone: ${phone}
Date: ${date}
Time: ${time}
Guests: ${guests}
Notes: ${notes || "-"}`;

    const url = "https://wa.me/" + SITE.whatsappNumber + "?text=" + encodeURIComponent(text);
    window.open(url, "_blank", "noopener");
  }

  // initial render
  renderCart();
</script>
3) (Optional) Add “Order” + “Reservation” links in the navbar
Add these in the nav:

<a href="#order">Order</a>
<a href="#reservation">Reservation</a>














