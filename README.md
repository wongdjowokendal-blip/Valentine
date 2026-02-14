# Valentine
for my bubub
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg, #ffd6e8, #ffe5d9);
  overflow: hidden;
  text-align: center;
}

.container {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}

.card {
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.1);
  width: 90%;
  max-width: 400px;
  position: relative;
}

h1 {
  font-family: 'Playfair Display', serif;
  font-size: 28px;
  margin-bottom: 20px;
}

p {
  font-size: 15px;
  color: #555;
}

button {
  margin: 10px;
  padding: 12px 25px;
  border-radius: 30px;
  border: none;
  font-size: 16px;
  cursor: pointer;
  transition: 0.3s ease;
}

#yesBtn {
  background: linear-gradient(45deg, #ff4d88, #ff80aa);
  color: white;
}

#yesBtn:hover {
  transform: scale(1.1);
}

#noBtn {
  background: white;
  border: 2px solid #ff4d88;
  color: #ff4d88;
  position: absolute;
}

.message {
  display: none;
  margin-top: 20px;
  font-size: 18px;
  color: #ff4d88;
  animation: fadeIn 1s ease forwards;
}

@keyframes fadeIn {
  from {opacity:0;}
  to {opacity:1;}
}

.heart {
  position: fixed;
  color: rgba(255,0,100,0.3);
  animation: float 6s linear infinite;
}

@keyframes float {
  from {transform: translateY(100vh);}
  to {transform: translateY(-10vh);}
}
</style>
</head>

<body>

<div class="container">
  <div class="card">
    <h1>Will you be my Valentine? 💞</h1>
    <p>You make my world softer and brighter every single day.</p>
    <button id="yesBtn">YES 💗</button>
    <button id="noBtn">NO 🤍</button>
    <div class="message" id="message">
      You just made me the happiest person alive 🥹💖  
      Happy Valentine's Day, my love 🌹✨
    </div>
  </div>
</div>

<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const message = document.getElementById("message");

noBtn.addEventListener("mouseover", () => {
  const x = Math.random() * 300 - 150;
  const y = Math.random() * 200 - 100;
  noBtn.style.transform = `translate(${x}px, ${y}px)`;
});

yesBtn.addEventListener("click", () => {
  message.style.display = "block";
  createHearts();
});

function createHearts() {
  for (let i = 0; i < 30; i++) {
    let heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💖";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = Math.random() * 20 + 10 + "px";
    heart.style.animationDuration = Math.random() * 3 + 3 + "s";
    document.body.appendChild(heart);
  }
}
</script>

</body>
</html>
