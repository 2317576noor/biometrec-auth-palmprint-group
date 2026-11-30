<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Palm Print Recognition Demo</title>
<style>
  body { font-family: Arial, sans-serif; max-width: 980px; margin: 24px auto; padding: 0 16px; background: #f4f1ea; color: #0f1b2d; }
  h1 { margin-bottom: 0; }
  .sub { color: #127a6c; margin-top: 4px; }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .card { background: #fff; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
  canvas { width: 160px; height: 160px; background: #ddd; border-radius: 8px; image-rendering: pixelated; }
  button { background: #0f1b2d; color: #fff; border: 0; padding: 10px 18px; border-radius: 8px; font-size: 16px; cursor: pointer; margin-top: 8px; }
  button.light { background: #888; }
  #badge { display: inline-block; font-size: 32px; font-weight: bold; padding: 10px 26px; border-radius: 10px; color: #fff; background: #999; }
  #badge.ok { background: #1f9d55; }
  #badge.no { background: #c0392b; }
  .bar { position: relative; height: 22px; background: #e4e0d6; border-radius: 11px; margin: 14px 0; }
  .fill { height: 100%; width: 0; background: #2bb6a3; border-radius: 11px; }
  .mark { position: absolute; top: -6px; width: 3px; height: 34px; background: #c0392b; }
  .maps canvas { margin-right: 8px; width: 150px; height: 150px; }
  table { border-collapse: collapse; width: 100%; }
  td, th { text-align: left; padding: 6px 10px; border-bottom: 1px solid #ddd; }
  li { margin-bottom: 6px; }
  @media (max-width: 700px) { .grid { grid-template-columns: 1fr; } }
</style>
</head>
<body>
<h1>Palm Print Recognition Demo</h1>
<p class="sub">CYSE 304 &middot; Gabor filters + Hamming distance (runs fully in your browser)</p>

<div class="grid">
  <div class="card">
    <h2>1. Enroll</h2>
    <input type="file" id="enrollFile" accept="image/*"><br><br>
    <canvas id="enrollRoi" width="128" height="128"></canvas><br>
    <button id="enrollBtn">Enroll this palm</button>
    <button id="resetBtn" class="light">Reset</button>
    <p id="enrollStatus">Not enrolled yet.</p>
  </div>
  <div class="card">
    <h2>2. Verify</h2>
    <input type="file" id="testFile" accept="image/*"><br><br>
    <canvas id="testRoi" width="128" height="128"></canvas><br>
    <button id="verifyBtn">Verify</button>
  </div>
</div>

<div class="card">
  <h2>Threshold: <span id="thVal">0.40</span></h2>
  <input type="range" id="th" min="0.20" max="0.50" step="0.01" value="0.40" style="width:100%">
  <p>The user is accepted if the distance is below the threshold.</p>
</div>

<div class="card">
  <h2>Result</h2>
  <span id="badge">WAITING</span>
  <p>Hamming distance: <b id="dist">-</b></p>
  <div class="bar"><div class="fill" id="fill"></div><div class="mark" id="mark"></div></div>
  <small>Green bar = distance (0 to 0.5). Red line = threshold.</small>
</div>

<div class="card">
  <h2>Binary code of the test palm (4 Gabor angles)</h2>
  <div class="maps" id="maps"></div>
</div>

<div class="card">
  <h2>What is happening</h2>
  <ol id="log"></ol>
</div>

<div class="card">
  <h2>History</h2>
  <table id="hist"><tr><th>File</th><th>Distance</th><th>Threshold</th><th>Decision</th></tr></table>
</div>

<script>
// ---------- Settings (same values as the Python version) ----------
const SIZE = 128;                 // ROI is 128 x 128 pixels
const ANGLES = [0, 45, 90, 135];  // Gabor filter angles in degrees
const KSIZE = 17, SIGMA = 4, LAMBDA = 10;

let enrolledCode = null;          // we store only the binary code, not the image
let lastDistance = null;
const $ = id => document.getElementById(id);

// ---------- Helpers ----------
function loadImage(file) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.onload = () => resolve(img);
    img.onerror = reject;
    img.src = URL.createObjectURL(file);
  });
}

// Step 1: grayscale + crop the center square (our simple ROI) + resize to 128 x 128
function getRoi(img, canvas) {
  const ctx = canvas.getContext('2d');
  const s = Math.min(img.width, img.height);
  ctx.drawImage(img, (img.width - s) / 2, (img.height - s) / 2, s, s, 0, 0, SIZE, SIZE);
  const px = ctx.getImageData(0, 0, SIZE, SIZE);
  const gray = new Float32Array(SIZE * SIZE);
  for (let i = 0; i < gray.length; i++) {
    gray[i] = 0.299 * px.data[4 * i] + 0.587 * px.data[4 * i + 1] + 0.114 * px.data[4 * i + 2];
    px.data[4 * i] = px.data[4 * i + 1] = px.data[4 * i + 2] = gray[i];  // show gray image
  }
  ctx.putImageData(px, 0, 0);
  return gray;
}

// Step 2: normalize (mean 0, standard deviation 1) to remove brightness differences
function normalize(gray) {
  let mean = 0;
  for (const v of gray) mean += v;
  mean /= gray.length;
  let variance = 0;
  for (const v of gray) variance += (v - mean) ** 2;
  const std = Math.sqrt(variance / gray.length) + 1e-6;
  return gray.map(v => (v - mean) / std);
}

// Step 3a: build a Gabor kernel (a wave inside a Gaussian window) for one angle
function gaborKernel(angleDeg) {
  const half = (KSIZE - 1) / 2, t = angleDeg * Math.PI / 180;
  const k = new Float32Array(KSIZE * KSIZE);
  let sum = 0;
  for (let y = -half; y <= half; y++) {
    for (let x = -half; x <= half; x++) {
      const xr = x * Math.cos(t) + y * Math.sin(t);
      const yr = -x * Math.sin(t) + y * Math.cos(t);
      const v = Math.exp(-(xr * xr + yr * yr) / (2 * SIGMA * SIGMA)) * Math.cos(2 * Math.PI * xr / LAMBDA);
      k[(y + half) * KSIZE + (x + half)] = v;
      sum += v;
    }
  }
  const mean = sum / k.length;           // zero-mean kernel: ignores flat brightness
  return k.map(v => v - mean);
}

// reflect the index at the image border
const reflect = (i, n) => (i < 0 ? -i : i >= n ? 2 * (n - 1) - i : i);

// Step 3b: slide the kernel over the image; keep 1 bit per pixel (positive or not)
function filterToBits(norm, kernel) {
  const half = (KSIZE - 1) / 2;
  const bits = new Uint8Array(SIZE * SIZE);
  for (let y = 0; y < SIZE; y++) {
    for (let x = 0; x < SIZE; x++) {
      let sum = 0;
      for (let ky = 0; ky < KSIZE; ky++) {
        const yy = reflect(y + ky - half, SIZE);
        for (let kx = 0; kx < KSIZE; kx++) {
          sum += norm[yy * SIZE + reflect(x + kx - half, SIZE)] * kernel[ky * KSIZE + kx];
        }
      }
      bits[y * SIZE + x] = sum > 0 ? 1 : 0;
    }
  }
  return bits;
}

// the full code = bits from 4 angles
const encode = norm => ANGLES.map(a => filterToBits(norm, gaborKernel(a)));

// Step 4: Hamming distance = fraction of bits that are different
function hamming(a, b) {
  let diff = 0;
  for (let i = 0; i < a.length; i++) {
    for (let j = 0; j < a[i].length; j++) if (a[i][j] !== b[i][j]) diff++;
  }
  return diff / (a.length * a[0].length);
}

function drawBits(canvas, bits) {
  const ctx = canvas.getContext('2d');
  const px = ctx.createImageData(SIZE, SIZE);
  for (let i = 0; i < bits.length; i++) {
    px.data[4 * i] = px.data[4 * i + 1] = px.data[4 * i + 2] = bits[i] ? 255 : 0;
    px.data[4 * i + 3] = 255;
  }
  ctx.putImageData(px, 0, 0);
}

function say(text) {
  const li = document.createElement('li');
  li.textContent = text;
  $('log').appendChild(li);
}

// Turn a file into a code and show the steps on screen
async function process(file, roiCanvas) {
  const img = await loadImage(file);
  say('Loaded "' + file.name + '", converted to gray and cropped the center square (ROI) to 128 x 128.');
  const norm = normalize(getRoi(img, roiCanvas));
  say('Normalized brightness (mean 0, standard deviation 1).');
  const code = encode(norm);
  say('Applied 4 Gabor filters (0, 45, 90, 135 degrees). Result: ' + (code.length * SIZE * SIZE) + ' bits.');
  return code;
}

// ---------- Decision and display ----------
function showResult() {
  const th = parseFloat($('th').value);
  $('thVal').textContent = th.toFixed(2);
  $('mark').style.left = (th / 0.5 * 100) + '%';
  if (lastDistance === null) return;
  const ok = lastDistance < th;
  $('badge').textContent = ok ? 'ACCEPT' : 'REJECT';
  $('badge').className = ok ? 'ok' : 'no';
  $('dist').textContent = lastDistance.toFixed(3);
  $('fill').style.width = Math.min(lastDistance / 0.5, 1) * 100 + '%';
  return ok;
}

// ---------- Buttons ----------
$('th').addEventListener('input', showResult);

$('enrollBtn').addEventListener('click', async () => {
  const f = $('enrollFile').files[0];
  if (!f) return alert('Choose an image to enroll first.');
  $('log').innerHTML = '';
  enrolledCode = await process(f, $('enrollRoi'));
  $('enrollStatus').textContent = 'Enrolled "' + f.name + '". Only the binary code is stored.';
  say('Enrollment done: the code is saved as the template.');
});

$('verifyBtn').addEventListener('click', async () => {
  if (!enrolledCode) return alert('Enroll a palm first.');
  const f = $('testFile').files[0];
  if (!f) return alert('Choose a test image first.');
  $('log').innerHTML = '';
  const code = await process(f, $('testRoi'));
  $('maps').innerHTML = '';
  code.forEach(bits => {
    const c = document.createElement('canvas');
    c.width = c.height = SIZE;
    drawBits(c, bits);
    $('maps').appendChild(c);
  });
  lastDistance = hamming(enrolledCode, code);
  say('Hamming distance to the enrolled palm = ' + lastDistance.toFixed(3) + ' (0 = identical, about 0.5 = unrelated).');
  const ok = showResult();
  say('Decision: ' + (ok ? 'distance is below the threshold, so ACCEPT.' : 'distance is above the threshold, so REJECT.'));
  const row = $('hist').insertRow(-1);
  [f.name, lastDistance.toFixed(3), $('th').value, ok ? 'ACCEPT' : 'REJECT'].forEach(t => row.insertCell().textContent = t);
});

$('resetBtn').addEventListener('click', () => {
  enrolledCode = null; lastDistance = null;
  $('enrollStatus').textContent = 'Not enrolled yet.';
  $('badge').textContent = 'WAITING'; $('badge').className = '';
  $('dist').textContent = '-'; $('fill').style.width = '0'; $('log').innerHTML = ''; $('maps').innerHTML = '';
});

showResult();
</script>
</body>
</html>