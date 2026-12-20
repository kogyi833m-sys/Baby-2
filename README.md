<!doctype html>
<html lang="my">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#100d25">
<title>ကိုကို × ခလေး | Our Little Surprise</title>
<style>
:root{--bg:#100d25;--panel:#1b1638;--line:#42345f;--pink:#ff75b7;--violet:#a88bff;--gold:#ffd98a;--text:#fff7ff;--muted:#c4b9d8}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% -10%,#45306b 0%,#21183f 32%,#100d25 72%);font-family:system-ui,-apple-system,"Noto Sans Myanmar",sans-serif;color:var(--text);overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.35;background-image:radial-gradient(#fff 1px,transparent 1.5px),radial-gradient(#d9baff 1px,transparent 1.5px);background-size:73px 73px,113px 113px;background-position:0 0,28px 41px;animation:twinkle 5s ease-in-out infinite alternate}
@keyframes twinkle{to{opacity:.12}}@keyframes float{0%,100%{transform:translateY(0) rotate(-8deg)}50%{transform:translateY(-13px) rotate(8deg)}}@keyframes rise{from{opacity:0;transform:translateY(20px) scale(.96)}to{opacity:1;transform:none}}@keyframes glow{0%,100%{box-shadow:0 0 18px #ff75b744}50%{box-shadow:0 0 34px #a88bff88}}@keyframes pop{0%{transform:scale(.6);opacity:0}70%{transform:scale(1.08)}100%{transform:scale(1);opacity:1}}
.wrap{width:min(100%,560px);margin:auto;padding:20px 16px 42px;position:relative;z-index:1}.top{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:12px;letter-spacing:.5px}.brand{border:1px solid #594878;background:#211a40aa;padding:7px 12px;border-radius:99px}.hero{text-align:center;padding:32px 8px 22px}.orb{width:108px;height:108px;margin:0 auto 18px;border-radius:50%;display:grid;place-items:center;font-size:48px;background:radial-gradient(circle at 35% 25%,#fff4d7,#ff8fc6 35%,#8e6be9 78%);box-shadow:0 0 55px #d58bff77;animation:float 4s ease-in-out infinite}.eyebrow{font-size:12px;color:var(--gold);letter-spacing:2px}.hero h1{font-size:clamp(27px,7vw,39px);line-height:1.35;margin:9px 0;background:linear-gradient(90deg,#ff9acb,#e6c4ff,#ffe5a5);-webkit-background-clip:text;background-clip:text;color:transparent}.hero p{color:var(--muted);line-height:1.9;font-size:14px;margin:8px auto;max-width:390px}
.card{border:1px solid #4c3b69;background:linear-gradient(145deg,#251d49ed,#17132feF);border-radius:25px;padding:22px;box-shadow:0 20px 70px #05030f66;animation:glow 5s infinite}
.progressrow{display:flex;justify-content:space-between;color:var(--muted);font-size:12px;margin-bottom:10px}.track{height:6px;background:#393052;border-radius:99px;overflow:hidden;margin-bottom:24px}.bar{height:100%;width:20%;background:linear-gradient(90deg,var(--pink),var(--violet),var(--gold));border-radius:99px;transition:width .35s}
.step{display:none;animation:rise .35s ease}.step.active{display:block}.step h2{font-size:20px;line-height:1.55;margin:0 0 8px}.sub{color:var(--muted);font-size:13px;line-height:1.7;margin:0 0 18px}.choices{display:grid;gap:10px}.choice{display:block;width:100%;text-align:left;padding:14px 15px;border:1px solid #51416d;border-radius:15px;background:#211a3e;color:var(--text);font:inherit;font-size:14px;cursor:pointer;transition:.2s}.choice:focus,.choice:hover{border-color:var(--pink);background:#30204b;transform:translateY(-1px)}.choice.selected{border-color:var(--gold);background:#45304e;box-shadow:inset 0 0 0 1px #ffd98a55}
input,textarea{width:100%;background:#120f29;border:1px solid #51416d;border-radius:14px;padding:14px;color:white;font:inherit;font-size:15px;outline:none}input:focus,textarea:focus{border-color:var(--pink)}textarea{min-height:94px;resize:vertical}.nav{display:flex;gap:10px;margin-top:22px}.btn{border:0;border-radius:14px;padding:14px 17px;font:inherit;font-weight:750;cursor:pointer;flex:1;color:#21142c;background:linear-gradient(110deg,#ff9acb,#d2aaff,#ffe0a0);box-shadow:0 8px 24px #d78bff33}.btn.alt{background:#302849;color:#e8dcff;border:1px solid #594878;flex:0 0 34%}.btn:disabled{opacity:.45;cursor:not-allowed}
.hidden{display:none!important}.result{text-align:center}.result .seal{font-size:62px;animation:pop .6s ease}.result h2{font-size:27px;line-height:1.4;background:linear-gradient(90deg,#ff9acb,#e8c5ff,#ffe0a0);-webkit-background-clip:text;color:transparent}.letter{white-space:pre-wrap;text-align:left;line-height:2;color:#f5eafa;background:#211a3e;border:1px solid #51416d;border-radius:18px;padding:17px;margin:17px 0;font-size:14px}.result small{color:var(--muted);line-height:1.8}
.actions{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:16px}.action{padding:12px 10px;border:1px solid #5b4978;border-radius:13px;background:#292143;color:#fff;font:inherit;font-size:13px;font-weight:650;cursor:pointer}.action.primary{background:linear-gradient(110deg,#ff91c3,#b795ff);color:#241333;border:0}.qrbox{margin-top:14px;padding:14px;border-radius:17px;background:#fff;color:#20142e;display:none}.qrbox img{width:190px;height:190px;display:block;margin:8px auto}.qrbox p{font-size:12px;overflow-wrap:anywhere}.foot{text-align:center;color:#9286aa;font-size:11px;line-height:1.8;margin-top:22px}
.toast{position:fixed;left:50%;bottom:22px;transform:translateX(-50%);background:#fff;color:#21142c;padding:10px 16px;border-radius:99px;font-size:13px;font-weight:700;opacity:0;pointer-events:none;transition:.25s;z-index:5}.toast.show{opacity:1}
.confetti{position:fixed;top:-20px;z-index:4;pointer-events:none;animation:fall linear forwards;font-size:20px}@keyframes fall{to{transform:translateY(110vh) rotate(540deg);opacity:0}}
@media(min-width:560px){.wrap{padding-top:28px}.card{padding:27px}}
</style>
</head>
<body>
<main class="wrap">
 <div class="top"><span class="brand">✦ OUR LITTLE UNIVERSE</span><span>FOR TWO ♡</span></div>
 <header class="hero">
  <div class="orb">🎁</div>
  <div class="eyebrow">A TINY SURPRISE, A BIG FEELING</div>
  <h1>ကိုကို × ခလေး</h1>
  <p>မေးခွန်းလေးတွေ ဖြေပြီးသွားရင်<br>နှစ်ယောက်အတွက် အံ့ဩစရာလက်ဆောင်လေး ပွင့်လာမယ်။</p>
 </header>
 <section class="card" id="quiz">
  <div class="progressrow"><span id="stepLabel">အဆင့် ၁ / ၅</span><span id="percent">၂၀%</span></div>
  <div class="track"><div class="bar" id="bar"></div></div>
  <div class="step active" data-step="0">
   <h2>ခလေးကို ကိုကိုက ဘယ်လိုခေါ်ရတာ အကြိုက်ဆုံးလဲ။ 💗</h2><p class="sub">နှလုံးသားထဲက အဖြေတစ်ခု ရွေးပေးနော်။</p>
   <div class="choices"><button class="choice">ခလေးလေး 🧸</button><button class="choice">အသည်းလေး 💞</button><button class="choice">ကိုကို့ရဲ့ ကမ္ဘာလေး 🌎</button><button class="choice">ကိုယ်ပိုင်အမည်ပြောင်လေး ✨</button></div>
  </div>
  <div class="step" data-step="1">
   <h2>နှစ်ယောက်အတူရှိတဲ့အခါ ဘယ်အချိန်လေးကို အမှတ်တရအဖြစ် သိမ်းထားချင်လဲ။ 🌙</h2><p class="sub">အချိန်တိုင်းမှာ အမှတ်တရလေးတွေ ရှိတယ်နော်။</p>
   <div class="choices"><button class="choice">အတူရယ်မောနေတဲ့အချိန် 😆</button><button class="choice">တိတ်တိတ်လေး စကားပြောတဲ့ည 🌌</button><button class="choice">အတူလမ်းလျှောက်တဲ့အချိန် 🚶</button><button class="choice">ဘယ်အချိန်မဆို အတူရှိနေရင်ရပြီ 🫶</button></div>
  </div>
  <div class="step" data-step="2">
   <h2>ကိုကို့ဆီက ခလေး အလိုချင်ဆုံးအရာက ဘာလဲ။ 🎀</h2><p class="sub">အဖြေမှန်/မှား မရှိဘူး။ ခလေးရဲ့စိတ်ကြိုက်ပဲ။</p>
   <div class="choices"><button class="choice">ဂရုစိုက်ပေးတာနဲ့ နားလည်ပေးတာ 🤍</button><button class="choice">ချစ်စရာစာတိုလေးတွေ 💌</button><button class="choice">အတူတူ အချိန်ပေးတာ ⏳</button><button class="choice">အံ့ဩစရာလက်ဆောင်လေးတွေ 🎁</button></div>
  </div>
  <div class="step" data-step="3">
   <h2>နှစ်ယောက်ရဲ့ အနာဂတ်ကို ဘယ်လိုမြင်ချင်လဲ။ ✨</h2><p class="sub">အိပ်မက်လေးတစ်ခု ရွေးလိုက်ပါ။</p>
   <div class="choices"><button class="choice">အတူတူ ခရီးတွေသွားမယ် 🧳</button><button class="choice">အေးချမ်းတဲ့ အိမ်လေးတစ်လုံး 🏡</button><button class="choice">အိပ်မက်တွေကို အတူအကောင်အထည်ဖော်မယ် 🌠</button><button class="choice">နေ့တိုင်း တစ်ယောက်ကိုတစ်ယောက် ရွေးချယ်မယ် 💍</button></div>
  </div>
  <div class="step" data-step="4">
   <h2>နောက်ဆုံးတစ်ခု… ကိုကို့ကို ပြောချင်တဲ့စကားလေး ရေးခဲ့ပါ။ 💌</h2><p class="sub">ဒီစာလေးကို Surprise ထဲမှာ ထည့်ပေးမယ်။</p>
   <textarea id="note" placeholder="ကိုကိုရေ..."></textarea>
  </div>
  <div class="nav" id="nav"><button class="btn alt" id="back" disabled>နောက်ပြန်</button><button class="btn" id="next">ဆက်သွားမယ် →</button></div>
 </section>
 <section class="card result hidden" id="result">
  <div class="seal">💝</div><div class="eyebrow">SURPRISE UNLOCKED</div>
  <h2 id="resultTitle">မင်းက ကိုကို့ရဲ့ အဖိုးတန်ဆုံးလက်ဆောင်ပါ</h2>
  <p class="sub">ဒီမေးခွန်းလေးတွေက အဖြေရှာဖို့မဟုတ်ဘူး။<br>နှစ်ယောက်ရဲ့ ချစ်ခြင်းကို ပြန်သတိရဖို့ပါ။</p>
  <div class="letter" id="letter"></div>
  <small>ဒီနေ့ထက် မနက်ဖြန်မှာ ပိုပြီး နားလည်ပေးနိုင်ကြပါစေ။<br>ကိုကို ♡ ခလေး — အတူတူရေးမယ့် ဇာတ်လမ်းလေး</small>
  <div class="actions">
   <button class="action primary" id="download">💾 Get HTML</button>
   <button class="action" id="share">🔗 Copy URL</button>
   <button class="action" id="makeQR">▦ Generate QR</button>
   <button class="action" id="restart">↻ ပြန်စမယ်</button>
  </div>
  <div class="qrbox" id="qrbox"><b>ဒီ Website ကို QR နဲ့ ဖွင့်ပါ</b><img id="qrimg" alt="Website QR code"><p id="qrurl"></p></div>
  <p class="foot">URL / QR ကို အခြားသူနဲ့မျှဝေဖို့ ဒီ HTML ကို Netlify လို Hosting မှာ အရင်တင်ပါ။</p>
 </section>
 <div class="foot">Made with a little love, just for ကိုကို & ခလေး ♡</div>
</main>
<div class="toast" id="toast"></div>
<script>
const steps=[...document.querySelectorAll('.step')],bar=document.getElementById('bar'),label=document.getElementById('stepLabel'),percent=document.getElementById('percent');
let current=0,answers=[];
function toast(t){const el=document.getElementById('toast');el.textContent=t;el.classList.add('show');setTimeout(()=>el.classList.remove('show'),2200)}
function paint(){steps.forEach((s,i)=>s.classList.toggle('active',i===current));let n=(current+1)*20;bar.style.width=n+'%';label.textContent=`အဆင့် ${current+1} / ၅`;percent.textContent=n+'%';document.getElementById('back').disabled=current===0;document.getElementById('next').textContent=current===4?'လက်ဆောင်ဖွင့်မယ် 🎁':'ဆက်သွားမယ် →'}
steps.forEach((s,i)=>s.querySelectorAll('.choice').forEach(btn=>btn.addEventListener('click',()=>{s.querySelectorAll('.choice').forEach(b=>b.classList.remove('selected'));btn.classList.add('selected');answers[i]=btn.textContent})));
document.getElementById('back').onclick=()=>{if(current>0){current--;paint()}};
document.getElementById('next').onclick=()=>{if(current<4){if(current<4&&!answers[current]){toast('အဖြေလေးတစ်ခု ရွေးပေးပါနော် 💗');return}current++;paint()}else{const note=document.getElementById('note').value.trim()||'စကားလုံးတွေအများကြီး မလိုပါဘူး။ ကိုကိုနဲ့အတူရှိနေရတာကိုပဲ တန်ဖိုးထားတယ်။';showResult(note)}};
function showResult(note){document.getElementById('quiz').classList.add('hidden');document.getElementById('result').classList.remove('hidden');document.getElementById('letter').textContent=`ကိုကိုရေ…\n\nခလေးရဲ့ အဖြေလေးတွေကို ကြည့်လိုက်တော့ နှစ်ယောက်အတွက် အရေးကြီးဆုံးက အတူရှိနေခြင်း၊ နားလည်ပေးခြင်းနဲ့ အမှတ်တရလေးတွေ ဖန်တီးခြင်းပဲနော်။\n\nခလေးပြောချင်တဲ့စကားလေး —\n“${note}”\n\nကိုကိုနဲ့ ခလေးရဲ့ ဇာတ်လမ်းလေးက ဒီနေ့ကစပြီး ပိုလှလာပါစေ။ အမြဲတမ်း တစ်ယောက်ကိုတစ်ယောက် ရွေးချယ်ကြမယ်နော်။ ❤️`;confetti();window.scrollTo({top:0,behavior:'smooth'})}
function confetti(){const icons=['💗','✨','🌸','💜','⭐','💫'];for(let i=0;i<28;i++){const e=document.createElement('span');e.className='confetti';e.textContent=icons[Math.floor(Math.random()*icons.length)];e.style.left=Math.random()*100+'vw';e.style.animationDuration=(3+Math.random()*3)+'s';e.style.animationDelay=(Math.random()*.8)+'s';document.body.appendChild(e);setTimeout(()=>e.remove(),7000)}}
document.getElementById('restart').onclick=()=>{current=0;answers=[];steps.forEach(s=>s.querySelectorAll('.choice').forEach(b=>b.classList.remove('selected')));document.getElementById('note').value='';document.getElementById('result').classList.add('hidden');document.getElementById('quiz').classList.remove('hidden');document.getElementById('qrbox').style.display='none';paint();window.scrollTo({top:0,behavior:'smooth'})};
document.getElementById('download').onclick=()=>{const blob=new Blob(['<!doctype html>\n'+document.documentElement.outerHTML],{type:'text/html;charset=utf-8'});const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='ko-ko-khale-surprise.html';a.click();URL.revokeObjectURL(a.href);toast('HTML ဖိုင် သိမ်းပြီးပါပြီ 💾')};
document.getElementById('share').onclick=async()=>{if(location.protocol==='file:'){toast('အရင် Netlify မှာ Website တင်ပေးပါနော်');return}try{await navigator.clipboard.writeText(location.href);toast('Website URL ကူးပြီးပါပြီ 🔗')}catch(e){prompt('ဒီ URL ကို ကူးပါ',location.href)}};
document.getElementById('makeQR').onclick=()=>{if(location.protocol==='file:'){toast('QR ထုတ်ဖို့ အရင် Website ကို Hosting တင်ပါ');return}const url=location.href;document.getElementById('qrimg').src='https://api.qrserver.com/v1/create-qr-code/?size=240x240&data='+encodeURIComponent(url);document.getElementById('qrurl').textContent=url;document.getElementById('qrbox').style.display='block'};
paint();
</script>
</body></html>
