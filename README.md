<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Night Brawl: Underground</title>
  <link rel="stylesheet" href="style.css"/>
</head>
<body>
  <div id="hud">
    <div class="player-ui">
      <h2>RAVEN</h2>
      <div class="health-bar">
        <div id="player-health"></div>
      </div>
    </div>

    <div class="player-ui enemy-ui">
      <h2>GHOST</h2>
      <div class="health-bar">
        <div id="enemy-health"></div>
      </div>
    </div>
  </div>

  <div id="controls">
    WASD = Mover | J = Puñetazo | K = Patada | L = Bloquear
  </div>

  <div id="message"></div>

  <canvas id="gameCanvas"></canvas>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="game.js"></script>
</body>
</html>
body {
  margin: 0;
  overflow: hidden;
  font-family: Arial, sans-serif;
  background: black;
}

canvas {
  display: block;
}

#hud {
  position: absolute;
  top: 20px;
  width: 100%;
  display: flex;
  justify-content: space-between;
  padding: 0 40px;
  box-sizing: border-box;
  z-index: 10;
}

.player-ui h2 {
  color: white;
  margin-bottom: 10px;
}

.health-bar {
  width: 300px;
  height: 30px;
  border: 2px solid white;
  background: #222;
}

#player-health,
#enemy-health {
  height: 100%;
  width: 100%;
  background: limegreen;
  transition: width 0.2s;
}

#controls {
  position: absolute;
  bottom: 20px;
  width: 100%;
  text-align: center;
  color: white;
  z-index: 10;
}

#message {
  position: absolute;
  top: 45%;
  width: 100%;
  text-align: center;
  color: red;
  font-size: 48px;
  font-weight: bold;
  z-index: 20;
}const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111111);

const camera = new THREE.PerspectiveCamera(
  75,
  window.innerWidth / window.innerHeight,
  0.1,
  1000
);

const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById("gameCanvas"),
  antialias: true
});

renderer.setSize(window.innerWidth, window.innerHeight);

const light = new THREE.PointLight(0xffffff, 2);
light.position.set(10, 20, 10);
scene.add(light);

const ambient = new THREE.AmbientLight(0x404040);
scene.add(ambient);

const floorGeometry = new THREE.PlaneGeometry(30, 30);
const floorMaterial = new THREE.MeshStandardMaterial({
  color: 0x333333
});
const floor = new THREE.Mesh(floorGeometry, floorMaterial);
floor.rotation.x = -Math.PI / 2;
scene.add(floor);

const playerGeometry = new THREE.BoxGeometry(1, 2, 1);
const playerMaterial = new THREE.MeshStandardMaterial({
  color: 0x0066ff
});
const player = new THREE.Mesh(playerGeometry, playerMaterial);
player.position.set(-3, 1, 0);
scene.add(player);

const enemyGeometry = new THREE.BoxGeometry(1, 2, 1);
const enemyMaterial = new THREE.MeshStandardMaterial({
  color: 0xff0000
});
const enemy = new THREE.Mesh(enemyGeometry, enemyMaterial);
enemy.position.set(3, 1, 0);
scene.add(enemy);

camera.position.set(0, 6, 10);
camera.lookAt(0, 0, 0);

let playerHealth = 100;
let enemyHealth = 100;
let gameOver = false;

const keys = {};

document.addEventListener("keydown", (e) => {
  keys[e.key.toLowerCase()] = true;
});

document.addEventListener("keyup", (e) => {
  keys[e.key.toLowerCase()] = false;
});

function attack() {
  const distance = player.position.distanceTo(enemy.position);

  if (distance < 2) {
    enemyHealth -= 10;
    updateHealth();
  }
}

function kick() {
  const distance = player.position.distanceTo(enemy.position);

  if (distance < 2) {
    enemyHealth -= 15;
    updateHealth();
  }
}

document.addEventListener("keydown", (e) => {
  if (gameOver) return;

  if (e.key.toLowerCase() === "j") attack();
  if (e.key.toLowerCase() === "k") kick();
});

function updateHealth() {
  document.getElementById("player-health").style.width = playerHealth + "%";
  document.getElementById("enemy-health").style.width = enemyHealth + "%";

  if (playerHealth <= 0) {
    document.getElementById("message").innerText = "GAME OVER";
    gameOver = true;
  }

  if (enemyHealth <= 0) {
    document.getElementById("message").innerText = "YOU WIN";
    gameOver = true;
  }
}

function enemyAI() {
  if (gameOver) return;

  const dx = player.position.x - enemy.position.x;

  if (Math.abs(dx) > 1.5) {
    enemy.position.x += dx * 0.01;
  } else {
    playerHealth -= 0.2;
    updateHealth();
  }
}

function movePlayer() {
  if (keys["w"]) player.position.z -= 0.1;
  if (keys["s"]) player.position.z += 0.1;
  if (keys["a"]) player.position.x -= 0.1;
  if (keys["d"]) player.position.x += 0.1;
}

function animate() {
  requestAnimationFrame(animate);

  if (!gameOver) {
    movePlayer();
    enemyAI();
  }

  renderer.render(scene, camera);
}

animate();

window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111111);

const camera = new THREE.PerspectiveCamera(
  75,
  window.innerWidth / window.innerHeight,
  0.1,
  1000
);

const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById("gameCanvas"),
  antialias: true
});

renderer.setSize(window.innerWidth, window.innerHeight);

const light = new THREE.PointLight(0xffffff, 2);
light.position.set(10, 20, 10);
scene.add(light);

const ambient = new THREE.AmbientLight(0x404040);
scene.add(ambient);

const floorGeometry = new THREE.PlaneGeometry(30, 30);
const floorMaterial = new THREE.MeshStandardMaterial({
  color: 0x333333
});
const floor = new THREE.Mesh(floorGeometry, floorMaterial);
floor.rotation.x = -Math.PI / 2;
scene.add(floor);

const playerGeometry = new THREE.BoxGeometry(1, 2, 1);
const playerMaterial = new THREE.MeshStandardMaterial({
  color: 0x0066ff
});
const player = new THREE.Mesh(playerGeometry, playerMaterial);
player.position.set(-3, 1, 0);
scene.add(player);

const enemyGeometry = new THREE.BoxGeometry(1, 2, 1);
const enemyMaterial = new THREE.MeshStandardMaterial({
  color: 0xff0000
});
const enemy = new THREE.Mesh(enemyGeometry, enemyMaterial);
enemy.position.set(3, 1, 0);
scene.add(enemy);

camera.position.set(0, 7, 12);
camera.lookAt(0, 0, 0);

let playerHealth = 100;
let enemyHealth = 100;
let gameOver = false;

const keys = {};

document.addEventListener("keydown", (e) => {
  keys[e.key.toLowerCase()] = true;
});

document.addEventListener("keyup", (e) => {
  keys[e.key.toLowerCase()] = false;
});

function attack() {
  const distance = player.position.distanceTo(enemy.position);

  if (distance < 2) {
    enemyHealth -= 10;
    updateHealth();
  }
}

function kick() {
  const distance = player.position.distanceTo(enemy.position);

  if (distance < 2) {
    enemyHealth -= 15;
    updateHealth();
  }
}

document.addEventListener("keydown", (e) => {
  if (gameOver) return;

  if (e.key.toLowerCase() === "j") attack();
  if (e.key.toLowerCase() === "k") kick();
});

function updateHealth() {
  document.getElementById("player-health").style.width = playerHealth + "%";
  document.getElementById("enemy-health").style.width = enemyHealth + "%";

  if (playerHealth <= 0) {
    document.getElementById("message").innerText = "GAME OVER";
    gameOver = true;
  }

  if (enemyHealth <= 0) {
    document.getElementById("message").innerText = "YOU WIN";
    gameOver = true;
  }
}

function enemyAI() {
  if (gameOver) return;

  const dx = player.position.x - enemy.position.x;

  if (Math.abs(dx) > 1.5) {
    enemy.position.x += dx * 0.01;
  } else {
    playerHealth -= 0.2;
    updateHealth();
  }
}

function movePlayer() {
  if (keys["w"]) player.position.z -= 0.1;
  if (keys["s"]) player.position.z += 0.1;
  if (keys["a"]) player.position.x -= 0.1;
  if (keys["d"]) player.position.x += 0.1;
}

function animate() {
  requestAnimationFrame(animate);

  if (!gameOver) {
    movePlayer();
    enemyAI();
  }

  renderer.render(scene, camera);
}

animate();

window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
function createFighter(color) {
  const group = new THREE.Group();

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(1, 1.5, 0.6),
    new THREE.MeshStandardMaterial({ color })
  );
  body.position.y = 1.5;

  const head = new THREE.Mesh(
    new THREE.SphereGeometry(0.35, 32, 32),
    new THREE.MeshStandardMaterial({ color: 0xffd6b3 })
  );
  head.position.y = 2.7;

  const armL = new THREE.Mesh(
    new THREE.BoxGeometry(0.25, 1, 0.25),
    new THREE.MeshStandardMaterial({ color })
  );
  armL.position.set(-0.7, 1.6, 0);

  const armR = new THREE.Mesh(
    new THREE.BoxGeometry(0.25, 1, 0.25),
    new THREE.MeshStandardMaterial({ color })
  );
  armR.position.set(0.7, 1.6, 0);

  group.add(body, head, armL, armR);
  return group;
}

const player = createFighter(0x0066ff);
player.position.set(-3, 0, 0);
scene.add(player);

const enemy = createFighter(0xff0000);
enemy.position.set(3, 0, 0);
scene.add(enemy);for (let i = 0; i < 20; i++) {
  const building = new THREE.Mesh(
    new THREE.BoxGeometry(
      Math.random() * 2 + 1,
      Math.random() * 8 + 4,
      Math.random() * 2 + 1
    ),
    new THREE.MeshStandardMaterial({
      color: 0x222222
    })
  );

  building.position.set(
    (Math.random() - 0.5) * 30,
    2,
    (Math.random() - 0.5) * 30
  );

  scene.add(building);const neon1 = new THREE.PointLight(0xff00ff, 8, 20);
neon1.position.set(-5, 3, 0);
scene.add(neon1);

const neon2 = new THREE.PointLight(0x00ffff, 8, 20);
neon2.position.set(5, 3, 0);
scene.add(neon2);
}
});
<div id="stamina-bar">
  <div id="stamina-fill"></div>
  #stamina-bar {
  position: absolute;
  bottom: 60px;
  left: 50%;
  transform: translateX(-50%);
  width: 300px;
  height: 20px;
  border: 2px solid white;
  background: #222;
}

#stamina-fill {
  width: 100%;
  height: 100%;
  background: cyan;
}
</div>
let stamina = 100;
let blocking = false;
document.addEventListener("keydown", (e) => {
  const key = e.key.toLowerCase();

  if (key === "l") blocking = true;

  if (key === " ") {
    player.position.x += 1;
    stamina -= 20;
  }
});

document.addEventListener("keyup", (e) => {
  if (e.key.toLowerCase() === "l") {
    blocking = false;
  }
});r
