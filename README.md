<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>English Club — Modern UI</title>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@300;400;600;700;800&display=swap" rel="stylesheet">
  <style>
    /*
      ====================================
      1. DESIGN TOKENS & BASE STYLES
      ====================================
    */
    :root{
      /* NEW TARGET COLORS (Elderly Care Inspired: Deep Navy/Teal with Soft Orange/Gold) */
      --bg: #FAFAFA; /* Light, slightly off-white background */
      --card: #FFFFFF; /* Pure white cards */
      --muted: #6B778C; /* Softer, slightly brownish gray for muted text */
      --primaryA: #0A3358; /* Deep Teal/Navy - Main Text & Dark Backgrounds */
      --primaryB: #FFB84D; /* Soft Orange/Gold - Accent Color */
      --accent-blue: #D69E2E; /* Darker gold for accents */
      --glass: rgba(255,255,255,0.9); /* Opaque glass for premium feel */
      --shadow-soft: 0 8px 25px rgba(10,51,88,0.06), 0 1px 6px rgba(10,51,88,0.08); /* Soft, deep shadow */
      --shadow-nav: 0 4px 15px rgba(10,51,88,0.1);
      --border-radius: 16px; /* Increased rounding for a softer look */

      /* NEW: Gradient Definitions */
      /* Subtle light gradient for the main page background */
      --bg-gradient: linear-gradient(180deg, #FAFAFA 0%, #F5F7FB 100%); 
      /* Radial gradient for the moving circles/droplets */
      --circle-gradient: radial-gradient(circle at 30% 30%, rgba(255, 184, 77, 0.6) 0%, rgba(10, 51, 88, 0.4) 70%, transparent 100%); 
    }
    *{box-sizing:border-box}
    /* NOTE: body background is removed here and applied to ::before for z-indexing/fixed effect */
    body{font-family:'Be Vietnam Pro',sans-serif;margin:0;color:var(--primaryA);-webkit-font-smoothing:antialiased;line-height:1.7;} 
    h1{font-weight:800;letter-spacing:-1.8px;font-size:62px; line-height:1.1;} 
    h2{font-weight:800;letter-spacing:-0.5px;font-size:36px; margin-bottom: 24px;}
    h3{font-weight:700;}
    .transition-smooth{transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);}
    
    /* ----------------------------------
    -- Moving Background (Now a Gradient) --
    ---------------------------------- */
    .moving-background {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: -1;
        overflow: hidden;
    }

    /* Background Gradient Layer (Fixed to the viewport) */
    .moving-background::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: var(--bg-gradient); /* APPLIED GRADIENT HERE */
        filter: none;
        z-index: -2; 
    }

    /* Droplet Circles (Now Gradient) */
    .circle {
        position: absolute;
        display: block;
        list-style: none;
        width: 20px;
        height: 20px;
        /* Use the new gradient fill */
        background: var(--circle-gradient); 
        border: none; /* Removed border */
        
        animation: animate-circles 40s cubic-bezier(0.25, 0.46, 0.45, 0.94) infinite; 
        bottom: -150px;
        border-radius: 50%;
        opacity: 0.3; /* Adjusted opacity to show gradient better */
    }

    /* Glow/Blend layer for the droplets */
    .circle::after {
        content: '';
        position: absolute;
        top: 50%;
        left: 50%;
        width: 100%;
        height: 100%;
        /* Enhanced gold/navy glow */
        box-shadow: 
            0 0 15px 5px rgba(255, 184, 77, 0.5),
            0 0 30px 10px rgba(10, 51, 88, 0.3); 
            
        mix-blend-mode: soft-light; /* Use soft-light for dramatic blending */
        
        transform: translate(-50%, -50%);
        border-radius: 50%;
        background: transparent; /* No need for background here, let the shadow define the glow */
    }

    /* Assign different sizes, delays, and positions for variance (Circles 1-20) - RETAINED */
    .circle:nth-child(1) { left: 25%; width: 80px; height: 80px; animation-delay: 0s; animation-duration: 18s; }
    .circle:nth-child(2) { left: 10%; width: 20px; height: 20px; animation-delay: 2s; animation-duration: 20s; }
    .circle:nth-child(3) { left: 70%; width: 20px; height: 20px; animation-delay: 4s; animation-duration: 15s; }
    .circle:nth-child(4) { left: 40%; width: 60px; height: 60px; animation-delay: 0s; animation-duration: 24s; }
    .circle:nth-child(5) { left: 65%; width: 30px; height: 30px; animation-delay: 5s; animation-duration: 12s; }
    .circle:nth-child(6) { left: 75%; width: 110px; height: 110px; animation-delay: 3s; animation-duration: 25s; }
    .circle:nth-child(7) { left: 35%; width: 150px; height: 150px; animation-delay: 7s; animation-duration: 30s; }
    .circle:nth-child(8) { left: 50%; width: 25px; height: 25px; animation-delay: 15s; animation-duration: 15s; }
    .circle:nth-child(9) { left: 20%; width: 15px; height: 15px; animation-delay: 2s; animation-duration: 35s; }
    .circle:nth-child(10) { left: 85%; width: 150px; height: 150px; animation-delay: 11s; animation-duration: 11s; }
    .circle:nth-child(11) { left: 5%; width: 40px; height: 40px; animation-delay: 1s; animation-duration: 22s; }
    .circle:nth-child(12) { left: 90%; width: 70px; height: 70px; animation-delay: 6s; animation-duration: 14s; }
    .circle:nth-child(13) { left: 15%; width: 100px; height: 100px; animation-delay: 8s; animation-duration: 28s; }
    .circle:nth-child(14) { left: 55%; width: 20px; height: 20px; animation-delay: 10s; animation-duration: 16s; }
    .circle:nth-child(15) { left: 80%; width: 50px; height: 50px; animation-delay: 1s; animation-duration: 30s; }
    .circle:nth-child(16) { left: 30%; width: 90px; height: 90px; animation-delay: 9s; animation-duration: 13s; }
    .circle:nth-child(17) { left: 60%; width: 10px; height: 10px; animation-delay: 4s; animation-duration: 17s; }
    .circle:nth-child(18) { left: 50%; width: 120px; height: 120px; animation-delay: 2s; animation-duration: 21s; }
    .circle:nth-child(19) { left: 10%; width: 35px; height: 35px; animation-delay: 13s; animation-duration: 26s; }
    .circle:nth-child(20) { left: 95%; width: 60px; height: 60px; animation-delay: 7s; animation-duration: 19s; }

    @keyframes animate-circles {
        0% { transform: translateY(0) rotate(0deg); opacity: 0.8; border-radius: 50%; }
        100% { transform: translateY(-1000px) rotate(720deg); opacity: 0; border-radius: 20%; }
    }
    
    /* ----------------------------------
    -- Other Animations (Retained) --
    ---------------------------------- */
    
    @keyframes text-grow {
        from { opacity: 0; max-height: 0; }
        to { opacity: 1; max-height: 200px; }
    }
    
    .animated-heading {
      overflow: hidden; 
      animation: text-grow 1.8s cubic-bezier(0.23, 1, 0.32, 1) forwards;
    }

    .scroll-reveal {
        opacity: 0;
        transform: translateY(30px); 
        transition: opacity 0.8s cubic-bezier(0.23, 1, 0.32, 1), transform 0.8s cubic-bezier(0.23, 1, 0.32, 1);
    }

    .scroll-reveal.is-visible {
        opacity: 1;
        transform: translateY(0);
    }
    
    .scroll-reveal.is-hidden {
        opacity: 0;
        transform: translateY(-20px);
        transition: opacity 0.5s ease-out, transform 0.5s ease-out;
    }
    
    @keyframes teleport-flash {
        0% { transform: scale(1); opacity: 0.8; }
        25% { transform: scale(1.01); opacity: 1; }
        100% { transform: scale(1); opacity: 1; }
    }
    
    .teleport-target {
        animation: teleport-flash 0.5s ease-out forwards;
    }

    /*
      ====================================
      2. NAV BAR (Clean/Premium Look)
      ====================================
    */
    .nav-wrap{
      position:sticky;top:0;z-index:60;
      background:var(--glass);
      backdrop-filter: blur(10px);
      box-shadow:var(--shadow-nav);
    }
    /* MODIFIED: Changed max-width to 100% for full screen */
    nav{max-width:100%;margin:auto;display:flex;align-items:center;justify-content:space-between;padding:16px 24px;} 
    .logo{font-weight:800;color:var(--primaryA);letter-spacing:-0.5px;font-size:24px;} 
    .logo span {color:var(--primaryB)!important;} 
    .menu{display:flex;gap:20px;align-items:center;}
    .menu a{
      color:var(--primaryA);
      text-decoration:none;font-weight:600;padding:10px 14px;border-radius:var(--border-radius);
      transition:background .3s ease-in-out, transform .3s ease-in-out, color .3s;
      cursor: pointer;
    }
    .menu a:hover{
      background:rgba(255, 184, 77, 0.15); 
      color:var(--primaryB); 
      transform:translateY(-2px);
    }
    .cta{
      background:var(--primaryB); 
      color:var(--primaryA); 
      padding:14px 24px;
      border-radius:var(--border-radius);
      text-decoration:none;font-weight:700;
      box-shadow: 0 6px 20px rgba(255, 184, 77, 0.5); 
      transition:transform 0.3s, box-shadow 0.3s;
    }
    .cta:hover{transform:translateY(-3px); box-shadow: 0 8px 25px rgba(255, 184, 77, 0.7);}
    .cta:active{transform:scale(0.98); box-shadow: 0 4px 12px rgba(255, 184, 77, 0.4);}

    /*
      ====================================
      3. HERO & BUTTONS (Soft Edges)
      ====================================
    */
    .hero, .section, footer {
        position: relative;
        z-index: 10;
    }

    /* MODIFIED: Changed max-width to 100% for full screen */
    .hero{max-width:100%;margin:60px auto 80px;padding:40px 24px;display:grid;grid-template-columns:1fr 520px;gap:40px;align-items:center;}
    .hero-left h1{margin:0 0 20px 0;}
    .hero-left p{color:var(--muted);margin:0 0 30px 0;font-size:18px;line-height:1.7;}
    
    .btn-solid{
      background:var(--primaryA); 
      color:var(--primaryB); 
      padding:16px 28px;
      border-radius:var(--border-radius);
      border:none;font-weight:700;
      box-shadow: 0 4px 15px rgba(10,51,88,0.3); 
      transition:transform 0.3s, box-shadow 0.3s;
    }
    .btn-solid:hover{transform:translateY(-3px); box-shadow: 0 8px 25px rgba(10,51,88,0.5);}
    .btn-solid:active{transform:scale(0.98); box-shadow: 0 4px 12px rgba(10,51,88,0.2);}

    .btn-outline{
      padding:16px 28px;
      border-radius:var(--border-radius);
      border:1px solid rgba(10,51,88,0.1); 
      background:var(--card);font-weight:600;
      transition:background 0.3s, transform 0.3s, box-shadow 0.3s;
    }
    .btn-outline:hover{
      background:#f8f8f8;
      transform:translateY(-2px);
      box-shadow: 0 4px 10px rgba(10,51,88,0.1);
    }
    .btn-outline:active{transform:scale(0.98);}

    /* hero visual */
    .hero-right{position:relative;}
    .phone-card{
      border-radius:30px; 
      padding:28px;
      background:linear-gradient(180deg,#fff 0%, #fefefe 100%);
      box-shadow:0 20px 60px rgba(16,24,40,0.15); 
      display:flex;justify-content:center;align-items:center;height:500px; 
    }
    .phone-card img{max-width:90%;border-radius:20px;object-fit:cover;}
    
    /* callouts - premium style */
    .callout{
      position:absolute;background:var(--primaryA); 
      padding:12px 18px;border-radius:999px;
      box-shadow:0 8px 24px rgba(10,51,88,0.2);
      font-size:14px;color:var(--primaryB); 
      font-weight:700;
      transition:transform 0.2s, box-shadow 0.2s;
    }
    .callout:hover{transform:scale(1.05) rotate(1deg); box-shadow:0 10px 30px rgba(10,51,88,0.3);}
    .callout.one{top:40px;left:500px;}
    .callout.two{top:200px;left:420px;}
    .callout.three{top:360px;left:550px;}

    /*
      ====================================
      4. SECTIONS & CARDS (Soft Edges)
      ====================================
    */
    /* MODIFIED: Changed max-width to 100% for full screen */
    .section{max-width:100%;margin:80px auto;padding:40px 24px;} 
    .grid{display:grid;gap:30px;}
    .grid-cols-4{grid-template-columns:repeat(auto-fit,minmax(250px,1fr));}
    
    .card{
      background:var(--card);border-radius:var(--border-radius);padding:25px;
      box-shadow:var(--shadow-soft);
      transition:transform 0.3s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.3s;
    }
    .card:hover{
      transform:translateY(-7px); 
      box-shadow: 0 10px 30px rgba(10,51,88,0.1); 
    }
    .card h3{margin:0 0 10px 0;font-weight:800;letter-spacing:-0.2px; font-size:20px;} 
    .muted{color:var(--muted);font-size:16px;}
    
    /* Bestsellers */
    .bestsellers {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 30px;
    }
    .bs-btn{
      background:var(--primaryA); 
      color:var(--primaryB); 
      border:none;
      padding:12px 20px;
      border-radius:var(--border-radius);
      font-weight:700;
      transition:background 0.2s, transform 0.2s, box-shadow 0.2s;
      box-shadow: 0 4px 10px rgba(10,51,88,0.2);
    }
    .bs-btn:hover{background:#072440; transform:translateY(-2px); box-shadow: 0 6px 15px rgba(10,51,88,0.3);}
    .bs-btn:active{transform:scale(0.98);}

    .lesson-img{width:100%;height:200px;object-fit:cover;border-radius:12px;margin-bottom:16px;} 

    /*
      ====================================
      5. GRAMMAR LINKS (Gold Accent)
      ====================================
    */
    .grammar-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:25px;}
    .link-item{
      display:block;padding:20px;border-radius:var(--border-radius);
      background:var(--card);
      box-shadow:0 4px 15px rgba(10,51,88,0.05);
      text-decoration:none;color:var(--primaryA);
      border: 1px solid rgba(10,51,88,0.05); 
      transition:transform 0.3s, box-shadow 0.3s, border-color 0.3s;
    }
    .link-item:hover{
      transform:translateY(-3px); 
      box-shadow: 0 12px 30px rgba(10,51,88,0.1); 
      border-color: rgba(255, 184, 77, 0.5); 
    }
    .link-item strong{font-size:18px;font-weight:800; color: var(--primaryA); display: block; margin-bottom: 4px;} 
    .site-tag{
      display:inline-block;
      background:rgba(255, 184, 77, 0.2); 
      color:var(--accent-blue); 
      padding:4px 10px;
      border-radius:999px;font-weight:700;
      margin-left:10px;font-size:12px;
      vertical-align: middle;
    }
    
    /*
      ====================================
      6. DICTIONARY & FORMS
      ====================================
    */
    .dict-row{display:flex;gap:30px;flex-wrap:wrap;}
    .dict-left{flex:1;min-width:300px;}
    .dict-right{flex:1;min-width:320px;}
    
    input, button {
        padding: 14px 18px;
        border-radius: 12px;
        border: 1px solid rgba(10,51,88,0.1);
        font-size: 16px;
        transition: border-color 0.2s, box-shadow 0.2s;
    }
    input{
        width: 100%;
        background: #fdfdfd;
    }
    input:focus{
        border-color: var(--primaryB); 
        box-shadow: 0 0 0 4px rgba(255, 184, 77, 0.3);
        outline: none;
    }

    button {
        cursor: pointer;
        font-weight: 700;
        color: #fff;
        border: none;
    }
    
    .dict-left h3 {font-size: 28px; margin-top: 15px; color: var(--primaryA)!important;}
    .dict-left h4 {
        border-left: 4px solid var(--primaryB); 
        padding-left: 12px;
        color: var(--primaryA);
        font-weight: 700;
        margin:15px 0 8px 0; 
    }
    .dict-left ul li {margin-bottom: 8px;}

    .audio-btn{
      background:var(--primaryA); 
      color:var(--primaryB); 
      padding:12px 20px;
      border-radius:999px;
      transition:transform 0.2s, opacity 0.2s, box-shadow 0.2s;
      box-shadow: 0 4px 10px rgba(10,51,88,0.2);
    }
    .audio-btn:hover{opacity:0.95; transform:translateY(-1px); box-shadow: 0 6px 12px rgba(10,51,88,0.3);}
    .audio-btn:active{transform:scale(0.95);}

    /*
      ====================================
      7. RESPONSIVE (Retained)
      ====================================
    */
    @media(max-width:1000px){
      h1{font-size:48px;}
      h2{font-size:32px;}
      .hero{grid-template-columns:1fr;gap:40px;padding:24px 16px;}
      .hero-right{order:-1;height:420px;}
      .phone-card{height:380px;}
      .callout{display:none;}
      .section{padding:30px 16px; margin: 60px auto;}
    }
    @media(max-width:600px){
      h1{font-size:38px; letter-spacing: -1px;}
      h2{font-size:28px;}
      nav{padding:12px 16px;}
      .menu{display:none}
      .cta{padding:12px 18px;}
      .btn-solid, .btn-outline{padding:14px 22px;}
    }
    
    /* Footer Style */
    footer{background:var(--primaryA)!important;color:var(--primaryB)!important; padding: 50px 20px;}
  </style>
</head>
<body>
  <div class="moving-background">
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div>
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
    <div class="circle"></div> 
  </div>
  
  <div class="nav-wrap"><nav>
    <div class="logo">English<span style="color:var(--primaryB)">Club</span></div>
    <div class="menu">
      <a onclick="scrollToSection('#activities')" class="transition-smooth">Hoạt động</a>
      <a onclick="scrollToSection('#vocabulary')" class="transition-smooth">Từ vựng</a>
      <a onclick="scrollToSection('#grammar')" class="transition-smooth">Ngữ pháp</a>
      <a onclick="scrollToSection('#dictionary')" class="transition-smooth">Từ điển</a>
      <a onclick="scrollToSection('#videos')" class="transition-smooth">Video</a>
    </div>
    <a class="cta" onclick="scrollToSection('#register')">Tham gia ngay</a>
  </nav></div>

  <header class="hero" aria-label="Giới thiệu">
    <div class="hero-left">
      <h1 class="animated-heading">Học tiếng Anh hiện đại — thực hành & tự tin</h1>
      <p>CLB Ngoại ngữ Của trường PTDTNT THCS và THPT Chi Lăng!</p>
      <div class="hero-actions">
        <a class="btn-solid" onclick="scrollToSection('#grammar')">Xem ngữ pháp</a>
        <a class="btn-outline" onclick="scrollToSection('#dictionary')">Tra từ ngay</a>
      </div>
      <div style="margin-top:24px;color:var(--muted);font-size:14px;">Các nguồn hữu ích: <span class="site-tag">British Council</span> <span class="site-tag">Cambridge</span> <span class="site-tag">Oxford</span></div>
    </div>

    <div class="hero-right">
      <div class="phone-card">
        <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=900&q=60" alt="illustration">
      </div>
      <div class="callout one">📝 Lesson hub</div>
      <div class="callout two">🔊 Pronunciation tips</div>
      <div class="callout three">🧠 Vocabulary boosters</div>
    </div>
  </header>

  <section id="activities" class="section">
    <div class="bestsellers scroll-reveal">
      <h2>Hoạt động nổi bật</h2>
      <a class="bs-btn" onclick="scrollToSection('#register')">Tham gia CLB</a>
    </div>
    <div class="grid grid-cols-4 scroll-reveal" style="transition-delay: 0.1s;">
      <div class="card"><h3>Thảo luận chủ đề</h3><p class="muted">Discussion club - mỗi tuần 1 topic, chia đội, phản biện.</p></div>
      <div class="card"><h3>Practice & Roleplay</h3><p class="muted">Tình huống thực tế: phỏng vấn, order đồ, travel talk.</p></div>
      <div class="card"><h3>Mini contests</h3><p class="muted">Hùng biện, kể chuyện ngắn - thưởng điểm thành viên.</p></div>
      <div class="card"><h3>Exchange</h3><p class="muted">Giao lưu với bạn bè quốc tế qua Zoom.</p></div>
    </div>
  </section>

  <section id="vocabulary" class="section">
    <h2 class="scroll-reveal">Chủ đề từ vựng</h2>
    <div class="grid grid-cols-4 scroll-reveal" style="transition-delay: 0.1s;">
      <div class="card">
        <img class="lesson-img" src="https://www.sita.aero/contentassets/68e67ee3fd884a95bacaba3d352e05c4/t-banner-image-1-1920x800px.png" alt="Travel">
        <h3>Travel & Transport</h3>
        <p class="muted">airport, baggage, itinerary, boarding pass...</p>
      </div>
      <div class="card">
        <img class="lesson-img" src="https://transcode-v2.app.engoo.com/image/fetch/f_auto,c_lfill,w_300,dpr_3/https://assets.app.engoo.com/images/x7jPxj9YtJfv97hnC3mMmQog5VwuYojZ7tlrhczGXIV.jpeg" alt="Food">
        <h3>Food & Dining</h3>
        <p class="muted">menu, reservation, appetizer, dessert...</p>
      </div>
      <div class="card">
        <img class="lesson-img" src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=60" alt="Tech">
        <h3>Technology</h3>
        <p class="muted">software, device, update, AI, network...</p>
      </div>
      <div class="card" style="opacity:0; pointer-events:none; box-shadow:none;"></div>
    </div>
  </section>

  <section id="grammar" class="section">
    <h2 class="scroll-reveal">Ngữ pháp — Tài nguyên hữu ích (cập nhật)</h2>
    <p class="muted scroll-reveal" style="transition-delay: 0.05s;">Các link dưới đây dẫn đến nguồn uy tín (British Council, Cambridge, Oxford, Grammarly, Purdue, BBC, Khan Academy, Perfect-English-Grammar)</p>

    <div class="grammar-list scroll-reveal" style="transition-delay: 0.1s;" aria-label="Danh sách ngữ pháp">
      <a class="link-item" href="https://learnenglish.britishcouncil.org/grammar" target="_blank">
        <strong>Grammar Reference (British Council)</strong><span class="site-tag">British Council</span>
        <div class="muted">Bộ tham khảo ngữ pháp toàn diện: thì, câu, mệnh đề, câu điều kiện...</div>
      </a>

      <a class="link-item" href="https://dictionary.cambridge.org/grammar/british-grammar/" target="_blank">
        <strong>British & American Grammar (Cambridge Dictionary)</strong><span class="site-tag">Cambridge</span>
        <div class="muted">Giải thích ngắn gọn, ví dụ rõ ràng và khác biệt Uk/Us.</div>
      </a>

      <a class="link-item" href="https://www.oxfordonlineenglish.com/free-english-grammar-lessons" target="_blank">
        <strong>Free Grammar Lessons</strong><span class="site-tag">Oxford Online</span>
        <div class="muted">Bài học dạng video + văn bản, phù hợp tự học.</div>
      </a>

      <a class="link-item" href="https://www.grammarly.com/blog/grammar/" target="_blank">
        <strong>Grammar Tips & Guides</strong><span class="site-tag">Grammarly</span>
        <div class="muted">Mẹo, giải thích lỗi thường gặp và ví dụ đơn giản.</div>
      </a>

      <a class="link-item" href="https://owl.purdue.edu/owl/english_as_a_second_language/esl_students/grammar/index.html" target="_blank">
        <strong>Writing & Grammar (Purdue OWL)</strong><span class="site-tag">Purdue OWL</span>
        <div class="muted">Tập trung vào viết, cấu trúc câu, dấu câu, style.</div>
      </a>

      <a class="link-item" href="https://www.bbc.co.uk/learningenglish" target="_blank">
        <strong>BBC Learning English</strong><span class="site-tag">BBC</span>
        <div class="muted">Bài nghe + ngữ pháp theo chủ đề, hữu ích cho kỹ năng nghe.</div>
      </a>

      <a class="link-item" href="https://www.khanacademy.org/humanities/grammar" target="_blank">
        <strong>Khan Academy Grammar</strong><span class="site-tag">Khan Academy</span>
        <div class="muted">Video bài giảng & bài tập cơ bản đến nâng cao.</div>
      </a>

      <a class="link-item" href="https://www.perfect-english-grammar.com/" target="_blank">
        <strong>Perfect English Grammar</strong><span class="site-tag">PerfectEG</span>
        <div class="muted">Bài tập & giải thích hữu dụng cho luyện tập.</div>
      </a>

      <a class="link-item" href="https://www.englishpage.com/" target="_blank">
        <strong>EnglishPage — Grammar & Exercises</strong><span class="site-tag">EnglishPage</span>
        <div class="muted">Tài liệu luyện tập nâng cao: conditionals, modals, tenses.</div>
      </a>
    </div>
  </section>

  <section id="dictionary" class="section">
    <h2 class="scroll-reveal">📚 Từ điển tra nhanh</h2>
    <div class="card dict-row scroll-reveal" style="transition-delay: 0.1s;">
      <div class="dict-left">
        <input id="wordInput" placeholder="Nhập từ (ví dụ: example)" />
        <div style="display:flex;gap:12px;margin-top:12px;">
          <button class="btn-solid" onclick="lookupWord()" style="background:var(--primaryB); color:var(--primaryA); box-shadow:none;">Tra từ</button>
          <button class="audio-btn" onclick="playTTS('uk')">🔊 UK</button>
          <button class="audio-btn" onclick="playTTS('us')">🔊 US</button>
        </div>
        <div id="result" style="margin-top:16px;"></div>
      </div>
      <div class="dict-right">
        <p class="muted">Nguồn dữ liệu: <strong>Free Dictionary API</strong> (dictionaryapi.dev). Nếu cần tích hợp Oxford/Cambridge API, bạn sẽ cần key API từ nhà cung cấp.</p>
        <p class="muted">Các phát âm UK/US dùng Text-to-Speech (gTTS proxy bằng URL miễn phí) — nếu muốn chất lượng cao hơn, tích hợp API TTS trả phí.</p>
      </div>
    </div>
  </section>

  <section id="videos" class="section">
    <h2 class="scroll-reveal">Video học nổi bật</h2>
    <div class="grid grid-cols-4 scroll-reveal" style="transition-delay: 0.1s;">
      
      <a class="card" href="https://www.youtube.com/watch?v=cfRnccxqoII" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://i.ytimg.com/vi/cfRnccxqoII/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLBmD82_q0RbHXCZIuhF9hzRBxdyDA" alt="Ngữ pháp căn bản">
        <h3 style="margin-bottom: 5px;">Ngữ pháp căn bản: 12 Thì</h3>
        <p class="muted" style="margin-top:0;">Học nhanh 12 thì trong 10 phút</p>
      </a>

      <a class="card" href="https://www.youtube.com/watch?v=GEK78wvy4bM" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://i.ytimg.com/vi/GEK78wvy4bM/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLCBV2-CyOabiQxyzGEpsKMPrgOmOw" alt="Từ vựng hiệu quả">
        <h3 style="margin-bottom: 5px;">Học 3000 từ vựng hiệu quả</h3>
        <p class="muted" style="margin-top:0;">Phương pháp học từ vựng khoa học</p>
      </a>

      <a class="card" href="https://www.youtube.com/watch?v=OeHF01BMGrk" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://i.ytimg.com/vi/OeHF01BMGrk/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLC60Uam5koY_d4clRhTDV5xEuqvxA" alt="Luyện nghe nói">
        <h3 style="margin-bottom: 5px;">Luyện nghe nói</h3>
        <p class="muted" style="margin-top:0;">Practice English Conversation</p>
      </a>

      <a class="card" href="https://www.youtube.com/@bbclearningenglish" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://yt3.googleusercontent.com/ANAs2cAwxesjyoe3vsyhZGzlTafbicnuGMzPNSAuJdpTwg8CesHkViMTCrYqAJEGaKXG6_KEUg=s160-c-k-c0x00ffffff-no-rj" alt="BBC Learning English Channel">
        <h3 style="margin-bottom: 5px;">BBC Learning English Channel</h3>
        <p class="muted" style="margin-top:0;">News, pronunciation, 6 Minute English</p>
      </a>
      
      <a class="card" href="https://www.youtube.com/@voalearningenglish" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://yt3.googleusercontent.com/bYjN-CYamiBAcRhvsN5ONAd21QHXCZNN9IPDtx5SK76mkKLv642FOm2wr1B9edvuQ_zcctLMwA=s160-c-k-c0x00ffffff-no-rj" alt="VOA Learning English Channel">
        <h3 style="margin-bottom: 5px;">VOA Learning English Channel</h3>
        <p class="muted" style="margin-top:0;">American English, Slow News, Grammar</p>
      </a>

      <a class="card" href="https://www.youtube.com/watch?v=1KxibErWl-g" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://i.ytimg.com/vi/1KxibErWl-g/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLDI2XfEv_jUWimKI9JSYk-XIrqsfg" alt="Pronunciation Video">
        <h3 style="margin-bottom: 5px;">Bí quyết Phát âm chuẩn</h3>
        <p class="muted" style="margin-top:0;">Phát âm IPA</p>
      </a>
      
      <a class="card" href="https://www.youtube.com/watch?v=__4gQMH3OGY" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://i.ytimg.com/vi/__4gQMH3OGY/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLCGnuqBgSVhhCxT6QB8c-IBeuCrXg" alt="IELTS Speaking Tips">
        <h3 style="margin-bottom: 5px;">IELTS Speaking - Part 1 Q&A</h3>
        <p class="muted" style="margin-top:0;">8+ Band</p>
      </a>

      <a class="card" href="https://www.youtube.com/watch?v=bK7qEfxcdkI" target="_blank" style="text-decoration:none; color:inherit;">
        <img class="lesson-img" src="https://i.ytimg.com/vi/bK7qEfxcdkI/hq720.jpg?sqp=-oaymwFBCNAFEJQDSFryq4qpAzMIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB8AEB-AH-CYACqAWKAgwIABABGCogXShyMA8=&rs=AOn4CLDYfvEouKpd5C0P9Nmw-gYTjCdSrg" alt="Business English Meeting">
        <h3 style="margin-bottom: 5px;">Business English - Cuộc họp</h3>
        <p class="muted" style="margin-top:0;">Từ vựng chuyên ngành cho công việc</p>
      </a>

    </div>
  </section>

  <section id="register" class="section">
    <h2 class="scroll-reveal">Tham gia CLB</h2>
    <form id="registrationForm" action="https://formspree.io/f/YOUR_UNIQUE_CODE" method="POST" class="card scroll-reveal" style="display:flex;gap:16px;flex-wrap:wrap;padding:30px; transition-delay: 0.1s;">
      <p class="muted" style="width:100%;">**QUAN TRỌNG: Thay `YOUR_UNIQUE_CODE` trong mã nguồn bằng mã Formspree của bạn để form hoạt động.</p>
      <input placeholder="Họ và tên" name="name" id="rname" style="flex:1;min-width:240px;" required />
      <input placeholder="Email" name="_replyto" id="remail" type="email" style="flex:1;min-width:240px;" required />
      <input placeholder="Số điện thoại (nếu có)" name="phone" id="rphone" style="flex:1;min-width:240px;" />
      <input placeholder="Trình độ (ví dụ: A2/B1...)" name="level" id="rlevel" style="flex:1;min-width:240px;" />
      <input type="hidden" name="_to" value="maixuanbach150412@gmail.com"> 
      <button type="submit" class="btn-solid" style="margin-top:8px; flex:1; min-width:100px;">Gửi đăng ký</button>
      <div id="regmsg" style="width:100%;margin-top:10px;font-weight:600;"></div>
    </form>
  </section>
  <footer style="padding:40px 20px;text-align:center;background:var(--primaryA);color:var(--primaryB);">
    <div style="max-width:1200px;margin:auto;">
      © 2025 CLB Ngoại Ngữ PTDTNT
    </div>
  </footer>

<script>
  // **Existing JavaScript Functions**

  async function lookupEntry(word){
    const res = await fetch(`https://api.dictionaryapi.dev/api/v2/entries/en/${encodeURIComponent(word)}`);
    if(!res.ok) return null;
    const data = await res.json();
    return data[0];
  }

  async function lookupWord(){
    const w = document.getElementById('wordInput').value.trim();
    const resultElement = document.getElementById('result');
    if(!w) { resultElement.innerHTML = ''; return; }
    
    // Add a temporary loading state
    resultElement.innerHTML = '<p class="muted">Đang tìm từ...</p>';

    const entry = await lookupEntry(w);
    if(!entry){ resultElement.innerHTML = '<p style="color:#b91c1c; font-weight:600;">Không tìm thấy từ.</p>'; return; }
    
    let html = `<h3 style="margin:0; color:var(--primaryA);">${entry.word}</h3>`;
    
    // phonetics
    if(entry.phonetics && entry.phonetics.length){
      const phon = entry.phonetics.filter(p=>p.text).map(p=>p.text).join(' • ');
      if(phon) html += `<p class="muted">Phiên âm: ${phon}</p>`;
    }
    
    // meanings
    entry.meanings.forEach(m=>{
      html += `<h4 style="margin:12px 0 6px 0; border-left: 3px solid var(--primaryB); padding-left: 10px;">${m.partOfSpeech}</h4><ul>`;
      m.definitions.forEach(d=>{
        html += `<li>${d.definition}${d.example ? '<br><em style="color:var(--muted); font-style:normal;">"'+d.example+'"</em>' : ''}</li>`;
      });
      html += `</ul>`;
      if(m.synonyms && m.synonyms.length) html += `<p class="muted" style="margin-top:10px;">Synonyms: ${m.synonyms.slice(0,8).join(', ')}</p>`;
    });
    resultElement.innerHTML = html;
  }

  function playTTS(variant){
    const w = document.getElementById('wordInput').value.trim();
    if(!w) return alert('Nhập từ trước khi phát âm');
    const t = variant === 'us' ? 'en' : 'en-GB';
    const url = `https://translate.google.com/translate_tts?ie=UTF-8&q=${encodeURIComponent(w)}&tl=${t}&client=tw-ob`;
    const audio = new Audio(url);
    audio.play().catch(()=> alert('Phát âm tạm thời không khả dụng.'));
  }

  document.getElementById('wordInput').addEventListener('keydown', function(e){
    if(e.key === 'Enter') lookupWord();
  });
  
  // Teleport Scroll function
  function scrollToSection(selector) {
    const target = document.querySelector(selector);
    if (target) {
        // 1. Scroll instantly to the target element's position
        window.scrollTo({
            top: target.offsetTop - 80, // Offset by nav height
            behavior: 'auto' // Important: use 'auto' for instant jump
        });

        // 2. Apply the teleport animation class
        target.classList.add('teleport-target');

        // 3. Remove the class after the animation is finished (0.5s)
        setTimeout(() => {
            target.classList.remove('teleport-target');
        }, 500); 
    }
  }

  // Initial load animation (Hero) - Kept for the non-scrolling hero section
  window.addEventListener('load', () => {
    const heroLeft = document.querySelector('.hero-left');
    const heroRight = document.querySelector('.hero-right');
    
    // Apply initial styles (hidden/moved down)
    heroLeft.style.opacity = '0';
    heroLeft.style.transform = 'translateY(20px)';
    heroRight.style.opacity = '0';
    heroRight.style.transform = 'translateY(20px)';
    
    // Animate in the elements
    setTimeout(() => {
        heroLeft.style.transition = 'opacity 1s ease-out, transform 1s ease-out';
        heroRight.style.transition = 'opacity 1s ease-out 0.2s, transform 1s ease-out 0.2s';
        
        heroLeft.style.opacity = '1';
        heroLeft.style.transform = 'translateY(0)';
        heroRight.style.opacity = '1';
        heroRight.style.transform = 'translateY(0)';
    }, 100);
  });
  
  // ---------------------------------
  // UPDATED: JavaScript mới để TỰ ĐỘNG GỬI (Dùng Formspree)
  // ---------------------------------
  
  const form = document.getElementById('registrationForm');
  const msgEl = document.getElementById('regmsg');

  // Gán sự kiện submit form để gửi email tự động qua Formspree
  form.addEventListener('submit', async (event) => {
      event.preventDefault(); // Ngăn chặn form gửi theo cách truyền thống

      msgEl.innerText = 'Đang gửi đăng ký...';
      msgEl.style.color = 'var(--primaryA)'; 

      // Gửi dữ liệu form tới endpoint Formspree
      try {
          const response = await fetch(form.action, {
              method: form.method,
              body: new FormData(form),
              headers: {
                  'Accept': 'application/json'
              }
          });

          const name = document.getElementById('rname').value.trim();

          if (response.ok) {
              msgEl.style.color = 'green';
              msgEl.innerHTML = `✅ Cảm ơn ${name}! Đăng ký của bạn đã được gửi **tự động** đến CLB. Chúng tôi sẽ liên hệ sớm.`;
              form.reset(); // Xóa nội dung form sau khi gửi thành công
          } else {
              // Xử lý lỗi từ Formspree (ví dụ: chưa xác nhận email, lỗi server)
              msgEl.style.color = '#b91c1c';
              msgEl.innerText = `❌ Lỗi gửi đăng ký. Vui lòng kiểm tra lại địa chỉ Email (phải có dạng user@domain.com) hoặc liên hệ trực tiếp. (Lưu ý: Formspree cần được kích hoạt lần đầu).`;
          }
      } catch (error) {
          // **ĐÃ SỬA:** Xử lý lỗi mạng với thông báo chi tiết hơn
          msgEl.style.color = '#b91c1c';
          msgEl.innerText = '❌ Lỗi kết nối. Vui lòng kiểm tra mạng, thử tắt tiện ích chặn quảng cáo, hoặc liên hệ trực tiếp với CLB.';
      }
  });


  // Intersection Observer for Fade In/Out Scroll Reveal (Retained)
  document.addEventListener('DOMContentLoaded', () => {
      const observerOptions = {
          root: null, // viewport
          rootMargin: '0px 0px -10% 0px', // When the element is 10% from the bottom of the viewport
          threshold: 0 // Observe any change in intersection
      };

      const observer = new IntersectionObserver((entries, observer) => {
          entries.forEach(entry => {
              const target = entry.target;

              if (entry.isIntersecting) {
                  // Element is coming into view
                  target.classList.remove('is-hidden');
                  target.classList.add('is-visible');
              } else {
                  // Element is leaving the view (either up or down)
                  target.classList.remove('is-visible');
                  target.classList.add('is-hidden');
              }
          });
      }, observerOptions);

      // Select all elements with the 'scroll-reveal' class
      document.querySelectorAll('.scroll-reveal').forEach(el => {
          // Initialize them as hidden for the first scroll
          el.classList.add('is-hidden'); 
          observer.observe(el);
      });
  });
</script>
</body>
</html>
