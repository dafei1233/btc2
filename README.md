
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V12.2 数据分析中心</title>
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
button{border:0;border-radius:8px;background:#2563eb;color:white;padding:10px 15px;font-weight:bold;margin:3px}
button:active{opacity:.7}
button.secondary{background:#334155}
.status{font-size:12px;color:#c1cee0;line-height:1.8;word-break:break-all}
.good{color:#4ade80}.bad{color:#fb7185}.gold{color:#facc15}
.ball{display:inline-flex;align-items:center;justify-content:center;width:35px;height:35px;border-radius:50%;font-weight:bold;margin:3px;color:#fff;background:#334155}
.red{background:#dc3545}.blue{background:#2563eb}.green{background:#159447}
.special{background:#b8860b;color:#fff}
.zodiac{display:inline-block;background:#25364d;border:1px solid #3b526e;padding:7px 10px;border-radius:7px;margin:3px;font-size:13px}
.pick{display:inline-block;background:#0a1220;border:1px solid #354861;border-radius:8px;padding:9px;margin:3px;text-align:center;min-width:55px}
.pick b{font-size:19px;display:block;color:#facc15}
.pick small{font-size:10px;color:#c1cee0;display:block}
table{width:100%;border-collapse:collapse;font-size:12px}
th,td{padding:9px 5px;text-align:center;border-bottom:1px solid #263449}
th{color:#facc15;background:#0a1220}
td{color:#f1f5f9}
.tablewrap{overflow-x:auto;max-height:420px;overflow-y:auto}
.log{font-size:11px;line-height:1.8;color:#c1cee0;max-height:150px;overflow:auto}
input,textarea{background:#080f1b;color:white;border:1px solid #354861;border-radius:7px;padding:10px;width:100%;margin:5px 0}
textarea{min-height:130px;font-size:12px;line-height:1.5}
footer{text-align:center;color:#94a3b8;font-size:11px;padding:20px}
.grid2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
@media(max-width:600px){.grid2{grid-template-columns:1fr}.ball{width:31px;height:31px}}
</style>
</head>
<body>
<header>
<h1>QUANT V12.2 · 数据分析中心</h1>
<div class="sub">澳门六合彩 · 最近100期 · 多数据源合并 · 本地保存</div>
</header>
<main>

<section class="card">
<div class="row">
<div class="stat"><small>最新期号</small><strong id="issue">读取中</strong></div>
<div class="stat"><small>开奖日期</small><strong id="drawDate">--</strong></div>
<div class="stat"><small>有效历史期数</small><strong id="total">--</strong></div>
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
<h2>手动 JSON 导入</h2>
<div class="status">如果自动同步失败，可以把开奖接口完整 JSON 粘贴到这里。导入后会与现有记录合并、去重，并保存最近100期。</div>
<textarea id="jsonInput" placeholder="把完整的开奖 JSON 粘贴到这里"></textarea>
<button onclick="importJSON()">解析并导入</button>
<button class="secondary" onclick="document.getElementById('jsonInput').value=''">清空输入框</button>
<p class="status" id="importStatus">等待手动导入</p>
</section>

<section class="card">
<h2>下期预测 · 号码精选</h2>
<div class="status">按历史频率、近期表现及遗漏情况计算综合评分。平码与特码分别计算。仅供历史数据研究。</div>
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
<div class="status">优先使用每期实际开奖生肖字段，不自行推算缺失生肖。</div>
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
<div style="flex:1;min-width:130px"><input id="searchIssue" placeholder="搜索期号"></div>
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
<div class="log" id="logs">系统启动，等待数据...</div>
</section>

<section class="card">
<h2>数据源与运行状态</h2>
<div class="status" id="sourceStatus">尚未连接</div>
<div class="status">主数据源：1386668 公开历史 API</div>
<div class="status">备用数据源：369777 澳门历史 JSON</div>
<div class="status">历史数据源：GitHub 澳门历史 JSON</div>
<div class="status">自动检查间隔：5分钟</div>
<div class="status">本地保存：最近100期</div>
<div class="status">本页面关闭后不会继续运行。</div>
</section>

<footer>QUANT V12.2 · 数据来源需自行核对 · 仅供历史统计研究，不构成中奖保证</footer>
</main>

<script>
"use strict";

const SOURCES=[
 {name:"1386668 最新开奖 API",url:"https://1386668.com/api/public/history?limit=50",priority:3},
 {name:"369777 澳门历史 API",url:"https://369777.cc/api/history-macau.json",priority:2},
 {name:"GitHub 澳门历史数据",url:"https://raw.githubusercontent.com/marksixdata/marksix-draws-dataset/main/data/macau.json",priority:1}
];

const STORAGE_KEY="QUANT_V122_MACAU_HISTORY";
let records=[];
let showLimit=100;
let lastSuccess=0;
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
 const n=Number(String(v??"").replace(/[^\d]/g,""));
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
function normalizeObject(o){
 if(!o||typeof o!=="object")return null;
 const issue=getFirst(o,["issue","expect","期号","期數","期数"]);
 const date=getFirst(o,["date","openTime","开奖日期","開獎日期","日期"]);
 let nums=getFirst(o,["numbers","numbers_sorted","平码","平碼","正码","正碼"]);
 let special=getFirst(o,["special","特码","特碼","特别号"]);
 if(!nums){
  const vals=[];
  for(let i=1;i<=6;i++)vals.push(getFirst(o,[`n${i}`,`number${i}`,`平码${i}`,`平碼${i}`,`正码${i}`,`正碼${i}`]));
  if(vals.every(x=>x!==null))nums=vals;
 }
 const main=splitValues(nums).map(cleanNumber);
 const sp=cleanNumber(special);
 if(main.length!==6||main.some(n=>!n)||!sp||new Set([...main,sp]).size!==7)return null;

 let zRaw=getFirst(o,["zodiacs","zodiac","平码生肖","平碼生肖","正码生肖"]);
 let zSpecial=getFirst(o,["special_zodiac","specialZodiac","特码生肖","特碼生肖","z_special"]);
 let zodiacs=splitValues(zRaw).map(cleanZodiac).filter(Boolean);
 if(zodiacs.length===7&&!zSpecial)zSpecial=zodiacs[6];
 if(zodiacs.length===7)zodiacs=zodiacs.slice(0,6);

 let waveRaw=getFirst(o,["waves","wave","波色"]);
 let waves=splitValues(waveRaw).map(cleanWave);
 let specialWave=cleanWave(getFirst(o,["special_wave","specialWave","w_special"]));
 if(waves.length===7&&!specialWave)specialWave=waves[6];
 if(waves.length===7)waves=waves.slice(0,6);

 return {
  issue:String(issue??"").trim(),
  date:String(date??"").slice(0,10),
  numbers:main,
  special:sp,
  zodiacs:zodiacs.length===6?zodiacs:[],
  specialZodiac:cleanZodiac(zSpecial),
  waves:waves.length===6?waves:[],
  specialWave:specialWave
 };
}
function unwrapJSON(p){
 if(Array.isArray(p))return p;
 if(p&&Array.isArray(p.data))return p.data;
 if(p&&p.data&&Array.isArray(p.data.macau))return p.data.macau;
 if(p&&Array.isArray(p.records))return p.records;
 if(p&&Array.isArray(p.result))return p.result;
 if(p&&Array.isArray(p.macau))return p.macau;
 return [];
}
function sortRecords(arr){
 const map=new Map();
 arr.forEach(r=>{
  if(!r||!r.issue)return;
  const old=map.get(r.issue);
  if(!old||((r._priority||0)>=(old._priority||0))){
   map.set(r.issue,r);
  }else{
   if(!old.zodiacs.length&&r.zodiacs.length)old.zodiacs=r.zodiacs;
   if(!old.specialZodiac&&r.specialZodiac)old.specialZodiac=r.specialZodiac;
   if(!old.waves.length&&r.waves.length)old.waves=r.waves;
   if(!old.specialWave&&r.specialWave)old.specialWave=r.specialWave;
  }
 });
 return [...map.values()].sort((a,b)=>String(a.issue).localeCompare(String(b.issue)));
}
function saveLocal(){
 try{
  const clean=records.slice(-100).map(r=>{
   const x={...r};delete x._priority;return x;
  });
  localStorage.setItem(STORAGE_KEY,JSON.stringify(clean));
  return true;
 }catch(e){
  log("本地保存失败："+e.message);
  return false;
 }
}
function loadLocal(){
 try{
  const raw=localStorage.getItem(STORAGE_KEY);
  if(!raw)return false;
  const arr=JSON.parse(raw);
  if(!Array.isArray(arr))return false;
  records=sortRecords(arr.map(normalizeObject).filter(Boolean)).slice(-100);
  if(records.length){
   renderAll();
   log("已恢复本地保存的 "+records.length+" 期记录");
   return true;
  }
 }catch(e){log("本地历史读取失败："+e.message)}
 return false;
}
async function fetchSource(source){
 const controller=new AbortController();
 const timeout=setTimeout(()=>controller.abort(),25000);
 try{
  const res=await fetch(source.url,{cache:"no-store",signal:controller.signal,headers:{"Accept":"application/json"}});
  if(!res.ok)throw Error("HTTP "+res.status);
  const json=await res.json();
  const arr=unwrapJSON(json);
  const parsed=arr.map(normalizeObject).filter(Boolean).map(r=>({...r,_priority:source.priority}));
  if(!parsed.length)throw Error("没有识别到有效开奖记录");
  return parsed;
 }finally{clearTimeout(timeout)}
}
function mergeData(arr){
 const merged=sortRecords([...records,...arr]).slice(-100);
 records=merged;
 saveLocal();
 renderAll();
}
async function loadData(){
 const status=document.getElementById("dataStatus");
 status.textContent="正在同时尝试多个数据源...";
 log("开始多数据源同步");
 const results=await Promise.allSettled(SOURCES.map(fetchSource));
 let all=[];
 let success=[];
 results.forEach((result,i)=>{
  if(result.status==="fulfilled"){
   all.push(...result.value);
   success.push(`${SOURCES[i].name}：${result.value.length}期`);
   log(`${SOURCES[i].name}读取成功：${result.value.length}期`);
  }else{
   log(`${SOURCES[i].name}读取失败：${result.reason?.message||"网络错误"}`);
  }
 });
 if(all.length){
  mergeData(all);
  lastSuccess=Date.now();
  status.innerHTML=`<span class="good">同步成功</span> · 合并后 ${records.length} 期 · 最新期号 ${escapeHtml(records.at(-1).issue)}`;
  document.getElementById("sourceStatus").innerHTML=
   `<span class="good">数据同步完成</span><br>${success.map(escapeHtml).join("<br>")}<br>本地保存：${records.length}期<br>最近同步：${new Date(lastSuccess).toLocaleString()}`;
  log("多源合并完成，去重后保存最近 "+records.length+" 期");
 }else{
  status.innerHTML='<span class="bad">自动同步失败，已保留本地数据。可使用下面的手动 JSON 导入。</span>';
  document.getElementById("sourceStatus").innerHTML='<span class="bad">自动数据源暂时无法连接</span><br>本地记录：'+records.length+"期";
  log("本次同步失败，没有用旧数据冒充最新数据");
 }
}
function importJSON(){
 const box=document.getElementById("jsonInput");
 const out=document.getElementById("importStatus");
 try{
  const json=JSON.parse(box.value.trim());
  const arr=unwrapJSON(json);
  const parsed=arr.map(normalizeObject).filter(Boolean).map(r=>({...r,_priority:4}));
  if(!parsed.length)throw Error("没有识别到有效开奖记录，请确认 JSON 完整");
  mergeData(parsed);
  out.innerHTML=`<span class="good">导入成功：识别 ${parsed.length} 期，合并去重后共 ${records.length} 期。</span>`;
  log("手动导入成功："+parsed.length+"期");
 }catch(e){
  out.innerHTML=`<span class="bad">导入失败：${escapeHtml(e.message)}</span>`;
  log("JSON导入失败："+e.message);
 }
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
 const freq=Array(50).fill(0),last=Array(50).fill(-1);
 records.forEach((r,i)=>{
  (type==="p"?r.numbers:[r.special]).forEach(n=>{freq[n]++;last[n]=i});
 });
 const total=records.length;
 return Array.from({length:49},(_,i)=>{
  const n=i+1,gap=last[n]<0?total:total-1-last[n];
  const recent=records.slice(-30).reduce((sum,r)=>sum+(type==="p"?(r.numbers.includes(n)?1:0):(r.special===n?1:0)),0);
  const recent100=freq[n];
  const score=(freq[n]/Math.max(total,1))*35+
   (recent100/Math.max(Math.min(total,100),1))*45+
   (recent/Math.max(Math.min(total,30),1))*20;
  return {n,freq:freq[n],gap,recent,score};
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
 records.forEach((r,i)=>{
  const zs=type==="p"?r.zodiacs:(r.specialZodiac?[r.specialZodiac]:[]);
  zs.forEach(z=>{if(freq[z]!==undefined){freq[z]++;last[z]=i}});
 });
 return zodiacNames.map(z=>({z,freq:freq[z],gap:last[z]<0?records.length:records.length-1-last[z]}))
 .sort((a,b)=>b.freq-a.freq);
}
function renderZodiac(type,id,count){
 const arr=zodiacStats(type).filter(x=>x.freq>0).slice(0,count);
 document.getElementById(id).innerHTML=arr.length?
 arr.map(x=>`<span class="zodiac">${x.z} · ${x.freq}次 · 遗漏${x.gap}期</span>`).join("")
 :'<span class="status">生肖数据不足</span>';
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
function attrStats(type){
 const out={red:0,blue:0,green:0,big:0,small:0,odd:0,even:0,waveKnown:0,total:0};
 records.forEach(r=>{
  const nums=type==="p"?r.numbers:[r.special];
  const waves=type==="p"?r.waves:[r.specialWave];
  nums.forEach((n,i)=>{
   out.total++;
   const w=cleanWave(waves[i]);
   if(w==="红波"){out.red++;out.waveKnown++}
   if(w==="蓝波"){out.blue++;out.waveKnown++}
   if(w==="绿波"){out.green++;out.waveKnown++}
   if(n>=25)out.big++;else out.small++;
   if(n%2)out.odd++;else out.even++;
  });
 });
 return out;
}
function renderAttributes(){
 const p=attrStats("p"),s=attrStats("s");
 function waveText(o){
  return o.waveKnown?`红波 ${o.red} · 蓝波 ${o.blue} · 绿波 ${o.green} · 已知波色 ${o.waveKnown}/${o.total}`:"波色字段不足，暂无法统计";
 }
 function sizeText(o){return `大号 ${o.big} · 小号 ${o.small}`}
 function oddText(o){return `单数 ${o.odd} · 双数 ${o.even}`}
 document.getElementById("waveStats").textContent=waveText(s);
 document.getElementById("sizeStats").textContent=sizeText(s);
 document.getElementById("oddStats").textContent=oddText(s);
 document.getElementById("pWaveStats").textContent=waveText(p);
 document.getElementById("pSizeStats").textContent=sizeText(p);
 document.getElementById("pOddStats").textContent=oddText(p);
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
 document.getElementById("historyInfo").textContent=`当前显示 ${list.length} 期 / 本地记录 ${records.length} 期`;
}
function showAllHistory(){
 showLimit=100;
 renderHistory(records.slice(-100));
}
function searchHistory(){
 const q=document.getElementById("searchIssue").value.trim();
 renderHistory(records.filter(r=>r.issue.includes(q)));
}
function renderAll(){
 if(!records.length)return;
 renderLatest();
 renderPicks("p","p3",3);renderPicks("p","p6",6);renderPicks("p","p10",10);
 renderPicks("s","s3",3);renderPicks("s","s6",6);renderPicks("s","s10",10);
 renderZodiac("p","pz3",3);renderZodiac("p","pz6",6);
 renderZodiac("s","sz3",3);renderZodiac("s","sz6",6);
 renderNumberTable();
 renderAttributes();
 renderTrend();
 renderHistory(records.slice(-100));
}
loadLocal();
loadData();
timer=setInterval(loadData,5*60*1000);
window.addEventListener("online",()=>{log("网络恢复，重新同步");loadData()});
</script>
</body>
</html>
