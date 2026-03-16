<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Greenfield Local Hub — Farm Fresh, Locally Grown</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --forest: #2E6F40;
    --leaf: #6BBF59;
    --harvest: #D9A441;
    --bark: #6B4F34;
    --cream: #F5F1E6;
    --white: #ffffff;
    --dark: #1a1a1a;
    --mid: #555;
    --light-border: rgba(46,111,64,0.15);
    --shadow: 0 4px 24px rgba(46,111,64,0.12);
    --shadow-lg: 0 12px 48px rgba(46,111,64,0.18);
    --radius: 12px;
    --radius-lg: 20px;
    --transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
  }

  * { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior: smooth; }
  body { font-family: 'DM Sans', sans-serif; background: var(--cream); color: var(--dark); overflow-x:hidden; }
  h1,h2,h3,h4 { font-family: 'Playfair Display', serif; }

  /* ===== ACCESSIBILITY ===== */
  .skip-link { position:absolute; top:-50px; left:16px; background:var(--forest); color:#fff; padding:8px 16px; border-radius:6px; z-index:9999; font-size:14px; transition:top .2s; }
  .skip-link:focus { top:10px; }
  :focus-visible { outline: 3px solid var(--harvest); outline-offset: 3px; border-radius:4px; }
  .sr-only { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; border:0; }

  /* ===== FONT SIZE — cascade from html root size ===== */
  html { font-size: 16px; }
  body { font-size: 1rem; }
  /* Every text element scales with the root */
  p, li, span, label, input, select, textarea, button, td, th, div { font-size: inherit; }
  h1 { font-size: calc(2.5rem * var(--fs-scale,1)); }
  h2 { font-size: calc(2rem   * var(--fs-scale,1)); }
  h3 { font-size: calc(1.5rem * var(--fs-scale,1)); }
  h4 { font-size: calc(1.15rem* var(--fs-scale,1)); }

  body.high-contrast {
    --cream:#ffffff; --dark:#000000; --mid:#222; --light-border:rgba(0,0,0,0.4);
    filter:contrast(1.3) brightness(1.05);
  }
  body.high-contrast .feature-card,
  body.high-contrast .product-card,
  body.high-contrast .account-section,
  body.high-contrast .dash-section { border:2px solid #000 !important; }

  /* ===== SCREEN READER PANEL ===== */
  #sr-panel { display:none; position:fixed; bottom:80px; right:24px; width:340px; background:#1a1a1a; color:#fff; border-radius:16px; z-index:9000; box-shadow:0 12px 48px rgba(0,0,0,0.5); overflow:hidden; font-family:'DM Sans',sans-serif; }
  #sr-panel.open { display:flex; flex-direction:column; }
  #sr-header { background:var(--forest); padding:14px 18px; display:flex; align-items:center; justify-content:space-between; }
  #sr-header h3 { color:#fff; font-size:15px; font-family:'DM Sans',sans-serif; font-weight:700; }
  #sr-controls { padding:14px 18px; border-bottom:1px solid rgba(255,255,255,0.1); display:flex; gap:8px; flex-wrap:wrap; }
  #sr-controls button { background:rgba(255,255,255,0.1); border:1px solid rgba(255,255,255,0.2); color:#fff; padding:6px 12px; border-radius:8px; font-size:12px; cursor:pointer; transition:background .2s; font-family:'DM Sans',sans-serif; font-weight:500; }
  #sr-controls button:hover, #sr-controls button.active { background:var(--forest); border-color:var(--forest); }
  #sr-output { padding:16px 18px; min-height:100px; max-height:180px; overflow-y:auto; font-size:14px; line-height:1.7; color:rgba(255,255,255,0.9); }
  #sr-output .sr-word { display:inline; }
  #sr-output .sr-word.sr-current { background:var(--harvest); color:#000; border-radius:3px; padding:0 2px; }
  #sr-speed-row { padding:10px 18px 14px; display:flex; align-items:center; gap:10px; font-size:13px; color:rgba(255,255,255,0.7); border-top:1px solid rgba(255,255,255,0.08); }
  #sr-speed-row input[type=range] { flex:1; accent-color:var(--leaf); }
  #sr-fab { position:fixed; bottom:24px; right:24px; z-index:8999; width:52px; height:52px; border-radius:50%; background:var(--forest); color:#fff; border:none; cursor:pointer; font-size:22px; box-shadow:0 4px 20px rgba(46,111,64,0.4); transition:var(--transition); display:flex; align-items:center; justify-content:center; }
  #sr-fab:hover { background:#235732; transform:scale(1.1); }
  #sr-fab.reading { background:var(--harvest); animation:pulse-fab 1.5s infinite; }
  @keyframes pulse-fab { 0%,100%{box-shadow:0 4px 20px rgba(217,164,65,0.5)} 50%{box-shadow:0 4px 40px rgba(217,164,65,0.8)} }

  /* ===== FONT SIZE SLIDER ===== */
  #fs-slider-wrap { display:flex; align-items:center; gap:8px; }
  #fs-slider-wrap span { color:rgba(255,255,255,0.7); font-size:12px; min-width:28px; }
  #fs-slider { width:90px; accent-color:var(--leaf); }

  /* ===== CONTACT PAGE ===== */
  .contact-hero { background:linear-gradient(135deg,var(--forest),var(--bark)); padding:72px 24px; text-align:center; color:#fff; }
  .contact-hero h1 { font-size:clamp(32px,5vw,52px); margin-bottom:12px; }
  .contact-hero p { font-size:17px; opacity:.85; max-width:520px; margin:0 auto; line-height:1.6; }
  .contact-grid { display:grid; grid-template-columns:1fr 420px; gap:40px; align-items:start; }
  .contact-form-card { background:var(--white); border-radius:var(--radius-lg); padding:36px; border:1px solid var(--light-border); }
  .contact-form-card h2 { font-size:26px; color:var(--forest); margin-bottom:6px; }
  .contact-form-card > p { color:var(--mid); font-size:14px; margin-bottom:24px; }
  .contact-info-stack { display:flex; flex-direction:column; gap:20px; }
  .contact-info-card { background:var(--white); border-radius:var(--radius-lg); padding:24px; border:1px solid var(--light-border); display:flex; gap:16px; align-items:flex-start; transition:var(--transition); }
  .contact-info-card:hover { transform:translateY(-3px); box-shadow:var(--shadow); }
  .contact-info-icon { width:48px; height:48px; border-radius:12px; background:rgba(46,111,64,0.1); display:flex; align-items:center; justify-content:center; font-size:22px; flex-shrink:0; }
  .contact-info-body h4 { font-size:15px; color:var(--dark); margin-bottom:4px; }
  .contact-info-body p, .contact-info-body a { font-size:14px; color:var(--mid); line-height:1.5; text-decoration:none; }
  .contact-info-body a:hover { color:var(--forest); }
  .contact-map-card { background:var(--white); border-radius:var(--radius-lg); overflow:hidden; border:1px solid var(--light-border); }
  .contact-map-placeholder { background:linear-gradient(135deg,rgba(46,111,64,0.08),rgba(107,191,89,0.12)); height:220px; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:12px; }
  .faq-item { border-bottom:1px solid var(--light-border); }
  .faq-question { width:100%; background:none; border:none; padding:16px 0; text-align:left; font-family:'DM Sans',sans-serif; font-size:15px; font-weight:600; color:var(--dark); cursor:pointer; display:flex; justify-content:space-between; align-items:center; transition:color .2s; }
  .faq-question:hover { color:var(--forest); }
  .faq-question .faq-icon { font-size:18px; transition:transform .3s; font-style:normal; }
  .faq-question[aria-expanded="true"] .faq-icon { transform:rotate(45deg); }
  .faq-answer { overflow:hidden; max-height:0; transition:max-height .35s ease; font-size:14px; color:var(--mid); line-height:1.7; }
  .faq-answer.open { max-height:300px; padding-bottom:16px; }
  @media(max-width:900px){ .contact-grid { grid-template-columns:1fr; } }

  /* ===== UTILITY ===== */
  .btn { display:inline-flex; align-items:center; gap:8px; padding:12px 24px; border-radius:8px; font-family:'DM Sans',sans-serif; font-size:15px; font-weight:600; cursor:pointer; border:none; transition:var(--transition); text-decoration:none; }
  .btn-primary { background:var(--forest); color:#fff; }
  .btn-primary:hover { background:#235732; transform:translateY(-1px); box-shadow:0 6px 20px rgba(46,111,64,0.3); }
  .btn-secondary { background:var(--harvest); color:#fff; }
  .btn-secondary:hover { background:#c4902e; transform:translateY(-1px); }
  .btn-outline { background:transparent; color:var(--forest); border:2px solid var(--forest); }
  .btn-outline:hover { background:var(--forest); color:#fff; }
  .btn-sm { padding:8px 16px; font-size:13px; }
  .btn-danger { background:#e74c3c; color:#fff; }
  .btn-danger:hover { background:#c0392b; }

  .tag { display:inline-block; padding:4px 10px; border-radius:20px; font-size:12px; font-weight:600; }
  .tag-green { background:rgba(107,191,89,0.15); color:var(--forest); }
  .tag-gold { background:rgba(217,164,65,0.15); color:#8a6520; }
  .tag-brown { background:rgba(107,79,52,0.15); color:var(--bark); }
  .tag-red { background:rgba(231,76,60,0.1); color:#c0392b; }

  .badge { display:inline-flex; align-items:center; justify-content:center; width:20px; height:20px; border-radius:50%; background:var(--harvest); color:#fff; font-size:11px; font-weight:700; }

  /* ===== TOAST ===== */
  #toast-container { position:fixed; bottom:24px; right:24px; z-index:9999; display:flex; flex-direction:column; gap:10px; }
  .toast { background:var(--forest); color:#fff; padding:14px 20px; border-radius:10px; font-size:14px; font-weight:500; display:flex; align-items:center; gap:10px; box-shadow:var(--shadow-lg); animation:slideIn .3s ease; max-width:320px; }
  .toast.success { background:var(--forest); }
  .toast.error { background:#e74c3c; }
  .toast.info { background:var(--bark); }
  @keyframes slideIn { from{transform:translateX(100%);opacity:0} to{transform:translateX(0);opacity:1} }

  /* ===== MODAL ===== */
  .modal-overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.5); z-index:1000; align-items:center; justify-content:center; padding:16px; backdrop-filter:blur(4px); }
  .modal-overlay.active { display:flex; }
  .modal { background:var(--cream); border-radius:var(--radius-lg); padding:32px; max-width:540px; width:100%; max-height:90vh; overflow-y:auto; position:relative; animation:modalIn .3s ease; }
  @keyframes modalIn { from{transform:scale(0.9);opacity:0} to{transform:scale(1);opacity:1} }
  .modal-close { position:absolute; top:16px; right:16px; background:none; border:none; font-size:22px; cursor:pointer; color:var(--mid); transition:var(--transition); }
  .modal-close:hover { color:var(--dark); transform:rotate(90deg); }
  .modal h2 { font-size:24px; color:var(--forest); margin-bottom:20px; }

  /* ===== FORM STYLES ===== */
  .form-group { margin-bottom:18px; }
  .form-group label { display:block; font-size:13px; font-weight:600; color:var(--mid); margin-bottom:6px; text-transform:uppercase; letter-spacing:.5px; }
  .form-group input, .form-group select, .form-group textarea {
    width:100%; padding:12px 14px; border:2px solid var(--light-border); border-radius:8px; font-family:'DM Sans',sans-serif; font-size:15px; background:var(--white); color:var(--dark); transition:var(--transition);
  }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color:var(--forest); outline:none; box-shadow:0 0 0 3px rgba(46,111,64,0.1); }
  .form-row { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .form-group textarea { resize:vertical; min-height:80px; }

  /* ===== NAV ===== */
  #navbar { position:sticky; top:0; z-index:500; background:rgba(245,241,230,0.95); backdrop-filter:blur(12px); border-bottom:1px solid var(--light-border); }
  .nav-inner { max-width:1280px; margin:0 auto; padding:0 24px; display:flex; align-items:center; gap:20px; height:68px; }
  .nav-logo { display:flex; align-items:center; gap:10px; text-decoration:none; }
  .nav-logo-icon { width:42px; height:42px; background:var(--forest); border-radius:10px; display:flex; align-items:center; justify-content:center; font-size:22px; }
  .nav-logo-text { font-family:'Playfair Display',serif; font-weight:900; font-size:18px; color:var(--forest); line-height:1.1; }
  .nav-logo-sub { font-family:'DM Sans',sans-serif; font-size:11px; color:var(--bark); font-weight:500; }
  .nav-links { display:flex; align-items:center; gap:4px; margin-left:32px; }
  .nav-links a { padding:8px 14px; border-radius:8px; font-size:14px; font-weight:500; color:var(--dark); text-decoration:none; transition:var(--transition); }
  .nav-links a:hover, .nav-links a.active { background:rgba(46,111,64,0.1); color:var(--forest); }
  .nav-actions { margin-left:auto; display:flex; align-items:center; gap:12px; }
  .nav-icon-btn { width:40px; height:40px; border-radius:8px; background:none; border:none; cursor:pointer; display:flex; align-items:center; justify-content:center; font-size:18px; color:var(--dark); transition:var(--transition); position:relative; }
  .nav-icon-btn:hover { background:rgba(46,111,64,0.1); color:var(--forest); }
  .nav-icon-btn .badge { position:absolute; top:-4px; right:-4px; width:18px; height:18px; font-size:10px; }
  .nav-user-btn { display:flex; align-items:center; gap:8px; padding:6px 12px; border-radius:8px; background:var(--forest); color:#fff; border:none; cursor:pointer; font-family:'DM Sans',sans-serif; font-size:14px; font-weight:500; transition:var(--transition); }
  .nav-user-btn:hover { background:#235732; }
  .nav-user-avatar { width:28px; height:28px; border-radius:50%; background:var(--leaf); display:flex; align-items:center; justify-content:center; font-size:12px; font-weight:700; }
  .hamburger { display:none; flex-direction:column; gap:5px; background:none; border:none; cursor:pointer; padding:6px; }
  .hamburger span { display:block; width:22px; height:2px; background:var(--dark); border-radius:2px; transition:var(--transition); }

  /* ===== ACCESSIBILITY BAR ===== */
  #a11y-bar { background:var(--bark); padding:6px 24px; display:flex; align-items:center; gap:12px; justify-content:flex-end; }
  #a11y-bar button { background:rgba(255,255,255,0.15); border:1px solid rgba(255,255,255,0.3); color:#fff; padding:4px 10px; border-radius:6px; font-size:12px; cursor:pointer; transition:var(--transition); font-family:'DM Sans',sans-serif; }
  #a11y-bar button:hover, #a11y-bar button.active { background:rgba(255,255,255,0.3); }
  #a11y-bar span { color:rgba(255,255,255,0.7); font-size:12px; }

  /* ===== PAGES ===== */
  .page { display:none; }
  .page.active { display:block; }

  /* ===== HERO ===== */
  #hero { background:linear-gradient(135deg, var(--forest) 0%, #1a4a2a 50%, var(--bark) 100%); min-height:85vh; display:flex; align-items:center; position:relative; overflow:hidden; }
  .hero-bg-pattern { position:absolute; inset:0; background-image:radial-gradient(circle at 20% 80%, rgba(107,191,89,0.2) 0%, transparent 50%), radial-gradient(circle at 80% 20%, rgba(217,164,65,0.15) 0%, transparent 50%); }
  .hero-content { max-width:1280px; margin:0 auto; padding:80px 24px; display:grid; grid-template-columns:1fr 1fr; gap:64px; align-items:center; position:relative; z-index:1; }
  .hero-badge { display:inline-flex; align-items:center; gap:8px; background:rgba(107,191,89,0.2); border:1px solid rgba(107,191,89,0.4); color:var(--leaf); padding:8px 16px; border-radius:50px; font-size:13px; font-weight:600; margin-bottom:24px; }
  .hero-title { font-size:clamp(36px,5vw,64px); line-height:1.1; color:#fff; margin-bottom:20px; }
  .hero-title span { color:var(--harvest); font-style:italic; }
  .hero-desc { font-size:17px; line-height:1.7; color:rgba(255,255,255,0.8); margin-bottom:36px; max-width:480px; }
  .hero-actions { display:flex; gap:16px; flex-wrap:wrap; }
  .hero-stats { display:flex; gap:32px; margin-top:40px; flex-wrap:wrap; }
  .hero-stat { text-align:center; }
  .hero-stat-num { font-family:'Playfair Display',serif; font-size:36px; font-weight:900; color:var(--harvest); }
  .hero-stat-label { font-size:12px; color:rgba(255,255,255,0.7); font-weight:500; }
  .hero-visual { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .hero-card { background:rgba(255,255,255,0.1); backdrop-filter:blur(10px); border:1px solid rgba(255,255,255,0.15); border-radius:16px; padding:20px; text-align:center; }
  .hero-card-emoji { font-size:40px; margin-bottom:12px; display:block; }
  .hero-card h4 { color:#fff; font-size:15px; margin-bottom:4px; }
  .hero-card p { color:rgba(255,255,255,0.6); font-size:12px; }
  .hero-card:nth-child(1) { transform:rotate(-2deg); }
  .hero-card:nth-child(3) { transform:rotate(1.5deg); }

  /* ===== SECTION ===== */
  .section { padding:80px 24px; }
  .section-inner { max-width:1280px; margin:0 auto; }
  .section-header { text-align:center; margin-bottom:48px; }
  .section-header h2 { font-size:clamp(28px,4vw,44px); color:var(--forest); margin-bottom:12px; }
  .section-header p { font-size:16px; color:var(--mid); max-width:560px; margin:0 auto; line-height:1.6; }
  .section-eyebrow { font-size:12px; font-weight:700; text-transform:uppercase; letter-spacing:2px; color:var(--harvest); margin-bottom:8px; }

  /* ===== FEATURES ===== */
  .features-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:24px; }
  .feature-card { background:var(--white); border-radius:var(--radius-lg); padding:28px; border:1px solid var(--light-border); transition:var(--transition); }
  .feature-card:hover { transform:translateY(-4px); box-shadow:var(--shadow-lg); border-color:var(--leaf); }
  .feature-icon { width:52px; height:52px; border-radius:14px; background:rgba(46,111,64,0.1); display:flex; align-items:center; justify-content:center; font-size:24px; margin-bottom:16px; }
  .feature-card h3 { font-size:18px; color:var(--dark); margin-bottom:8px; }
  .feature-card p { font-size:14px; color:var(--mid); line-height:1.6; }

  /* ===== PRODUCTS ===== */
  .products-filters { display:flex; gap:10px; flex-wrap:wrap; margin-bottom:32px; align-items:center; }
  .filter-btn { padding:8px 18px; border-radius:50px; border:2px solid var(--light-border); background:transparent; font-family:'DM Sans',sans-serif; font-size:14px; font-weight:500; cursor:pointer; transition:var(--transition); color:var(--dark); }
  .filter-btn:hover { border-color:var(--forest); color:var(--forest); }
  .filter-btn.active { background:var(--forest); border-color:var(--forest); color:#fff; }
  .search-bar { display:flex; align-items:center; gap:8px; background:var(--white); border:2px solid var(--light-border); border-radius:8px; padding:8px 14px; flex:1; max-width:300px; }
  .search-bar input { border:none; outline:none; font-family:'DM Sans',sans-serif; font-size:14px; background:transparent; width:100%; }
  .products-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(280px,1fr)); gap:24px; }
  .product-card { background:var(--white); border-radius:var(--radius-lg); overflow:hidden; border:1px solid var(--light-border); transition:var(--transition); position:relative; }
  .product-card:hover { transform:translateY(-4px); box-shadow:var(--shadow-lg); }
  .product-img { height:200px; display:flex; align-items:center; justify-content:center; font-size:80px; position:relative; }
  .product-badge-organic { position:absolute; top:12px; left:12px; background:var(--forest); color:#fff; padding:4px 10px; border-radius:20px; font-size:11px; font-weight:700; }
  .product-badge-offer { position:absolute; top:12px; right:12px; background:var(--harvest); color:#fff; padding:4px 10px; border-radius:20px; font-size:11px; font-weight:700; }
  .product-body { padding:20px; }
  .product-name { font-family:'Playfair Display',serif; font-size:18px; color:var(--dark); margin-bottom:4px; }
  .product-farm { font-size:12px; color:var(--mid); margin-bottom:8px; }
  .product-desc { font-size:13px; color:var(--mid); line-height:1.5; margin-bottom:12px; }
  .product-method { display:flex; gap:6px; flex-wrap:wrap; margin-bottom:14px; }
  .product-price-row { display:flex; align-items:center; justify-content:space-between; gap:12px; }
  .product-price { font-family:'Playfair Display',serif; font-size:22px; font-weight:700; color:var(--forest); }
  .product-price-orig { font-size:14px; color:var(--mid); text-decoration:line-through; }
  .product-price-unit { font-size:12px; color:var(--mid); }
  .product-actions { display:flex; gap:8px; margin-top:12px; }
  .product-rating { display:flex; align-items:center; gap:4px; font-size:13px; color:var(--harvest); margin-bottom:8px; }

  /* ===== FARMING METHOD INFO ===== */
  .method-info { background:rgba(46,111,64,0.06); border:1px solid rgba(46,111,64,0.15); border-radius:10px; padding:16px; margin-bottom:16px; }
  .method-info h4 { font-size:14px; color:var(--forest); margin-bottom:8px; }
  .method-info p { font-size:13px; color:var(--mid); line-height:1.5; }

  /* ===== PRICING TRANSPARENCY ===== */
  .pricing-breakdown { background:var(--white); border-radius:var(--radius-lg); padding:24px; border:1px solid var(--light-border); }
  .pricing-breakdown h3 { font-size:18px; color:var(--forest); margin-bottom:16px; }
  .price-row { display:flex; justify-content:space-between; align-items:center; padding:10px 0; border-bottom:1px solid var(--light-border); font-size:14px; }
  .price-row:last-child { border-bottom:none; font-weight:700; font-size:16px; color:var(--forest); }
  .price-row span:first-child { color:var(--mid); }

  /* ===== CART ===== */
  .cart-sidebar { position:fixed; right:-420px; top:0; height:100vh; width:420px; background:var(--cream); z-index:800; box-shadow:-4px 0 32px rgba(0,0,0,0.15); transition:right .3s cubic-bezier(0.4,0,0.2,1); display:flex; flex-direction:column; }
  .cart-sidebar.open { right:0; }
  .cart-header { padding:20px 24px; border-bottom:1px solid var(--light-border); display:flex; align-items:center; justify-content:space-between; }
  .cart-header h3 { font-family:'Playfair Display',serif; font-size:22px; color:var(--forest); }
  .cart-body { flex:1; overflow-y:auto; padding:20px 24px; }
  .cart-item { display:flex; gap:14px; align-items:center; padding:14px 0; border-bottom:1px solid var(--light-border); }
  .cart-item-emoji { font-size:36px; min-width:48px; text-align:center; }
  .cart-item-info { flex:1; }
  .cart-item-name { font-weight:600; font-size:15px; }
  .cart-item-price { color:var(--forest); font-weight:600; font-size:14px; }
  .cart-item-controls { display:flex; align-items:center; gap:8px; }
  .qty-btn { width:28px; height:28px; border-radius:6px; border:2px solid var(--light-border); background:transparent; cursor:pointer; font-size:16px; display:flex; align-items:center; justify-content:center; transition:var(--transition); }
  .qty-btn:hover { background:var(--forest); color:#fff; border-color:var(--forest); }
  .qty-display { font-size:15px; font-weight:600; min-width:24px; text-align:center; }
  .cart-footer { padding:20px 24px; border-top:1px solid var(--light-border); }
  .cart-total { display:flex; justify-content:space-between; align-items:center; margin-bottom:8px; }
  .cart-total-label { font-size:16px; color:var(--mid); }
  .cart-total-price { font-family:'Playfair Display',serif; font-size:26px; color:var(--forest); font-weight:700; }
  .loyalty-note { font-size:12px; color:var(--bark); background:rgba(107,79,52,0.08); padding:8px 12px; border-radius:8px; margin-bottom:16px; }
  .cart-overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.4); z-index:799; }
  .cart-overlay.active { display:block; }
  .empty-state { text-align:center; padding:40px 20px; }
  .empty-state-icon { font-size:60px; margin-bottom:16px; }
  .empty-state h3 { color:var(--forest); margin-bottom:8px; }
  .empty-state p { color:var(--mid); font-size:14px; }

  /* ===== CHECKOUT ===== */
  .checkout-grid { display:grid; grid-template-columns:1fr 380px; gap:32px; align-items:start; }
  .checkout-section { background:var(--white); border-radius:var(--radius-lg); padding:28px; border:1px solid var(--light-border); margin-bottom:20px; }
  .checkout-section h3 { font-size:18px; color:var(--forest); margin-bottom:20px; padding-bottom:12px; border-bottom:2px solid var(--light-border); }
  .order-type-toggle { display:grid; grid-template-columns:1fr 1fr; gap:12px; margin-bottom:20px; }
  .order-type-btn { padding:16px; border-radius:10px; border:2px solid var(--light-border); background:transparent; cursor:pointer; text-align:center; transition:var(--transition); font-family:'DM Sans',sans-serif; }
  .order-type-btn .type-icon { font-size:28px; margin-bottom:8px; display:block; }
  .order-type-btn .type-label { font-weight:600; font-size:15px; display:block; color:var(--dark); }
  .order-type-btn .type-desc { font-size:12px; color:var(--mid); }
  .order-type-btn.active { border-color:var(--forest); background:rgba(46,111,64,0.06); }
  .time-slots { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; }
  .time-slot { padding:10px; border-radius:8px; border:2px solid var(--light-border); background:transparent; cursor:pointer; font-size:13px; font-weight:500; transition:var(--transition); text-align:center; font-family:'DM Sans',sans-serif; }
  .time-slot:hover { border-color:var(--forest); }
  .time-slot.active { background:var(--forest); border-color:var(--forest); color:#fff; }
  .time-slot.unavailable { opacity:.4; cursor:not-allowed; }
  .voucher-row { display:flex; gap:10px; }
  .voucher-row input { flex:1; }
  .order-summary-card { background:var(--white); border-radius:var(--radius-lg); padding:24px; border:1px solid var(--light-border); position:sticky; top:88px; }
  .summary-line { display:flex; justify-content:space-between; font-size:14px; padding:8px 0; color:var(--mid); }
  .summary-line.total { font-size:18px; font-weight:700; color:var(--forest); border-top:2px solid var(--light-border); margin-top:8px; padding-top:16px; }
  .summary-line.discount { color:#27ae60; }

  /* ===== ORDER TRACKING ===== */
  .tracking-hero { background:linear-gradient(135deg,var(--forest),var(--bark)); padding:48px 24px; text-align:center; color:#fff; }
  .tracking-hero h2 { font-size:32px; margin-bottom:8px; }
  .tracking-hero p { opacity:.8; }
  .tracking-number-input { display:flex; gap:12px; max-width:480px; margin:24px auto 0; }
  .tracking-number-input input { flex:1; padding:14px 18px; border-radius:10px; border:none; font-family:'DM Sans',sans-serif; font-size:15px; }
  .tracking-card { background:var(--white); border-radius:var(--radius-lg); padding:32px; border:1px solid var(--light-border); max-width:640px; margin:32px auto; }
  .tracking-steps { display:flex; justify-content:space-between; position:relative; padding:0 20px; margin:32px 0; }
  .tracking-steps::before { content:''; position:absolute; top:20px; left:40px; right:40px; height:3px; background:var(--light-border); z-index:0; }
  .tracking-steps-fill { position:absolute; top:20px; left:40px; height:3px; background:var(--forest); z-index:0; transition:width .5s ease; }
  .tracking-step { display:flex; flex-direction:column; align-items:center; gap:8px; position:relative; z-index:1; }
  .step-circle { width:42px; height:42px; border-radius:50%; background:var(--light-border); display:flex; align-items:center; justify-content:center; font-size:18px; border:3px solid var(--cream); transition:var(--transition); }
  .step-circle.done { background:var(--forest); }
  .step-circle.current { background:var(--harvest); animation:pulse-step 1.5s infinite; }
  @keyframes pulse-step { 0%,100%{box-shadow:0 0 0 0 rgba(217,164,65,0.5)} 50%{box-shadow:0 0 0 10px rgba(217,164,65,0)} }
  .step-label { font-size:11px; font-weight:600; color:var(--mid); text-align:center; max-width:72px; }
  .step-label.active { color:var(--forest); }
  .tracking-eta { background:rgba(46,111,64,0.06); border-radius:10px; padding:16px 20px; display:flex; justify-content:space-between; align-items:center; }

  /* ===== LOYALTY ===== */
  .loyalty-card { background:linear-gradient(135deg,var(--forest),#1a4a2a); border-radius:var(--radius-lg); padding:28px; color:#fff; position:relative; overflow:hidden; margin-bottom:24px; }
  .loyalty-card::after { content:'🌿'; position:absolute; right:-20px; bottom:-20px; font-size:120px; opacity:0.1; }
  .loyalty-tier { display:inline-block; background:var(--harvest); color:#fff; padding:4px 14px; border-radius:20px; font-size:13px; font-weight:700; margin-bottom:12px; }
  .loyalty-points { font-family:'Playfair Display',serif; font-size:52px; font-weight:900; color:var(--harvest); }
  .loyalty-progress { background:rgba(255,255,255,0.15); border-radius:6px; height:10px; margin:16px 0 8px; overflow:hidden; }
  .loyalty-progress-bar { height:100%; background:var(--harvest); border-radius:6px; transition:width .6s ease; }
  .rewards-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(220px,1fr)); gap:16px; }
  .reward-card { background:var(--white); border-radius:var(--radius); padding:20px; border:1px solid var(--light-border); transition:var(--transition); text-align:center; }
  .reward-card:hover { transform:translateY(-2px); box-shadow:var(--shadow); }
  .reward-icon { font-size:36px; margin-bottom:10px; }
  .reward-card h4 { font-size:15px; margin-bottom:4px; }
  .reward-card p { font-size:12px; color:var(--mid); margin-bottom:12px; }
  .reward-cost { display:flex; align-items:center; justify-content:center; gap:6px; color:var(--harvest); font-weight:700; font-size:14px; }

  /* ===== OFFERS ===== */
  .offers-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(320px,1fr)); gap:24px; }
  .offer-card { background:var(--white); border-radius:var(--radius-lg); overflow:hidden; border:1px solid var(--light-border); transition:var(--transition); }
  .offer-card:hover { transform:translateY(-3px); box-shadow:var(--shadow-lg); }
  .offer-banner { padding:24px; text-align:center; }
  .offer-banner-1 { background:linear-gradient(135deg,var(--forest),var(--leaf)); }
  .offer-banner-2 { background:linear-gradient(135deg,var(--harvest),#e8832a); }
  .offer-banner-3 { background:linear-gradient(135deg,var(--bark),#4a3525); }
  .offer-pct { font-family:'Playfair Display',serif; font-size:52px; font-weight:900; color:#fff; }
  .offer-off { font-size:18px; color:rgba(255,255,255,0.8); font-weight:600; }
  .offer-body { padding:20px; }
  .offer-body h3 { font-size:18px; color:var(--dark); margin-bottom:6px; }
  .offer-body p { font-size:13px; color:var(--mid); margin-bottom:12px; }
  .offer-code { background:rgba(46,111,64,0.08); border:1px dashed var(--leaf); border-radius:8px; padding:10px; text-align:center; font-family:monospace; font-size:16px; font-weight:700; color:var(--forest); cursor:pointer; transition:var(--transition); }
  .offer-code:hover { background:rgba(46,111,64,0.15); }
  .offer-expiry { font-size:11px; color:var(--mid); margin-top:8px; }
  .countdown { font-size:13px; font-weight:700; color:var(--harvest); margin-top:4px; }

  /* ===== ACCOUNT ===== */
  .account-layout { display:grid; grid-template-columns:240px 1fr; gap:28px; max-width:1100px; margin:0 auto; }
  .account-sidebar { background:var(--white); border-radius:var(--radius-lg); padding:20px; border:1px solid var(--light-border); height:fit-content; position:sticky; top:88px; }
  .account-avatar { width:72px; height:72px; border-radius:50%; background:var(--forest); display:flex; align-items:center; justify-content:center; font-family:'Playfair Display',serif; font-size:28px; color:#fff; margin:0 auto 12px; }
  .account-name { text-align:center; font-weight:600; font-size:16px; margin-bottom:4px; }
  .account-email { text-align:center; font-size:12px; color:var(--mid); margin-bottom:20px; }
  .account-nav a { display:flex; align-items:center; gap:10px; padding:10px 12px; border-radius:8px; text-decoration:none; color:var(--dark); font-size:14px; transition:var(--transition); margin-bottom:4px; }
  .account-nav a:hover, .account-nav a.active { background:rgba(46,111,64,0.1); color:var(--forest); font-weight:600; }
  .account-nav a span:first-child { font-size:18px; }
  .account-panel { display:none; }
  .account-panel.active { display:block; }
  .account-section { background:var(--white); border-radius:var(--radius-lg); padding:28px; border:1px solid var(--light-border); margin-bottom:20px; }
  .account-section h3 { font-size:18px; color:var(--forest); margin-bottom:20px; padding-bottom:12px; border-bottom:2px solid var(--light-border); }
  .order-history-item { display:flex; align-items:center; gap:16px; padding:16px 0; border-bottom:1px solid var(--light-border); }
  .order-history-item:last-child { border-bottom:none; }
  .order-icon { width:44px; height:44px; border-radius:10px; background:rgba(46,111,64,0.1); display:flex; align-items:center; justify-content:center; font-size:20px; }
  .order-info { flex:1; }
  .order-info h4 { font-size:15px; font-weight:600; margin-bottom:3px; }
  .order-info p { font-size:13px; color:var(--mid); }
  .order-status { font-size:12px; font-weight:700; padding:4px 10px; border-radius:20px; }
  .status-delivered { background:rgba(46,111,64,0.1); color:var(--forest); }
  .status-processing { background:rgba(217,164,65,0.1); color:#8a6520; }
  .status-transit { background:rgba(107,191,89,0.15); color:var(--forest); }
  .pref-grid { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .pref-toggle { display:flex; align-items:center; justify-content:space-between; padding:12px 16px; background:rgba(46,111,64,0.04); border-radius:10px; }
  .pref-toggle label { font-size:14px; font-weight:500; }
  .toggle-switch { position:relative; width:42px; height:24px; }
  .toggle-switch input { opacity:0; width:0; height:0; }
  .toggle-slider { position:absolute; inset:0; background:var(--light-border); border-radius:12px; cursor:pointer; transition:var(--transition); }
  .toggle-slider:before { content:''; position:absolute; height:18px; width:18px; left:3px; bottom:3px; background:white; border-radius:50%; transition:var(--transition); }
  input:checked + .toggle-slider { background:var(--forest); }
  input:checked + .toggle-slider:before { transform:translateX(18px); }

  /* ===== PRODUCER DASHBOARD ===== */
  .dash-stats { display:grid; grid-template-columns:repeat(4,1fr); gap:20px; margin-bottom:32px; }
  .dash-stat-card { background:var(--white); border-radius:var(--radius-lg); padding:22px; border:1px solid var(--light-border); }
  .dash-stat-card .stat-label { font-size:12px; text-transform:uppercase; letter-spacing:.5px; color:var(--mid); margin-bottom:8px; }
  .dash-stat-card .stat-value { font-family:'Playfair Display',serif; font-size:32px; color:var(--forest); font-weight:700; }
  .dash-stat-card .stat-delta { font-size:12px; margin-top:4px; }
  .stat-up { color:#27ae60; }
  .stat-down { color:#e74c3c; }
  .dash-grid { display:grid; grid-template-columns:1fr 340px; gap:24px; }
  .dash-section { background:var(--white); border-radius:var(--radius-lg); padding:24px; border:1px solid var(--light-border); margin-bottom:20px; }
  .dash-section h3 { font-size:17px; color:var(--forest); margin-bottom:16px; padding-bottom:12px; border-bottom:2px solid var(--light-border); display:flex; align-items:center; justify-content:space-between; }
  .product-manage-row { display:flex; align-items:center; gap:12px; padding:12px 0; border-bottom:1px solid var(--light-border); }
  .product-manage-row:last-child { border-bottom:none; }
  .product-manage-emoji { font-size:28px; min-width:40px; text-align:center; }
  .product-manage-info { flex:1; }
  .product-manage-info h4 { font-size:14px; font-weight:600; }
  .product-manage-info p { font-size:12px; color:var(--mid); }
  .product-manage-actions { display:flex; gap:8px; }
  .stock-indicator { width:10px; height:10px; border-radius:50%; }
  .stock-ok { background:#27ae60; }
  .stock-low { background:var(--harvest); }
  .stock-out { background:#e74c3c; }
  .orders-table { width:100%; border-collapse:collapse; font-size:14px; }
  .orders-table th { text-align:left; padding:10px 12px; font-size:12px; text-transform:uppercase; letter-spacing:.5px; color:var(--mid); border-bottom:2px solid var(--light-border); }
  .orders-table td { padding:12px; border-bottom:1px solid var(--light-border); vertical-align:middle; }
  .orders-table tr:last-child td { border-bottom:none; }
  .orders-table tr:hover td { background:rgba(46,111,64,0.03); }

  /* ===== ABOUT / FARM ===== */
  .about-grid { display:grid; grid-template-columns:1fr 1fr; gap:64px; align-items:center; }
  .about-visual { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .about-img-card { background:rgba(46,111,64,0.1); border-radius:var(--radius-lg); aspect-ratio:1; display:flex; align-items:center; justify-content:center; font-size:60px; }
  .about-img-card:nth-child(2) { margin-top:24px; }
  .about-img-card:nth-child(3) { margin-top:-24px; }
  .values-list { list-style:none; }
  .values-list li { display:flex; align-items:flex-start; gap:14px; margin-bottom:20px; }
  .value-icon { width:40px; height:40px; border-radius:10px; background:rgba(46,111,64,0.1); display:flex; align-items:center; justify-content:center; font-size:20px; flex-shrink:0; }
  .value-text h4 { font-size:16px; margin-bottom:4px; color:var(--dark); }
  .value-text p { font-size:14px; color:var(--mid); line-height:1.5; }

  /* ===== FOOTER ===== */
  footer { background:var(--dark); color:rgba(255,255,255,0.7); padding:60px 24px 24px; }
  .footer-inner { max-width:1280px; margin:0 auto; }
  .footer-grid { display:grid; grid-template-columns:2fr 1fr 1fr 1fr; gap:48px; margin-bottom:48px; }
  .footer-brand p { font-size:14px; line-height:1.7; margin:16px 0; }
  .footer-social { display:flex; gap:12px; }
  .social-btn { width:38px; height:38px; border-radius:8px; background:rgba(255,255,255,0.1); display:flex; align-items:center; justify-content:center; font-size:16px; transition:var(--transition); cursor:pointer; }
  .social-btn:hover { background:var(--leaf); }
  .footer-col h4 { color:#fff; font-family:'Playfair Display',serif; font-size:16px; margin-bottom:16px; }
  .footer-col ul { list-style:none; }
  .footer-col ul li { margin-bottom:10px; }
  .footer-col ul li a { color:rgba(255,255,255,0.6); text-decoration:none; font-size:14px; transition:var(--transition); }
  .footer-col ul li a:hover { color:var(--leaf); }
  .footer-bottom { border-top:1px solid rgba(255,255,255,0.1); padding-top:24px; display:flex; justify-content:space-between; align-items:center; font-size:13px; flex-wrap:wrap; gap:12px; }
  .certifications { display:flex; gap:10px; }
  .cert-badge { background:rgba(255,255,255,0.08); border:1px solid rgba(255,255,255,0.15); padding:6px 12px; border-radius:6px; font-size:12px; font-weight:500; color:rgba(255,255,255,0.8); }

  /* ===== NEWSLETTER ===== */
  .newsletter-section { background:var(--forest); padding:60px 24px; }
  .newsletter-inner { max-width:560px; margin:0 auto; text-align:center; }
  .newsletter-inner h2 { color:#fff; font-size:32px; margin-bottom:12px; }
  .newsletter-inner p { color:rgba(255,255,255,0.75); margin-bottom:24px; }
  .newsletter-form { display:flex; gap:12px; max-width:420px; margin:0 auto; }
  .newsletter-form input { flex:1; padding:14px 18px; border-radius:8px; border:none; font-family:'DM Sans',sans-serif; font-size:15px; }
  .newsletter-form input:focus { outline:3px solid var(--harvest); }

  /* ===== RESPONSIVE ===== */
  @media(max-width:1024px) {
    .checkout-grid, .dash-grid { grid-template-columns:1fr; }
    .dash-stats { grid-template-columns:1fr 1fr; }
    .footer-grid { grid-template-columns:1fr 1fr; }
  }
  @media(max-width:768px) {
    .nav-links { display:none; }
    .hamburger { display:flex; }
    .nav-links.mobile-open { display:flex; flex-direction:column; position:absolute; top:68px; left:0; right:0; background:var(--cream); border-bottom:1px solid var(--light-border); padding:16px; z-index:100; }
    .nav-links.mobile-open a { padding:12px 16px; }
    .hero-content { grid-template-columns:1fr; gap:40px; }
    .hero-visual { display:none; }
    .about-grid { grid-template-columns:1fr; }
    .account-layout { grid-template-columns:1fr; }
    .account-sidebar { position:static; }
    .form-row { grid-template-columns:1fr; }
    .time-slots { grid-template-columns:1fr 1fr; }
    .dash-stats { grid-template-columns:1fr 1fr; }
    .cart-sidebar { width:100%; right:-100%; }
    .tracking-steps { padding:0; }
    .footer-grid { grid-template-columns:1fr; gap:32px; }
    .pref-grid { grid-template-columns:1fr; }
  }
  @media(max-width:480px) {
    .dash-stats { grid-template-columns:1fr; }
    .section { padding:48px 16px; }
    .hero-stats { gap:20px; }
  }

  /* ===== LOADING SPINNER ===== */
  .spinner { display:inline-block; width:20px; height:20px; border:2px solid rgba(255,255,255,0.3); border-top-color:#fff; border-radius:50%; animation:spin .6s linear infinite; }
  @keyframes spin { to{transform:rotate(360deg)} }

  /* ===== MISC ===== */
  .divider { border:none; border-top:2px solid var(--light-border); margin:24px 0; }
  .text-center { text-align:center; }
  .mt-4 { margin-top:16px; }
  .mt-6 { margin-top:24px; }
  .text-forest { color:var(--forest); }
  .text-mid { color:var(--mid); font-size:14px; }
  .link { color:var(--forest); text-decoration:none; font-weight:500; }
  .link:hover { text-decoration:underline; }
  .chip-row { display:flex; gap:8px; flex-wrap:wrap; margin-bottom:12px; }
  .rating-stars { color:var(--harvest); font-size:16px; }

  .product-detail-grid { display:grid; grid-template-columns:1fr 1fr; gap:48px; align-items:start; }
  .product-detail-img { background:rgba(46,111,64,0.06); border-radius:var(--radius-lg); aspect-ratio:1; display:flex; align-items:center; justify-content:center; font-size:120px; }
  .nutrition-table { width:100%; border-collapse:collapse; font-size:14px; }
  .nutrition-table td { padding:8px 0; border-bottom:1px solid var(--light-border); }
  .nutrition-table td:first-child { color:var(--mid); }
  .nutrition-table td:last-child { text-align:right; font-weight:500; }

  /* Alert / info box */
  .info-box { border-radius:10px; padding:14px 18px; font-size:14px; margin-bottom:16px; display:flex; gap:10px; align-items:flex-start; }
  .info-box-green { background:rgba(46,111,64,0.08); border:1px solid rgba(46,111,64,0.2); color:var(--forest); }
  .info-box-gold { background:rgba(217,164,65,0.1); border:1px solid rgba(217,164,65,0.3); color:#7a5a18; }
  .info-box-icon { font-size:18px; }
</style>
</head>
<body>

<a href="#main-content" class="skip-link">Skip to main content</a>

<!-- ACCESSIBILITY BAR -->
<div id="a11y-bar" role="toolbar" aria-label="Accessibility options">
  <span>Accessibility:</span>
  <span style="color:rgba(255,255,255,0.6);font-size:12px">Text Size:</span>
  <span style="color:rgba(255,255,255,0.9);font-size:11px;font-weight:700" aria-hidden="true">A</span>
  <div id="fs-slider-wrap">
    <span aria-hidden="true" style="font-size:10px">A</span>
    <input type="range" id="fs-slider" min="12" max="24" value="16" step="1"
      aria-label="Adjust text size" oninput="applyFontSize(this.value)" style="width:90px;accent-color:#6BBF59">
    <span aria-hidden="true" style="font-size:16px">A</span>
  </div>
  <span id="fs-label" style="color:var(--leaf);font-size:12px;font-weight:700;min-width:30px">16px</span>
  <button onclick="resetFontSize()" aria-label="Reset text size to default" title="Reset font size">↺</button>
  <button onclick="toggleContrast()" id="contrast-btn" aria-label="Toggle high contrast mode">⊙ High Contrast</button>
  <button onclick="toggleScreenReader()" id="sr-toggle-btn" aria-label="Toggle screen reader panel" title="Screen Reader">🔊 Screen Reader</button>
</div>

<!-- SCREEN READER FAB -->
<button id="sr-fab" onclick="toggleScreenReader()" aria-label="Open screen reader" title="Screen Reader">🔊</button>

<!-- SCREEN READER PANEL -->
<div id="sr-panel" role="region" aria-label="Screen reader controls" aria-live="off">
  <div id="sr-header">
    <h3>🔊 Screen Reader</h3>
    <button onclick="toggleScreenReader()" style="background:none;border:none;color:#fff;cursor:pointer;font-size:18px;line-height:1" aria-label="Close screen reader">✕</button>
  </div>
  <div id="sr-controls">
    <button onclick="srReadPage()" id="sr-btn-page" aria-label="Read entire page">▶ Read Page</button>
    <button onclick="srReadSection()" id="sr-btn-section" aria-label="Read current section">📄 Section</button>
    <button onclick="srPause()" id="sr-btn-pause" aria-label="Pause reading">⏸ Pause</button>
    <button onclick="srStop()" id="sr-btn-stop" aria-label="Stop reading">⏹ Stop</button>
    <button onclick="srRewind()" id="sr-btn-rewind" aria-label="Rewind">⏮ Rewind</button>
  </div>
  <div id="sr-output" aria-live="polite" aria-label="Screen reader output">
    <em style="color:rgba(255,255,255,0.4)">Select "Read Page" to begin, or hover any element and press Space to read it aloud.</em>
  </div>
  <div id="sr-speed-row">
    <span>Speed:</span>
    <input type="range" id="sr-speed" min="0.5" max="2" step="0.1" value="1" aria-label="Reading speed" oninput="updateSRSpeed(this.value)">
    <span id="sr-speed-label">1×</span>
    <span style="margin-left:auto">Voice:</span>
    <select id="sr-voice-sel" style="background:rgba(255,255,255,0.1);border:1px solid rgba(255,255,255,0.2);color:#fff;padding:4px 6px;border-radius:6px;font-size:12px;font-family:'DM Sans',sans-serif" onchange="updateSRVoice()" aria-label="Select voice"></select>
  </div>
</div>

<!-- NAVBAR -->
<nav id="navbar" role="navigation" aria-label="Main navigation">
  <div class="nav-inner">
    <a href="#" class="nav-logo" onclick="showPage('home')" aria-label="Greenfield Local Hub Home">
      <div class="nav-logo-icon" aria-hidden="true">🌿</div>
      <div>
        <div class="nav-logo-text">Greenfield</div>
        <div class="nav-logo-sub">LOCAL HUB</div>
      </div>
    </a>
    <div class="nav-links" id="nav-links" role="menubar">
      <a href="#" role="menuitem" onclick="showPage('home')" class="active" id="nav-home">Home</a>
      <a href="#" role="menuitem" onclick="showPage('shop')">Shop</a>
      <a href="#" role="menuitem" onclick="showPage('offers')">Offers</a>
      <a href="#" role="menuitem" onclick="showPage('track')">Track Order</a>
      <a href="#" role="menuitem" onclick="showPage('about')">Our Farm</a>
      <a href="#" role="menuitem" onclick="showPage('contact')">Contact</a>
    </div>
    <div class="nav-actions">
      <button class="nav-icon-btn" onclick="showPage('offers')" aria-label="View offers">🏷️</button>
      <button class="nav-icon-btn" onclick="openCart()" aria-label="Open shopping cart" id="cart-btn">
        🛒 <span class="badge" id="cart-count" aria-live="polite">0</span>
      </button>
      <div id="nav-user-area">
        <button class="btn btn-primary btn-sm" onclick="showModal('login-modal')" id="login-btn">Sign In</button>
      </div>
      <button class="hamburger" id="hamburger" onclick="toggleMobileMenu()" aria-label="Toggle menu" aria-expanded="false">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
</nav>

<!-- CART OVERLAY -->
<div class="cart-overlay" id="cart-overlay" onclick="closeCart()" aria-hidden="true"></div>

<!-- CART SIDEBAR -->
<aside class="cart-sidebar" id="cart-sidebar" role="complementary" aria-label="Shopping cart">
  <div class="cart-header">
    <h3>🛒 Your Basket</h3>
    <button onclick="closeCart()" class="modal-close" aria-label="Close cart">✕</button>
  </div>
  <div class="cart-body" id="cart-items-list" aria-live="polite"></div>
  <div class="cart-footer" id="cart-footer" style="display:none">
    <div class="loyalty-note" id="cart-loyalty-note"></div>
    <div class="cart-total">
      <span class="cart-total-label">Total</span>
      <span class="cart-total-price" id="cart-total">£0.00</span>
    </div>
    <button class="btn btn-primary" style="width:100%;justify-content:center;margin-top:12px" onclick="showPage('checkout');closeCart()">Proceed to Checkout →</button>
    <button class="btn btn-outline" style="width:100%;justify-content:center;margin-top:10px" onclick="closeCart()">Continue Shopping</button>
  </div>
</aside>

<!-- TOAST CONTAINER -->
<div id="toast-container" aria-live="polite" aria-atomic="true"></div>

<!-- ===================== MAIN CONTENT ===================== -->
<main id="main-content">

<!-- ======== HOME PAGE ======== -->
<div class="page active" id="page-home">
  <!-- HERO -->
  <section id="hero" aria-label="Welcome to Greenfield Local Hub">
    <div class="hero-bg-pattern" aria-hidden="true"></div>
    <div class="hero-content">
      <div>
        <div class="hero-badge">🌱 Certified Organic Farm — Est. 1987</div>
        <h1 class="hero-title">Farm Fresh, <span>Locally</span> Grown with Pride</h1>
        <p class="hero-desc">From our Greenfield fields to your doorstep — seasonal produce, artisan drinks, and homemade preserves. Full price transparency, ethical farming, delivered with care.</p>
        <div class="hero-actions">
          <button class="btn btn-secondary" onclick="showPage('shop')" style="font-size:16px;padding:14px 28px">Shop Now 🛒</button>
          <button class="btn" style="background:rgba(255,255,255,0.15);color:#fff;border:2px solid rgba(255,255,255,0.4)" onclick="showPage('about')">Our Story</button>
        </div>
        <div class="hero-stats" role="list">
          <div class="hero-stat" role="listitem"><div class="hero-stat-num">200+</div><div class="hero-stat-label">Products</div></div>
          <div class="hero-stat" role="listitem"><div class="hero-stat-num">4,800+</div><div class="hero-stat-label">Happy Customers</div></div>
          <div class="hero-stat" role="listitem"><div class="hero-stat-num">37yrs</div><div class="hero-stat-label">Family Farming</div></div>
          <div class="hero-stat" role="listitem"><div class="hero-stat-num">12mi</div><div class="hero-stat-label">Delivery Radius</div></div>
        </div>
      </div>
      <div class="hero-visual" aria-hidden="true">
        <div class="hero-card"><span class="hero-card-emoji">🥕</span><h4>Fresh Veg Boxes</h4><p>Harvested weekly</p></div>
        <div class="hero-card"><span class="hero-card-emoji">🍯</span><h4>Raw Honey</h4><p>Single-origin</p></div>
        <div class="hero-card"><span class="hero-card-emoji">🥛</span><h4>Dairy & Eggs</h4><p>Free-range</p></div>
        <div class="hero-card"><span class="hero-card-emoji">🍎</span><h4>Orchard Fruits</h4><p>In season</p></div>
      </div>
    </div>
  </section>

  <!-- FEATURES -->
  <section class="section" aria-labelledby="features-heading">
    <div class="section-inner">
      <div class="section-header">
        <div class="section-eyebrow">Why Choose Greenfield</div>
        <h2 id="features-heading">Farm to Fork, Every Step Transparent</h2>
        <p>We believe you deserve to know exactly where your food comes from — including how it was grown, what it costs us, and why we charge what we do.</p>
      </div>
      <div class="features-grid">
        <div class="feature-card">
          <div class="feature-icon" aria-hidden="true">💰</div>
          <h3>Full Price Transparency</h3>
          <p>We show you our cost breakdown — farming, packaging, delivery. No hidden margins or vague pricing.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon" aria-hidden="true">🌱</div>
          <h3>Farming Method Labels</h3>
          <p>Every product shows our growing methods — organic, pasture-raised, regenerative — so you can choose with confidence.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon" aria-hidden="true">🚚</div>
          <h3>Click & Collect or Deliver</h3>
          <p>Order for same-week collection from the farm gate, or get free delivery on orders over £35 within 12 miles.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon" aria-hidden="true">📍</div>
          <h3>Live Order Tracking</h3>
          <p>Follow your order from harvest to handover with real-time status updates and delivery tracking.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon" aria-hidden="true">🎁</div>
          <h3>Loyalty Rewards</h3>
          <p>Earn Green Points on every purchase. Redeem for discounts, free products, and exclusive farm experiences.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon" aria-hidden="true">♿</div>
          <h3>Inclusive Design</h3>
          <p>Screen reader support, adjustable text size, high-contrast mode, and keyboard-only navigation throughout.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- SEASONAL PICKS -->
  <section class="section" style="background:var(--white)" aria-labelledby="seasonal-heading">
    <div class="section-inner">
      <div class="section-header">
        <div class="section-eyebrow">Spring 2026</div>
        <h2 id="seasonal-heading">Seasonal Highlights</h2>
        <p>What's fresh from the fields this week</p>
      </div>
      <div class="products-grid" id="seasonal-grid"></div>
      <div class="text-center" style="margin-top:32px">
        <button class="btn btn-primary" onclick="showPage('shop')" style="font-size:16px;padding:14px 32px">View All Products →</button>
      </div>
    </div>
  </section>

  <!-- LOYALTY TEASER -->
  <section class="section" aria-labelledby="loyalty-teaser-heading">
    <div class="section-inner">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:48px;align-items:center">
        <div>
          <div class="section-eyebrow">Green Points</div>
          <h2 id="loyalty-teaser-heading">Shop More, Save More</h2>
          <p style="color:var(--mid);line-height:1.7;margin:16px 0">Join thousands of loyal Greenfield customers earning points on every order. Reach Gold status for exclusive early-harvest access and personalised veg boxes.</p>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;margin:24px 0">
            <div style="background:var(--white);border-radius:12px;padding:20px;border:1px solid var(--light-border)">
              <div style="font-size:28px;margin-bottom:8px">🌿</div>
              <div style="font-weight:700;font-size:15px">Seedling</div>
              <div style="font-size:12px;color:var(--mid)">0–499 points</div>
            </div>
            <div style="background:var(--white);border-radius:12px;padding:20px;border:1px solid var(--light-border)">
              <div style="font-size:28px;margin-bottom:8px">🌳</div>
              <div style="font-weight:700;font-size:15px">Grove</div>
              <div style="font-size:12px;color:var(--mid)">500–1499 points</div>
            </div>
            <div style="background:linear-gradient(135deg,var(--harvest),#e8832a);border-radius:12px;padding:20px;">
              <div style="font-size:28px;margin-bottom:8px">🌟</div>
              <div style="font-weight:700;font-size:15px;color:#fff">Gold Harvest</div>
              <div style="font-size:12px;color:rgba(255,255,255,0.8)">1500+ points</div>
            </div>
            <div style="background:linear-gradient(135deg,var(--forest),#1a4a2a);border-radius:12px;padding:20px;">
              <div style="font-size:28px;margin-bottom:8px">👑</div>
              <div style="font-weight:700;font-size:15px;color:#fff">Greenfield Elite</div>
              <div style="font-size:12px;color:rgba(255,255,255,0.7)">3000+ points</div>
            </div>
          </div>
          <button class="btn btn-primary" onclick="showModal('register-modal')">Join Free Today →</button>
        </div>
        <div style="background:linear-gradient(135deg,var(--forest),#1a4a2a);border-radius:24px;padding:36px;color:#fff;text-align:center">
          <div style="font-size:60px;margin-bottom:16px">🏆</div>
          <h3 style="font-size:24px;margin-bottom:8px">Earn 1 Point<br>per £1 Spent</h3>
          <p style="opacity:.8;font-size:14px;line-height:1.6;margin-bottom:24px">Points never expire while your account is active. Use them for discounts, free boxes, or farm experiences.</p>
          <div style="background:rgba(255,255,255,0.1);border-radius:12px;padding:16px;">
            <div style="font-size:13px;opacity:.7;margin-bottom:4px">New member welcome bonus</div>
            <div style="font-family:'Playfair Display',serif;font-size:38px;color:var(--harvest);font-weight:900">100pts</div>
            <div style="font-size:12px;opacity:.7">just for signing up!</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- NEWSLETTER -->
  <section class="newsletter-section" aria-labelledby="newsletter-heading">
    <div class="newsletter-inner">
      <h2 id="newsletter-heading">Stay in the Season 🌾</h2>
      <p>Get weekly harvest updates, recipe ideas, and exclusive early-bird offers straight to your inbox.</p>
      <div class="newsletter-form">
        <label for="newsletter-email" class="sr-only">Email address</label>
        <input type="email" id="newsletter-email" placeholder="your@email.com" autocomplete="email">
        <button class="btn btn-secondary" onclick="subscribeNewsletter()">Subscribe</button>
      </div>
    </div>
  </section>
</div>

<!-- ======== SHOP PAGE ======== -->
<div class="page" id="page-shop">
  <div class="section">
    <div class="section-inner">
      <div class="section-header">
        <div class="section-eyebrow">Our Produce</div>
        <h2>The Greenfield Shop</h2>
        <p>Everything grown or made right here on our farm. Prices are transparent — hover any product to see our cost breakdown.</p>
      </div>
      <div class="products-filters" role="group" aria-label="Product category filters">
        <div class="search-bar" role="search">
          <span aria-hidden="true">🔍</span>
          <label for="product-search" class="sr-only">Search products</label>
          <input type="search" id="product-search" placeholder="Search products..." oninput="filterProducts()" aria-label="Search products">
        </div>
        <button class="filter-btn active" onclick="setFilter('all',this)" aria-pressed="true">All Products</button>
        <button class="filter-btn" onclick="setFilter('vegetables',this)" aria-pressed="false">🥕 Vegetables</button>
        <button class="filter-btn" onclick="setFilter('fruit',this)" aria-pressed="false">🍎 Fruit</button>
        <button class="filter-btn" onclick="setFilter('dairy',this)" aria-pressed="false">🥛 Dairy & Eggs</button>
        <button class="filter-btn" onclick="setFilter('drinks',this)" aria-pressed="false">🍹 Drinks</button>
        <button class="filter-btn" onclick="setFilter('preserves',this)" aria-pressed="false">🫙 Preserves</button>
        <button class="filter-btn" onclick="setFilter('meat',this)" aria-pressed="false">🥩 Meat</button>
        <button class="filter-btn" onclick="setFilter('organic',this)" aria-pressed="false">🌿 Organic Only</button>
      </div>
      <div class="products-grid" id="products-grid" aria-live="polite" aria-label="Product listings"></div>
    </div>
  </div>
</div>

<!-- ======== PRODUCT DETAIL PAGE ======== -->
<div class="page" id="page-product">
  <div class="section">
    <div class="section-inner">
      <button class="btn btn-outline btn-sm" onclick="showPage('shop')" style="margin-bottom:24px">← Back to Shop</button>
      <div class="product-detail-grid" id="product-detail-content"></div>
    </div>
  </div>
</div>

<!-- ======== CHECKOUT PAGE ======== -->
<div class="page" id="page-checkout">
  <div class="section">
    <div class="section-inner">
      <div class="section-header" style="margin-bottom:32px">
        <div class="section-eyebrow">Almost There</div>
        <h2>Complete Your Order</h2>
      </div>
      <div class="checkout-grid">
        <div>
          <!-- Order Type -->
          <div class="checkout-section">
            <h3>Fulfilment Method</h3>
            <div class="order-type-toggle" role="group" aria-label="Choose collection or delivery">
              <button class="order-type-btn active" onclick="setOrderType('collect',this)" id="btn-collect" aria-pressed="true">
                <span class="type-icon">🏡</span>
                <span class="type-label">Click & Collect</span>
                <span class="type-desc">Free — pick up at the farm</span>
              </button>
              <button class="order-type-btn" onclick="setOrderType('deliver',this)" id="btn-deliver" aria-pressed="false">
                <span class="type-icon">🚚</span>
                <span class="type-label">Home Delivery</span>
                <span class="type-desc">Free over £35, else £3.50</span>
              </button>
            </div>
            <div id="delivery-address-section" style="display:none">
              <div class="form-row">
                <div class="form-group"><label>Address Line 1</label><input type="text" id="addr1" placeholder="123 High Street" autocomplete="address-line1"></div>
                <div class="form-group"><label>Address Line 2</label><input type="text" id="addr2" placeholder="Optional" autocomplete="address-line2"></div>
              </div>
              <div class="form-row">
                <div class="form-group"><label>Town / City</label><input type="text" id="town" placeholder="Greenfield" autocomplete="address-level2"></div>
                <div class="form-group"><label>Postcode</label><input type="text" id="postcode" placeholder="GF1 2AB" autocomplete="postal-code"></div>
              </div>
            </div>
            <div id="collect-info" class="info-box info-box-green">
              <span class="info-box-icon">📍</span>
              <div><strong>Greenfield Farm</strong>, Meadow Lane, Greenfield GF1 1AA<br><small>Open Mon–Sat 8am–6pm, Sun 9am–2pm</small></div>
            </div>
          </div>

          <!-- Time Slot -->
          <div class="checkout-section">
            <h3>Choose a Time Slot</h3>
            <div class="form-group" style="margin-bottom:16px">
              <label>Date</label>
              <select id="slot-date" onchange="updateTimeSlots()" aria-label="Choose date">
                <option value="">Select a date...</option>
              </select>
            </div>
            <div class="time-slots" id="time-slots" aria-label="Available time slots" role="group"></div>
          </div>

          <!-- Customer Info -->
          <div class="checkout-section">
            <h3>Your Details</h3>
            <div class="form-row">
              <div class="form-group"><label>First Name</label><input type="text" id="fname" placeholder="Jane" autocomplete="given-name"></div>
              <div class="form-group"><label>Last Name</label><input type="text" id="lname" placeholder="Smith" autocomplete="family-name"></div>
            </div>
            <div class="form-group"><label>Email</label><input type="email" id="co-email" placeholder="jane@example.com" autocomplete="email"></div>
            <div class="form-group"><label>Phone</label><input type="tel" id="co-phone" placeholder="07700 900123" autocomplete="tel"></div>
            <div class="form-group"><label>Order Notes (optional)</label><textarea id="co-notes" placeholder="Allergy info, gate code, etc."></textarea></div>
          </div>

          <!-- Voucher -->
          <div class="checkout-section">
            <h3>Voucher / Discount Code</h3>
            <div class="voucher-row">
              <div class="form-group" style="flex:1;margin:0"><label class="sr-only">Voucher code</label><input type="text" id="voucher-input" placeholder="e.g. SPRING20" style="text-transform:uppercase"></div>
              <button class="btn btn-outline" onclick="applyVoucher()" style="margin-top:0;height:47px">Apply</button>
            </div>
            <div id="voucher-msg" style="margin-top:8px;font-size:14px"></div>
          </div>

          <!-- Payment -->
          <div class="checkout-section">
            <h3>Payment</h3>
            <div class="info-box info-box-gold"><span class="info-box-icon">🔒</span><span>Secure payment — card details are encrypted. We never store your full card number.</span></div>
            <div class="form-group"><label>Name on Card</label><input type="text" id="card-name" placeholder="Jane Smith" autocomplete="cc-name"></div>
            <div class="form-group"><label>Card Number</label><input type="text" id="card-num" placeholder="•••• •••• •••• ••••" maxlength="19" oninput="formatCard(this)" autocomplete="cc-number"></div>
            <div class="form-row">
              <div class="form-group"><label>Expiry</label><input type="text" id="card-exp" placeholder="MM/YY" maxlength="5" autocomplete="cc-exp"></div>
              <div class="form-group"><label>CVV</label><input type="text" id="card-cvv" placeholder="•••" maxlength="4" autocomplete="cc-csc"></div>
            </div>
            <div class="form-group">
              <input type="checkbox" id="save-card" style="width:auto;margin-right:8px">
              <label for="save-card" style="display:inline;font-size:14px;color:var(--mid)">Save card for future orders</label>
            </div>
          </div>
        </div>

        <!-- ORDER SUMMARY -->
        <div>
          <div class="order-summary-card">
            <h3 style="font-family:'Playfair Display',serif;font-size:20px;color:var(--forest);margin-bottom:20px">Order Summary</h3>
            <div id="checkout-items"></div>
            <hr class="divider">
            <div class="summary-line"><span>Subtotal</span><span id="s-subtotal">£0.00</span></div>
            <div class="summary-line" id="s-delivery-row"><span>Delivery</span><span id="s-delivery">Free</span></div>
            <div class="summary-line discount" id="s-discount-row" style="display:none"><span>Discount</span><span id="s-discount">-£0.00</span></div>
            <div class="summary-line" id="s-loyalty-row" style="display:none"><span>Loyalty Discount</span><span id="s-loyalty-val">-£0.00</span></div>
            <div class="summary-line total"><span>Total</span><span id="s-total">£0.00</span></div>
            <div class="loyalty-note" id="checkout-loyalty-note" style="margin-top:12px"></div>
            <button class="btn btn-primary" style="width:100%;justify-content:center;margin-top:16px;font-size:16px;padding:15px" onclick="placeOrder()" id="place-order-btn">
              Place Order 🎉
            </button>
            <p style="font-size:12px;color:var(--mid);text-align:center;margin-top:10px">By placing your order you agree to our <a href="#" class="link">Terms of Service</a> and <a href="#" class="link">Privacy Policy</a>.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ======== ORDER CONFIRMATION PAGE ======== -->
<div class="page" id="page-confirmation">
  <div class="section">
    <div class="section-inner" style="max-width:600px;margin:0 auto;text-align:center">
      <div style="font-size:80px;margin-bottom:24px">🎉</div>
      <h2 style="font-size:36px;color:var(--forest);margin-bottom:12px">Order Confirmed!</h2>
      <p style="color:var(--mid);font-size:16px;line-height:1.7;margin-bottom:28px" id="confirm-message"></p>
      <div class="checkout-section" style="text-align:left;max-width:480px;margin:0 auto 24px">
        <h3>Order Details</h3>
        <div id="confirm-details"></div>
      </div>
      <div style="display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
        <button class="btn btn-primary" onclick="showPage('track')">Track My Order 📍</button>
        <button class="btn btn-outline" onclick="showPage('shop')">Continue Shopping</button>
        <button class="btn btn-outline" onclick="showPage('account')">View My Account</button>
      </div>
    </div>
  </div>
</div>

<!-- ======== TRACK ORDER PAGE ======== -->
<div class="page" id="page-track">
  <div class="tracking-hero">
    <h2>Order Tracking</h2>
    <p>Enter your order number or email to see real-time status</p>
    <div class="tracking-number-input">
      <label for="track-input" class="sr-only">Order number or email</label>
      <input type="text" id="track-input" placeholder="Order number or email..." value="">
      <button class="btn btn-secondary" onclick="trackOrder()">Track →</button>
    </div>
  </div>
  <div class="section">
    <div class="section-inner">
      <div id="tracking-result"></div>
      <div id="recent-orders-section" style="max-width:640px;margin:0 auto">
        <h3 style="font-family:'Playfair Display',serif;font-size:22px;color:var(--forest);margin-bottom:20px">Your Recent Orders</h3>
        <div id="recent-orders-list"></div>
      </div>
    </div>
  </div>
</div>

<!-- ======== OFFERS PAGE ======== -->
<div class="page" id="page-offers">
  <div class="section">
    <div class="section-inner">
      <div class="section-header">
        <div class="section-eyebrow">This Week</div>
        <h2>Current Offers & Deals</h2>
        <p>Seasonal promotions, loyalty rewards, and exclusive subscriber discounts. All automatically applied at checkout.</p>
      </div>
      <div class="offers-grid">
        <div class="offer-card">
          <div class="offer-banner offer-banner-1">
            <div class="offer-pct">20%</div>
            <div class="offer-off">OFF</div>
          </div>
          <div class="offer-body">
            <h3>Spring Veg Box</h3>
            <p>Save 20% on our weekly mixed veg box — freshly harvested every Monday morning.</p>
            <div class="offer-code" onclick="copyCode('SPRING20')" role="button" tabindex="0" aria-label="Copy code SPRING20" onkeypress="if(event.key==='Enter')copyCode('SPRING20')">SPRING20</div>
            <div class="offer-expiry">Expires 31 March 2026</div>
            <div class="countdown" id="countdown-1" aria-live="polite"></div>
          </div>
        </div>
        <div class="offer-card">
          <div class="offer-banner offer-banner-2">
            <div class="offer-pct">£5</div>
            <div class="offer-off">OFF £30+</div>
          </div>
          <div class="offer-body">
            <h3>New Customer Welcome</h3>
            <p>First order only. Valid on everything in the shop, including sale items.</p>
            <div class="offer-code" onclick="copyCode('WELCOME5')" role="button" tabindex="0" aria-label="Copy code WELCOME5" onkeypress="if(event.key==='Enter')copyCode('WELCOME5')">WELCOME5</div>
            <div class="offer-expiry">No expiry — new customers only</div>
          </div>
        </div>
        <div class="offer-card">
          <div class="offer-banner offer-banner-3">
            <div class="offer-pct">3 for</div>
            <div class="offer-off">£10 JAMS</div>
          </div>
          <div class="offer-body">
            <h3>Jam & Preserve Bundle</h3>
            <p>Mix and match any three jars from our homemade preserves range for just £10.</p>
            <div class="offer-code" onclick="copyCode('3JAM10')" role="button" tabindex="0" aria-label="Copy code 3JAM10" onkeypress="if(event.key==='Enter')copyCode('3JAM10')">3JAM10</div>
            <div class="offer-expiry">While stocks last</div>
          </div>
        </div>
        <div class="offer-card">
          <div class="offer-banner" style="background:linear-gradient(135deg,var(--forest),var(--leaf));padding:24px;text-align:center">
            <div style="font-size:48px;margin-bottom:8px">🥛</div>
            <div class="offer-off" style="color:#fff;font-size:20px;font-weight:700">Free Milk</div>
          </div>
          <div class="offer-body">
            <h3>Subscribe & Save</h3>
            <p>Sign up for a weekly dairy subscription and get a free pint of whole milk every fortnight.</p>
            <div class="offer-code" onclick="copyCode('DAIRY-SUB')" role="button" tabindex="0" aria-label="Copy code DAIRY-SUB" onkeypress="if(event.key==='Enter')copyCode('DAIRY-SUB')">DAIRY-SUB</div>
            <div class="offer-expiry">Ongoing subscriber benefit</div>
          </div>
        </div>
        <div class="offer-card">
          <div class="offer-banner offer-banner-1" style="background:linear-gradient(135deg,var(--harvest),var(--bark))">
            <div class="offer-pct">15%</div>
            <div class="offer-off">OFF DRINKS</div>
          </div>
          <div class="offer-body">
            <h3>Homemade Cordials</h3>
            <p>All elderflower, apple, and rhubarb cordials — now 15% off for the spring season.</p>
            <div class="offer-code" onclick="copyCode('CORDIAL15')" role="button" tabindex="0" aria-label="Copy code CORDIAL15" onkeypress="if(event.key==='Enter')copyCode('CORDIAL15')">CORDIAL15</div>
            <div class="offer-expiry">April 2026 only</div>
          </div>
        </div>
        <div class="offer-card" style="background:linear-gradient(135deg,var(--forest),#1a4a2a);border:none">
          <div style="padding:32px;text-align:center">
            <div style="font-size:48px;margin-bottom:16px">👑</div>
            <h3 style="color:#fff;font-size:20px;margin-bottom:8px">Gold Harvest Members</h3>
            <p style="color:rgba(255,255,255,0.75);font-size:14px;margin-bottom:16px">Exclusive 25% off all orders, free delivery on everything, and first access to limited seasonal boxes.</p>
            <button class="btn btn-secondary" onclick="showModal('register-modal')">Join & Unlock →</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ======== ABOUT PAGE ======== -->
<div class="page" id="page-about">
  <div class="section">
    <div class="section-inner">
      <div class="about-grid">
        <div>
          <div class="section-eyebrow">Est. 1987</div>
          <h2 style="color:var(--forest);font-size:clamp(28px,4vw,44px);margin-bottom:20px">A Family Farm with<br>Deep Roots</h2>
          <p style="color:var(--mid);line-height:1.7;margin-bottom:24px">Greenfield Local Hub started as a small market-garden plot tended by the Whitmore family. Over 37 years, we've grown into a thriving 140-acre mixed farm while keeping our core values intact: honest food, fair prices, and a deep respect for the land.</p>
          <ul class="values-list">
            <li>
              <div class="value-icon" aria-hidden="true">🌿</div>
              <div class="value-text"><h4>Certified Organic</h4><p>No synthetic pesticides or fertilisers. Every field is certified by the Soil Association. We publish our annual inspection reports online.</p></div>
            </li>
            <li>
              <div class="value-icon" aria-hidden="true">♻️</div>
              <div class="value-text"><h4>Regenerative Practices</h4><p>Cover cropping, no-till cultivation, and composting everything back into the soil. We aim to leave the land healthier each year.</p></div>
            </li>
            <li>
              <div class="value-icon" aria-hidden="true">🐄</div>
              <div class="value-text"><h4>Animal Welfare</h4><p>All our livestock is pasture-raised year-round. Our cows, chickens, and pigs have access to open pasture every day.</p></div>
            </li>
            <li>
              <div class="value-icon" aria-hidden="true">💰</div>
              <div class="value-text"><h4>Transparent Pricing</h4><p>We show our cost breakdowns publicly. We believe customers deserve to know the true cost of producing honest food.</p></div>
            </li>
          </ul>
        </div>
        <div class="about-visual" aria-hidden="true">
          <div class="about-img-card">🌾</div>
          <div class="about-img-card">🐄</div>
          <div class="about-img-card">🥬</div>
          <div class="about-img-card">🍎</div>
        </div>
      </div>
    </div>
  </div>
  <!-- Farm certifications -->
  <section class="section" style="background:var(--white);padding-top:40px;padding-bottom:40px" aria-labelledby="certs-heading">
    <div class="section-inner">
      <div class="section-header" style="margin-bottom:28px">
        <h3 id="certs-heading" style="font-family:'Playfair Display',serif;font-size:24px;color:var(--forest)">Our Certifications</h3>
      </div>
      <div style="display:flex;gap:16px;flex-wrap:wrap;justify-content:center">
        <div style="background:var(--cream);border-radius:12px;padding:20px 28px;text-align:center;border:1px solid var(--light-border)"><div style="font-size:36px;margin-bottom:8px">🌿</div><div style="font-weight:700;font-size:14px">Soil Association</div><div style="font-size:12px;color:var(--mid)">Certified Organic</div></div>
        <div style="background:var(--cream);border-radius:12px;padding:20px 28px;text-align:center;border:1px solid var(--light-border)"><div style="font-size:36px;margin-bottom:8px">🐝</div><div style="font-weight:700;font-size:14px">LEAF Marque</div><div style="font-size:12px;color:var(--mid)">Sustainable Farming</div></div>
        <div style="background:var(--cream);border-radius:12px;padding:20px 28px;text-align:center;border:1px solid var(--light-border)"><div style="font-size:36px;margin-bottom:8px">🌳</div><div style="font-weight:700;font-size:14px">Carbon Neutral</div><div style="font-size:12px;color:var(--mid)">Net Zero Since 2022</div></div>
        <div style="background:var(--cream);border-radius:12px;padding:20px 28px;text-align:center;border:1px solid var(--light-border)"><div style="font-size:36px;margin-bottom:8px">🏆</div><div style="font-weight:700;font-size:14px">Great Taste Award</div><div style="font-size:12px;color:var(--mid)">3 Star — 2025</div></div>
        <div style="background:var(--cream);border-radius:12px;padding:20px 28px;text-align:center;border:1px solid var(--light-border)"><div style="font-size:36px;margin-bottom:8px">🐄</div><div style="font-weight:700;font-size:14font-size">RSPCA Assured</div><div style="font-size:12px;color:var(--mid)">Animal Welfare</div></div>
      </div>
    </div>
  </section>
</div>

<!-- ======== ACCOUNT PAGE ======== -->
<div class="page" id="page-account">
  <div class="section">
    <div class="section-inner">
      <div class="section-header" style="margin-bottom:32px">
        <div class="section-eyebrow">My Greenfield</div>
        <h2>My Account</h2>
      </div>
      <div class="account-layout">
        <!-- Sidebar -->
        <aside class="account-sidebar" aria-label="Account navigation">
          <div class="account-avatar" id="acc-avatar" aria-hidden="true">J</div>
          <div class="account-name" id="acc-name">Jane Smith</div>
          <div class="account-email" id="acc-email"><a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="3e545f505b7e5b535f5752105d5153">[email&#160;protected]</a></div>
          <nav class="account-nav" aria-label="Account sections">
            <a href="#" onclick="switchAccountPanel('orders',this)" class="active" id="acc-nav-orders"><span>📦</span><span>My Orders</span></a>
            <a href="#" onclick="switchAccountPanel('loyalty',this)" id="acc-nav-loyalty"><span>🏆</span><span>Loyalty & Points</span></a>
            <a href="#" onclick="switchAccountPanel('profile',this)" id="acc-nav-profile"><span>👤</span><span>Profile</span></a>
            <a href="#" onclick="switchAccountPanel('addresses',this)" id="acc-nav-addresses"><span>📍</span><span>Addresses</span></a>
            <a href="#" onclick="switchAccountPanel('prefs',this)" id="acc-nav-prefs"><span>⚙️</span><span>Preferences</span></a>
            <a href="#" onclick="switchAccountPanel('producer',this)" id="acc-nav-producer"><span>🌾</span><span>Producer Dashboard</span></a>
            <a href="#" onclick="logoutUser()" style="color:#e74c3c;margin-top:12px"><span>🚪</span><span>Sign Out</span></a>
          </nav>
        </aside>
        <!-- Panels -->
        <div>
          <!-- Orders Panel -->
          <div class="account-panel active" id="panel-orders">
            <div class="account-section">
              <h3>My Orders</h3>
              <div id="orders-list"></div>
            </div>
          </div>
          <!-- Loyalty Panel -->
          <div class="account-panel" id="panel-loyalty">
            <div class="loyalty-card" id="loyalty-card-display"></div>
            <div class="account-section">
              <h3>Redeem Rewards</h3>
              <div class="rewards-grid" id="rewards-grid"></div>
            </div>
            <div class="account-section" id="loyalty-history-section">
              <h3>Points History</h3>
              <div id="points-history"></div>
            </div>
          </div>
          <!-- Profile Panel -->
          <div class="account-panel" id="panel-profile">
            <div class="account-section">
              <h3>Personal Information</h3>
              <div class="form-row">
                <div class="form-group"><label>First Name</label><input type="text" id="pf-fname" value="Jane"></div>
                <div class="form-group"><label>Last Name</label><input type="text" id="pf-lname" value="Smith"></div>
              </div>
              <div class="form-group"><label>Email</label><input type="email" id="pf-email" value="jane@email.com"></div>
              <div class="form-group"><label>Phone</label><input type="tel" id="pf-phone" value="07700 900123"></div>
              <div class="form-group"><label>Date of Birth</label><input type="date" id="pf-dob" value="1988-06-15"></div>
              <button class="btn btn-primary" onclick="saveProfile()">Save Changes</button>
            </div>
            <div class="account-section">
              <h3>Change Password</h3>
              <div class="form-group"><label>Current Password</label><input type="password" id="pw-current" placeholder="••••••••"></div>
              <div class="form-group"><label>New Password</label><input type="password" id="pw-new" placeholder="••••••••"></div>
              <div class="form-group"><label>Confirm New Password</label><input type="password" id="pw-confirm" placeholder="••••••••"></div>
              <button class="btn btn-primary" onclick="changePassword()">Update Password</button>
            </div>
          </div>
          <!-- Addresses Panel -->
          <div class="account-panel" id="panel-addresses">
            <div class="account-section">
              <h3>Saved Addresses</h3>
              <div id="addresses-list"></div>
              <button class="btn btn-outline btn-sm" style="margin-top:16px" onclick="showModal('add-address-modal')">+ Add New Address</button>
            </div>
          </div>
          <!-- Preferences Panel -->
          <div class="account-panel" id="panel-prefs">
            <div class="account-section">
              <h3>Notifications</h3>
              <div class="pref-grid">
                <div class="pref-toggle"><label>Email Offers</label><label class="toggle-switch"><input type="checkbox" checked id="pref-email-offers"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>Order Updates</label><label class="toggle-switch"><input type="checkbox" checked id="pref-order-updates"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>Seasonal Newsletter</label><label class="toggle-switch"><input type="checkbox" checked id="pref-newsletter"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>Loyalty Reminders</label><label class="toggle-switch"><input type="checkbox" checked id="pref-loyalty"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>New Arrivals</label><label class="toggle-switch"><input type="checkbox" id="pref-new-arrivals"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>SMS Updates</label><label class="toggle-switch"><input type="checkbox" id="pref-sms"><span class="toggle-slider"></span></label></div>
              </div>
              <button class="btn btn-primary btn-sm" style="margin-top:20px" onclick="savePrefs()">Save Preferences</button>
            </div>
            <div class="account-section">
              <h3>Dietary Preferences</h3>
              <div class="pref-grid">
                <div class="pref-toggle"><label>Vegetarian</label><label class="toggle-switch"><input type="checkbox" id="diet-veg"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>Vegan</label><label class="toggle-switch"><input type="checkbox" id="diet-vegan"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>Gluten Free</label><label class="toggle-switch"><input type="checkbox" id="diet-gf"><span class="toggle-slider"></span></label></div>
                <div class="pref-toggle"><label>Dairy Free</label><label class="toggle-switch"><input type="checkbox" id="diet-df"><span class="toggle-slider"></span></label></div>
              </div>
            </div>
          </div>

          <!-- Producer Dashboard Panel -->
          <div class="account-panel" id="panel-producer">
            <div class="dash-stats">
              <div class="dash-stat-card"><div class="stat-label">Today's Orders</div><div class="stat-value">14</div><div class="stat-delta stat-up">↑ 3 vs yesterday</div></div>
              <div class="dash-stat-card"><div class="stat-label">This Week Revenue</div><div class="stat-value">£842</div><div class="stat-delta stat-up">↑ 12% vs last week</div></div>
              <div class="dash-stat-card"><div class="stat-label">Active Products</div><div class="stat-value" id="dash-active-products">0</div><div class="stat-delta stat-up">All in stock</div></div>
              <div class="dash-stat-card"><div class="stat-label">Low Stock Alerts</div><div class="stat-value stat-down" id="dash-low-stock">2</div><div class="stat-delta stat-down">Action needed</div></div>
            </div>
            <div class="dash-grid">
              <div>
                <div class="dash-section">
                  <h3>Recent Orders <button class="btn btn-outline btn-sm" onclick="showModal('filter-modal')">Filter</button></h3>
                  <table class="orders-table" aria-label="Recent orders">
                    <thead>
                      <tr><th>Order #</th><th>Customer</th><th>Total</th><th>Type</th><th>Status</th><th>Action</th></tr>
                    </thead>
                    <tbody id="dash-orders-table"></tbody>
                  </table>
                </div>
              </div>
              <div>
                <div class="dash-section">
                  <h3>Product Stock <button class="btn btn-primary btn-sm" onclick="showModal('add-product-modal')">+ Add</button></h3>
                  <div id="dash-products-list"></div>
                </div>
                <div class="dash-section">
                  <h3>Quick Stats</h3>
                  <div style="font-size:14px;color:var(--mid)">
                    <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--light-border)"><span>Total Customers</span><strong>4,832</strong></div>
                    <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--light-border)"><span>Avg. Order Value</span><strong>£28.50</strong></div>
                    <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--light-border)"><span>Repeat Customers</span><strong>68%</strong></div>
                    <div style="display:flex;justify-content:space-between;padding:8px 0"><span>Loyalty Members</span><strong>2,140</strong></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ======== CONTACT PAGE ======== -->
<div class="page" id="page-contact">
  <div class="contact-hero">
    <div class="section-eyebrow" style="color:var(--leaf)">Get In Touch</div>
    <h1>We'd Love to Hear From You</h1>
    <p>Questions about our produce, delivery areas, farming methods, or wholesale enquiries — we're always happy to chat.</p>
  </div>
  <div class="section">
    <div class="section-inner">
      <div class="contact-grid">

        <!-- FORM -->
        <div class="contact-form-card">
          <h2>Send Us a Message</h2>
          <p>We aim to reply within one working day. For urgent orders, please call us directly.</p>
          <div class="form-group">
            <label>What's your enquiry about?</label>
            <select id="contact-topic" aria-label="Enquiry topic">
              <option value="">Select a topic…</option>
              <option>Product / Produce Question</option>
              <option>Order Help or Change</option>
              <option>Delivery / Collection</option>
              <option>Wholesale / Trade Enquiry</option>
              <option>Farm Visit or Events</option>
              <option>Press / Media</option>
              <option>Accessibility Feedback</option>
              <option>Something Else</option>
            </select>
          </div>
          <div class="form-row">
            <div class="form-group"><label>First Name</label><input type="text" id="contact-fname" placeholder="Jane" autocomplete="given-name"></div>
            <div class="form-group"><label>Last Name</label><input type="text" id="contact-lname" placeholder="Smith" autocomplete="family-name"></div>
          </div>
          <div class="form-group"><label>Email Address</label><input type="email" id="contact-email" placeholder="jane@example.com" autocomplete="email"></div>
          <div class="form-group"><label>Phone (optional)</label><input type="tel" id="contact-phone" placeholder="07700 900123" autocomplete="tel"></div>
          <div class="form-group">
            <label>Order Number (if applicable)</label>
            <input type="text" id="contact-order" placeholder="e.g. GF291847">
          </div>
          <div class="form-group">
            <label>Your Message</label>
            <textarea id="contact-message" rows="5" placeholder="Tell us how we can help…" style="min-height:130px"></textarea>
          </div>
          <div class="form-group">
            <input type="checkbox" id="contact-copy" style="width:auto;margin-right:8px">
            <label for="contact-copy" style="display:inline;font-size:14px;color:var(--mid)">Send me a copy of this message</label>
          </div>
          <button class="btn btn-primary" style="width:100%;justify-content:center;font-size:16px;padding:14px" onclick="submitContact()">
            Send Message 📨
          </button>
          <div id="contact-success" style="display:none" class="info-box info-box-green" role="alert" aria-live="polite" style="margin-top:16px">
            <span class="info-box-icon">✅</span>
            <span>Thank you! Your message has been sent. We'll be in touch within one working day.</span>
          </div>
        </div>

        <!-- INFO CARDS -->
        <div class="contact-info-stack">

          <div class="contact-info-card">
            <div class="contact-info-icon" aria-hidden="true">📍</div>
            <div class="contact-info-body">
              <h4>Farm Address</h4>
              <p>Greenfield Local Hub<br>Meadow Lane, Greenfield<br>GF1 1AA, United Kingdom</p>
            </div>
          </div>

          <div class="contact-info-card">
            <div class="contact-info-icon" aria-hidden="true">📞</div>
            <div class="contact-info-body">
              <h4>Phone</h4>
              <a href="tel:+441234567890">01234 567 890</a>
              <p style="margin-top:4px">Mon–Fri 8am–5pm<br>Sat 8am–1pm · Sun Closed</p>
            </div>
          </div>

          <div class="contact-info-card">
            <div class="contact-info-icon" aria-hidden="true">✉️</div>
            <div class="contact-info-body">
              <h4>Email</h4>
              <a href="mailto:hello@greenfieldlocalhub.co.uk">hello@greenfieldlocalhub.co.uk</a>
              <p style="margin-top:4px">We reply within 1 working day</p>
            </div>
          </div>

          <div class="contact-map-card">
            <div class="contact-map-placeholder" role="img" aria-label="Farm location map placeholder">
              <div style="font-size:52px">🗺️</div>
              <div style="font-weight:700;color:var(--forest);font-size:15px">Greenfield Farm</div>
              <div style="font-size:13px;color:var(--mid)">Meadow Lane, GF1 1AA</div>
              <a href="https://maps.google.com/?q=Greenfield+Farm" target="_blank" rel="noopener" class="btn btn-primary btn-sm" style="margin-top:8px">Open in Maps ↗</a>
            </div>
            <div style="padding:16px 20px;border-top:1px solid var(--light-border)">
              <div style="font-weight:600;font-size:14px;margin-bottom:8px">Farm Gate Shop Hours</div>
              <div style="font-size:13px;color:var(--mid);display:grid;grid-template-columns:auto 1fr;gap:4px 16px">
                <span>Mon–Fri</span><span>8:00am – 6:00pm</span>
                <span>Saturday</span><span>8:00am – 4:00pm</span>
                <span>Sunday</span><span>9:00am – 2:00pm</span>
              </div>
            </div>
          </div>

          <div style="background:var(--white);border-radius:var(--radius-lg);padding:24px;border:1px solid var(--light-border)">
            <h4 style="font-family:'Playfair Display',serif;font-size:17px;color:var(--forest);margin-bottom:6px">Wholesale & Trade</h4>
            <p style="font-size:14px;color:var(--mid);line-height:1.6;margin-bottom:14px">Restaurants, delis, and retailers — we supply regular weekly boxes with flexible terms. Contact our trade team:</p>
            <a href="mailto:trade@greenfieldlocalhub.co.uk" class="btn btn-outline btn-sm" style="width:100%;justify-content:center">trade@greenfieldlocalhub.co.uk</a>
          </div>
        </div>
      </div>

      <!-- FAQ -->
      <div style="max-width:720px;margin:60px auto 0">
        <div class="section-header" style="margin-bottom:32px">
          <div class="section-eyebrow">Quick Answers</div>
          <h2>Frequently Asked Questions</h2>
        </div>
        <div id="faq-list"></div>
      </div>

    </div>
  </div>
</div>

</main>

<!-- ===== FOOTER ===== -->
<footer role="contentinfo">
  <div class="footer-inner">
    <div class="footer-grid">
      <div class="footer-brand">
        <div style="display:flex;align-items:center;gap:10px;margin-bottom:16px">
          <div style="width:42px;height:42px;background:var(--forest);border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:22px">🌿</div>
          <div>
            <div style="font-family:'Playfair Display',serif;color:#fff;font-size:18px;font-weight:900">Greenfield</div>
            <div style="font-size:11px;color:rgba(255,255,255,0.5)">LOCAL HUB</div>
          </div>
        </div>
        <p>Family farming in Greenfield since 1987. Fresh, organic, and always transparent about how we grow.</p>
        <div class="footer-social" aria-label="Social media links">
          <div class="social-btn" role="link" tabindex="0" aria-label="Facebook">f</div>
          <div class="social-btn" role="link" tabindex="0" aria-label="Instagram">📸</div>
          <div class="social-btn" role="link" tabindex="0" aria-label="Twitter">🐦</div>
          <div class="social-btn" role="link" tabindex="0" aria-label="YouTube">▶</div>
        </div>
      </div>
      <div class="footer-col">
        <h4>Shop</h4>
        <ul>
          <li><a href="#" onclick="showPage('shop');setFilter('vegetables',null)">Vegetables</a></li>
          <li><a href="#" onclick="showPage('shop');setFilter('fruit',null)">Fruit</a></li>
          <li><a href="#" onclick="showPage('shop');setFilter('dairy',null)">Dairy & Eggs</a></li>
          <li><a href="#" onclick="showPage('shop');setFilter('drinks',null)">Drinks</a></li>
          <li><a href="#" onclick="showPage('shop');setFilter('preserves',null)">Preserves</a></li>
          <li><a href="#" onclick="showPage('offers')">Current Offers</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Account</h4>
        <ul>
          <li><a href="#" onclick="showModal('login-modal')">Sign In</a></li>
          <li><a href="#" onclick="showModal('register-modal')">Create Account</a></li>
          <li><a href="#" onclick="showPage('account')">My Orders</a></li>
          <li><a href="#" onclick="showPage('track')">Track Order</a></li>
          <li><a href="#" onclick="switchAccountPanel('loyalty',null);showPage('account')">Loyalty Points</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Information</h4>
        <ul>
          <li><a href="#" onclick="showPage('about')">Our Farm</a></li>
          <li><a href="#">Farming Methods</a></li>
          <li><a href="#">Delivery Info</a></li>
          <li><a href="#">Allergen Info</a></li>
          <li><a href="#">Privacy Policy</a></li>
          <li><a href="#">Accessibility</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 Greenfield Local Hub Ltd. All rights reserved.</span>
      <div class="certifications" aria-label="Certifications">
        <div class="cert-badge">🌿 Organic</div>
        <div class="cert-badge">♻️ Net Zero</div>
        <div class="cert-badge">🐄 RSPCA Assured</div>
      </div>
    </div>
  </div>
</footer>

<!-- ==================== MODALS ==================== -->

<!-- LOGIN MODAL -->
<div class="modal-overlay" id="login-modal" role="dialog" aria-modal="true" aria-labelledby="login-modal-title">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('login-modal')" aria-label="Close">✕</button>
    <h2 id="login-modal-title">Welcome Back 🌿</h2>
    <div class="form-group"><label>Email</label><input type="email" id="login-email" placeholder="you@example.com" autocomplete="email"></div>
    <div class="form-group"><label>Password</label><input type="password" id="login-password" placeholder="••••••••" autocomplete="current-password"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px">
      <label style="display:flex;align-items:center;gap:8px;font-size:14px;color:var(--mid)"><input type="checkbox" style="width:auto"> Remember me</label>
      <a href="#" class="link" style="font-size:14px">Forgot password?</a>
    </div>
    <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="loginUser()">Sign In</button>
    <hr class="divider">
    <p style="text-align:center;font-size:14px;color:var(--mid)">Don't have an account? <a href="#" class="link" onclick="closeModal('login-modal');showModal('register-modal')">Create one free</a></p>
    <p style="text-align:center;font-size:12px;color:var(--mid);margin-top:8px"><em>Demo: any email + any password</em></p>
  </div>
</div>

<!-- REGISTER MODAL -->
<div class="modal-overlay" id="register-modal" role="dialog" aria-modal="true" aria-labelledby="register-modal-title">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('register-modal')" aria-label="Close">✕</button>
    <h2 id="register-modal-title">Join Greenfield 🌱</h2>
    <p style="color:var(--mid);font-size:14px;margin-bottom:20px">Create your free account and earn 100 welcome points instantly!</p>
    <div class="form-row">
      <div class="form-group"><label>First Name</label><input type="text" id="reg-fname" placeholder="Jane" autocomplete="given-name"></div>
      <div class="form-group"><label>Last Name</label><input type="text" id="reg-lname" placeholder="Smith" autocomplete="family-name"></div>
    </div>
    <div class="form-group"><label>Email</label><input type="email" id="reg-email" placeholder="jane@example.com" autocomplete="email"></div>
    <div class="form-group"><label>Password</label><input type="password" id="reg-password" placeholder="At least 8 characters" autocomplete="new-password"></div>
    <div class="form-group">
      <input type="checkbox" id="reg-terms" style="width:auto;margin-right:8px">
      <label for="reg-terms" style="display:inline;font-size:14px;color:var(--mid)">I agree to the <a href="#" class="link">Terms</a> and <a href="#" class="link">Privacy Policy</a></label>
    </div>
    <div class="form-group">
      <input type="checkbox" id="reg-marketing" style="width:auto;margin-right:8px">
      <label for="reg-marketing" style="display:inline;font-size:14px;color:var(--mid)">Send me seasonal offers and news</label>
    </div>
    <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="registerUser()">Create Account & Earn 100pts</button>
    <hr class="divider">
    <p style="text-align:center;font-size:14px;color:var(--mid)">Already have an account? <a href="#" class="link" onclick="closeModal('register-modal');showModal('login-modal')">Sign in</a></p>
  </div>
</div>

<!-- ADD ADDRESS MODAL -->
<div class="modal-overlay" id="add-address-modal" role="dialog" aria-modal="true" aria-labelledby="addr-modal-title">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('add-address-modal')" aria-label="Close">✕</button>
    <h2 id="addr-modal-title">Add Address</h2>
    <div class="form-group"><label>Label (e.g. Home, Work)</label><input type="text" id="new-addr-label" placeholder="Home"></div>
    <div class="form-group"><label>Address Line 1</label><input type="text" id="new-addr1" placeholder="123 High Street" autocomplete="address-line1"></div>
    <div class="form-group"><label>Address Line 2</label><input type="text" id="new-addr2" placeholder="Optional" autocomplete="address-line2"></div>
    <div class="form-row">
      <div class="form-group"><label>Town</label><input type="text" id="new-town" autocomplete="address-level2"></div>
      <div class="form-group"><label>Postcode</label><input type="text" id="new-postcode" autocomplete="postal-code"></div>
    </div>
    <button class="btn btn-primary" style="width:100%;justify-content:center;margin-top:8px" onclick="addAddress()">Save Address</button>
  </div>
</div>

<!-- ADD PRODUCT MODAL (Producer) -->
<div class="modal-overlay" id="add-product-modal" role="dialog" aria-modal="true" aria-labelledby="addprod-modal-title">
  <div class="modal" style="max-width:600px">
    <button class="modal-close" onclick="closeModal('add-product-modal')" aria-label="Close">✕</button>
    <h2 id="addprod-modal-title">Add New Product</h2>
    <div class="form-row">
      <div class="form-group"><label>Product Name</label><input type="text" id="np-name" placeholder="e.g. Heritage Tomatoes"></div>
      <div class="form-group"><label>Category</label>
        <select id="np-cat">
          <option value="vegetables">Vegetables</option>
          <option value="fruit">Fruit</option>
          <option value="dairy">Dairy & Eggs</option>
          <option value="drinks">Drinks</option>
          <option value="preserves">Preserves</option>
          <option value="meat">Meat</option>
        </select>
      </div>
    </div>
    <div class="form-row">
      <div class="form-group"><label>Price (£)</label><input type="number" id="np-price" placeholder="3.50" step="0.01" min="0"></div>
      <div class="form-group"><label>Unit</label><input type="text" id="np-unit" placeholder="per kg / each / 500g"></div>
    </div>
    <div class="form-group"><label>Description</label><textarea id="np-desc" placeholder="Describe the product..."></textarea></div>
    <div class="form-row">
      <div class="form-group"><label>Farming Method</label>
        <select id="np-method">
          <option>Certified Organic</option>
          <option>Pasture Raised</option>
          <option>Free Range</option>
          <option>Conventional</option>
          <option>Regenerative</option>
          <option>Biodynamic</option>
        </select>
      </div>
      <div class="form-group"><label>Stock Level</label>
        <select id="np-stock">
          <option value="ok">In Stock</option>
          <option value="low">Low Stock</option>
          <option value="out">Out of Stock</option>
        </select>
      </div>
    </div>
    <div class="form-group">
      <input type="checkbox" id="np-organic" style="width:auto;margin-right:8px">
      <label for="np-organic" style="display:inline;font-size:14px">Mark as Certified Organic</label>
    </div>
    <button class="btn btn-primary" style="width:100%;justify-content:center;margin-top:8px" onclick="addNewProduct()">Add Product to Shop</button>
  </div>
</div>

<!-- PRODUCT DETAIL MODAL -->
<div class="modal-overlay" id="product-modal" role="dialog" aria-modal="true" aria-labelledby="prod-modal-title">
  <div class="modal" style="max-width:680px">
    <button class="modal-close" onclick="closeModal('product-modal')" aria-label="Close">✕</button>
    <div id="product-modal-content"></div>
  </div>
</div>

<script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>
// ====================== DATA ======================
const PRODUCTS = [
  { id:1, name:'Mixed Veg Box', emoji:'🥕', cat:'vegetables', price:12.50, unit:'per box', organic:true, seasonal:true, method:'Certified Organic', methodDetail:'No synthetic inputs. Third-party inspected annually by the Soil Association.', desc:'A hand-packed selection of whatever is freshest this week — typically 8–10 varieties including carrots, kale, leeks, potatoes, and seasonal greens.', costFarming:6.20, costPackaging:1.10, costDelivery:0.80, margin:4.40, rating:4.9, reviews:284, stock:'ok', nutritionPer100:'45 kcal, 2g protein, 8g carbs, 1g fat', allergens:'None', tags:['Seasonal','Popular','Bestseller'], bgColor:'#e8f5e9' },
  { id:2, name:'Raw Wildflower Honey', emoji:'🍯', cat:'preserves', price:6.80, unit:'per 340g jar', organic:true, seasonal:false, method:'Single-Origin Beekeeping', methodDetail:'Cold-extracted from our on-farm hives. Never heated above 40°C to preserve enzymes and nutrients.', desc:'Amber, floral honey from our wildflower meadows. Each jar is traceable to a specific hive. Lab-tested for purity.', costFarming:2.20, costPackaging:0.90, costDelivery:0.40, margin:3.30, rating:5.0, reviews:142, stock:'ok', nutritionPer100:'304 kcal, 0.3g protein, 82g carbs', allergens:'Honey', tags:['Award-Winning','Vegan'], bgColor:'#fff8e1' },
  { id:3, name:'Free-Range Eggs (12)', emoji:'🥚', cat:'dairy', price:3.80, unit:'per dozen', organic:false, seasonal:false, method:'Free Range Pasture', methodDetail:'Hens have daily access to 10 acres of grassland. Diet supplemented with our own-grown grain.', desc:'Large brown eggs from our Greenfield hens. Collected daily, never refrigerated before packing, naturally rich yolks.', costFarming:1.60, costPackaging:0.40, costDelivery:0.30, margin:1.50, rating:4.8, reviews:391, stock:'ok', nutritionPer100:'147 kcal, 12g protein, 1g carbs, 10g fat', allergens:'Eggs', tags:['Everyday Essential'], bgColor:'#fff3e0' },
  { id:4, name:'Elderflower Cordial', emoji:'🌸', cat:'drinks', price:4.50, unit:'per 500ml', organic:true, seasonal:true, method:'Hand-Foraged & Certified Organic', methodDetail:'Flowers hand-picked from hedgerows on the farm in early June, made to a 1920s family recipe.', desc:'Light, floral cordial made from elderflower heads picked at peak bloom. Sugar, lemon, and a little tartaric acid — nothing else.', costFarming:1.20, costPackaging:0.80, costDelivery:0.40, margin:2.10, rating:4.7, reviews:98, stock:'low', nutritionPer100:'220 kcal, 0g protein, 56g carbs', allergens:'None', tags:['Seasonal','Limited'], bgColor:'#f3e5f5', offer:'20% OFF', offerCode:'CORDIAL15' },
  { id:5, name:'Unpasteurised Whole Milk', emoji:'🥛', cat:'dairy', price:1.60, unit:'per litre', organic:true, seasonal:false, method:'Grass-Fed Organic Dairy', methodDetail:'From our 60-head Holstein herd, entirely grass-fed spring to autumn. Milk is unhomogenised and gently pasteurised.', desc:'Creamy, full-fat milk from our grass-fed herd. The cream rises to the top — give it a shake! Delivered in returnable glass bottles.', costFarming:0.72, costPackaging:0.18, costDelivery:0.22, margin:0.48, rating:4.9, reviews:512, stock:'ok', nutritionPer100:'66 kcal, 3.2g protein, 4.8g carbs, 3.8g fat', allergens:'Milk', tags:['Returnable Bottle','Subscribe & Save'], bgColor:'#e3f2fd' },
  { id:6, name:'Heritage Apple Box', emoji:'🍎', cat:'fruit', price:8.50, unit:'per 2kg box', organic:true, seasonal:true, method:'Heritage Orchard — No Spray', methodDetail:'25 heritage varieties grown in our 1902 orchard. No pesticides, herbicides, or fertilisers applied since 2014.', desc:'A mix of heritage apples — Cox, Russet, Bramley, and others — picked to order. Some are "ugly" but all are delicious.', costFarming:3.40, costPackaging:0.80, costDelivery:0.60, margin:3.70, rating:4.8, reviews:167, stock:'ok', nutritionPer100:'52 kcal, 0.3g protein, 14g carbs, 0.2g fat', allergens:'None', tags:['Seasonal','Ugly Veg Friendly'], bgColor:'#ffebee' },
  { id:7, name:'Strawberry Jam', emoji:'🍓', cat:'preserves', price:3.20, unit:'per 340g jar', organic:true, seasonal:false, method:'Home-Made Artisan', methodDetail:'Made in small 12-jar batches in our farmhouse kitchen. 55% fruit content — that\'s more than most supermarket jams.', desc:'Chunky, low-sugar strawberry jam made with our own-grown fruit. Set with pectin from our apple trees. Great Taste Award 2025.', costFarming:1.00, costPackaging:0.60, costDelivery:0.25, margin:1.35, rating:4.9, reviews:203, stock:'ok', nutritionPer100:'195 kcal, 0.5g protein, 48g carbs', allergens:'None', tags:['Award-Winning','3 for £10'], bgColor:'#fce4ec', offer:'3 for £10', offerCode:'3JAM10' },
  { id:8, name:'Pasture-Raised Chicken', emoji:'🐔', cat:'meat', price:14.00, unit:'per 1.6kg whole', organic:false, seasonal:false, method:'Pasture-Raised Slow-Grow', methodDetail:'Raised outdoors on 4m² each. Slow-growing breeds, never given growth hormones or prophylactic antibiotics.', desc:'Whole chicken, oven-ready. Breeds chosen for flavour over speed — Hubbard and Ross 308 crosses. Dry-plucked and aged 3 days.', costFarming:7.50, costPackaging:0.80, costDelivery:0.90, margin:4.80, rating:4.8, reviews:89, stock:'low', nutritionPer100:'165 kcal, 25g protein, 0g carbs, 7g fat', allergens:'None', tags:['Pre-Order Advised'], bgColor:'#fff8e1' },
  { id:9, name:'Apple & Ginger Juice', emoji:'🍹', cat:'drinks', price:3.50, unit:'per 750ml', organic:true, seasonal:true, method:'Cold-Pressed Organic', methodDetail:'Pressed within 4 hours of harvest. No added sugar, water, or preservatives. High-pressure pasteurised (HPP) for safety.', desc:'Cold-pressed from our Cox and Bramley apples with a kick of fresh ginger. Cloudy, vibrant, and full of goodness.', costFarming:1.40, costPackaging:0.60, costDelivery:0.40, margin:1.10, rating:4.6, reviews:74, stock:'ok', nutritionPer100:'48 kcal, 0.2g protein, 12g carbs', allergens:'None', tags:['Cold-Pressed','Seasonal'], bgColor:'#f9fbe7' },
  { id:10, name:'Sourdough Rye Bread', emoji:'🍞', cat:'preserves', price:4.20, unit:'per 800g loaf', organic:true, seasonal:false, method:'Heritage Grain Milling', methodDetail:'Milled from our own rye crop, long-fermented (18hrs) sourdough. No commercial yeast, no additives.', desc:'Dense, nutty sourdough rye with a crisp crust. Made every Tuesday and Friday. Best ordered by Sunday for Tuesday delivery.', costFarming:0.80, costPackaging:0.45, costDelivery:0.55, margin:2.40, rating:4.7, reviews:136, stock:'ok', nutritionPer100:'259 kcal, 9g protein, 48g carbs, 2g fat', allergens:'Gluten, Rye', tags:['Pre-Order'], bgColor:'#efebe9' },
  { id:11, name:'Raw-Milk Cheddar', emoji:'🧀', cat:'dairy', price:9.50, unit:'per 250g', organic:true, seasonal:false, method:'Farmhouse Cheese-Making', methodDetail:'Made on-site from raw milk from our herd. Aged minimum 60 days. PDO applied for.', desc:'A sharp, complex cheddar with a naturally rinded crust. Made entirely on the farm from milk to shelf. Aged in our underground dairy store.', costFarming:4.20, costPackaging:0.70, costDelivery:0.50, margin:4.10, rating:5.0, reviews:58, stock:'low', nutritionPer100:'402 kcal, 25g protein, 0.1g carbs, 34g fat', allergens:'Milk', tags:['Artisan','Limited Batch'], bgColor:'#fff9c4' },
  { id:12, name:'Rhubarb & Vanilla Cordial', emoji:'🌺', cat:'drinks', price:4.20, unit:'per 500ml', organic:false, seasonal:true, method:'Kitchen-Garden Rhubarb', methodDetail:'Forced rhubarb grown in our traditional forcing shed. Picked by candlelight to preserve the pale pink colour.', desc:'Vibrant pink cordial with a tart rhubarb punch and hint of vanilla. Best with sparkling water or prosecco.', costFarming:1.50, costPackaging:0.75, costDelivery:0.40, margin:1.55, rating:4.8, reviews:112, stock:'ok', nutritionPer100:'230 kcal, 0g protein, 58g carbs', allergens:'None', tags:['Seasonal','Spring Special'], bgColor:'#fce4ec', offer:'15% OFF', offerCode:'CORDIAL15' }
];

const VOUCHER_CODES = {
  'SPRING20': { type:'percent', value:20, desc:'20% off — Spring Veg Box' },
  'WELCOME5': { type:'fixed', value:5, minOrder:30, desc:'£5 off your first order' },
  '3JAM10': { type:'bundle', value:0, desc:'3 jams for £10' },
  'CORDIAL15': { type:'percent', value:15, desc:'15% off drinks' },
  'DAIRY-SUB': { type:'fixed', value:2, desc:'Subscriber dairy discount' }
};

const TIME_SLOTS = ['8:00–10:00', '10:00–12:00', '12:00–14:00', '14:00–16:00', '16:00–18:00'];

// ====================== STATE ======================
let state = {
  user: null,
  cart: [],
  orders: [],
  orderType: 'collect',
  selectedSlot: null,
  selectedDate: null,
  appliedVoucher: null,
  currentFilter: 'all',
  addresses: [{ id:1, label:'Home', addr1:'14 Orchard Lane', town:'Greenfield', postcode:'GF2 3PQ', isDefault:true }],
  products: [...PRODUCTS],
  fontSizeClass: 'font-md',
  highContrast: false
};

// ====================== ACCESSIBILITY ======================
function applyFontSize(px) {
  px = Math.min(24, Math.max(12, parseInt(px)));
  document.documentElement.style.fontSize = px + 'px';
  document.getElementById('fs-label').textContent = px + 'px';
  document.getElementById('fs-slider').value = px;
  announceToSR('Text size changed to ' + px + ' pixels');
}
function resetFontSize() {
  applyFontSize(16);
  showToast('Text size reset to default (16px)');
}
function toggleContrast() {
  state.highContrast = !state.highContrast;
  document.body.classList.toggle('high-contrast', state.highContrast);
  document.getElementById('contrast-btn').classList.toggle('active', state.highContrast);
  announceToSR(state.highContrast ? 'High contrast mode on' : 'High contrast mode off');
  showToast(state.highContrast ? 'High contrast enabled ⊙' : 'High contrast disabled');
}

// ====================== SCREEN READER ENGINE ======================
const SR = {
  utterance: null,
  words: [],
  wordIndex: 0,
  speed: 1,
  voice: null,
  voices: [],
  paused: false,
  active: false,

  init() {
    if(!window.speechSynthesis) return;
    const loadVoices = () => {
      this.voices = window.speechSynthesis.getVoices().filter(v => v.lang.startsWith('en'));
      const sel = document.getElementById('sr-voice-sel');
      if(!sel) return;
      sel.innerHTML = this.voices.map((v,i)=>`<option value="${i}">${v.name.substring(0,22)}</option>`).join('');
      // prefer a UK voice
      const uk = this.voices.findIndex(v=>v.lang==='en-GB');
      if(uk>=0) { sel.value = uk; this.voice = this.voices[uk]; }
      else if(this.voices[0]) this.voice = this.voices[0];
    };
    loadVoices();
    window.speechSynthesis.onvoiceschanged = loadVoices;
  },

  speak(text, showInPanel=true) {
    if(!window.speechSynthesis) { showToast('Speech synthesis not supported in this browser','error'); return; }
    window.speechSynthesis.cancel();
    this.active = true;
    this.paused = false;
    document.getElementById('sr-fab').classList.add('reading');

    if(showInPanel) {
      this.words = text.replace(/\s+/g,' ').trim().split(' ');
      this.wordIndex = 0;
      this.renderWords();
    }

    const utter = new SpeechSynthesisUtterance(text);
    utter.rate = this.speed;
    utter.pitch = 1;
    if(this.voice) utter.voice = this.voice;

    utter.onboundary = (e) => {
      if(e.name === 'word' && showInPanel) {
        // count words spoken by character position
        const spoken = text.substring(0, e.charIndex);
        this.wordIndex = spoken.split(' ').length - 1;
        this.renderWords();
        // scroll active word into view
        const el = document.querySelector('.sr-current');
        if(el) el.scrollIntoView({block:'nearest',behavior:'smooth'});
      }
    };
    utter.onend = () => {
      this.active = false;
      document.getElementById('sr-fab').classList.remove('reading');
      if(showInPanel) {
        this.wordIndex = this.words.length;
        this.renderWords();
      }
    };
    utter.onerror = () => {
      this.active = false;
      document.getElementById('sr-fab').classList.remove('reading');
    };

    this.utterance = utter;
    window.speechSynthesis.speak(utter);
  },

  renderWords() {
    const out = document.getElementById('sr-output');
    if(!out) return;
    out.innerHTML = this.words.map((w,i)=>
      `<span class="sr-word ${i===this.wordIndex?'sr-current':''}">${w} </span>`
    ).join('');
  },

  pause() {
    if(!window.speechSynthesis) return;
    if(this.paused) {
      window.speechSynthesis.resume();
      this.paused = false;
      document.getElementById('sr-btn-pause').textContent = '⏸ Pause';
    } else {
      window.speechSynthesis.pause();
      this.paused = true;
      document.getElementById('sr-btn-pause').textContent = '▶ Resume';
    }
  },

  stop() {
    if(!window.speechSynthesis) return;
    window.speechSynthesis.cancel();
    this.active = false;
    this.paused = false;
    document.getElementById('sr-fab').classList.remove('reading');
    document.getElementById('sr-btn-pause').textContent = '⏸ Pause';
    document.getElementById('sr-output').innerHTML = '<em style="color:rgba(255,255,255,0.4)">Reading stopped.</em>';
  },

  getPageText() {
    const activePage = document.querySelector('.page.active');
    if(!activePage) return document.title;
    // collect text nodes, skip decorative and hidden
    const walker = document.createTreeWalker(activePage, NodeFilter.SHOW_TEXT, {
      acceptNode(node) {
        const p = node.parentElement;
        if(!p) return NodeFilter.FILTER_REJECT;
        const tag = p.tagName.toLowerCase();
        if(['script','style','noscript'].includes(tag)) return NodeFilter.FILTER_REJECT;
        if(p.getAttribute('aria-hidden')==='true') return NodeFilter.FILTER_REJECT;
        if(!node.textContent.trim()) return NodeFilter.FILTER_REJECT;
        return NodeFilter.FILTER_ACCEPT;
      }
    });
    const parts = [];
    let node;
    while((node = walker.nextNode())) {
      const t = node.textContent.trim();
      if(t) parts.push(t);
    }
    return parts.join(' ');
  }
};

function toggleScreenReader() {
  const panel = document.getElementById('sr-panel');
  const open = panel.classList.toggle('open');
  document.getElementById('sr-toggle-btn').classList.toggle('active', open);
  if(open) SR.init();
}
function srReadPage() {
  const text = SR.getPageText();
  if(!text) { showToast('Nothing to read on this page','info'); return; }
  SR.speak(text);
}
function srReadSection() {
  // read the first visible section / heading + its paragraph
  const activePage = document.querySelector('.page.active');
  const el = activePage?.querySelector('h1,h2,h3,.section-header,.contact-hero');
  const section = el?.closest('section') || el?.parentElement;
  const text = section ? section.innerText : (activePage?.innerText||'');
  SR.speak(text.replace(/\s+/g,' ').trim().substring(0,1500));
}
function srPause() { SR.pause(); }
function srStop() { SR.stop(); }
function srRewind() { SR.wordIndex = 0; SR.speak(SR.words.join(' ')); }
function updateSRSpeed(val) {
  SR.speed = parseFloat(val);
  document.getElementById('sr-speed-label').textContent = parseFloat(val).toFixed(1)+'×';
}
function updateSRVoice() {
  const idx = parseInt(document.getElementById('sr-voice-sel').value);
  SR.voice = SR.voices[idx] || SR.voices[0];
}
function announceToSR(msg) {
  // announce to screen reader output if panel open
  const out = document.getElementById('sr-output');
  if(document.getElementById('sr-panel').classList.contains('open') && out) {
    out.innerHTML = `<em style="color:var(--leaf)">${msg}</em>`;
  }
}

// Hover-to-read: spacebar on focused element reads it
document.addEventListener('keydown', e => {
  if(e.code === 'Space' && e.target !== document.body && !['INPUT','TEXTAREA','SELECT'].includes(e.target.tagName)) {
    const panel = document.getElementById('sr-panel');
    if(panel.classList.contains('open')) {
      const text = e.target.getAttribute('aria-label') || e.target.textContent;
      if(text && text.trim()) { e.preventDefault(); SR.speak(text.trim().substring(0,500)); }
    }
  }
});

// ====================== PAGE ROUTING ======================
function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  const page = document.getElementById('page-'+id);
  if(page) { page.classList.add('active'); window.scrollTo({top:0,behavior:'smooth'}); }
  document.querySelectorAll('.nav-links a').forEach(a => a.classList.remove('active'));
  const navMap = { home:'nav-home' };
  if(navMap[id]) document.getElementById(navMap[id])?.classList.add('active');
  if(id==='shop') renderProducts();
  if(id==='checkout') renderCheckout();
  if(id==='account' && !state.user) { showModal('login-modal'); return; }
  if(id==='account') renderAccount();
  if(id==='track') renderTracking();
  if(id==='home') renderSeasonalGrid();
  closeMobileMenu();
}

// ====================== MOBILE NAV ======================
function toggleMobileMenu() {
  const links = document.getElementById('nav-links');
  const hamburger = document.getElementById('hamburger');
  links.classList.toggle('mobile-open');
  hamburger.setAttribute('aria-expanded', links.classList.contains('mobile-open'));
}
function closeMobileMenu() {
  document.getElementById('nav-links').classList.remove('mobile-open');
}

// ====================== MODALS ======================
function showModal(id) {
  const m = document.getElementById(id);
  if(m) { m.classList.add('active'); m.querySelector('input')?.focus(); }
}
function closeModal(id) {
  document.getElementById(id)?.classList.remove('active');
}
document.querySelectorAll('.modal-overlay').forEach(o => {
  o.addEventListener('click', e => { if(e.target === o) o.classList.remove('active'); });
});
document.addEventListener('keydown', e => { if(e.key==='Escape') document.querySelectorAll('.modal-overlay.active').forEach(m=>m.classList.remove('active')); });

// ====================== AUTH ======================
function loginUser() {
  const email = document.getElementById('login-email').value.trim();
  const pass = document.getElementById('login-password').value;
  if(!email || !pass) { showToast('Please enter email and password','error'); return; }
  state.user = { name:'Jane Smith', fname:'Jane', lname:'Smith', email, points:420, tier:'Grove', avatar:'J', orders: generateMockOrders() };
  closeModal('login-modal');
  updateNavUser();
  showToast('Welcome back, '+state.user.fname+'! 🌿','success');
}
function registerUser() {
  const fname = document.getElementById('reg-fname').value.trim();
  const lname = document.getElementById('reg-lname').value.trim();
  const email = document.getElementById('reg-email').value.trim();
  const pass = document.getElementById('reg-password').value;
  const terms = document.getElementById('reg-terms').checked;
  if(!fname||!lname||!email||!pass) { showToast('Please fill in all fields','error'); return; }
  if(!terms) { showToast('Please accept the Terms & Conditions','error'); return; }
  state.user = { name:fname+' '+lname, fname, lname, email, points:100, tier:'Seedling', avatar:fname[0].toUpperCase(), orders:[] };
  closeModal('register-modal');
  updateNavUser();
  showToast('Welcome to Greenfield, '+fname+'! 🌱 You\'ve earned 100 welcome points!','success');
}
function logoutUser() {
  state.user = null;
  updateNavUser();
  showPage('home');
  showToast('You\'ve been signed out. See you soon! 👋');
}
function updateNavUser() {
  const area = document.getElementById('nav-user-area');
  if(state.user) {
    area.innerHTML = `<button class="nav-user-btn" onclick="showPage('account')" aria-label="My account">
      <div class="nav-user-avatar">${state.user.avatar}</div>${state.user.fname}
    </button>`;
  } else {
    area.innerHTML = `<button class="btn btn-primary btn-sm" onclick="showModal('login-modal')">Sign In</button>`;
  }
}

// ====================== CART ======================
function addToCart(id, qty=1) {
  const product = state.products.find(p=>p.id===id);
  if(!product) return;
  if(product.stock==='out') { showToast('Sorry, this item is out of stock','error'); return; }
  const existing = state.cart.find(i=>i.id===id);
  if(existing) existing.qty += qty;
  else state.cart.push({ ...product, qty });
  updateCartCount();
  showToast(product.name+' added to basket 🛒');
}
function removeFromCart(id) {
  state.cart = state.cart.filter(i=>i.id!==id);
  updateCartCount();
  renderCartItems();
}
function updateCartQty(id, delta) {
  const item = state.cart.find(i=>i.id===id);
  if(!item) return;
  item.qty += delta;
  if(item.qty <= 0) removeFromCart(id);
  else { updateCartCount(); renderCartItems(); }
}
function updateCartCount() {
  const count = state.cart.reduce((s,i)=>s+i.qty, 0);
  document.getElementById('cart-count').textContent = count;
  renderCartItems();
}
function getCartTotal() { return state.cart.reduce((s,i)=>s+i.price*i.qty, 0); }
function openCart() { document.getElementById('cart-sidebar').classList.add('open'); document.getElementById('cart-overlay').classList.add('active'); renderCartItems(); }
function closeCart() { document.getElementById('cart-sidebar').classList.remove('open'); document.getElementById('cart-overlay').classList.remove('active'); }
function renderCartItems() {
  const list = document.getElementById('cart-items-list');
  const footer = document.getElementById('cart-footer');
  if(state.cart.length===0) {
    list.innerHTML = `<div class="empty-state"><div class="empty-state-icon">🧺</div><h3>Your basket is empty</h3><p>Add some lovely farm produce!</p></div>`;
    footer.style.display='none'; return;
  }
  footer.style.display='block';
  const total = getCartTotal();
  list.innerHTML = state.cart.map(item=>`
    <div class="cart-item">
      <div class="cart-item-emoji" aria-hidden="true">${item.emoji}</div>
      <div class="cart-item-info">
        <div class="cart-item-name">${item.name}</div>
        <div class="cart-item-price">£${(item.price*item.qty).toFixed(2)}</div>
      </div>
      <div class="cart-item-controls">
        <button class="qty-btn" onclick="updateCartQty(${item.id},-1)" aria-label="Decrease quantity">−</button>
        <span class="qty-display" aria-label="Quantity">${item.qty}</span>
        <button class="qty-btn" onclick="updateCartQty(${item.id},1)" aria-label="Increase quantity">+</button>
        <button class="qty-btn" onclick="removeFromCart(${item.id})" aria-label="Remove ${item.name}" style="font-size:12px;color:#e74c3c">✕</button>
      </div>
    </div>`).join('');
  document.getElementById('cart-total').textContent = '£'+total.toFixed(2);
  const loyalty = state.user ? `You'll earn ${Math.floor(total)} Green Points on this order! 🏆` : '🌱 Sign in to earn loyalty points';
  document.getElementById('cart-loyalty-note').textContent = loyalty;
}

// ====================== PRODUCTS ======================
function renderProducts(prods) {
  const grid = document.getElementById('products-grid');
  if(!grid) return;
  let list = prods || state.products;
  const search = document.getElementById('product-search')?.value?.toLowerCase()||'';
  if(search) list = list.filter(p=>p.name.toLowerCase().includes(search)||p.desc.toLowerCase().includes(search));
  if(state.currentFilter !== 'all') {
    if(state.currentFilter==='organic') list = list.filter(p=>p.organic);
    else list = list.filter(p=>p.cat===state.currentFilter);
  }
  if(list.length===0) { grid.innerHTML = `<div class="empty-state" style="grid-column:1/-1"><div class="empty-state-icon">🔍</div><h3>No products found</h3><p>Try a different filter or search term</p></div>`; return; }
  grid.innerHTML = list.map(p=>productCard(p)).join('');
}
function filterProducts() { renderProducts(); }
function setFilter(cat, btn) {
  state.currentFilter = cat;
  document.querySelectorAll('.filter-btn').forEach(b=>{ b.classList.remove('active'); b.setAttribute('aria-pressed','false'); });
  if(btn) { btn.classList.add('active'); btn.setAttribute('aria-pressed','true'); }
  renderProducts();
}
function productCard(p) {
  const discountBadge = p.offer ? `<div class="product-badge-offer">${p.offer}</div>` : '';
  const organicBadge = p.organic ? `<div class="product-badge-organic">🌿 Organic</div>` : '';
  const stockTag = p.stock==='low'?`<span class="tag tag-gold">Low Stock</span>`:p.stock==='out'?`<span class="tag tag-red">Out of Stock</span>`:'';
  return `<article class="product-card" tabindex="0" onkeypress="if(event.key==='Enter')showProductModal(${p.id})" aria-label="${p.name} — £${p.price.toFixed(2)} ${p.unit}">
    <div class="product-img" style="background:${p.bgColor}" role="img" aria-label="${p.emoji} ${p.name}">
      <span style="font-size:80px">${p.emoji}</span>
      ${organicBadge}${discountBadge}
    </div>
    <div class="product-body">
      <div class="product-rating" aria-label="Rating ${p.rating} out of 5">
        ${'★'.repeat(Math.round(p.rating))}${'☆'.repeat(5-Math.round(p.rating))} <span style="color:var(--mid)">(${p.reviews})</span>
      </div>
      <h3 class="product-name">${p.name}</h3>
      <p class="product-farm">Greenfield Farm · ${p.method}</p>
      <p class="product-desc">${p.desc.substring(0,90)}...</p>
      <div class="product-method chip-row">
        <span class="tag tag-green">${p.method}</span>
        ${stockTag}
        ${p.tags.slice(0,1).map(t=>`<span class="tag tag-brown">${t}</span>`).join('')}
      </div>
      <div class="product-price-row">
        <div>
          <div class="product-price">£${p.price.toFixed(2)}</div>
          <div class="product-price-unit">${p.unit}</div>
        </div>
      </div>
      <div class="product-actions">
        <button class="btn btn-primary btn-sm" onclick="addToCart(${p.id})" ${p.stock==='out'?'disabled':''} style="flex:1;justify-content:center">
          ${p.stock==='out'?'Out of Stock':'Add to Basket'}
        </button>
        <button class="btn btn-outline btn-sm" onclick="showProductModal(${p.id})" aria-label="View details for ${p.name}">ℹ</button>
      </div>
    </div>
  </article>`;
}
function renderSeasonalGrid() {
  const grid = document.getElementById('seasonal-grid');
  if(!grid) return;
  const seasonal = state.products.filter(p=>p.seasonal).slice(0,4);
  grid.innerHTML = seasonal.map(p=>productCard(p)).join('');
}
function showProductModal(id) {
  const p = state.products.find(pr=>pr.id===id);
  if(!p) return;
  const html = `
    <div class="product-detail-grid">
      <div class="product-detail-img" style="background:${p.bgColor}" role="img" aria-label="${p.name}">${p.emoji}</div>
      <div>
        ${p.organic?'<span class="tag tag-green">🌿 Certified Organic</span>':''}
        <h2 id="prod-modal-title" style="font-size:26px;color:var(--forest);margin:12px 0 4px">${p.name}</h2>
        <p style="color:var(--mid);font-size:13px;margin-bottom:12px">Greenfield Farm · ${p.method}</p>
        <div class="rating-stars" aria-label="Rating ${p.rating}">${'★'.repeat(Math.round(p.rating))}${'☆'.repeat(5-Math.round(p.rating))}</div>
        <p style="color:var(--mid);font-size:13px">${p.reviews} verified reviews</p>
        <hr class="divider">
        <p style="line-height:1.7;color:var(--mid);margin-bottom:16px">${p.desc}</p>
        <div class="method-info">
          <h4>🌱 How It's Grown</h4>
          <p>${p.methodDetail}</p>
        </div>
        <div class="pricing-breakdown">
          <h3>Price Transparency</h3>
          <div class="price-row"><span>🌾 Farming costs</span><span>£${p.costFarming.toFixed(2)}</span></div>
          <div class="price-row"><span>📦 Packaging</span><span>£${p.costPackaging.toFixed(2)}</span></div>
          <div class="price-row"><span>🚚 Distribution</span><span>£${p.costDelivery.toFixed(2)}</span></div>
          <div class="price-row"><span>💚 Farmer margin</span><span>£${p.margin.toFixed(2)}</span></div>
          <div class="price-row"><span><strong>Total price</strong></span><span><strong>£${p.price.toFixed(2)} ${p.unit}</strong></span></div>
        </div>
        <div style="margin-top:16px">
          <p style="font-size:13px;color:var(--mid);margin-bottom:4px"><strong>Allergens:</strong> ${p.allergens}</p>
          <p style="font-size:13px;color:var(--mid)"><strong>Nutrition per 100g:</strong> ${p.nutritionPer100}</p>
        </div>
        <div style="margin-top:20px;display:flex;gap:10px">
          <button class="btn btn-primary" onclick="addToCart(${p.id});closeModal('product-modal')" ${p.stock==='out'?'disabled':''} style="flex:1;justify-content:center">${p.stock==='out'?'Out of Stock':'Add to Basket'}</button>
        </div>
      </div>
    </div>`;
  document.getElementById('product-modal-content').innerHTML = html;
  showModal('product-modal');
}

// ====================== CHECKOUT ======================
function renderCheckout() {
  renderCheckoutItems();
  populateDates();
  if(state.user) {
    document.getElementById('fname').value = state.user.fname||'';
    document.getElementById('lname').value = state.user.lname||'';
    document.getElementById('co-email').value = state.user.email||'';
  }
}
function renderCheckoutItems() {
  const container = document.getElementById('checkout-items');
  if(!container) return;
  const subtotal = getCartTotal();
  const deliveryCost = state.orderType==='deliver' && subtotal<35 ? 3.50 : 0;
  let discount = 0;
  if(state.appliedVoucher) {
    const v = VOUCHER_CODES[state.appliedVoucher];
    if(v.type==='percent') discount = subtotal * v.value/100;
    else if(v.type==='fixed' && subtotal>=( v.minOrder||0)) discount = v.value;
  }
  const loyaltyDiscount = 0;
  const total = subtotal + deliveryCost - discount - loyaltyDiscount;
  container.innerHTML = state.cart.map(i=>`<div class="summary-line"><span>${i.emoji} ${i.name} ×${i.qty}</span><span>£${(i.price*i.qty).toFixed(2)}</span></div>`).join('');
  document.getElementById('s-subtotal').textContent='£'+subtotal.toFixed(2);
  document.getElementById('s-delivery').textContent = deliveryCost===0?'Free':'£'+deliveryCost.toFixed(2);
  if(discount>0) { document.getElementById('s-discount-row').style.display='flex'; document.getElementById('s-discount').textContent='-£'+discount.toFixed(2); }
  else document.getElementById('s-discount-row').style.display='none';
  document.getElementById('s-total').textContent='£'+total.toFixed(2);
  const pts = state.user ? `You'll earn ${Math.floor(total)} Green Points on this order!` : 'Sign in to earn loyalty points';
  document.getElementById('checkout-loyalty-note').textContent='🏆 '+pts;
}
function setOrderType(type, btn) {
  state.orderType = type;
  document.querySelectorAll('.order-type-btn').forEach(b=>{ b.classList.remove('active'); b.setAttribute('aria-pressed','false'); });
  btn.classList.add('active'); btn.setAttribute('aria-pressed','true');
  document.getElementById('delivery-address-section').style.display = type==='deliver'?'block':'none';
  document.getElementById('collect-info').style.display = type==='collect'?'flex':'none';
  renderCheckoutItems();
}
function populateDates() {
  const sel = document.getElementById('slot-date');
  if(!sel) return;
  sel.innerHTML = '<option value="">Select a date...</option>';
  const today = new Date();
  for(let i=1; i<=7; i++) {
    const d = new Date(today);
    d.setDate(d.getDate()+i);
    const label = d.toLocaleDateString('en-GB',{weekday:'long',day:'numeric',month:'short'});
    const val = d.toISOString().split('T')[0];
    sel.innerHTML += `<option value="${val}">${label}</option>`;
  }
}
function updateTimeSlots() {
  const date = document.getElementById('slot-date').value;
  state.selectedDate = date;
  const container = document.getElementById('time-slots');
  if(!container||!date) { container.innerHTML=''; return; }
  const unavail = [1,3]; // mock unavailable
  container.innerHTML = TIME_SLOTS.map((slot,i)=>{
    const taken = unavail.includes(i);
    return `<button class="time-slot ${taken?'unavailable':''}" ${taken?'disabled':''} onclick="selectSlot('${slot}',this)" aria-label="${slot} ${taken?'unavailable':''}">${slot}</button>`;
  }).join('');
}
function selectSlot(slot, btn) {
  state.selectedSlot = slot;
  document.querySelectorAll('.time-slot').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
}
function applyVoucher() {
  const code = document.getElementById('voucher-input').value.trim().toUpperCase();
  const msg = document.getElementById('voucher-msg');
  if(!VOUCHER_CODES[code]) { msg.style.color='#e74c3c'; msg.textContent='❌ Invalid voucher code'; return; }
  state.appliedVoucher = code;
  const v = VOUCHER_CODES[code];
  msg.style.color=var_('--forest'); msg.textContent='✅ '+v.desc+' applied!';
  renderCheckoutItems();
}
function var_(v) { return getComputedStyle(document.documentElement).getPropertyValue(v).trim(); }
function formatCard(input) {
  let v = input.value.replace(/\s+/g,'').replace(/\D/g,'');
  let formatted = v.match(/.{1,4}/g)?.join(' ')||v;
  input.value = formatted;
}
function placeOrder() {
  if(state.cart.length===0) { showToast('Your basket is empty!','error'); return; }
  if(!state.selectedSlot) { showToast('Please select a time slot','error'); return; }
  const fname = document.getElementById('fname').value.trim();
  if(!fname) { showToast('Please enter your name','error'); return; }
  const co_email = document.getElementById('co-email').value.trim();
  if(!co_email) { showToast('Please enter your email','error'); return; }
  const cardNum = document.getElementById('card-num').value.trim();
  if(!cardNum) { showToast('Please enter card details','error'); return; }
  const orderId = 'GF'+Date.now().toString().slice(-6);
  const subtotal = getCartTotal();
  const deliveryCost = state.orderType==='deliver' && subtotal<35 ? 3.50 : 0;
  let discount = 0;
  if(state.appliedVoucher) { const v=VOUCHER_CODES[state.appliedVoucher]; if(v.type==='percent')discount=subtotal*v.value/100; else if(v.type==='fixed'&&subtotal>=(v.minOrder||0))discount=v.value; }
  const total = subtotal + deliveryCost - discount;
  const ptsEarned = Math.floor(total);
  const order = { id:orderId, items:[...state.cart], total, subtotal, deliveryCost, discount, date:new Date().toISOString(), type:state.orderType, slot:state.selectedSlot, date_sel:state.selectedDate, status:'confirmed', statusStep:0, fname, email:co_email };
  state.orders.unshift(order);
  if(state.user) { state.user.orders = state.user.orders||[]; state.user.orders.unshift(order); state.user.points += ptsEarned; if(state.user.points>=1500) state.user.tier='Gold Harvest'; else if(state.user.points>=500) state.user.tier='Grove'; }
  const prevCart = [...state.cart];
  state.cart = [];
  state.appliedVoucher = null;
  updateCartCount();
  document.getElementById('confirm-message').textContent = `Your order #${orderId} has been placed! You'll receive a confirmation at ${co_email}. ${state.user?'You\'ve earned '+ptsEarned+' Green Points!':''}`;
  document.getElementById('confirm-details').innerHTML = `
    <div class="summary-line"><span>Order #</span><strong>${orderId}</strong></div>
    <div class="summary-line"><span>Fulfilment</span><strong>${state.orderType==='collect'?'Click & Collect':'Home Delivery'}</strong></div>
    <div class="summary-line"><span>Time Slot</span><strong>${state.selectedDate} ${state.selectedSlot}</strong></div>
    <div class="summary-line total"><span>Total Paid</span><strong>£${total.toFixed(2)}</strong></div>`;
  showPage('confirmation');
  showToast('Order placed successfully! 🎉 Order #'+orderId,'success');
  document.getElementById('track-input').value = orderId;
}

// ====================== ORDER TRACKING ======================
function renderTracking() {
  const list = document.getElementById('recent-orders-list');
  const allOrders = [...state.orders, ...(state.user?.orders||[])];
  const uniqueOrders = [...new Map(allOrders.map(o=>[o.id,o])).values()];
  if(uniqueOrders.length===0) { list.innerHTML='<p style="color:var(--mid);font-size:14px">No recent orders found. Place your first order to track it here!</p>'; return; }
  list.innerHTML = uniqueOrders.slice(0,5).map(o=>trackingOrderCard(o,false)).join('');
}
function trackOrder() {
  const input = document.getElementById('track-input').value.trim().toUpperCase();
  const result = document.getElementById('tracking-result');
  const allOrders = [...state.orders, ...(state.user?.orders||[])];
  const order = allOrders.find(o=>o.id.toUpperCase()===input || o.email?.toLowerCase()===input.toLowerCase());
  if(!order) { result.innerHTML=`<div class="info-box info-box-gold" style="max-width:640px;margin:0 auto 24px"><span class="info-box-icon">🔍</span><span>Order not found. Please check your order number or email address.</span></div>`; return; }
  result.innerHTML = trackingOrderCard(order, true);
}
function trackingOrderCard(order, detailed) {
  const steps = ['Order Confirmed','Being Prepared','Ready / Out for Delivery','Delivered'];
  const stepIcons = ['✅','👨‍🌾','🚚','🏡'];
  const statusStep = order.statusStep||0;
  const fillWidths = ['0%','33%','66%','100%'];
  if(!detailed) {
    return `<div class="tracking-card" style="max-width:640px;margin:0 auto 16px;padding:20px">
      <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px">
        <div><strong style="font-size:16px">#${order.id}</strong><div style="font-size:13px;color:var(--mid)">${new Date(order.date).toLocaleDateString('en-GB',{day:'numeric',month:'short',year:'numeric'})}</div></div>
        <div><span class="tag tag-green">${steps[statusStep]}</span></div>
        <div style="font-family:'Playfair Display',serif;font-size:18px;color:var(--forest)">£${order.total.toFixed(2)}</div>
        <button class="btn btn-outline btn-sm" onclick="document.getElementById('track-input').value='${order.id}';trackOrder()">Track →</button>
      </div>
    </div>`;
  }
  return `<div class="tracking-card" style="max-width:640px;margin:0 auto 32px">
    <div style="display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:16px;flex-wrap:wrap;gap:8px">
      <div><h3 style="font-family:'Playfair Display',serif;font-size:20px;color:var(--forest)">Order #${order.id}</h3>
        <p style="font-size:13px;color:var(--mid)">${new Date(order.date).toLocaleDateString('en-GB',{weekday:'long',day:'numeric',month:'long',year:'numeric'})}</p>
      </div>
      <span class="tag tag-green" style="font-size:14px">${steps[statusStep]}</span>
    </div>
    <div class="tracking-steps" aria-label="Order progress">
      <div class="tracking-steps-fill" style="width:${fillWidths[statusStep]}"></div>
      ${steps.map((s,i)=>`<div class="tracking-step">
        <div class="step-circle ${i<statusStep?'done':i===statusStep?'current':''}" aria-label="${s} ${i<=statusStep?'completed':'pending'}">${stepIcons[i]}</div>
        <div class="step-label ${i<=statusStep?'active':''}">${s}</div>
      </div>`).join('')}
    </div>
    <div class="tracking-eta">
      <div><strong style="font-size:15px">${order.type==='collect'?'🏡 Collection':'🚚 Delivery'}</strong><div style="font-size:13px;color:var(--mid)">${order.slot||'Time TBC'} · ${order.date_sel||'Date TBC'}</div></div>
      <div style="text-align:right"><strong style="font-size:18px;color:var(--forest)">£${order.total.toFixed(2)}</strong><div style="font-size:12px;color:var(--mid)">${order.items?.length||0} items</div></div>
    </div>
    ${statusStep < 3 ? `<div style="margin-top:16px;display:flex;gap:8px;flex-wrap:wrap">
      <button class="btn btn-outline btn-sm" onclick="simulateProgress('${order.id}')">Simulate Delivery Progress →</button>
    </div>` : '<div class="info-box info-box-green" style="margin-top:16px"><span class="info-box-icon">✅</span><span>Your order has been delivered. Enjoy!</span></div>'}
  </div>`;
}
function simulateProgress(orderId) {
  const allOrders = [...state.orders, ...(state.user?.orders||[])];
  const order = allOrders.find(o=>o.id===orderId);
  if(!order || order.statusStep>=3) return;
  order.statusStep = (order.statusStep||0)+1;
  const steps = ['Order Confirmed','Being Prepared','Ready / Out for Delivery','Delivered'];
  showToast('Order status updated: '+steps[order.statusStep],' 📦');
  trackOrder();
}

// ====================== ACCOUNT ======================
function renderAccount() {
  if(!state.user) return;
  document.getElementById('acc-name').textContent = state.user.name;
  document.getElementById('acc-email').textContent = state.user.email;
  document.getElementById('acc-avatar').textContent = state.user.avatar;
  renderOrders();
  renderLoyalty();
  renderAddresses();
  renderProducerDash();
}
function switchAccountPanel(panel, link) {
  document.querySelectorAll('.account-panel').forEach(p=>p.classList.remove('active'));
  document.getElementById('panel-'+panel)?.classList.add('active');
  document.querySelectorAll('.account-nav a').forEach(a=>a.classList.remove('active'));
  if(link) link.classList.add('active');
  else { const el = document.getElementById('acc-nav-'+panel); if(el) el.classList.add('active'); }
  if(panel==='producer') renderProducerDash();
}
function renderOrders() {
  const list = document.getElementById('orders-list');
  const orders = state.user?.orders||[];
  const demoOrders = generateMockOrders();
  const all = [...orders, ...demoOrders].slice(0,8);
  if(all.length===0) { list.innerHTML='<p style="color:var(--mid)">No orders yet. Start shopping!</p>'; return; }
  const statuses = [{cls:'status-delivered',label:'Delivered'},{cls:'status-processing',label:'Processing'},{cls:'status-transit',label:'In Transit'}];
  list.innerHTML = all.map((o,i)=>{
    const st = o.statusStep>=3 ? statuses[0] : o.statusStep>=2 ? statuses[2] : statuses[1];
    return `<div class="order-history-item">
      <div class="order-icon">📦</div>
      <div class="order-info"><h4>#${o.id} — ${o.items?.map(it=>it.emoji).slice(0,3).join('')||'🛒'}</h4><p>£${o.total?.toFixed(2)||'0.00'} · ${new Date(o.date||Date.now()-i*86400000*3).toLocaleDateString('en-GB',{day:'numeric',month:'short',year:'numeric'})}</p></div>
      <span class="order-status ${st.cls}">${st.label}</span>
      <button class="btn btn-outline btn-sm" onclick="document.getElementById('track-input').value='${o.id}';showPage('track');trackOrder()">Track</button>
    </div>`;
  }).join('');
}
function generateMockOrders() {
  return [
    { id:'GF291847', items:[{emoji:'🥕'},{emoji:'🥛'},{emoji:'🍯'}], total:22.90, date:new Date(Date.now()-3*86400000).toISOString(), type:'deliver', status:'delivered', statusStep:3, slot:'10:00–12:00' },
    { id:'GF284201', items:[{emoji:'🥚'},{emoji:'🍎'}], total:12.30, date:new Date(Date.now()-10*86400000).toISOString(), type:'collect', status:'delivered', statusStep:3, slot:'8:00–10:00' }
  ];
}
function renderLoyalty() {
  if(!state.user) return;
  const tiers = [{name:'Seedling',min:0,max:499,icon:'🌿'},{name:'Grove',min:500,max:1499,icon:'🌳'},{name:'Gold Harvest',min:1500,max:2999,icon:'🌟'},{name:'Greenfield Elite',min:3000,max:99999,icon:'👑'}];
  const tier = tiers.find(t=>state.user.points>=t.min && state.user.points<=t.max)||tiers[0];
  const next = tiers[tiers.indexOf(tier)+1];
  const progress = next ? Math.round(((state.user.points-tier.min)/(next.min-tier.min))*100) : 100;
  document.getElementById('loyalty-card-display').innerHTML = `
    <span class="loyalty-tier">${tier.icon} ${tier.name}</span>
    <div style="margin-top:12px;opacity:.8;font-size:14px">Your Green Points balance</div>
    <div class="loyalty-points">${state.user.points}</div>
    <div style="font-size:13px;opacity:.8">points</div>
    ${next ? `<div class="loyalty-progress"><div class="loyalty-progress-bar" style="width:${progress}%"></div></div>
    <div style="font-size:13px;opacity:.8">${next.min - state.user.points} more points to reach ${next.icon} ${next.name}</div>` : '<div style="font-size:13px;color:var(--harvest);margin-top:12px">🎉 You\'ve reached our highest tier!</div>'}`;
  const rewards = [
    { icon:'🛒', title:'£5 Off Next Order', desc:'Spend 100 points', cost:100 },
    { icon:'📦', title:'Free Delivery', desc:'Any order size', cost:50 },
    { icon:'🍯', title:'Free Jar of Honey', desc:'Added to your next order', cost:200 },
    { icon:'🥕', title:'Free Veg Box', desc:'Standard mixed box', cost:500 },
    { icon:'🌾', title:'Farm Tour', desc:'For 2 people', cost:750 },
    { icon:'👑', title:'Gold Upgrade', desc:'Skip straight to Gold tier', cost:1000 }
  ];
  document.getElementById('rewards-grid').innerHTML = rewards.map(r=>`
    <div class="reward-card">
      <div class="reward-icon" aria-hidden="true">${r.icon}</div>
      <h4>${r.title}</h4>
      <p>${r.desc}</p>
      <div class="reward-cost">🏆 ${r.cost} pts</div>
      <button class="btn btn-primary btn-sm" style="margin-top:10px;width:100%;justify-content:center" onclick="redeemReward('${r.title}',${r.cost})" ${state.user.points<r.cost?'disabled':''}>Redeem</button>
    </div>`).join('');
  document.getElementById('points-history').innerHTML = `
    <div style="font-size:14px">
      ${[{pts:'+100',desc:'Welcome bonus',date:'13 Mar 2026'},{pts:'+22',desc:'Order #GF291847',date:'10 Mar 2026'},{pts:'+12',desc:'Order #GF284201',date:'3 Mar 2026'}]
        .map(h=>`<div style="display:flex;justify-content:space-between;padding:10px 0;border-bottom:1px solid var(--light-border)"><div><strong>${h.pts} pts</strong> — ${h.desc}</div><span style="color:var(--mid)">${h.date}</span></div>`).join('')}
    </div>`;
}
function redeemReward(title, cost) {
  if(state.user.points < cost) { showToast('Not enough points to redeem this reward','error'); return; }
  state.user.points -= cost;
  showToast('🎁 Reward redeemed: '+title+'! Check your email for details.','success');
  renderLoyalty();
}
function renderAddresses() {
  const list = document.getElementById('addresses-list');
  list.innerHTML = state.addresses.map(a=>`
    <div style="background:var(--cream);border-radius:10px;padding:16px 20px;margin-bottom:12px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px">
      <div><strong>${a.label}</strong> ${a.isDefault?'<span class="tag tag-green">Default</span>':''}<div style="font-size:14px;color:var(--mid);margin-top:4px">${a.addr1}, ${a.town}, ${a.postcode}</div></div>
      <div style="display:flex;gap:8px">
        <button class="btn btn-outline btn-sm" onclick="showToast('Edit address coming soon')">Edit</button>
        ${!a.isDefault?`<button class="btn btn-danger btn-sm" onclick="deleteAddress(${a.id})">Remove</button>`:''}
      </div>
    </div>`).join('');
}
function addAddress() {
  const label = document.getElementById('new-addr-label').value.trim();
  const addr1 = document.getElementById('new-addr1').value.trim();
  const town = document.getElementById('new-town').value.trim();
  const postcode = document.getElementById('new-postcode').value.trim();
  if(!label||!addr1||!town||!postcode) { showToast('Please fill in all address fields','error'); return; }
  state.addresses.push({ id:Date.now(), label, addr1, town, postcode, isDefault:false });
  closeModal('add-address-modal');
  renderAddresses();
  showToast('Address saved! 📍');
}
function deleteAddress(id) { state.addresses = state.addresses.filter(a=>a.id!==id); renderAddresses(); showToast('Address removed'); }
function saveProfile() { showToast('Profile updated successfully! ✅','success'); }
function changePassword() {
  const curr = document.getElementById('pw-current').value;
  const nw = document.getElementById('pw-new').value;
  const conf = document.getElementById('pw-confirm').value;
  if(!curr||!nw||!conf) { showToast('Please fill in all password fields','error'); return; }
  if(nw!==conf) { showToast('New passwords do not match','error'); return; }
  if(nw.length<8) { showToast('Password must be at least 8 characters','error'); return; }
  showToast('Password updated successfully! 🔐','success');
}
function savePrefs() { showToast('Preferences saved! ✅','success'); }

// ====================== PRODUCER DASHBOARD ======================
function renderProducerDash() {
  document.getElementById('dash-active-products').textContent = state.products.filter(p=>p.stock!=='out').length;
  document.getElementById('dash-low-stock').textContent = state.products.filter(p=>p.stock==='low').length;
  const tbody = document.getElementById('dash-orders-table');
  const customers = ['Sarah M.','Tom B.','Lucy P.','James W.','Emma H.','Dan R.'];
  const statuses = ['Confirmed','Processing','Ready','Delivered'];
  tbody.innerHTML = Array.from({length:8},(_, i)=>{
    const status = statuses[i%4];
    const statusClass = status==='Delivered'?'status-delivered':status==='Processing'?'status-processing':'status-transit';
    return `<tr>
      <td><strong>GF${(291840+i).toString()}</strong></td>
      <td>${customers[i%customers.length]}</td>
      <td>£${(15+i*3.7).toFixed(2)}</td>
      <td>${i%2===0?'🏡 Collect':'🚚 Deliver'}</td>
      <td><span class="order-status ${statusClass}">${status}</span></td>
      <td><select style="font-family:'DM Sans',sans-serif;font-size:12px;padding:4px;border-radius:6px;border:1px solid var(--light-border)" onchange="showToast('Order status updated!')">
        <option>Confirmed</option><option>Processing</option><option>Ready</option><option>Delivered</option>
      </select></td>
    </tr>`;
  }).join('');
  const prodList = document.getElementById('dash-products-list');
  prodList.innerHTML = state.products.slice(0,6).map(p=>`
    <div class="product-manage-row">
      <div class="product-manage-emoji" aria-hidden="true">${p.emoji}</div>
      <div class="product-manage-info"><h4>${p.name}</h4><p>£${p.price.toFixed(2)} · ${p.unit}</p></div>
      <div class="stock-indicator stock-${p.stock}" title="Stock: ${p.stock}" aria-label="Stock: ${p.stock}"></div>
      <div class="product-manage-actions">
        <button class="btn btn-outline btn-sm" onclick="showToast('Edit product: '+\`${p.name}\`)">Edit</button>
      </div>
    </div>`).join('');
}
function addNewProduct() {
  const name = document.getElementById('np-name').value.trim();
  const cat = document.getElementById('np-cat').value;
  const price = parseFloat(document.getElementById('np-price').value);
  const unit = document.getElementById('np-unit').value.trim();
  const desc = document.getElementById('np-desc').value.trim();
  const method = document.getElementById('np-method').value;
  const stock = document.getElementById('np-stock').value;
  const organic = document.getElementById('np-organic').checked;
  if(!name||!price||!unit||!desc) { showToast('Please fill in all required fields','error'); return; }
  const emojis = {vegetables:'🥬',fruit:'🍋',dairy:'🧈',drinks:'🫧',preserves:'🫙',meat:'🥩'};
  const newProd = { id:Date.now(), name, cat, price, unit, organic, seasonal:false, method, methodDetail:method+' practices applied.', desc, costFarming:price*0.45, costPackaging:price*0.10, costDelivery:price*0.08, margin:price*0.37, rating:0, reviews:0, stock, nutritionPer100:'N/A', allergens:'None', tags:[], bgColor:'#e8f5e9', emoji:emojis[cat]||'🌿' };
  state.products.push(newProd);
  closeModal('add-product-modal');
  renderProducerDash();
  showToast('Product "'+name+'" added to the shop! 🌿','success');
}

// ====================== OFFERS ======================
function copyCode(code) {
  navigator.clipboard?.writeText(code).then(()=>showToast('Code "'+code+'" copied to clipboard! 📋')).catch(()=>{ showToast('Code: '+code+' (copy manually)'); });
}
function startCountdown() {
  const end = new Date('2026-03-31T23:59:59');
  setInterval(()=>{
    const now = new Date();
    const diff = end - now;
    if(diff<=0) { document.getElementById('countdown-1').textContent='Expired'; return; }
    const d=Math.floor(diff/86400000), h=Math.floor((diff%86400000)/3600000), m=Math.floor((diff%3600000)/60000);
    const el = document.getElementById('countdown-1');
    if(el) el.textContent=`⏱ ${d}d ${h}h ${m}m remaining`;
  }, 1000);
}

// ====================== NEWSLETTER ======================
function subscribeNewsletter() {
  const email = document.getElementById('newsletter-email').value.trim();
  if(!email||!email.includes('@')) { showToast('Please enter a valid email address','error'); return; }
  showToast('Thanks for subscribing! 🌾 Check your inbox for a welcome email.','success');
  document.getElementById('newsletter-email').value='';
}

// ====================== TOAST ======================
function showToast(msg, type='success') {
  const container = document.getElementById('toast-container');
  const toast = document.createElement('div');
  toast.className = 'toast '+type;
  const icons = { success:'✅', error:'❌', info:'ℹ️' };
  toast.innerHTML = `<span>${icons[type]||'✅'}</span><span>${msg}</span>`;
  toast.setAttribute('role','alert');
  container.appendChild(toast);
  setTimeout(()=>{ toast.style.animation='slideIn .3s ease reverse'; setTimeout(()=>toast.remove(), 300); }, 3500);
}

// ====================== CONTACT ======================
function submitContact() {
  const topic   = document.getElementById('contact-topic').value;
  const fname   = document.getElementById('contact-fname').value.trim();
  const lname   = document.getElementById('contact-lname').value.trim();
  const email   = document.getElementById('contact-email').value.trim();
  const message = document.getElementById('contact-message').value.trim();
  if(!topic)   { showToast('Please select an enquiry topic','error'); return; }
  if(!fname||!lname) { showToast('Please enter your name','error'); return; }
  if(!email||!email.includes('@')) { showToast('Please enter a valid email address','error'); return; }
  if(!message) { showToast('Please write your message','error'); return; }
  const successBox = document.getElementById('contact-success');
  successBox.style.display = 'flex';
  successBox.style.marginTop = '16px';
  // reset form
  ['contact-topic','contact-fname','contact-lname','contact-email','contact-phone','contact-order','contact-message'].forEach(id=>{
    const el=document.getElementById(id);
    if(el) el.value='';
  });
  showToast('Message sent! We\'ll reply within one working day. 📨','success');
  SR.speak('Thank you '+fname+'. Your message has been sent successfully. We will reply within one working day.');
}

function renderFAQ() {
  const faqs = [
    { q:'What area do you deliver to?', a:'We deliver within a 12-mile radius of Greenfield Farm. Enter your postcode at checkout to confirm your address is within our delivery zone. Orders over £35 receive free delivery; otherwise a £3.50 charge applies.' },
    { q:'Are all your products certified organic?', a:'The majority of our produce is Soil Association certified organic. Products that are not certified organic are clearly labelled. We never use synthetic pesticides or herbicides on anything we grow, even on non-certified lines.' },
    { q:'Can I order for next-day delivery?', a:'Orders placed before 2pm Monday–Friday are eligible for next-day delivery, subject to slot availability. Weekend orders placed before Saturday 12pm can be delivered Monday.' },
    { q:'How does the loyalty scheme work?', a:'You earn 1 Green Point for every £1 spent. Points are added to your account after successful delivery or collection. You can redeem them in your account dashboard for discounts, free products, and farm experiences.' },
    { q:'Do you offer wholesale or trade accounts?', a:'Yes! We supply restaurants, delis, and independent retailers. Contact our trade team at trade@greenfieldlocalhub.co.uk for a price list, minimum order information, and delivery schedule.' },
    { q:'Can I return or get a refund on perishable items?', a:'If any product arrives damaged or not to your satisfaction, contact us within 24 hours with a photo and we will issue a full credit or replacement. We do not accept returns on perishable items for food safety reasons.' },
    { q:'Is the website accessible for screen reader users?', a:'Yes. We have a built-in screen reader (click the 🔊 button at bottom-right), adjustable text size via the top bar, high-contrast mode, full keyboard navigation, and ARIA labels throughout. We welcome accessibility feedback via our contact form.' }
  ];
  const list = document.getElementById('faq-list');
  if(!list) return;
  list.innerHTML = faqs.map((f,i)=>`
    <div class="faq-item">
      <button class="faq-question" onclick="toggleFAQ(${i},this)" aria-expanded="false" aria-controls="faq-ans-${i}">
        ${f.q} <i class="faq-icon" aria-hidden="true">+</i>
      </button>
      <div class="faq-answer" id="faq-ans-${i}" role="region">${f.a}</div>
    </div>`).join('');
}
function toggleFAQ(i, btn) {
  const ans = document.getElementById('faq-ans-'+i);
  const open = ans.classList.toggle('open');
  btn.setAttribute('aria-expanded', open);
  if(open && document.getElementById('sr-panel').classList.contains('open')) {
    SR.speak(btn.textContent.replace('+','').replace('−','').trim() + '. ' + ans.textContent);
  }
}

// ====================== INIT ======================
document.addEventListener('DOMContentLoaded', ()=>{
  renderSeasonalGrid();
  renderProducts();
   renderCartItems();
  renderFAQ();
  startCountdown();
  SR.init();
  // Demo cart
  state.cart.push({...PRODUCTS[0], qty:1});
  state.cart.push({...PRODUCTS[4], qty:2});
  updateCartCount();
});
</script>
</body>
</html>
