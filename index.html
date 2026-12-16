<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NavBuddy phone page</title>
<style>
  :root { --bg:#10141a; --card:#1b222c; --text:#eef2f7; --mut:#93a0b2; --acc:#33c3ff; --ok:#3ddc84; --bad:#ff6b6b; }
  * { box-sizing: border-box; }
  body { margin:0; padding:16px; background:var(--bg); color:var(--text); font:16px/1.4 system-ui, sans-serif; max-width:520px; margin-inline:auto; }
  h1 { font-size:22px; margin:0 0 4px; }
  .card { background:var(--card); border-radius:14px; padding:14px; margin:12px 0; }
  button { font:inherit; padding:12px 14px; border:0; border-radius:10px; background:var(--acc); color:#04212e; font-weight:600; }
  button.sec { background:#2b3645; color:var(--text); }
  button:disabled { opacity:.45; }
  input[type=text] { width:100%; font:inherit; padding:12px; border-radius:10px; border:1px solid #33404f; background:#0f141b; color:var(--text); }
  .row { display:flex; gap:8px; margin-top:8px; }
  .row > * { flex:1; }
  .pill { display:inline-block; padding:2px 10px; border-radius:99px; font-size:13px; background:#2b3645; }
  .pill.ok { background:#16422b; color:var(--ok); }
  .res { padding:10px; border-top:1px solid #2b3645; }
  .res:first-child { border-top:0; }
  .big { font-size:30px; font-weight:700; }
  .mut { color:var(--mut); font-size:14px; }
  #log { font:12px/1.4 ui-monospace, monospace; color:var(--mut); max-height:120px; overflow:auto; white-space:pre-wrap; }
</style>
</head>
<body>
<h1>NavBuddy</h1>
<div class="mut">Phone page for your pocket navigator. Use Chrome on Android.</div>

<div class="card">
  <div>Gadget: <span id="bleState" class="pill">not connected</span></div>
  <div class="row"><button id="btnConnect">1. Connect to NavBuddy</button></div>
</div>

<div class="card">
  <div>2. Where to?</div>
  <input id="q" type="text" placeholder="Type a place, e.g. Lulu Mall Kochi">
  <div class="row"><button id="btnSearch" class="sec">Search</button></div>
  <div id="results"></div>
  <div class="mut" id="destInfo"></div>
</div>

<div class="card">
  <div class="row">
    <button id="btnStart" disabled>3. Start</button>
    <button id="btnSim" class="sec" disabled>Test drive</button>
    <button id="btnStop" class="sec" disabled>Stop</button>
  </div>
  <div style="margin-top:12px" class="big" id="nextTurn">-</div>
  <div class="mut" id="nextInfo">Not navigating</div>
</div>

<div class="card"><div id="log"></div></div>

<script>
'use strict';
const SERVICE = '6e400001-b5a3-f393-e0a9-e50e24dcca9e';
const RX      = '6e400002-b5a3-f393-e0a9-e50e24dcca9e';
const NAMES = ['straight','left','right','slight left','slight right','sharp left','sharp right','U-turn','roundabout','arrive'];

let chr = null, dev = null, dest = null, route = null, watchId = null, simTimer = null;
let offCount = 0, rerouting = false, sending = false, lastLine = '', lastSent = 0, wakeLock = null;

const $ = id => document.getElementById(id);
function log(m) { const l = $('log'); l.textContent = new Date().toLocaleTimeString() + '  ' + m + '\n' + l.textContent.slice(0, 1500); }

// ---------------- geometry ----------------
const R = 6371000, rad = d => d * Math.PI / 180;
function hav(a, b) {                       // a, b = [lon, lat]
  const dLat = rad(b[1] - a[1]), dLon = rad(b[0] - a[0]);
  const h = Math.sin(dLat / 2) ** 2 + Math.cos(rad(a[1])) * Math.cos(rad(b[1])) * Math.sin(dLon / 2) ** 2;
  return 2 * R * Math.asin(Math.sqrt(h));
}
function projectToSeg(p, a, b) {           // distance from p to segment a-b, and where along it
  const kx = Math.cos(rad(p[1])) * R * Math.PI / 180, ky = R * Math.PI / 180;
  const ax = (a[0] - p[0]) * kx, ay = (a[1] - p[1]) * ky;
  const bx = (b[0] - p[0]) * kx, by = (b[1] - p[1]) * ky;
  const dx = bx - ax, dy = by - ay, L2 = dx * dx + dy * dy;
  let t = L2 ? -(ax * dx + ay * dy) / L2 : 0;
  t = Math.max(0, Math.min(1, t));
  return { dist: Math.hypot(ax + t * dx, ay + t * dy), t, segLen: Math.sqrt(L2) };
}
function snap(rt, p) {                     // closest point on the route -> distance along route
  const n = rt.coords.length;
  const search = (from, to) => {
    let best = { dist: Infinity, i: from, t: 0, segLen: 0 };
    for (let i = from; i < to; i++) {
      const r = projectToSeg(p, rt.coords[i], rt.coords[i + 1]);
      if (r.dist < best.dist) best = { dist: r.dist, i, t: r.t, segLen: r.segLen };
    }
    return best;
  };
  let best = search(Math.max(0, rt.lastIdx - 3), Math.min(n - 1, rt.lastIdx + 120));
  if (best.dist > 100) best = search(0, n - 1);
  rt.lastIdx = best.i;
  return { dist: best.dist, progress: rt.cum[best.i] + best.t * best.segLen };
}
function pointAt(rt, s) {                  // used by the test drive
  s = Math.max(0, Math.min(rt.total, s));
  let i = 0;
  while (i < rt.cum.length - 2 && rt.cum[i + 1] < s) i++;
  const seg = rt.cum[i + 1] - rt.cum[i] || 1, t = (s - rt.cum[i]) / seg;
  const a = rt.coords[i], b = rt.coords[i + 1];
  return [a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t];
}

// ---------------- route + turns ----------------
function prepRoute(r) {
  const coords = r.geometry.coordinates;
  const cum = [0];
  for (let i = 1; i < coords.length; i++) cum.push(cum[i - 1] + hav(coords[i - 1], coords[i]));
  const total = cum[cum.length - 1];
  const steps = r.legs.flatMap(l => l.steps);
  const scale = r.distance > 0 ? total / r.distance : 1;
  let acc = 0;
  steps.forEach(s => { acc += s.distance * scale; s.endCum = acc; });
  return { coords, cum, total, steps, duration: r.duration, lastIdx: 0 };
}
function maneuverCode(m) {
  const t = m.type, mod = m.modifier || '';
  if (t === 'arrive') return 9;
  if (t === 'roundabout' || t === 'rotary') return 8;
  switch (mod) {
    case 'uturn': return 7;
    case 'sharp left': return 5;
    case 'left': return 1;
    case 'slight left': return 3;
    case 'slight right': return 4;
    case 'right': return 2;
    case 'sharp right': return 6;
    default: return 0;
  }
}
function clean(s) {
  return (s || '').normalize('NFD').replace(/[̀-ͯ]/g, '').replace(/[|\n\r]/g, ' ').replace(/[^\x20-\x7e]/g, '').trim().slice(0, 40);
}
function nextTurn(rt, progress) {          // what should the gadget show right now?
  const steps = rt.steps;
  let i = steps.findIndex(s => s.endCum > progress + 0.5);
  if (i < 0) i = steps.length - 1;
  const nxt = steps[Math.min(i + 1, steps.length - 1)];
  const code = maneuverCode(nxt.maneuver);
  const dist = Math.max(0, Math.round(steps[i].endCum - progress));
  const street = code === 9 ? 'Destination' : clean(nxt.name || nxt.ref);
  const exit = (code === 8 && nxt.maneuver.exit) ? nxt.maneuver.exit : 0;
  return { code, dist, street, exit };
}
function buildLine(rt, progress, speedKmh) {
  const nt = nextTurn(rt, progress);
  const remaining = Math.max(0, rt.total - progress);
  const eta = Math.max(0, Math.round(rt.duration * (remaining / rt.total) / 60));
  const rem10 = Math.round(remaining / 100);
  return { nt, remaining, line: [nt.code, nt.dist, Math.round(speedKmh), eta, rem10, nt.exit, nt.street].join('|') };
}

// ---------------- Bluetooth ----------------
function setBle(on) {
  const s = $('bleState');
  s.textContent = on ? 'connected' : 'not connected';
  s.className = 'pill' + (on ? ' ok' : '');
  updateButtons();
}
async function connectBle() {
  if (!navigator.bluetooth) { alert('This browser has no Web Bluetooth. Use Chrome on an Android phone.'); return; }
  try {
    dev = await navigator.bluetooth.requestDevice({ filters: [{ namePrefix: 'NavBuddy' }], optionalServices: [SERVICE] });
    dev.addEventListener('gattserverdisconnected', () => { chr = null; setBle(false); log('Bluetooth disconnected'); });
    const srv = await dev.gatt.connect();
    const svc = await srv.getPrimaryService(SERVICE);
    chr = await svc.getCharacteristic(RX);
    setBle(true);
    log('Connected to ' + dev.name);
  } catch (e) { log('Connect failed: ' + e.message); }
}
async function sendLine(line) {
  if (!chr || sending) return;
  sending = true;
  try {
    const data = new TextEncoder().encode(line + '\n');
    for (let i = 0; i < data.length; i += 20) {
      const chunk = data.slice(i, i + 20);
      if (chr.writeValueWithoutResponse) await chr.writeValueWithoutResponse(chunk);
      else await chr.writeValue(chunk);
    }
    lastLine = line; lastSent = Date.now();
  } catch (e) { log('Send failed: ' + e.message); }
  sending = false;
}

// ---------------- search + routing ----------------
async function search() {
  const q = $('q').value.trim();
  if (!q) return;
  $('results').textContent = 'Searching...';
  try {
    const r = await fetch('https://nominatim.openstreetmap.org/search?format=json&limit=5&q=' + encodeURIComponent(q));
    const j = await r.json();
    const box = $('results');
    box.textContent = '';
    if (!j.length) { box.textContent = 'Nothing found. Try adding the city name.'; return; }
    j.forEach(p => {
      const d = document.createElement('div');
      d.className = 'res';
      d.textContent = p.display_name;
      d.onclick = () => {
        dest = [parseFloat(p.lon), parseFloat(p.lat)];
        $('destInfo').textContent = 'Going to: ' + p.display_name;
        box.textContent = '';
        updateButtons();
      };
      box.appendChild(d);
    });
  } catch (e) { $('results').textContent = 'Search failed: ' + e.message; }
}
async function getRoute(from, to) {
  const url = 'https://router.project-osrm.org/route/v1/driving/' + from[0] + ',' + from[1] + ';' + to[0] + ',' + to[1] +
              '?overview=full&geometries=geojson&steps=true';
  const r = await fetch(url);
  const j = await r.json();
  if (!j.routes || !j.routes.length) throw new Error(j.message || j.code || 'no route');
  return prepRoute(j.routes[0]);
}

// ---------------- navigating ----------------
function onPosition(lonlat, speedMs) {
  if (!route) return;
  const sn = snap(route, lonlat);
  if (sn.dist > 60) offCount++; else offCount = 0;
  if (offCount >= 3 && !rerouting && !simTimer) reroute(lonlat);
  const kmh = (speedMs || 0) * 3.6;
  const b = buildLine(route, sn.progress, kmh);
  $('nextTurn').textContent = NAMES[b.nt.code] + '  ' + b.nt.dist + ' m';
  $('nextInfo').textContent = (b.nt.street || '') + '  |  ' + (b.remaining / 1000).toFixed(1) + ' km left' + (sn.dist > 60 ? '  |  off route' : '');
  if (b.line !== lastLine) sendLine(b.line);
}
async function reroute(from) {
  rerouting = true; log('Off route - finding a new way');
  try { route = await getRoute(from, dest); offCount = 0; log('New route ready'); }
  catch (e) { log('Reroute failed: ' + e.message); }
  rerouting = false;
}
async function startNav(simulate) {
  if (!dest) return;
  stopNav(true);
  try { if (navigator.wakeLock) wakeLock = await navigator.wakeLock.request('screen'); } catch (e) {}
  $('nextInfo').textContent = 'Getting your location...';
  navigator.geolocation.getCurrentPosition(async pos => {
    try {
      const from = [pos.coords.longitude, pos.coords.latitude];
      route = await getRoute(from, dest);
      log('Route: ' + (route.total / 1000).toFixed(1) + ' km, ' + route.steps.length + ' steps');
      if (simulate) {
        let s = 0;
        simTimer = setInterval(() => {
          s += 11;                                       // about 40 km/h
          onPosition(pointAt(route, s), 11);
          if (s >= route.total) { clearInterval(simTimer); simTimer = null; }
        }, 1000);
      } else {
        watchId = navigator.geolocation.watchPosition(
          p => onPosition([p.coords.longitude, p.coords.latitude], p.coords.speed),
          e => log('GPS error: ' + e.message),
          { enableHighAccuracy: true, maximumAge: 1000, timeout: 15000 });
      }
      updateButtons();
    } catch (e) { $('nextInfo').textContent = 'Route failed: ' + e.message; log('Route failed: ' + e.message); }
  }, e => { $('nextInfo').textContent = 'Allow location access, then try again'; log('Location error: ' + e.message); },
  { enableHighAccuracy: true, timeout: 20000 });
}
function stopNav(quiet) {
  if (watchId !== null) navigator.geolocation.clearWatch(watchId);
  if (simTimer) clearInterval(simTimer);
  watchId = null; simTimer = null; route = null; offCount = 0;
  if (wakeLock) { wakeLock.release().catch(() => {}); wakeLock = null; }
  if (!quiet) { $('nextTurn').textContent = '-'; $('nextInfo').textContent = 'Not navigating'; }
  updateButtons();
}
function updateButtons() {
  const navigating = watchId !== null || simTimer !== null;
  $('btnStart').disabled = !(chr && dest) || navigating;
  $('btnSim').disabled = !(chr && dest) || navigating;
  $('btnStop').disabled = !navigating;
}

// keep the gadget alive if GPS goes quiet for a moment
setInterval(() => { if (lastLine && (watchId !== null || simTimer !== null) && Date.now() - lastSent > 4000) sendLine(lastLine); }, 2000);

if (typeof document !== 'undefined' && $('btnConnect')) {
  $('btnConnect').onclick = connectBle;
  $('btnSearch').onclick = search;
  $('q').addEventListener('keydown', e => { if (e.key === 'Enter') search(); });
  $('btnStart').onclick = () => startNav(false);
  $('btnSim').onclick = () => startNav(true);
  $('btnStop').onclick = () => stopNav(false);
}
</script>
</body>
</html>
