<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Time Clock</title>
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Time Clock">
<meta name="mobile-web-app-capable" content="yes">
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>⏱</text></svg>">
<style>
  :root {
    --bg: #f6f5f2; --card: #fff; --ink: #1d1d1f; --muted: #6b6b70; --line: #e4e2dc;
    --green: #1f8a4c; --green-bg: #e6f4ec; --red: #c0392b; --red-bg: #fbeae8; --accent: #2b59c3;
  }
  @media (prefers-color-scheme: dark) {
    :root { --bg: #16161a; --card: #212126; --ink: #f2f2f4; --muted: #9a9aa3; --line: #33333a;
      --green: #43c07a; --green-bg: #1d3326; --red: #ef6b5c; --red-bg: #3a2220; --accent: #7fa2ff; }
  }
  * { box-sizing: border-box; }
  body { margin: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background: var(--bg); color: var(--ink); }
  nav { display: flex; gap: 4px; justify-content: center; padding: 16px; }
  nav button { border: 1px solid var(--line); background: var(--card); color: var(--ink); padding: 8px 18px; border-radius: 999px; font-size: 15px; cursor: pointer; }
  nav button.active { background: var(--ink); color: var(--bg); border-color: var(--ink); }
  main { max-width: 760px; margin: 0 auto; padding: 0 16px 48px; }
  .page { display: none; } .page.active { display: block; }
  .card { background: var(--card); border: 1px solid var(--line); border-radius: 14px; padding: 20px; margin-bottom: 16px; }
  .status { text-align: center; font-size: 15px; color: var(--muted); min-height: 44px; }
  .status strong { color: var(--ink); font-size: 28px; display: block; font-variant-numeric: tabular-nums; margin-top: 4px; }
  .buttons { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin: 18px 0 6px; }
  .big { font-size: 22px; font-weight: 600; padding: 34px 10px; border-radius: 14px; border: 2px solid; cursor: pointer; transition: opacity .15s; }
  .big:disabled { opacity: .3; cursor: not-allowed; }
  #inBtn { background: var(--green-bg); color: var(--green); border-color: var(--green); }
  #outBtn { background: var(--red-bg); color: var(--red); border-color: var(--red); }
  .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
  .stat { background: var(--card); border: 1px solid var(--line); border-radius: 14px; padding: 14px; }
  .stat .label { font-size: 12px; color: var(--muted); text-transform: uppercase; letter-spacing: .04em; }
  .stat .value { font-size: 24px; font-weight: 600; margin-top: 4px; font-variant-numeric: tabular-nums; }
  .stat .sub { font-size: 12px; color: var(--muted); margin-top: 2px; }
  h2 { font-size: 17px; margin: 0 0 12px; }
  table { width: 100%; border-collapse: collapse; font-size: 14px; font-variant-numeric: tabular-nums; }
  th, td { text-align: left; padding: 8px 6px; border-bottom: 1px solid var(--line); }
  th { color: var(--muted); font-weight: 500; font-size: 12px; text-transform: uppercase; letter-spacing: .04em; }
  td.num, th.num { text-align: right; }
  tr.current td { font-weight: 600; }
  .tag { font-size: 11px; background: var(--accent); color: #fff; border-radius: 999px; padding: 2px 7px; margin-left: 6px; font-weight: 500; }
  .cal-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
  .cal-head button { border: 1px solid var(--line); background: var(--card); color: var(--ink); border-radius: 8px; padding: 6px 12px; cursor: pointer; font-size: 16px; }
  .grid { display: grid; grid-template-columns: repeat(7, 1fr) 70px; gap: 4px; }
  .dow { font-size: 11px; color: var(--muted); text-align: center; text-transform: uppercase; padding: 4px 0; }
  .day { min-height: 64px; border: 1px solid var(--line); border-radius: 8px; padding: 5px; font-size: 12px; cursor: pointer; background: var(--card); }
  .day.other { opacity: .35; }
  .day.today { outline: 2px solid var(--accent); }
  .day.worked { background: var(--green-bg); border-color: var(--green); }
  .day .n { color: var(--muted); }
  .day .h { font-weight: 600; font-size: 14px; margin-top: 8px; color: var(--green); }
  .wk { font-size: 12px; text-align: center; display: flex; flex-direction: column; justify-content: center; color: var(--muted); }
  .wk b { color: var(--ink); font-size: 14px; }
  #dayDetail { margin-top: 14px; font-size: 14px; }
  #dayDetail button { border: none; background: none; color: var(--red); cursor: pointer; font-size: 13px; }
  .note { font-size: 13px; color: var(--muted); line-height: 1.5; }
  .tools { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 10px; }
  .tools button, .tools label { border: 1px solid var(--line); background: var(--card); color: var(--ink); border-radius: 8px; padding: 6px 12px; cursor: pointer; font-size: 13px; }
  body:not(.signed-in) nav, body:not(.signed-in) main { display: none; }
  body.signed-in #login { display: none; }
  #login { max-width: 420px; margin: 18vh auto 0; padding: 0 16px; text-align: center; }
  #login h1 { font-size: 26px; margin: 0 0 8px; }
  #login .big { width: 100%; padding: 18px; font-size: 17px; background: var(--card); color: var(--ink); border-color: var(--line); }
  #loginMsg { margin-top: 14px; }
  #syncState { font-size: 12px; color: var(--muted); text-align: center; margin-top: 8px; }
  @media (max-width: 560px) { .stats { grid-template-columns: 1fr; } .grid { grid-template-columns: repeat(7, 1fr); } .wk, .dow.wkh { display: none; } }
</style>
</head>
<body>
<section id="login">
  <h1>⏱ Time Clock</h1>
  <p class="note">Sign in once on each device. Your hours stay in sync between your phone and computer.</p>
  <button class="big" id="signInBtn">Sign in with Google</button>
  <p class="note" id="loginMsg"></p>
</section>
<nav>
  <button data-page="clock" class="active">Clock</button>
  <button data-page="calendar">Calendar</button>
  <button data-page="pay">Paychecks</button>
</nav>
<main>
  <!-- CLOCK PAGE -->
  <section id="clock" class="page active">
    <div class="card">
      <div class="status" id="status"></div>
      <div class="buttons">
        <button class="big" id="inBtn">Clock In</button>
        <button class="big" id="outBtn">Clock Out</button>
      </div>
      <div id="syncState"></div>
    </div>
    <div class="stats">
      <div class="stat"><div class="label">Today</div><div class="value" id="sToday"></div></div>
      <div class="stat"><div class="label">This work week</div><div class="value" id="sWeek"></div><div class="sub" id="sWeekRange"></div></div>
      <div class="stat"><div class="label">Next paycheck</div><div class="value" id="sPay"></div><div class="sub" id="sPayDate"></div></div>
    </div>
  </section>

  <!-- CALENDAR PAGE -->
  <section id="calendar" class="page">
    <div class="card">
      <div class="cal-head">
        <button id="prevM">‹</button><h2 id="calTitle" style="margin:0"></h2><button id="nextM">›</button>
      </div>
      <div class="grid" id="calGrid"></div>
      <div id="dayDetail"></div>
    </div>
    <p class="note">Rows run Wednesday → Tuesday, matching your work week. The right column is that week's total. Click a day to see its shifts.</p>
  </section>

  <!-- PAY PAGE -->
  <section id="pay" class="page">
    <div class="card">
      <h2>Paychecks at $12/hr</h2>
      <table>
        <thead><tr><th>Payday</th><th>Pay period</th><th class="num">Hours</th><th class="num">Pay</th></tr></thead>
        <tbody id="payBody"></tbody>
      </table>
    </div>
    <div class="card">
      <h2>Work weeks</h2>
      <table>
        <thead><tr><th>Week (Wed → Tue)</th><th class="num">Hours</th><th class="num">Earned</th></tr></thead>
        <tbody id="weekBody"></tbody>
      </table>
    </div>
    <div class="card">
      <h2>Account &amp; backup</h2>
      <p class="note">Signed in as <b id="who"></b>. Your hours are saved online and sync to every device you sign in on. You can also download a backup file for extra safety.</p>
      <div class="tools">
        <button id="exportBtn">Download backup</button>
        <label>Restore backup<input type="file" id="importFile" accept=".json" hidden></label>
        <button id="signOutBtn">Sign out</button>
      </div>
    </div>
  </section>
</main>

<script type="module">
import { firebaseConfig } from './firebase-config.js';
import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js';
import { getAuth, GoogleAuthProvider, onAuthStateChanged, signInWithPopup, signInWithRedirect, signOut }
  from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js';
import { initializeFirestore, persistentLocalCache, doc, onSnapshot, setDoc, getDoc }
  from 'https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js';

const RATE = 12;
const KEY = 'timeclock.v1';
// First pay period: Wed Nov 18 2026 – Tue Dec 1 2026, paid Fri Dec 4 2026. Then every 14 days.
const PERIOD_ANCHOR = [2026, 10, 18]; // year, monthIndex, day (Wednesday)

const loginMsg = document.getElementById('loginMsg');
const syncState = document.getElementById('syncState');
let data = { sessions: [], open: null };
let userDoc = null;

if (!firebaseConfig.apiKey || firebaseConfig.apiKey.startsWith('PASTE')) {
  document.getElementById('signInBtn').disabled = true;
  loginMsg.textContent = 'Setup not finished: fill in firebase-config.js (see SETUP.md).';
  throw new Error('firebase-config.js not filled in');
}

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
// Offline cache: clock in/out works without signal and syncs when you're back online.
const db = initializeFirestore(app, { localCache: persistentLocalCache() });

document.getElementById('signInBtn').onclick = async () => {
  const provider = new GoogleAuthProvider();
  try { await signInWithPopup(auth, provider); }
  catch (e) {
    if (e.code === 'auth/popup-blocked' || e.code === 'auth/operation-not-supported-in-this-environment') {
      await signInWithRedirect(auth, provider);
    } else if (e.code !== 'auth/popup-closed-by-user' && e.code !== 'auth/cancelled-popup-request') {
      loginMsg.textContent = 'Sign-in failed: ' + (e.code || e.message);
    }
  }
};
document.getElementById('signOutBtn').onclick = () => signOut(auth);

let unsub = null;
onAuthStateChanged(auth, async user => {
  if (unsub) { unsub(); unsub = null; }
  document.body.classList.toggle('signed-in', !!user);
  if (!user) { userDoc = null; data = { sessions: [], open: null }; return; }
  document.getElementById('who').textContent = user.email;
  userDoc = doc(db, 'users', user.uid);
  // One-time: move hours saved by the old local-only version into the cloud.
  try {
    const old = JSON.parse(localStorage.getItem(KEY) || 'null');
    if (old && old.sessions && old.sessions.length) {
      const snap = await getDoc(userDoc);
      if (!snap.exists() || !(snap.data().sessions || []).length) {
        await setDoc(userDoc, { sessions: old.sessions, open: old.open || null });
      }
      localStorage.removeItem(KEY);
    }
  } catch (e) { console.warn('Migration skipped', e); }
  unsub = onSnapshot(userDoc, { includeMetadataChanges: true }, snap => {
    const d = snap.data() || {};
    data = { sessions: d.sessions || [], open: d.open || null };
    syncState.textContent = snap.metadata.hasPendingWrites ? 'Saving… (will sync when online)' : 'Synced ✓';
    render();
  }, e => { syncState.textContent = 'Sync error: ' + e.code; });
});

function save() {
  if (!userDoc) return;
  render();
  setDoc(userDoc, { sessions: data.sessions, open: data.open })
    .catch(e => alert('Could not save: ' + (e.code || e.message)));
}

// ---- date helpers (local time, DST-safe day math) ----
const pad = n => String(n).padStart(2, '0');
const keyOf = d => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
const parseKey = k => { const [y, m, d] = k.split('-').map(Number); return new Date(y, m - 1, d); };
const addDays = (d, n) => new Date(d.getFullYear(), d.getMonth(), d.getDate() + n);
const dayNum = d => Math.round(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()) / 86400000);
const startOfDay = d => new Date(d.getFullYear(), d.getMonth(), d.getDate());
// Work week starts Wednesday (getDay() === 3)
const weekStart = d => addDays(startOfDay(d), -((d.getDay() - 3 + 7) % 7));
const anchor = new Date(...PERIOD_ANCHOR);
function periodOf(d) {
  const idx = Math.floor((dayNum(d) - dayNum(anchor)) / 14);
  const start = addDays(anchor, idx * 14);
  return { idx, start, end: addDays(start, 13), payday: addDays(start, 16) };
}
const fmtDate = (d, opts = { month: 'short', day: 'numeric' }) => d.toLocaleDateString(undefined, opts);
const fmtTime = ms => new Date(ms).toLocaleTimeString(undefined, { hour: 'numeric', minute: '2-digit' });
const fmtHrs = h => { const m = Math.round(h * 60); return `${Math.floor(m / 60)}h ${pad(m % 60)}m`; };
const fmtDec = h => h.toFixed(2);
const money = n => n.toLocaleString(undefined, { style: 'currency', currency: 'USD' });

// Hours per day. A shift is counted on the day you clocked in.
function hoursByDay(includeOpen = true) {
  const map = {};
  const all = [...data.sessions];
  if (includeOpen && data.open) all.push({ in: data.open, out: Date.now(), live: true });
  for (const s of all) {
    const k = keyOf(new Date(s.in));
    map[k] = (map[k] || 0) + (s.out - s.in) / 3600000;
  }
  return map;
}
function sumRange(map, start, end) {
  let t = 0;
  for (let d = start; dayNum(d) <= dayNum(end); d = addDays(d, 1)) t += map[keyOf(d)] || 0;
  return t;
}

// ---- clock page ----
const inBtn = document.getElementById('inBtn'), outBtn = document.getElementById('outBtn');
inBtn.onclick = () => { if (data.open) return; data.open = Date.now(); save(); render(); };
outBtn.onclick = () => {
  if (!data.open) return;
  data.sessions.push({ in: data.open, out: Date.now() });
  data.open = null; save(); render();
};

function renderClock() {
  const map = hoursByDay();
  const now = new Date();
  inBtn.disabled = !!data.open; outBtn.disabled = !data.open;
  const st = document.getElementById('status');
  if (data.open) {
    st.innerHTML = `Clocked in at ${fmtTime(data.open)}<strong>${fmtHrs((Date.now() - data.open) / 3600000)}</strong>`;
  } else {
    const last = data.sessions[data.sessions.length - 1];
    st.innerHTML = last
      ? `Last shift: ${fmtDate(new Date(last.in))}, ${fmtTime(last.in)} – ${fmtTime(last.out)}<strong>${fmtHrs((last.out - last.in) / 3600000)}</strong>`
      : `You're clocked out<strong>Ready when you are</strong>`;
  }
  document.getElementById('sToday').textContent = fmtHrs(map[keyOf(now)] || 0);
  const ws = weekStart(now), we = addDays(ws, 6);
  document.getElementById('sWeek').textContent = fmtHrs(sumRange(map, ws, we));
  document.getElementById('sWeekRange').textContent = `Wed ${fmtDate(ws)} – Tue ${fmtDate(we)}`;
  const p = periodOf(now);
  const hrs = sumRange(map, p.start, p.end);
  document.getElementById('sPay').textContent = money(hrs * RATE);
  document.getElementById('sPayDate').textContent = `Fri ${fmtDate(p.payday)} · ${fmtDec(hrs)} hrs so far`;
}

// ---- calendar page ----
let calMonth = new Date(new Date().getFullYear(), new Date().getMonth(), 1);
let selectedDay = null;
document.getElementById('prevM').onclick = () => { calMonth = new Date(calMonth.getFullYear(), calMonth.getMonth() - 1, 1); renderCal(); };
document.getElementById('nextM').onclick = () => { calMonth = new Date(calMonth.getFullYear(), calMonth.getMonth() + 1, 1); renderCal(); };

function renderCal() {
  const map = hoursByDay();
  document.getElementById('calTitle').textContent = calMonth.toLocaleDateString(undefined, { month: 'long', year: 'numeric' });
  const g = document.getElementById('calGrid');
  let html = ['Wed', 'Thu', 'Fri', 'Sat', 'Sun', 'Mon', 'Tue'].map(d => `<div class="dow">${d}</div>`).join('') + '<div class="dow wkh">Week</div>';
  const monthEnd = new Date(calMonth.getFullYear(), calMonth.getMonth() + 1, 0);
  const todayK = keyOf(new Date());
  for (let ws = weekStart(calMonth); dayNum(ws) <= dayNum(monthEnd); ws = addDays(ws, 7)) {
    for (let i = 0; i < 7; i++) {
      const d = addDays(ws, i), k = keyOf(d), h = map[k] || 0;
      const cls = ['day', d.getMonth() !== calMonth.getMonth() && 'other', k === todayK && 'today', h > 0 && 'worked'].filter(Boolean).join(' ');
      html += `<div class="${cls}" data-k="${k}"><div class="n">${d.getDate()}</div>${h > 0 ? `<div class="h">${fmtDec(h)}h</div>` : ''}</div>`;
    }
    html += `<div class="wk"><b>${fmtDec(sumRange(map, ws, addDays(ws, 6)))}</b>hrs</div>`;
  }
  g.innerHTML = html;
  g.querySelectorAll('.day').forEach(el => el.onclick = () => { selectedDay = el.dataset.k; renderDetail(); });
  renderDetail();
}

function renderDetail() {
  const box = document.getElementById('dayDetail');
  if (!selectedDay) { box.innerHTML = ''; return; }
  const list = data.sessions.map((s, i) => ({ ...s, i })).filter(s => keyOf(new Date(s.in)) === selectedDay);
  const title = fmtDate(parseKey(selectedDay), { weekday: 'long', month: 'long', day: 'numeric' });
  if (!list.length) { box.innerHTML = `<b>${title}</b> — no shifts.`; return; }
  const total = list.reduce((t, s) => t + (s.out - s.in) / 3600000, 0);
  box.innerHTML = `<b>${title}</b> — ${fmtHrs(total)} (${money(total * RATE)})<table>` +
    list.map(s => `<tr><td>${fmtTime(s.in)} – ${fmtTime(s.out)}</td><td class="num">${fmtHrs((s.out - s.in) / 3600000)}</td><td class="num"><button data-i="${s.i}">Delete</button></td></tr>`).join('') + '</table>';
  box.querySelectorAll('button[data-i]').forEach(b => b.onclick = () => {
    if (!confirm('Delete this shift? This cannot be undone.')) return;
    data.sessions.splice(+b.dataset.i, 1); save(); render();
  });
}

// ---- pay page ----
function renderPay() {
  const map = hoursByDay();
  const now = new Date();
  const keys = Object.keys(map).sort();
  const first = keys.length ? parseKey(keys[0]) : now;
  const cur = periodOf(now);
  // Pay periods: from first worked period (or the first payday) up to the current one
  let rows = '';
  for (let i = cur.idx; i >= Math.min(periodOf(first).idx, 0); i--) {
    const start = addDays(anchor, i * 14), end = addDays(start, 13), payday = addDays(start, 16);
    const hrs = sumRange(map, start, end);
    const isCur = i === cur.idx;
    rows += `<tr class="${isCur ? 'current' : ''}"><td>Fri ${fmtDate(payday, { month: 'short', day: 'numeric', year: 'numeric' })}${isCur ? '<span class="tag">upcoming</span>' : ''}</td>
      <td>${fmtDate(start)} – ${fmtDate(end)}</td><td class="num">${fmtDec(hrs)}</td><td class="num">${money(hrs * RATE)}</td></tr>`;
  }
  document.getElementById('payBody').innerHTML = rows;

  let wrows = '';
  const curW = weekStart(now);
  for (let ws = curW; dayNum(ws) >= dayNum(weekStart(first)); ws = addDays(ws, -7)) {
    const hrs = sumRange(map, ws, addDays(ws, 6));
    wrows += `<tr class="${ws.getTime() === curW.getTime() ? 'current' : ''}"><td>${fmtDate(ws)} – ${fmtDate(addDays(ws, 6))}</td><td class="num">${fmtDec(hrs)}</td><td class="num">${money(hrs * RATE)}</td></tr>`;
  }
  document.getElementById('weekBody').innerHTML = wrows;
}

document.getElementById('exportBtn').onclick = () => {
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' }));
  a.download = `timeclock-backup-${keyOf(new Date())}.json`; a.click();
};
document.getElementById('importFile').onchange = async e => {
  const f = e.target.files[0]; if (!f) return;
  try {
    const d = JSON.parse(await f.text());
    if (!Array.isArray(d.sessions)) throw 0;
    if (!confirm(`Replace current data with backup (${d.sessions.length} shifts)?`)) return;
    data = { sessions: d.sessions, open: d.open || null }; save(); render();
  } catch { alert('That file is not a valid backup.'); }
  e.target.value = '';
};

// ---- nav ----
document.querySelectorAll('nav button').forEach(b => b.onclick = () => {
  document.querySelectorAll('nav button, .page').forEach(x => x.classList.remove('active'));
  b.classList.add('active'); document.getElementById(b.dataset.page).classList.add('active');
  render();
});

function render() { renderClock(); renderCal(); renderPay(); }
render();
setInterval(() => { if (data.open) renderClock(); }, 1000);
</script>
</body>
</html>

