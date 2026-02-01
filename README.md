# To-my-princess-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Fariha 💖</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ffafbd, #ffc3a0);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Segoe UI', sans-serif;
      text-align: center;
      color: #fff;
    }
    .card {
      background: rgba(255, 255, 255, 0.15);
      padding: 40px;
      border-radius: 25px;
      max-width: 400px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.2);
    }
    h1 {
      font-size: 32px;
      margin-bottom: 10px;
    }
    p {
      font-size: 18px;
      line-height: 1.5;
    }
    button {
      margin: 15px;
      padding: 12px 25px;
      font-size: 18px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
    }
    .yes {
      background: #ff4d6d;
      color: white;
    }
    .no {
      background: #fff;
      color: #ff4d6d;
      position: absolute;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>💖 Hi Fariha 💖</h1>
    <p>
      I made this just for you.<br><br>
      You are my favorite person,<br>
      my comfort, my smile,<br>
      and the most beautiful part of my life 💗<br><br>
      Every day with you feels special.<br>
      My heart chose you — always.
    </p>

    <h2>Will you be my Valentine? 💘</h2>

    <button class="yes" onclick="yesClicked()">YES 💖</button>
    <button class="no" id="noBtn" onmouseover="moveNo()">No 🙈</button>
  </div>

  <script>
    function yesClicked() {
      document.body.innerHTML = `
        <div style="
          height:100vh;
          display:flex;
          align-items:center;
          justify-content:center;
          background:linear-gradient(135deg,#ff758c,#ff7eb3);
          color:white;
          font-family:sans-serif;
          text-align:center;
          padding:40px;">
          <div>
            <h1>🥹💍 SHE SAID YES 💖</h1>
            <p style="font-size:22px;">
              Thank you for choosing me, Fariha.<br>
              I promise to cherish you,<br>
              today and always ❤️
            </p>
          </div>
        </div>`;
    }

    function moveNo() {
      const btn = document.getElementById("noBtn");
      btn.style.top = Math.random() * 80 + "vh";
      btn.style.left = Math.random() * 80 + "vw";
    }
  </script>

</body>
</html>
