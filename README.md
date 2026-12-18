btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>V9.0 高频量化模拟终端</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d16;color:#f5f7fb;font-family:Arial,"Microsoft YaHei",sans-serif;padding:14px}
header{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
h2{margin:0;font-size:22px}
.small{font-size:12px;color:#b8c3d4}
.panel{background:#121b2a;border:1px solid #263449;border-radius:13px;padding:14px;margin-bottom:12px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.value{font-size:23px;font-weight:bold;margin-top:8px}
.green{color:#20df91}.red{color:#ff5968}.yellow{color:#ffd166}
button{border:0;border-radius:9px;padding:12px;font-weight:bold;color:white;background:#246bdb}
button.stop{background:#a62d3d}
button:disabled{opacity:.5}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{padding:11px 5px;border-bottom:1px solid #2a3547;text-align:left}
th{color:#c4d0e0}
.tag{padding:4px 8px;border-radius:5px;font-weight:bold;font-size:12px}
.long{background:#124b39;color:#48edaa}
.short{background:#57232c;color:#ff8c98}
input{width:70px;background:#080d16;color:white;border:1px solid #40516a;padding:7px;border-radius:6px}
#logs{max-height:130px;overflow:auto;font-size:12px;line-height:1.8;color:#d5deeb}
.price{font-size:18px;font-weight:bold}
</style>
</head>
<body>
<header>
 <div>
  <h2>V9.0 QUANT</h2>
  <div class="small">OKX 永续合约 · 高频模拟交易</div>
 </div>
 <span id="status" class="yellow">正在连接行情</span>
</header>

<div class="grid">
 <div class="panel">
  <div class="small">模拟账户余额</div>
  <div class="value" id="balance">10,000.00 U</div>
 </div>
 <div class="panel">
  <div class="small">累计模拟盈亏</div>
  <div class="value" id="totalPnl">0.00 U</div>
 </div>
 <div class="panel">
  <div class="small">当前持仓</div>
  <div class="value" id="positionCount">0</div>
 </div>
 <div class="panel">
  <div class="small">今日模拟成交</div>
  <div class="value" id="tradeCount">0</div>
 </div>
</div>

<div class="panel">
 <div class="row">
  <b>交易参数</b><span class="small">可调整</span>
 </div>
 <p>每笔保证金：<input id="margin" type="number" value="200"> USDT</p>
 <p>最低杠杆：<input id="minLev" type="number" value="80"></p>
 <p>最高杠杆：<input id="maxLev" type="number" value="150"></p>
 <p>止损比例：<input id="sl" type="number" value="2" step=".1"> %</p>
 <p>止盈比例：<input id="tp" type="number" value="4" step=".1"> %</p>
 <p>每分钟最多开仓：<input id="maxTrades" type="number" value="3" min="1" max="3"></p>
 <div class="row">
  <button id="startBtn" onclick="startBot()">启动模拟</button>
  <button class="stop" onclick="stopBot()">停止模拟</button>
 </div>
 <div class="small" style="margin-top:10px">仅模拟交易。每分钟 1–3 单是目标上限，不保证每分钟都有交易机会。</div>
</div>

<div class="panel">
 <b>实时行情</b>
 <table>
 <thead><tr><th>币种</th><th>最新价格</th><th>资金费率</th><th>方向</th></tr></thead>
 <tbody id="market"></tbody>
 </table>
</div>

<div class="panel">
 <div class="row"><b>当前持仓</b><span class="small">实时模拟盈亏</span></div>
 <div id="positions" class="small" style="margin-top:10px">暂无持仓</div>
</div>

<div class="panel">
 <div class="row"><b>交易记录</b><span class="small">最新记录在前</span></div>
 <div style="overflow-x:auto">
 <table>
 <thead><tr><th>币种</th><th>方向</th><th>开仓价</th><th>平仓价</th><th>盈亏</th><th>原因</th></tr></thead>
 <tbody id="history"></tbody>
 </table>
 </div>
</div>

<div class="panel">
 <b>系统运行日志</b>
 <div id="logs"></div>
</div>

<script>
const symbols=["BTC-USDT-SWAP","ETH-USDT-SWAP","SOL-USDT-SWAP","BNB-USDT-SWAP","XRP-USDT-SWAP"];
const market={};
const positions=[];
const history=[];
let running=false;
let timer=null;
let marketTimer=null;
let totalPnl=0;
let balance=10000;
let minuteCount=0;
let minuteKey="";
let busy=false;

function log(s){
 const el=document.getElementById("logs");
 el.innerHTML="<div>"+new Date().toLocaleTimeString()+"　"+s+"</div>"+el.innerHTML;
}
function num(id){return Number(document.getElementById(id).value)}
function fmt(n){return Number(n).toLocaleString("en-US",{maximumFractionDigits:4})}
function lev(){return Math.floor(Math.random()*(num("maxLev")-num("minLev")+1))+num("minLev")}
function color(n){return n>=0?"green":"red"}

async function api(path){
 const r=await fetch("https://www.okx.com"+path);
 if(!r.ok)throw new Error("HTTP "+r.status);
 const j=await r.json();
 if(j.code!=="0")throw new Error(j.msg||"OKX接口错误");
 return j.data;
}

async function loadMarket(){
 try{
  const data=await api("/api/v5/market/tickers?instType=SWAP");
  for(const s of symbols){
   const x=data.find(v=>v.instId===s);
   if(!x)continue;
   market[s]=market[s]||{};
   market[s].price=Number(x.last);
   market[s].volume=Number(x.volCcy24h);
   market[s].high=Number(x.high24h);
   market[s].low=Number(x.low24h);
  }
  document.getElementById("status").textContent="OKX 行情正常";
  document.getElementById("status").className="green";
  renderMarket();
  renderPositions();
 }catch(e){
  document.getElementById("status").textContent="行情连接失败";
  document.getElementById("status").className="red";
  log("行情读取失败："+e.message);
 }
}

async function loadIndicators(s){
 const [candles,funding,oi]=await Promise.all([
  api("/api/v5/market/candles?instId="+s+"&bar=1m&limit=60"),
  api("/api/v5/public/funding-rate?instId="+s),
  api("/api/v5/public/open-interest?instType=SWAP&instId="+s)
 ]);
 const closes=candles.map(x=>Number(x[4])).reverse();
 const volumes=candles.map(x=>Number(x[5])).reverse();
 const ema=(arr,p)=>{
  const k=2/(p+1);let v=arr.slice(0,p).reduce((a,b)=>a+b,0)/p;
  for(let i=p;i<arr.length;i++)v=arr[i]*k+v*(1-k);
  return v;
 };
 let gains=0,losses=0;
 for(let i=closes.length-14;i<closes.length;i++){
  const d=closes[i]-closes[i-1];
  if(d>0)gains+=d;else losses-=d;
 }
 const rsi=losses===0?100:100-100/(1+gains/losses);
 const e9=ema(closes,9),e21=ema(closes,21);
 const momentum=(closes.at(-1)-closes.at(-5))/closes.at(-5)*100;
 const avgVol=volumes.slice(-20).reduce((a,b)=>a+b,0)/20;
 return {
  closes,rsi,e9,e21,momentum,
  volumeRatio:volumes.at(-1)/Math.max(avgVol,1),
  funding:Number(funding[0]?.fundingRate||0),
  oi:Number(oi[0]?.oi||0)
 };
}

function signal(d){
 let score=0;
 if(d.e9>d.e21)score++;
 if(d.e9<d.e21)score--;
 if(d.momentum>0.025)score++;
 if(d.momentum< -0.025)score--;
 if(d.rsi>52&&d.rsi<75)score++;
 if(d.rsi<48&&d.rsi>25)score--;
 if(d.volumeRatio>1.05)score+=Math.sign(d.momentum);
 if(score>=2)return "LONG";
 if(score<=-2)return "SHORT";
 return "WAIT";
}

async function scan(){
 if(!running||busy)return;
 busy=true;
 try{
  const now=new Date();
  const key=now.getHours()+":"+now.getMinutes();
  if(key!==minuteKey){minuteKey=key;minuteCount=0}
  for(const s of symbols){
   const d=await loadIndicators(s);
   market[s].direction=signal(d);
   market[s].funding=d.funding;
   market[s].oi=d.oi;
   market[s].rsi=d.rsi;
   market[s].momentum=d.momentum;
   market[s].volumeRatio=d.volumeRatio;
   const p=positions.find(x=>x.symbol===s);
   if(p)checkExit(p);
   else if(minuteCount<num("maxTrades")&&market[s].direction!=="WAIT"){
    openPosition(s,market[s].direction);
    minuteCount++;
   }
  }
  renderMarket();
  renderPositions();
 }catch(e){log("扫描异常："+e.message)}
 busy=false;
}

function openPosition(s,dir){
 const margin=num("margin");
 const leverage=lev();
 if(margin<=0||balance<margin){log("余额不足，无法开仓");return}
 const price=market[s]?.price;
 if(!price)return;
 const p={
  symbol:s,dir,entry:price,price,margin,leverage,
  notional:margin*leverage,
  time:Date.now()
 };
 positions.push(p);
 log("模拟开仓："+s+" "+(dir==="LONG"?"做多":"做空")+"，杠杆 "+leverage+"倍");
 renderPositions();
}

function checkExit(p){
 const price=market[p.symbol]?.price;
 if(!price)return;
 p.price=price;
 const change=p.dir==="LONG"?(price-p.entry)/p.entry:(p.entry-price)/p.entry;
 const pnl=p.notional*change;
 const liquidationMove=0.85/p.leverage;
 let reason="";
 if(change>=num("tp")/100)reason="止盈";
 else if(change<=-num("sl")/100)reason="止损";
 else if(change<=-liquidationMove)reason="模拟强平";
 if(reason)closePosition(p,price,pnl,reason);
}

function closePosition(p,price,pnl,reason){
 const i=positions.indexOf(p);
 if(i<0)return;
 positions.splice(i,1);
 totalPnl+=pnl;
 balance+=pnl;
 history.unshift({
  symbol:p.symbol,dir:p.dir,entry:p.entry,exit:price,pnl,reason
 });
 history.splice(50);
 log(p.symbol+" 平仓："+reason+"，盈亏 "+fmt(pnl)+" U");
 renderAll();
}

function renderMarket(){
 document.getElementById("market").innerHTML=symbols.map(s=>{
  const m=market[s]||{};
  const dir=m.direction||"等待";
  return `<tr>
  <td>${s.replace("-USDT-SWAP","")}</td>
  <td class="price">${m.price?fmt(m.price):"--"}</td>
  <td>${m.funding!==undefined?(m.funding*100).toFixed(4)+"%":"--"}</td>
  <td>${dir==="LONG"?'<span class="tag long">做多</span>':dir==="SHORT"?'<span class="tag short">做空</span>':'等待'}</td>
  </tr>`;
 }).join("");
}

function renderPositions(){
 const el=document.getElementById("positions");
 if(!positions.length){el.textContent="暂无持仓";return}
 el.innerHTML=positions.map(p=>{
  const price=market[p.symbol]?.price||p.price;
  const change=p.dir==="LONG"?(price-p.entry)/p.entry:(p.entry-price)/p.entry;
  const pnl=p.notional*change;
  return `<div class="panel">
  <div class="row"><b>${p.symbol}</b><span class="tag ${p.dir==="LONG"?"long":"short"}">${p.dir==="LONG"?"做多":"做空"}</span></div>
  <p>入场价：${fmt(p.entry)}　现价：${fmt(price)}</p>
  <p>保证金：${p.margin} U　杠杆：${p.leverage}倍</p>
  <p class="${color(pnl)}">浮动盈亏：${fmt(pnl)} U</p>
  </div>`;
 }).join("");
}

function renderHistory(){
 document.getElementById("history").innerHTML=history.map(h=>
 `<tr>
 <td>${h.symbol.split("-")[0]}</td>
 <td><span class="tag ${h.dir==="LONG"?"long":"short"}">${h.dir==="LONG"?"做多":"做空"}</span></td>
 <td>${fmt(h.entry)}</td><td>${fmt(h.exit)}</td>
 <td class="${color(h.pnl)}">${fmt(h.pnl)} U</td><td>${h.reason}</td>
 </tr>`).join("")||'<tr><td colspan="6">暂无交易记录</td></tr>';
}

function renderAll(){
 document.getElementById("balance").textContent=fmt(balance)+" U";
 const t=document.getElementById("totalPnl");
 t.textContent=(totalPnl>=0?"+":"")+fmt(totalPnl)+" U";
 t.className="value "+color(totalPnl);
 document.getElementById("positionCount").textContent=positions.length;
 document.getElementById("tradeCount").textContent=history.length;
 renderPositions();
 renderHistory();
}

function startBot(){
 if(running)return;
 running=true;
 document.getElementById("startBtn").disabled=true;
 log("模拟策略已启动");
 loadMarket();
 scan();
 timer=setInterval(scan,10000);
}
function stopBot(){
 running=false;
 clearInterval(timer);
 document.getElementById("startBtn").disabled=false;
 log("模拟策略已停止；现有持仓保留");
}

loadMarket();
marketTimer=setInterval(loadMarket,3000);
renderAll();
</script>
</body>
</html>


