<!doctype html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Arial, sans-serif;
      color: white;
      background: linear-gradient(135deg, #6a11cb, #2575fc, #00c6ff);
      background-size: 300% 300%;
      animation: gradient 9s ease infinite;
    }

    @keyframes gradient {
      0%, 100% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
    }

    nav {
      display: flex;
      justify-content: space-between;
      padding: 22px 8%;
    }

    .logo { font-size: 24px; font-weight: bold; }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 18px;
    }

    .hero {
      min-height: 80vh;
      display: grid;
      place-items: center;
      padding: 30px;
      text-align: center;
    }

    .card {
      max-width: 650px;
      padding: 48px 35px;
      border: 1px solid rgba(255,255,255,.35);
      border-radius: 24px;
      background: rgba(255,255,255,.15);
      backdrop-filter: blur(12px);
      box-shadow: 0 20px 45px rgba(0,0,0,.2);
    }

    h1 { font-size: clamp(2.2rem, 6vw, 4rem); margin: 0 0 16px; }
    p { font-size: 18px; line-height: 1.6; }

    button {
      margin-top: 14px;
      padding: 14px 28px;
      border: none;
      border-radius: 30px;
      background: white;
      color: #2575fc;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }
  </style>
</head>

<body>
  <nav>
    <div class="logo">MySite</div>
    <div>
      <a href="#">Home</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <main class="hero">
    <section class="card">
      <h1>Welcome to My Website</h1>
      <p>Yeh meri modern gradient-theme website hai.</p>
      <button onclick="alert('Welcome!')">Get Started</button>
    </section>
  </main>
</body>
</html>
