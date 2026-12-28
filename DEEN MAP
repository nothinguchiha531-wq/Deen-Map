from pathlib import Path

html = r'''<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#073b32">
<title>DeenMap — Pray • Learn • Grow</title>
<style>
:root{--green:#073b32;--green2:#0d5547;--gold:#d9b76b;--cream:#f7f4eb;--ink:#17352e;--muted:#66766f;--card:#fffdf8}
*{box-sizing:border-box}body{margin:0;background:var(--cream);color:var(--ink);font-family:system-ui,-apple-system,Segoe UI,sans-serif}
header{background:linear-gradient(135deg,#052d27,#0d5547);color:white;padding:25px 18px 22px;border-bottom:4px solid var(--gold)}
.wrap{max-width:980px;margin:auto}header .brand{display:flex;align-items:center;gap:12px}.logo{width:52px;height:52px;border:2px solid var(--gold);border-radius:17px;display:grid;place-items:center;font-size:29px;color:var(--gold)}
h1{font-size:26px;margin:0;letter-spacing:1px}header p{margin:5px 0 0;color:#e7e0cc}.tag{font-size:12px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);font-weight:700}
nav{display:flex;gap:8px;overflow:auto;padding:12px 14px;background:#fff;position:sticky;top:0;z-index:5;border-bottom:1px solid #e8e2d5}
nav button{border:0;border-radius:999px;padding:10px 14px;background:#edf1ec;color:var(--green);font-weight:650;white-space:nowrap;cursor:pointer}nav button.active{background:var(--green);color:white}
main{max-width:980px;margin:20px auto;padding:0 14px 45px}.page{display:none}.page.active{display:block}
.hero{background:linear-gradient(135deg,#0a493d,#0c6653);color:white;border-radius:22px;padding:24px;margin-bottom:16px;position:relative;overflow:hidden}.hero:after{content:"☾";position:absolute;right:22px;top:-24px;font-size:120px;color:#ffffff16}
.hero h2{margin:6px 0;font-size:25px}.hero p{color:#e6eee9;max-width:600px}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:13px}.card{background:var(--card);border:1px solid #e8e2d5;border-radius:17px;padding:17px;box-shadow:0 3px 12px #17352e08}.card h3{margin:0 0 8px;color:var(--green)}.muted{color:var(--muted);font-size:14px}.big{font-size:34px;font-weight:750;color:var(--green)}button,.btn{cursor:pointer}.primary{background:var(--green);color:white;border:0;border-radius:12px;padding:11px 15px;font-weight:700}.secondary{background:#e8eee9;color:var(--green);border:0;border-radius:12px;padding:10px 13px;font-weight:650}
input,select{font:inherit;padding:11px;border:1px solid #cbd6cd;border-radius:10px;background:white;max-width:100%}.row{display:flex;gap:9px;align-items:center;flex-wrap:wrap;margin:9px 0}.row input{flex:1;min-width:130px}.counter{text-align:center;padding:22px}.counter .big{font-size:58px}.prayer{display:flex;justify-content:space-between;padding:11px 0;border-bottom:1px solid #eee8dc}.prayer:last-child{border:0}.dua-ar{font-size:24px;line-height:1.9;text-align:right;color:var(--green)}.listitem{padding:12px 0;border-bottom:1px solid #eee8dc}.listitem:last-child{border:0}.checkrow{display:flex;gap:10px;align-items:center;padding:9px 0}.checkrow input{width:19px;height:19px}.notice{background:#fff5d9;border:1px solid #ecd89d;padding:12px;border-radius:12px;color:#614b16;font-size:13px;margin:12px 0}.small{font-size:12px;color:var(--muted)}footer{text-align:center;color:var(--muted);font-size:12px;padding:20px}
</style>
</head>
<body>
<header><div class="wrap"><div class="brand"><div class="logo" aria-hidden="true">☾</div><div><div class="tag">Pray • Learn • Grow</div><h1>DEENMAP</h1><p>Your daily companion on the path of Islam.</p></div></div></div></header>
<nav aria-label="Main navigation">
<button class="active" data-page="home">Home</button><button data-page="tasbeeh">Tasbeeh</button><button data-page="prayer">Prayer times</button><button data-page="quran">Quran</button><button data-page="duas">Duas</button><button data-page="tools">More</button>
</nav>
<main>
<section id="home" class="page active">
<div class="hero"><div class="tag">Assalamu alaikum</div><h2>Welcome to DeenMap 🌙</h2><p>A calm place for your daily prayers, remembrance, Quran reading and Islamic learning.</p></div>
<div class="grid">
<div class="card"><h3>📿 Tasbeeh</h3><p class="muted">Keep count of your dhikr.</p><button class="primary" onclick="showPage('tasbeeh')">Open Tasbeeh</button></div>
<div class="card"><h3>🕌 Prayer times</h3><p class="muted">Look up a local prayer timetable.</p><button class="primary" onclick="showPage('prayer')">View prayer times</button></div>
<div class="card"><h3>📖 Quran</h3><p class="muted">Find a trusted Quran reading website.</p><button class="primary" onclick="showPage('quran')">Open Quran</button></div>
<div class="card"><h3>🤲 Duas</h3><p class="muted">A few everyday supplications.</p><button class="primary" onclick="showPage('duas')">Explore duas</button></div>
</div>
<div class="notice">DeenMap is an independent learning tool. For religious rulings or questions, ask a trusted, qualified scholar. Please check prayer calculation settings with your local mosque.</div>
</section>
<section id="tasbeeh" class="page">
<div class="card counter"><div class="tag">Digital Tasbeeh</div><h2 id="dhikrLabel">SubhanAllah</h2><div class="big" id="count">0</div><p class="muted">Your count is saved on this device.</p><button class="primary" style="font-size:18px;padding:16px 30px" id="countBtn">＋ Count</button><div class="row" style="justify-content:center"><button class="secondary" id="resetBtn">Reset</button><select id="dhikrSelect" aria-label="Choose dhikr"><option>SubhanAllah</option><option>Alhamdulillah</option><option>Allahu Akbar</option><option>Astaghfirullah</option><option>La ilaha illallah</option></select></div></div>
</section>
<section id="prayer" class="page">
<div class="card"><h2>🕌 Prayer times</h2><p class="muted">Enter a town or city to look up today's timetable.</p><div class="row"><input id="city" placeholder="Example: Romford" aria-label="Town or city"><button class="primary" id="getPrayer">Find times</button></div><label class="small">Calculation method </label><select id="method"><option value="3">Muslim World League</option><option value="2">Islamic Society of North America</option><option value="4">Umm Al-Qura, Makkah</option><option value="1">University of Islamic Sciences, Karachi</option><option value="5">Egyptian General Authority</option></select><div id="prayerResult" class="muted" style="margin-top:14px">Your prayer times will appear here.</div><div class="notice">Prayer times are provided by an external service and can differ by calculation method and local mosque. Please verify them locally. Your town is sent to the timetable service when you press Find times.</div></div>
</section>
<section id="quran" class="page">
<div class="card"><h2>📖 Quran reading</h2><p>For the complete Arabic Quran, translations and recitations, use a trusted Quran resource:</p><p><a href="https://quran.com/" target="_blank" rel="noopener">Open Quran.com ↗</a></p><p class="muted">This first version links to the full Quran rather than storing incomplete or unverified Quran text. You can bookmark your reading on the Quran website.</p></div>
</section>
<section id="duas" class="page">
<div class="card"><h2>🤲 Everyday duas</h2>
<div class="listitem"><h3>Before eating</h3><div class="dua-ar" lang="ar" dir="rtl">بِسْمِ اللَّهِ</div><p><b>Transliteration:</b> Bismillah.</p><p class="muted">Meaning: In the name of Allah.</p></div>
<div class="listitem"><h3>After eating</h3><div class="dua-ar" lang="ar" dir="rtl">الْحَمْدُ لِلَّهِ</div><p><b>Transliteration:</b> Alhamdulillah.</p><p class="muted">Meaning: All praise is for Allah.</p></div>
<div class="listitem"><h3>Before sleeping</h3><div class="dua-ar" lang="ar" dir="rtl">بِاسْمِكَ اللَّهُمَّ أَمُوتُ وَأَحْيَا</div><p><b>Transliteration:</b> Bismika Allahumma amutu wa ahya.</p><p class="muted">Meaning: In Your name, O Allah, I die and I live.</p><p class="small">Reference: Sahih al-Bukhari 6324.</p></div>
</div></section>
<section id="tools" class="page">
<div class="grid">
<div class="card"><h3>🧭 Qibla Finder</h3><p class="muted">Use a trusted compass app or local mosque guidance to find the Qibla. A reliable compass needs device sensors and location permissions, which are not included in this first version.</p></div>
<div class="card"><h3>🌙 Islamic calendar</h3><p class="muted">Hijri dates can vary with local moon-sighting decisions. Check your local mosque or a trusted Islamic calendar for confirmed dates.</p><a href="https://www.islamicfinder.org/islamic-calendar/" target="_blank" rel="noopener">View Islamic calendar ↗</a></div>
<div class="card"><h3>✨ 99 Names of Allah</h3><p class="muted">Explore a trusted reference for the names and their meanings.</p><a href="https://quran.com/" target="_blank" rel="noopener">Explore Quran.com ↗</a></div>
<div class="card"><h3>✅ Prayer checklist</h3><p class="muted">Tick off your prayers for today. This stays on this device.</p><div id="checklist"></div><button class="secondary" id="clearChecks">Clear today's ticks</button></div>
<div class="card"><h3>🧠 Islamic quiz</h3><p id="quizQuestion">Which month do Muslims fast in?</p><div id="quizOptions"></div><p id="quizFeedback" class="muted" aria-live="polite"></p><button class="secondary" id="nextQuiz">Next question</button></div>
<div class="card"><h3>🌅 Daily reminder</h3><p id="dailyReminder">Make time for remembrance of Allah today.</p><button class="secondary" id="newReminder">Another reminder</button></div>
</div>
<div class="notice">Offline note: the Tasbeeh and prayer checklist work without internet after this page has loaded. Other online resources and prayer-time lookups need internet. Full offline website installation can be added in a later version.</div>
</section>
</main>
<footer>DeenMap • Pray • Learn • Grow<br>Built as a free, simple first version.</footer>
<script>
const pages=[...document.querySelectorAll('.page')];
function showPage(id){pages.forEach(p=>p.classList.toggle('active',p.id===id));document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===id));window.scrollTo(0,0)}
document.querySelectorAll('nav button').forEach(b=>b.addEventListener('click',()=>showPage(b.dataset.page)));
let count=Number(localStorage.getItem('deenmap-count')||0);
const countEl=document.getElementById('count');function renderCount(){countEl.textContent=count}
document.getElementById('countBtn').onclick=()=>{count++;localStorage.setItem('deenmap-count',count);renderCount()};
document.getElementById('resetBtn').onclick=()=>{if(confirm('Reset your Tasbeeh count?')){count=0;localStorage.setItem('deenmap-count',0);renderCount()}};
document.getElementById('dhikrSelect').onchange=e=>document.getElementById('dhikrLabel').textContent=e.target.value;renderCount();
document.getElementById('getPrayer').onclick=async()=>{
 const city=document.getElementById('city').value.trim(),out=document.getElementById('prayerResult');
 if(!city){out.textContent='Please enter a town or city first.';return}
 out.textContent='Looking up prayer times…';
 try{
  const geo=await fetch('https://api.aladhan.com/v1/timingsByCity?city='+encodeURIComponent(city)+'&country=&method='+document.getElementById('method').value);
  const data=await geo.json();if(data.code!==200)throw new Error('No timetable found');
  const t=data.data.timings;const names=['Fajr','Sunrise','Dhuhr','Asr','Maghrib','Isha'];
  out.innerHTML='<p><b>'+data.data.date.readable+'</b> · '+data.data.meta.timezone+'</p>'+names.map(n=>'<div class="prayer"><span>'+n+'</span><b>'+t[n]+'</b></div>').join('');
 }catch(e){out.textContent='Sorry, we could not load the timetable. Check the town name and internet connection, or ask your local mosque for times.'}
};
const prayers=['Fajr','Dhuhr','Asr','Maghrib','Isha'];
const dayKey='deenmap-checks-'+new Date().toISOString().slice(0,10);
let checks=JSON.parse(localStorage.getItem(dayKey)||'{}');
function drawChecks(){document.getElementById('checklist').innerHTML=prayers.map(p=>'<label class="checkrow"><input type="checkbox" data-prayer="'+p+'" '+(checks[p]?'checked':'')+'> '+p+'</label>').join('');document.querySelectorAll('[data-prayer]').forEach(c=>c.onchange=()=>{checks[c.dataset.prayer]=c.checked;localStorage.setItem(dayKey,JSON.stringify(checks))})}
drawChecks();document.getElementById('clearChecks').onclick=()=>{checks={};localStorage.removeItem(dayKey);drawChecks()};
const questions=[['Which month do Muslims fast in?',['Ramadan','Shawwal','Muharram'],0],['How many daily obligatory prayers are there?',['Three','Five','Seven'],1],['What is the direction Muslims face in prayer called?',['East','Qibla','Mihrab'],1],['What is the Muslim holy book?',['The Quran','The Torah','The Psalms'],0]];
let qi=0;function drawQuiz(){let q=questions[qi];document.getElementById('quizQuestion').textContent=q[0];document.getElementById('quizFeedback').textContent='';document.getElementById('quizOptions').innerHTML=q[1].map((o,i)=>'<button class="secondary" style="margin:4px" data-answer="'+i+'">'+o+'</button>').join('');document.querySelectorAll('[data-answer]').forEach(b=>b.onclick=()=>document.getElementById('quizFeedback').textContent=Number(b.dataset.answer)===q[2]?'Correct! Well done.':'Not quite. Have another try!')};drawQuiz();document.getElementById('nextQuiz').onclick=()=>{qi=(qi+1)%questions.length;drawQuiz()};
const reminders=['Make time for remembrance of Allah today.','Be kind and patient with the people around you.','Take a moment to reflect and be thankful.','Try to do one small good deed today.'];document.getElementById('newReminder').onclick=()=>document.getElementById('dailyReminder').textContent=reminders[Math.floor(Math.random()*reminders.length)];
</script>
</body>
</html>'''
path = Path("/mnt/data/deenmap.html")
path.write_text(html, encoding="utf-8")
print(f"Created {path} ({len(html):,} characters)")
