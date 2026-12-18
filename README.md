btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V9.1</title>
<script src="https://unpkg.com/lightweight-charts@4.2.2/dist/lightweight-charts.standalone.production.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080c12;color:#fff;font-family:Arial,"Microsoft YaHei",sans-serif;padding:14px}
header,.row{display:flex;align-items:center;justify-content:space-between;gap:10px}
header{margin-bottom:14px}
h2{font-size:21px;margin:0}
.panel{background:#111923;border:1px solid #283444;border-radius:10px;padding:13px;margin-bottom:11px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.muted{color:#c3cedb;font-size:13px}
.value{font-size:22px;font-weight:700;margin-top:7px}
.green{color:#20e69a!important}
.red{color:#ff5968!important}
.white{color:#fff!important}
.yellow{color:#ffd166}
button,select,input{background:#172333;color:#fff;border:1px solid #40516a;border-radius:7px;padding:9px;font-size:14px}
button{cursor:pointer}
button.active{background:#1767c9;border-color:#398cff}
button:disabled{opacity:.45}
.controls{display:flex;flex-wrap:wrap;gap:6px;margin:10px 0}
#chart{height:290px;width:100%}
table{width:100%;border-collapse:collapse;font-size:13px}
th,td{padding:10px 6px;text-align:left;border-bottom:1px solid #344154;white-space:nowrap;color:#fff}
th{color:#dce6f2}
.scroll{overflow-x:auto}
.tag{display:inline-block;padding:4px 7px;border-radius:5px;font-weight:bold}
.long{background:#124b39;color:#54efad}
.short{background:#59232d;color:#ff8c98}
#logs{max-height:210px;overflow:auto;font-size:13px;line-height:1.8;color:#fff}
.logline{border-bottom:1px solid #293444;padding:4px 0}
input{width:75px}
button.primary{background:#1767c9}
button.danger{background:#a42b3a}
.smalltitle{font-size:15px;font-weight:bold}
hr{border:0;border-top:1px solid #2b3748;margin:12px 0}
</style>
</head>
<body>

<header>
 <div>
  <h2>QUANT V9.1</h2>
  <div class="muted">OKX 永续合约 · 模拟交易</div>
 </div>
 <div id="status" class="yellow">正在连接</div>
</header>

<div class="grid">
 <div class="panel">
  <div class="muted">模拟账户余额</div>
  <div class="value" id="balance">10,000.00 U</div>
 </div>
 <div class="panel">
  <div class="muted">累计盈亏（含浮盈）</div>
  <div class="value" id="totalPnl">0.00 U</div>
 </div>
 <div class="panel">
  <div class="muted">已实现盈亏</div>
  <div class="value" id="realized">0.00 U</div>
 </div>
 <div class="panel">
  <div class="muted">持仓浮动盈亏</div>
  <div class="value" id="floating">0.00 U</div>
 </div>
</div>

<div class="panel">
 <div class="row">
  <div class="smalltitle">实时行情</div>
  <div class="muted" id="updated">等待数据</div>
 </div>
 <div class="scroll">
  <table>
   <thead><tr><th>币种</th><th>最新价格</th><th>24H成交量</th><th>信号</th></tr></thead>
   <tbody id="marketRows"></tbody>
  </table>
 </div>
</div>

<div class="panel">
 <div class="row">
  <div class="smalltitle">K线图</div>
  <div id="chartSymbol" class="muted">BTC-USDT-SWAP</div>
 </div>
 <div class="controls" id="coinButtons">
  <button class="active" data-symbol="BTC-USDT-SWAP">BTC</button>
  <button data-symbol="ETH-USDT-SWAP">ETH</button>
  <button data-symbol="SOL-USDT-SWAP">SOL</button>
  <button data-symbol="BNB-USDT-SWAP">BNB</button>
  <button data-symbol="XRP-USDT-SWAP">XRP</button>
 </div>
 <div class="controls" id="periodButtons">
  <button class="active" data-period="1m">1分钟</button>
  <button data-period="5m">5分钟</button>
  <button data-period="15m">15分钟</button>
  <button data-period="1H">1小时</button>
 </div>
 <div id="chart"></div>
 <div class="muted" id="chartStatus">正在读取K线</div>
</div>

<div class="panel">
 <div class="smalltitle">模拟交易设置</div>
 <div class="controls">
  <label>保证金 <input id="margin" type="number" value="200"></label>
  <label>最低杠杆 <input id="minLev" type="number" value="80"></label>
  <label>最高杠杆 <input id="maxLev" type="number" value="150"></label>
 </div>
 <div class="controls">
  <label>止损% <input id="sl" type="number" value="2" step=".1"></label>
  <label>止盈% <input id="tp" type="number" value="4" step=".1"></label>
  <label>每分钟上限 <input id="maxTrades" type="number" value="3" min="1" max="3"></label>
 </div>
 <div class="row">
  <button class="primary" id="startBtn">启动模拟</button>
  <button class="danger" id="stopBtn">停止模拟</button>
 </div>
 <div class="muted" style="margin-top:10px">
  扫描间隔10秒；每分钟最多开仓3笔。没有合适信号时不会强行开仓。
 </div>
</div>

<div class="panel">
 <div class="row">
  <div class="smalltitle">当前持仓</div>
  <div class="muted" id="positionCount">0笔</div>
 </div>
 <div class="scroll">
  <table>
   <thead><tr><th>币种</th><th>方向</th><th>入场价</th><th>现价</th><th>杠杆</th><th>浮盈亏</th></tr></thead>
   <tbody id="positionRows"><tr><td colspan="6">暂无持仓</td></tr></tbody>
  </table>
 </div>
</div>

<div class="panel">
 <div class="row">
  <div class="smalltitle">交易记录</div>
  <button id="clearHistory">清空记录</button>
 </div>
 <div class="scroll">
  <table>
   <thead><tr><th>时间</th><th>币种</th><th>方向</th><th>开仓价</th><th>平仓价</th><th>盈亏</th><th>原因</th></tr></thead>
   <tbody id="historyRows"><tr><td colspan="7">暂无交易记录</td></tr></tbody>
  </table>
 </div>
</div>

<div class="panel">
 <div class="row">
  <div class="smalltitle">运行日志</div>
  <button id="clearLogs">清空日志</button>
 </div>
 <div id="logs">等待启动……</div>
</div>

<script>
const symbols=[
 "BTC-USDT-SWAP","ETH-USDT-SWAP","SOL-USDT-SWAP",
 "BNB-USDT-SWAP","XRP-USDT-SWAP"
];

let prices={};
let signals={};
let positions=[];
let history=[];
let realized=0;
let running=false;
let scanTimer=null;
let priceTimer=null;
let candleTimer=null;
let selectedSymbol="BTC-USDT-SWAP";
let selectedPeriod="1m";
let chart=null;
let candleSeries=null;
let busy=false;
let minuteKey="";
let minuteTrades=0;
let lastOpenTime=0;

const $=id=>document.getElementById(id);
const fmt=n=>Number(n).toLocaleString("en-US",{maximumFractionDigits:5});
const coin=s=>s.split("-")[0];
const apiBase="https://www.okx.com";

function log(message,type="normal"){
 const el=$("logs");
 const line=document.createElement("div");
 line.className="logline";
 const color=type==="good"?"#20e69a":type==="bad"?"#ff5968":"#fff";
 line.style.color=color;
 line.textContent=new Date().toLocaleTimeString()+"  "+message;
 el.prepend(line);
 while(el.children.length>500)el.removeChild(el.lastChild);
}

async function api(path){
 const response=await fetch(apiBase+path);
 if(!response.ok)throw new Error("HTTP "+response.status);
 const result=await response.json();
 if(result.code!=="0")throw new Error(result.msg||"OKX接口错误");
 return result.data;
}

function initChart(){
 if(!window.LightweightCharts){
  $("chartStatus").textContent="K线组件加载失败，请检查网络";
  return;
 }
 chart=LightweightCharts.createChart($("chart"),{
  width:$("chart").clientWidth,
  height:290,
  layout:{background:{color:"#111923"},textColor:"#ffffff"},
  grid:{vertLines:{color:"#263444"},horzLines:{color:"#263444"}},
  rightPriceScale:{borderColor:"#40516a"},
  timeScale:{borderColor:"#40516a",timeVisible:true,secondsVisible:false},
  crosshair:{mode:1}
 });
 candleSeries=chart.addCandlestickSeries({
  upColor:"#20df91",downColor:"#ff5968",
  borderUpColor:"#20df91",borderDownColor:"#ff5968",
  wickUpColor:"#20df91",wickDownColor:"#ff5968"
 });
 window.addEventListener("resize",()=>{
  if(chart)chart.applyOptions({width:$("chart").clientWidth});
 });
}

async function loadCandles(){
 try{
  const data=await api(
   "/api/v5/market/candles?instId="+selectedSymbol+
   "&bar="+selectedPeriod+"&limit=100"
  );
  const candles=data.map(x=>({
   time:Number(x[0])/1000,
   open:Number(x[1]),high:Number(x[2]),
   low:Number(x[3]),close:Number(x[4])
  })).reverse();
  if(candleSeries)candleSeries.setData(candles);
  $("chartStatus").textContent="K线更新："+new Date().toLocaleTimeString();
 }catch(e){
  $("chartStatus").textContent="K线读取失败："+e.message;
 }
}

async function loadPrices(){
 try{
  const data=await api("/api/v5/market/tickers?instType=SWAP");
  for(const s of symbols){
   const item=data.find(x=>x.instId===s);
   if(item){
    prices[s]={
     price:Number(item.last),
     volume:Number(item.volCcy24h),
     high:Number(item.high24h),
     low:Number(item.low24h)
    };
   }
  }
  $("status").textContent="OKX行情正常";
  $("status").className="green";
  $("updated").textContent="更新于 "+new Date().toLocaleTimeString();
  renderMarket();
  updatePnL();
 }catch(e){
  $("status").textContent="行情连接失败";
  $("status").className="red";
  log("行情读取失败："+e.message,"bad");
 }
}

function renderMarket(){
 $("marketRows").innerHTML=symbols.map(s=>{
  const p=prices[s];
  const sig=signals[s]||"等待";
  let label=sig==="LONG"?'<span class="tag long">做多</span>':
   sig==="SHORT"?'<span class="tag short">做空</span>':"观望";
  return `<tr>
   <td>${coin(s)}</td>
   <td>${p?fmt(p.price):"--"}</td>
   <td>${p?fmt(p.volume):"--"}</td>
   <td>${label}</td>
  </tr>`;
 }).join("");
}

async function getIndicators(s){
 const candles=await api(
  "/api/v5/market/candles?instId="+s+"&bar=1m&limit=60"
 );
 const arr=candles.map(x=>({
  close:Number(x[4]),volume:Number(x[5])
 })).reverse();
 const c=arr.map(x=>x.close);
 const v=arr.map(x=>x.volume);
 if(c.length<30)throw new Error("K线数量不足");

 function ema(values,period){
  const k=2/(period+1);
  let value=values.slice(0,period).reduce((a,b)=>a+b,0)/period;
  for(let i=period;i<values.length;i++)value=values[i]*k+value*(1-k);
  return value;
 }
 let gains=0,losses=0;
 for(let i=c.length-14;i<c.length;i++){
  const diff=c[i]-c[i-1];
  if(diff>0)gains+=diff;
  else losses-=diff;
 }
 const rsi=losses===0?100:100-100/(1+gains/losses);
 const fast=ema(c,9);
 const slow=ema(c,21);
 const momentum=(c.at(-1)-c.at(-5))/c.at(-5)*100;
 const avgVolume=v.slice(-20).reduce((a,b)=>a+b,0)/20;
 const volumeRatio=v.at(-1)/Math.max(avgVolume,0.000001);
 return {rsi,fast,slow,momentum,volumeRatio};
}

function getSignal(d){
 let score=0;
 if(d.fast>d.slow)score++;
 if(d.fast<d.slow)score--;
 if(d.momentum>0.025)score++;
 if(d.momentum< -0.025)score--;
 if(d.rsi>52&&d.rsi<75)score++;
 if(d.rsi<48&&d.rsi>25)score--;
 if(d.volumeRatio>1.05)score+=Math.sign(d.momentum);
 if(score>=2)return "LONG";
 if(score<=-2)return "SHORT";
 return "WAIT";
}

function getLeverage(){
 const min=Math.max(1,Number($("minLev").value)||80);
 const max=Math.max(min,Number($("maxLev").value)||150);
 return Math.floor(Math.random()*(max-min+1))+min;
}

function openPosition(s,dir){
 const p=prices[s];
 const margin=Number($("margin").value);
 if(!p||!p.price||margin<=0)return;
 const leverage=getLeverage();
 positions.push({
  symbol:s,dir,entry:p.price,price:p.price,
  margin,leverage,notional:margin*leverage,
  openTime:Date.now()
 });
 lastOpenTime=Date.now();
 log("模拟开仓 "+coin(s)+" "+(dir==="LONG"?"做多":"做空")+
  "，保证金 "+margin+" U，杠杆 "+leverage+"倍","good");
 renderPositions();
}

function calcPnl(p){
 const current=prices[p.symbol]?.price||p.price;
 const change=p.dir==="LONG"?
  (current-p.entry)/p.entry:(p.entry-current)/p.entry;
 const gross=p.notional*change;
 const fee=p.notional*0.0005*2;
 return gross-fee;
}

function checkPositions(){
 [...positions].forEach(p=>{
  const current=prices[p.symbol]?.price;
  if(!current)return;
  p.price=current;
  const change=p.dir==="LONG"?
   (current-p.entry)/p.entry:(p.entry-current)/p.entry;
  const liquidation=0.9/p.leverage;
  let reason="";
  if(change<=-liquidation)reason="模拟强平";
  else if(change<=-Number($("sl").value)/100)reason="止损";
  else if(change>=Number($("tp").value)/100)reason="止盈";
  if(reason)closePosition(p,reason);
 });
}

function closePosition(p,reason){
 const index=positions.indexOf(p);
 if(index<0)return;
 const pnl=calcPnl(p);
 const exit=prices[p.symbol]?.price||p.price;
 positions.splice(index,1);
 realized+=pnl;
 history.unshift({
  time:new Date().toLocaleTimeString(),
  symbol:p.symbol,dir:p.dir,entry:p.entry,exit,pnl,reason
 });
 history=history.slice(0,200);
 saveData();
 log(coin(p.symbol)+" "+reason+"，本次盈亏 "+fmt(pnl)+" U",
  pnl>=0?"good":"bad");
 renderHistory();
 updatePnL();
 renderPositions();
}

function updatePnL(){
 const floating=positions.reduce((sum,p)=>sum+calcPnl(p),0);
 const total=realized+floating;
 $("balance").textContent=fmt(10000+realized)+" U";
 $("realized").textContent=(realized>=0?"+":"")+fmt(realized)+" U";
 $("floating").textContent=(floating>=0?"+":"")+fmt(floating)+" U";
 $("totalPnl").textContent=(total>=0?"+":"")+fmt(total)+" U";
 $("realized").className="value "+(realized>=0?"green":"red");
 $("floating").className="value "+(floating>=0?"green":"red");
 $("totalPnl").className="value "+(total>=0?"green":"red");
 $("positionCount").textContent=positions.length+"笔";
 renderPositions();
}

function renderPositions(){
 if(!positions.length){
  $("positionRows").innerHTML='<tr><td colspan="6">暂无持仓</td></tr>';
  return;
 }
 $("positionRows").innerHTML=positions.map(p=>{
  const pnl=calcPnl(p);
  return `<tr>
   <td>${coin(p.symbol)}</td>
   <td>${p.dir==="LONG"?'<span class="tag long">做多</span>':'<span class="tag short">做空</span>'}</td>
   <td>${fmt(p.entry)}</td>
   <td>${fmt(prices[p.symbol]?.price||p.price)}</td>
   <td>${p.leverage}倍</td>
   <td class="${pnl>=0?"green":"red"}">${fmt(pnl)} U</td>
  </tr>`;
 }).join("");
}

function renderHistory(){
 if(!history.length){
  $("historyRows").innerHTML='<tr><td colspan="7">暂无交易记录</td></tr>';
  return;
 }
 $("historyRows").innerHTML=history.map(h=>`
  <tr>
   <td>${h.time}</td>
   <td>${coin(h.symbol)}</td>
   <td>${h.dir==="LONG"?'<span class="tag long">做多</span>':'<span class="tag short">做空</span>'}</td>
   <td>${fmt(h.entry)}</td>
   <td>${fmt(h.exit)}</td>
   <td class="${h.pnl>=0?"green":"red"}">${fmt(h.pnl)} U</td>
   <td>${h.reason}</td>
  </tr>
 `).join("");
}

async function scan(){
 if(!running||busy)return;
 busy=true;
 const now=new Date();
 const key=now.getHours()+":"+now.getMinutes();
 if(key!==minuteKey){minuteKey=key;minuteTrades=0}
 try{
  for(const s of symbols){
   if(!running)break;
   try{
    const d=await getIndicators(s);
    const sig=getSignal(d);
    signals[s]=sig;
    if(positions.some(p=>p.symbol===s))continue;
    const cap=Math.min(3,Math.max(1,Number($("maxTrades").value)||3));
    if(sig!=="WAIT"&&minuteTrades<cap&&Date.now()-lastOpenTime>=8000){
     openPosition(s,sig);
     minuteTrades++;
    }
   }catch(e){
    log(coin(s)+" 指标读取失败："+e.message,"bad");
   }
  }
  checkPositions();
  renderMarket();
  updatePnL();
  log("本轮扫描完成；本分钟已开仓 "+minuteTrades+" 笔");
 }finally{
  busy=false;
 }
}

function startBot(){
 if(running)return;
 running=true;
 $("startBtn").disabled=true;
 log("模拟策略启动");
 loadPrices();
 scan();
 scanTimer=setInterval(scan,10000);
}

function stopBot(){
 running=false;
 clearInterval(scanTimer);
 $("startBtn").disabled=false;
 log("模拟策略已停止；未平仓持仓继续保留");
}

function saveData(){
 try{
  localStorage.setItem("quant91",JSON.stringify({
   realized,history
  }));
 }catch(e){}
}

function restoreData(){
 try{
  const saved=JSON.parse(localStorage.getItem("quant91")||"{}");
  realized=Number(saved.realized)||0;
  history=Array.isArray(saved.history)?saved.history:[];
 }catch(e){}
 renderHistory();
 updatePnL();
}

$("startBtn").onclick=startBot;
$("stopBtn").onclick=stopBot;

$("clearHistory").onclick=()=>{
 if(confirm("确定清空交易记录？")){
  history=[];
  renderHistory();
  saveData();
  log("交易记录已清空");
 }
};

$("clearLogs").onclick=()=>{$("logs").innerHTML="";};

$("coinButtons").querySelectorAll("button").forEach(btn=>{
 btn.onclick=()=>{
  selectedSymbol=btn.dataset.symbol;
  $("coinButtons").querySelectorAll("button").forEach(x=>x.classList.remove("active"));
  btn.classList.add("active");
  $("chartSymbol").textContent=selectedSymbol;
  loadCandles();
 };
});

$("periodButtons").querySelectorAll("button").forEach(btn=>{
 btn.onclick=()=>{
  selectedPeriod=btn.dataset.period;
  $("periodButtons").querySelectorAll("button").forEach(x=>x.classList.remove("active"));
  btn.classList.add("active");
  loadCandles();
 };
});

initChart();
restoreData();
loadPrices();
loadCandles();

priceTimer=setInterval(()=>{
 loadPrices();
 checkPositions();
 updatePnL();
},3000);

candleTimer=setInterval(loadCandles,15000);
</script>
</body>
</html>

