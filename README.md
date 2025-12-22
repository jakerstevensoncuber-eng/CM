<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Clock Synchronization App</title>
  <meta name="description" content="A simple, reliable clock synchronization solution across devices." />
  <style>
    :root{
      --bg: #0f1220;
      --card: #141a2b;
      --text: #e8e9f0;
      --muted: #a3aac4;
      --primary: #6ea8fe;
      --accent: #8cffc8;
      --shadow: 0 10px 25px rgba(0,0,0,.25);
      --radius: 12px;
    }
    *,*::before,*::after{box-sizing:border-box}
    html,body{margin:0;padding:0;height:100%}
    body{
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, "Helvetica Neue", sans-serif;
      background: radial-gradient( circle at 20% -10%, rgba(110,168,254,.25), transparent 40% ),
                  radial-gradient( circle at 100% 0%, rgba(140,255,200,.15), transparent 40% ),
                  var(--bg);
      color: var(--text);
      line-height:1.6;
    }
    header{
      position: sticky; top:0; z-index: 40;
      background: rgba(15,18,32,0.92);
      border-bottom: 1px solid rgba(255,255,255,.05);
    }
    .nav{
      max-width: 1100px; margin:0 auto; padding:16px;
      display:flex; align-items:center; justify-content:space-between;
    }
    .brand{font-weight:700; letter-spacing:.4px}
    nav a{color:#dbe3f7; text-decoration:none; margin:0 12px; font-size:14px}
    nav a:hover{ text-decoration:underline }
    .cta{padding:10px 14px; border-radius:8px; background:var(--primary); color:white; text-decoration:none; font-weight:600}
    main{max-width:1100px;margin:40px auto;padding:0 16px}
    .hero{display:grid; gap:20px; grid-template-columns:1.1fr 0.9fr; align-items:center;}
    .hero h1{font-size: clamp(2rem, 2.5vw + 1rem, 3rem); margin:0 0 8px}
    .hero p{color:var(--muted); font-size:1.05rem; margin:0 0 16px}
    .hero .hero-visual{
      background: linear-gradient(135deg, rgba(110,168,254,.25), rgba(140,255,200,.15));
      border-radius: var(--radius);
      padding:28px;
      display:flex; align-items:center; justify-content:center;
      min-height:240px;
      box-shadow: var(--shadow);
    }
    .section{padding:56px 0;}
    .grid{display:grid; gap:20px;}
    .features{grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));}
    .card{background: rgba(20,26,43,.9); border:1px solid rgba(255,255,255,.06); border-radius:12px; padding:20px; box-shadow: var(--shadow);}
    .card h3{margin-top:0}
    .step{display:flex; align-items:flex-start; gap:12px;}
    .step .num{font-weight:700; width:28px; height:28px; border-radius:50%; background:var(--primary); display:inline-flex; align-items:center; justify-content:center}
    .image{width:100%; height:160px; object-fit:cover; border-radius:8px; background:#111}
    footer{border-top:1px solid rgba(255,255,255,.08); padding:28px 0; color:var(--muted); font-size:14px}
    a.anchor{scroll-margin-top:72px}
    @media (max-width: 900px){
      .hero{grid-template-columns:1fr; text-align:left}
      .hero .hero-visual{min-height:180px}
    }
  </style>
</head>
<body>
  <header aria-label="Site header">
    <div class="nav">
      <div class="brand" aria-label="Brand">ClockSync</div>
      <nav aria-label="Main navigation">
        <a href="#features">Features</a>
        <a href="#how-it-works">How it Works</a>
        <a href="#download">Download</a>
        <a href="#faq">FAQ</a>
      </nav>
      <a class="cta" href="#download" aria-label="Download app">Download</a>
    </div>
  </header>

  <main>
    <section class="hero" id="top" aria-labelledby="hero-title">
      <div>
        <h1 id="hero-title">Synchronize time across devices in seconds</h1>
        <p>ClockSync provides precise, network-wide time synchronization with an easy setup, cross-platform compatibility, and reliable performance.</p>
        <p><strong>Note:</strong> This is a static template. Replace the content with your actual copy and media after download.</p>
        <p>
          <a class="cta" href="#download" aria-label="Get started">Get started</a>
        </p>
      </div>
      <div class="hero-visual" aria-label="Hero visual placeholder">
        <!-- Placeholder graphic (you can replace with an image URL if you have one) -->
        <div style="text-align:center; color: #dbe3f7;">
          <div style="font-size:28px; font-weight:700; margin-bottom:8px;">ClockSync</div>
          <div style="font-size:14px; color:#cbd5e1;">A simple, reliable time sync solution</div>
        </div>
      </div>
    </section>

    <section class="section" id="features" aria-labelledby="features-title">
      <h2 id="features-title" style="text-align:center; margin-bottom:8px;">Features</h2>
      <p style="text-align:center; color:var(--muted); margin-top:0 0 24px;">A quick overview of capabilities you can showcase</p>
      <div class="grid features" style="margin-top:8px;">
        <article class="card" aria-label="Feature 1">
          <h3>High-Precision Sync</h3>
          <p>Achieve sub-millisecond accuracy across devices with robust clock discipline.</p>
        </article>
        <article class="card" aria-label="Feature 2">
          <h3>Cross-Platform</h3>
          <p>Works on Windows, macOS, Linux, iOS, and Android with a consistent interface.</p>
        </article>
        <article class="card" aria-label="Feature 3">
          <h3>Easy Deployment</h3>
          <p>Minimal setup: lightweight agent, simple configuration, fast results.</p>
        </article>
        <article class="card" aria-label="Feature 4">
          <h3>Secure & Auditable</h3>
          <p>Encrypted channels and verifiable timestamps for audit trails.</p>
        </article>
      </div>
    </section>

    <section class="section" id="how-it-works" aria-labelledby="how-title">
      <h2 id="how-title" style="text-align:center; margin-bottom:8px;">How it Works</h2>
      <p style="text-align:center; color:var(--muted);">A quick look at the flow from installation to synchronized time.</p>
      <div class="grid" style="grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:16px; margin-top:8px;">
        <div class="card step">
          <div class="num" aria-label="Step 1">1</div>
          <div>
            <strong>Install Agent</strong>
            <div>Deploy the lightweight agent on each device you want synchronized.</div>
          </div>
        </div>
        <div class="card step">
          <div class="num" aria-label="Step 2">2</div>
          <div>
            <strong>Configure Source</strong>
            <div>Point to a reliable time reference (NTP/PTP or internal server).</div>
          </div>
        </div>
        <div class="card step">
          <div class="num" aria-label="Step 3">3</div>
          <div>
            <strong>Synchronize</strong>
            <div>Agents periodically adjust local clocks to match the reference.</div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="download" aria-labelledby="download-title">
      <h2 id="download-title" style="text-align:center; margin-bottom:8px;">Download</h2>
      <p style="text-align:center; color:var(--muted);">Get started quickly with a self-contained HTML page for this template.</p>
      <div style="text-align:center;">
        <a class="cta" href="#" aria-label="Download HTML file">Download HTML (this page)</a>
      </div>
    </section>

    <section class="section" id="faq" aria-labelledby="faq-title">
      <h2 id="faq-title" style="text-align:center; margin-bottom:8px;">FAQ</h2>
      <div class="grid" style="grid-template-columns:1fr 1fr; gap:16px;">
        <div class="card" aria-label="FAQ item 1">
          <strong>Q: Is this a live page?</strong>
          <p>A: This is a static template for you to customize with your content.</p>
        </div>
        <div class="card" aria-label="FAQ item 2">
          <strong>Q: Can I customize colors?</strong>
          <p>A: Yes—update the CSS variables in the head to match your brand.</p>
        </div>
      </div>
    </section>
  </main>

  <footer aria-label="Site footer">
    <div class="nav" style="flex-wrap:wrap; gap:12px; align-items:flex-start;">
      <div style="flex:1 1 auto;">
        <strong>ClockSync</strong><br/>
        123 Example Street, Suite 100<br/>
        Anytown, AN 12345
      </div>
      <div style="flex:1 1 auto;">
        <a href="#features" style="color:#dbe3f7; text-decoration:none; margin-right:12px;">Features</a>
        <a href="#how-it-works" style="color:#dbe3f7; text-decoration:none; margin-right:12px;">How it Works</a>
        <a href="#download" style="color:#dbe3f7; text-decoration:none; margin-right:12px;">Download</a>
        <a href="#faq" style="color:#dbe3f7; text-decoration:none;">FAQ</a>
      </div>
      <div style="flex:1 1 auto; text-align:right;">
        © 2025 ClockSync. All rights reserved.
      </div>
    </div>
  </footer>
</body>
</html>
