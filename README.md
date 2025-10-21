<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>For "A"kriti 💌</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ffd6e8, #ffe6f2);
      font-family: "Poppins", sans-serif;
      overflow: hidden;
    }

    h1 {
      font-size: 2.5rem;
      color: #ff4da6;
      text-shadow: 0 0 10px #fff, 0 0 20px #ff4da6;
      animation: float 3s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }

    button {
      background-color: #ff80bf;
      color: white;
      border: none;
      padding: 15px 30px;
      border-radius: 30px;
      font-size: 1.2rem;
      cursor: pointer;
      box-shadow: 0 0 15px #ffb3d9;
      transition: all 0.3s ease;
      animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.05); }
      100% { transform: scale(1); }
    }

    button:hover {
      background-color: #ff4da6;
    }

    .letter {
      display: none;
      background: white;
      border-radius: 20px;
      padding: 30px;
      box-shadow: 0 0 30px rgba(255, 105, 180, 0.5);
      text-align: center;
      max-width: 90%;
      animation: fadeIn 2s ease forwards;
      position: relative;
    }

    .letter p {
      font-size: 1.2rem;
      color: #ff3385;
      line-height: 1.8;
      margin: 10px 0;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .hearts {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      z-index: -1;
    }

    .hearts span {
      position: absolute;
      display: block;
      color: #ff66b2;
      font-size: 20px;
      animation: rise 5s linear infinite;
      opacity: 0.8;
    }

    @keyframes rise {
      0% { transform: translateY(100vh) scale(0.5); opacity: 0.5; }
      100% { transform: translateY(-10vh) scale(1); opacity: 0; }
    }
  </style>
</head>
<body>

  <h1>hiee "A"kriti 💕</h1>
  <button onclick="openLetter()">Tap here to open your letter 💌</button>

  <div class="letter" id="letter">
    <div class="hearts" id="hearts"></div>
    <p>I am so sorry 😔</p>
    <p>This won’t happen again 💞</p>
    <p>I love you a lot ❤️</p>
    <p>Thank you for always being patient with me.</p>
    <p>You’re my peace, my happiness, and my favorite person in the world.</p>
    <p>I promise to always make you smile 💫</p>
  </div>

  <script>
    function openLetter() {
      document.querySelector("button").style.display = "none";
      document.querySelector("h1").style.display = "none";
      const letter = document.getElementById("letter");
      letter.style.display = "block";
      createHearts();
    }

    function createHearts() {
      const hearts = document.getElementById("hearts");
      for (let i = 0; i < 30; i++) {
        let span = document.createElement("span");
        span.innerHTML = "❤️";
        span.style.left = Math.random() * 100 + "%";
        span.style.animationDelay = Math.random() * 5 + "s";
        hearts.appendChild(span);
      }
    }
  </script>

</body>
</html>
