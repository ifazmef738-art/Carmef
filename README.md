# Carmef
WE OFFER QUALITY RELIABLE CARS
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="AutoDrive Cars — Quality new and pre-owned cars. Browse our inventory and contact us for test drives and offers." />
  <title>AutoDrive Cars</title>

  <!-- Preconnect to Unsplash (improves performance for external images) -->
  <link rel="preconnect" href="https://images.unsplash.com" crossorigin />

  <style>
    :root{
      --bg:#f4f4f4;
      --dark:#222;
      --muted:#333;
      --accent:#0a84ff;
      --card-bg:#fff;
      --gap:20px;
      --max-width:1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: Arial, Helvetica, sans-serif;
      background:var(--bg);
      color:#111;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.4;
    }

    /* Skip link for keyboard users */
    .skip-link{
      position: absolute;
      left: -999px;
      top: auto;
      width: 1px;
      height: 1px;
      overflow: hidden;
    }
    .skip-link:focus{
      left: 8px;
      top: 8px;
      width: auto;
      height: auto;
      background:#fff;
      padding:8px;
      z-index:9999;
      border-radius:4px;
      box-shadow:0 2px 8px rgba(0,0,0,0.2);
    }

    header{
      background:var(--dark);
      color:#fff;
      padding:18px 16px;
      text-align:center;
    }
    header h1{margin:0;font-size:20px;letter-spacing:0.4px}
    header p{margin:4px 0 0;font-size:13px;opacity:0.9}

    /* Nav */
    .topbar{
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:12px;
      padding:6px 12px;
      background:var(--muted);
      color:#fff;
    }
    .brand{display:flex;align-items:center;gap:10px;color:#fff;font-weight:700}
    nav{
      display:flex;
      gap:8px;
      align-items:center;
    }
    nav a{
      color:#fff;
      text-decoration:none;
      padding:10px 12px;
      border-radius:6px;
      font-weight:600;
      font-size:14px;
    }
    nav a:focus, nav a:hover{background:rgba(255,255,255,0.08);outline:none}

    /* Mobile menu button */
    .menu-button{
      display:none;
      background:transparent;
      border:1px solid rgba(255,255,255,0.12);
      color:#fff;
      padding:8px;
      border-radius:6px;
      cursor:pointer;
    }

    /* Hero */
    .hero{
      padding:60px 20px;
      text-align:center;
      color:#fff;
      background:
        linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.45)),
        url('https://images.unsplash.com/photo-1547127248-e40748a68c0f?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
    }
    .hero h2{margin:0;font-size:36px;text-shadow:1px 1px 3px rgba(0,0,0,0.6)}
    .hero p{margin:10px 0 0;font-size:18px}

    .container{
      max-width:var(--max-width);
      margin:0 auto;
      padding:32px 16px;
    }

    /* Cars grid */
    .cars{
      display:grid;
      gap:var(--gap);
      grid-template-columns:repeat(auto-fit, minmax(240px, 1fr));
    }
    .car{
      background:var(--card-bg);
      padding:16px;
      border-radius:10px;
      box-shadow:0 6px 18px rgba(15,15,15,0.06);
      display:flex;
      flex-direction:column;
      gap:12px;
    }
    .car figure{margin:0}
    .car img{
      width:100%;
      height:auto;
      display:block;
      border-radius:8px;
      object-fit:cover;
      aspect-ratio: 16 / 9; /* prevents CLS */
    }
    .car h3{margin:0;font-size:18px}
    .car p{margin:0;color:#444}

    footer{
      text-align:center;
      padding:22px 12px;
      background:var(--dark);
      color:#fff;
      margin-top:28px;
    }
    /* Contact form */
    .contact{
      margin-top:24px;
      display:grid;
      gap:12px;
      align-items:start;
    }
    .form-row{display:flex;gap:12px;flex-wrap:wrap}
    .form-row input[type="text"],
    .form-row input[type="email"],
    .form-row textarea{
      padding:10px;
      border:1px solid #ddd;
      border-radius:8px;
      width:100%;
      min-width:0;
      font-size:14px;
    }
    .form-actions{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
    .btn{
      background:var(--accent);
      color:#fff;
      border:none;
      padding:10px 14px;
      border-radius:8px;
      cursor:pointer;
      font-weight:700;
    }
    .btn:focus{outline:3px solid rgba(10,132,255,0.2)}

    /* Responsive tweaks */
    @media (max-width:720px){
      .topbar{padding:8px 12px}
      .menu-button{display:inline-flex}
      nav{display:none;flex-direction:column;background:transparent;padding:8px;border-radius:8px}
      nav.open{display:flex}
    }

    /* Focus visible for accessibility */
    :focus{outline-offset:3px}
    a:focus, button:focus, input:focus, textarea:focus{outline:3px solid rgba(10,132,255,0.15)}
  </style>
</head>
<body>
  <a class="skip-link" href="#main">Skip to content</a>

  <header>
    <div class="topbar" role="banner">
      <div class="brand" aria-hidden="true">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" aria-hidden="true" focusable="false">
          <path d="M3 12h18" stroke="#fff" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M5 8h14l1 4H4l1-4z" fill="#fff"/>
        </svg>
        <div>
          <div style="font-size:14px">AutoDrive</div>
          <div style="font-size:11px;opacity:0.85">Great Cars, Great Prices</div>
        </div>
      </div>

      <nav id="main-nav" aria-label="Primary navigation">
        <button class="menu-button" id="menu-toggle" aria-controls="primary-links" aria-expanded="false">Menu</button>
        <div id="primary-links" role="navigation">
          <a href="#home">Home</a>
          <a href="#inventory">Inventory</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>
    </div>
  </header>

  <main id="main" tabindex="-1">
    <section class="hero" id="home" aria-labelledby="hero-heading">
      <h2 id="hero-heading">Welcome to AutoDrive</h2>
      <p>Your dream car is waiting 🚘</p>
    </section>

    <div class="container" id="inventory">
      <h2>Our Cars</h2>

      <section class="cars" aria-label="Available cars">
        <article class="car" aria-labelledby="car1-title">
          <figure>
            <img
              src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=80"
              srcset="
                https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=400&q=60 400w,
                https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=80 800w,
                https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1200&q=80 1200w"
              sizes="(max-width:600px) 100vw, 33vw"
              alt="Silver Sedan parked on an open road"
              loading="lazy" decoding="async">
            <figcaption style="display:none">Sedan XZ</figcaption>
          </figure>
          <h3 id="car1-title">Sedan XZ</h3>
          <p>Comfort & style combined.</p>
        </article>

        <article class="car" aria-labelledby="car2-title">
          <figure>
            <img
              src="https://images.unsplash.com/photo-1549924231-f129b911e442?auto=format&fit=crop&w=800&q=80"
              srcset="
                https://images.unsplash.com/photo-1549924231-f129b911e442?auto=format&fit=crop&w=400&q=60 400w,
                https://images.unsplash.com/photo-1549924231-f129b911e442?auto=format&fit=crop&w=800&q=80 800w,
                https://images.unsplash.com/photo-1549924231-f129b911e442?auto=format&fit=crop&w=1200&q=80 1200w"
              sizes="(max-width:600px) 100vw, 33vw"
              alt="Black SUV driving on a mountain road"
              loading="lazy" decoding="async">
            <figcaption style="display:none">SUV Pro</figcaption>
          </figure>
          <h3 id="car2-title">SUV Pro</h3>
          <p>Power & performance.</p>
        </article>

        <article class="car" aria-labelledby="car3-title">
          <figure>
            <img
              src="https://images.unsplash.com/photo-1511918984145-48de785d4c4b?auto=format&fit=crop&w=800&q=80"
              srcset="
                https://images.unsplash.com/photo-1511918984145-48de785d4c4b?auto=format&fit=crop&w=400&q=60 400w,
                https://images.unsplash.com/photo-1511918984145-48de785d4c4b?auto=format&fit=crop&w=800&q=80 800w,
                https://images.unsplash.com/photo-1511918984145-48de785d4c4b?auto=format&fit=crop&w=1200&q=80 1200w"
              sizes="(max-width:600px) 100vw, 33vw"
              alt="Red sports car on display"
              loading="lazy" decoding="async">
            <figcaption style="display:none">Sport GT</figcaption>
          </figure>
          <h3 id="car3-title">Sport GT</h3>
          <p>Speed meets design.</p>
        </article>
      </section>

      <section id="contact" aria-labelledby="contact-heading" style="margin-top:30px">
        <h2 id="contact-heading">Contact Us</h2>
        <p>Prefer email? <a href="mailto:info@autodrivecars.com">info@autodrivecars.com</a> — or use the form below to request a test drive.</p>

        <form class="contact" id="contact-form" onsubmit="return handleFormSubmit(event)" novalidate>
          <div class="form-row">
            <input type="text" id="name" name="name" placeholder="Your name" required aria-required="true" />
            <input type="email" id="email" name="email" placeholder="Email address" required aria-required="true" />
          </div>
          <div class="form-row">
            <input type="text" id="subject" name="subject" placeholder="Subject (e.g., Test drive request)" required aria-required="true" />
          </div>
          <div>
            <textarea id="message" name="message" rows="5" placeholder="Message / preferred test drive date & time" required aria-required="true"></textarea>
          </div>

          <div class="form-actions">
            <button type="submit" class="btn">Send message</button>
            <button type="button" class="btn" style="background:#444" onclick="window.location='tel:+1234567890'">Call us: +123-456-7890</button>
          </div>
          <p style="font-size:13px;color:#666;margin:0">We will respond within 1–2 business days.</p>
        </form>
      </section>
    </div>
  </main>

  <footer aria-label="Footer">
    <p>© 2026 AutoDrive Cars — <a href="mailto:info@autodrivecars.com" style="color:inherit;text-decoration:underline">info@autodrivecars.com</a></p>
  </footer>

  <script>
    // Mobile nav toggle
    (function(){
      const toggle = document.getElementById('menu-toggle');
      const links = document.getElementById('primary-links');

      // Make sure toggle is keyboard-accessible and reflects state
      toggle.addEventListener('click', () => {
        const open = links.classList.toggle('open');
        toggle.setAttribute('aria-expanded', String(open));
      });
    })();

    // Simple contact form handling: open mail client with prefilled mailto as a fallback.
    function handleFormSubmit(e){
      e.preventDefault();
      const name = encodeURIComponent(document.getElementById('name').value.trim());
      const email = encodeURIComponent(document.getElementById('email').value.trim());
      const subject = encodeURIComponent(document.getElementById('subject').value.trim() || 'Contact from website');
      const message = encodeURIComponent(document.getElementById('message').value.trim());

      // Basic validation
      if(!name || !email || !message){
        alert('Please complete all required fields.');
        return false;
      }

      const body = `Name: ${name}%0D%0AEmail: ${email}%0D%0A%0D%0A${message}`;
      const mailto = `mailto:info@autodrivecars.com?subject=${subject}&body=${body}`;

      // Attempt to open user's mail client.
      window.location.href = mailto;
      return false;
    }
  </script>
</body>
</html>
