# just basic to do list for myself 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="referrer" content="no-referrer">
<title>My Bright To-Do</title>
<style>
:root{--bg:#fff7ee;--card:#ffffff;--text:#2b2140;--muted:#7a6f8f;--line:#f0e6f6;--a1:#ff6b6b;--a2:#ffb347;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1b1530;--card:#2a2145;--text:#f6f1ff;--muted:#b3a8cc;--line:#3a3058}}
:root[data-theme="dark"]{--bg:#1b1530;--card:#2a2145;--text:#f6f1ff;--muted:#b3a8cc;--line:#3a3058}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:"Trebuchet MS","Segoe UI",system-ui,sans-serif;min-height:100vh}
.wrap{max-width:520px;margin:0 auto;padding:14px}
.g{background:linear-gradient(135deg,var(--a1),var(--a2));color:#fff}
.ph{position:relative;height:270px;border-radius:26px;overflow:hidden;box-shadow:0 10px 24px rgba(0,0,0,.2)}
.ph .sl{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;opacity:0;transition:opacity 1s}
.ph .sl.on{opacity:1}
.ph .ov{position:absolute;left:0;right:0;bottom:0;padding:60px 16px 14px;background:linear-gradient(transparent,rgba(0,0,0,.72));color:#fff}
.ph .lab{font-size:12px;letter-spacing:1px;text-transform:uppercase;opacity:.85}
.ph .q{font-size:19px;font-weight:700;line-height:1.35;margin-top:4px}
.ph .tools{position:absolute;top:10px;right:10px;display:flex;gap:6px}
.ph .tools button,.ph .tools label{background:rgba(255,255,255,.9);color:#333;border:0;border-radius:18px;padding:7px 12px;font-size:13px;font-weight:700}
.ph .none{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;text-align:center;padding:20px;font-size:16px;font-weight:600}
.card{background:var(--card);border-radius:22px;padding:16px;margin-top:14px;box-shadow:0 4px 14px rgba(0,0,0,.08)}
.card h2{margin:0 0 8px;font-size:18px}
.score{display:flex;align-items:center;gap:16px}
.ring{width:96px;height:96px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:26px;font-weight:800;color:var(--text);flex:none}
.ring i{width:74px;height:74px;border-radius:50%;background:var(--card);display:flex;align-items:center;justify-content:center;font-style:normal}
.score p{margin:0;font-size:15px;line-height:1.4}
.week{display:flex;gap:6px;align-items:flex-end;height:70px;margin-top:12px}
.week div{flex:1;text-align:center;font-size:11px;color:var(--muted)}
.week b{display:block;border-radius:6px 6px 0 0;background:linear-gradient(var(--a1),var(--a2));min-height:4px;margin-bottom:3px}
.add{display:flex;gap:8px;margin-top:10px;flex-wrap:wrap}
.add input{flex:1 1 100%;font-size:16px;padding:14px;border-radius:16px;border:2px solid var(--line);background:var(--card);color:var(--text)}
.add select{flex:1;font-size:15px;padding:12px;border-radius:14px;border:2px solid var(--line);background:var(--card);color:var(--text)}
.add button{border:0;border-radius:14px;padding:12px 22px;font-size:16px;font-weight:700;color:#fff;background:linear-gradient(135deg,var(--a1),var(--a2))}
.tabs{display:flex;gap:8px;margin:14px 0 10px}
.tabs button{flex:1;border:0;border-radius:14px;padding:10px;background:var(--card);color:var(--muted);font-weight:700;font-size:14px}
.tabs button.on{background:var(--a1);color:#fff}
ul{list-style:none;margin:0;padding:0}
li{display:flex;align-items:center;gap:12px;background:var(--card);border-radius:18px;padding:12px 14px;margin-bottom:10px;box-shadow:0 3px 10px rgba(0,0,0,.07);border-left:7px solid var(--a2)}
li .c{width:30px;height:30px;border-radius:50%;border:3px solid var(--a1);background:transparent;flex:none;color:#fff;font-size:16px;line-height:1}
li.done .c{background:var(--a1)}
li div{flex:1;min-width:0}
li span{font-size:17px;word-break:break-word}
li small{display:block;color:var(--muted);font-size:12px;margin-top:2px}
li.done span{text-decoration:line-through;color:var(--muted)}
li .x{background:none;border:0;font-size:20px;color:var(--muted);padding:6px}
.empty{text-align:center;color:var(--muted);padding:22px 10px}
.weak{border-left:7px solid var(--a1)}
.weak ul li{box-shadow:none;border:0;background:var(--bg);padding:10px 12px;margin-bottom:6px;font-size:15px;display:block;border-radius:12px}
.themes{display:flex;gap:10px;justify-content:center;align-items:center;margin:20px 0 6px;flex-wrap:wrap}
.themes b{width:34px;height:34px;border-radius:50%;border:3px solid var(--card);box-shadow:0 2px 6px rgba(0,0,0,.25);cursor:pointer}
.themes .m{font-size:22px;background:none;border:0}
.foot{text-align:center;color:var(--muted);font-size:13px;margin:6px 0 20px}
.lk{position:fixed;inset:0;z-index:99;display:none;align-items:center;justify-content:center;padding:calc(20px + env(safe-area-inset-top,0px)) 20px calc(20px + env(safe-area-inset-bottom,0px));background:linear-gradient(135deg,var(--a1),var(--a2));color:#fff;text-align:center}
.lkb{width:100%;max-width:340px}
.lkb input{width:100%;font-size:26px;text-align:center;letter-spacing:8px;padding:14px;border-radius:16px;border:0;margin:10px 0;color:#2b2140}
.lkb button{border:0;border-radius:16px;padding:14px;width:100%;font-size:17px;font-weight:700;background:#fff;color:#333;margin-top:4px}
.lkb .sk{background:none;color:#fff;font-size:14px;text-decoration:underline}
#lkerr{min-height:22px;font-weight:700}
.pv{display:flex;gap:8px;justify-content:center;margin-top:10px;flex-wrap:wrap}
.pv button{border:0;border-radius:14px;padding:9px 12px;background:var(--card);color:var(--text);font-size:13px;font-weight:700;box-shadow:0 2px 6px rgba(0,0,0,.12)}
body.locked .wrap{display:none}
</style>
</head>
<body>

<div class="wrap">
  <div class="ph" id="ph">
    <div class="tools"><label>📷 Add photos<input id="file" type="file" accept="image/*" multiple hidden></label><button id="rp">🗑 Remove</button></div>
    <div class="ov"><div class="lab">Thought of the day</div><div class="q" id="q"></div></div>
  </div>

  <div class="card">
    <h2>Today’s score</h2>
    <div class="score"><div class="ring g" id="ring"><i id="pct">0%</i></div><p id="msg"></p></div>
    <div class="week" id="week"></div>
  </div>

  <div class="card">
    <h2>My tasks</h2>
    <div class="add">
      <input id="in" placeholder="What will you do today?" maxlength="120">
      <select id="cat"><option>Study</option><option>Work</option><option>Health</option><option>Home</option><option>Personal</option></select>
      <button id="ad">Add +</button>
    </div>
    <div class="tabs"><button data-f="all" class="on">All</button><button data-f="todo">To do</button><button data-f="done">Done</button></div>
    <ul id="list"></ul>
  </div>

  <div class="card weak">
    <h2>🔍 My weak spot &amp; how to beat it</h2>
    <div id="weak"></div>
  </div>

  <div class="themes" id="th"></div>
  <div class="pv"><button id="er">🧹 Erase data</button></div>
  <div class="foot">Tap a colour to restyle · 🌙 light/dark<br>🔐 Everything stays on this phone. Nothing is sent anywhere.</div>
</div>
<script>
var Q=["Small steps still move you forward.","Start now. Perfect can wait.","You don’t need more time, just a first step.","Do it tired. Do it scared. Just do it.","One finished task beats ten perfect plans.","Future you is cheering for you right now.","Progress, not perfection.","Your only competition is who you were yesterday.","Done is a beautiful word. Go earn it.","Discipline is a gift you give your future self.","Little by little, a little becomes a lot.","Today’s effort is tomorrow’s pride.","Don’t wait to feel ready. Begin, and ready follows.","You’ve survived every hard day so far. Keep going."];
var P=[["#ff6b6b","#ffb347"],["#7c4dff","#ff4dc4"],["#00c2a8","#2d9cff"],["#ff7a18","#ffd200"],["#11998e","#a8e063"],["#f5576c","#4facfe"]];
var TIPS={Study:["Study in 25-minute blocks with a 5-minute break.","Start with the hardest subject while your mind is fresh.","Put your phone in another room while studying."],Work:["Pick your top 3 tasks every morning and finish those first.","Break big tasks into pieces you can do in 20 minutes.","Batch small tasks together into one slot."],Health:["Make it tiny: 10 minutes counts, so just start.","Tie it to a fixed time, like right after waking up.","Lay out clothes or gear the night before."],Home:["Set a 15-minute timer and clean until it rings.","Do one small chore right after a daily habit, like after dinner.","Don’t postpone: if it takes under 2 minutes, do it now."],Personal:["Schedule it like an appointment, with a time.","Tell a friend your goal so someone checks in.","Reward yourself right after finishing."]};
var S={t:[],a:0,m:"",f:"all",ph:[]},cur=0;
function dk(d){d=d||new Date();return d.getFullYear()+"-"+("0"+(d.getMonth()+1)).slice(-2)+"-"+("0"+d.getDate()).slice(-2);}
var TODAY=dk();
try{var s=JSON.parse(localStorage.getItem("todo2")||"null");if(s){S.t=s.t||[];S.a=s.a||0;S.m=s.m||"";}}catch(e){}
try{S.ph=JSON.parse(localStorage.getItem("todo2ph")||"[]")||[];}catch(e){S.ph=[];}
function save(){try{localStorage.setItem("todo2",JSON.stringify({t:S.t,a:S.a,m:S.m}));}catch(e){}}
function savePh(){try{localStorage.setItem("todo2ph",JSON.stringify(S.ph));return true;}catch(e){return false;}}
var $=function(i){return document.getElementById(i)};
function qod(){var n=0,k=TODAY.replace(/-/g,"");for(var i=0;i<k.length;i++)n+=+k[i]*(i+1);return Q[n%Q.length];}
function theme(){var r=document.documentElement;r.style.setProperty("--a1",P[S.a][0]);r.style.setProperty("--a2",P[S.a][1]);
 if(S.m)r.setAttribute("data-theme",S.m);else r.removeAttribute("data-theme");}

/* photos */
function drawPh(){
 var box=$("ph");box.querySelectorAll(".sl,.none").forEach(function(n){n.remove();});
 if(!S.ph.length){var d=document.createElement("div");d.className="none g";d.textContent="📷 Tap “Add photos” to see your own pictures here";box.insertBefore(d,box.firstChild);$("rp").style.display="none";return;}
 $("rp").style.display="";if(cur>=S.ph.length)cur=0;
 S.ph.forEach(function(src,i){var im=document.createElement("img");im.className="sl"+(i===cur?" on":"");im.src=src;im.alt="";box.insertBefore(im,box.firstChild);});
}
setInterval(function(){var l=document.querySelectorAll(".sl");if(l.length<2)return;l[cur]&&l[cur].classList.remove("on");cur=(cur+1)%l.length;l[cur].classList.add("on");},4000);
function shrink(file,cb){var r=new FileReader();r.onload=function(){var im=new Image();im.onload=function(){var m=720,k=Math.min(1,m/Math.max(im.width,im.height)),c=document.createElement("canvas");c.width=im.width*k;c.height=im.height*k;c.getContext("2d").drawImage(im,0,0,c.width,c.height);cb(c.toDataURL("image/jpeg",0.6));};im.src=r.result;};r.readAsDataURL(file);}
$("file").onchange=function(e){var fs=Array.prototype.slice.call(e.target.files).slice(0,10);fs.forEach(function(f){shrink(f,function(d){if(S.ph.length>=12)S.ph.shift();S.ph.push(d);if(!savePh()){S.ph.pop();alert("Phone storage is full. Remove a photo first.");}drawPh();});});e.target.value="";};
$("rp").onclick=function(){if(!S.ph.length)return;S.ph.splice(cur,1);savePh();drawPh();};

/* stats */
function dayStat(k){var a=S.t.filter(function(x){return x.dt===k});var d=a.filter(function(x){return x.d}).length;return{n:a.length,d:d,p:a.length?Math.round(d/a.length*100):null};}
function drawScore(){
 var st=dayStat(TODAY),p=st.p||0;
 $("pct").textContent=(st.p===null?"–":p+"%");
 $("ring").style.background="conic-gradient(var(--a1) "+(p*3.6)+"deg,var(--line) 0)";
 $("ring").className="ring";
 $("msg").textContent=st.n===0?"Add your tasks for today and start scoring.":(p===100?"Perfect day! "+st.d+" of "+st.n+" done 🎉":p>=70?"Great going! "+st.d+" of "+st.n+" done. Almost there.":p>=40?st.d+" of "+st.n+" done. Keep pushing, you can still finish strong.":st.d+" of "+st.n+" done. Start with just one task right now.");
 var w=$("week");w.innerHTML="";
 for(var i=6;i>=0;i--){var d=new Date();d.setDate(d.getDate()-i);var s2=dayStat(dk(d));var c=document.createElement("div");var b=document.createElement("b");b.style.height=(s2.p===null?4:Math.max(4,s2.p*0.5))+"px";if(s2.p===null)b.style.opacity=.3;c.appendChild(b);c.appendChild(document.createTextNode(["S","M","T","W","T","F","S"][d.getDay()]));c.title=s2.p===null?"No tasks":s2.p+"%";w.appendChild(c);}
}
function drawWeak(){
 var cats={},cut=new Date();cut.setDate(cut.getDate()-14);var ck=dk(cut);
 S.t.forEach(function(x){if(x.dt<ck)return;var c=cats[x.c]||(cats[x.c]={n:0,d:0});c.n++;if(x.d)c.d++;});
 var arr=Object.keys(cats).filter(function(k){return cats[k].n>=2}).map(function(k){return{k:k,r:cats[k].d/cats[k].n,n:cats[k].n,d:cats[k].d}}).sort(function(a,b){return a.r-b.r});
 var old=S.t.filter(function(x){return !x.d&&x.dt<TODAY}).length,h="";
 if(!arr.length){h="<p>Add and complete a few tasks over the next days. I’ll then show which area you struggle with and how to fix it.</p>";}
 else{var w=arr[0],b=arr[arr.length-1];
  if(w.r>=0.8){h="<p>🌟 No weak spot right now. Every area is above 80%. Keep the streak alive!</p>";}
  else{h="<p><b>Weak area: "+w.k+"</b> (finished "+w.d+" of "+w.n+" in the last 14 days, "+Math.round(w.r*100)+"%)</p><ul>"+TIPS[w.k].map(function(t){return"<li>💡 "+t+"</li>"}).join("")+"</ul>";}
  if(arr.length>1&&b.k!==w.k)h+="<p>💪 Strongest area: <b>"+b.k+"</b> ("+Math.round(b.r*100)+"%). Use the same habits for "+w.k+".</p>";}
 if(old>3)h+="<p>⚠️ You have "+old+" unfinished tasks from earlier days. Finish them or delete the ones that no longer matter.</p>";
 var td=dayStat(TODAY);if(td.n>7)h+="<p>⚠️ "+td.n+" tasks today is a lot. Try 3 to 5 important ones.</p>";
 $("weak").innerHTML=h;
}

/* tasks */
function drawList(){
 var l=S.t.filter(function(x){return S.f==="all"||(S.f==="done"?x.d:!x.d)}).filter(function(x){return x.dt===TODAY||!x.d||S.f==="done"});
 var ul=$("list");ul.innerHTML="";
 if(!l.length){ul.innerHTML='<div class="empty">Nothing here yet 🌈</div>';}
 l.forEach(function(x){var li=document.createElement("li");if(x.d)li.className="done";
  var c=document.createElement("button");c.className="c";c.textContent=x.d?"✓":"";c.onclick=function(){x.d=!x.d;save();render();};
  var dv=document.createElement("div"),sp=document.createElement("span"),sm=document.createElement("small");sp.textContent=x.s;sm.textContent=x.c+(x.dt===TODAY?"":" · from "+x.dt);dv.appendChild(sp);dv.appendChild(sm);
  var b=document.createElement("button");b.className="x";b.textContent="🗑";b.setAttribute("aria-label","Delete");b.onclick=function(){S.t=S.t.filter(function(y){return y!==x});save();render();};
  li.appendChild(c);li.appendChild(dv);li.appendChild(b);ul.appendChild(li);});
}
function render(){drawScore();drawList();drawWeak();}
function add(){var v=$("in").value.trim();if(!v)return;S.t.unshift({s:v,c:$("cat").value,d:false,dt:TODAY});$("in").value="";save();render();}
$("ad").onclick=add;$("in").onkeydown=function(e){if(e.key==="Enter")add();};
document.querySelectorAll(".tabs button").forEach(function(b){b.onclick=function(){S.f=b.dataset.f;document.querySelectorAll(".tabs button").forEach(function(o){o.classList.toggle("on",o===b)});drawList();};});
P.forEach(function(p,i){var b=document.createElement("b");b.style.background="linear-gradient(135deg,"+p[0]+","+p[1]+")";b.onclick=function(){S.a=i;save();theme();drawScore();};$("th").appendChild(b);});
var m=document.createElement("button");m.className="m";m.textContent="🌙";m.onclick=function(){S.m=S.m==="dark"?"light":"dark";save();theme();};$("th").appendChild(m);
$("q").textContent="“"+qod()+"”";
/* erase data (two taps) */
try{localStorage.removeItem("todo2pin");}catch(e){}
var ec=0;$("er").onclick=function(){if(!ec){$("er").textContent="Tap again to erase ALL";ec=setTimeout(function(){ec=0;$("er").textContent="🧹 Erase data";},4000);return;}
 clearTimeout(ec);ec=0;["todo1","todo2","todo2ph"].forEach(function(k){try{localStorage.removeItem(k);}catch(e){}});
 S.t=[];S.ph=[];$("er").textContent="🧹 Erase data";drawPh();render();};
theme();drawPh();render();
</script>
</body>
</html>

