/* =========================================================
   XMAS 64-BIT QUEST — script.js
   Handles:
   1. 5-Question Quiz & Key Progress ASCII Art
   2. Stage 1 -> Stage 2 Transition
   3. Falling Pixel Snow Canvas
   4. Playable 64-Bit Treat Catch Mini-Game (PC + Mobile)
   ========================================================= */

// -------------------- QUIZ DATA --------------------
const QUIZ_QUESTIONS = [
  {
    q: "1. Hi ate, active ka po ba?",
    options: [
      { text: "Oo PERO BAKET panu mo alam", correct: true },
      { text: "nde ako active baket", correct: false }
    ]
  },
  {
    q: "2. Ano color ng pen na binili ko sa lady nung unang Mcdo natin nung 2024?",
    options: [
      { text: "Purple", correct: true },
      { text: "Pink", correct: false }
    ]
  },
  {
    q: "3. Saan nasira salamin mo nung first date natin?",
    options: [
      { text: "Likod ng south", correct: true },
      { text: "trick question, yung bracelet yung nasira!!", correct: false }
    ]
  },
  {
    q: "4. Ano pangalan ng anak natin na streakpet..",
    options: [
      { text: "Cheoncheon po babycakes ko", correct: true },
      { text: "ChuuCheon po babycakes ko", correct: false }
    ]
  },
  {
    q: "5. Mahal mo ba ko?",
    options: [
      { text: "MAHAL NA MAHAL KITA BELLA", correct: true },
      { text: "eeeeeeee", correct: false }
    ]
  }
];

const KEY_STAGES = [
  "o===[]         [LOCKED]",
  "  o===[]       [LOCKED]",
  "    o===[]     [LOCKED]",
  "      o===[]   [LOCKED]",
  "        o===[] [ALMOST!]",
  "          o===[]UNLOCK!"
];

let currentIdx = 0;
let score = 0;

// DOM Elements
const bodyEl = document.body;
const stage1Screen = document.getElementById("stage1-screen");
const stage2Screen = document.getElementById("stage2-screen");

const keyCounter = document.getElementById("key-counter");
const keyArt = document.getElementById("key-art");
const progressFill = document.getElementById("progress-bar-fill");

const tabQuiz = document.getElementById("tab-quiz");
const tabGame = document.getElementById("tab-game");
const quizPanel = document.getElementById("quiz-panel");
const minigamePanel = document.getElementById("minigame-panel");

const qBox = document.getElementById("quiz-question-box");
const qNumber = document.getElementById("q-number");
const qText = document.getElementById("q-text");
const qOptions = document.getElementById("q-options");

const resultBox = document.getElementById("quiz-result-box");
const resultTitle = document.getElementById("result-title");
const resultMessage = document.getElementById("result-message");
const retryBtn = document.getElementById("retry-btn");
const unlockBtn = document.getElementById("unlock-btn");
const backToStartBtn = document.getElementById("back-to-start-btn");

function updateKeyHUD() {
  keyCounter.textContent = `${score}/5`;
  keyArt.textContent = KEY_STAGES[Math.min(score, 5)];
  progressFill.style.width = `${(score / 5) * 100}%`;
}

function renderQuestion() {
  const item = QUIZ_QUESTIONS[currentIdx];
  qNumber.textContent = `QUESTION ${currentIdx + 1} OF ${QUIZ_QUESTIONS.length}`;
  qText.textContent = item.q;
  qOptions.innerHTML = "";

  // Shuffle option order slightly so the correct answer isn't always first
  const shuffled = [...item.options].sort(() => Math.random() - 0.5);

  shuffled.forEach((opt) => {
    const btn = document.createElement("button");
    btn.type = "button";
    btn.className = "pixel-btn option-btn";
    btn.textContent = opt.text;
    btn.addEventListener("click", () => handleAnswer(opt.correct));
    qOptions.appendChild(btn);
  });
}

function handleAnswer(isCorrect) {
  if (isCorrect) {
    score++;
    updateKeyHUD();
  }

  currentIdx++;
  if (currentIdx < QUIZ_QUESTIONS.length) {
    renderQuestion();
  } else {
    showQuizResult();
  }
}

function showQuizResult() {
  qBox.classList.add("hidden");
  resultBox.classList.remove("hidden");

  if (score === 5) {
    resultTitle.textContent = "5/5! KEY UNLOCKED!";
    resultMessage.textContent = "YEYYYY ikaw nga si Angel babycakes ko! Ready na yung Christmas letter mo :)";
    retryBtn.classList.add("hidden");
    unlockBtn.classList.remove("hidden");
  } else {
    resultTitle.textContent = `${score}/5 — ACCESS DENIED!`;
    resultMessage.textContent = "Larooo 'di ikaw si Angel babycakes ko.";
    unlockBtn.classList.add("hidden");
    retryBtn.classList.remove("hidden");
  }
}

function resetQuiz() {
  currentIdx = 0;
  score = 0;
  updateKeyHUD();
  qBox.classList.remove("hidden");
  resultBox.classList.add("hidden");
  renderQuestion();
}

function enterStage2() {
  bodyEl.classList.remove("stage-1");
  bodyEl.classList.add("stage-2");
  stage1Screen.classList.remove("active");
  stage2Screen.classList.add("active");
  window.scrollTo({ top: 0, behavior: "smooth" });
}

function backToStage1() {
  bodyEl.classList.remove("stage-2");
  bodyEl.classList.add("stage-1");
  stage2Screen.classList.remove("active");
  stage1Screen.classList.add("active");
  resetQuiz();
}

// Event Listeners
retryBtn.addEventListener("click", resetQuiz);
unlockBtn.addEventListener("click", enterStage2);
backToStartBtn.addEventListener("click", backToStage1);

tabQuiz.addEventListener("click", () => {
  tabQuiz.classList.add("active-tab");
  tabGame.classList.remove("active-tab");
  quizPanel.classList.remove("hidden");
  minigamePanel.classList.add("hidden");
});

tabGame.addEventListener("click", () => {
  tabGame.classList.add("active-tab");
  tabQuiz.classList.remove("active-tab");
  minigamePanel.classList.remove("hidden");
  quizPanel.classList.add("hidden");
});

// Initialize Quiz
resetQuiz();

// -------------------- FALLING PIXEL SNOW --------------------
const snowCanvas = document.getElementById("snow-canvas");
const snowCtx = snowCanvas.getContext("2d");
let flakes = [];

function resizeSnow() {
  snowCanvas.width = window.innerWidth;
  snowCanvas.height = window.innerHeight;
}

function initSnow() {
  resizeSnow();
  flakes = Array.from({ length: 48 }, () => ({
    x: Math.random() * snowCanvas.width,
    y: Math.random() * snowCanvas.height,
    size: Math.random() > 0.5 ? 4 : 3,
    speed: 0.6 + Math.random() * 1.4,
    drift: (Math.random() - 0.5) * 0.6
  }));
}

function animateSnow() {
  snowCtx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);
  snowCtx.fillStyle = bodyEl.classList.contains("stage-2")
    ? "rgba(242, 210, 189, 0.72)"
    : "rgba(255, 255, 255, 0.78)";

  flakes.forEach((f) => {
    snowCtx.fillRect(Math.floor(f.x), Math.floor(f.y), f.size, f.size);
    f.y += f.speed;
    f.x += f.drift;
    if (f.y > snowCanvas.height) {
      f.y = -6;
      f.x = Math.random() * snowCanvas.width;
    }
    if (f.x < -6) f.x = snowCanvas.width + 4;
    if (f.x > snowCanvas.width + 6) f.x = -4;
  });

  requestAnimationFrame(animateSnow);
}

window.addEventListener("resize", resizeSnow);
initSnow();
animateSnow();

// -------------------- 64-BIT TREAT CATCH MINI-GAME --------------------
const gCanvas = document.getElementById("game-canvas");
const gCtx = gCanvas.getContext("2d");
const gScoreEl = document.getElementById("game-score");
const gHpEl = document.getElementById("game-hp");
const gOverlay = document.getElementById("game-overlay");
const gOverlayText = document.getElementById("game-overlay-text");
const gStartBtn = document.getElementById("game-start-btn");
const gRestartBtn = document.getElementById("game-restart-btn");
const btnLeft = document.getElementById("btn-left");
const btnRight = document.getElementById("btn-right");

let gameRunning = false;
let gameScore = 0;
let gameHp = 3;
let player = { x: 140, y: 186, w: 38, h: 20, speed: 5 };
let drops = [];
let keys = { left: false, right: false };
let spawnTimer = 0;
let rafId = null;

function updateGameHUD() {
  gScoreEl.textContent = gameScore;
  gHpEl.textContent = "❤️".repeat(Math.max(0, gameHp)) || "0";
}

function startGame() {
  gameRunning = true;
  gameScore = 0;
  gameHp = 3;
  drops = [];
  player.x = 140;
  spawnTimer = 0;
  updateGameHUD();
  gOverlay.classList.add("hidden");
  if (rafId) cancelAnimationFrame(rafId);
  gameLoop();
}

function endGame() {
  gameRunning = false;
  gOverlayText.innerHTML = `GAME OVER!<br/>SCORE: ${gameScore}`;
  gStartBtn.textContent = "PLAY AGAIN";
  gOverlay.classList.remove("hidden");
}

function spawnDrop() {
  const isHazard = Math.random() < 0.3;
  drops.push({
    x: Math.random() * (gCanvas.width - 24),
    y: -20,
    size: 20,
    speed: 1.8 + Math.random() * 1.4,
    type: isHazard ? "snow" : (Math.random() < 0.5 ? "fries" : "gift")
  });
}

function drawPlayer() {
  // Retro basket / plate
  gCtx.fillStyle = "#FFC72C";
  gCtx.fillRect(player.x, player.y, player.w, player.h);
  gCtx.fillStyle = "#DA291C";
  gCtx.fillRect(player.x + 4, player.y + 4, player.w - 8, player.h - 8);
}

function gameLoop() {
  if (!gameRunning) return;

  gCtx.clearRect(0, 0, gCanvas.width, gCanvas.height);

  // Subtle floor line
  gCtx.fillStyle = "#3b3830";
  gCtx.fillRect(0, 206, gCanvas.width, 14);

  // Move player
  if (keys.left) player.x -= player.speed;
  if (keys.right) player.x += player.speed;
  player.x = Math.max(0, Math.min(gCanvas.width - player.w, player.x));

  // Spawn items
  spawnTimer++;
  if (spawnTimer > 38) {
    spawnDrop();
    spawnTimer = 0;
  }

  // Update & draw drops
  gCtx.font = "16px sans-serif";
  for (let i = drops.length - 1; i >= 0; i--) {
    const d = drops[i];
    d.y += d.speed;

    const icon = d.type === "snow" ? "❄️" : (d.type === "fries" ? "🍟" : "🎁");
    gCtx.fillText(icon, d.x, d.y + 16);

    // Collision check
    const hit =
      d.x < player.x + player.w &&
      d.x + d.size > player.x &&
      d.y + d.size > player.y &&
      d.y < player.y + player.h;

    if (hit) {
      if (d.type === "snow") {
        gameHp--;
      } else {
        gameScore += 10;
      }
      updateGameHUD();
      drops.splice(i, 1);
      if (gameHp <= 0) {
        endGame();
        return;
      }
    } else if (d.y > gCanvas.height + 24) {
      drops.splice(i, 1);
    }
  }

  drawPlayer();
  rafId = requestAnimationFrame(gameLoop);
}

// Keyboard controls
window.addEventListener("keydown", (e) => {
  if (e.key === "ArrowLeft" || e.key.toLowerCase() === "a") keys.left = true;
  if (e.key === "ArrowRight" || e.key.toLowerCase() === "d") keys.right = true;
});
window.addEventListener("keyup", (e) => {
  if (e.key === "ArrowLeft" || e.key.toLowerCase() === "a") keys.left = false;
  if (e.key === "ArrowRight" || e.key.toLowerCase() === "d") keys.right = false;
});

// Touch / Mouse buttons
const bindPad = (el, dir) => {
  el.addEventListener("pointerdown", (e) => {
    e.preventDefault();
    keys[dir] = true;
  });
  ["pointerup", "pointerleave", "pointercancel"].forEach((evt) => {
    el.addEventListener(evt, () => {
      keys[dir] = false;
    });
  });
};
bindPad(btnLeft, "left");
bindPad(btnRight, "right");

gStartBtn.addEventListener("click", startGame);
gRestartBtn.addEventListener("click", startGame);
