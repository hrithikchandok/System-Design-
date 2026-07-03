<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Designing a Key-Value Store — Interactive</title>
<style>
:root{
  --bg:#0d0f15; --panel:#151823; --panel2:#1d2130; --line:#2a2f3d;
  --txt:#e7eaf2; --muted:#9aa3b5; --accent:#6ea8fe; --accent2:#7ee0c0;
  --warn:#f6b26b; --bad:#f08080; --good:#7ee0c0; --key:#c79bff;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--txt);
  font-family:ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,sans-serif;line-height:1.55}
.wrap{max-width:1040px;margin:0 auto;padding:0 20px 80px}
header{padding:54px 20px 30px;max-width:1040px;margin:0 auto}
.eyebrow{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12px;letter-spacing:.18em;
  text-transform:uppercase;color:var(--accent);margin:0 0 10px}
h1{font-size:clamp(28px,5vw,46px);margin:0 0 12px;letter-spacing:-.02em;font-weight:800}
.sub{color:var(--muted);font-size:16px;max-width:640px;margin:0}
.dynamo{color:var(--accent2);font-weight:700}
.toc{display:flex;flex-wrap:wrap;gap:8px;margin:26px 0 0}
.toc a{font-size:13px;color:var(--muted);text-decoration:none;border:1px solid var(--line);
  padding:6px 12px;border-radius:20px;transition:.15s}
.toc a:hover{color:var(--txt);border-color:var(--accent);background:var(--panel2)}
section{background:var(--panel);border:1px solid var(--line);border-radius:16px;
  padding:26px;margin:22px 0;scroll-margin-top:20px}
.num{font-family:ui-monospace,monospace;font-size:13px;color:var(--accent);font-weight:700}
h2{font-size:23px;margin:6px 0 4px;letter-spacing:-.01em}
.tag{font-size:12px;color:var(--warn);font-family:ui-monospace,monospace;text-transform:uppercase;letter-spacing:.1em}
p{font-size:14.5px;color:var(--muted);margin:10px 0}
p b,li b{color:var(--txt)}
.row{display:flex;gap:22px;flex-wrap:wrap;align-items:flex-start;margin-top:14px}
.col{flex:1;min-width:260px}
svg{display:block}
.ctrls{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
button.b{background:var(--accent);color:#0a0d14;border:none;padding:9px 15px;border-radius:9px;
  font-weight:700;font-size:13px;cursor:pointer;transition:.12s}
button.b:hover{filter:brightness(1.12)}
button.b.ghost{background:transparent;color:var(--txt);border:1px solid var(--line)}
button.b.ghost:hover{border-color:var(--accent)}
.toggle{display:inline-flex;align-items:center;gap:8px;font-size:13.5px;color:var(--txt);cursor:pointer;user-select:none}
.status{font-size:13.5px;min-height:22px;margin-top:10px;color:var(--txt);font-weight:600;
  background:var(--panel2);border-radius:8px;padding:10px 12px;border:1px solid var(--line)}
.legend{font-size:12px;color:var(--muted);margin-top:10px;display:flex;gap:16px;flex-wrap:wrap}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:5px;vertical-align:middle}
table{border-collapse:collapse;width:100%;font-size:13px;margin-top:14px}
th,td{border:1px solid var(--line);padding:8px 10px;text-align:center}
th{background:var(--panel2)}
td.desc{text-align:left;color:var(--muted)}
.ok{color:var(--good);font-weight:700}.no{color:var(--bad);font-weight:700}
.pill{display:inline-block;padding:2px 9px;border-radius:20px;font-size:11px;font-weight:700}
code{background:var(--panel2);padding:1px 6px;border-radius:5px;color:var(--accent2);font-size:12.5px;
  font-family:ui-monospace,monospace}
.card{background:var(--panel2);border:1px solid var(--line);border-radius:12px;padding:16px}
.slabel{font-size:12.5px;color:var(--muted);display:flex;justify-content:space-between;margin-bottom:4px}
input[type=range]{width:100%;accent-color:var(--accent)}
.vc{font-family:ui-monospace,monospace}
.req{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px}
.req div{background:var(--panel2);border:1px solid var(--line);border-radius:10px;padding:12px 14px;font-size:13px;color:var(--muted)}
.req b{color:var(--txt)}
.foot{color:var(--muted);font-size:13px;text-align:center;margin-top:40px}
@media (max-width:560px){.req{grid-template-columns:1fr}}
</style>
</head>
<body>

<header>
  <p class="eyebrow">System Design · Distributed Storage</p>
  <h1>Designing a Key-Value Store</h1>
  <p class="sub">An interactive walkthrough of the <span class="dynamo">Dynamo</span>-style architecture — consistent hashing, replication, tunable consistency, vector clocks, and failure handling. Click everything.</p>
  <nav class="toc">
    <a href="#intro">Intro &amp; Requirements</a>
    <a href="#ring">1 · Hash Ring</a>
    <a href="#repl">2 · Replication</a>
    <a href="#nrw">3 · N/R/W</a>
    <a href="#vclock">4 · Vector Clocks</a>
    <a href="#hint">5 · Hinted Handoff</a>
    <a href="#merkle">6 · Merkle &amp; Gossip</a>
  </nav>
</header>

<div class="wrap">

<section id="intro">
  <span class="tag">the problem</span>
  <h2>What it is &amp; what we must guarantee</h2>
  <p>A key-value store is a <b>distributed hash table</b>: a unique key binds to an opaque value (blob, image, JSON — the store assumes nothing about it). The whole API is two calls: <code>get(key)</code> and <code>put(key, value)</code>. Unlike a relational DB, there are no joins, schemas, or relationships — you trade query power for <b>massive scale</b> and <b>fast lookups</b>. Great for carts, sessions, profiles, recommendations.</p>
  <p>Every hard part of the design exists to satisfy these requirements across thousands of commodity machines:</p>
  <div class="req">
    <div><b>Scalable</b> — add/remove nodes incrementally without reshuffling everything.</div>
    <div><b>Highly available</b> — “always writable,” even during failures.</div>
    <div><b>Fault tolerant</b> — survive temporary <i>and</i> permanent node loss.</div>
    <div><b>Configurable</b> — let each app dial the consistency/availability trade-off.</div>
    <div><b>Homogeneous</b> — no special nodes; any node can do any job (P2P).</div>
    <div><b>Durable</b> — no data loss; replicas stay in sync over time.</div>
  </div>
</section>

<!-- 1 RING -->
<section id="ring">
  <span class="num">01</span>
  <h2>Consistent Hashing — placing data on a ring</h2>
  <p>Hash every node ID and every key onto a ring (0 → max). A key is owned by the <b style="color:var(--accent)">first node clockwise</b> — its <i>coordinator</i>. Adding/removing a node only remaps the keys in <b>one arc</b>, not the whole keyspace (that's the win over <code>hash % N</code>). The catch: random placement creates uneven arcs → <b style="color:var(--warn)">hotspots</b>. Fix it with <b>virtual nodes</b> — give each server many small dots so loads average out.</p>
  <div class="row">
    <div>
      <svg id="ringsvg" viewBox="0 0 420 420" width="380" height="380"></svg>
      <div class="legend">
        <span><span class="dot" style="background:var(--accent2)"></span>physical node</span>
        <span><span class="dot" style="background:#485065"></span>virtual node</span>
        <span><span class="dot" style="background:var(--key)"></span>key</span>
        <span><span class="dot" style="background:var(--accent)"></span>coordinator</span>
      </div>
    </div>
    <div class="col card">
      <div class="ctrls">
        <button class="b" id="placeKey">Place a key</button>
        <button class="b ghost" id="resetRing">Reset</button>
      </div>
      <label class="toggle"><input type="checkbox" id="vnodeToggle"> Use virtual nodes (3× each)</label>
      <div class="status" id="ringStatus">Click “Place a key” to route a request.</div>
      <p style="margin-top:14px"><b>Interview line:</b> consistent hashing minimizes key movement on membership change; virtual nodes fix load skew and let heterogeneous hardware carry proportional load.</p>
    </div>
  </div>
</section>

<!-- 2 REPLICATION -->
<section id="repl">
  <span class="num">02</span>
  <h2>Replication &amp; the Preference List</h2>
  <p>Storing a key only on its coordinator is fragile. With replication factor <code>N=3</code>, the coordinator also copies the key to the next <b>N−1</b> nodes clockwise. That ordered set is the <b style="color:var(--accent2)">preference list</b>. We use <b>peer-to-peer</b> replication (no primary) so there's no single point of failure.</p>
  <div class="row">
    <div><svg id="replsvg" viewBox="0 0 420 420" width="380" height="380"></svg></div>
    <div class="col card">
      <div class="ctrls">
        <button class="b" id="replK">Key “K”</button>
        <button class="b" id="replL">Key “L”</button>
      </div>
      <div class="status" id="replStatus">Pick a key to see its 3 replicas.</div>
      <p style="margin-top:12px"><span class="pill" style="background:#6ea8fe22;color:var(--accent)">primary-secondary</span> primary down ⇒ write outage / messy failover.</p>
      <p><span class="pill" style="background:#7ee0c022;color:var(--good)">peer-to-peer</span> any replica can serve; survives loss. Cost: conflicts → vector clocks.</p>
      <p>The list <b>skips virtual nodes on a box already chosen</b>, so N replicas land on N <i>distinct physical machines</i>.</p>
    </div>
  </div>
</section>

<!-- 3 NRW -->
<section id="nrw">
  <span class="num">03</span>
  <h2>Tunable Consistency — N, R, W (quorums)</h2>
  <p><b>N</b> = replicas · <b>R</b> = nodes that must answer a read · <b>W</b> = nodes that must ack a write. The rule <code>R + W &gt; N</code> forces read and write quorums to <b>overlap</b>, so a read is guaranteed to touch at least one node holding the newest write. Slide the dials:</p>
  <div class="row">
    <div class="col card" style="max-width:340px">
      <div class="slabel"><span>N — replicas</span><span id="nVal">3</span></div>
      <input type="range" id="nSlide" min="1" max="5" value="3">
      <div class="slabel" style="margin-top:12px"><span>R — read quorum</span><span id="rVal">2</span></div>
      <input type="range" id="rSlide" min="1" max="5" value="2">
      <div class="slabel" style="margin-top:12px"><span>W — write quorum</span><span id="wVal">2</span></div>
      <input type="range" id="wSlide" min="1" max="5" value="2">
      <div class="status" id="nrwStatus"></div>
    </div>
    <div class="col card">
      <svg id="nrwsvg" viewBox="0 0 300 150" width="300" height="150"></svg>
      <div class="legend">
        <span><span class="dot" style="background:var(--accent)"></span>read set (R)</span>
        <span><span class="dot" style="background:var(--accent2)"></span>write set (W)</span>
        <span><span class="dot" style="background:var(--warn)"></span>overlap</span>
      </div>
    </div>
  </div>
  <table>
    <tr><th>N</th><th>R</th><th>W</th><th>Verdict</th><th class="desc">Behaviour</th></tr>
    <tr><td>3</td><td>2</td><td>1</td><td class="no">✗ invalid</td><td class="desc">R+W = 3, not &gt; 3 → a read can miss the latest write</td></tr>
    <tr><td>3</td><td>2</td><td>2</td><td class="ok">✓ balanced</td><td class="desc">R+W = 4 &gt; 3 → strong, even read/write cost</td></tr>
    <tr><td>3</td><td>3</td><td>1</td><td class="ok">✓ fast writes</td><td class="desc">write 1 node; read must reach all 3 (slow reads)</td></tr>
    <tr><td>3</td><td>1</td><td>3</td><td class="ok">✓ fast reads</td><td class="desc">read any node; write syncs all 3 (slow writes)</td></tr>
  </table>
</section>

<!-- 4 VECTOR CLOCKS -->
<section id="vclock">
  <span class="num">04</span>
  <h2>Versioning with Vector Clocks</h2>
  <p>“Always writable” + partitions ⇒ the same key can fork into divergent versions. A <b>vector clock</b> — a list of <code>(node, counter)</code> pairs per version — lets the system tell <span style="color:var(--good)">“B descends from A”</span> (auto-resolve, keep newer) from <span style="color:var(--bad)">“B and C diverged independently”</span> (true conflict → hand both to the client to reconcile). Step through the canonical example:</p>
  <div class="ctrls">
    <button class="b" id="vcNext">Next step ▸</button>
    <button class="b ghost" id="vcReset">Restart</button>
    <span style="align-self:center;font-size:12px;color:var(--muted)">step <b id="vcStep" style="color:var(--txt)">0</b> / 5</span>
  </div>
  <svg id="vcsvg" viewBox="0 0 720 260" width="100%" height="260" style="max-width:720px"></svg>
  <div class="status" id="vcStatus">Press “Next step” to watch a write diverge during a partition, then reconcile.</div>
</section>

<!-- 5 HINTED HANDOFF -->
<section id="hint">
  <span class="num">05</span>
  <h2>Temporary Failures — Hinted Handoff</h2>
  <p>A “sloppy quorum”: if a target node is briefly down, the write goes to the next <b>healthy</b> node, which stores it with a <b style="color:var(--warn)">hint</b> (“this belongs to A”). When A returns, the data is handed back and the hint cleared. Writes never block → the “always writable” guarantee holds.</p>
  <div class="ctrls">
    <button class="b" id="hintPlay">Play scenario ▸</button>
    <button class="b ghost" id="hintReset">Reset</button>
  </div>
  <svg id="hintsvg" viewBox="0 0 360 360" width="340" height="340"></svg>
  <div class="status" id="hintStatus">A is the target but it’s down. Watch D cover for it.</div>
</section>

<!-- 6 MERKLE + GOSSIP -->
<section id="merkle">
  <span class="num">06</span>
  <h2>Permanent Failures — Merkle Trees &amp; Gossip</h2>
  <div class="row">
    <div class="col card">
      <p style="color:var(--txt);font-weight:700;margin:0 0 6px">Merkle tree — cheap replica diff</p>
      <p>Leaves hash key ranges; parents hash their children. Two replicas compare <b>roots first</b>: equal ⇒ done, zero data moved. Differ ⇒ recurse only down the mismatched branch — find bad ranges in <b>O(log n)</b> instead of scanning every key.</p>
      <div class="ctrls"><button class="b" id="merkleDiff">Inject a mismatch ▸</button><button class="b ghost" id="merkleReset">Reset</button></div>
      <svg id="merklesvg" viewBox="0 0 340 210" width="100%" height="210" style="max-width:340px"></svg>
      <div class="status" id="merkleStatus">Roots match → replicas are in sync.</div>
    </div>
    <div class="col card">
      <p style="color:var(--txt);font-weight:700;margin:0 0 6px">Gossip — decentralized membership</p>
      <p>No central registry. Each round, a node picks a random peer and swaps membership history. Knowledge spreads epidemically — eventually consistent, tiny bandwidth, no coordinator (so no SPOF for membership either).</p>
      <div class="ctrls"><button class="b" id="gossipStep">Gossip round ▸</button><button class="b ghost" id="gossipReset">Reset</button></div>
      <svg id="gossipsvg" viewBox="0 0 340 210" width="100%" height="210" style="max-width:340px"></svg>
      <div class="status" id="gossipStatus">Only node A knows the new info (round 0).</div>
    </div>
  </div>
</section>

<p class="foot">Dynamo-style key-value store · scalability → availability → consistency → fault tolerance.</p>
</div>

<script>
(function(){
  var NS="http://www.w3.org/2000/svg";
  function el(t,a){var e=document.createElementNS(NS,t);for(var k in a)e.setAttribute(k,a[k]);return e;}
  function clear(s){while(s.firstChild)s.removeChild(s.firstChild);}
  function pos(cx,cy,r,deg){var a=(deg-90)*Math.PI/180;return[cx+r*Math.cos(a),cy+r*Math.sin(a)];}
  function $(id){return document.getElementById(id);}

  /* RING */
  var ringNodes=[{n:'A',d:30},{n:'B',d:95},{n:'C',d:155},{n:'D',d:215},{n:'E',d:300}];
  var ringSvg=$('ringsvg'),cx=210,cy=210,R=150,_kd=null;
  function drawRing(useV,keyDeg){
    clear(ringSvg);
    ringSvg.appendChild(el('circle',{cx:cx,cy:cy,r:R,fill:'none',stroke:'#2a2f3d','stroke-width':2}));
    var ar=el('text',{x:cx,y:cy-R-8,fill:'#9aa3b5','font-size':11,'text-anchor':'middle'});ar.textContent='clockwise \u2192';ringSvg.appendChild(ar);
    var placed=[];
    ringNodes.forEach(function(nd){
      var degs=useV?[nd.d,(nd.d+120)%360,(nd.d+240)%360]:[nd.d];
      degs.forEach(function(dg,i){var p=pos(cx,cy,R,dg);placed.push({n:nd.n,d:dg,x:p[0],y:p[1],primary:i===0});});
    });
    placed.sort(function(a,b){return a.d-b.d});
    var coord=null;
    if(keyDeg!=null){for(var i=0;i<placed.length;i++){if(placed[i].d>=keyDeg){coord=placed[i];break;}}if(!coord)coord=placed[0];}
    placed.forEach(function(pl){
      var isC=coord&&pl===coord,rad=pl.primary?14:9;
      var col=isC?'#6ea8fe':(pl.primary?'#7ee0c0':'#485065');
      ringSvg.appendChild(el('circle',{cx:pl.x,cy:pl.y,r:rad,fill:col,stroke:'#0d0f15','stroke-width':2}));
      var t=el('text',{x:pl.x,y:pl.y+4,fill:pl.primary?'#0a0d14':'#cdd3e0','font-size':pl.primary?12:9,'font-weight':700,'text-anchor':'middle'});t.textContent=pl.n;ringSvg.appendChild(t);
    });
    if(keyDeg!=null){
      var kp=pos(cx,cy,R,keyDeg);
      ringSvg.appendChild(el('circle',{cx:kp[0],cy:kp[1],r:7,fill:'#c79bff',stroke:'#0d0f15','stroke-width':2}));
      var kt=el('text',{x:kp[0],y:kp[1]-12,fill:'#c79bff','font-size':11,'font-weight':700,'text-anchor':'middle'});kt.textContent='key';ringSvg.appendChild(kt);
      if(coord){var d1=keyDeg,d2=coord.d;if(d2<d1)d2+=360;var path='',steps=Math.max(2,Math.round(d2-d1));
        for(var s=0;s<=steps;s++){var dd=d1+(d2-d1)*s/steps,pp=pos(cx,cy,R,dd%360);path+=(s===0?'M':'L')+pp[0].toFixed(1)+' '+pp[1].toFixed(1)+' ';}
        ringSvg.appendChild(el('path',{d:path,fill:'none',stroke:'#c79bff','stroke-width':3,'stroke-dasharray':'4 4'}));}
      $('ringStatus').innerHTML='Key hashed to '+keyDeg+'\u00b0. Walking clockwise \u2192 coordinator <b style="color:#6ea8fe">'+coord.n+'</b>'+(useV?' (via a virtual node)':'')+'.';
    }
  }
  drawRing(false,null);
  $('vnodeToggle').addEventListener('change',function(){drawRing(this.checked,_kd);});
  $('placeKey').addEventListener('click',function(){_kd=Math.floor(Math.random()*360);drawRing($('vnodeToggle').checked,_kd);});
  $('resetRing').addEventListener('click',function(){_kd=null;$('vnodeToggle').checked=false;drawRing(false,null);$('ringStatus').textContent='Click \u201cPlace a key\u201d to route a request.';});

  /* REPLICATION */
  var rsvg=$('replsvg');
  var rNodes=[{n:'A',d:20},{n:'B',d:70},{n:'C',d:120},{n:'D',d:175},{n:'E',d:235},{n:'F',d:300}];
  function drawRepl(keyName){
    clear(rsvg);
    rsvg.appendChild(el('circle',{cx:cx,cy:cy,r:R,fill:'none',stroke:'#2a2f3d','stroke-width':2}));
    var replicas=keyName==='K'?['B','C','D']:['C','D','E'];
    rNodes.forEach(function(nd){
      var p=pos(cx,cy,R,nd.d),isR=replicas.indexOf(nd.n)>=0,isCoord=nd.n===replicas[0];
      var col=isCoord?'#6ea8fe':(isR?'#7ee0c0':'#485065');
      rsvg.appendChild(el('circle',{cx:p[0],cy:p[1],r:14,fill:col,stroke:'#0d0f15','stroke-width':2}));
      var t=el('text',{x:p[0],y:p[1]+4,fill:isR?'#0a0d14':'#cdd3e0','font-size':12,'font-weight':700,'text-anchor':'middle'});t.textContent=nd.n;rsvg.appendChild(t);
    });
    var kp=pos(cx,cy,R,keyName==='K'?38:122);
    rsvg.appendChild(el('circle',{cx:kp[0],cy:kp[1],r:7,fill:'#c79bff',stroke:'#0d0f15','stroke-width':2}));
    var kt=el('text',{x:kp[0],y:kp[1]-12,fill:'#c79bff','font-size':12,'font-weight':700,'text-anchor':'middle'});kt.textContent='key '+keyName;rsvg.appendChild(kt);
    $('replStatus').innerHTML='Key <b style="color:#c79bff">'+keyName+'</b> \u2192 coordinator <b style="color:#6ea8fe">'+replicas[0]+'</b>, replicated to <b style="color:#7ee0c0">'+replicas.join(', ')+'</b> (N=3).';
  }
  drawRepl('K');
  $('replK').addEventListener('click',function(){drawRepl('K');});
  $('replL').addEventListener('click',function(){drawRepl('L');});

  /* NRW */
  var nS=$('nSlide'),rS=$('rSlide'),wS=$('wSlide');
  function drawNRW(){
    var n=+nS.value;rS.max=n;wS.max=n;if(+rS.value>n)rS.value=n;if(+wS.value>n)wS.value=n;
    var r=+rS.value,w=+wS.value;
    $('nVal').textContent=n;$('rVal').textContent=r;$('wVal').textContent=w;
    var svg=$('nrwsvg');clear(svg);var y=75;
    svg.appendChild(el('circle',{cx:115,cy:y,r:42,fill:'#6ea8fe22',stroke:'#6ea8fe','stroke-width':2}));
    svg.appendChild(el('circle',{cx:185,cy:y,r:42,fill:'#7ee0c022',stroke:'#7ee0c0','stroke-width':2}));
    if(r+w-n>0)svg.appendChild(el('rect',{x:143,y:y-14,width:14,height:28,rx:6,fill:'#f6b26b'}));
    var t1=el('text',{x:92,y:y+4,fill:'#6ea8fe','font-size':13,'font-weight':700,'text-anchor':'middle'});t1.textContent='R='+r;svg.appendChild(t1);
    var t2=el('text',{x:208,y:y+4,fill:'#7ee0c0','font-size':13,'font-weight':700,'text-anchor':'middle'});t2.textContent='W='+w;svg.appendChild(t2);
    var st=$('nrwStatus');
    st.innerHTML=(r+w>n)?'<span class="ok">R+W = '+(r+w)+' &gt; N = '+n+' \u2713</span> quorums overlap \u2192 strongly consistent reads.':'<span class="no">R+W = '+(r+w)+' \u2264 N = '+n+' \u2717</span> a read can miss the newest write.';
  }
  [nS,rS,wS].forEach(function(s){s.addEventListener('input',drawNRW);});drawNRW();

  /* VECTOR CLOCKS */
  var vc=[
    {d:'Node A handles write E1. Clock = [A,1].',n:{A:'[A,1]'}},
    {d:'A writes again (E2) on top of E1. Clock = [A,2]; E1 obsolete \u2014 E2 descends from it.',n:{A:'[A,2]'}},
    {d:'Partition! Request now hits B and C separately. B \u2192 ([A,2],[B,1]), C \u2192 ([A,2],[C,1]).',n:{A:'[A,2]',B:'([A,2],[B,1])',C:'([A,2],[C,1])'},split:1},
    {d:'Neither descends from the other \u2192 real CONFLICT. Both siblings carried forward.',n:{A:'[A,2]',B:'([A,2],[B,1])',C:'([A,2],[C,1])'},split:1,conflict:1},
    {d:'Partition heals. Client gets both versions: context ([A,3],[B,1],[C,1]) to reconcile.',n:{A:'([A,3],[B,1],[C,1])'},merge:1},
    {d:'Client reconciles; A coordinates the final write \u2192 E5 with clock [A,4]. Resolved.',n:{A:'[A,4]'},done:1}
  ];
  var vi=0;
  function drawVC(){
    var svg=$('vcsvg');clear(svg);var s=vc[vi];
    var defs=el('defs',{}),mk=el('marker',{id:'va',markerWidth:8,markerHeight:8,refX:6,refY:3,orient:'auto'});
    mk.appendChild(el('path',{d:'M0,0 L6,3 L0,6 Z',fill:'#9aa3b5'}));defs.appendChild(mk);svg.appendChild(defs);
    function node(x,y,l,c,col){svg.appendChild(el('circle',{cx:x,cy:y,r:22,fill:col,stroke:'#0d0f15','stroke-width':2}));
      var t=el('text',{x:x,y:y+5,fill:'#0a0d14','font-size':14,'font-weight':700,'text-anchor':'middle'});t.textContent=l;svg.appendChild(t);
      var ct=el('text',{x:x,y:y-30,fill:'#e7eaf2','font-size':12,'font-weight':700,'text-anchor':'middle'});ct.setAttribute('class','vc');ct.textContent=c;svg.appendChild(ct);}
    function arr(x1,y1,x2,y2,col){svg.appendChild(el('line',{x1:x1,y1:y1,x2:x2,y2:y2,stroke:col,'stroke-width':2,'marker-end':'url(#va)'}));}
    var A=[120,60],B=[400,140],C=[400,210],M=[600,130];
    node(A[0],A[1],'A',s.n.A,'#7ee0c0');
    if(s.split){arr(A[0]+22,A[1],B[0]-24,B[1],'#9aa3b5');arr(A[0]+22,A[1],C[0]-24,C[1],'#9aa3b5');
      node(B[0],B[1],'B',s.n.B,s.conflict?'#f08080':'#6ea8fe');node(C[0],C[1],'C',s.n.C,s.conflict?'#f08080':'#6ea8fe');
      if(s.conflict){var x=el('text',{x:530,y:180,fill:'#f08080','font-size':20,'font-weight':700,'text-anchor':'middle'});x.textContent='\u26a1 conflict';svg.appendChild(x);}}
    if(s.merge){node(B[0],B[1],'B','([A,2],[B,1])','#6ea8fe');node(C[0],C[1],'C','([A,2],[C,1])','#6ea8fe');
      arr(B[0]+22,B[1],M[0]-24,M[1],'#f6b26b');arr(C[0]+22,C[1],M[0]-24,M[1],'#f6b26b');node(M[0],M[1],'\u21b3','reconcile','#f6b26b');}
    if(s.done){var d=el('text',{x:120,y:120,fill:'#7ee0c0','font-size':16,'font-weight':700,'text-anchor':'middle'});d.textContent='\u2713 resolved';svg.appendChild(d);}
    $('vcStep').textContent=vi;$('vcStatus').textContent=s.d;
  }
  drawVC();
  $('vcNext').addEventListener('click',function(){vi=Math.min(vc.length-1,vi+1);drawVC();});
  $('vcReset').addEventListener('click',function(){vi=0;drawVC();});

  /* HINTED HANDOFF */
  var hsvg=$('hintsvg'),hCx=180,hCy=180,hR=130;
  var hN=[{n:'A',d:0},{n:'B',d:51},{n:'C',d:102},{n:'D',d:153},{n:'E',d:205},{n:'F',d:257},{n:'G',d:308}];
  var hStage=0;
  function drawHint(){
    clear(hsvg);hsvg.appendChild(el('circle',{cx:hCx,cy:hCy,r:hR,fill:'none',stroke:'#2a2f3d','stroke-width':2}));
    var pref=['A','B','C'];
    hN.forEach(function(nd){
      var p=pos(hCx,hCy,hR,nd.d),down=nd.n==='A',inpref=pref.indexOf(nd.n)>=0,holder=nd.n==='D'&&hStage>=2&&hStage<5;
      var col=down?'#f08080':(holder?'#f6b26b':(inpref?'#7ee0c0':'#485065'));
      if(down&&hStage>=4)col='#7ee0c0';
      hsvg.appendChild(el('circle',{cx:p[0],cy:p[1],r:16,fill:col,stroke:'#0d0f15','stroke-width':2}));
      var t=el('text',{x:p[0],y:p[1]+5,fill:(col==='#485065')?'#cdd3e0':'#0a0d14','font-size':13,'font-weight':700,'text-anchor':'middle'});t.textContent=nd.n;hsvg.appendChild(t);
      if(down&&hStage<4){var dx=el('text',{x:p[0],y:p[1]-24,fill:'#f08080','font-size':11,'font-weight':700,'text-anchor':'middle'});dx.textContent='\u2717 down';hsvg.appendChild(dx);}
      if(holder){var hx=el('text',{x:p[0]+22,y:p[1]+4,fill:'#f6b26b','font-size':10,'font-weight':700});hx.textContent='hint\u2192A';hsvg.appendChild(hx);}
    });
    var m=['A is the intended target but it is DOWN. (preference list A,B,C; N=3)',
      'Write arrives \u2014 A unreachable, so the system skips to the next healthy node\u2026',
      'Node D accepts the write and stamps a hint: \u201cthis really belongs to A.\u201d',
      'Availability preserved \u2713 \u2014 the write never blocked. D temporarily holds A\u2019s data.',
      'A recovers. D detects it and hands the data back\u2026',
      'Handoff complete. D drops its copy; replica count back to normal. \u2713'];
    $('hintStatus').textContent=m[hStage]||m[0];
  }
  drawHint();
  $('hintPlay').addEventListener('click',function(){hStage=0;drawHint();var iv=setInterval(function(){hStage++;drawHint();if(hStage>=5)clearInterval(iv);},1100);});
  $('hintReset').addEventListener('click',function(){hStage=0;drawHint();});

  /* MERKLE */
  var mState=false;
  function drawMerkle(){
    var svg=$('merklesvg');clear(svg);
    var nodes=[{id:'root',x:170,y:28},{id:'h1',x:90,y:92},{id:'h2',x:250,y:92},
      {id:'l1',x:48,y:160},{id:'l2',x:128,y:160},{id:'l3',x:208,y:160},{id:'l4',x:288,y:160}];
    var edges=[['root','h1'],['root','h2'],['h1','l1'],['h1','l2'],['h2','l3'],['h2','l4']];
    var bad=mState?['root','h2','l4']:[];
    edges.forEach(function(e){var a=nodes.find(function(n){return n.id===e[0]}),b=nodes.find(function(n){return n.id===e[1]});
      var hot=bad.indexOf(e[0])>=0&&bad.indexOf(e[1])>=0;
      svg.appendChild(el('line',{x1:a.x,y1:a.y,x2:b.x,y2:b.y,stroke:hot?'#f08080':'#2a2f3d','stroke-width':hot?3:1.5}));});
    nodes.forEach(function(n){var b=bad.indexOf(n.id)>=0,leaf=n.id[0]==='l';
      svg.appendChild(el('circle',{cx:n.x,cy:n.y,r:leaf?13:15,fill:b?'#f08080':(n.id==='root'?'#6ea8fe':'#485065'),stroke:'#0d0f15','stroke-width':2}));
      var lbl=n.id==='root'?'root':(leaf?'k'+n.id[1]:'h');
      var t=el('text',{x:n.x,y:n.y+4,fill:b?'#0a0d14':'#cdd3e0','font-size':9,'font-weight':700,'text-anchor':'middle'});t.textContent=lbl;svg.appendChild(t);});
    $('merkleStatus').innerHTML=mState?'Roots differ \u2192 recurse only down the <b style="color:#f08080">red branch</b>. Only range k4 needs repair \u2014 other branches skipped.':'Roots match \u2192 replicas in sync. No data transferred. \u2713';
  }
  drawMerkle();
  $('merkleDiff').addEventListener('click',function(){mState=true;drawMerkle();});
  $('merkleReset').addEventListener('click',function(){mState=false;drawMerkle();});

  /* GOSSIP */
  var gN=['A','B','C','D','E','F'],gK={A:true},gR=0;
  function gp(i){return pos(170,105,78,i*(360/gN.length));}
  function drawG(){
    var svg=$('gossipsvg');clear(svg);
    gN.forEach(function(_,i){var a=gp(i);gN.forEach(function(__,j){if(j>i){var b=gp(j);svg.appendChild(el('line',{x1:a[0],y1:a[1],x2:b[0],y2:b[1],stroke:'#1d2130','stroke-width':1}));}});});
    gN.forEach(function(n,i){var p=gp(i),k=gK[n];
      svg.appendChild(el('circle',{cx:p[0],cy:p[1],r:16,fill:k?'#7ee0c0':'#485065',stroke:'#0d0f15','stroke-width':2}));
      var t=el('text',{x:p[0],y:p[1]+5,fill:k?'#0a0d14':'#cdd3e0','font-size':13,'font-weight':700,'text-anchor':'middle'});t.textContent=n;svg.appendChild(t);});
    var known=gN.filter(function(n){return gK[n]}).length;
    $('gossipStatus').innerHTML='Round '+gR+' \u2014 <b style="color:#7ee0c0">'+known+'/'+gN.length+'</b> nodes now know the update.';
  }
  drawG();
  $('gossipStep').addEventListener('click',function(){gR++;gN.filter(function(n){return gK[n]}).forEach(function(){var u=gN.filter(function(m){return !gK[m]});if(u.length)gK[u[Math.floor(Math.random()*u.length)]]=true;});drawG();});
  $('gossipReset').addEventListener('click',function(){gK={A:true};gR=0;drawG();});
})();
</script>
</body>
</html>
