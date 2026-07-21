<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Gradient Theme</title>

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      font-family: Arial, sans-serif;
      color: white;
      background: linear-gradient(135deg, #ff512f, #dd2476, #7f00ff);
      background-size: 300% 300%;
      animation: gradient 9s ease infinite;
    }

    @keyframes gradient {
      0%, 100% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
    }

    .card {
      width: min(90%, 580px);
      padding: 48px 36px;
      text-align: center;
      border: 1px solid rgba(255, 255, 255, .35);
      border-radius: 24px;
      background: rgba(255, 255, 255, .14);
      backdrop-filter: blur(14px);
      box-shadow: 0 20px 45px rgba(0, 0, 0, .22);
    }

    h1 { margin-top: 0; font-size: 2.5rem; }

    p { opacity: .9; line-height: 1.6; }

    button {
      margin-top: 16px;
      padding: 13px 26px;
      border: 0;
      border-radius: 999px;
      background: white;
      color: #7f00ff;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover { transform: scale(1.05); }
  </style>
</head>

<body>
  <main class="card">
    <h1>Gradient Website</h1>
    <p>Simple, modern, animated gradient theme.</p>
    <button onclick="alert('Welcome!')">Get Started</button>
  </main>
</body>
</html>
