!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Business Design</title>
  <style>
    :root {
      --primary: #1d4ed8;
      --secondary: #f8fafc;
      --accent: #0ea5e9;
      --text: #0f172a;
      --muted: #475569;
      --radius: 18px;
      font-family: "Inter", system-ui, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
      color: var(--text);
      line-height: 1.6;
    }

    .page {
      max-width: 1100px;
      margin: 0 auto;
      padding: 40px 24px;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      margin-bottom: 48px;
    }

    .logo {
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--primary);
    }

    nav a {
      color: var(--text);
      text-decoration: none/color(srgb red green blue)
      margin-left: 24px;
      font-weight: 500;
    }

    .hero {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 40px;
      align-items: center;
    }

    .hero h1 {
      font-size: clamp(2.8rem, 4vw, 4.5rem);
      margin-bottom: 24px;
      max-width: 610px;
    }

    .hero p {
      max-width: 520px;
      color: var(--muted);
      margin-bottom: 30px;
    }

    .buttons {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 14px 26px;
      border-radius: 999px;
      font-weight: 600;
      border: none;
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-primary {
      background: var(--primary);
      color: rgb(88, 5, 5);
      box-shadow: 0 20px 45px rgba(21, 78, 212, 0.12);
    }

    .btn-secondary {
      background: rgb(206, 147, 10);
      color: var(--text);
      border: 1px solid #dfa60b;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .hero-image {
      position: relative;
      display: grid;
      gap: 16px;
    }

    .card {
      background: rgb(236, 11, 11);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: 0 25px 60px rgba(15, 23, 42, 0.08);
    }

    .card h3 {
      margin-bottom: 16px;
      font-size: 1.1rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.95rem;
      line-height: 1.75;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 16px;
      margin-top: 24px;
    }

    .stat {
      background: #eef2ff;
      border-radius: 16px;
      padding: 18px;
      text-align: center;
    }

    .stat strong {
      display: block;
      font-size: 1.5rem;
      color: var(--primary);
    }

    .stat span {
      color: var(--muted);
      font-size: 0.95rem;
    }

    footer {
      margin-top: 60px;
      padding-top: 24px;
      border-top: 1px solid #e2e8f0;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      color: var(--muted);
      font-size: 0.95rem;
    }

    @media (max-width: 900px) {
      .hero {
        grid-template-columns: 1fr;
      }
      nav {
        display: none;
      }
    }

    @media (max-width: 640px) {
      header,
      .hero {
        gap: 20px;
      }
      .stats {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <header>
      <div class="logo">BizCraft</div>
      <nav>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <section class="hero">
      <div>
        <h1>Modern business design for ambitious teams.</h1>
        <p>Build trust, grow revenue, and deliver polished digital experiences with a smart business design system.</p>
        <div class="buttons">
          <button class="btn btn-primary">Get Started</button>
          <button class="btn btn-secondary">View Portfolio</button>
        </div>
      </div>

      <div class="hero-image">
        <div class="card">
          <h3>Design strategy built for growth</h3>
          <p>We combine research, brand design, and creative systems to help companies stand out and scale quickly.</p>
        </div>

        <div class="stats">
          <div class="stat">
            <strong>120+</strong>
            <span>Projects delivered</span>
          </div>
          <div class="stat">
            <strong>8.5/10</strong>
            <span>Client satisfaction</span>
          </div>
          <div class="stat">
            <strong>24/7</strong>
            <span>Support available</span>
          </div>
        </div>
      </div>
    </section>

    <footer>
      <div>© 2026 BizCraft Agency</div>
      <div>Trusted by startups, SaaS, and premium brands.</div>
    </footer>
  </div>
</body>
</html>
