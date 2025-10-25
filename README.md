# Montaque
A tribe in Sapphire Country - Elsenburg City
<!-- FILE: README.txt -->This canvas contains a simple multi-page English Montaque Family website.

Files included below (copy each into separate files):

index.html

history.html

family-tree.html

gallery.html

contact.html

style.css



---

<!-- FILE: index.html --><!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Montaque Family — Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Montaque Family</h1>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="history.html">History</a>
        <a href="family-tree.html">Family Tree</a>
        <a href="gallery.html">Gallery</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>  <main class="container">
    <section class="hero card">
      <h2>Welcome to the Montaque Family</h2>
      <p class="lead">A concise, atmospheric site presenting the Montaque lineage and the story of Lady Olivia De Finneas (1633). This is a demo site ready to edit and publish.</p>
      <div class="cta">
        <a class="btn" href="history.html">Read the History</a>
        <a class="btn ghost" href="family-tree.html">View Family Tree</a>
      </div>
    </section><section class="grid">
  <article class="card">
    <h3>About the Manor</h3>
    <p>The Montaque Manor has stood in quiet dignity for generations — halls of portraits, long tables, and the secrets of many winters.</p>
  </article>

  <article class="card">
    <h3>Notable Events</h3>
    <p>1633 — the year of the infamous gathering. Many questions remain about Lady Olivia's disappearance.</p>
  </article>

  <article class="card">
    <h3>Explore</h3>
    <p>Browse the family tree, read the timeline, or view the gallery for period imagery.</p>
  </article>
</section>

  </main>  <footer class="site-footer">
    <div class="container">&copy; Montaque Family — Demo site. Replace text and images with your own.</div>
  </footer>
</body>
</html><!-- FILE: history.html --><!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Montaque Family — History</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Montaque Family</h1>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="history.html">History</a>
        <a href="family-tree.html">Family Tree</a>
        <a href="gallery.html">Gallery</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>  <main class="container">
    <article class="card">
      <h2>History & Timeline</h2>
      <p class="lead">The Montaque line traces back to the late 1500s — minor nobility with fortified lands near the river. They were patrons of local artisans and kept the peace through strategic marriages.</p><h3>Timeline</h3>
  <ul class="timeline">
    <li><strong>1598</strong> — Founding of the estate by Sir Edmund Montaque.</li>
    <li><strong>1601</strong> — Manor expansion and first recorded portrait collection.</li>
    <li><strong>1618</strong> — Alliance by marriage with the Finneas family.</li>
    <li><strong>1633</strong> — Grand gathering at Montaque Manor; Lady Olivia De Finneas disappears.</li>
  </ul>

  <h3>Lady Olivia De Finneas — brief</h3>
  <p>Lady Olivia was known for her sharp wit and late-evening walks in the manor garden. Her disappearance during the winter of 1633 remains the family’s most enduring mystery and is the catalyst for many tales and games that retell the night.</p>
</article>

  </main>  <footer class="site-footer">
    <div class="container">&copy; Montaque Family — Demo site.</div>
  </footer>
</body>
</html><!-- FILE: family-tree.html --><!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Montaque Family — Family Tree</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Montaque Family</h1>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="history.html">History</a>
        <a href="family-tree.html">Family Tree</a>
        <a href="gallery.html">Gallery</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>  <main class="container">
    <article class="card">
      <h2>Family Tree (simplified)</h2>
      <!-- Simple SVG family tree -->
      <div class="tree-wrap">
        <svg viewBox="0 0 800 320" xmlns="http://www.w3.org/2000/svg" aria-label="Montaque family tree">
          <style>text{font-family:serif;font-size:14px;fill:#fff}</style>
          <!-- Top generation -->
          <rect x="320" y="10" width="160" height="36" rx="6" fill="#0b1220" stroke="#c59f6b"/>
          <text x="400" y="34" text-anchor="middle">Sir Edmund Montaque</text><!-- Second generation -->
      <rect x="160" y="110" width="160" height="36" rx="6" fill="#0b1220" stroke="#c59f6b"/>
      <text x="240" y="134" text-anchor="middle">Lord Alistair Montaque</text>

      <rect x="480" y="110" width="160" height="36" rx="6" fill="#0b1220" stroke="#c59f6b"/>
      <text x="560" y="134" text-anchor="middle">Lady Beatrice Montaque</text>

      <!-- Third generation -->
      <rect x="320" y="210" width="160" height="36" rx="6" fill="#0b1220" stroke="#c59f6b"/>
      <text x="400" y="234" text-anchor="middle">Lady Olivia De Finneas</text>

      <!-- Lines -->
      <line x1="400" y1="46" x2="240" y2="110" stroke="#62748a" stroke-width="2" />
      <line x1="480" y1="110" x2="400" y2="210" stroke="#62748a" stroke-width="2" />
    </svg>
  </div>

  <p class="lead">This is a simplified, static SVG. If you want an interactive tree (expand/collapse, photos), I can replace this with a JS-based interactive chart.</p>
</article>

  </main>  <footer class="site-footer">
    <div class="container">&copy; Montaque Family — Demo site.</div>
  </footer>
</body>
</html><!-- FILE: gallery.html --><!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Montaque Family — Gallery</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Montaque Family</h1>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="history.html">History</a>
        <a href="family-tree.html">Family Tree</a>
        <a href="gallery.html">Gallery</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>  <main class="container">
    <article class="card">
      <h2>Gallery</h2>
      <p class="lead">Period images and atmosphere (public domain or stock placeholders). Replace with your own images.</p>
      <div class="gallery-grid">
        <img src="https://upload.wikimedia.org/wikipedia/commons/3/37/Portrait_of_a_lady_by_Frans_Hals.jpg" alt="portrait 1">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6d/English_Country_House_%28cropped%29.jpg" alt="manor">
        <img src="https://upload.wikimedia.org/wikipedia/commons/1/11/Old_Medieval_Town.jpg" alt="town">
        <img src="https://upload.wikimedia.org/wikipedia/commons/4/4d/17th_century_interior.jpg" alt="interior">
        <img src="https://upload.wikimedia.org/wikipedia/commons/8/8b/Portrait_of_a_gentleman.jpg" alt="portrait 2">
        <img src="https://upload.wikimedia.org/wikipedia/commons/a/ac/17th-century-garden.jpg" alt="garden">
      </div>
    </article>
  </main>  <footer class="site-footer">
    <div class="container">&copy; Montaque Family — Demo site.</div>
  </footer>
</body>
</html><!-- FILE: contact.html --><!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Montaque Family — Contact</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Montaque Family</h1>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="history.html">History</a>
        <a href="family-tree.html">Family Tree</a>
        <a href="gallery.html">Gallery</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>  <main class="container">
    <article class="card">
      <h2>Contact</h2>
      <p class="lead">This demo uses a simple mailto link and an optional FormSubmit integration (works without backend).</p><h3>Email</h3>
  <p><a href="mailto:montaque@example.com">montaque@example.com</a></p>

  <h3>Contact form (FormSubmit)</h3>
  <p>If you want form submissions without server code, replace the FORM_ACTION below with your FormSubmit endpoint.</p>

  <form action="https://formsubmit.co/youremail@example.com" method="POST" class="contact-form">
    <input name="name" placeholder="Name" required>
    <input type="email" name="email" placeholder="Email" required>
    <textarea name="message" rows="5" placeholder="Message"></textarea>
    <button class="btn" type="submit">Send</button>
  </form>

  <p class="muted">(This form will work once you change the action to your FormSubmit address or hook it to your backend.)</p>
</article>

  </main>  <footer class="site-footer">
    <div class="container">&copy; Montaque Family — Demo site.</div>
  </footer>
</body>
</html><!-- FILE: style.css -->:root{--bg:#071026;--card:#0b1220;--accent:#c59f6b;--muted:#9aa7b8;--text:#f4f6f9} *{box-sizing:border-box} body{margin:0;font-family:Inter,Segoe UI,Arial,sans-serif;background:linear-gradient(180deg,var(--bg),#0b1220);color:var(--text);-webkit-font-smoothing:antialiased} .container{max-width:980px;margin:0 auto;padding:20px} .site-header{border-bottom:1px solid rgba(255,255,255,0.03);padding:22px 0} .brand{margin:0;font-size:26px;color:var(--accent);font-weight:700} .main-nav{margin-top:8px} .main-nav a{margin-right:12px;color:var(--muted);text-decoration:none;padding:6px 10px;border-radius:8px} .main-nav a:hover{background:rgba(255,255,255,0.02);color:var(--text)} .hero{padding:20px;border-radius:12px;background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));box-shadow:0 8px 32px rgba(2,6,23,0.6)} .lead{color:var(--muted)} .cta{margin-top:12px} .btn{display:inline-block;background:var(--accent);color:#071021;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:600} .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.03);color:var(--text)} .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:18px} .card{padding:16px;border-radius:10px;background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));box-shadow:0 6px 20px rgba(2,6,23,0.6)} .timeline{padding-left:18px} .tree-wrap{overflow:auto;padding:8px;background:rgba(255,255,255,0.01);border-radius:8px;margin-top:10px} .gallery-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:12px} .gallery-grid img{width:100%;height:160px;object-fit:cover;border-radius:8px} .contact-form{display:flex;flex-direction:column;gap:8px;max-width:520px} .contact-form input,.contact-form textarea{padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:var(--text)} .site-footer{padding:18px 0;text-align:center;color:var(--muted);font-size:13px} .muted{color:var(--muted);font-size:13px} @media(max-width:880px){.grid{grid-template-columns:1fr}.gallery-grid{grid-template-columns:repeat(2,1fr)}.brand{font-size:20px}}
