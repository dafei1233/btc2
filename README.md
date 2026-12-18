湾角赌神
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V10.1</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#000;color:#fff;font-family:Arial,"Microsoft YaHei",sans-serif;padding:13px}
header{padding:12px 2px 17px;border-bottom:1px solid #292929;margin-bottom:14px}
h1{font-size:25px;margin:0;letter-spacing:1px}
h2{font-size:16px;margin:0 0 13px}
h3{font-size:13px;color:#ccc;margin:16px 0 9px}
.yellow{color:#ffd34e}.green{color:#22dc85}.red{color:#ff5252}
.muted{color:#aaa;font-size:12px}
.panel{background:#090909;border:1px solid #303030;border-radius:11px;padding:14px;margin-bottom:12px}
.row{display:flex;align-items:center;justify-content:space-between;gap:9px}
button,select{background:#191919;color:#fff;border:1px solid #555;border-radius:7px;padding:9px;font-size:13px}
button.primary{background:#d2a52e;color:#000;font-weight:bold;border:0}
button:disabled{opacity:.5}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.stat{background:#151515;border:1px solid #292929;border-radius:8px;padding:11px}
.stat b{display:block;font-size:20px;margin-top:7px}
.balls{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.ball{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px;color:#fff}
.rb{background:#c82f38}.bb{background:#2363c7}.gb{background:#16844d}
.gold{background:#a77d19}
.tag{display:inline-block;background:#222;border:1px solid #383838;border-radius:6px;padding:7px 9px;margin:3px;color:#eee}
.item{padding:10px 0;border-bottom:1px solid #292929}
.item:last-child{border:0}
.bar{height:6px;background:#292929;border-radius:5px;margin-top:7px;overflow:hidden}
.bar span{display:block;height:100%;background:#d2a52e}
.score{font-size:11px;color:#aaa;margin-top:5px}
.scroll{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:12px;white-space:nowrap;background:#090909;color:#fff}
th,td{padding:11px 7px;border-bottom:1px solid #292929;text-align:left;background:#090909}
th{color:#ddd;background:#151515}
.status{font-size:12px;line-height:1.9;color:#ccc;overflow-wrap:anywhere}
.note{font-size:11px;color:#999;line-height:1.8;margin-top:10px}
canvas{width:100%;height:180px}
footer{text-align:center;color:#777;font-size:11px;padding:16px}
</style>
</head>
<body>

<header>
 <div class="row">
  <div>
   <h1>QUANT <span class="yellow">V10.1</span></h1>
   <div class="muted" style="margin-top:6px">MACAU MARK SIX ANALYSIS SYSTEM</div>
  </div>
  <span class="tag">PRIVATE</span>
 </div>
</header>

<div class="panel">
 <div class="row">
  <h2>开奖数据中心</h2>
  <button class="primary" id="refresh" onclick="loadData()">立即更新</button>
 </div>
 <div class="status" id="status">正在连接数据源...</div>
 <div class="item row"><span class="muted">最新期号</span><b class="yellow" id="issue">--</b></div>
 <div class="item row"><span class="muted">开奖日期</span><b id="date">--</b></div>
 <div class="item row"><span class="muted">历史期数</span><b id="total">--</b></div>
 <div class="item row"><span class="muted">数据更新时间</span><b id="updateTime">--</b></div>
 <div class="note" id="freshNote">数据以公开档案为准。</div>
</div>

<div class="panel">
 <h2>最新开奖结果</h2>
 <div class="muted">六个平码</div>
 <div class="balls" id="mainBalls">等待数据</div>
 <div class="muted">特码</div>
 <div class="balls" id="specialBall">等待数据</div>
 <div class="muted" id="latestZodiac"></div>
</div>

<div class="panel">
 <div class="row">
  <h2>统计周期</h2>
  <select id="period" onchange="renderAll()">
   <option value="50">最近50期</option>
   <option value="100" selected>最近100期</option>
   <option value="300">最近300期</option>
   <option value="all">全部历史</option>
  </select>
 </div>
 <div class="grid">
  <div class="stat"><span class="muted">统计期数</span><b id="periodCount">--</b></div>
  <div class="stat"><span class="muted">分析状态</span><b class="green" id="analysisState">等待</b></div>
 </div>
</div>

<div class="panel">
 <h2>下期特码号码分析</h2>
 <div class="muted">只统计历期特码，不混入平码</div>
 <h3>特码精选3码</h3>
 <div class="balls" id="sp3"></div>
 <div class="score" id="sp3score"></div>
 <h3>特码精选6码</h3>
 <div class="balls" id="sp6"></div>
 <div class="score" id="sp6score"></div>
 <h3>特码精选10码</h3>
 <div class="balls" id="sp10"></div>
 <div class="score" id="sp10score"></div>
</div>

<div class="panel">
 <h2>下期平码号码分析</h2>
 <div class="muted">只统计每期前六个平码</div>
 <h3>平码精选3码</h3>
 <div class="balls" id="main3"></div>
 <div class="score" id="main3score"></div>
 <h3>平码精选6码</h3>
 <div class="balls" id="main6"></div>
 <div class="score" id="main6score"></div>
 <h3>平码精选10码</h3>
 <div class="balls" id="main10"></div>
 <div class="score" id="main10score"></div>
</div>

<div class="panel">
 <h2>特码理论概率</h2>
 <div class="item row"><span>选择3码，命中特码</span><b class="green">6.12%</b></div>
 <div class="item row"><span>选择6码，命中特码</span><b class="green">12.24%</b></div>
 <div class="item row"><span>选择10码，命中特码</span><b class="green">20.41%</b></div>
 <h2 style="margin-top:18px">平码理论概率</h2>
 <div class="item row"><span>3码至少中一个平码</span><b class="green" id="mp3">--</b></div>
 <div class="item row"><span>6码至少中一个平码</span><b class="green" id="mp6">--</b></div>
 <div class="item row"><span>10码至少中一个平码</span><b class="green" id="mp10">--</b></div>
 <div class="note">假设每期从49个号码中不重复抽取6个平码和1个特码。理论概率不代表历史评分，也不代表下一期一定命中。</div>
</div>

<div class="panel">
 <h2>下期平码生肖分析</h2>
 <div class="muted">只统计六个平码对应的生肖</div>
 <h3>平码精选3肖</h3>
 <div id="mainZ3"></div>
 <h3>平码精选6肖</h3>
 <div id="mainZ6"></div>
 <div id="mainZstats"></div>
</div>

<div class="panel">
 <h2>下期特码生肖分析</h2>
 <div class="muted">只统计特码对应的生肖</div>
 <h3>特码精选3肖</h3>
 <div id="spZ3"></div>
 <h3>特码精选6肖</h3>
 <div id="spZ6"></div>
 <div id="spZstats"></div>
</div>

<div class="panel">
 <h2>49号码冷热与遗漏</h2>
 <div class="row">
  <span class="muted">号码历史数据</span>
  <select id="sort" onchange="renderNumbers()">
   <option value="score">综合评分</option>
   <option value="freq">出现次数</option>
   <option value="gap">遗漏期数</option>
   <option value="number">号码顺序</option>
  </select>
 </div>
 <div id="numberList"></div>
</div>

<div class="panel">
 <h2>波色 / 大小 / 单双统计</h2>
 <div id="distribution"></div>
</div>

<div class="panel">
 <h2>近期号码走势</h2>
 <canvas id="chart" width="700" height="220"></canvas>
 <div class="muted">最近30期平码与特码出现次数合计</div>
</div>

<div class="panel">
 <div class="row">
  <h2>历史开奖记录</h2>
  <span class="tag" id="historyCount">0期</span>
 </div>
 <div class="scroll">
  <table>
   <thead><tr><th>期号</th><th>日期</th><th>平码</th><th>特码</th></tr></thead>
   <tbody id="history"></tbody>
  </table>
 </div>
</div>

<div class="panel">
 <h2>运行日志</h2>
 <div class="status" id="logs">系统启动中...</div>
</div>

<footer>
QUANT V10.1 · 历史数据分析工具<br>
数据来源：369777开奖数据统计、marksixdata<br>
数据仅供统计研究，不构成投注建议
</footer>

<script>
const API={
 history:"https://369777.cc/api/history-macau.json",
 latest:"https://369777.cc/api/latest.json",
 backup:"https://raw.githubusercontent.com/marksixdata/marksix-draws-dataset/main/data/macau.json"
};

let allData=[];
let rows=[];
let spStats=[];
let mainStats=[];
let mainZ=[];
let spZ=[];
let logs=[];

function log(s){
 logs.unshift(new Date().toLocaleTimeString()+"  "+s);
 logs=logs.slice(0,15);
 document.getElementById("logs").innerHTML=logs.map(esc).join("<br>");
}
function esc(s){
 return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function unwrap(obj){
 if(Array.isArray(obj))return obj;
 if(obj && Array.isArray(obj.data))return obj.data;
 if(obj && Array.isArray(obj.results))return obj.results;
 if(obj && Array.isArray(obj.draws))return obj.draws;
 if(obj && obj.macau)return unwrap(obj.macau);
 if(obj && obj.Macau)return unwrap(obj.Macau);
 if(obj && obj.latest)return unwrap(obj.latest);
 if(obj && obj.issue)return [obj];
 return [];
}
function normalize(raw){
 return unwrap(raw).map(r=>{
  const nums=Array.isArray(r.numbers)?r.numbers:
   [r.n1,r.n2,r.n3,r.n4,r.n5,r.n6];
  const main=nums.map(Number).filter(n=>n>=1&&n<=49).slice(0,6);
  const special=Number(r.special);
  if(main.length!==6||special<1||special>49)return null;
  const z=Array.isArray(r.zodiac)?r.zodiac:[];
  return {
   issue:String(r.issue??r.period??"未知"),
   date:String(r.date??r.draw_date??"未知"),
   main,
   special,
   mainZ:z.slice(0,6).map(x=>String(x).replace("生肖","").trim()),
   spZ:String(z[6]??r.z_special??"").replace("生肖","").trim(),
   wave:Array.isArray(r.wave)?r.wave:[],
   waveZh:Array.isArray(r.wave_zh)?r.wave_zh:[]
  };
 }).filter(Boolean);
}
function uniqueMerge(a,b){
 const map=new Map();
 [...a,...b].forEach(r=>map.set(r.issue,r));
 return [...map.values()].sort((x,y)=>x.issue.localeCompare(y.issue,undefined,{numeric:true}));
}
async function getJSON(url){
 const res=await fetch(url+(url.includes("?")?"&":"?")+"t="+Date.now(),{cache:"no-store"});
 if(!res.ok)throw Error("HTTP "+res.status);
 return await res.json();
}
async function loadData(){
 const btn=document.getElementById("refresh");
 btn.disabled=true;
 document.getElementById("status").textContent="正在读取最新开奖数据...";
 log("开始读取数据");
 let primary=[],backup=[],latest=[];
 try{
  primary=normalize(await getJSON(API.history));
  log("主历史接口读取 "+primary.length+" 期");
 }catch(e){log("主接口失败："+e.message)}
 try{
  latest=normalize(await getJSON(API.latest));
  log("最新开奖接口读取 "+latest.length+" 条");
 }catch(e){log("最新接口失败："+e.message)}
 if(primary.length){
  allData=uniqueMerge(primary,latest);
 }else{
  try{
   backup=normalize(await getJSON(API.backup));
   allData=uniqueMerge(backup,latest);
   log("备用历史接口读取 "+backup.length+" 期");
  }catch(e){log("备用接口失败："+e.message)}
 }
 btn.disabled=false;
 if(!allData.length){
  document.getElementById("status").textContent="读取失败：请检查网络后重试。";
  document.getElementById("analysisState").textContent="失败";
  document.getElementById("analysisState").className="red";
  log("没有取得有效数据");
  return;
 }
 const latestRow=allData[allData.length-1];
 document.getElementById("issue").textContent=latestRow.issue;
 document.getElementById("date").textContent=latestRow.date;
 document.getElementById("total").textContent=allData.length+" 期";
 document.getElementById("updateTime").textContent=new Date().toLocaleTimeString();
 document.getElementById("status").textContent="数据读取成功 · 共 "+allData.length+" 期";
 const d=new Date(latestRow.date);
 const now=new Date();
 const age=(now-d)/(1000*60*60*24);
 const note=document.getElementById("freshNote");
 if(!isNaN(age)&&age>1.5){
  note.textContent="注意：当前数据日期为 "+latestRow.date+"，可能尚未同步最新一期，请以官方公布为准。";
  note.className="note red";
 }else{
  note.textContent="数据日期："+latestRow.date+" · 历史数据不代表下一期结果。";
  note.className="note";
 }
 showLatest(latestRow);
 renderAll();
 document.getElementById("analysisState").textContent="完成";
 document.getElementById("analysisState").className="green";
 log("分析完成，最新期号 "+latestRow.issue);
}
function waveClass(n){
 const red=[1,2,7,8,12,13,18,19,23,24,29,30,34,35,40,45,46];
 const blue=[3,4,9,10,14,15,20,25,26,31,36,37,41,42,47,48];
 return red.includes(n)?"rb":blue.includes(n)?"bb":"gb";
}
function ball(n,extra=""){
 return '<span class="ball '+(extra||waveClass(n))+'">'+String(n).padStart(2,"0")+'</span>';
}
function showLatest(r){
 document.getElementById("mainBalls").innerHTML=r.main.map(n=>ball(n)).join("");
 document.getElementById("specialBall").innerHTML=ball(r.special,"gold");
 document.getElementById("latestZodiac").textContent=
 "平码生肖："+(r.mainZ.join("、")||"数据未提供")+
 "　|　特码生肖："+(r.spZ||"数据未提供");
}
function selectedRows(){
 const p=document.getElementById("period").value;
 return p==="all"?allData:allData.slice(-Number(p));
}
function scoreList(freq,recent,gap,total){
 const out=[];
 for(let n=1;n<=49;n++){
  const f=freq[n]||0,r=recent[n]||0,g=gap[n]||0;
  const expected=total*6/49;
  const recentExpected=Math.min(total,30)*6/49;
  const a=expected?f/expected:0;
  const b=recentExpected?r/recentExpected:0;
  const score=Math.max(0,Math.min(100,50*a+35*b+Math.min(g,15)));
  out.push({n,f,r,g,score});
 }
 return out.sort((a,b)=>b.score-a.score);
}
function numberStats(source,key){
 const freq=Array(50).fill(0);
 const recent=Array(50).fill(0);
 const last=Array(50).fill(-1);
 source.forEach((r,i)=>{
  const nums=key==="special"?[r.special]:r.main;
  nums.forEach(n=>{freq[n]++;last[n]=i});
 });
 source.slice(-30).forEach(r=>{
  const nums=key==="special"?[r.special]:r.main;
  nums.forEach(n=>recent[n]++);
 });
 const gap=Array(50).fill(0);
 for(let n=1;n<=49;n++)gap[n]=last[n]<0?source.length:source.length-1-last[n];
 return scoreList(freq,recent,gap,source.length);
}
function zodiacStats(source,key){
 const count={};
 const recent={};
 source.forEach((r,i)=>{
  const list=key==="special"?[r.spZ]:r.mainZ;
  list.forEach(z=>{if(z){count[z]=(count[z]||0)+1}});
 });
 source.slice(-30).forEach(r=>{
  const list=key==="special"?[r.spZ]:r.mainZ;
  list.forEach(z=>{if(z){recent[z]=(recent[z]||0)+1}});
 });
 return Object.keys(count).map(z=>({name:z,count:count[z],recent:recent[z]}))
  .sort((a,b)=>b.count-a.count);
}
function showPicks(stats,prefix){
 [3,6,10].forEach(k=>{
  const arr=stats.slice(0,k);
  document.getElementById(prefix+k).innerHTML=arr.map(x=>ball(x.n)).join("");
  document.getElementById(prefix+k+"score").textContent=
   "综合历史评分："+arr.map(x=>x.score.toFixed(0)).join(" / ");
 });
}
function showZodiac(stats,prefix){
 document.getElementById(prefix+"3").innerHTML=stats.slice(0,3)
  .map(z=>'<span class="tag yellow">'+esc(z.name)+' · '+z.count+'次</span>').join("");
 document.getElementById(prefix+"6").innerHTML=stats.slice(0,6)
  .map(z=>'<span class="tag">'+esc(z.name)+' · '+z.count+'次</span>').join("");
 document.getElementById(prefix+"stats").innerHTML=stats.map(z=>{
  const max=Math.max(1,stats[0]?.count||1);
  return '<div class="item"><div class="row"><b>'+esc(z.name)+'生肖</b>'+
   '<span class="muted">'+z.count+'次 · 近30期 '+z.recent+'次</span></div>'+
   '<div class="bar"><span style="width:'+(z.count/max*100)+'%"></span></div></div>';
 }).join("")||"该周期没有生肖数据";
}
function probabilityMain(k){
 let p=1;
 for(let i=0;i<6;i++)p*=((49-k-i)/(49-i));
 return ((1-p)*100).toFixed(2)+"%";
}
function renderAll(){
 rows=selectedRows();
 document.getElementById("periodCount").textContent=rows.length;
 spStats=numberStats(rows,"special");
 mainStats=numberStats(rows,"main");
 mainZ=zodiacStats(rows,"main");
 spZ=zodiacStats(rows,"special");
 showPicks(spStats,"sp");
 showPicks(mainStats,"main");
 showZodiac(mainZ,"mainZ");
 showZodiac(spZ,"spZ");
 document.getElementById("mp3").textContent=probabilityMain(3);
 document.getElementById("mp6").textContent=probabilityMain(6);
 document.getElementById("mp10").textContent=probabilityMain(10);
 renderNumbers();
 renderDistribution();
 renderHistory();
 drawChart();
}
function renderNumbers(){
 let a=[...mainStats];
 const mode=document.getElementById("sort").value;
 if(mode==="freq")a.sort((x,y)=>y.f-x.f);
 if(mode==="gap")a.sort((x,y)=>y.g-x.g);
 if(mode==="number")a.sort((x,y)=>x.n-y.n);
 document.getElementById("numberList").innerHTML=a.map(x=>
  '<div class="item row"><div class="row" style="justify-content:flex-start">'+
  ball(x.n)+'<div><b>'+x.f+'次</b><div class="score">近30期 '+x.r+'次</div></div></div>'+
  '<div style="text-align:right"><b class="yellow">'+x.score.toFixed(0)+'分</b>'+
  '<div class="score">遗漏 '+x.g+'期</div></div></div>'
 ).join("");
}
function renderDistribution(){
 let red=0,blue=0,green=0,odd=0,even=0,big=0,small=0;
 rows.forEach(r=>r.main.forEach(n=>{
  const c=waveClass(n);
  if(c==="rb")red++;else if(c==="bb")blue++;else green++;
  if(n%2)odd++;else even++;
  if(n>=25)big++;else small++;
 }));
 const total=red+blue+green||1;
 const items=[["红波",red],["蓝波",blue],["绿波",green]];
 document.getElementById("distribution").innerHTML=
 items.map(x=>'<div class="item"><div class="row"><b>'+x[0]+'</b>'+
 '<b>'+x[1]+'次 · '+(x[1]/total*100).toFixed(1)+'%</b></div>'+
 '<div class="bar"><span style="width:'+(x[1]/total*100)+'%"></span></div></div>').join("")+
 '<div class="grid" style="margin-top:10px">'+
 '<div class="stat">单数<b>'+odd+'</b></div><div class="stat">双数<b>'+even+'</b></div>'+
 '<div class="stat">大号<b>'+big+'</b></div><div class="stat">小号<b>'+small+'</b></div></div>';
}
function renderHistory(){
 const list=[...allData].reverse().slice(0,50);
 document.getElementById("historyCount").textContent=list.length+"期";
 document.getElementById("history").innerHTML=list.map(r=>
  '<tr><td>'+esc(r.issue)+'</td><td>'+esc(r.date)+'</td><td>'+
  r.main.map(n=>'<span style="color:'+
   (waveClass(n)==="rb"?"#ff6464":waveClass(n)==="bb"?"#6da1ff":"#38d68c")+
   ';font-weight:bold;margin-right:4px">'+String(n).padStart(2,"0")+'</span>').join("")+
  '</td><td><b class="yellow">'+String(r.special).padStart(2,"0")+'</b></td></tr>'
 ).join("");
}
function drawChart(){
 const c=document.getElementById("chart"),ctx=c.getContext("2d");
 ctx.clearRect(0,0,c.width,c.height);
 const freq=Array(50).fill(0);
 rows.slice(-30).forEach(r=>[...r.main,r.special].forEach(n=>freq[n]++));
 const max=Math.max(1,...freq);
 ctx.strokeStyle="#292929";
 for(let i=0;i<5;i++){
  const y=15+i*43;
  ctx.beginPath();ctx.moveTo(30,y);ctx.lineTo(690,y);ctx.stroke();
 }
 const bw=650/49;
 for(let n=1;n<=49;n++){
  const h=freq[n]/max*150;
  ctx.fillStyle="#c69a2c";
  ctx.fillRect(30+(n-1)*bw,185-h,bw*.65,h);
 }
 ctx.fillStyle="#aaa";ctx.font="12px Arial";
 ctx.fillText("01",30,210);ctx.fillText("25",350,210);ctx.fillText("49",670,210);
}
loadData();
setInterval(loadData,5*60*1000);
</script>
</body>
</html>
