<img width="1080" height="2340" alt="1000050513" src="https://github.com/user-attachments/assets/a167bded-ddf4-41f0-9b21-a95672e27071" />
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Just for you 💖</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  text-align: center;
  background: black;
  color: white;
  overflow: hidden;
}

/* INTRO */
#intro {
  position: fixed;
  width: 100%;
  height: 100%;
  background: black;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 30px;
  animation: fadeOut 3s forwards 3s;
}

@keyframes fadeOut {
  to { opacity: 0; visibility: hidden; }
}

.container {
  margin-top: 20vh;
  padding: 20px;
}

button {
  width: 80%;
  padding: 15px;
  margin: 10px;
  font-size: 18px;
  border-radius: 15px;
  border: none;
}

#yes { background: #ff4d6d; color: white; }
#no { background: white; }

iframe {
  width: 90%;
  height: 200px;
  border-radius: 15px;
  border: none;
  margin-top: 20px;
}
</style>
</head>

<body>

<div id="intro">💖 Date me? 💖</div>

<div class="container">
  <h1>Date me? 💘</h1>
  <button id="yes">Тийм 😍</button>
  <button id="no">Үгүй 😅</button>
</div>

<audio id="music" src="https://youtu.be/MsNM7BP0I0M?si=DADZDGlV6wp64GtN

<script>
const noBtn = document.getElementById("no");
const yesBtn = document.getElementById("yes");
const music = document.getElementById("music");

// NO зугтана 😂
function moveBtn() {
  noBtn.style.position = "absolute";
  noBtn.style.left = Math.random() * (window.innerWidth - 100) + "px";
  noBtn.style.top = Math.random() * (window.innerHeight - 50) + "px";
}
noBtn.addEventListener("touchstart", moveBtn);
noBtn.addEventListener("mouseover", moveBtn);

// YES дарахад
yesBtn.onclick = () => {
  document.body.innerHTML = `
    <h1 style="margin-top:20vh;"> 谢谢，美丽的女孩.❤️</h1>
    <h2>📅 Баасан 19:00</h2>

    <!-- MAP -->
    <iframe src="https://maps.app.goo.gl/6QaGr3QiT9XtLcBv9"></iframe>

    <br><br>
    <button onclick="sendMsg()">🤭😈 💬</button>
  `;

  music.play();
};

// Messenger / WhatsApp auto message
function sendMsg() {
  let text = encodeURIComponent("🔥Let's go🔥");
  window.open("https://wa.me/?text=" + text);
}
</script>

</body>
</html>
