# pobeda-site
Фитнес link-in-bio: Победа будет за нами 💪"
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Победа будет за нами 💪</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700;800&display=swap" rel="stylesheet">
  <style>
    * { margin:0; padding:0; box-sizing:border-box; }
    body { 
      background: linear-gradient(135deg, #0f0c29, #302b63, #24243e); 
      color: #fff; 
      font-family: 'Montserrat', sans-serif; 
      text-align: center; 
      padding: 30px 15px; 
      min-height: 100vh;
    }
    .header-img {
      width: 180px; height: 180px; border-radius: 50%; 
      margin: 0 auto 20px; 
      background: url('https://i.ibb.co/3d9v3vS/image.png') center/cover no-repeat;
      border: 5px solid #00ff99;
      box-shadow: 0 0 30px rgba(0, 255, 153, 0.6);
      animation: pulse 2s infinite;
    }
    @keyframes pulse { 0%,100% { box-shadow: 0 0 20px rgba(0,255,153,0.5); } 50% { box-shadow: 0 0 40px rgba(0,255,153,0.9); } }
    h1 { font-size: 26px; font-weight: 800; margin-bottom: 8px; text-shadow: 0 2px 10px rgba(0,0,0,0.5); }
    p { font-size: 16px; margin-bottom: 30px; color: #a0f1ea; }
    .links { max-width: 380px; margin: 0 auto; }
    .btn { 
      display: block; 
      padding: 16px; 
      margin: 14px 0; 
      border-radius: 16px; 
      font-weight: 700; 
      font-size: 17px; 
      text-decoration: none; 
      color: white; 
      box-shadow: 0 6px 20px rgba(0,0,0,0.4); 
      transition: all 0.3s ease;
      position: relative; overflow: hidden;
    }
    .btn:before {
      content: ''; position: absolute; top: 0; left: -100%; width: 100%; height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
      transition: 0.5s;
    }
    .btn:hover:before { left: 100%; }
    .btn:hover { transform: translateY(-4px); box-shadow: 0 10px 25px rgba(0,0,0,0.5); }
    .footer { margin-top: 40px; font-size: 14px; color: #00ff99; font-weight: 600; }
  </style>
</head>
<body>

  <!-- НОВАЯ АВАТАРКА (уже встроена) -->
  <div class="header-img"></div>

  <h1>Победа будет за нами 💪</h1>
  <p>Тренировки • Питание • Непобедимая сила</p>

  <div class="links">
    
    <a href="https://youtube.com/@Yoouztgg" target="_blank" class="btn" style="background:#ff0000;">
      📺 YouTube — мощные тренировки
    </a>

    <a href="https://instagram.com/nikita7000155" target="_blank" class="btn" style="background:linear-gradient(45deg,#f09433,#e6683c,#dc2743,#cc2366,#bc1888);">
      📸 Instagram — трансформация
    </a>

    <a href="https://t.me/testeron7000" target="_blank" class="btn" style="background:#229ED9;">
      ✈️ Telegram — программы + чат
    </a>

    <a href="https://vk.com/club233626786" target="_blank" class="btn" style="background:#4680C2;">
      🌐 ВКонтакте — армия сильных
    </a>

  </div>

  <div class="footer">
    🔥 ВСТУПАЙ В РЯДЫ ПОБЕДИТЕЛЕЙ — СЕЙЧАС!
  </div>

</body>
</html>
