<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NovaCloud – Modern SaaS</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:'Inter',sans-serif}
    body{background:#0b0f1a;color:#fff;line-height:1.6}
    a{text-decoration:none;color:inherit}

    header{
      padding:24px 80px;
      display:flex;
      justify-content:space-between;
      align-items:center;
    }
    .logo{font-size:24px;font-weight:700;color:#7c7cff}
    nav a{margin-left:32px;opacity:.8}

    .hero{
      padding:100px 80px;
      display:grid;
      grid-template-columns:1.2fr 1fr;
      gap:60px;
      align-items:center;
    }
    .hero h1{font-size:56px;line-height:1.1;margin-bottom:24px}
    .hero p{font-size:18px;opacity:.8;margin-bottom:32px}
    .cta{
      display:inline-block;
      padding:14px 32px;
      background:linear-gradient(135deg,#7c7cff,#4fd1c5);
      border-radius:12px;
      font-weight:600;
    }
    .hero-card{
      background:rgba(255,255,255,.05);
      border-radius:20px;
      padding:32px;
      backdrop-filter:blur(10px);
      box-shadow:0 20px 40px rgba(0,0,0,.4);
    }

    .features{
      padding:80px;
      background:#0f1526;
    }
    .features h2{text-align:center;font-size:40px;margin-bottom:48px}
    .feature-grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:32px;
    }
    .feature{
      background:rgba(255,255,255,.06);
      padding:32px;
      border-radius:16px;
    }
    .feature h3{margin-bottom:12px}
    .feature p{opacity:.8}

    .pricing{
      padding:80px;
    }
    .pricing h2{text-align:center;font-size:40px;margin-bottom:48px}
    .plans{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
      gap:32px;
    }
    .plan{
      background:#11162a;
      padding:40px;
      border-radius:20px;
      text-align:center;
    }
    .plan h3{margin-bottom:16px}
    .price{font-size:36px;font-weight:700;margin-bottom:16px}
    .plan button{
      margin-top:24px;
      padding:12px 28px;
      border:none;
      border-radius:10px;
      background:#7c7cff;
      color:#fff;
      cursor:pointer;
    }

    footer{
      padding:40px 80px;
      background:#0f1526;
      text-align:center;
      opacity:.6;
    }

    @media(max-width:900px){
      header,.hero,.features,.pricing,footer{padding:40px}
      .hero{grid-template-columns:1fr}
      .hero h1{font-size:42px}
    }
  </style>
</head>
<body>

<header>
  <div class="logo">NovaCloud</div>
  <nav>
    <a href="#">Features</a>
    <a href="#">Pricing</a>
    <a href="#">Login</a>
  </nav>
</header>

<section class="hero">
  <div>
    <h1>Build, Scale & Launch Your SaaS Faster</h1>
    <p>NovaCloud helps teams manage analytics, automation and growth from one powerful dashboard.</p>
    <a class="cta" href="#">Start Free Trial</a>
  </div>
  <div class="hero-card">
    <h3>Live Dashboard</h3>
    <p>Users today: 12,430</p>
    <p>Revenue: $48,900</p>
    <p>Uptime: 99.99%</p>
  </div>
</section>

<section class="features">
  <h2>Why Choose NovaCloud</h2>
  <div class="feature-grid">
    <div class="feature">
      <h3>⚡ Fast Performance</h3>
      <p>Optimized cloud infrastructure for speed.</p>
    </div>
    <div class="feature">
      <h3>🔒 Secure</h3>
      <p>Enterprise-grade security & encryption.</p>
    </div>
    <div class="feature">
      <h3>📊 Analytics</h3>
      <p>Real-time insights to grow faster.</p>
    </div>
  </div>
</section>

<section class="pricing">
  <h2>Simple Pricing</h2>
  <div class="plans">
    <div class="plan">
      <h3>Starter</h3>
      <div class="price">$19</div>
      <p>For small teams</p>
      <button>Choose</button>
    </div>
    <div class="plan">
      <h3>Pro</h3>
      <div class="price">$49</div>
      <p>For growing startups</p>
      <button>Choose</button>
    </div>
    <div class="plan">
      <h3>Enterprise</h3>
      <div class="price">Custom</div>
      <p>For large organizations</p>
      <button>Contact Us</button>
    </div>
  </div>
</section>

<footer>
  © 2025 NovaCloud. All rights reserved.
</footer>

</body>
</html>
