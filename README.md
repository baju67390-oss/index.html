# index.html<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="theme-color" content="#170d18">
<meta name="description" content="Pusat Rehabilitasi Hati Patah 💔">
<title>Pusat Rehabilitasi Hati Patah 💔</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap');

:root {
  --bg: #130b15;
  --bg2: #26101f;
  --card: rgba(255,255,255,.075);
  --card2: rgba(255,255,255,.11);
  --line: rgba(255,255,255,.13);
  --text: #fff7fb;
  --muted: #c9aebc;
  --pink: #ff7faa;
  --pink2: #ff4d87;
  --red: #ff6175;
  --green: #7ee0ae;
  --shadow: rgba(255,72,132,.22);
}

body.light {
  --bg: #fff1f6;
  --bg2: #ffdce9;
  --card: rgba(255,255,255,.66);
  --card2: rgba(255,255,255,.82);
  --line: rgba(80,20,50,.12);
  --text: #40152a;
  --muted: #805469;
  --shadow: rgba(190,50,100,.18);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  -webkit-tap-highlight-color: transparent;
}

html {
  scroll-behavior: smooth;
}

body {
  min-height: 100vh;
  overflow-x: hidden;
  color: var(--text);
  font-family: "Nunito", sans-serif;
  background:
    radial-gradient(circle at 10% 5%, rgba(255,75,135,.16), transparent 28%),
    radial-gradient(circle at 90% 85%, rgba(173,75,180,.13), transparent 30%),
    linear-gradient(145deg,var(--bg),var(--bg2));
  transition: background .4s,color .4s;
}

/* ==============================
   BACKGROUND
============================== */

.background-glow {
  position: fixed;
  width: 300px;
  height: 300px;
  border-radius: 50%;
  filter: blur(90px);
  opacity: .14;
  pointer-events: none;
  z-index: -3;
}

.glow-a {
  top: -120px;
  left: -100px;
  background: #ff3d81;
}

.glow-b {
  right: -120px;
  bottom: -120px;
  background: #9d51d0;
}

.grid {
  position: fixed;
  inset: 0;
  opacity: .025;
  pointer-events: none;
  z-index: -2;
  background-image:
    linear-gradient(rgba(255,255,255,.5) 1px,transparent 1px),
    linear-gradient(90deg,rgba(255,255,255,.5) 1px,transparent 1px);
  background-size: 35px 35px;
}

/* ==============================
   FLOATING HEARTS
============================== */

.floating {
  position: fixed;
  bottom: -50px;
  pointer-events: none;
  opacity: .25;
  z-index: -1;
  animation: floatUp linear forwards;
}

@keyframes floatUp {
  to {
    transform: translateY(-115vh) rotate(25deg);
    opacity: 0;
  }
}

/* ==============================
   TOP BAR
============================== */

.topbar {
  width: min(930px,92%);
  margin: 16px auto 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  font-size: 12px;
  font-weight: 900;
  letter-spacing: .5px;
  opacity: .9;
}

.tools {
  display: flex;
  gap: 7px;
}

.tool {
  border: 1px solid var(--line);
  background: var(--card);
  color: var(--text);
  width: 39px;
  height: 34px;
  border-radius: 50px;
  cursor: pointer;
  backdrop-filter: blur(12px);
  transition: .2s;
}

.tool:hover {
  transform: translateY(-2px);
}

/* ==============================
   MAIN
============================== */

.app {
  width: min(930px,92%);
  margin: 20px auto 35px;
}

.dots {
  display: flex;
  justify-content: center;
  gap: 7px;
  margin-bottom: 17px;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 20px;
  background: rgba(255,255,255,.2);
  transition: .3s;
}

.dot.active {
  width: 28px;
  background: var(--pink);
  box-shadow: 0 0 15px var(--shadow);
}

/* ==============================
   SLIDES
============================== */

.slide {
  display: none;
  animation: slideIn .45s ease;
}

.slide.active {
  display: block;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(25px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* ==============================
   HERO
============================== */

.hero {
  min-height: 72vh;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  text-align: center;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 7px 12px;
  border: 1px solid rgba(255,127,170,.2);
  border-radius: 50px;
  background: rgba(255,127,170,.1);
  color: var(--pink);
  font-size: 11px;
  font-weight: 900;
  margin-bottom: 17px;
}

.big-heart {
  font-size: 78px;
  margin-bottom: 10px;
  filter: drop-shadow(0 15px 30px var(--shadow));
  animation: heartbeat 1.5s infinite;
}

@keyframes heartbeat {
  0%,100% { transform: scale(1); }
  15% { transform: scale(1.13); }
  30% { transform: scale(1); }
  45% { transform: scale(1.08); }
}

h1 {
  font-size: clamp(35px,8vw,65px);
  line-height: .98;
  letter-spacing: -2.5px;
  font-weight: 900;
}

h2 {
  font-size: clamp(28px,6vw,46px);
  line-height: 1;
  letter-spacing: -1.3px;
  font-weight: 900;
}

.pink {
  color: var(--pink);
}

.subtitle {
  max-width: 590px;
  margin: 15px auto 24px;
  color: var(--muted);
  font-size: 15px;
  line-height: 1.6;
}

/* ==============================
   BUTTON
============================== */

.btn {
  border: 0;
  padding: 14px 20px;
  border-radius: 15px;
  background: linear-gradient(135deg,var(--pink),var(--pink2));
  color: white;
  font-family: inherit;
  font-size: 14px;
  font-weight: 900;
  cursor: pointer;
  box-shadow: 0 12px 30px var(--shadow);
  transition: transform .18s,box-shadow .18s;
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 16px 35px var(--shadow);
}

.btn:active {
  transform: scale(.95);
}

.btn.secondary {
  background: var(--card);
  border: 1px solid var(--line);
  color: var(--text);
  box-shadow: none;
}

.btn.danger {
  background: rgba(255,80,100,.11);
  color: #ff9cab;
  border: 1px solid rgba(255,80,100,.24);
  box-shadow: none;
}

/* ==============================
   DIAGNOSIS
============================== */

.diagnosis {
  display: none;
  width: min(470px,100%);
  margin-top: 23px;
  padding: 20px;
  text-align: left;
  border: 1px solid var(--line);
  border-radius: 23px;
  background: var(--card);
  backdrop-filter: blur(18px);
  box-shadow: 0 20px 50px rgba(0,0,0,.12);
  animation: pop .45s ease;
}

.diagnosis.show {
  display: block;
}

.diagnosis p {
  margin: 7px 0;
  font-size: 14px;
  font-weight: 900;
}

.diagnosis .btn {
  width: 100%;
  margin-top: 8px;
}

@keyframes pop {
  from {
    opacity: 0;
    transform: scale(.85);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.break {
  animation: breakHeart .7s ease forwards !important;
}

@keyframes breakHeart {
  0% { transform: scale(1); }
  25% { transform: scale(1.3) rotate(-7deg); }
  50% { transform: scale(.75) rotate(8deg); }
  75% { transform: scale(1.15) rotate(-3deg); }
  100% { transform: scale(1); }
}

/* ==============================
   SECTION
============================== */

.section-head {
  text-align: center;
  margin: 20px 0 25px;
}

.card {
  padding: 21px;
  margin-bottom: 14px;
  border: 1px solid var(--line);
  border-radius: 24px;
  background: var(--card);
  backdrop-filter: blur(17px);
  box-shadow: 0 18px 50px rgba(0,0,0,.1);
}

.question-no {
  color: var(--pink);
  font-size: 11px;
  font-weight: 900;
  text-transform: uppercase;
  margin-bottom: 6px;
}

.question {
  font-size: 18px;
  font-weight: 900;
  margin-bottom: 14px;
}

.options {
  display: grid;
  gap: 9px;
}

.option {
  width: 100%;
  padding: 13px;
  text-align: left;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: rgba(255,255,255,.025);
  color: var(--text);
  font-family: inherit;
  font-size: 13px;
  cursor: pointer;
  transition: .2s;
}

.option:hover {
  transform: translateX(4px);
  border-color: var(--pink);
}

.option.selected {
  border-color: var(--pink);
  background: rgba(255,127,170,.15);
  box-shadow: 0 5px 20px rgba(255,80,130,.08);
}

.center {
  text-align: center;
}

/* ==============================
   QUIZ RESULT
============================== */

.result {
  display: none;
  text-align: center;
}

.result.show {
  display: block;
  animation: pop .5s ease;
}

.result-emoji {
  font-size: 58px;
  margin-bottom: 5px;
}

.score {
  color: var(--pink);
  font-size: 52px;
  font-weight: 900;
  line-height: 1;
}

/* ==============================
   RECIPE
============================== */

.recipe {
  position: relative;
  overflow: hidden;
}

.recipe::after {
  content: "💊";
  position: absolute;
  top: 8px;
  right: 15px;
  font-size: 85px;
  opacity: .06;
}

.recipe h3 {
  font-size: 24px;
  margin-bottom: 12px;
}

.recipe-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 0;
  border-bottom: 1px dashed var(--line);
  font-size: 14px;
}

.recipe-row:last-child {
  border-bottom: 0;
}

.recipe-row b {
  min-width: 85px;
  color: var(--pink);
}

/* ==============================
   MOVE ON
============================== */

.move {
  text-align: center;
}

.progress-label {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  font-weight: 900;
  margin-bottom: 7px;
}

.progress {
  height: 15px;
  padding: 2px;
  overflow: hidden;
  border-radius: 30px;
  background: rgba(255,255,255,.1);
}

.progress-fill {
  width: 12%;
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg,var(--pink2),#ffb7ce);
  transition: width .8s cubic-bezier(.2,.8,.2,1);
}

.move-message {
  min-height: 25px;
  margin: 12px 0 14px;
  color: var(--muted);
  font-size: 13px;
  font-weight: 800;
}

/* ==============================
   RUNAWAY BUTTON
============================== */

.runaway {
  height: 180px;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

#loveBtn {
  position: relative;
}

/* ==============================
   CONFETTI
============================== */

.confetti {
  position: fixed;
  top: -20px;
  width: 8px;
  height: 13px;
  z-index: 9999;
  pointer-events: none;
  animation: confettiFall linear forwards;
}

@keyframes confettiFall {
  to {
    transform: translateY(110vh) rotate(720deg);
    opacity: 0;
  }
}

/* ==============================
   FALLING EMOJI
============================== */

.falling {
  position: fixed;
  top: -40px;
  z-index: 9999;
  pointer-events: none;
  font-size: 25px;
  animation: falling linear forwards;
}

@keyframes falling {
  to {
    transform: translateY(110vh) rotate(360deg);
    opacity: 0;
  }
}

/* ==============================
   FOOTER
============================== */

footer {
  width: min(700px,90%);
  margin: 25px auto 35px;
  text-align: center;
  color: var(--muted);
  font-size: 11px;
  line-height: 1.7;
}

/* ==============================
   MOBILE
============================== */

@media(max-width:600px) {

  .topbar {
    margin-top: 12px;
  }

  .app {
    width: 91%;
    margin-top: 16px;
  }

  .hero {
    min-height: 74vh;
  }

  .big-heart {
    font-size: 67px;
  }

  h1 {
    letter-spacing: -1.5px;
  }

  .subtitle {
    font-size: 14px;
  }

  .card {
    padding: 17px;
    border-radius: 20px;
  }

  .question {
    font-size: 16px;
  }

  .option {
    font-size: 12.5px;
  }

  .recipe-row {
    font-size: 13px;
  }

  .recipe-row b {
    min-width: 72px;
  }

  .btn {
    font-size: 13px;
  }
}

@media(prefers-reduced-motion:reduce) {
  *,
  *::before,
  *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: .01ms !important;
  }
}
</style>
</head>

<body>

<div class="background-glow glow-a"></div>
<div class="background-glow glow-b"></div>
<div class="grid"></div>

<header class="topbar">

  <div class="brand">
    🏥 PUSAT REHABILITASI HATI
  </div>

  <div class="tools">
    <button class="tool" id="themeBtn" aria-label="Ganti tema">🌙</button>
    <button class="tool" id="musicBtn" aria-label="Musik">🎵</button>
  </div>

</header>

<main class="app">

  <div class="dots">
    <span class="dot active"></span>
    <span class="dot"></span>
    <span class="dot"></span>
  </div>


  <!-- ==============================
       SLIDE 1
  =============================== -->

  <section class="slide active" id="slide1">

    <div class="hero">

      <div class="badge">
        🏥 UNIT GAWAT DARURAT PERCINTAAN
      </div>

      <div class="big-heart" id="mainHeart">
        💔
      </div>

      <h1>
        Selamat datang,<br>
        <span class="pink">pasien.</span>
      </h1>

      <p class="subtitle">
        Keluhan hari ini:
        <b>masih mikirin dia</b>
        padahal dia belum tentu mikirin kamu. 😭
      </p>

      <button class="btn" id="galauBtn">
        Saya sedang galau 😭
      </button>

      <div class="diagnosis" id="diagnosis">

        <p>
          🩺 <span class="pink">DIAGNOSIS:</span> KANGEN.
        </p>

        <p>
          🧪 <span class="pink">PENYEBAB:</span> DIA.
        </p>

        <p>
          💊 <span class="pink">OBAT:</span>
          BELUM DITEMUKAN. 🗿
        </p>

        <button class="btn" id="toQuiz">
          Lanjut pemeriksaan ➜
        </button>

      </div>

    </div>

  </section>


  <!-- ==============================
       SLIDE 2
  =============================== -->

  <section class="slide" id="slide2">

    <div class="section-head">

      <div class="badge">
        🔬 PEMERIKSAAN LANJUTAN
      </div>

      <h2>
        Tes Seberapa
        <span class="pink">Galau</span> Kamu?
      </h2>

      <p class="subtitle">
        Jawab jujur. Dokter nggak akan nge-judge. 🗿
      </p>

    </div>


    <div id="quiz">

      <div class="card">

        <div class="question-no">
          Pertanyaan 01
        </div>

        <div class="question">
          Kalau dia online tapi nggak chat kamu?
        </div>

        <div class="options">

          <button class="option" data-score="1">
            A. Biasa aja 😎
          </button>

          <button class="option" data-score="3">
            B. Cek last seen 17 kali 👀
          </button>

          <button class="option" data-score="5">
            C. Langsung overthinking 😭
          </button>

        </div>

      </div>


      <div class="card">

        <div class="question-no">
          Pertanyaan 02
        </div>

        <div class="question">
          Kalau dia upload story sama orang lain?
        </div>

        <div class="options">

          <button class="option" data-score="1">
            A. Skip
          </button>

          <button class="option" data-score="3">
            B. Kepo diam-diam 👀
          </button>

          <button class="option" data-score="5">
            C. Screenshot → zoom → analisis FBI 🕵️
          </button>

        </div>

      </div>


      <div class="card">

        <div class="question-no">
          Pertanyaan 03
        </div>

        <div class="question">
          Kalau dia tiba-tiba chat “lagi apa?”
        </div>

        <div class="options">

          <button class="option" data-score="1">
            A. “Lagi santai”
          </button>

          <button class="option" data-score="3">
            B. Senyum sendiri 😭
          </button>

          <button class="option" data-score="5">
            C. Langsung bikin 17 skenario masa depan 💍
          </button>

        </div>

      </div>


      <div class="center">

        <button class="btn" id="checkQuiz">
          Cek hasil pemeriksaan 🩺
        </button>

      </div>

    </div>


    <div class="card result" id="quizResult">

      <div class="result-emoji">
        🤡
      </div>

      <div class="score" id="scoreText">
        97%
      </div>

      <h3>
        Tingkat kegalauan kamu
      </h3>

      <p class="subtitle" id="resultMessage">
        Tenang, kamu belum gila.
        Cuma terlalu berharap. 😭
      </p>

      <button class="btn" id="toMove">
        Cek kondisi hati ❤️‍🩹
      </button>

    </div>

  </section>


  <!-- ==============================
       SLIDE 3
  =============================== -->

  <section class="slide" id="slide3">

    <div class="section-head">

      <div class="badge">
        💊 UNIT REHABILITASI
      </div>

      <h2>
        Resep <span class="pink">Move On</span>
      </h2>

      <p class="subtitle">
        Dosis sesuai kondisi pasien.
        Jangan overdosis stalking.
      </p>

    </div>


    <div class="card recipe">

      <h3>
        RESEP MOVE ON 💊
      </h3>

      <div class="recipe-row">
        <b>3× sehari</b>
        <span>Jangan stalking 👀</span>
      </div>

      <div class="recipe-row">
        <b>2× sehari</b>
        <span>Jangan buka chat lama 💬</span>
      </div>

      <div class="recipe-row">
        <b>1× sehari</b>
        <span>Keluar rumah 🚶</span>
      </div>

      <div class="recipe-row">
        <b>0× sehari</b>
        <span>Berharap dia balik 🗿</span>
      </div>

    </div>


    <div class="card move">

      <div class="progress-label">

        <span>
          Proses Move On ❤️‍🩹
        </span>

        <span id="percent">
          12%
        </span>

      </div>

      <div class="progress">
        <div class="progress-fill" id="progressFill"></div>
      </div>

      <div class="move-message" id="moveMessage">
        Pasien masih dalam tahap denial. 😭
      </div>

      <button class="btn" id="moveBtn">
        Saya mau move on ❤️‍🩹
      </button>

    </div>


    <div class="card center">

      <h3>
        Terakhir...
      </h3>

      <p class="subtitle">
        Kalau masih sayang, bilang aja.
        Kami nggak akan nge-judge. 🤡
      </p>

      <div class="runaway">

        <button class="btn danger" id="loveBtn">
          Aku masih sayang dia 💔
        </button>

      </div>

      <small style="color:var(--muted)">
        ⚠️ Tombol ini punya insting bertahan hidup.
      </small>

    </div>

  </section>

</main>


<footer>

  “Dibuat untuk kamu yang bilang
  ‘udah move on’,
  tapi masih hafal tanggal lahirnya.” 🗿❤️‍🩹

  <br><br>

  © Pusat Rehabilitasi Hati Patah

</footer>


<script>

/* =========================================
   SLIDE
========================================= */

const slides = document.querySelectorAll(".slide");
const dots = document.querySelectorAll(".dot");

let currentSlide = 0;

function showSlide(index) {

  if (index < 0) index = 0;

  if (index >= slides.length) {
    index = slides.length - 1;
  }

  slides.forEach((slide,i) => {
    slide.classList.toggle("active",i === index);
  });

  dots.forEach((dot,i) => {
    dot.classList.toggle("active",i === index);
  });

  currentSlide = index;

  window.scrollTo({
    top:0,
    behavior:"smooth"
  });
}

function nextSlide() {
  showSlide(currentSlide + 1);
}


/* =========================================
   SLIDE 1 — DIAGNOSIS
========================================= */

const galauBtn = document.getElementById("galauBtn");
const diagnosis = document.getElementById("diagnosis");
const mainHeart = document.getElementById("mainHeart");

galauBtn.addEventListener("click",() => {

  mainHeart.classList.remove("break");

  void mainHeart.offsetWidth;

  mainHeart.classList.add("break");

  diagnosis.classList.add("show");

  galauBtn.textContent = "💔 Kondisi terdeteksi";

  dropEmojis(9);

  vibrate();

});


document.getElementById("toQuiz")
.addEventListener("click",() => {
  showSlide(1);
});


/* =========================================
   QUIZ
========================================= */

const options =
document.querySelectorAll(".option");

let answers = [0,0,0];

options.forEach(button => {

  button.addEventListener("click",() => {

    const card = button.closest(".card");

    card.querySelectorAll(".option")
      .forEach(x => x.classList.remove("selected"));

    button.classList.add("selected");

    const cards =
      [...document.querySelectorAll("#quiz .card")];

    const index = cards.indexOf(card);

    answers[index] =
      Number(button.dataset.score);

  });

});


document.getElementById("checkQuiz")
.addEventListener("click",() => {

  if (answers.includes(0)) {

    const button =
      document.getElementById("checkQuiz");

    button.textContent =
      "Jawab semua dulu woi 😭";

    setTimeout(() => {

      button.textContent =
        "Cek hasil pemeriksaan 🩺";

    },1500);

    return;
  }

  const total =
    answers.reduce((a,b) => a+b,0);

  const percentage =
    Math.round(((total - 3) / 12) * 100);

  const finalScore =
    Math.max(5,Math.min(100,percentage));

  document.getElementById("scoreText")
    .textContent = finalScore + "%";


  const resultMessage =
    document.getElementById("resultMessage");


  if (finalScore >= 80) {

    resultMessage.textContent =
      "Tenang, kamu belum gila. Cuma terlalu berharap. 😭";

  } else if (finalScore >= 50) {

    resultMessage.textContent =
      "Lumayan parah. Profil dia kayaknya udah jadi homepage kamu. 👀";

  } else {

    resultMessage.textContent =
      "Masih aman. Pertahankan kewarasan ini, pasien. 😎";

  }


  document.getElementById("quizResult")
    .classList.add("show");

  document.getElementById("quizResult")
    .scrollIntoView({
      behavior:"smooth",
      block:"center"
    });

});


document.getElementById("toMove")
.addEventListener("click",() => {
  showSlide(2);
});


/* =========================================
   MOVE ON
========================================= */

let progress = 12;
let moveLocked = false;

const progressFill =
  document.getElementById("progressFill");

const percent =
  document.getElementById("percent");

const moveMessage =
  document.getElementById("moveMessage");

const moveBtn =
  document.getElementById("moveBtn");


function updateProgress() {

  progressFill.style.width =
    progress + "%";

  percent.textContent =
    progress + "%";

}


const moveMessages = [
  "+5% harga diri. 📈",
  "-4% stalking. 👀",
  "Pasien mulai sadar. 😭",
  "Jangan buka profil dia lagi.",
  "Kewarasan mulai kembali. ❤️‍🩹",
  "Mantap. Jangan relapse. 🗿"
];


moveBtn.addEventListener("click",() => {

  if (moveLocked) return;

  progress += 17;

  if (progress >= 100) {

    progress = 100;

    updateProgress();

    moveLocked = true;

    moveMessage.textContent =
      "Selamat! Kamu berhasil move on. 🎉";

    moveBtn.textContent =
      "🎉 BERHASIL MOVE ON";

    createConfetti(85);

    setTimeout(() => {

      moveMessage.textContent =
        "EH BENTAR... DIA BARU UPLOAD STORY. 😭";

      progress = 3;

      updateProgress();

      moveBtn.textContent =
        "Saya mau move on lagi ❤️‍🩹";

      moveLocked = false;

    },2000);

  } else {

    updateProgress();

    const random =
      moveMessages[
        Math.floor(Math.random() * moveMessages.length)
      ];

    moveMessage.textContent = random;

  }

});


updateProgress();


/* =========================================
   TOMBOL "MASIH SAYANG" KABUR
========================================= */

const loveBtn =
  document.getElementById("loveBtn");

const runaway =
  document.querySelector(".runaway");


function runAway() {

  const area =
    runaway.getBoundingClientRect();

  const maxX =
    Math.max(
      0,
      area.width - loveBtn.offsetWidth - 10
    );

  const maxY =
    Math.max(
      0,
      area.height - loveBtn.offsetHeight - 10
    );

  const x =
    Math.random() * maxX;

  const y =
    Math.random() * maxY;

  loveBtn.style.position = "absolute";

  loveBtn.style.left =
    x + "px";

  loveBtn.style.top =
    y + "px";

}


loveBtn.addEventListener(
  "mouseenter",
  runAway
);


loveBtn.addEventListener(
  "touchstart",
  event => {

    event.preventDefault();

    runAway();

  }
);


loveBtn.addEventListener(
  "click",
  () => {

    alert(
      "🤡 Dokter: jangan bohong sama diri sendiri."
    );

  }
);


/* =========================================
   DARK / LIGHT MODE
========================================= */

const themeBtn =
  document.getElementById("themeBtn");

themeBtn.addEventListener("click",() => {

  document.body.classList.toggle("light");

  themeBtn.textContent =
    document.body.classList.contains("light")
      ? "☀️"
      : "🌙";

});


/* =========================================
   MUSIC
   Musik dibuat dengan Web Audio API
   supaya tidak perlu file MP3 eksternal.
========================================= */

let audioContext = null;
let musicOn = false;
let oscillator = null;
let gain = null;

const musicBtn =
  document.getElementById("musicBtn");


musicBtn.addEventListener("click",async () => {

  if (!audioContext) {

    audioContext =
      new (window.AudioContext ||
      window.webkitAudioContext)();

  }

  if (audioContext.state === "suspended") {
    await audioContext.resume();
  }


  if (!musicOn) {

    startMusic();

    musicOn = true;

    musicBtn.textContent = "🔊";

  } else {

    stopMusic();

    musicOn = false;

    musicBtn.textContent = "🎵";

  }

});


function startMusic() {

  oscillator =
    audioContext.createOscillator();

  gain =
    audioContext.createGain();

  oscillator.type = "sine";

  oscillator.frequency.value = 220;

  gain.gain.value = 0.012;

  oscillator.connect(gain);

  gain.connect(audioContext.destination);

  oscillator.start();

}


function stopMusic() {

  if (oscillator) {

    oscillator.stop();

    oscillator.disconnect();

    oscillator = null;

  }

}


/* =========================================
   FLOATING HEARTS
========================================= */

const heartList =
  ["💗","💖","💕","❤️","💔","❤️‍🩹"];

function createFloatingHeart() {

  const element =
    document.createElement("div");

  element.className =
    "floating";

  element.textContent =
    heartList[
      Math.floor(Math.random() * heartList.length)
    ];

  element.style.left =
    Math.random() * 100 + "vw";

  element.style.fontSize =
    12 + Math.random() * 17 + "px";

  element.style.animationDuration =
    7 + Math.random() * 7 + "s";

  document.body.appendChild(element);

  setTimeout(() => {
    element.remove();
  },15000);

}

setInterval(createFloatingHeart,850);


/* =========================================
   EMOJI JATUH
========================================= */

function dropEmojis(amount = 7) {

  for(let i=0;i<amount;i++) {

    setTimeout(() => {

      const element =
        document.createElement("div");

      element.className =
        "falling";

      element.textContent =
        Math.random() > .5
          ? "😭"
          : "💔";

      element.style.left =
        Math.random() * 100 + "vw";

      element.style.animationDuration =
        1.5 + Math.random() * 1.5 + "s";

      document.body.appendChild(element);

      setTimeout(() => {
        element.remove();
      },3500);

    },i * 100);

  }

}


/* =========================================
   CONFETTI
========================================= */

function createConfetti(amount = 60) {

  for(let i=0;i<amount;i++) {

    setTimeout(() => {

      const element =
        document.createElement("div");

      element.className =
        "confetti";

      element.style.left =
        Math.random() * 100 + "vw";

      element.style.background =
        `hsl(${Math.random()*360},90%,70%)`;

      element.style.animationDuration =
        1.5 + Math.random() * 1.8 + "s";

      element.style.transform =
        `rotate(${Math.random()*360}deg)`;

      document.body.appendChild(element);

      setTimeout(() => {
        element.remove();
      },4000);

    },i * 12);

  }

}


/* =========================================
   VIBRATION HP
========================================= */

function vibrate() {

  if ("vibrate" in navigator) {

    navigator.vibrate([
      60,40,100
    ]);

  }

}


/* =========================================
   SWIPE HP
========================================= */

let touchStartX = 0;

document.addEventListener("touchstart",e => {

  touchStartX =
    e.changedTouches[0].screenX;

});


document.addEventListener("touchend",e => {

  const touchEndX =
    e.changedTouches[0].screenX;

  const difference =
    touchEndX - touchStartX;

  if (Math.abs(difference) < 70) return;

  if (difference < 0) {

    if (currentSlide < 2) {
      nextSlide();
    }

  } else {

    if (currentSlide > 0) {
      showSlide(currentSlide - 1);
    }

  }

});


/* =========================================
   KEYBOARD
========================================= */

document.addEventListener("keydown",e => {

  if (e.key === "ArrowRight") {
    nextSlide();
  }

  if (e.key === "ArrowLeft") {
    showSlide(currentSlide - 1);
  }

});

</script>

</body>
</html>