# Marathi-Updates-<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Marathi Updates — सरकारी योजना व माहिती</title>
  <style>
    :root {
      --bg:#f6f7fb;
      --card:#ffffff;
      --accent:#0b6fb0;
      --muted:#6b7280;
      font-family: "Inter", "Noto Sans Devanagari", sans-serif;
    }
    body { margin:0; background:var(--bg); color:#111; line-height:1.6; }
    header, footer { background:var(--card); padding:16px; box-shadow:0 2px 6px rgba(0,0,0,0.05); }
    header nav a { margin:0 12px; color:var(--accent); text-decoration:none; font-weight:600; }
    .container { max-width:900px; margin:auto; padding:24px; }
    h1 { color:var(--accent); font-size:28px; margin-top:0; }
    .lang-note { color:var(--muted); font-size:14px; margin-bottom:24px; }
    .welcome { background:var(--card); padding:24px; border-radius:10px; box-shadow:0 4px 12px rgba(0,0,0,0.05); }
    .btn { display:inline-block; background:var(--accent); color:#fff; padding:10px 16px; border-radius:8px; text-decoration:none; font-weight:600; }
    footer { text-align:center; color:var(--muted); font-size:13px; margin-top:20px; }
  </style>
</head>
<body>
  <header>
    <nav>
      <a href="index.html">होम</a>
      <a href="schemes.html">योजनाएँ</a>
      <a href="contact.html">संपर्क</a>
    </nav>
  </header>

  <div class="container">
    <div class="welcome">
      <h1>स्वागत आहे • स्वागत है</h1>
      <p class="lang-note">This portal provides information on government schemes in both Marathi and Hindi.</p>
      <p><strong>मराठी:</strong> येथे तुम्हाला महाराष्ट्रातील विविध सरकारी योजना, अर्ज प्रक्रिया आणि लाभ याची माहिती मिळेल.</p>
      <p><strong>हिंदी:</strong> यहाँ आपको महाराष्ट्र की सरकारी योजनाओं की जानकारी, आवेदन प्रक्रिया और लाभ के बारे में बताया जाएगा।</p>
      <a class="btn" href="schemes.html">सरकारी योजनाएँ देखें</a>
    </div>
  </div>

  <footer>
    © <span id="year"></span> Marathi Updates • Powered by Dropadd Technology Solutions Pvt Ltd.
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
