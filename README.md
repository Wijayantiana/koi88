<!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Animasi Koi</title>
<style>
:root{color-scheme:light dark}
body{font-family:system-ui,sans-serif;max-width:900px;margin:auto;padding:16px}
canvas{width:100%;height:auto}
label{display:block;margin:8px 0}
button{font-size:1rem;padding:10px 16px}
</style></head><body>
<label>Pilih 1.png dan 2.png sekaligus <input type="file" id="file" accept="image/png" multiple></label>
<canvas id="c" width="1920" height="1080"></canvas>
<div id="atur"></div>
<button id="rec">Rekam 1 putaran</button> <span id="info" role="status"></span>
<script>
// NILAI AWAL: [label, min, maks, nilai]
const opsi = {
  detik:  ["Lama 1 putaran (detik)", 2, 20, 8],
  ukuran: ["Ukuran ikan (px)", 100, 1000, 500],
  jarak:  ["Jarak dari pusat (px)", 0, 500, 200],
  sudut1: ["Sudut ikan 1", -180, 180, 0],
  sudut2: ["Sudut ikan 2", -180, 180, 0],
  arah:   ["Arah (-1 kiri, 1 kanan)", -1, 1, 1]
};
const $ = id => document.getElementById(id), v = {};
for (const [k, [nama, min, max, val]] of Object.entries(opsi)) {
  v[k] = val;
  const l = document.createElement("label");
  l.innerHTML = `${nama}: <output>${val}</output> <input type="range" min="${min}" max="${max}" step="${k === "arah" ? 2 : 1}" value="${val}">`;
  l.querySelector("input").oninput = e => { v[k] = +e.target.value; l.querySelector("output").value = e.target.value; };
  $("atur").append(l);
}
$("atur").insertAdjacentHTML("beforeend", '<label>Warna latar <input type="color" id="latar" value="#00b140"></label>');

const c = $("c"), x = c.getContext("2d");
let ikan = [], mulai = performance.now();
$("file").onchange = async e => {
  const f = [...e.target.files].sort((a, b) => a.name.localeCompare(b.name));
  if (f.length !== 2) { $("info").textContent = "Pilih tepat 2 file."; return; }
  ikan = await Promise.all(f.map(a => createImageBitmap(a)));
  $("info").textContent = "";
};
function gambar(t) {
  x.fillStyle = $("latar").value;
  x.fillRect(0, 0, c.width, c.height);
  const putar = v.arah * 2 * Math.PI * ((t - mulai) / (v.detik * 1000));
  ikan.forEach((img, i) => {
    const posisi = putar + i * Math.PI, s = v.ukuran / Math.max(img.width, img.height);
    x.save();
    x.translate(c.width / 2 + v.jarak * Math.cos(posisi), c.height / 2 + v.jarak * Math.sin(posisi));
    x.rotate(putar + (i ? v.sudut2 : v.sudut1) * Math.PI / 180);
    x.drawImage(img, -img.width * s / 2, -img.height * s / 2, img.width * s, img.height * s);
    x.restore();
  });
  requestAnimationFrame(gambar);
}
requestAnimationFrame(gambar);

$("rec").onclick = () => {
  if (ikan.length !== 2) { $("info").textContent = "Pilih gambar dulu."; return; }
  const tipe = ["video/mp4", "video/webm"].find(t => MediaRecorder.isTypeSupported(t));
  const r = new MediaRecorder(c.captureStream(30), { mimeType: tipe, videoBitsPerSecond: 16e6 });
  const data = [];
  r.ondataavailable = e => data.push(e.data);
  r.onstop = () => {
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob(data, { type: tipe }));
    a.download = "koi." + (tipe.includes("mp4") ? "mp4" : "webm");
    a.click();
    $("rec").disabled = false; $("info").textContent = "Selesai, cek folder Downloads.";
  };
  mulai = performance.now();
  $("rec").disabled = true; $("info").textContent = "Merekam, jangan pindah tab...";
  r.start();
  setTimeout(() => r.stop(), v.detik * 1000);
};
</script></body></html>
