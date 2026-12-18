
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V10.0 澳门六合彩分析</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#050505;color:#f5f5f5;font-family:Arial,"Microsoft YaHei",sans-serif;padding:14px}
header{padding:15px 0;border-bottom:1px solid #292929;margin-bottom:16px}
h1{font-size:24px;margin:0;color:#fff;letter-spacing:1px}
.sub{font-size:12px;color:#999;margin-top:7px}
h2{font-size:16px;margin:0 0 13px}
h3{font-size:14px;margin:0 0 10px;color:#ddd}
.panel{background:#111;border:1px solid #292929;border-radius:12px;padding:15px;margin-bottom:13px}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px}
.muted{color:#aaa;font-size:12px}
.white{color:#fff}
.green{color:#20df85}
.red{color:#ff5252}
.yellow{color:#ffd34e}
button,select{background:#202020;color:#fff;border:1px solid #444;border-radius:8px;padding:10px;font-size:13px}
button:active{background:#444}
button.primary{background:#b38b22;color:#000;border:0;font-weight:bold}
button:disabled{opacity:.5}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}
.stat{background:#191919;border-radius:9px;padding:12px}
.stat b{display:block;font-size:22px;margin-top:7px;color:#fff}
.ballrow{display:flex;flex-wrap:wrap;gap:9px;margin:12px 0}
.ball{width:43px;height:43px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:bold;color:#fff;font-size:15px}
.ball.redball{background:#d93636}
.ball.blueball{background:#2869d5}
.ball.greenball{background:#168e55}
.ball.goldball{background:#a9821b}
.score{font-size:11px;color:#aaa;margin-top:5px}
.item{padding:11px 0;border-bottom:1px solid #292929}
.item:last-child{border:0}
.bar{height:6px;background:#292929;border-radius:5px;overflow:hidden;margin-top:7px}
.bar span{display:block;height:100%;background:#d5a72d}
table{width:100%;border-collapse:collapse;font-size:12px;white-space:nowrap}
th,td{padding:11px 8px;border-bottom:1px solid #292929;text-align:left}
th{color:#aaa;font-weight:normal}
.scroll{overflow-x:auto}
.status{font-size:12px;color:#aaa;line-height:1.8}
.tag{background:#252525;border-radius:5px;padding:4px 7px;font-size:11px;color:#ddd}
.note{font-size:11px;line-height:1.8;color:#888}
.bigscore{font-size:28px;color:#ffd34e;font-weight:bold}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
canvas{width:100%;height:180px;display:block}
footer{text-align:center;color:#666;font-size:11px;padding:15px}
</style>
</head>
<body>

<header>
 <div class="row">
  <div>
   <h1>QUANT <span class="yellow">V10.0</span></h1>
   <div class="sub">MACAU MARK SIX · DATA ANALYSIS SYSTEM</div>
  </div>
  <span class="tag">单文件版</span>
 </div>
</header>

<div class="panel">
 <div class="row">
  <h2>数据中心</h2>
  <button class="primary" onclick="loadData()">立即更新</button>
 </div>
 <div class="status" id="status">正在连接开奖记录数据源...</div>
 <div class="row" style="margin-top:9px">
  <span class="muted">最新期号</span>
  <b id="issue" class="yellow">读取中</b>
 </div>
 <div class="row" style="margin-top:8px">
  <span class="muted">开奖日期</span>
  <b id="drawdate">--</b>
 </div>
 <div class="row" style="margin-top:8px">
  <span class="muted">历史数据总期数</span>
  <b id="total">--</b>
 </div>
</div>

<div class="panel">
 <h2>最新开奖记录</h2>
 <div id="latestBalls" class="ballrow">
  <span class="muted">等待数据...</span>
 </div>
 <div class="muted" id="latestInfo">正码六个 + 特码一个</div>
</div>

<div class="panel">
 <div class="row">
  <h2>分析范围</h2>
  <select id="period" onchange="renderAll()">
   <option value="50">最近50期</option>
   <option value="100" selected>最近100期</option>
   <option value="300">最近300期</option>
   <option value="all">全部历史</option>
  </select>
 </div>
 <div class="grid">
  <div class="stat">
   <span class="muted">统计期数</span>
   <b id="periodCount">--</b>
  </div>
  <div class="stat">
   <span class="muted">数据状态</span>
   <b class="green" id="dataState" style="font-size:16px">等待</b>
  </div>
 </div>
</div>

<div class="panel">
 <h2>精选号码分析</h2>
 <div class="muted">依据历史频率、近期频率和遗漏情况计算综合评分</div>

 <h3 style="margin-top:17px">精选3码</h3>
 <div id="pick3" class="ballrow"></div>
 <div id="score3" class="score"></div>

 <h3 style="margin-top:20px">精选6码</h3>
 <div id="pick6" class="ballrow"></div>
 <div id="score6" class="score"></div>

 <h3 style="margin-top:20px">精选10码</h3>
 <div id="pick10" class="ballrow"></div>
 <div id="score10" class="score"></div>
</div>

<div class="panel">
 <h2>理论概率计算</h2>
 <div class="item">
  <div class="row"><b>选择3个号码</b><b class="green" id="prob3">--</b></div>
  <div class="muted">至少一个号码出现在当期7个开奖号码中</div>
 </div>
 <div class="item">
  <div class="row"><b>选择6个号码</b><b class="green" id="prob6">--</b></div>
  <div class="muted">至少一个号码出现在当期7个开奖号码中</div>
 </div>
 <div class="item">
  <div class="row"><b>选择10个号码</b><b class="green" id="prob10">--</b></div>
  <div class="muted">至少一个号码出现在当期7个开奖号码中</div>
 </div>
 <div class="note">
  按49选7、每期不重复抽取计算。以上是理论覆盖概率，不是AI预测准确率，也不是保证中奖的概率。
 </div>
</div>

<div class="panel">
 <h2>生肖分析中心</h2>
 <div class="muted">按历史开奖记录中每个号码所附生肖属性统计</div>
 <h3 style="margin-top:17px">生肖精选3个</h3>
 <div id="zodiac3" class="ballrow"></div>
 <h3 style="margin-top:18px">生肖精选6个</h3>
 <div id="zodiac6" class="ballrow"></div>
 <div id="zodiacStats" style="margin-top:12px"></div>
 <div class="note">生肖历史频率会受到年份生肖对应关系变化的影响，仅作历史统计。</div>
</div>

<div class="panel">
 <h2>49个号码冷热分析</h2>
 <div class="row">
  <span class="muted">号码 · 出现次数 · 当前遗漏</span>
  <select id="sortMode" onchange="renderNumbers()">
   <option value="score">综合评分</option>
   <option value="freq">出现次数</option>
   <option value="gap">遗漏次数</option>
   <option value="number">号码顺序</option>
  </select>
 </div>
 <div id="numberStats" style="margin-top:10px"></div>
</div>

<div class="panel">
 <h2>波色 / 大小 / 单双</h2>
 <div id="distribution"></div>
</div>

<div class="panel">
 <h2>历史开奖走势</h2>
 <canvas id="trend" width="700" height="220"></canvas>
 <div class="muted">展示最近开奖中各号码的出现情况</div>
</div>

<div class="panel">
 <div class="row">
  <h2>历史开奖记录</h2>
  <span class="tag" id="historyCount">0期</span>
 </div>
 <div class="scroll">
  <table>
   <thead>
    <tr><th>期号</th><th>日期</th><th>开奖号码</th></tr>
   </thead>
   <tbody id="historyTable">
    <tr><td colspan="3">等待数据...</td></tr>
   </tbody>
  </table>
 </div>
</div>

<div class="panel">
 <h2>系统运行日志</h2>
 <div id="logs" class="status">系统启动中...</div>
</div>

<footer>
 QUANT V10.0 · 数据分析与学习工具<br>
 数据来源：marksixdata 开奖历史数据集<br>
 开奖结果以官方公布为准
</footer>

<script>
const DATA_URLS=[
 "https://raw.githubusercontent.com/marksixdata/marksix-draws-dataset/main/data/macau.json",
 "https://369777.cc/api/history-macau.json"
];

let allData=[];
let currentRows=[];
let numberResults=[];
let zodiacResults=[];
let logs=[];

const zodiacNames=["鼠","牛","虎","兔","龙","蛇","马","羊","猴","鸡","狗","猪"];

function log(msg){
 const t=new Date().toLocaleTimeString("zh-CN");
 logs.unshift(t+"  "+msg);
 logs=logs.slice(0,15);
 document.getElementById("logs").innerHTML=
 logs.map(x=>"<div>"+escapeHTML(x)+"</div>").join("");
}

function escapeHTML(v){
 return String(v??"").replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 }[c]));
}

function getNumbers(r){
 let n=r.numbers;
 if(!Array.isArray(n)){
  n=[r.n1,r.n2,r.n3,r.n4,r.n5,r.n6];
 }
 n=n.map(Number).filter(x=>x>=1&&x<=49);
 const sp=Number(r.special);
 if(sp>=1&&sp<=49)n.push(sp);
 return n;
}

function normalize(data){
 if(!Array.isArray(data)){
  if(Array.isArray(data.data))data=data.data;
  else if(Array.isArray(data.results))data=data.results;
  else if(Array.isArray(data.draws))data=data.draws;
  else throw new Error("数据格式不正确");
 }
 return data.map(r=>{
  const nums=getNumbers(r);
  return {
   issue:r.issue??r.period??r.drawNo??"--",
   date:r.date??r.draw_date??"--",
   numbers:nums,
   main:Array.isArray(r.numbers)?r.numbers.map(Number):
    [r.n1,r.n2,r.n3,r.n4,r.n5,r.n6].map(Number),
   special:Number(r.special),
   zodiac:Array.isArray(r.zodiac)?r.zodiac:
    [r.z1,r.z2,r.z3,r.z4,r.z5,r.z6,r.z_special].filter(Boolean),
   wave:Array.isArray(r.wave)?r.wave:
    [r.w1,r.w2,r.w3,r.w4,r.w5,r.w6,r.w_special],
   waveZh:Array.isArray(r.wave_zh)?r.wave_zh:null
  };
 }).filter(r=>r.numbers.length>=6);
}

async function loadData(){
 const status=document.getElementById("status");
 const btn=document.querySelector("button.primary");
 btn.disabled=true;
 status.textContent="正在读取公开历史数据...";
 log("开始连接数据源");
 let success=false;
 for(const url of DATA_URLS){
  try{
   const res=await fetch(url+"?t="+Date.now(),{cache:"no-store"});
   if(!res.ok)throw new Error("HTTP "+res.status);
   const json=await res.json();
   const rows=normalize(json);
   if(!rows.length)throw new Error("没有有效开奖记录");
   allData=rows;
   allData.sort((a,b)=>{
    const x=String(a.issue),y=String(b.issue);
    return x.localeCompare(y,undefined,{numeric:true});
   });
   success=true;
   break;
  }catch(e){
   log("数据源读取失败："+e.message);
  }
 }
 btn.disabled=false;
 if(success){
  status.textContent="连接成功 · "+new Date().toLocaleString("zh-CN");
  document.getElementById("dataState").textContent="正常";
  document.getElementById("dataState").className="green";
  const latest=allData[allData.length-1];
  document.getElementById("issue").textContent=latest.issue;
  document.getElementById("drawdate").textContent=latest.date;
  document.getElementById("total").textContent=allData.length+" 期";
  showLatest(latest);
  renderAll();
  log("成功读取 "+allData.length+" 期历史数据");
  log("最新期号："+latest.issue);
 }else{
  status.textContent="读取失败，请检查网络或稍后重试。";
  document.getElementById("dataState").textContent="失败";
  document.getElementById("dataState").className="red";
  log("所有数据源均无法读取");
 }
}

function ballColor(n){
 const red=[1,2,7,8,12,13,18,19,23,24,29,30,34,35,40,45,46];
 const blue=[3,4,9,10,14,15,20,25,26,31,36,37,41,42,47,48];
 return red.includes(n)?"redball":blue.includes(n)?"blueball":"greenball";
}

function showLatest(r){
 const arr=r.numbers;
 document.getElementById("latestBalls").innerHTML=
 arr.map((n,i)=>'<div class="ball '+ballColor(n)+'">'+
 String(n).padStart(2,"0")+'</div>').join("");
 document.getElementById("latestInfo").textContent=
 "前六个为正码 · 最后一个为特码";
}

function getSelected(){
 const p=document.getElementById("period").value;
 return p==="all"?allData:allData.slice(-Number(p));
}

function calcProbability(k){
 let p=1;
 for(let i=0;i<7;i++)p*=((49-k-i)/(49-i));
 return ((1-p)*100).toFixed(2)+"%";
}

function renderAll(){
 if(!allData.length)return;
 currentRows=getSelected();
 document.getElementById("periodCount").textContent=currentRows.length;
 document.getElementById("prob3").textContent=calcProbability(3);
 document.getElementById("prob6").textContent=calcProbability(6);
 document.getElementById("prob10").textContent=calcProbability(10);
 analyzeNumbers();
 analyzeZodiac();
 renderNumbers();
 renderDistribution();
 renderHistory();
 drawTrend();
}

function analyzeNumbers(){
 const freq=Array(50).fill(0);
 const recent=Array(50).fill(0);
 const specialFreq=Array(50).fill(0);
 const lastSeen=Array(50).fill(-1);
 const total=currentRows.length;
 currentRows.forEach((r,i)=>{
  r.numbers.forEach(n=>{
   if(n>=1&&n<=49){
    freq[n]++;
    lastSeen[n]=i;
   }
  });
  if(r.special>=1&&r.special<=49)specialFreq[r.special]++;
 });
 const recentRows=currentRows.slice(-Math.min(30,total));
 recentRows.forEach(r=>r.numbers.forEach(n=>{
  if(n>=1&&n<=49)recent[n]++;
 }));
 numberResults=[];
 for(let n=1;n<=49;n++){
  const gap=lastSeen[n]===-1?total:total-1-lastSeen[n];
  const longRate=freq[n]/Math.max(1,total*7);
  const recentRate=recent[n]/Math.max(1,recentRows.length*7);
  const avg=7/49;
  const longScore=longRate/avg*50;
  const recentScore=recentRate/avg*30;
  const gapScore=Math.min(gap/10,2)*10;
  const score=Math.max(0,Math.min(100,
   longScore+recentScore+gapScore
  ));
  numberResults.push({
   n,freq:freq[n],recent:recent[n],gap,
   special:specialFreq[n],score
  });
 }
 numberResults.sort((a,b)=>b.score-a.score);
 const picks=[3,6,10];
 picks.forEach(k=>{
  const arr=numberResults.slice(0,k);
  document.getElementById("pick"+k).innerHTML=
   arr.map(x=>'<div class="ball '+ballColor(x.n)+'">'+
   String(x.n).padStart(2,"0")+'</div>').join("");
  document.getElementById("score"+k).textContent=
   "综合历史评分："+arr.map(x=>x.score.toFixed(0)).join(" / ");
 });
}

function analyzeZodiac(){
 const count={};
 const recent={};
 zodiacNames.forEach(z=>{count[z]=0;recent[z]=0});
 currentRows.forEach(r=>{
  r.zodiac.forEach(z=>{
   z=String(z).replace(/生肖/g,"").trim();
   if(count[z]!==undefined)count[z]++;
  });
 });
 currentRows.slice(-30).forEach(r=>{
  r.zodiac.forEach(z=>{
   z=String(z).replace(/生肖/g,"").trim();
   if(recent[z]!==undefined)recent[z]++;
  });
 });
 zodiacResults=zodiacNames.map(z=>({
  name:z,count:count[z],recent:recent[z]
 })).sort((a,b)=>b.count-a.count);
 document.getElementById("zodiac3").innerHTML=
  zodiacResults.slice(0,3).map(z=>
   '<span class="tag yellow">'+z.name+' · '+z.count+'次</span>'
  ).join("");
 document.getElementById("zodiac6").innerHTML=
  zodiacResults.slice(0,6).map(z=>
   '<span class="tag">'+z.name+' · '+z.count+'次</span>'
  ).join("");
 document.getElementById("zodiacStats").innerHTML=
  zodiacResults.map((z,i)=>{
   const max=Math.max(1,zodiacResults[0].count);
   return '<div class="item"><div class="row">'+
    '<b>'+z.name+'生肖</b><span class="muted">'+z.count+
    '次 · 近30期 '+z.recent+'次</span></div>'+
    '<div class="bar"><span style="width:'+
    (z.count/max*100)+'%"></span></div></div>';
  }).join("");
}

function renderNumbers(){
 const mode=document.getElementById("sortMode").value;
 let arr=[...numberResults];
 if(mode==="freq")arr.sort((a,b)=>b.freq-a.freq);
 if(mode==="gap")arr.sort((a,b)=>b.gap-a.gap);
 if(mode==="number")arr.sort((a,b)=>a.n-b.n);
 document.getElementById("numberStats").innerHTML=
 arr.map(x=>'<div class="item">'+
 '<div class="row">'+
 '<div style="display:flex;align-items:center;gap:10px">'+
 '<div class="ball '+ballColor(x.n)+'" style="width:34px;height:34px">'+
 String(x.n).padStart(2,"0")+'</div>'+
 '<div><b>'+x.freq+' 次</b><div class="score">近30期 '+x.recent+' 次</div></div>'+
 '</div>'+
 '<div style="text-align:right"><b class="yellow">'+
 x.score.toFixed(0)+'分</b><div class="score">遗漏 '+x.gap+' 期</div></div>'+
 '</div></div>').join("");
}

function renderDistribution(){
 let wave={红波:0,蓝波:0,绿波:0};
 let odd=0,even=0,big=0,small=0;
 currentRows.forEach(r=>r.numbers.forEach(n=>{
  const c=ballColor(n);
  if(c==="redball")wave["红波"]++;
  else if(c==="blueball")wave["蓝波"]++;
  else wave["绿波"]++;
  if(n%2)odd++;else even++;
  if(n>=25)big++;else small++;
 }));
 const total=Object.values(wave).reduce((a,b)=>a+b,0)||1;
 document.getElementById("distribution").innerHTML=
  Object.entries(wave).map(([k,v])=>
   '<div class="item"><div class="row"><b>'+k+
   '</b><b>'+v+'次 · '+(v/total*100).toFixed(1)+'%</b></div>'+
   '<div class="bar"><span style="width:'+(v/total*100)+'%"></span></div></div>'
  ).join("")+
  '<div class="two" style="margin-top:14px">'+
  '<div class="stat"><span class="muted">单数</span><b>'+odd+'</b></div>'+
  '<div class="stat"><span class="muted">双数</span><b>'+even+'</b></div>'+
  '<div class="stat"><span class="muted">大号 25-49</span><b>'+big+'</b></div>'+
  '<div class="stat"><span class="muted">小号 01-24</span><b>'+small+'</b></div>'+
  '</div>';
}

function renderHistory(){
 const rows=[...allData].reverse().slice(0,30);
 document.getElementById("historyCount").textContent=rows.length+"期";
 document.getElementById("historyTable").innerHTML=
 rows.map(r=>'<tr><td>'+escapeHTML(r.issue)+
 '</td><td>'+escapeHTML(r.date)+'</td><td>'+
 r.numbers.map((n,i)=>'<span style="color:'+
 (i===6?'#ffd34e':ballColor(n)==='redball'?'#ff6666':
 ballColor(n)==='blueball'?'#66a0ff':'#38d68c')+
 ';font-weight:bold;margin-right:4px">'+
 String(n).padStart(2,"0")+'</span>').join("")+
 '</td></tr>').join("");
}

function drawTrend(){
 const canvas=document.getElementById("trend");
 const ctx=canvas.getContext("2d");
 const w=canvas.width,h=canvas.height;
 ctx.clearRect(0,0,w,h);
 ctx.strokeStyle="#292929";
 ctx.lineWidth=1;
 for(let i=0;i<5;i++){
  let y=15+i*45;
  ctx.beginPath();ctx.moveTo(35,y);ctx.lineTo(w-10,y);ctx.stroke();
 }
 const counts=Array(50).fill(0);
 currentRows.slice(-30).forEach(r=>r.numbers.forEach(n=>{
  if(n>=1&&n<=49)counts[n]++;
 }));
 const max=Math.max(1,...counts);
 const bw=(w-50)/49;
 for(let n=1;n<=49;n++){
  const bh=counts[n]/max*145;
  ctx.fillStyle="#c99e30";
  ctx.fillRect(35+(n-1)*bw,h-30-bh,bw*.65,bh);
 }
 ctx.fillStyle="#aaa";
 ctx.font="11px Arial";
 ctx.fillText("01",35,h-10);
 ctx.fillText("25",35+24*bw,h-10);
 ctx.fillText("49",w-35,h-10);
}

loadData();
setInterval(loadData,5*60*1000);
</script>
</body>
</html>

