<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aidil Fikri Pratama | Portfolio</title>
  <style>
    :root{
      --bg:#070816;
      --panel:rgba(13,16,38,.78);
      --panel-2:rgba(255,255,255,.04);
      --text:#eef2ff;
      --muted:#b7c0ff;
      --line:rgba(167,139,250,.18);
      --purple:#8b5cf6;
      --blue:#38bdf8;
      --glow:0 0 40px rgba(139,92,246,.18), 0 0 60px rgba(56,189,248,.12);
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      color:var(--text);
      background:
        radial-gradient(circle at top left, rgba(139,92,246,.18), transparent 30%),
        radial-gradient(circle at top right, rgba(56,189,248,.16), transparent 28%),
        linear-gradient(180deg, #050611 0%, #0a0c1c 40%, #070816 100%);
    }
    .wrap{width:min(1120px,92%);margin:0 auto;padding:28px 0 64px}
    .nav{
      display:flex;justify-content:space-between;align-items:center;gap:16px;
      padding:14px 18px;border:1px solid var(--line);border-radius:18px;
      background:rgba(10,12,28,.6);backdrop-filter:blur(12px);box-shadow:var(--glow)
    }
    .brand{font-weight:700;letter-spacing:.2px}
    .nav a{color:var(--muted);text-decoration:none;font-size:14px}
    .hero{padding:76px 0 42px}
    .chip{
      display:inline-flex;align-items:center;gap:10px;
      padding:8px 14px;border-radius:999px;border:1px solid var(--line);
      background:linear-gradient(90deg, rgba(139,92,246,.16), rgba(56,189,248,.12));
      color:#dbeafe;font-size:14px
    }
    .dot{width:8px;height:8px;border-radius:999px;background:linear-gradient(90deg,var(--purple),var(--blue))}
    h1{font-size:clamp(38px,7vw,72px);line-height:1.03;margin:18px 0 14px;max-width:900px}
    .sub{max-width:760px;color:var(--muted);font-size:18px;line-height:1.8}
    .grid{display:grid;grid-template-columns:repeat(12,1fr);gap:18px;margin-top:28px}
    .card{
      background:linear-gradient(180deg, rgba(13,16,38,.88), rgba(10,12,28,.78));
      border:1px solid var(--line);border-radius:24px;padding:24px;box-shadow:var(--glow)
    }
    .about{grid-column:span 7}
    .contact{grid-column:span 5}
    .project{grid-column:span 12}
    h2{margin:0 0 12px;font-size:24px}
    p{margin:0 0 12px;color:var(--muted);line-height:1.8}
    .tags{display:flex;flex-wrap:wrap;gap:10px;margin-top:14px}
    .tag{
      padding:8px 12px;border-radius:999px;
      background:rgba(255,255,255,.04);border:1px solid var(--line);color:#dbeafe;font-size:14px
    }
    .projects{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .box{
      min-height:190px;padding:20px;border-radius:20px;border:1px solid var(--line);
      background:linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.02));
    }
    .box h3{margin:0 0 10px;font-size:20px}
    .meta{font-size:13px;color:#c4b5fd;margin-bottom:12px}
    .box ul{margin:0;padding-left:18px;color:var(--muted);line-height:1.9}
    .btns{display:flex;flex-wrap:wrap;gap:12px;margin-top:18px}
    .btn{
      display:inline-flex;align-items:center;justify-content:center;gap:8px;
      padding:12px 16px;border-radius:14px;text-decoration:none;color:var(--text);
      border:1px solid var(--line);background:rgba(255,255,255,.04)
    }
    .btn.primary{background:linear-gradient(90deg,var(--purple),var(--blue));border:none;color:white}
    .footer{padding:24px 0 0;text-align:center;color:#9aa4da;font-size:14px}
    .mini{font-size:13px;color:#9aa4da}
    @media (max-width:900px){.about,.contact{grid-column:span 12}.projects{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <main class="wrap">
    <header class="nav">
      <div class="brand">Aidil Fikri Pratama</div>
      <nav style="display:flex;gap:18px;flex-wrap:wrap;justify-content:flex-end">
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <section class="hero">
      <div class="chip"><span class="dot"></span> Content Creator • Social Media Creative • Photographer</div>
      <h1>Menciptakan konten yang bersih, kuat, dan punya karakter brand.</h1>
      <p class="sub">Saya berfokus pada pembuatan konten visual, storytelling, dan pengelolaan media sosial untuk brand lokal, komunitas, dan project kreatif dengan gaya minimalis yang tetap terasa modern.</p>
      <div class="btns">
        <a class="btn primary" href="https://instagram.com/fikrypratama__" target="_blank" rel="noreferrer">Lihat Instagram</a>
        <a class="btn" href="#projects">Lihat Project</a>
      </div>
    </section>

    <section class="grid">
      <article id="about" class="card about">
        <h2>Tentang Saya</h2>
        <p>Saya punya pengalaman di bidang konten kreator, social media, dan visual storytelling. Fokus saya adalah membuat konten yang rapi, relevan, dan enak dilihat, terutama untuk brand yang ingin terlihat lebih kuat di ruang digital.</p>
        <p>Dengan pendekatan yang sederhana namun strategis, saya membantu brand tampil konsisten melalui foto, video pendek, copy, dan arah konten yang lebih terstruktur.</p>
        <div class="tags">
          <span class="tag">Content Strategy</span>
          <span class="tag">Photography</span>
          <span class="tag">Video Editing</span>
          <span class="tag">Social Media Management</span>
          <span class="tag">Creative Direction</span>
        </div>
      </article>

      <article id="contact" class="card contact">
        <h2>Kontak</h2>
        <p class="mini">Portofolio dan akun terkait:</p>
        <ul style="margin:0;padding-left:18px;color:var(--muted);line-height:1.9">
          <li><a href="https://instagram.com/mainkeserang" target="_blank" rel="noreferrer">@mainkeserang</a></li>
          <li><a href="https://instagram.com/kontenin.studio" target="_blank" rel="noreferrer">@kontenin.studio</a></li>
          <li><a href="https://www.tiktok.com/@jamistirahat.id?is_from_webapp=1&sender_device=pc" target="_blank" rel="noreferrer">@jamistirahat.id</a></li>
        </ul>
        <div style="margin-top:18px;padding:14px;border-radius:16px;background:var(--panel-2);border:1px solid var(--line)">
          <p style="margin:0;color:#dbeafe">Siap untuk project konten, branding, dan visual social media.</p>
        </div>
      </article>

      <article id="projects" class="card project">
        <h2>Featured Projects</h2>
        <div class="projects">
          <div class="box">
            <h3>Main Ke Serang</h3>
            <div class="meta">@mainkeserang</div>
            <ul>
              <li>Konten rekomendasi tempat dan kuliner.</li>
              <li>Menonjolkan vibe kota Serang.</li>
              <li>Visual lokal yang engaging.</li>
            </ul>
          </div>
          <div class="box">
            <h3>Kontenin Studio</h3>
            <div class="meta">@kontenin.studio</div>
            <ul>
              <li>Social media management.</li>
              <li>Produksi konten dari konsep sampai eksekusi.</li>
              <li>Fokus pada konten brand yang konsisten.</li>
            </ul>
          </div>
          <div class="box">
            <h3>Jam Istirahat</h3>
            <div class="meta">@jamistirahat_</div>
            <ul>
              <li>Project visual dengan pendekatan kreatif.</li>
              <li>Konten ringan, clean, dan mudah diingat.</li>
              <li>Cocok untuk gaya branding minimalis.</li>
            </ul>
          </div>
        </div>
      </article>
    </section>

    <div class="footer">© 2026 Aidil Fikri Pratama</div>
  </main>
</body>
</html>
