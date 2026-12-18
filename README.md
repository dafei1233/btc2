
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V12.0 开奖数据分析中心</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#05080e;color:#f1f5f9;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{padding:18px 14px;background:#0b1220;border-bottom:1px solid #263449}
h1{font-size:21px;margin:0;color:#f8fafc}
.sub{font-size:12px;color:#a9bad0;margin-top:7px}
main{max-width:1100px;margin:auto;padding:12px}
.card{background:#101a29;border:1px solid #26364c;border-radius:12px;padding:14px;margin-bottom:12px}
h2{font-size:16px;margin:0 0 12px;color:#facc15}
h3{font-size:14px;margin:12px 0 8px;color:#cbd5e1}
.row{display:flex;gap:8px;flex-wrap:wrap}
.stat{flex:1;min-width:105px;background:#0a1220;border-radius:9px;padding:10px}
.stat small{display:block;color:#a9bad0;font-size:11px}
.stat strong{display:block;font-size:19px;margin-top:6px;color:#fff}
button{border:0;border-radius:8px;background:#2563eb;color:white;padding:10px 15px;font-weight:bold}
button:active{opacity:.7}
button.secondary{background:#334155}
.status{font-size:12px;color:#94a3b8;line-height:1.7;word-break:break-all}
.good{color:#4ade80}.bad{color:#fb7185}.gold{color:#facc15}
.ball{display:inline-flex;align-items:center;justify-content:center;width:35px;height:35px;border-radius:50%;font-weight:bold;margin:3px;color:#fff;background:#334155}
.red{background:#dc3545}.blue{background:#2563eb}.green{background:#159447}
.special{background:#b8860b;color:#fff}
.zodiac{display:inline-block;background:#25364d;border:1px solid #3b526e;padding:7px 10px;border-radius:7px;margin:3px;font-size:13px}
.pick{display:inline-block;background:#0a1220;border:1px solid #354861;border-radius:8px;padding:9px;margin:3px;text-align:center;min-width:55px}
.pick b{font-size:19px;display:block;color:#facc15}
.pick small{font-size:10px;color:#a9bad0}
table{width:100%;border-collapse:collapse;font-size:12px}
th,td{padding:9px 5px;text-align:center;border-bottom:1px solid #263449}
th{color:#facc15;background:#0a1220}
td{color:#f1f5f9}
.tablewrap{overflow-x:auto;max-height:420px;overflow-y:auto}
.bar{height:7px;background:#263449;border-radius:8px;overflow:hidden;margin-top:5px}
.bar i{display:block;height:100%;background:#eab308}
.log{font-size:11px;line-height:1.8;color:#9fb1c8;max-height:150px;overflow:auto}
input{background:#080f1b;color:white;border:1px solid #354861;border-radius:7px;padding:9px;width:130px}
footer{text-align:center;color:#64748b;font-size:11px;padding:20px}
.grid2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
@media(max-width:600px){.grid2{grid-template-columns:1fr}.ball{width:31px;height:31px}}
</style>
</head>
<body>
<header>
<h1>QUANT V12.0 · 数据分析中心</h1>
<div class="sub">澳门六合彩 · 平码 / 特码独立统计 · 自动同步</div>
</header>

<main>
<section class="card">
<div class="row">
<div class="stat"><small>最新期号</small><strong id="issue">读取中</strong></div>
<div class="stat"><small>开奖日期</small><strong id="drawDate">--</strong></div>
<div class="stat"><small>历史期数</small><strong id="total">--</strong></div>
</div>
<div style="margin-top:12px">
<button onclick="loadData()">立即同步数据</button>
<button class="secondary" onclick="showAllHistory()">显示全部记录</button>
</div>
<p class="status" id="dataStatus">正在连接数据源...</p>
</section>

<section class="card">
<h2>最新期开奖结果</h2>
<div id="latestNumbers">等待数据...</div>
<div class="status" id="latestInfo"></div>
</section>

<section class="card">
<h2>下期预测 · 号码精选</h2>
<div class="status">按历史频率、近期表现及遗漏情况计算综合评分。平码与特码分别计算。</div>
<div class="grid2">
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
<h2>下期生肖分析</h2>
<div class="grid2">
<div>
<h3>平码生肖 TOP 3</h3><div id="pz3"></div>
<h3>平码生肖 TOP 6</h3><div id="pz6"></div>
</div>
<div>
<h3>特码生肖 TOP 3</h3><div id="sz3"></div>
<h3>特码生肖 TOP 6</h3><div id="sz6"></div>
</div>
</div>
<div class="status">生肖统计使用每期历史记录中的生肖字段。若数据源没有提供生肖，将显示数据不足，不会自行编造。</div>
</section>

<section class="card">
<h2>49号码综合统计</h2>
<div class="row">
<div class="stat"><small>平码统计期数</small><strong id="pCount">--</strong></div>
<div class="stat"><small>特码统计期数</small><strong id="sCount">--</strong></div>
</div>
<div class="tablewrap">
<table>
<thead><tr><th>号码</th><th>平码次数</th><th>平码遗漏</th><th>特码次数</th><th>特码遗漏</th></tr></thead>
<tbody id="numberTable"></tbody>
</table>
</div>
</section>

<section class="card">
<h2>波色 / 大小 / 单双统计</h2>
<div class="grid2">
<div>
<h3>特码波色</h3><div id="waveStats"></div>
<h3>特码大小</h3><div id="sizeStats"></div>
<h3>特码单双</h3><div id="oddStats"></div>
</div>
<div>
<h3>平码波色</h3><div id="pWaveStats"></div>
<h3>平码大小</h3><div id="pSizeStats"></div>
<h3>平码单双</h3><div id="pOddStats"></div>
</div>
</div>
</section>

<section class="card">
<h2>近期走势</h2>
<div class="tablewrap">
<table>
<thead><tr><th>期号</th><th>日期</th><th>特码</th><th>特码生肖</th><th>平码号码</th></tr></thead>
<tbody id="trendTable"></tbody>
</table>
</div>
</section>

<section class="card">
<h2>历史开奖记录</h2>
<div class="row">
<input id="searchIssue" placeholder="搜索期号">
<button onclick="searchHistory()">搜索</button>
<button class="secondary" onclick="showAllHistory()">全部</button>
</div>
<div class="tablewrap" style="margin-top:10px">
<table>
<thead><tr><th>期号</th><th>日期</th><th>平码</th><th>特码</th></tr></thead>
<tbody id="historyTable"></tbody>
</table>
</div>
<div class="status" id="historyInfo"></div>
</section>

<section class="card">
<h2>系统运行日志</h2>
<div class="log" id="logs">系统启动，等待读取数据...</div>
</section>

<section class="card">
<h2>数据源与运行状态</h2>
<div class="status" id="sourceStatus">尚未连接</div>
<div class="status">主数据源：1386668.com 全量历史 CSV</div>
<div class="status">备用数据源：1386668.com 公开历史 API、369777.cc 历史 API</div>
<div class="status">自动检查间隔：5分钟</div>
<div class="status">本页面为浏览器端程序，页面关闭后不会继续运行。</div>
</section>

<footer>QUANT V12.0 · 历史数据统计研究工具 · 不构成中奖保证</footer>
</main>

<script>
"use strict";

const SOURCES=[
 {name:"1386668 全量 CSV",url:"https://1386668.com/data/xinao-history.csv",type:"csv"},
 {name:"1386668 历史 API",url:"https://1386668.com/api/public/history?limit=50",type:"json"},
 {name:"369777 历史 API",url:"https://369777.cc/api/history-macau.json",type:"json"}
];

let records=[];
let lastSuccess=0;
let showLimit=60;
let timer=null;

function log(msg){
 const el=document.getElementById("logs");
 const t=new Date().toLocaleTimeString();
 el.innerHTML=`[${t}] ${escapeHtml(msg)}<br>`+el.innerHTML;
}
function escapeHtml(s){
 return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function cleanNumber(v){
 const n=parseInt(String(v??"").replace(/[^\d]/g,""),10);
 return Number.isInteger(n)&&n>=1&&n<=49?n:null;
}
function splitValues(v){
 if(Array.isArray(v))return v;
 if(v==null)return [];
 return String(v).split(/[,\s，、|/]+/).filter(Boolean);
}
function getFirst(obj,keys){
 for(const k of keys){
  if(obj[k]!==undefined&&obj[k]!==null&&obj[k]!=="")return obj[k];
 }
 const entries=Object.entries(obj);
 for(const k of keys){
  const found=entries.find(([key])=>key.toLowerCase().replace(/[\s_\-]/g,"").includes(k.toLowerCase().replace(/[\s_\-]/g,"")));
  if(found)return found[1];
 }
 return null;
}
function normalizeObject(o){
 if(!o||typeof o!=="object")return null;
 const issue=getFirst(o,["issue","expect","期号","期數","期数"]);
 const date=getFirst(o,["date","openTime","开奖日期","開獎日期","日期"]);
 let nums=getFirst(o,["numbers","numbers_sorted","平码","平碼","正码","正碼"]);
 let special=getFirst(o,["special","特码","特碼","特别号"]);
 if(!nums){
  const vals=[];
  for(let i=1;i<=6;i++){
   vals.push(getFirst(o,[`平码${i}`,`平碼${i}`,`number${i}`,`正码${i}`,`正碼${i}`,`n${i}`]));
  }
  if(vals.every(x=>x!==null))nums=vals;
 }
 const main=splitValues(nums).map(cleanNumber).filter(Boolean);
 const sp=cleanNumber(special);
 if(main.length!==6||!sp||new Set([...main,sp]).size!==7)return null;
 const zRaw=getFirst(o,["zodiacs","zodiac","平码生肖","平碼生肖","正码生肖"]);
 const zSpecial=getFirst(o,["special_zodiac","specialZodiac","特码生肖","特碼生肖"]);
 const waveRaw=getFirst(o,["waves","wave","波色"]);
 const zodiacs=splitValues(zRaw).map(cleanZodiac).filter(Boolean);
 const wave=cleanWave(getFirst(o,["special_wave","specialWave"]))||"";
 return {
  issue:String(issue??"").trim(),
  date:String(date??"").slice(0,10),
  numbers:main,
  special:sp,
  zodiacs:zodiacs.length===6?zodiacs:[],
  specialZodiac:cleanZodiac(zSpecial),
  waves:splitValues(waveRaw).map(cleanWave),
  specialWave:wave
 };
}
function cleanZodiac(v){
 if(!v)return null;
 const s=String(v).trim().replace(/生肖/g,"");
 const names=["鼠","牛","虎","兔","龙","龍","蛇","马","馬","羊","猴","鸡","雞","狗","猪","豬"];
 const found=names.find(x=>s.includes(x));
 if(!found)return null;
 return ({龍:"龙",馬:"马",雞:"鸡",豬:"猪"})[found]||found;
}
function cleanWave(v){
 if(!v)return "";
 const s=String(v).toLowerCase();
 if(s.includes("红")||s.includes("紅")||s.includes("red"))return "红波";
 if(s.includes("蓝")||s.includes("藍")||s.includes("blue"))return "蓝波";
 if(s.includes("绿")||s.includes("綠")||s.includes("green"))return "绿波";
 return "";
}
function parseCSV(text){
 const rows=[];
 let row=[],field="",quote=false;
 for(let i=0;i<text.length;i++){
  const c=text[i];
  if(c==='"'){
   if(quote&&text[i+1]==='"'){field+='"';i++}
   else quote=!quote;
  }else if(c===","&&!quote){row.push(field);field=""}
  else if((c==="\n"||c==="\r")&&!quote){
   if(c==="\r"&&text[i+1]==="\n")i++;
   row.push(field);field="";
   if(row.some(x=>String(x).trim()!==""))rows.push(row);
   row=[];
  }else field+=c;
 }
 if(field.length||row.length){row.push(field);rows.push(row)}
 if(rows.length<2)throw Error("CSV没有有效记录");
 const headers=rows.shift().map(x=>String(x).replace(/^\uFEFF/,"").trim());
 const out=[];
 for(const cells of rows){
  const obj={};
  headers.forEach((h,i)=>obj[h]=cells[i]??"");
  const r=normalizeObject(obj);
  if(r)out.push(r);
 }
 if(!out.length)throw Error("CSV字段无法识别或号码格式不正确");
 return out;
}
function unwrapJSON(payload){
 if(Array.isArray(payload))return payload;
 if(payload&&Array.isArray(payload.data))return payload.data;
 if(payload&&payload.data&&Array.isArray(payload.data.macau))return payload.data.macau;
 if(payload&&payload.macau&&Array.isArray(payload.macau))return payload.macau;
 if(payload&&payload.result&&Array.isArray(payload.result))return payload.result;
 return [];
}
async function fetchSource(source){
 const controller=new AbortController();
 const timeout=setTimeout(()=>controller.abort(),18000);
 try{
  const response=await fetch(source.url,{
   cache:"no-store",
   signal:controller.signal,
   headers:{"Accept":source.type==="csv"?"text/csv,text/plain":"application/json"}
  });
  if(!response.ok)throw Error("HTTP "+response.status);
  if(source.type==="csv"){
   const txt=await response.text();
   return parseCSV(txt);
  }
  const json=await response.json();
  const arr=unwrapJSON(json);
  const parsed=arr.map(normalizeObject).filter(Boolean);
  if(!parsed.length)throw Error("接口没有可识别的开奖记录");
  return parsed;
 }finally{clearTimeout(timeout)}
}
function sortRecords(arr){
 const map=new Map();
 arr.forEach(r=>{if(r.issue)map.set(r.issue,r)});
 return [...map.values()].sort((a,b)=>Number(a.issue)-Number(b.issue));
}
async function loadData(){
 const status=document.getElementById("dataStatus");
 status.textContent="正在尝试连接数据源...";
 log("开始同步开奖历史数据");
 let errors=[];
 for(const source of SOURCES){
  try{
   const data=await fetchSource(source);
   const sorted=sortRecords(data);
   if(!sorted.length)throw Error("没有有效记录");
   records=sorted;
   lastSuccess=Date.now();
   renderAll();
   status.innerHTML=`<span class="good">连接成功：${escapeHtml(source.name)}</span> · 当前读取 ${records.length} 期 · 最近期号 ${escapeHtml(records.at(-1).issue)}`;
   document.getElementById("sourceStatus").innerHTML=`<span class="good">数据读取成功</span><br>来源：${escapeHtml(source.name)}<br>最近成功同步：${new Date(lastSuccess).toLocaleString()}<br>记录数量：${records.length}`;
   log(`同步成功：${source.name}，读取 ${records.length} 期`);
   return;
  }catch(e){
   errors.push(source.name+": "+e.message);
   log(`${source.name} 读取失败：${e.message}`);
  }
 }
 status.innerHTML='<span class="bad">同步失败：所有数据源均无法读取。请检查网络或数据源跨域权限。</span>';
 document.getElementById("sourceStatus").innerHTML='<span class="bad">连接失败</span><br>'+errors.map(escapeHtml).join("<br>");
 log("本次同步失败，没有用旧数据冒充最新数据");
}
function colorClass(n){
 const red=[1,2,7,8,12,13,18,19,23,24,29,30,34,35,40,45,46];
 const blue=[3,4,9,10,14,15,20,25,26,31,36,37,41,42,47,48];
 return red.includes(n)?"red":blue.includes(n)?"blue":"green";
}
function ball(n,sp=false){
 return `<span class="ball ${sp?"special":colorClass(n)}">${String(n).padStart(2,"0")}</span>`;
}
function renderLatest(){
 const r=records.at(-1);
 if(!r)return;
 document.getElementById("issue").textContent=r.issue||"--";
 document.getElementById("drawDate").textContent=r.date||"--";
 document.getElementById("total").textContent=records.length;
 document.getElementById("latestNumbers").innerHTML=
 r.numbers.map(n=>ball(n)).join("")+' <span style="color:#facc15;font-weight:bold">＋ 特码</span> '+ball(r.special,true);
 document.getElementById("latestInfo").textContent=
 `平码：${r.numbers.map(n=>String(n).padStart(2,"0")).join(" ")} · 特码生肖：${r.specialZodiac||"数据源未提供"}`;
}
function countStats(type){
 const freq=Array(50).fill(0);
 const last=Array(50).fill(-1);
 records.forEach((r,i)=>{
  const nums=type==="p"?r.numbers:[r.special];
  nums.forEach(n=>{freq[n]++;last[n]=i});
 });
 const total=records.length;
 return Array.from({length:49},(_,i)=>{
  const n=i+1,gap=last[n]<0?total:total-1-last[n];
  const recent=records.slice(-30).reduce((sum,r)=>sum+(type==="p"?r.numbers.includes(n):r.special===n?1:0),0);
  const recent100=records.slice(-100).reduce((sum,r)=>sum+(type==="p"?r.numbers.includes(n):r.special===n?1:0),0);
  const score=(freq[n]/Math.max(total,1))*35+
   (recent100/Math.max(Math.min(total,100),1))*45+
   (recent/Math.max(Math.min(total,30),1))*20;
  return {n,freq:freq[n],gap,recent,recent100,score};
 });
}
function renderPicks(type,id,count){
 const arr=countStats(type).sort((a,b)=>b.score-a.score).slice(0,count);
 document.getElementById(id).innerHTML=arr.map(x=>
 `<span class="pick"><b>${String(x.n).padStart(2,"0")}</b><small>出现${x.freq}次</small><small>遗漏${x.gap}期</small></span>`
 ).join("");
}
const zodiacNames=["鼠","牛","虎","兔","龙","蛇","马","羊","猴","鸡","狗","猪"];
function zodiacStats(type){
 const freq=Object.fromEntries(zodiacNames.map(z=>[z,0]));
 const last=Object.fromEntries(zodiacNames.map(z=>[z,-1]));
 let valid=0;
 records.forEach((r,i)=>{
  const zs=type==="p"?r.zodiacs:(r.specialZodiac?[r.specialZodiac]:[]);
  if(zs.length)valid++;
  zs.forEach(z=>{if(freq[z]!==undefined){freq[z]++;last[z]=i}});
 });
 return zodiacNames.map(z=>({
  z,freq:freq[z],gap:last[z]<0?records.length:records.length-1-last[z]
 })).sort((a,b)=>b.freq-a.freq);
}
function renderZodiac(type,id,count){
 const arr=zodiacStats(type).filter(x=>x.freq>0).slice(0,count);
 document.getElementById(id).innerHTML=arr.length?
 arr.map(x=>`<span class="zodiac">${x.z} · ${x.freq}次 · 遗漏${x.gap}期</span>`).join("")
 :'<span class="status">生肖数据不足，等待数据源提供每期生肖字段。</span>';
}
function renderNumberTable(){
 const p=countStats("p"),s=countStats("s");
 document.getElementById("pCount").textContent=records.length+"期";
 document.getElementById("sCount").textContent=records.length+"期";
 document.getElementById("numberTable").innerHTML=p.map((x,i)=>{
 const y=s[i];
 return `<tr><td>${String(x.n).padStart(2,"0")}</td><td>${x.freq}</td><td>${x.gap}</td><td>${y.freq}</td><td>${y.gap}</td></tr>`;
 }).join("");
}
function calcAttrs(nums){
 const out={red:0,blue:0,green:0,big:0,small:0,odd:0,even:0};
 nums.forEach(n=>{
  const c=colorClass(n);
  if(c==="red")out.red++;
  if(c==="blue")out.blue++;
  if(c==="green")out.green++;
  if(n>=25)out.big++;else out.small++;
  if(n%2)out.odd++;else out.even++;
 });
 return out;
}
function statsHTML(o){
 return `<div class="status">红波 ${o.red} · 蓝波 ${o.blue} · 绿波 ${o.green}</div>
 <div class="status">大号 ${o.big} · 小号 ${o.small}</div>
 <div class="status">单数 ${o.odd} · 双数 ${o.even}</div>`;
}
function renderAttributes(){
 const p=[],s=[];
 records.forEach(r=>{p.push(...r.numbers);s.push(r.special)});
 document.getElementById("waveStats").innerHTML=statsHTML(calcAttrs(s));
 document.getElementById("sizeStats").innerHTML=`大号：${calcAttrs(s).big} · 小号：${calcAttrs(s).small}`;
 document.getElementById("oddStats").innerHTML=`单数：${calcAttrs(s).odd} · 双数：${calcAttrs(s).even}`;
 document.getElementById("pWaveStats").innerHTML=statsHTML(calcAttrs(p));
 document.getElementById("pSizeStats").innerHTML=`大号：${calcAttrs(p).big} · 小号：${calcAttrs(p).small}`;
 document.getElementById("pOddStats").innerHTML=`单数：${calcAttrs(p).odd} · 双数：${calcAttrs(p).even}`;
}
function renderTrend(){
 document.getElementById("trendTable").innerHTML=records.slice(-30).reverse().map(r=>
 `<tr><td>${escapeHtml(r.issue)}</td><td>${escapeHtml(r.date)}</td><td>${ball(r.special,true)}</td><td>${escapeHtml(r.specialZodiac||"--")}</td><td>${r.numbers.map(n=>ball(n)).join("")}</td></tr>`
 ).join("");
}
function renderHistory(list){
 document.getElementById("historyTable").innerHTML=list.slice().reverse().map(r=>
 `<tr><td>${escapeHtml(r.issue)}</td><td>${escapeHtml(r.date)}</td><td>${r.numbers.map(n=>ball(n)).join("")}</td><td>${ball(r.special,true)}</td></tr>`
 ).join("");
 document.getElementById("historyInfo").textContent=`当前显示 ${list.length} 期 / 总记录 ${records.length} 期`;
}
function showAllHistory(){
 showLimit=records.length;
 renderHistory(records);
}
function searchHistory(){
 const q=document.getElementById("searchIssue").value.trim();
 const list=records.filter(r=>r.issue.includes(q));
 renderHistory(list);
}
function renderAll(){
 renderLatest();
 renderPicks("p","p3",3);renderPicks("p","p6",6);renderPicks("p","p10",10);
 renderPicks("s","s3",3);renderPicks("s","s6",6);renderPicks("s","s10",10);
 renderZodiac("p","pz3",3);renderZodiac("p","pz6",6);
 renderZodiac("s","sz3",3);renderZodiac("s","sz6",6);
 renderNumberTable();
 renderAttributes();
 renderTrend();
 renderHistory(records.slice(-showLimit));
}
loadData();
timer=setInterval(loadData,5*60*1000);
window.addEventListener("online",()=>{log("网络恢复，重新同步");loadData()});
</script>
</body>
</html>
