<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="교대근무">
<title>교대근무</title>
<style>
:root{color-scheme:light dark;--bg:#fff;--card:#f1f2f4;--fg:#1b1c1f;--sub:#5d6068;--sel:#2563c9;--sun:#c22f2f}
@media(prefers-color-scheme:dark){:root{--bg:#16171a;--card:#26282d;--fg:#f1f1f3;--sub:#a9acb5;--sel:#7fb0ff;--sun:#ff8f8f}}
*{box-sizing:border-box}
body{margin:0 auto;max-width:480px;padding:16px;background:var(--bg);color:var(--fg);font-family:system-ui,sans-serif}
button,select,input{font:inherit;color:inherit;background:var(--card);border:0;border-radius:10px;min-height:44px;padding:0 12px}
.card{background:var(--card);border-radius:14px;padding:16px}
.big{font-size:24px;font-weight:600;margin:4px 0}
.sub,label{font-size:14px;color:var(--sub)}
.row{display:flex;gap:6px;align-items:center;margin:12px 0}
.row>*{flex:1;min-width:0}
#title{flex:3;text-align:center;font-size:18px;font-weight:600}
.grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px;text-align:center}
.day{background:none;padding:4px 0;min-height:56px;font-size:13px}
.day.today{outline:1px solid var(--sub)}
.day.sel{outline:2px solid var(--sel)}
.tag{display:block;margin:4px 4px 0;padding:3px 0;border-radius:6px;font-weight:600}
.주{background:#ffe08a;color:#563c00}
.오{background:#a5e6d6;color:#074a3c}
.야{background:#cbc4ff;color:#2f2580}
.휴{background:#d9dbe0;color:#3b3e45}
.연{background:#ffc4dc;color:#7a1746}
#edit button{padding:0;font-size:14px}
label{display:block;margin:14px 0 4px}
.w{width:100%}
#err{color:var(--sun);font-size:14px}
summary{padding:14px 0;font-weight:600}
</style>
</head>
<body>
<div class="card">
<div class="sub" id="tDate"></div>
<div class="big" id="tShift"></div>
<div class="sub" id="tNext"></div>
</div>
<div class="row">
<button id="prev" aria-label="이전 달">‹</button>
<div id="title"></div>
<button id="next" aria-label="다음 달">›</button>
<button id="now">오늘</button>
</div>
<div class="grid sub" id="week"></div>
<div class="grid" id="cal"></div>
<div class="row"><b id="selText"></b></div>
<div class="row" id="edit"></div>
<div class="card" id="sum"></div>
<details id="set">
<summary>근무 설정</summary>
<label for="preset">근무 패턴</label>
<select id="preset" class="w"></select>
<label for="pattern">반복 순서 (주·오·야·휴)</label>
<input id="pattern" class="w" autocomplete="off">
<div id="err" aria-live="polite"></div>
<label for="base">기준일</label>
<input id="base" class="w" type="date">
<label for="pos">기준일의 내 근무</label>
<select id="pos" class="w"></select>
<label>근무 시간</label>
<div id="times"></div>
</details>
<script>
const $ = id => document.getElementById(id);
const KEY = 'shift-app-v1';
const NAME = {주:'주간', 오:'오후', 야:'야간', 휴:'휴무', 연:'연차'};
const WEEK = ['일','월','화','수','목','금','토'];
const T3 = {주:['06:00','14:00'], 오:['14:00','22:00'], 야:['22:00','06:00']};
const T2 = {주:['07:00','19:00'], 오:['14:00','22:00'], 야:['19:00','07:00']};
const PRESETS = [
['4조 3교대 (20일 주기)', '주주주주주휴오오오오오휴휴야야야야야휴휴', T3],
['4조 2교대 (주주야야휴휴휴휴)', '주주야야휴휴휴휴', T2],
['4조 2교대 (주야휴휴)', '주야휴휴', T2],
['3조 2교대 (주주야야휴휴)', '주주야야휴휴', T2],
['직접 입력', null, null]
];
const clone = x => JSON.parse(JSON.stringify(x));
const key = d => d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
const toDate = k => { const [y, m, d] = k.split('-').map(Number); return new Date(y, m - 1, d); };
const dayNo = k => { const [y, m, d] = k.split('-').map(Number); return Date.UTC(y, m - 1, d) / 864e5; };

let today = key(new Date()), sel = today, view = toDate(today);
view.setDate(1);
let S = {preset:0, pattern:PRESETS[0][1], base:today, pos:0, times:clone(T3), changes:{}};
try {
const saved = JSON.parse(localStorage.getItem(KEY));
if (saved && saved.pattern && saved.times && saved.changes) S = saved;
} catch (e) {}

function save() {
try { localStorage.setItem(KEY, JSON.stringify(S)); }
catch (e) { alert('저장하지 못했어요. 시크릿 모드인지 확인해 주세요.'); }
}
function auto(k) {
const n = S.pattern.length;
return S.pattern[((dayNo(k) - dayNo(S.base) + S.pos) % n + n) % n];
}
const get = k => S.changes[k] || auto(k);
const time = s => S.times[s] ? ' ' + S.times[s].join('~') : '';
const label = k => { const d = toDate(k); return (d.getMonth() + 1) + '월 ' + d.getDate() + '일 (' + WEEK[d.getDay()] + ')'; };
function minutes(s) {
if (!S.times[s]) return 0;
const [a, b] = S.times[s].map(t => { const [h, m] = t.split(':').map(Number); return h * 60 + m; });
return (b - a + 1440) % 1440 || 1440;
}
function el(tag, cls, text) {
const e = document.createElement(tag);
if (cls) e.className = cls;
if (text != null) e.textContent = text;
return e;
}

function draw() {
$('tDate').textContent = '오늘 · ' + label(today);
$('tShift').textContent = NAME[get(today)] + time(get(today));
$('tNext').textContent = '앞으로 1년 안에 휴무가 없어요';
const d = toDate(today);
for (let i = 1; i <= 365; i++) {
d.setDate(d.getDate() + 1);
if ('휴연'.includes(get(key(d)))) {
$('tNext').textContent = '다음 쉬는 날: ' + label(key(d)) + ' · ' + i + '일 뒤';
break;
}
}
const y = view.getFullYear(), m = view.getMonth();
$('title').textContent = y + '년 ' + (m + 1) + '월';
const cal = $('cal'), count = {주:0, 오:0, 야:0, 휴:0, 연:0};
let total = 0;
cal.textContent = '';
for (let i = 0; i < view.getDay(); i++) cal.append(el('span'));
const last = new Date(y, m + 1, 0).getDate();
for (let i = 1; i <= last; i++) {
const date = new Date(y, m, i), k = key(date), s = get(k);
count[s]++;
total += minutes(s);
const b = el('button', 'day' + (k === today ? ' today' : '') + (k === sel ? ' sel' : ''));
const n = el('span', '', i + (S.changes[k] ? '*' : ''));
if (date.getDay() === 0) n.style.color = 'var(--sun)';
b.append(n, el('span', 'tag ' + s, s));
b.setAttribute('aria-label', label(k) + ' ' + NAME[s]);
b.onclick = () => { sel = k; draw(); };
cal.append(b);
}
$('selText').textContent = label(sel) + ' · ' + NAME[get(sel)];
$('sum').textContent = '근무 ' + (count.주 + count.오 + count.야) + '일 · ' + Math.round(total / 6) / 10 +
'시간 · 야간 ' + count.야 + '일 · 휴무/연차 ' + (count.휴 + count.연) + '일';
}

function form() {
$('preset').value = S.preset;
$('pattern').value = S.pattern;
$('base').value = S.base;
$('err').textContent = '';
$('pos').textContent = '';
[...S.pattern].forEach((s, i) => {
let j = i;
while (j > 0 && S.pattern[j - 1] === s) j--;
const o = el('option', '', (i + 1) + '번째 · ' + NAME[s] + ' ' + (i - j + 1) + '일차');
o.value = i;
$('pos').append(o);
});
$('pos').value = S.pos;
$('times').textContent = '';
for (const s of '주오야') {
if (!S.pattern.includes(s) && s === '오') continue;
const row = el('div', 'row');
row.append(el('span', '', NAME[s]));
[0, 1].forEach(i => {
const x = el('input');
x.type = 'time';
x.value = S.times[s][i];
x.style.flex = 2;
x.setAttribute('aria-label', NAME[s] + (i ? ' 종료' : ' 시작'));
x.onchange = () => {
if (!x.value) { x.value = S.times[s][i]; return; }
S.times[s][i] = x.value;
save(); draw();
};
row.append(x);
});
$('times').append(row);
}
}

WEEK.forEach(w => $('week').append(el('span', '', w)));
PRESETS.forEach((p, i) => { const o = el('option', '', p[0]); o.value = i; $('preset').append(o); });
for (const s of '주오야휴연') {
const b = el('button', s, NAME[s]);
b.onclick = () => {
if (s === auto(sel)) delete S.changes[sel]; else S.changes[sel] = s;
save(); draw();
};
$('edit').append(b);
}
function move(n) { view.setMonth(view.getMonth() + n); sel = key(view); draw(); }
function goToday() { today = sel = key(new Date()); view = toDate(today); view.setDate(1); draw(); }
$('prev').onclick = () => move(-1);
$('next').onclick = () => move(1);
$('now').onclick = goToday;
$('preset').onchange = e => {
S.preset = Number(e.target.value);
const p = PRESETS[S.preset];
if (p[1]) { S.pattern = p[1]; S.times = clone(p[2]); S.pos = 0; }
save(); form(); draw();
};
$('pattern').onchange = e => {
const v = e.target.value.replace(/[\s,]/g, '');
if (!/^[주오야휴]+$/.test(v)) { $('err').textContent = '주, 오, 야, 휴만 입력해 주세요. 예: 주주야야휴휴'; return; }
S.pattern = v; S.preset = PRESETS.length - 1; S.pos = 0;
save(); form(); draw();
};
$('base').onchange = e => {
if (!e.target.value) { e.target.value = S.base; return; }
S.base = e.target.value; save(); draw();
};
$('pos').onchange = e => { S.pos = Number(e.target.value); save(); draw(); };
document.addEventListener('visibilitychange', () => {
if (!document.hidden && today !== key(new Date())) goToday();
});
form();
draw();
if (!localStorage.getItem(KEY)) $('set').open = true;
</script>
</body>
</html>
<script>
{
S.push = S.push || [];
S.alarm = S.alarm || {
주: {on: false, t: '05:00'},
오: {on: false, t: '12:30'},
야: {on: false, t: '20:30'}
};

// 밀어낸 날은 휴무, 그 뒤 근무는 하루씩 뒤로
auto = function (k) {
if (S.push.includes(k)) return '휴';
let i = dayNo(k) - dayNo(S.base) + S.pos;
if (k >= S.base) i -= S.push.filter(p => p >= S.base && p < k).length;
else i += S.push.filter(p => p > k && p < S.base).length;
const n = S.pattern.length;
return S.pattern[(i % n + n) % n];
};

const two = n => String(n).padStart(2, '0');
const clock = d => two(d.getHours()) + ':' + two(d.getMinutes());

function alarms() {
const list = [], now = new Date();
for (let i = 0; i <= 8; i++) {
const d = toDate(key(now));
d.setDate(d.getDate() + i);
const s = get(key(d)), a = S.alarm[s];
if (!a || !a.on) continue;
const [h, m] = a.t.split(':').map(Number);
d.setHours(h, m, 0, 0);
// 출근 시각보다 늦은 알람은 전날 알람으로 처리
if (a.t > S.times[s][0]) d.setDate(d.getDate() - 1);
if (d > now) list.push({at: d, s});
}
return list.sort((x, y) => x.at - y.at);
}

const pushBtn = el('button', 'w');
pushBtn.onclick = () => {
if (S.push.includes(sel)) S.push = S.push.filter(p => p !== sel);
else { S.push.push(sel); delete S.changes[sel]; }
save(); draw();
};
$('edit').after(pushBtn);
$('sum').style.marginTop = '12px';

const nextText = el('div', 'sub');
$('tNext').after(nextText);

const box = el('details');
box.append(el('summary', '', '근무별 알람'));
const rows = {};
for (const s of '주오야') {
const row = el('div', 'row'), on = el('input'), t = el('input');
on.type = 'checkbox';
on.checked = S.alarm[s].on;
on.setAttribute('aria-label', NAME[s] + ' 알람 켜기');
on.onchange = () => { S.alarm[s].on = on.checked; save(); draw(); };
t.type = 'time';
t.value = S.alarm[s].t;
t.style.flex = 3;
t.setAttribute('aria-label', NAME[s] + ' 알람 시각');
t.onchange = () => {
if (!t.value) { t.value = S.alarm[s].t; return; }
S.alarm[s].t = t.value;
save(); draw();
};
row.append(el('span', '', NAME[s]), t, on);
box.append(row);
rows[s] = row;
}
const copyBtn = el('button', 'w', '다가오는 알람 복사');
copyBtn.onclick = async () => {
const list = alarms();
if (!list.length) { alert('켜진 알람이 없어요. 알람을 먼저 켜 주세요.'); return; }
const text = '근무 알람을 맞춰줘. 24시간 안의 알람은 시계 앱에, 나머지는 캘린더 알림으로 넣어줘.\n' +
list.map(a => key(a.at) + ' ' + clock(a.at) + ' ' + NAME[a.s] + ' 근무 알람').join('\n');
try { await navigator.clipboard.writeText(text); alert('복사했어요. Claude 대화에 붙여넣어 주세요.'); }
catch (e) { prompt('아래 내용을 복사해 주세요.', text); }
};
box.append(copyBtn);
$('set').before(box);

const baseDraw = draw;
draw = function () {
// 근무 패턴이 바뀌면 이전 밀어내기는 초기화
if (S.pushFor !== S.pattern) {
if (S.pushFor) S.push = [];
S.pushFor = S.pattern;
}
baseDraw();
$('cal').querySelectorAll('.day').forEach((b, i) => {
const k = key(new Date(view.getFullYear(), view.getMonth(), i + 1));
if (S.push.includes(k)) b.firstChild.textContent += '→';
});
pushBtn.textContent = S.push.includes(sel)
? '밀어내기 취소'
: '이날 쉬고 근무 하루씩 밀기';
for (const s of '주오야') rows[s].style.display = S.pattern.includes(s) ? '' : 'none';
const a = alarms()[0];
nextText.textContent = a
? '다음 알람 예정: ' + label(key(a.at)) + ' ' + clock(a.at)
: '예정된 알람 없음';
};
draw();
}
</script>
