
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V12.1</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#05080e;color:#f1f5f9;font-family:Arial,"Microsoft YaHei",sans-serif}
header{background:#0d1726;padding:17px;border-bottom:1px solid #34445c}
h1{font-size:21px;margin:0;color:#fff}
.sub{font-size:12px;color:#b5c5d8;margin-top:7px}
main{max-width:1100px;margin:auto;padding:12px}
.card{background:#111c2c;border:1px solid #30435c;border-radius:12px;padding:14px;margin-bottom:12px}
h2{font-size:16px;color:#facc15;margin:0 0 12px}
h3{font-size:14px;color:#dbeafe;margin:12px 0 8px}
.row{display:flex;gap:8px;flex-wrap:wrap}
.stat{flex:1;min-width:100px;background:#081321;border-radius:8px;padding:11px}
.stat small{display:block;color:#bdcce0;font-size:11px}
.stat strong{display:block;color:white;font-size:19px;margin-top:7px}
button{background:#2563eb;color:white;border:0;border-radius:8px;padding:10px 14px;font-weight:bold;margin:3px}
button.secondary{background:#475569}
textarea,input{width:100%;background:#07111e;color:white;border:1px solid #405570;border-radius:8px;padding:10px;font-size:13px}
textarea{min-height:125px;resize:vertical}
.status{font-size:12px;color:#c1cee0;line-height:1.8;overflow-wrap:anywhere}
.good{color:#4ade80}.bad{color:#fb7185}.gold{color:#facc15}
.ball{display:inline-flex;width:33px;height:33px;border-radius:50%;align-items:center;justify-content:center;font-weight:bold;color:white;margin:3px}
.red{background:#dc3545}.blue{background:#2563eb}.green{background:#159447}.special{background:#b8860b}
.pick{display:inline-block;min-width:58px;text-align:center;background:#071321;border:1px solid #405570;border-radius:8px;padding:8px 4px;margin:3px}
.pick b{display:block;color:#facc15;font-size:19px}
.pick small{display:block;color:#c1cee0;font-size:10px;margin-top:3px}
.zodiac{display:inline-block;background:#24364e;border:1px solid #48617e;padding:8px 10px;border-radius:7px;margin:3px;color:white;font-size:13px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.tablewrap{overflow:auto;max-height:420px}
table{border-collapse:collapse;width:100%;font-size:12px;min-width:450px}
th,td{padding:9px 5px;text-align:center;border-bottom:1px solid #30435c;color:#f1f5f9}
th{background:#071321;color:#facc15;position:sticky;top:0}
.log{font-size:11px;color:#c1cee0;line-height:1.8;max-height:160px;overflow:auto}
footer{text-align:center;color:#94a3b8;font-size:11px;padding:20px}
@media(max-width:600px){.grid{grid-template-columns:1fr}.ball{width:30px;height:30px}}
</style>
</head>
<body>
<header>
<h1>QUANT V12.1 · 开奖数据分析中心</h1>
<div class="sub">纯单文件版 · 自动同步 + JSON导入 + 本地保存</div>
</header>
<main>

<section class="card">
<h2>数据中心</h2>
<div class="row">
<div class="stat"><small>最新期号</small><strong id="issue">等待数据</strong></div>
<div class="stat"><small>开奖日期</small><strong id="date">--</strong></div>
<div class="stat"><small>历史期数</small><strong id="total">0</strong></div>
</div>
<button onclick="syncData()">立即同步</button>
<button class="secondary" onclick="document.getElementById('importBox').scrollIntoView({behavior:'smooth'})">手动导入</button>
<div class="status" id="connection">等待连接数据源</div>
</section>

<section class="card" id="importBox">
<h2>手动导入开奖 JSON</h2>
<div class="status">在开奖接口页面复制 JSON 全文，粘贴到下面。支持 {"data":[...]} 格式。导入后会自动更新预测。</div>
<textarea id="jsonInput" placeholder='把接口返回的JSON粘贴到这里，例如：{"data":[{"date":"2026-12-18","issue":"2026352","numbers":[31,2,23,12,44,17],"special":16,"special_zodiac":"兔","zodiacs":["..."]}]}'></textarea>
<button onclick="importJSON()">解析并导入</button>
<button class="secondary" onclick="document.getElementById('jsonInput').value=''">清空</button>
<div class="status" id="importStatus"></div>
</section>

<section class="card">
<h2>最新开奖结果</h2>
<div id="latest">尚未导入数据</div>
<div class="status" id="latestDetail"></div>
</section>

<section class="card">
<h2>下期号码预测</h2>
<div class="status">独立统计平码与特码，按照历史频率、近期表现和遗漏构建综合评分。</div>
<div class="grid">
<div>
<h3>下期平码 3码</h3><div id="p3"></div>
<h3>下期平码 6码</h3><div id="p6"></div>
<h3>下期平码 10码</h3><div id="p10"></div>
</div>
<div>
<h3>下期特码 3码</h3><div id="s3"></div>
<h3>下期特码 6码</h3><div id="s6"></div>
<h3>下期特码 10码</h3><div id="s10"></div>
</div>
</div>
</section>

<section class="card">
<h2>下期生肖预测</h2>
<div class="grid">
<div>
<h3>平码生肖 TOP 3</h3><div id="pz3"></div>
<h3>平码生肖 TOP 6</h3><div id="pz6"></div>
</div>
<div>
<h3>特码生肖 TOP 3</h3><div id="sz3"></div>
<h3>特码生肖 TOP 6</h3><div id="sz6"></div>
</div>
</div>
<div class="status">只使用真实开奖记录提供的生肖字段。没有生肖资料时不进行猜测。</div>
</section>

<section class="card">
<h2>49号码冷热及遗漏统计</h2>
<div class="tablewrap"><table>
<thead><tr><th>号码</th><th>平码次数</th><th>平码遗漏</th><th>特码次数</th><th>特码遗漏</th></tr></thead>
<tbody id="numberStats"></tbody>
</table></div>
</section>

<section class="card">
<h2>波色 / 大小 / 单双</h2>
<div class="grid">
<div><h3>平码</h3><div id="pAttrs"></div></div>
<div><h3>特码</h3><div id="sAttrs"></div></div>
</div>
<div class="status">大小口径：01–24为小，25–49为大。波色采用数据源每期提供的字段；没有字段时不伪造波色统计。</div>
</section>

<section class="card">
<h2>近期走势图</h2>
<div class="tablewrap"><table>
<thead><tr><th>期号</th><th>日期</th><th>平码</th><th>特码</th><th>特码生肖</th></tr></thead>
<tbody id="trend"></tbody>
</table></div>
</section>

<section class="card">
<h2>历史开奖记录</h2>
<input id="search" placeholder="输入期号搜索，例如 2026352" oninput="searchHistory()">
<div class="tablewrap" style="margin-top:10px"><table>
<thead><tr><th>期号</th><th>日期</th><th>平码</th><th>特码</th></tr></thead>
<tbody id="history"></tbody>
</table></div>
<div class="status" id="historyCount"></div>
</section>

<section class="card">
<h2>运行日志</h2>
<div class="log" id="logs">系统启动</div>
</section>

<footer>QUANT V12.1 · 历史统计研究工具 · 不保证未来开奖结果</footer>
</main>

<script>
"use strict";
const API="https://1386668.com/api/public/history?limit=50";
const STORAGE="quant_v121_records";
let records=[];
let logs=[];

function log(s){
 logs.unshift(new Date().toLocaleTimeString()+" "+s);
 document.getElementById("logs").innerHTML=logs.slice(0,60).map(x=>esc(x)).join("<br>");
}
function esc(v){
 return String(v??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function num(v){
 const n=Number(v);
 return Number.isInteger(n)&&n>=1&&n<=49?n:null;
}
function arr(v){
 if(Array.isArray(v))return v;
 if(v==null)return [];
 return String(v).split(/[,\s，、|/]+/).filter(Boolean);
}
function first(o,keys){
 for(const k of keys)if(o[k]!==undefined&&o[k]!==null&&o[k]!=="")return o[k];
 return null;
}
function zodiac(v){
 if(!v)return "";
 let s=String(v).replace(/生肖/g,"").trim();
 const map={"龍":"龙","馬":"马","雞":"鸡","豬":"猪"};
 s=map[s]||s;
 return ["鼠","牛","虎","兔","龙","蛇","马","羊","猴","鸡","狗","猪"].includes(s)?s:"";
}
function wave(v){
 const s=String(v??"").toLowerCase();
 if(s.includes("red")||s.includes("红"))return "红";
 if(s.includes("blue")||s.includes("蓝"))return "蓝";
 if(s.includes("green")||s.includes("绿"))return "绿";
 return "";
}
function normalize(o){
 if(!o||typeof o!=="object")return null;
 const issue=first(o,["issue","expect","期号","期數","期数"]);
 const date=first(o,["date","openTime","开奖日期","日期"]);
 const raw=first(o,["numbers","平码","平碼","正码","正碼"]);
 const main=arr(raw).map(num);
 const special=num(first(o,["special","特码","特碼","特别号"]));
 if(main.length!==6||main.some(x=>x===null)||!special)return null;
 if(new Set([...main,special]).size!==7)return null;
 const zs=arr(first(o,["zodiacs","zodiac","平码生肖","平碼生肖"])).map(zodiac);
 const rawWaves=arr(first(o,["waves","wave","波色"])).map(wave);
 return {
  issue:String(issue??"").trim(),
  date:String(date??"").slice(0,10),
  numbers:main,
  special,
  specialZodiac:zodiac(first(o,["special_zodiac","specialZodiac","特码生肖","特碼生肖"])),
  zodiacs:zs.length===6?zs:[],
  waves:rawWaves
 };
}
function parsePayload(json){
 let data=json;
 if(typeof data==="string")data=JSON.parse(data);
 if(data&&data.data&&Array.isArray(data.data))data=data.data;
 else if(data&&data.result&&Array.isArray(data.result))data=data.result;
 else if(data&&data.records&&Array.isArray(data.records))data=data.records;
 if(!Array.isArray(data))throw Error("未找到开奖数组 data");
 const out=data.map(normalize).filter(Boolean);
 if(!out.length)throw Error("没有识别到有效开奖记录，请提供完整JSON");
 return out;
}
function merge(list){
 const map=new Map(records.map(r=>[r.issue,r]));
 list.forEach(r=>{if(r.issue)map.set(r.issue,r)});
 records=[...map.values()].sort((a,b)=>Number(a.issue)-Number(b.issue));
 save();
 render();
}
function save(){
 try{localStorage.setItem(STORAGE,JSON.stringify(records))}catch(e){log("本地保存失败："+e.message)}
}
function importJSON(){
 const box=document.getElementById("jsonInput");
 try{
  const data=parsePayload(box.value);
  merge(data);
  document.getElementById("importStatus").innerHTML='<span class="good">导入成功：'+data.length+'条记录。最新期号 '+esc(records.at(-1).issue)+'</span>';
  document.getElementById("connection").innerHTML='<span class="good">数据已通过手动导入更新</span>';
  log("手动导入成功："+data.length+"期");
 }catch(e){
  document.getElementById("importStatus").innerHTML='<span class="bad">导入失败：'+esc(e.message)+'</span>';
  log("JSON导入失败："+e.message);
 }
}
async function syncData(){
 const el=document.getElementById("connection");
 el.textContent="正在连接公开接口...";
 log("开始自动同步");
 try{
  const response=await fetch(API,{cache:"no-store"});
  if(!response.ok)throw Error("HTTP "+response.status);
  const json=await response.json();
  const data=parsePayload(json);
  merge(data);
  el.innerHTML='<span class="good">自动同步成功 · '+data.length+'期</span>';
  log("自动同步成功");
 }catch(e){
  el.innerHTML='<span class="bad">自动同步失败：'+esc(e.message)+'。可以使用下方JSON手动导入。</span>';
  log("自动同步失败："+e.message);
 }
}
function red(n){return [1,2,7,8,12,13,18,19,23,24,29,30,34,35,40,45,46].includes(n)}
function blue(n){return [3,4,9,10,14,15,20,25,26,31,36,37,41,42,47,48].includes(n)}
function cls(n){return red(n)?"red":blue(n)?"blue":"green"}
function ball(n,special=false){
 return `<span class="ball ${special?"special":cls(n)}">${String(n).padStart(2,"0")}</span>`;
}
function renderLatest(){
 if(!records.length)return;
 const r=records.at(-1);
 document.getElementById("issue").textContent=r.issue||"--";
 document.getElementById("date").textContent=r.date||"--";
 document.getElementById("total").textContent=records.length;
 document.getElementById("latest").innerHTML=r.numbers.map(n=>ball(n)).join("")+" + "+ball(r.special,true);
 document.getElementById("latestDetail").textContent="特码生肖："+(r.specialZodiac||"数据未提供");
}
function scoreNumbers(type){
 const f=Array(50).fill(0),last=Array(50).fill(-1),recent=Array(50).fill(0);
 records.forEach((r,i)=>{
  const nums=type==="p"?r.numbers:[r.special];
  nums.forEach(n=>{f[n]++;last[n]=i});
 });
 records.slice(-30).forEach(r=>{
  const nums=type==="p"?r.numbers:[r.special];
  nums.forEach(n=>recent[n]++);
 });
 return Array.from({length:49},(_,i)=>{
  const n=i+1,gap=last[n]<0?records.length:records.length-1-last[n];
  const frequency=f[n]/Math.max(records.length,1);
  const recentRate=recent[n]/Math.max(Math.min(30,records.length),1);
  const score=frequency*.5+recentRate*.3+Math.min(gap,30)/30*.2;
  return {n,f:f[n],gap,score};
 }).sort((a,b)=>b.score-a.score);
}
function picks(type,id,count){
 const a=scoreNumbers(type).slice(0,count);
 document.getElementById(id).innerHTML=a.map(x=>
 `<span class="pick"><b>${String(x.n).padStart(2,"0")}</b><small>出现${x.f}次</small><small>遗漏${x.gap}期</small></span>`
 ).join("");
}
const zodiacNames=["鼠","牛","虎","兔","龙","蛇","马","羊","猴","鸡","狗","猪"];
function scoreZodiac(type){
 const f=Object.fromEntries(zodiacNames.map(z=>[z,0]));
 const last=Object.fromEntries(zodiacNames.map(z=>[z,-1]));
 records.forEach((r,i)=>{
  const zs=type==="p"?r.zodiacs:(r.specialZodiac?[r.specialZodiac]:[]);
  zs.forEach(z=>{if(f[z]!==undefined){f[z]++;last[z]=i}});
 });
 return zodiacNames.map(z=>({z,f:f[z],gap:last[z]<0?records.length:records.length-1-last[z]}))
 .filter(x=>x.f>0).sort((a,b)=>b.f-a.f);
}
function zodiacPicks(type,id,count){
 const a=scoreZodiac(type).slice(0,count);
 document.getElementById(id).innerHTML=a.length?a.map(x=>
 `<span class="zodiac">${x.z} · ${x.f}次 · 遗漏${x.gap}期</span>`
 ).join(""):"<span class='status'>生肖资料不足</span>";
}
function renderNumbers(){
 let html="";
 for(let n=1;n<=49;n++){
  const p=scoreNumbers("p").find(x=>x.n===n);
  const s=scoreNumbers("s").find(x=>x.n===n);
  html+=`<tr><td>${String(n).padStart(2,"0")}</td><td>${p.f}</td><td>${p.gap}</td><td>${s.f}</td><td>${s.gap}</td></tr>`;
 }
 document.getElementById("numberStats").innerHTML=html;
}
function attrStats(type){
 const nums=[];
 records.forEach(r=>nums.push(...(type==="p"?r.numbers:[r.special])));
 const o={red:0,blue:0,green:0,big:0,small:0,odd:0,even:0};
 nums.forEach(n=>{
  if(red(n))o.red++;else if(blue(n))o.blue++;else o.green++;
  if(n>=25)o.big++;else o.small++;
  if(n%2)o.odd++;else o.even++;
 });
 return o;
}
function renderAttrs(){
 ["p","s"].forEach(t=>{
  const o=attrStats(t);
  const waves=records.reduce((a,r)=>{
   const ws=t==="p"?r.waves.slice(0,6):r.waves.slice(6,7);
   ws.forEach(w=>{if(w==="红")a.red++;if(w==="蓝")a.blue++;if(w==="绿")a.green++});
   return a;
  },{red:0,blue:0,green:0});
  const waveText=(waves.red+waves.blue+waves.green)>0?
   `数据源波色：红 ${waves.red} · 蓝 ${waves.blue} · 绿 ${waves.green}`:
   `号码波色参考：红 ${o.red} · 蓝 ${o.blue} · 绿 ${o.green}`;
  document.getElementById(t==="p"?"pAttrs":"sAttrs").innerHTML=
  `<div class="status">${waveText}</div>
   <div class="status">大 ${o.big} · 小 ${o.small}</div>
   <div class="status">单 ${o.odd} · 双 ${o.even}</div>`;
 });
}
function renderHistory(){
 const q=document.getElementById("search").value.trim();
 const list=records.filter(r=>!q||r.issue.includes(q));
 document.getElementById("history").innerHTML=list.slice().reverse().map(r=>
 `<tr><td>${esc(r.issue)}</td><td>${esc(r.date)}</td><td>${r.numbers.map(n=>ball(n)).join("")}</td><td>${ball(r.special,true)}</td></tr>`
 ).join("");
 document.getElementById("historyCount").textContent="显示 "+list.length+" / "+records.length+" 期";
}
function searchHistory(){renderHistory()}
function renderTrend(){
 document.getElementById("trend").innerHTML=records.slice(-30).reverse().map(r=>
 `<tr><td>${esc(r.issue)}</td><td>${esc(r.date)}</td><td>${r.numbers.map(n=>ball(n)).join("")}</td><td>${ball(r.special,true)}</td><td>${esc(r.specialZodiac||"--")}</td></tr>`
 ).join("");
}
function render(){
 if(!records.length)return;
 renderLatest();
 picks("p","p3",3);picks("p","p6",6);picks("p","p10",10);
 picks("s","s3",3);picks("s","s6",6);picks("s","s10",10);
 zodiacPicks("p","pz3",3);zodiacPicks("p","pz6",6);
 zodiacPicks("s","sz3",3);zodiacPicks("s","sz6",6);
 renderNumbers();renderAttrs();renderTrend();renderHistory();
}
function restore(){
 try{
  const old=JSON.parse(localStorage.getItem(STORAGE)||"[]");
  if(Array.isArray(old)&&old.length){
   records=old.map(normalize).filter(Boolean).sort((a,b)=>Number(a.issue)-Number(b.issue));
   render();
   log("已恢复本地历史记录："+records.length+"期");
  }
 }catch(e){log("本地历史恢复失败")}
}
restore();
syncData();
setInterval(syncData,5*60*1000);
window.addEventListener("online",syncData);
</script>
</body>
</html>
