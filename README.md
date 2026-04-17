<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ماما أوزي – راحة بيتك تبدأ من هنا</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;900&family=Lora:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #FBF7F2;
    --beige: #F0E6D8;
    --sand: #E2CDB8;
    --blush: #F0D5CC;
    --rose: #DBA99A;
    --mocha: #A0725E;
    --bark: #7A5244;
    --espresso: #4E2E23;
    --gold: #C8A97A;
    --gold-light: #E8D5B0;
    --text-dark: #3A2218;
    --text-mid: #6B4535;
    --text-light: #9E7A68;
    --white: #FFFCF8;
    --shadow: rgba(74, 42, 28, 0.12);
    --shadow-deep: rgba(74, 42, 28, 0.22);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Cairo', sans-serif;
    background: var(--cream);
    color: var(--text-dark);
    overflow-x: hidden;
    line-height: 1.7;
  }

  /* ──────────────────────────────────────────
     SCROLLBAR
  ────────────────────────────────────────── */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--beige); }
  ::-webkit-scrollbar-thumb { background: var(--rose); border-radius: 99px; }

  /* ──────────────────────────────────────────
     ANNOUNCEMENT BAR
  ────────────────────────────────────────── */
  .announce-bar {
    background: var(--espresso);
    color: var(--gold-light);
    text-align: center;
    padding: 10px 20px;
    font-size: 13px;
    font-weight: 500;
    letter-spacing: 0.3px;
    position: relative;
    overflow: hidden;
  }
  .announce-bar::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(90deg, transparent, rgba(200,169,122,0.1), transparent);
    animation: shimmer 3s infinite;
  }
  @keyframes shimmer { 0%{transform:translateX(-100%)} 100%{transform:translateX(100%)} }
  .announce-bar span { animation: pulse-text 4s ease-in-out infinite; }
  @keyframes pulse-text { 0%,100%{opacity:1} 50%{opacity:0.75} }

  /* ──────────────────────────────────────────
     HEADER / NAV
  ────────────────────────────────────────── */
  header {
    background: var(--white);
    position: sticky; top: 0; z-index: 900;
    box-shadow: 0 2px 24px var(--shadow);
    border-bottom: 1px solid var(--sand);
  }
  .nav-inner {
    max-width: 1280px;
    margin: 0 auto;
    padding: 0 24px;
    height: 72px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
  }
  .logo {
    display: flex; align-items: center; gap: 10px;
    text-decoration: none; flex-shrink: 0;
  }
  .logo-icon {
    width: 44px; height: 44px;
    background: linear-gradient(135deg, var(--rose), var(--mocha));
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 22px;
    box-shadow: 0 4px 12px rgba(160,114,94,0.3);
    transition: transform 0.3s ease;
  }
  .logo:hover .logo-icon { transform: rotate(-6deg) scale(1.05); }
  .logo-text { display: flex; flex-direction: column; line-height: 1.1; }
  .logo-ar { font-size: 18px; font-weight: 900; color: var(--espresso); letter-spacing: -0.5px; }
  .logo-en { font-size: 10px; font-weight: 500; color: var(--text-light); letter-spacing: 2px; text-transform: uppercase; }

  nav { display: flex; align-items: center; gap: 4px; }
  nav a {
    color: var(--text-mid); font-size: 14px; font-weight: 600;
    text-decoration: none; padding: 8px 14px; border-radius: 8px;
    transition: all 0.2s ease; white-space: nowrap;
  }
  nav a:hover { background: var(--beige); color: var(--bark); }
  nav a.active { color: var(--mocha); }

  .nav-actions { display: flex; align-items: center; gap: 10px; flex-shrink: 0; }
  .icon-btn {
    width: 40px; height: 40px; border: none; background: none;
    border-radius: 10px; cursor: pointer; display: flex; align-items: center; justify-content: center;
    color: var(--text-mid); font-size: 18px; transition: all 0.2s ease; position: relative;
  }
  .icon-btn:hover { background: var(--beige); color: var(--bark); }
  .cart-badge {
    position: absolute; top: 4px; left: 4px;
    width: 16px; height: 16px; background: var(--rose);
    border-radius: 50%; font-size: 9px; font-weight: 700;
    color: white; display: flex; align-items: center; justify-content: center;
  }
  .btn-shop {
    background: var(--espresso); color: var(--cream);
    border: none; border-radius: 10px;
    padding: 9px 20px; font-family: 'Cairo', sans-serif;
    font-size: 13px; font-weight: 700; cursor: pointer;
    transition: all 0.25s ease;
    white-space: nowrap;
  }
  .btn-shop:hover { background: var(--bark); transform: translateY(-1px); box-shadow: 0 4px 14px var(--shadow); }

  .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 8px; }
  .hamburger span { display: block; width: 22px; height: 2px; background: var(--espresso); border-radius: 2px; transition: 0.3s; }

  /* ──────────────────────────────────────────
     HERO
  ────────────────────────────────────────── */
  .hero {
    min-height: calc(100vh - 100px);
    display: grid; grid-template-columns: 1fr 1fr;
    align-items: center;
    max-width: 1280px; margin: 0 auto;
    padding: 60px 40px;
    gap: 60px;
    position: relative;
  }
  .hero-content { animation: fadeUp 0.8s ease both; }
  @keyframes fadeUp { from{opacity:0;transform:translateY(30px)} to{opacity:1;transform:translateY(0)} }

  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: var(--gold-light); color: var(--bark);
    padding: 6px 16px; border-radius: 99px;
    font-size: 12px; font-weight: 700; letter-spacing: 0.5px;
    margin-bottom: 24px;
    animation: fadeUp 0.6s ease both;
  }
  .hero-badge::before { content: '✦'; font-size: 10px; }

  .hero h1 {
    font-size: clamp(36px, 5vw, 64px);
    font-weight: 900;
    line-height: 1.2;
    color: var(--espresso);
    margin-bottom: 12px;
    animation: fadeUp 0.7s ease both;
  }
  .hero h1 .highlight {
    color: var(--mocha);
    position: relative;
    display: inline-block;
  }
  .hero h1 .highlight::after {
    content: '';
    position: absolute; bottom: 2px; right: 0; left: 0;
    height: 8px;
    background: var(--gold-light);
    z-index: -1;
    border-radius: 4px;
    transform: scaleX(0.9);
  }

  .hero-sub {
    font-size: 16px; color: var(--text-light); font-weight: 400;
    margin-bottom: 36px; max-width: 420px;
    animation: fadeUp 0.75s ease both;
    line-height: 1.9;
  }

  .hero-btns {
    display: flex; flex-wrap: wrap; gap: 14px;
    animation: fadeUp 0.85s ease both;
  }
  .btn-primary {
    background: var(--espresso); color: var(--cream);
    border: none; border-radius: 14px;
    padding: 15px 32px; font-family: 'Cairo', sans-serif;
    font-size: 15px; font-weight: 700; cursor: pointer;
    transition: all 0.3s ease;
    display: flex; align-items: center; gap: 10px;
    box-shadow: 0 6px 20px rgba(78,46,35,0.3);
  }
  .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 10px 30px rgba(78,46,35,0.4); background: var(--bark); }
  .btn-secondary {
    background: transparent; color: var(--bark);
    border: 2px solid var(--sand); border-radius: 14px;
    padding: 13px 28px; font-family: 'Cairo', sans-serif;
    font-size: 15px; font-weight: 700; cursor: pointer;
    transition: all 0.3s ease;
    display: flex; align-items: center; gap: 10px;
  }
  .btn-secondary:hover { background: var(--beige); border-color: var(--rose); transform: translateY(-2px); }

  .hero-stats {
    display: flex; gap: 32px; margin-top: 44px;
    animation: fadeUp 0.9s ease both;
  }
  .stat { display: flex; flex-direction: column; }
  .stat-num { font-size: 28px; font-weight: 900; color: var(--espresso); line-height: 1; }
  .stat-label { font-size: 12px; color: var(--text-light); font-weight: 500; margin-top: 3px; }

  /* Hero Visual */
  .hero-visual {
    position: relative;
    animation: fadeUp 0.9s ease both;
    height: 520px;
  }
  .hero-main-img {
    width: 100%; height: 100%;
    border-radius: 32px;
    overflow: hidden;
    position: relative;
    box-shadow: 0 30px 80px rgba(74,42,28,0.2);
  }
  .hero-main-img img {
    width: 100%; height: 100%; object-fit: cover;
    transition: transform 6s ease;
  }
  .hero-main-img:hover img { transform: scale(1.04); }
  .hero-img-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(180deg, transparent 50%, rgba(78,46,35,0.3) 100%);
    border-radius: 32px;
  }

  .hero-float-card {
    position: absolute;
    background: var(--white);
    border-radius: 18px;
    padding: 14px 18px;
    box-shadow: 0 12px 40px var(--shadow-deep);
    display: flex; align-items: center; gap: 12px;
    animation: float 4s ease-in-out infinite;
    border: 1px solid var(--sand);
  }
  @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }
  .hero-float-card.card-1 { bottom: 30px; right: -20px; animation-delay: 0s; }
  .hero-float-card.card-2 { top: 40px; left: -20px; animation-delay: 2s; }
  .float-icon { width: 44px; height: 44px; background: var(--blush); border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 22px; }
  .float-info { display: flex; flex-direction: column; }
  .float-title { font-size: 13px; font-weight: 700; color: var(--espresso); }
  .float-sub { font-size: 11px; color: var(--text-light); }

  .hero-badge-side {
    position: absolute; top: 40px; right: -15px;
    width: 80px; height: 80px;
    background: var(--gold);
    border-radius: 50%;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    color: white; font-size: 11px; font-weight: 700; text-align: center; line-height: 1.2;
    box-shadow: 0 8px 24px rgba(200,169,122,0.4);
    animation: spin-slow 10s linear infinite;
  }
  @keyframes spin-slow { from{transform:rotate(0deg)} to{transform:rotate(360deg)} }
  .hero-badge-side .badge-inner { animation: spin-slow 10s linear infinite reverse; font-size: 13px; }

  /* ──────────────────────────────────────────
     SECTION HEADER
  ────────────────────────────────────────── */
  .section-header { text-align: center; margin-bottom: 48px; }
  .section-tag {
    display: inline-block;
    font-size: 11px; font-weight: 700; letter-spacing: 2px;
    text-transform: uppercase; color: var(--mocha);
    background: var(--gold-light); padding: 5px 14px;
    border-radius: 99px; margin-bottom: 14px;
  }
  .section-title {
    font-size: clamp(26px, 3.5vw, 40px);
    font-weight: 900; color: var(--espresso); line-height: 1.25;
    margin-bottom: 12px;
  }
  .section-title .accent { color: var(--mocha); }
  .section-desc { font-size: 15px; color: var(--text-light); max-width: 480px; margin: 0 auto; }

  .divider {
    width: 60px; height: 3px;
    background: linear-gradient(90deg, var(--rose), var(--gold));
    border-radius: 99px; margin: 16px auto 0;
  }

  /* ──────────────────────────────────────────
     CATEGORIES STRIP
  ────────────────────────────────────────── */
  .categories { padding: 80px 0; background: var(--white); }
  .categories-inner { max-width: 1280px; margin: 0 auto; padding: 0 24px; }

  .cat-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
  }
  .cat-card {
    position: relative; overflow: hidden;
    border-radius: 24px; cursor: pointer;
    aspect-ratio: 3/4;
    background: var(--beige);
    transition: transform 0.4s ease, box-shadow 0.4s ease;
    text-decoration: none;
    display: block;
  }
  .cat-card:hover { transform: translateY(-8px); box-shadow: 0 24px 60px var(--shadow-deep); }
  .cat-bg {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
    font-size: 90px;
    transition: transform 0.5s ease;
  }
  .cat-card:hover .cat-bg { transform: scale(1.1); }
  .cat-gradient {
    position: absolute; inset: 0;
    background: linear-gradient(180deg, transparent 35%, rgba(78,46,35,0.75) 100%);
  }
  .cat-info {
    position: absolute; bottom: 0; right: 0; left: 0;
    padding: 24px 20px;
    color: white;
  }
  .cat-name { font-size: 18px; font-weight: 900; margin-bottom: 4px; }
  .cat-count { font-size: 12px; opacity: 0.85; font-weight: 500; }
  .cat-arrow {
    position: absolute; top: 18px; left: 18px;
    width: 36px; height: 36px; background: rgba(255,255,255,0.2);
    border-radius: 50%; display: flex; align-items: center; justify-content: center;
    font-size: 16px; backdrop-filter: blur(8px);
    transition: all 0.3s ease; opacity: 0;
  }
  .cat-card:hover .cat-arrow { opacity: 1; transform: rotate(-45deg); }

  .cat-1 { background: linear-gradient(135deg, #F0D5CC, #E2CDB8); }
  .cat-2 { background: linear-gradient(135deg, #D5E4D5, #C0D4B8); }
  .cat-3 { background: linear-gradient(135deg, #D5D5E4, #C0C0D8); }
  .cat-4 { background: linear-gradient(135deg, #E4D5C8, #D4C0A8); }

  /* ──────────────────────────────────────────
     OFFER BANNER
  ────────────────────────────────────────── */
  .offer-banner {
    margin: 0 auto; max-width: 1280px; padding: 0 24px 80px;
  }
  .offer-inner {
    background: linear-gradient(135deg, var(--espresso) 0%, var(--bark) 60%, var(--mocha) 100%);
    border-radius: 28px; padding: 48px 60px;
    display: flex; align-items: center; justify-content: space-between;
    gap: 32px; overflow: hidden; position: relative;
  }
  .offer-inner::before {
    content: '';
    position: absolute; top: -50px; left: -50px;
    width: 200px; height: 200px;
    background: radial-gradient(circle, rgba(200,169,122,0.2) 0%, transparent 70%);
    border-radius: 50%;
  }
  .offer-inner::after {
    content: '';
    position: absolute; bottom: -60px; right: 200px;
    width: 240px; height: 240px;
    background: radial-gradient(circle, rgba(240,213,204,0.1) 0%, transparent 70%);
    border-radius: 50%;
  }
  .offer-text { flex: 1; position: relative; z-index: 1; }
  .offer-tag {
    display: inline-block;
    background: var(--rose); color: white;
    font-size: 11px; font-weight: 800; letter-spacing: 1.5px;
    padding: 4px 14px; border-radius: 99px; margin-bottom: 14px;
    text-transform: uppercase;
    animation: pulse-badge 2s ease-in-out infinite;
  }
  @keyframes pulse-badge { 0%,100%{transform:scale(1)} 50%{transform:scale(1.05)} }
  .offer-h { font-size: clamp(22px, 3vw, 36px); font-weight: 900; color: var(--cream); line-height: 1.25; margin-bottom: 10px; }
  .offer-sub { font-size: 14px; color: rgba(251,247,242,0.75); }
  .offer-price { text-align: center; position: relative; z-index: 1; flex-shrink: 0; }
  .offer-disc { font-size: 64px; font-weight: 900; color: var(--gold); line-height: 1; }
  .offer-disc span { font-size: 28px; }
  .offer-label { font-size: 13px; color: rgba(251,247,242,0.75); margin-top: 4px; }
  .btn-offer {
    flex-shrink: 0; position: relative; z-index: 1;
    background: var(--gold); color: var(--espresso);
    border: none; border-radius: 14px;
    padding: 15px 30px; font-family: 'Cairo', sans-serif;
    font-size: 15px; font-weight: 800; cursor: pointer;
    transition: all 0.3s ease;
  }
  .btn-offer:hover { background: var(--gold-light); transform: translateY(-2px); box-shadow: 0 8px 24px rgba(200,169,122,0.4); }

  /* ──────────────────────────────────────────
     PRODUCTS
  ────────────────────────────────────────── */
  .products { padding: 0 0 80px; }
  .products-inner { max-width: 1280px; margin: 0 auto; padding: 0 24px; }

  .products-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 24px;
  }
  .product-card {
    background: var(--white);
    border-radius: 20px; overflow: hidden;
    border: 1px solid var(--sand);
    transition: all 0.35s ease; cursor: pointer;
    position: relative;
  }
  .product-card:hover { transform: translateY(-6px); box-shadow: 0 20px 50px var(--shadow); border-color: var(--rose); }

  .product-img-wrap {
    position: relative; overflow: hidden;
    aspect-ratio: 4/3;
    background: var(--beige);
  }
  .product-img-wrap img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.6s ease; }
  .product-card:hover .product-img-wrap img { transform: scale(1.06); }

  .product-badge {
    position: absolute; top: 12px; right: 12px;
    background: var(--rose); color: white;
    font-size: 10px; font-weight: 800; letter-spacing: 0.5px;
    padding: 4px 10px; border-radius: 99px; text-transform: uppercase;
  }
  .product-badge.new { background: var(--mocha); }
  .product-badge.sale { background: #C0392B; }

  .product-actions {
    position: absolute; bottom: 0; right: 0; left: 0;
    padding: 14px;
    display: flex; gap: 8px;
    transform: translateY(100%); transition: transform 0.35s ease;
    background: linear-gradient(0deg, rgba(78,46,35,0.6) 0%, transparent 100%);
  }
  .product-card:hover .product-actions { transform: translateY(0); }
  .action-btn {
    flex: 1; background: var(--white);
    border: none; border-radius: 8px;
    padding: 8px; font-family: 'Cairo', sans-serif;
    font-size: 12px; font-weight: 700;
    color: var(--espresso); cursor: pointer;
    transition: all 0.2s ease;
  }
  .action-btn:hover { background: var(--espresso); color: var(--cream); }
  .action-btn.add { background: var(--espresso); color: var(--cream); }
  .action-btn.add:hover { background: var(--bark); }
  .wishlist-btn {
    width: 36px; background: var(--white);
    border: none; border-radius: 8px; font-size: 16px;
    cursor: pointer; transition: all 0.2s ease;
  }
  .wishlist-btn:hover { background: var(--blush); }

  .product-info { padding: 16px 18px 20px; }
  .product-category { font-size: 11px; color: var(--text-light); font-weight: 600; letter-spacing: 0.5px; margin-bottom: 5px; }
  .product-name { font-size: 15px; font-weight: 700; color: var(--espresso); margin-bottom: 8px; line-height: 1.4; }
  .product-rating { display: flex; align-items: center; gap: 6px; margin-bottom: 10px; }
  .stars { color: var(--gold); font-size: 12px; letter-spacing: 1px; }
  .rating-count { font-size: 11px; color: var(--text-light); }
  .product-price { display: flex; align-items: center; gap: 10px; }
  .price-new { font-size: 18px; font-weight: 900; color: var(--bark); }
  .price-old { font-size: 13px; color: var(--text-light); text-decoration: line-through; }
  .product-colors {
    display: flex; gap: 6px; margin-top: 10px;
  }
  .color-dot {
    width: 16px; height: 16px; border-radius: 50%;
    border: 2px solid transparent; cursor: pointer;
    transition: all 0.2s ease;
  }
  .color-dot:hover, .color-dot.active { border-color: var(--bark); transform: scale(1.15); }

  /* ──────────────────────────────────────────
     FEATURES STRIP
  ────────────────────────────────────────── */
  .features-strip {
    background: var(--espresso);
    padding: 40px 0;
    margin-bottom: 80px;
  }
  .features-inner {
    max-width: 1280px; margin: 0 auto; padding: 0 24px;
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 32px;
  }
  .feature-item { display: flex; align-items: center; gap: 16px; }
  .feature-icon {
    width: 52px; height: 52px; flex-shrink: 0;
    background: rgba(240,213,204,0.12);
    border-radius: 14px; display: flex; align-items: center; justify-content: center;
    font-size: 24px;
  }
  .feature-text { color: var(--cream); }
  .feature-title { font-size: 14px; font-weight: 700; margin-bottom: 2px; }
  .feature-sub { font-size: 12px; opacity: 0.65; }

  /* ──────────────────────────────────────────
     ABOUT
  ────────────────────────────────────────── */
  .about { padding: 0 0 80px; }
  .about-inner {
    max-width: 1280px; margin: 0 auto; padding: 0 24px;
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 80px; align-items: center;
  }
  .about-imgs { position: relative; height: 560px; }
  .about-img-main {
    position: absolute; right: 0; top: 0;
    width: 75%; height: 80%;
    border-radius: 28px; overflow: hidden;
    box-shadow: 0 24px 60px var(--shadow-deep);
  }
  .about-img-main img { width: 100%; height: 100%; object-fit: cover; }
  .about-img-accent {
    position: absolute; left: 0; bottom: 0;
    width: 55%; height: 60%;
    border-radius: 24px; overflow: hidden;
    border: 5px solid var(--white);
    box-shadow: 0 16px 40px var(--shadow);
  }
  .about-img-accent img { width: 100%; height: 100%; object-fit: cover; }
  .about-float {
    position: absolute; top: 50%; left: 30%;
    transform: translate(-50%, -50%);
    width: 110px; height: 110px;
    background: var(--gold);
    border-radius: 50%;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    color: white; text-align: center; line-height: 1.2;
    font-weight: 900; font-size: 15px;
    box-shadow: 0 12px 32px rgba(200,169,122,0.5);
    border: 5px solid var(--white);
    z-index: 5;
  }
  .about-float .float-num { font-size: 28px; line-height: 1; }
  .about-float .float-lbl { font-size: 10px; opacity: 0.9; }

  .about-content {}
  .about-content .section-header { text-align: right; }
  .about-content .divider { margin: 16px 0 0; }
  .about-body { font-size: 15px; color: var(--text-light); line-height: 2; margin-top: 28px; }
  .about-body p { margin-bottom: 18px; }
  .about-values { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 28px; }
  .about-value {
    display: flex; align-items: center; gap: 8px;
    background: var(--beige); border-radius: 10px;
    padding: 8px 14px; font-size: 13px; font-weight: 600; color: var(--bark);
  }
  .about-value::before { content: '✓'; color: var(--mocha); font-weight: 900; }

  /* ──────────────────────────────────────────
     TESTIMONIALS
  ────────────────────────────────────────── */
  .testimonials { padding: 0 0 80px; background: var(--white); padding-top: 80px; }
  .testimonials-inner { max-width: 1280px; margin: 0 auto; padding: 0 24px; }

  .reviews-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }
  .review-card {
    background: var(--cream);
    border-radius: 20px; padding: 28px;
    border: 1px solid var(--sand);
    transition: all 0.3s ease; position: relative;
  }
  .review-card:hover { transform: translateY(-4px); box-shadow: 0 16px 40px var(--shadow); }
  .review-card::before {
    content: '\201C';
    position: absolute; top: 16px; left: 24px;
    font-size: 64px; color: var(--rose); opacity: 0.3;
    font-family: 'Lora', serif; line-height: 1;
  }
  .review-stars { color: var(--gold); font-size: 14px; letter-spacing: 2px; margin-bottom: 14px; }
  .review-text { font-size: 14px; color: var(--text-mid); line-height: 1.9; margin-bottom: 20px; font-weight: 500; }
  .review-author { display: flex; align-items: center; gap: 12px; }
  .author-avatar {
    width: 44px; height: 44px; border-radius: 50%;
    background: linear-gradient(135deg, var(--rose), var(--mocha));
    display: flex; align-items: center; justify-content: center;
    font-size: 18px; color: white; font-weight: 700; flex-shrink: 0;
  }
  .author-name { font-size: 14px; font-weight: 700; color: var(--espresso); }
  .author-location { font-size: 11px; color: var(--text-light); }
  .verified-badge { margin-right: auto; font-size: 10px; color: var(--mocha); font-weight: 700; display: flex; align-items: center; gap: 3px; }
  .verified-badge::before { content: '✓'; }

  /* ──────────────────────────────────────────
     INSTAGRAM
  ────────────────────────────────────────── */
  .instagram { padding: 0 0 80px; }
  .instagram-inner { max-width: 1280px; margin: 0 auto; padding: 0 24px; }
  .instagram-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 12px;
  }
  .insta-item {
    aspect-ratio: 1;
    border-radius: 14px; overflow: hidden;
    position: relative; cursor: pointer;
    background: var(--beige);
  }
  .insta-item img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.4s ease; }
  .insta-item:hover img { transform: scale(1.08); }
  .insta-overlay {
    position: absolute; inset: 0;
    background: rgba(78,46,35,0.5);
    display: flex; align-items: center; justify-content: center;
    opacity: 0; transition: opacity 0.3s ease;
    color: white; font-size: 24px;
  }
  .insta-item:hover .insta-overlay { opacity: 1; }

  /* ──────────────────────────────────────────
     NEWSLETTER
  ────────────────────────────────────────── */
  .newsletter { padding: 0 0 80px; }
  .newsletter-inner { max-width: 1280px; margin: 0 auto; padding: 0 24px; }
  .nl-box {
    background: linear-gradient(135deg, var(--blush), var(--beige), var(--gold-light));
    border-radius: 28px; padding: 56px 60px;
    text-align: center; position: relative; overflow: hidden;
  }
  .nl-box::before {
    content: '🌸'; font-size: 120px; position: absolute;
    top: -20px; right: -10px; opacity: 0.15;
    transform: rotate(20deg);
  }
  .nl-box::after {
    content: '🌷'; font-size: 100px; position: absolute;
    bottom: -20px; left: 20px; opacity: 0.1;
    transform: rotate(-15deg);
  }
  .nl-title { font-size: 32px; font-weight: 900; color: var(--espresso); margin-bottom: 10px; }
  .nl-sub { font-size: 15px; color: var(--text-light); margin-bottom: 30px; }
  .nl-form { display: flex; gap: 12px; max-width: 480px; margin: 0 auto; position: relative; z-index: 1; }
  .nl-input {
    flex: 1; padding: 14px 18px;
    border: 2px solid var(--sand); border-radius: 12px;
    background: var(--white); font-family: 'Cairo', sans-serif;
    font-size: 14px; color: var(--text-dark);
    outline: none; transition: border-color 0.2s ease;
    text-align: right;
  }
  .nl-input::placeholder { color: var(--text-light); }
  .nl-input:focus { border-color: var(--rose); }
  .btn-nl {
    background: var(--espresso); color: var(--cream);
    border: none; border-radius: 12px;
    padding: 14px 24px; font-family: 'Cairo', sans-serif;
    font-size: 14px; font-weight: 700; cursor: pointer;
    white-space: nowrap; transition: all 0.3s ease;
  }
  .btn-nl:hover { background: var(--bark); transform: translateY(-2px); }

  /* ──────────────────────────────────────────
     FOOTER
  ────────────────────────────────────────── */
  footer {
    background: var(--espresso);
    color: var(--cream);
    padding: 60px 0 0;
  }
  .footer-inner {
    max-width: 1280px; margin: 0 auto; padding: 0 24px;
    display: grid; grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 48px; padding-bottom: 48px;
  }
  .footer-brand {}
  .footer-logo { display: flex; align-items: center; gap: 10px; margin-bottom: 18px; }
  .footer-logo-icon {
    width: 44px; height: 44px;
    background: linear-gradient(135deg, var(--rose), var(--mocha));
    border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 22px;
  }
  .footer-logo-ar { font-size: 18px; font-weight: 900; color: var(--cream); }
  .footer-desc { font-size: 13px; color: rgba(251,247,242,0.6); line-height: 1.9; margin-bottom: 24px; max-width: 260px; }
  .social-links { display: flex; gap: 10px; }
  .social-btn {
    width: 36px; height: 36px;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 10px; display: flex; align-items: center; justify-content: center;
    font-size: 16px; cursor: pointer; text-decoration: none;
    color: var(--cream); transition: all 0.2s ease;
  }
  .social-btn:hover { background: var(--mocha); border-color: var(--mocha); transform: translateY(-2px); }
  .footer-col h4 { font-size: 14px; font-weight: 800; color: var(--cream); margin-bottom: 18px; }
  .footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 10px; }
  .footer-col ul li a {
    font-size: 13px; color: rgba(251,247,242,0.55);
    text-decoration: none; transition: color 0.2s ease;
    display: flex; align-items: center; gap: 6px;
  }
  .footer-col ul li a:hover { color: var(--gold-light); }
  .footer-col ul li a::before { content: '‹'; color: var(--gold); }
  .footer-contact-item {
    display: flex; align-items: flex-start; gap: 10px;
    font-size: 13px; color: rgba(251,247,242,0.55); margin-bottom: 12px;
  }
  .footer-contact-icon { font-size: 16px; flex-shrink: 0; margin-top: 1px; }
  .footer-bottom {
    border-top: 1px solid rgba(255,255,255,0.08);
    padding: 20px 24px;
    max-width: 1280px; margin: 0 auto;
    display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px;
  }
  .footer-copy { font-size: 12px; color: rgba(251,247,242,0.4); }
  .payment-methods { display: flex; gap: 8px; align-items: center; }
  .payment-badge {
    background: rgba(255,255,255,0.08); border-radius: 6px;
    padding: 4px 10px; font-size: 11px; color: rgba(251,247,242,0.5);
    font-weight: 600; border: 1px solid rgba(255,255,255,0.08);
  }

  /* ──────────────────────────────────────────
     WHATSAPP FLOAT
  ────────────────────────────────────────── */
  .whatsapp-float {
    position: fixed; bottom: 28px; left: 28px; z-index: 1000;
    width: 58px; height: 58px;
    background: #25D366; border-radius: 18px;
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 8px 28px rgba(37,211,102,0.4);
    cursor: pointer; text-decoration: none;
    transition: all 0.3s ease;
    animation: bounce-in 0.5s ease 2s both;
  }
  @keyframes bounce-in { from{opacity:0;transform:scale(0.5)} to{opacity:1;transform:scale(1)} }
  .whatsapp-float:hover { transform: scale(1.08) rotate(-5deg); box-shadow: 0 12px 36px rgba(37,211,102,0.5); }
  .whatsapp-float svg { width: 30px; height: 30px; fill: white; }
  .wa-tooltip {
    position: absolute; left: calc(100% + 12px);
    background: var(--espresso); color: var(--cream);
    font-size: 12px; font-weight: 700; font-family: 'Cairo', sans-serif;
    padding: 6px 12px; border-radius: 8px;
    white-space: nowrap; opacity: 0; pointer-events: none;
    transition: opacity 0.2s ease;
    box-shadow: 0 4px 12px var(--shadow-deep);
  }
  .wa-tooltip::before {
    content: ''; position: absolute; right: 100%;
    top: 50%; transform: translateY(-50%);
    border: 5px solid transparent; border-right-color: var(--espresso);
  }
  .whatsapp-float:hover .wa-tooltip { opacity: 1; }

  /* ──────────────────────────────────────────
     PRODUCT DETAIL MODAL
  ────────────────────────────────────────── */
  .modal-overlay {
    position: fixed; inset: 0; z-index: 2000;
    background: rgba(78,46,35,0.6);
    backdrop-filter: blur(8px);
    display: flex; align-items: center; justify-content: center;
    padding: 20px; opacity: 0; pointer-events: none;
    transition: opacity 0.3s ease;
  }
  .modal-overlay.open { opacity: 1; pointer-events: all; }
  .modal {
    background: var(--white);
    border-radius: 28px; padding: 40px;
    max-width: 800px; width: 100%;
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 40px; max-height: 90vh; overflow-y: auto;
    transform: translateY(20px) scale(0.96);
    transition: transform 0.3s ease;
    position: relative;
  }
  .modal-overlay.open .modal { transform: translateY(0) scale(1); }
  .modal-close {
    position: absolute; top: 16px; left: 16px;
    width: 36px; height: 36px; background: var(--beige);
    border: none; border-radius: 10px; font-size: 18px;
    cursor: pointer; display: flex; align-items: center; justify-content: center;
    transition: all 0.2s; color: var(--text-dark);
  }
  .modal-close:hover { background: var(--rose); color: white; }
  .modal-img { border-radius: 18px; overflow: hidden; aspect-ratio: 1; background: var(--beige); }
  .modal-img img { width: 100%; height: 100%; object-fit: cover; }
  .modal-info {}
  .modal-tag { font-size: 11px; color: var(--mocha); font-weight: 700; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 8px; }
  .modal-name { font-size: 22px; font-weight: 900; color: var(--espresso); margin-bottom: 10px; line-height: 1.3; }
  .modal-price { font-size: 26px; font-weight: 900; color: var(--bark); margin-bottom: 16px; }
  .modal-desc { font-size: 14px; color: var(--text-light); line-height: 1.9; margin-bottom: 20px; }
  .modal-label { font-size: 12px; font-weight: 700; color: var(--text-mid); margin-bottom: 10px; }
  .size-options { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 20px; }
  .size-btn {
    padding: 7px 16px; border: 2px solid var(--sand);
    border-radius: 8px; background: none; font-family: 'Cairo', sans-serif;
    font-size: 13px; font-weight: 600; color: var(--text-mid); cursor: pointer;
    transition: all 0.2s ease;
  }
  .size-btn:hover, .size-btn.active { border-color: var(--bark); background: var(--beige); color: var(--bark); }
  .modal-colors { display: flex; gap: 10px; margin-bottom: 24px; }
  .modal-color-btn {
    width: 28px; height: 28px; border-radius: 50%;
    border: 3px solid transparent; cursor: pointer;
    transition: all 0.2s ease;
  }
  .modal-color-btn:hover, .modal-color-btn.active { border-color: var(--bark); transform: scale(1.15); }
  .modal-add {
    width: 100%; padding: 15px; background: var(--espresso); color: var(--cream);
    border: none; border-radius: 14px; font-family: 'Cairo', sans-serif;
    font-size: 16px; font-weight: 800; cursor: pointer;
    transition: all 0.3s ease; display: flex; align-items: center; justify-content: center; gap: 10px;
  }
  .modal-add:hover { background: var(--bark); transform: translateY(-2px); box-shadow: 0 8px 24px var(--shadow); }
  .modal-feats { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 14px; }
  .modal-feat { font-size: 11px; color: var(--mocha); background: var(--gold-light); padding: 4px 10px; border-radius: 99px; font-weight: 600; }

  /* ──────────────────────────────────────────
     CART TOAST
  ────────────────────────────────────────── */
  .toast {
    position: fixed; bottom: 100px; left: 50%; transform: translateX(-50%) translateY(20px);
    background: var(--espresso); color: var(--cream);
    padding: 14px 28px; border-radius: 14px;
    font-size: 14px; font-weight: 600;
    box-shadow: 0 8px 28px var(--shadow-deep);
    opacity: 0; pointer-events: none;
    transition: all 0.3s ease; z-index: 3000;
    display: flex; align-items: center; gap: 10px;
    white-space: nowrap;
  }
  .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

  /* ──────────────────────────────────────────
     MOBILE NAV DRAWER
  ────────────────────────────────────────── */
  .mobile-nav {
    position: fixed; top: 0; right: -100%; bottom: 0;
    width: 280px; background: var(--white);
    z-index: 1100; padding: 80px 28px 28px;
    box-shadow: -10px 0 40px var(--shadow-deep);
    transition: right 0.35s cubic-bezier(0.4,0,0.2,1);
    display: flex; flex-direction: column; gap: 8px;
    border-right: none; border-left: 1px solid var(--sand);
  }
  .mobile-nav.open { right: 0; }
  .mobile-nav a {
    display: block; padding: 14px 18px;
    color: var(--text-mid); font-size: 15px; font-weight: 600;
    text-decoration: none; border-radius: 12px;
    transition: all 0.2s ease;
  }
  .mobile-nav a:hover { background: var(--beige); color: var(--bark); }
  .mobile-overlay {
    position: fixed; inset: 0; background: rgba(78,46,35,0.4);
    z-index: 1099; opacity: 0; pointer-events: none;
    transition: opacity 0.3s ease;
  }
  .mobile-overlay.open { opacity: 1; pointer-events: all; }

  /* ──────────────────────────────────────────
     RESPONSIVE
  ────────────────────────────────────────── */
  @media (max-width: 1100px) {
    .cat-grid { grid-template-columns: repeat(2, 1fr); }
    .products-grid { grid-template-columns: repeat(2, 1fr); }
    .footer-inner { grid-template-columns: 1fr 1fr; gap: 32px; }
    .hero { grid-template-columns: 1fr; min-height: auto; padding: 40px 24px; gap: 40px; }
    .hero-visual { height: 380px; }
    .hero-badge-side { display: none; }
    .hero-float-card.card-1 { right: 12px; }
    .hero-float-card.card-2 { left: 12px; }
  }

  @media (max-width: 768px) {
    nav, .btn-shop { display: none; }
    .hamburger { display: flex; }
    .hero { padding: 32px 20px; }
    .hero-visual { height: 300px; }
    .hero-stats { gap: 20px; }
    .hero-float-card { display: none; }
    .cat-grid { grid-template-columns: repeat(2, 1fr); gap: 14px; }
    .products-grid { grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .reviews-grid { grid-template-columns: 1fr; }
    .instagram-grid { grid-template-columns: repeat(3, 1fr); }
    .features-inner { grid-template-columns: repeat(2, 1fr); gap: 20px; }
    .offer-inner { flex-direction: column; text-align: center; padding: 32px 24px; }
    .offer-disc { font-size: 48px; }
    .about-inner { grid-template-columns: 1fr; gap: 40px; }
    .about-imgs { height: 360px; }
    .nl-box { padding: 36px 24px; }
    .nl-form { flex-direction: column; }
    .footer-inner { grid-template-columns: 1fr; }
    .modal { grid-template-columns: 1fr; gap: 24px; padding: 24px; }
    .modal-img { aspect-ratio: 16/9; }
    .hero-btns { flex-direction: column; }
    .btn-primary, .btn-secondary { justify-content: center; }
  }

  @media (max-width: 480px) {
    .cat-grid { gap: 10px; }
    .cat-name { font-size: 15px; }
    .instagram-grid { grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .features-inner { grid-template-columns: 1fr; }
  }

  /* Fade-in on scroll */
  .fade-in { opacity: 0; transform: translateY(24px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .fade-in.visible { opacity: 1; transform: translateY(0); }
</style>
</head>
<body>

<!-- ANNOUNCEMENT BAR -->
<div class="announce-bar">
  <span>🎀 عرض خاص: خصم ٣٠٪ على جميع أطقم السرير هذا الأسبوع | شحن مجاني للطلبات أكثر من ٣٠٠ جنيه 🚚</span>
</div>

<!-- HEADER -->
<header>
  <div class="nav-inner">
    <a href="#" class="logo">
      <div class="logo-icon">🌸</div>
      <div class="logo-text">
        <span class="logo-ar">ماما أوزي</span>
        <span class="logo-en">Mama Oozi</span>
      </div>
    </a>

    <nav>
      <a href="#" class="active">الرئيسية</a>
      <a href="#categories">الأقسام</a>
      <a href="#products">المنتجات</a>
      <a href="#offers">العروض</a>
      <a href="#about">عن ماما أوزي</a>
      <a href="#contact">تواصل معنا</a>
    </nav>

    <div class="nav-actions">
      <button class="icon-btn" title="بحث">🔍</button>
      <button class="icon-btn" title="المفضلة">🤍</button>
      <button class="icon-btn" title="السلة" onclick="showToast('🛒 سلة المشتريات')">
        🛒
        <span class="cart-badge" id="cartBadge">0</span>
      </button>
      <button class="btn-shop" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">تسوقي الآن</button>
      <div class="hamburger" onclick="toggleMenu()">
        <span></span><span></span><span></span>
      </div>
    </div>
  </div>
</header>

<!-- MOBILE NAV -->
<div class="mobile-overlay" id="mobileOverlay" onclick="toggleMenu()"></div>
<div class="mobile-nav" id="mobileNav">
  <a href="#" onclick="toggleMenu()">🏠 الرئيسية</a>
  <a href="#categories" onclick="toggleMenu()">📦 الأقسام</a>
  <a href="#products" onclick="toggleMenu()">🛍️ المنتجات</a>
  <a href="#offers" onclick="toggleMenu()">🎁 العروض</a>
  <a href="#about" onclick="toggleMenu()">💝 عن ماما أوزي</a>
  <a href="#contact" onclick="toggleMenu()">📞 تواصل معنا</a>
</div>

<!-- HERO -->
<section class="hero">
  <div class="hero-content">
    <div class="hero-badge">✦ الجودة المصرية الأصيلة</div>
    <h1>
      راحة <span class="highlight">بيتك</span><br>
      تبدأ من هنا
    </h1>
    <p class="hero-sub">ملايات ناعمة، بطاطين دافئة، ولحافات فاخرة – كل ما يحتاجه بيتك من دفا وأناقة بين يديكِ</p>
    <div class="hero-btns">
      <button class="btn-primary" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">
        🛍️ تسوقي الآن
      </button>
      <button class="btn-secondary" onclick="document.getElementById('categories').scrollIntoView({behavior:'smooth'})">
        استعرضي الكولكشن
      </button>
    </div>
    <div class="hero-stats">
      <div class="stat">
        <span class="stat-num">+١٢K</span>
        <span class="stat-label">عميلة سعيدة</span>
      </div>
      <div class="stat">
        <span class="stat-num">٤.٩★</span>
        <span class="stat-label">متوسط التقييم</span>
      </div>
      <div class="stat">
        <span class="stat-num">٥+</span>
        <span class="stat-label">سنوات خبرة</span>
      </div>
    </div>
  </div>

  <div class="hero-visual">
    <div class="hero-main-img">
      <img src="https://images.unsplash.com/photo-1631049307264-da0ec9d70304?w=800&q=80" alt="غرفة نوم أنيقة مع ملايات ماما أوزي" loading="lazy">
      <div class="hero-img-overlay"></div>
    </div>
    <div class="hero-float-card card-1">
      <div class="float-icon">⭐</div>
      <div class="float-info">
        <span class="float-title">٤.٩/٥ تقييم</span>
        <span class="float-sub">+١٢,٠٠٠ عميلة</span>
      </div>
    </div>
    <div class="hero-float-card card-2">
      <div class="float-icon">🚚</div>
      <div class="float-info">
        <span class="float-title">توصيل سريع</span>
        <span class="float-sub">لجميع أنحاء مصر</span>
      </div>
    </div>
    <div class="hero-badge-side">
      <span class="badge-inner">جودة<br>ممتازة<br>💯</span>
    </div>
  </div>
</section>

<!-- CATEGORIES -->
<section class="categories" id="categories">
  <div class="categories-inner">
    <div class="section-header fade-in">
      <span class="section-tag">الأقسام</span>
      <h2 class="section-title">اكتشفي <span class="accent">كولكشن ماما أوزي</span></h2>
      <p class="section-desc">كل ما تحتاجيه لغرفة نوم أحلامك في مكان واحد</p>
      <div class="divider"></div>
    </div>

    <div class="cat-grid fade-in">
      <a href="#" class="cat-card cat-1">
        <div class="cat-bg">🛏️</div>
        <div class="cat-gradient"></div>
        <div class="cat-info">
          <div class="cat-name">ملايات</div>
          <div class="cat-count">+٤٠ منتج</div>
        </div>
        <div class="cat-arrow">↗</div>
      </a>
      <a href="#" class="cat-card cat-2">
        <div class="cat-bg">🧣</div>
        <div class="cat-gradient"></div>
        <div class="cat-info">
          <div class="cat-name">بطاطين</div>
          <div class="cat-count">+٢٥ منتج</div>
        </div>
        <div class="cat-arrow">↗</div>
      </a>
      <a href="#" class="cat-card cat-3">
        <div class="cat-bg">🌙</div>
        <div class="cat-gradient"></div>
        <div class="cat-info">
          <div class="cat-name">لحاف فيبر</div>
          <div class="cat-count">+١٨ منتج</div>
        </div>
        <div class="cat-arrow">↗</div>
      </a>
      <a href="#" class="cat-card cat-4">
        <div class="cat-bg">✨</div>
        <div class="cat-gradient"></div>
        <div class="cat-info">
          <div class="cat-name">أطقم كاملة</div>
          <div class="cat-count">+٣٠ طقم</div>
        </div>
        <div class="cat-arrow">↗</div>
      </a>
    </div>
  </div>
</section>

<!-- OFFER BANNER -->
<section class="offer-banner" id="offers">
  <div class="offer-inner fade-in">
    <div class="offer-text">
      <div class="offer-tag">🔥 عرض محدود</div>
      <h3 class="offer-h">طقم غرفة النوم الملكي<br>بسعر لا يُقاوَم!</h3>
      <p class="offer-sub">ملاية + غطاء لحاف + ٢ كيس وسادة – كوتن ١٠٠٪ ناعم جداً</p>
    </div>
    <div class="offer-price">
      <div class="offer-disc"><span>%</span>٣٠</div>
      <div class="offer-label">خصم على الأطقم الكاملة</div>
    </div>
    <button class="btn-offer" onclick="openModal(products[3])">اشتري دلوقتي 🛍️</button>
  </div>
</section>

<!-- PRODUCTS -->
<section class="products" id="products">
  <div class="products-inner">
    <div class="section-header fade-in">
      <span class="section-tag">المنتجات المميزة</span>
      <h2 class="section-title">الأكثر <span class="accent">مبيعاً</span> هذا الأسبوع</h2>
      <p class="section-desc">منتجات مختارة بعناية لتناسب كل ذوق وكل ميزانية</p>
      <div class="divider"></div>
    </div>
    <div class="products-grid fade-in" id="productsGrid"></div>
  </div>
</section>

<!-- FEATURES STRIP -->
<div class="features-strip">
  <div class="features-inner">
    <div class="feature-item">
      <div class="feature-icon">🌿</div>
      <div class="feature-text">
        <div class="feature-title">خامات طبيعية ١٠٠٪</div>
        <div class="feature-sub">كوتن مصري أصيل</div>
      </div>
    </div>
    <div class="feature-item">
      <div class="feature-icon">🚚</div>
      <div class="feature-text">
        <div class="feature-title">توصيل لكل مصر</div>
        <div class="feature-sub">خلال ٢–٤ أيام عمل</div>
      </div>
    </div>
    <div class="feature-item">
      <div class="feature-icon">🔄</div>
      <div class="feature-text">
        <div class="feature-title">إرجاع مجاني</div>
        <div class="feature-sub">خلال ١٤ يوم</div>
      </div>
    </div>
    <div class="feature-item">
      <div class="feature-icon">🛡️</div>
      <div class="feature-text">
        <div class="feature-title">ضمان الجودة</div>
        <div class="feature-sub">رضاكِ أهم شيء</div>
      </div>
    </div>
  </div>
</div>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="about-inner">
    <div class="about-imgs fade-in">
      <div class="about-img-main">
        <img src="https://images.unsplash.com/photo-1586023492125-27b2c045efd7?w=600&q=80" alt="غرفة نوم دافئة" loading="lazy">
      </div>
      <div class="about-img-accent">
        <img src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?w=500&q=80" alt="تفاصيل الملايات" loading="lazy">
      </div>
      <div class="about-float">
        <div class="float-num">٢٠١٩</div>
        <div class="float-lbl">منذ</div>
      </div>
    </div>

    <div class="about-content fade-in">
      <div class="section-header" style="text-align:right">
        <span class="section-tag">عن ماما أوزي</span>
        <h2 class="section-title">قصة <span class="accent">دفا وحنية</span></h2>
        <div class="divider" style="margin:16px 0 0"></div>
      </div>
      <div class="about-body">
        <p>ماما أوزي بدأت من حلم بسيط: إن كل بيت يستاهل يبقى دافي وأنيق. من قلب مصر، جمعنا أجمل الخامات وأناقة التصميم عشان نقدم لكِ منتجات تحسي بيها بالراحة الحقيقية.</p>
        <p>بنؤمن إن راحة البيت مش رفاهية – هي ضرورة. عشان كده كل منتج بيعدي من أيادي خبراء الجودة عندنا قبل ما يوصلك.</p>
        <p>من الملايات الناعمة للبطاطين الدافية، ماما أوزي هي رفيقتك في كل لحظة راحة.</p>
      </div>
      <div class="about-values">
        <span class="about-value">جودة مضمونة</span>
        <span class="about-value">خامات طبيعية</span>
        <span class="about-value">صنع بحب</span>
        <span class="about-value">أسعار منافسة</span>
        <span class="about-value">خدمة مميزة</span>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="testimonials">
  <div class="testimonials-inner">
    <div class="section-header fade-in">
      <span class="section-tag">آراء عملائنا</span>
      <h2 class="section-title">بتحبونا <span class="accent">ونحبكم أكتر</span> 💝</h2>
      <p class="section-desc">+١٢,٠٠٠ عائلة مصرية وثقت في ماما أوزي</p>
      <div class="divider"></div>
    </div>
    <div class="reviews-grid fade-in">
      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">الملايات خامتها ناعمة جداً ومش بتتكوم. اشتريت ٣ أطقم واحسست فعلاً إن النوم بقى أحسن. شكراً ماما أوزي!</p>
        <div class="review-author">
          <div class="author-avatar">ن</div>
          <div>
            <div class="author-name">نيرمين محمود</div>
            <div class="author-location">القاهرة – الزمالك</div>
          </div>
          <div class="verified-badge">مشترية موثقة</div>
        </div>
      </div>
      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">اللحاف فيبر ده غير حياتي بالكامل! دافي جداً في الشتا ومش تقيل. والتوصيل وصل في يومين بس. تجربة ممتازة!</p>
        <div class="review-author">
          <div class="author-avatar">س</div>
          <div>
            <div class="author-name">سارة خالد</div>
            <div class="author-location">الإسكندرية</div>
          </div>
          <div class="verified-badge">مشترية موثقة</div>
        </div>
      </div>
      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">البطانية المصنفرة أحلى هدية اشتريتها لأمي! هي بسيطة قال ما كانتش متوقعة الجودة دي بالسعر ده. هشتري تاني وتالت!</p>
        <div class="review-author">
          <div class="author-avatar">م</div>
          <div>
            <div class="author-name">مريم إبراهيم</div>
            <div class="author-location">المنصورة</div>
          </div>
          <div class="verified-badge">مشترية موثقة</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- INSTAGRAM SECTION -->
<section class="instagram" style="padding-top:80px">
  <div class="instagram-inner">
    <div class="section-header fade-in">
      <span class="section-tag">تابعونا</span>
      <h2 class="section-title">@mama_oozi على <span class="accent">انستجرام</span> 📸</h2>
      <p class="section-desc">شاركينا صور بيتك الجميل وهاشتاق #ماما_أوزي</p>
      <div class="divider"></div>
    </div>
    <div class="instagram-grid fade-in">
      <div class="insta-item">
        <img src="https://images.unsplash.com/photo-1616594039964-ae9021a400a0?w=300&q=75" alt="" loading="lazy">
        <div class="insta-overlay">❤️</div>
      </div>
      <div class="insta-item">
        <img src="https://images.unsplash.com/photo-1540518614846-7eded433c457?w=300&q=75" alt="" loading="lazy">
        <div class="insta-overlay">❤️</div>
      </div>
      <div class="insta-item">
        <img src="https://images.unsplash.com/photo-1567016526105-22da7c13161a?w=300&q=75" alt="" loading="lazy">
        <div class="insta-overlay">❤️</div>
      </div>
      <div class="insta-item">
        <img src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?w=300&q=75" alt="" loading="lazy">
        <div class="insta-overlay">❤️</div>
      </div>
      <div class="insta-item">
        <img src="https://images.unsplash.com/photo-1493663284031-b7e3aefcae8e?w=300&q=75" alt="" loading="lazy">
        <div class="insta-overlay">❤️</div>
      </div>
      <div class="insta-item">
        <img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?w=300&q=75" alt="" loading="lazy">
        <div class="insta-overlay">❤️</div>
      </div>
    </div>
  </div>
</section>

<!-- NEWSLETTER -->
<section class="newsletter" style="padding-top:80px">
  <div class="newsletter-inner">
    <div class="nl-box fade-in">
      <h3 class="nl-title">💌 اشتركي في نشرتنا</h3>
      <p class="nl-sub">وصلي أول بأول بأحدث الكولكشنات والعروض الحصرية</p>
      <div class="nl-form">
        <input type="email" class="nl-input" placeholder="بريدك الإلكتروني...">
        <button class="btn-nl" onclick="showToast('✅ تم الاشتراك بنجاح!')">اشتركي</button>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer id="contact">
  <div class="footer-inner">
    <div class="footer-brand">
      <div class="footer-logo">
        <div class="footer-logo-icon">🌸</div>
        <span class="footer-logo-ar">ماما أوزي</span>
      </div>
      <p class="footer-desc">براند مصري متخصص في مفروشات النوم الفاخرة. نؤمن إن راحة بيتك تبدأ من تفاصيل صغيرة كتير...</p>
      <div class="social-links">
        <a class="social-btn" href="#" title="فيسبوك">📘</a>
        <a class="social-btn" href="#" title="انستجرام">📷</a>
        <a class="social-btn" href="#" title="تيك توك">🎵</a>
        <a class="social-btn" href="https://wa.me/201000000000" title="واتساب">💬</a>
      </div>
    </div>

    <div class="footer-col">
      <h4>روابط سريعة</h4>
      <ul>
        <li><a href="#">الرئيسية</a></li>
        <li><a href="#categories">الأقسام</a></li>
        <li><a href="#products">المنتجات</a></li>
        <li><a href="#offers">العروض</a></li>
        <li><a href="#about">عن ماما أوزي</a></li>
      </ul>
    </div>

    <div class="footer-col">
      <h4>خدمة العملاء</h4>
      <ul>
        <li><a href="#">سياسة الإرجاع</a></li>
        <li><a href="#">تتبع الطلب</a></li>
        <li><a href="#">الأسئلة الشائعة</a></li>
        <li><a href="#">شروط الاستخدام</a></li>
        <li><a href="#">سياسة الخصوصية</a></li>
      </ul>
    </div>

    <div class="footer-col">
      <h4>تواصلي معنا</h4>
      <div class="footer-contact-item">
        <span class="footer-contact-icon">📞</span>
        <span>01000-000-000</span>
      </div>
      <div class="footer-contact-item">
        <span class="footer-contact-icon">📧</span>
        <span>hello@mamaoozi.com</span>
      </div>
      <div class="footer-contact-item">
        <span class="footer-contact-icon">📍</span>
        <span>القاهرة، جمهورية مصر العربية</span>
      </div>
      <div class="footer-contact-item">
        <span class="footer-contact-icon">⏰</span>
        <span>السبت – الخميس، ١٠ص – ١٠م</span>
      </div>
    </div>
  </div>
  <div class="footer-bottom">
    <span class="footer-copy">© ٢٠٢٤ ماما أوزي | جميع الحقوق محفوظة 💝</span>
    <div class="payment-methods">
      <span class="payment-badge">Visa</span>
      <span class="payment-badge">Mastercard</span>
      <span class="payment-badge">Fawry</span>
      <span class="payment-badge">Cash</span>
    </div>
  </div>
</footer>

<!-- WHATSAPP FLOAT -->
<a class="whatsapp-float" href="https://wa.me/201000000000?text=مرحباً! أريد الاستفسار عن منتجات ماما أوزي 🌸" target="_blank">
  <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
  </svg>
  <span class="wa-tooltip">تكلمينا على واتساب 💬</span>
</a>

<!-- TOAST -->
<div class="toast" id="toast">
  <span id="toastMsg">✅ تمت الإضافة!</span>
</div>

<!-- PRODUCT MODAL -->
<div class="modal-overlay" id="modalOverlay" onclick="closeModal(event)">
  <div class="modal" id="modal">
    <button class="modal-close" onclick="closeModalDirect()">✕</button>
    <div class="modal-img">
      <img id="modalImg" src="" alt="">
    </div>
    <div class="modal-info">
      <div class="modal-tag" id="modalTag"></div>
      <div class="modal-name" id="modalName"></div>
      <div class="modal-price" id="modalPrice"></div>
      <p class="modal-desc" id="modalDesc"></p>
      <div class="modal-label">الحجم:</div>
      <div class="size-options">
        <button class="size-btn active" onclick="selectSize(this)">مقاس ١</button>
        <button class="size-btn" onclick="selectSize(this)">مقاس ٢</button>
        <button class="size-btn" onclick="selectSize(this)">مقاس ٣</button>
        <button class="size-btn" onclick="selectSize(this)">مقاس ٤</button>
      </div>
      <div class="modal-label">اللون:</div>
      <div class="modal-colors" id="modalColors"></div>
      <div class="modal-feats" id="modalFeats"></div>
      <button class="modal-add" onclick="addToCart()">
        🛍️ أضيفي للسلة
      </button>
    </div>
  </div>
</div>

<script>
// ── DATA ──────────────────────────────────────────────────────────────────────
const products = [
  {
    id: 1,
    name: "طقم ملايات سكاي لوكس",
    category: "ملايات",
    price: "٣٤٩ جنيه",
    oldPrice: "٤٩٩ جنيه",
    badge: "جديد",
    badgeType: "new",
    image: "https://images.unsplash.com/photo-1631049307264-da0ec9d70304?w=600&q=80",
    desc: "طقم ملايات سكاي لوكس مصنوع من أجود أنواع القطن المصري ١٠٠٪. ناعم جداً على الجلد ومثالي لنوم هادئ ومريح طوال الليل.",
    colors: ["#F0D5CC","#E8D5B0","#D5E0D5","#C5D5E0"],
    feats: ["كوتن ١٠٠٪", "مقاوم للتجعد", "سهل الغسيل", "ألوان ثابتة"],
    rating: "٤.٩",
    reviews: "٢٣٤"
  },
  {
    id: 2,
    name: "بطانية مصنفرة بريميوم",
    category: "بطاطين",
    price: "٢٤٩ جنيه",
    oldPrice: "٣٥٩ جنيه",
    badge: "خصم ٣٠٪",
    badgeType: "sale",
    image: "https://images.unsplash.com/photo-1540518614846-7eded433c457?w=600&q=80",
    desc: "بطانية مصنفرة فائقة النعومة توفر دفاً لا مثيل له في الشتا. خفيفة الوزن ومريحة جداً، متوفرة بألوان متعددة.",
    colors: ["#E8C5A8","#C5D5E0","#E0C5D5","#C5E0C5"],
    feats: ["ناعمة جداً", "دافية", "خفيفة الوزن", "سهلة العناية"],
    rating: "٤.٨",
    reviews: "١٨٧"
  },
  {
    id: 3,
    name: "لحاف فيبر ٦ كيلو",
    category: "لحاف فيبر",
    price: "٤٩٩ جنيه",
    oldPrice: "٦٩٩ جنيه",
    badge: "الأكثر مبيعاً",
    badgeType: "",
    image: "https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?w=600&q=80",
    desc: "لحاف فيبر ٦ كيلو مثالي لفصل الشتا. حشو فيبر صحي عالي الجودة يوفر دفاً استثنائياً مع خفة مميزة.",
    colors: ["#FFFCF8","#F0D5CC","#E8D5B0","#D5E0D5"],
    feats: ["حشو فيبر صحي", "مضاد للبكتيريا", "دافي جداً", "قابل للغسيل"],
    rating: "٥.٠",
    reviews: "٣٤٥"
  },
  {
    id: 4,
    name: "طقم غرفة ملكي كامل",
    category: "أطقم كاملة",
    price: "٧٩٩ جنيه",
    oldPrice: "١,١٩٩ جنيه",
    badge: "خصم ٣٠٪",
    badgeType: "sale",
    image: "https://images.unsplash.com/photo-1556909114-f6e7ad7d3136?w=600&q=80",
    desc: "طقم غرفة نوم ملكي كامل يشمل: ملاية سفلية + غطاء لحاف + ٢ كيس وسادة + ٢ كيس وسادة صغير. الكل من القطن المصري الفاخر.",
    colors: ["#F0D5CC","#E8D5B0","#D5D5E4","#D4C0A8"],
    feats: ["طقم كامل ٥ قطع", "قطن مصري", "ألوان متعددة", "بوكس مميز"],
    rating: "٤.٩",
    reviews: "٥٦٧"
  },
  {
    id: 5,
    name: "ملاية كوتن بييج أنيقة",
    category: "ملايات",
    price: "١٩٩ جنيه",
    oldPrice: "",
    badge: "جديد",
    badgeType: "new",
    image: "https://images.unsplash.com/photo-1493663284031-b7e3aefcae8e?w=600&q=80",
    desc: "ملاية فردية من القطن المنسوج بعناية، لون بييج دافئ يناسب كل ديكور. نعومة استثنائية لا تتأثر بالغسيل.",
    colors: ["#E8C5A8","#C5D5E0","#D5E0D5","#E0E0C5"],
    feats: ["كوتن ناعم", "لون ثابت", "سهل الكي", "متين"],
    rating: "٤.٧",
    reviews: "٩٣"
  },
  {
    id: 6,
    name: "بطانية صوف ماكسي دافئة",
    category: "بطاطين",
    price: "٣٤٩ جنيه",
    oldPrice: "٤٤٩ جنيه",
    badge: "عرض",
    badgeType: "sale",
    image: "https://images.unsplash.com/photo-1567016526105-22da7c13161a?w=600&q=80",
    desc: "بطانية صوف ماكسي بحجم كبير مثالي للعائلة. دفا لا مثيل له في أشد الليالي برودة، ونعومة تحسيها من أول لمسة.",
    colors: ["#C5D5E0","#E8C5A8","#D5D5E4","#C5E0C5"],
    feats: ["حجم ماكسي", "صوف فاخر", "دافية جداً", "مثالية للشتا"],
    rating: "٤.٨",
    reviews: "١٥٦"
  },
  {
    id: 7,
    name: "غطاء لحاف مطرز روز",
    category: "ملايات",
    price: "٢٧٩ جنيه",
    oldPrice: "٣٤٩ جنيه",
    badge: "",
    badgeType: "",
    image: "https://images.unsplash.com/photo-1616594039964-ae9021a400a0?w=600&q=80",
    desc: "غطاء لحاف مطرز بتصميم الورود الأنيقة. مصنوع من القطن المصري الفاخر بتطريز دقيق يضفي رونقاً خاصاً على غرفة نومك.",
    colors: ["#F0D5CC","#E8E8D0","#D5D5E4","#FFFCF8"],
    feats: ["تطريز يدوي", "كوتن مصري", "تصميم فريد", "عمر طويل"],
    rating: "٤.٩",
    reviews: "٢١٢"
  },
  {
    id: 8,
    name: "طقم فندقي لوكشري",
    category: "أطقم كاملة",
    price: "٩٩٩ جنيه",
    oldPrice: "١,٣٩٩ جنيه",
    badge: "بريميوم",
    badgeType: "",
    image: "https://images.unsplash.com/photo-1618773928121-c32242e63f39?w=600&q=80",
    desc: "طقم فندقي بريميوم يحول غرفة نومك لجناح فندقي فاخر. خامات هوتيل الدرجة الأولى بالسعر اللي يناسبك.",
    colors: ["#FFFCF8","#E8C5A8","#C5D5E0","#D5D5E4"],
    feats: ["جودة فندقية", "٦ قطع", "كوتن إيجبشن", "هدية مثالية"],
    rating: "٥.٠",
    reviews: "٤٣٤"
  }
];

// ── RENDER PRODUCTS ───────────────────────────────────────────────────────────
let cartCount = 0;

function renderProducts() {
  const grid = document.getElementById('productsGrid');
  grid.innerHTML = products.map(p => `
    <div class="product-card" onclick="openModal(${JSON.stringify(p).replace(/"/g, '&quot;')})">
      <div class="product-img-wrap">
        <img src="${p.image}" alt="${p.name}" loading="lazy">
        ${p.badge ? `<div class="product-badge ${p.badgeType}">${p.badge}</div>` : ''}
        <div class="product-actions" onclick="event.stopPropagation()">
          <button class="action-btn add" onclick="addToCartFromCard(event)">أضيفي للسلة 🛍️</button>
          <button class="wishlist-btn" onclick="wishlist(event)">🤍</button>
        </div>
      </div>
      <div class="product-info">
        <div class="product-category">${p.category}</div>
        <div class="product-name">${p.name}</div>
        <div class="product-rating">
          <span class="stars">★★★★★</span>
          <span class="rating-count">(${p.reviews})</span>
        </div>
        <div class="product-price">
          <span class="price-new">${p.price}</span>
          ${p.oldPrice ? `<span class="price-old">${p.oldPrice}</span>` : ''}
        </div>
        <div class="product-colors">
          ${p.colors.map(c => `<div class="color-dot ${c === p.colors[0] ? 'active' : ''}" style="background:${c}" onclick="event.stopPropagation();selectColor(this)"></div>`).join('')}
        </div>
      </div>
    </div>
  `).join('');
}

// ── MODAL ─────────────────────────────────────────────────────────────────────
function openModal(p) {
  document.getElementById('modalImg').src = p.image;
  document.getElementById('modalTag').textContent = p.category;
  document.getElementById('modalName').textContent = p.name;
  document.getElementById('modalPrice').textContent = p.price;
  document.getElementById('modalDesc').textContent = p.desc;
  document.getElementById('modalColors').innerHTML = p.colors.map((c,i) =>
    `<div class="modal-color-btn ${i===0?'active':''}" style="background:${c}" onclick="selectModalColor(this)"></div>`
  ).join('');
  document.getElementById('modalFeats').innerHTML = p.feats.map(f =>
    `<span class="modal-feat">✓ ${f}</span>`
  ).join('');
  document.getElementById('modalOverlay').classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeModal(e) {
  if (e.target === document.getElementById('modalOverlay')) closeModalDirect();
}
function closeModalDirect() {
  document.getElementById('modalOverlay').classList.remove('open');
  document.body.style.overflow = '';
}

function selectSize(btn) {
  document.querySelectorAll('.size-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
}
function selectColor(dot) {
  dot.closest('.product-colors').querySelectorAll('.color-dot').forEach(d => d.classList.remove('active'));
  dot.classList.add('active');
}
function selectModalColor(dot) {
  document.querySelectorAll('.modal-color-btn').forEach(d => d.classList.remove('active'));
  dot.classList.add('active');
}

function addToCart() {
  cartCount++;
  document.getElementById('cartBadge').textContent = cartCount;
  closeModalDirect();
  showToast('✅ تمت الإضافة للسلة بنجاح!');
}
function addToCartFromCard(e) {
  e.stopPropagation();
  cartCount++;
  document.getElementById('cartBadge').textContent = cartCount;
  showToast('✅ تمت الإضافة للسلة!');
}
function wishlist(e) {
  e.stopPropagation();
  e.target.textContent = '❤️';
  showToast('❤️ تمت الإضافة للمفضلة!');
}

// ── TOAST ─────────────────────────────────────────────────────────────────────
let toastTimer;
function showToast(msg) {
  const t = document.getElementById('toast');
  document.getElementById('toastMsg').textContent = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 3000);
}

// ── MOBILE MENU ───────────────────────────────────────────────────────────────
function toggleMenu() {
  document.getElementById('mobileNav').classList.toggle('open');
  document.getElementById('mobileOverlay').classList.toggle('open');
}

// ── SCROLL REVEAL ─────────────────────────────────────────────────────────────
function revealOnScroll() {
  document.querySelectorAll('.fade-in').forEach(el => {
    if (el.getBoundingClientRect().top < window.innerHeight - 80) {
      el.classList.add('visible');
    }
  });
}
window.addEventListener('scroll', revealOnScroll, { passive: true });

// ── INIT ──────────────────────────────────────────────────────────────────────
renderProducts();
revealOnScroll();
</script>
</body>
</html>
