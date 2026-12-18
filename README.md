湾角赌神

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V10.2 - 开奖数据分析</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080b10;color:#f2f5fa;font-family:Arial,"Microsoft YaHei",sans-serif;padding:12px}
h2{font-size:19px;margin:8px 0 14px}
h3{font-size:15px;color:#ffd166;margin:8px 0}
.card{background:#111923;border:1px solid #263447;border-radius:10px;padding:13px;margin-bottom:12px}
.row{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap}
.muted{color:#9eacbd;font-size:12px}
.green{color:#36d99a}.red{color:#ff626c}.yellow{color:#ffd166}
button{background:#183b5a;color:white;border:1px solid #37648c;padding:9px 13px;border-radius:7px}
.ball{display:inline-flex;width:35px;height:35px;border-radius:50%;align-items:center;justify-content:center;font-weight:bold;margin:4px 3px;color:white;background:#b33}
.blue{background:#2477cb}.greenball{background:#15996c}.gold{background:#a97812}
.numbers{display:flex;flex-wrap:wrap;align-items:center}
.statgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.stat{background:#0a111a;padding:10px;border-radius:7px}
.stat b{display:block;font-size:19px;margin-top:5px}
table{width:100%;border-collapse:collapse;font-size:12px}
th,td{padding:9px 5px;text-align:center;border-bottom:1px solid #263447}
th{color:#aebed0;background:#101a26}
td{color:#f4f6fa}
.scroll{overflow-x:auto}
.tag{display:inline-block;padding:4px 7px;border-radius:5px;background:#1c2b3c;margin:3px}
.log{font-size:12px;color:#b8c5d5;line-height:1.8;max-height:130px;overflow:auto}
.section{margin-top:13px}
input{background:#080f18;color:white;border:1px solid #33465d;padding:8px;border-radius:6px;width:100px}
</style>
</head>
<body>

<h2>QUANT V10.2｜澳门六合彩数据分析</h2>

<div class="card">
 <div class="row">
  <div>数据状态：<b id="status" class="yellow">正在连接...</b></div>
  <div class="muted">澳门时间：<span id="macauTime">--</span></div>
 </div>
 <div class="row" style="margin-top:10px">
  <span class="muted">最新期号：<b id="latestIssue">等待读取</b></span>
  <span class="muted">开奖日期：<b id="latestDate">--</b></span>
 </div>
 <div class="row" style="margin-top:8px">
  <span class="muted">数据更新时间：<b id="updateTime">--</b></span>
  <span class="muted">历史记录：<b id="totalCount">0</b>期</span>
 </div>
 <div style="margin-top:12px">
  <button onclick="syncData()">立即同步</button>
  <button onclick="exportCSV()">导出历史</button>
 </div>
</div>

<div class="card">
 <h3>最新开奖结果</h3>
 <div class="muted">平码（6个）</div>
 <div class="numbers" id="latestNormal">等待数据</div>
 <div class="muted" style="margin-top:8px">特码</div>
 <div class="numbers" id="latestSpecial">等待数据</div>
</div>

<div class="card">
 <h3>下期开奖统计参考</h3>
 <div class="muted">根据历史频率、近期表现和遗漏情况计算排序，仅供统计研究，不代表真实中奖概率。</div>
 <div class="section">
  <h3>特码精选号码</h3>
  <div id="special3"></div>
  <div id="special6"></div>
  <div id="special10"></div>
 </div>
 <div class="section">
  <h3>平码精选号码</h3>
  <div id="normal3"></div>
  <div id="normal6"></div>
  <div id="normal10"></div>
 </div>
 <div class="section">
  <h3>特码生肖参考</h3>
  <div id="specialZodiac"></div>
  <h3>平码生肖参考</h3>
  <div id="normalZodiac"></div>
 </div>
</div>

<div class="card">
 <h3>49个号码冷热与遗漏</h3>
 <div class="muted">特码历史出现次数、当前遗漏期数。按历史记录计算。</div>
 <div class="scroll">
 <table>
 <thead><tr><th>号码</th><th>特码次数</th><th>当前遗漏</th><th>平码次数</th></tr></thead>
 <tbody id="numberStats"></tbody>
 </table>
 </div>
</div>

<div class="card">
 <h3>波色统计</h3>
 <div id="waveStats"></div>
 <h3>大小 / 单双统计</h3>
 <div id="shapeStats"></div>
</div>

<div class="card">
 <h3>历史开奖记录</h3>
 <div class="row">
  <span class="muted">最新记录排在前面</span>
  <input id="searchIssue" placeholder="搜索期号">
  <button onclick="renderHistory()">查询</button>
 </div>
 <div class="scroll">
 <table>
 <thead><tr><th>期号 / 日期</th><th>平码</th><th>特码</th></tr></thead>
 <tbody id="historyTable"></tbody>
 </table>
 </div>
</div>

<div class="card">
 <h3>系统运行日志</h3>
 <div class="log" id="logs">系统启动，准备同步数据...</div>
</div>

<div class="card muted">
 数据来源：1386668.com 开放数据接口。数据仅作历史查询与统计研究。
 彩票每期结果独立随机，历史频率不代表下一期的实际概率，不构成投注建议。
</div>

<script>
const API_LATEST="https://1386668.com/api/public/latest";
const API_HISTORY="https://1386668.com/api/public/history?limit=50";
const API_CSV="https://1386668.com/data/xinao-history.csv";

let records=[];
let lastSync=0;
let busy=false;

const $=id=>document.getElementById(id);

function log(msg){
 const box=$("logs");
 const t=new Date().toLocaleTimeString("zh-CN",{hour12:false});
 box.innerHTML=`[${t}] ${msg}<br>`+box.innerHTML;
}

function macauDate(){
 return new Date().toLocaleString("zh-CN",{
  timeZone:"Asia/Macau",hour12:false
 });
}

function macauHour(){
 return Number(new Intl.DateTimeFormat("en-US",{
  timeZone:"Asia/Macau",hour:"2-digit",hourCycle:"h23"
 }).format(new Date()));
}

function macauMinute(){
 return Number(new Intl.DateTimeFormat("en-US",{
  timeZone:"Asia/Macau",minute:"2-digit"
 }).format(new Date()));
}

function cleanNumber(n){
 const v=Number(String(n).replace(/[^\d]/g,""));
 return Number.isInteger(v)&&v>=1&&v<=49?v:null;
}

function splitList(v){
 if(Array.isArray(v))return v;
 if(typeof v==="string")return v.split(/[,，\s/]+/).filter(Boolean);
 return [];
}

function normalize(item){
 if(!item)return null;
 const issue=String(item.issue||item.period||item.expect||item.qihao||"");
 const date=String(item.date||item.draw_date||item.openTime||item.open_time||"").slice(0,10);
 let nums=splitList(item.numbers||item.normal||item.normal_numbers||item.openCode||item.opencodes);
 let special=item.special||item.special_number||item.teMa||item.tm;
 if(nums.length>=7&&!special){
  special=nums[6];nums=nums.slice(0,6);
 }
 nums=nums.slice(0,6).map(cleanNumber);
 special=cleanNumber(special);
 if(nums.length!==6||nums.some(n=>!n)||!special)return null;
 const z=splitList(item.zodiacs||item.zodiac||item.normal_zodiac);
 const waves=splitList(item.waves||item.wave_zh||item.wave);
 return {
  issue,date,numbers:nums,special,
  zodiacs:z.slice(0,6),
  special_zodiac:String(item.special_zodiac||item.specialZodiac||z[6]||""),
  waves:waves.slice(0,7)
 };
}

function unwrap(payload){
 if(Array.isArray(payload))return payload;
 if(!payload)return [];
 if(Array.isArray(payload.data))return payload.data;
 if(payload.data&&Array.isArray(payload.data.data))return payload.data.data;
 if(payload.data&&typeof payload.data==="object")return [payload.data];
 if(payload.result&&Array.isArray(payload.result))return payload.result;
 if(payload.latest)return [payload.latest];
 if(payload.issue||payload.period)return [payload];
 return [];
}

async function getJSON(url){
 const res=await fetch(url+"&_="+Date.now(),{
  cache:"no-store",
  headers:{"Accept":"application/json"}
 });
 if(!res.ok)throw new Error("HTTP "+res.status);
 return await res.json();
}

function parseCSV(text){
 const lines=text.replace(/^\uFEFF/,"").trim().split(/\r?\n/);
 if(lines.length<2)return [];
 const headers=lines[0].split(",").map(x=>x.trim().toLowerCase());
 return lines.slice(1).map(line=>{
  const c=line.split(",");
  const obj={};
  headers.forEach((h,i)=>obj[h]=(c[i]||"").trim());
  return normalize({
   issue:obj.issue||obj.period||obj.expect,
   date:obj.date||obj.draw_date,
   numbers:[
    obj.number1||obj.normal1||obj.n1,
    obj.number2||obj.normal2||obj.n2,
    obj.number3||obj.normal3||obj.n3,
    obj.number4||obj.normal4||obj.n4,
    obj.number5||obj.normal5||obj.n5,
    obj.number6||obj.normal6||obj.n6
   ],
   special:obj.special||obj.special_number||obj.tm,
   zodiacs:obj.zodiacs||obj.zodiac,
   special_zodiac:obj.special_zodiac,
   waves:obj.waves||obj.wave
  });
 }).filter(Boolean);
}

function mergeData(list){
 const map=new Map();
 [...records,...list].filter(Boolean).forEach(r=>{
  if(r.issue)map.set(r.issue,r);
 });
 records=[...map.values()].sort((a,b)=>b.issue.localeCompare(a.issue));
}

async function syncData(){
 if(busy)return;
 busy=true;
 $("status").textContent="正在同步";
 $("status").className="yellow";
 let got=0;
 try{
  const p=await getJSON(API_HISTORY);
  const list=unwrap(p).map(normalize).filter(Boolean);
  if(list.length){mergeData(list);got+=list.length;}
  log("历史接口读取成功："+list.length+"期");
 }catch(e){
  log("历史接口读取失败："+e.message);
 }
 try{
  const p=await getJSON(API_LATEST);
  const list=unwrap(p).map(normalize).filter(Boolean);
  if(list.length){mergeData(list);got+=list.length;}
  log("最新一期接口读取成功");
 }catch(e){
  log("最新一期接口读取失败："+e.message);
 }
 if(!records.length){
  try{
   const res=await fetch(API_CSV+"?v="+Date.now(),{cache:"no-store"});
   if(!res.ok)throw new Error("CSV HTTP "+res.status);
   const csv=await res.text();
   const list=parseCSV(csv);
   mergeData(list);
   got+=list.length;
   log("CSV历史备用源读取："+list.length+"期");
  }catch(e){
   log("CSV备用源失败："+e.message);
  }
 }
 lastSync=Date.now();
 $("updateTime").textContent=new Date().toLocaleString("zh-CN",{hour12:false});
 if(records.length){
  $("status").textContent="数据已读取";
  $("status").className="green";
  log("同步完成，目前保存 "+records.length+" 期记录");
  renderAll();
 }else{
  $("status").textContent="读取失败，请稍后重试";
  $("status").className="red";
  log("没有取得有效开奖数据，请检查网络或数据源");
 }
 busy=false;
}

function ball(n,wave){
 let cls="ball";
 const w=String(wave||"").toLowerCase();
 if(w.includes("蓝")||w.includes("blue"))cls+=" blue";
 else if(w.includes("绿")||w.includes("green"))cls+=" greenball";
 else if(w.includes("金")||w.includes("yellow"))cls+=" gold";
 else{
  const red=[1,2,7,8,12,13,18,19,23,24,29,30,34,35,40,45,46];
  const blue=[3,4,9,10,14,15,20,25,26,31,36,37,41,42,47,48];
  cls+=red.includes(n)?"":"";
  if(red.includes(n)){}
  else if(blue.includes(n))cls+=" blue";
  else cls+=" greenball";
 }
 return `<span class="${cls}">${String(n).padStart(2,"0")}</span>`;
}

function renderLatest(){
 if(!records.length)return;
 const r=records[0];
 $("latestIssue").textContent=r.issue;
 $("latestDate").textContent=r.date||"--";
 $("latestNormal").innerHTML=r.numbers.map((n,i)=>ball(n,r.waves[i])).join("");
 $("latestSpecial").innerHTML=ball(r.special,r.waves[6]||"金");
 $("totalCount").textContent=records.length;
}

function counts(){
 const normal=Array(50).fill(0),special=Array(50).fill(0);
 const lastN=Array(50).fill(-1);
 records.forEach((r,idx)=>{
  r.numbers.forEach(n=>normal[n]++);
  special[r.special]++;
  if(lastN[r.special]===-1)lastN[r.special]=idx;
 });
 return {normal,special,lastN};
}

function ranked(type){
 const c=counts();
 const arr=[];
 for(let n=1;n<=49;n++){
  const freq=type==="special"?c.special[n]:c.normal[n];
  const miss=type==="special"?c.lastN[n]:records.findIndex(r=>r.numbers.includes(n));
  const omission=miss<0?records.length:miss;
  const recent=records.slice(0,30).filter(r=>
   type==="special"?r.special===n:r.numbers.includes(n)
  ).length;
  const score=freq*0.55+recent*1.5+Math.min(omission,30)*0.12;
  arr.push({n,freq,omission,score});
 }
 return arr.sort((a,b)=>b.score-a.score);
}

function renderPicks(){
 ["special","normal"].forEach(type=>{
  const a=ranked(type);
  [3,6,10].forEach(k=>{
   const id=type+(k===3?"3":k===6?"6":"10");
   $(id).innerHTML=`<span class="tag">${k}码参考：</span>`+
    a.slice(0,k).map(x=>ball(x.n)).join("");
  });
 });
}

function renderZodiac(){
 const special={},normal={};
 records.forEach(r=>{
  if(r.special_zodiac)special[r.special_zodiac]=(special[r.special_zodiac]||0)+1;
  r.zodiacs.forEach(z=>{if(z)normal[z]=(normal[z]||0)+1;});
 });
 const make=(obj)=>{
  return Object.entries(obj).sort((a,b)=>b[1]-a[1])
   .map(([z,c])=>`<span class="tag">${z} ${c}次</span>`).join("")||"暂无生肖字段";
 };
 $("specialZodiac").innerHTML=make(special);
 $("normalZodiac").innerHTML=make(normal);
}

function renderNumberStats(){
 const c=counts();
 let html="";
 for(let n=1;n<=49;n++){
  const miss=c.lastN[n]<0?records.length:c.lastN[n];
  html+=`<tr><td>${String(n).padStart(2,"0")}</td>
  <td>${c.special[n]}</td><td>${miss}</td><td>${c.normal[n]}</td></tr>`;
 }
 $("numberStats").innerHTML=html;
}

function renderWaves(){
 const w={红:0,蓝:0,绿:0};
 records.forEach(r=>{
  r.waves.forEach(x=>{
   const s=String(x).toLowerCase();
   if(s.includes("红")||s.includes("red"))w.红++;
   else if(s.includes("蓝")||s.includes("blue"))w.蓝++;
   else if(s.includes("绿")||s.includes("green"))w.绿++;
  });
 });
 $("waveStats").innerHTML=Object.entries(w)
  .map(([k,v])=>`<span class="tag">${k}波：${v}次</span>`).join("");
 let big=0,small=0,odd=0,even=0;
 records.forEach(r=>{
  r.special>24?big++:small++;
  r.special%2?odd++:even++;
 });
 $("shapeStats").innerHTML=
 `<span class="tag">特码大：${big}</span>
 <span class="tag">特码小：${small}</span>
 <span class="tag">特码单：${odd}</span>
 <span class="tag">特码双：${even}</span>`;
}

function renderHistory(){
 const q=$("searchIssue").value.trim();
 const list=records.filter(r=>!q||r.issue.includes(q)).slice(0,100);
 $("historyTable").innerHTML=list.map(r=>`
 <tr>
 <td>${r.issue}<br><span class="muted">${r.date||""}</span></td>
 <td>${r.numbers.map(n=>ball(n)).join("")}</td>
 <td>${ball(r.special,"金")}</td>
 </tr>`).join("");
}

function renderAll(){
 renderLatest();
 renderPicks();
 renderZodiac();
 renderNumberStats();
 renderWaves();
 renderHistory();
}

function exportCSV(){
 if(!records.length){alert("目前没有历史数据");return;}
 const rows=[["期号","日期","平码1","平码2","平码3","平码4","平码5","平码6","特码"]];
 records.forEach(r=>rows.push([r.issue,r.date,...r.numbers,r.special]));
 const csv="\uFEFF"+rows.map(x=>x.join(",")).join("\n");
 const a=document.createElement("a");
 a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv;charset=utf-8"}));
 a.download="六合彩历史记录.csv";
 a.click();
 URL.revokeObjectURL(a.href);
}

function clock(){
 $("macauTime").textContent=macauDate();
}
clock();
setInterval(clock,1000);

// 启动时自动同步
syncData();

// 常规每5分钟检查一次；21:30至22:30每分钟检查
setInterval(()=>{
 const h=macauHour(),m=macauMinute();
 const peak=h===21&&m>=30 || h===22&&m<=30;
 const interval=peak?60000:300000;
 if(Date.now()-lastSync>=interval)syncData();
},10000);

// 页面重新打开或切回时尝试更新
document.addEventListener("visibilitychange",()=>{
 if(!document.hidden)syncData();
});
window.addEventListener("online",syncData);
</script>
</body>
</html>

