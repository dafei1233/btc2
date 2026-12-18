btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V9.2</title>
<script src="https://unpkg.com/lightweight-charts@4.2.2/dist/lightweight-charts.standalone.production.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#000;color:#fff;font-family:Arial,"Microsoft YaHei",sans-serif;padding:12px}
header,.row{display:flex;align-items:center;justify-content:space-between;gap:10px}
header{margin-bottom:14px}
h2{font-size:22px;margin:0;color:#fff}
.panel{background:#080808;border:1px solid #333;border-radius:8px;padding:13px;margin-bottom:11px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.muted{color:#e0e0e0;font-size:13px}
.value{font-size:22px;font-weight:800;margin-top:7px;color:#fff}
.green{color:#00ff91!important}
.red{color:#ff4055!important}
.white{color:#fff!important}
.yellow{color:#ffd166!important}
button,select,input{background:#171717;color:#fff;border:1px solid #555;border-radius:6px;padding:9px;font-size:14px}
button{cursor:pointer;font-weight:700}
button.active,button.primary{background:#145cbd;border-color:#398cff}
button.danger{background:#8d1828;border-color:#d33}
button:disabled{opacity:.45}
.controls{display:flex;flex-wrap:wrap;gap:6px;margin:10px 0}
#chart{height:290px;width:100%}
table{width:100%;border-collapse:collapse;font-size:14px}
th,td{padding:11px 7px;text-align:left;border-bottom:1px solid #333;white-space:nowrap;color:#fff!important;font-weight:600}
th{color:#fff!important;background:#111;font-size:13px}
.scroll{overflow-x:auto}
.tag{display:inline-block;padding:4px 8px;border-radius:4px;font-weight:800}
.long{background:#06452d;color:#00ff91}
.short{background:#651622;color:#ff6678}
#logs{max-height:240px;overflow:auto;font-size:13px;line-height:1.8;color:#fff}
.logline{border-bottom:1px solid #292929;padding:4px 0;color:#fff}
input{width:75px}
.smalltitle{font-size:16px;font-weight:800;color:#fff}
hr{border:0;border-top:1px solid #333;margin:12px 0}
.stat{font-size:13px;color:#fff;margin-top:8px}
.score{font-weight:800}
.note{font-size:12px;color:#ddd;line-height:1.7}
</style>
</head>
<body>

<header>
 <div>
  <h2>QUANT V9.2</h2>
  <div class="muted">OKX 永续合约 · 双向模拟量化</div>
 </div>
 <div id="status" class="yellow">正在连接</div>
</header>

<div class="grid">
 <div class="panel">
  <div class="muted">账户总权益</div>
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
 <div class="smalltitle">多空统计</div>
 <div class="grid">
  <div>
   <div class="muted">做多次数</div>
   <div class="value green" id="longCount">0</div>
  </div>
  <div>
   <div class="muted">做空次数</div>
   <div class="value red" id="shortCount">0</div>
  </div>
  <div>
   <div class="muted">做多胜率</div>
   <div class="value" id="longWin">0%</div>
  </div>
  <div>
   <div class="muted">做空胜率</div>
   <div class="value" id="shortWin">0%</div>
  </div>
 </div>
 <div class="stat" id="directionStatus">等待策略扫描</div>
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
  <div class="muted" id="chartSymbol">BTC-USDT-SWAP</div>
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
 <div class="note" style="margin-top:10px">
  每10秒扫描一次；每分钟最多开仓3笔。多空独立评分，信号不足则观望。刷新后恢复账户，但不会自动开新仓。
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
const STORAGE_KEY="quant92_full_state";

let prices={};
let signals={};
let scores={};
let positions=[];
let history=[];
let logs=[];
let realized=0;
let running=false;
let scanTimer=null;
let selectedSymbol="BTC-USDT-SWAP";
let selectedPeriod="1m";
let chart=null;
let candleSeries=null;
let busy=false;
let minuteKey="";
let minuteTrades=0;
let lastOpenTime=0;
let lastScanTime=0;
let initialBalance=10000;

const $=id=>document.getElementById(id);
const fmt=n=>Number(n||0).toLocaleString("en-US",{minimumFractionDigits:2,maximumFractionDigits:5});
const coin=s=>s.split("-")[0];
const apiBase="https://www.okx.com";

function saveData(){
 try{
  localStorage.setItem(STORAGE_KEY,JSON.stringify({
   version:92,
   initialBalance,
   realized,
   positions,
   history:history.slice(0,200),
   logs:logs.slice(0,500),
   settings:{
    margin:$("margin").value,
    minLev:$("minLev").value,
    maxLev:$("maxLev").value,
    sl:$("sl").value,
    tp:$("tp").value,
    maxTrades:$("maxTrades").value
   },
   selectedSymbol,
   selectedPeriod,
   minuteKey,
   minuteTrades,
   lastOpenTime
  }));
 }catch(e){
  console.error("保存失败",e);
 }
}

function restoreData(){
 try{
  const saved=JSON.parse(localStorage.getItem(STORAGE_KEY)||"null");
  if(!saved)return;

  if(Number(saved.version)!==92){
   log("检测到旧版本数据，保留原有V9.1记录；新版本从新账户开始。");
   return;
  }

  initialBalance=Number(saved.initialBalance)||10000;
  realized=Number(saved.realized)||0;
  positions=Array.isArray(saved.positions)?saved.positions:[];
  history=Array.isArray(saved.history)?saved.history:[];
  logs=Array.isArray(saved.logs)?saved.logs:[];

  if(saved.settings){
   Object.keys(saved.settings).forEach(k=>{
    if($(k))$(k).value=saved.settings[k];
   });
  }

  if(symbols.includes(saved.selectedSymbol))selectedSymbol=saved.selectedSymbol;
  if(["1m","5m","15m","1H"].includes(saved.selectedPeriod))selectedPeriod=saved.selectedPeriod;

  minuteKey=saved.minuteKey||"";
  minuteTrades=Number(saved.minuteTrades)||0;
  lastOpenTime=Number(saved.lastOpenTime)||0;

  $("coinButtons").querySelectorAll("button").forEach(b=>{
   b.classList.toggle("active",b.dataset.symbol===selectedSymbol);
  });
  $("periodButtons").querySelectorAll("button").forEach(b=>{
   b.classList.toggle("active",b.dataset.period===selectedPeriod);
  });
  $("chartSymbol").textContent=selectedSymbol;

  $("logs").innerHTML="";
  logs.forEach(item=>addLogToPage(item.message,item.time,item.type));

  log("已恢复本地账户、持仓、交易记录和运行日志。");
 }catch(e){
  console.error("恢复数据失败",e);
 }
}

function addLogToPage(message,time,type){
 const el=$("logs");
 const line=document.createElement("div");
 line.className="logline";
 line.style.color=type==="good"?"#00ff91":type==="bad"?"#ff4055":"#fff";
 line.textContent=(time||new Date().toLocaleTimeString())+"  "+message;
 el.prepend(line);
 while(el.children.length>500)el.removeChild(el.lastChild);
}

function log(message,type="normal"){
 const item={
  time:new Date().toLocaleTimeString(),
  message:String(message),
  type
 };
 logs.unshift(item);
 logs=logs.slice(0,500);
 addLogToPage(item.message,item.time,item.type);
 saveData();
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
  layout:{background:{color:"#000000"},textColor:"#ffffff"},
  grid:{vertLines:{color:"#222"},horzLines:{color:"#222"}},
  rightPriceScale:{borderColor:"#555"},
  timeScale:{borderColor:"#555",timeVisible:true,secondsVisible:false},
  crosshair:{mode:1}
 });
 candleSeries=chart.addCandlestickSeries({
  upColor:"#00df91",downColor:"#ff4055",
  borderUpColor:"#00df91",borderDownColor:"#ff4055",
  wickUpColor:"#00df91",wickDownColor:"#ff4055"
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
  checkPositions();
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

function ema(values,period){
 const k=2/(period+1);
 let value=values.slice(0,period).reduce((a,b)=>a+b,0)/period;
 for(let i=period;i<values.length;i++){
  value=values[i]*k+value*(1-k);
 }
 return value;
}

async function getIndicators(s){
 const candles=await api(
  "/api/v5/market/candles?instId="+s+"&bar=1m&limit=80"
 );

 // OKX返回数据通常是倒序；只使用已经收盘的K线
 const arr=candles
  .filter(x=>String(x[8])==="1")
  .map(x=>({close:Number(x[4]),volume:Number(x[5])}))
  .reverse();

 const c=arr.map(x=>x.close);
 const v=arr.map(x=>x.volume);
 if(c.length<30)throw new Error("已收盘K线数量不足");

 const fast=ema(c,9);
 const slow=ema(c,21);
 const previousFast=ema(c.slice(0,-3),9);
 const previousSlow=ema(c.slice(0,-3),21);

 let gains=0,losses=0;
 for(let i=c.length-14;i<c.length;i++){
  const diff=c[i]-c[i-1];
  if(diff>0)gains+=diff;
  else losses-=diff;
 }
 const rsi=losses===0?100:100-100/(1+gains/losses);
 const momentum=(c[c.length-1]-c[c.length-5])/c[c.length-5]*100;
 const avgVolume=v.slice(-21,-1).reduce((a,b)=>a+b,0)/20;
 const volumeRatio=v[v.length-1]/Math.max(avgVolume,0.000001);

 return {rsi,fast,slow,previousFast,previousSlow,momentum,volumeRatio};
}

// 独立计算多头与空头分数，规则完全对称
function getSignal(d){
 let longScore=0;
 let shortScore=0;

 if(d.fast>d.slow)longScore+=2;
 if(d.fast<d.slow)shortScore+=2;

 if(d.fast>d.previousFast)longScore++;
 if(d.fast<d.previousFast)shortScore++;

 if(d.slow>d.previousSlow)longScore++;
 if(d.slow<d.previousSlow)shortScore++;

 if(d.momentum>0.025)longScore+=2;
 if(d.momentum< -0.025)shortScore+=2;

 if(d.rsi>50&&d.rsi<70)longScore+=2;
 if(d.rsi<50&&d.rsi>30)shortScore+=2;

 if(d.volumeRatio>1.05){
  if(d.momentum>0)longScore++;
  if(d.momentum<0)shortScore++;
 }

 scores[currentScanningSymbol]={longScore,shortScore};

 if(longScore>=5&&longScore-shortScore>=2)return "LONG";
 if(shortScore>=5&&shortScore-longScore>=2)return "SHORT";
 return "WAIT";
}

let currentScanningSymbol="";

function getLeverage(){
 const min=Math.max(1,Number($("minLev").value)||80);
 const max=Math.max(min,Number($("maxLev").value)||150);
 return Math.floor(Math.random()*(max-min+1))+min;
}

function openPosition(s,dir){
 const p=prices[s];
 const margin=Number($("margin").value);
 if(!p||!p.price||margin<=0)return;

 if(positions.some(x=>x.symbol===s))return;

 const occupied=positions.reduce((sum,x)=>sum+x.margin,0);
 const available=initialBalance+realized-occupied;
 if(margin>available){
  log("可用模拟资金不足，暂不为"+coin(s)+"开仓","bad");
  return;
 }

 const leverage=getLeverage();
 positions.push({
  symbol:s,dir,entry:p.price,price:p.price,
  margin,leverage,notional:margin*leverage,
  openTime:Date.now()
 });

 lastOpenTime=Date.now();
 log("模拟开仓 "+coin(s)+" "+(dir==="LONG"?"做多":"做空")+
  "，保证金 "+margin+" U，杠杆 "+leverage+"倍",
  dir==="LONG"?"good":"bad");
 saveData();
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

  // 简化强平模型：仅用于模拟风险提示，不代表交易所真实强平价格
  const liquidation=0.9/p.leverage;
  let reason="";

  if(change<=-liquidation)reason="模拟强平";
  else if(change<=-Number($("sl").value)/100)reason="止损";
  else if(change>=Number($("tp").value)/100)reason="止盈";

  if(reason)closePosition(p,reason);
 });
 saveData();
}

function closePosition(p,reason){
 const index=positions.indexOf(p);
 if(index<0)return;

 const pnl=calcPnl(p);
 const exit=prices[p.symbol]?.price||p.price;
 positions.splice(index,1);
 realized+=pnl;

 history.unshift({
  time:new Date().toLocaleString(),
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
 const occupied=positions.reduce((sum,p)=>sum+p.margin,0);
 const equity=initialBalance+realized+floating;

 $("balance").textContent=fmt(equity)+" U";
 $("realized").textContent=(realized>=0?"+":"")+fmt(realized)+" U";
 $("floating").textContent=(floating>=0?"+":"")+fmt(floating)+" U";
 $("totalPnl").textContent=(total>=0?"+":"")+fmt(total)+" U";

 $("realized").className="value "+(realized>=0?"green":"red");
 $("floating").className="value "+(floating>=0?"green":"red");
 $("totalPnl").className="value "+(total>=0?"green":"red");
 $("balance").className="value "+(equity>=initialBalance?"green":"red");

 $("positionCount").textContent=positions.length+"笔";
 renderPositions();
 updateDirectionStats();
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

function updateDirectionStats(){
 const longTrades=history.filter(x=>x.dir==="LONG");
 const shortTrades=history.filter(x=>x.dir==="SHORT");

 const longWins=longTrades.filter(x=>x.pnl>0).length;
 const shortWins=shortTrades.filter(x=>x.pnl>0).length;

 $("longCount").textContent=longTrades.length;
 $("shortCount").textContent=shortTrades.length;
 $("longWin").textContent=(longTrades.length?fmt(longWins/longTrades.length*100):"0")+"%";
 $("shortWin").textContent=(shortTrades.length?fmt(shortWins/shortTrades.length*100):"0")+"%";

 const total=longTrades.length+shortTrades.length;
 if(total>=6){
  const ratio=longTrades.length/total;
  if(ratio>0.75)$("directionStatus").textContent="提醒：历史做多比例偏高，请检查市场趋势及策略信号。";
  else if(ratio<0.25)$("directionStatus").textContent="提醒：历史做空比例偏高，请检查市场趋势及策略信号。";
  else $("directionStatus").textContent="多空交易比例目前较为均衡。";
 }else{
  $("directionStatus").textContent="交易样本不足，暂不判断多空偏向。";
 }
}

async function scan(){
 if(!running||busy)return;
 busy=true;

 const now=new Date();
 const key=now.getHours()+":"+now.getMinutes();
 if(key!==minuteKey){
  minuteKey=key;
  minuteTrades=0;
 }

 try{
  for(const s of symbols){
   if(!running)break;

   try{
    currentScanningSymbol=s;
    const d=await getIndicators(s);
    const sig=getSignal(d);
    signals[s]=sig;

    const score=scores[s]||{longScore:0,shortScore:0};

    if(positions.some(p=>p.symbol===s))continue;

    const cap=Math.min(3,Math.max(1,Number($("maxTrades").value)||3));

    if(sig!=="WAIT"&&minuteTrades<cap&&Date.now()-lastOpenTime>=8000){
     openPosition(s,sig);
     minuteTrades++;
    }

    log(coin(s)+" 扫描：多头"+score.longScore+
     "分 / 空头"+score.shortScore+"分 / "+sig);
   }catch(e){
    log(coin(s)+" 指标读取失败："+e.message,"bad");
   }
  }

  checkPositions();
  renderMarket();
  updatePnL();
  log("本轮扫描完成；本分钟已开仓 "+minuteTrades+" 笔");
  saveData();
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
 saveData();
}

$("startBtn").onclick=startBot;
$("stopBtn").onclick=stopBot;

$("clearHistory").onclick=()=>{
 if(confirm("确定清空交易记录？")){
  history=[];
  renderHistory();
  updateDirectionStats();
  saveData();
  log("交易记录已清空");
 }
};

$("clearLogs").onclick=()=>{
 if(confirm("确定清空运行日志？")){
  logs=[];
  $("logs").innerHTML="";
  saveData();
 }
};

$("coinButtons").querySelectorAll("button").forEach(btn=>{
 btn.onclick=()=>{
  selectedSymbol=btn.dataset.symbol;
  $("coinButtons").querySelectorAll("button").forEach(x=>x.classList.remove("active"));
  btn.classList.add("active");
  $("chartSymbol").textContent=selectedSymbol;
  loadCandles();
  saveData();
 };
});

$("periodButtons").querySelectorAll("button").forEach(btn=>{
 btn.onclick=()=>{
  selectedPeriod=btn.dataset.period;
  $("periodButtons").querySelectorAll("button").forEach(x=>x.classList.remove("active"));
  btn.classList.add("active");
  loadCandles();
  saveData();
 };
});

["margin","minLev","maxLev","sl","tp","maxTrades"].forEach(id=>{
 $(id).addEventListener("change",()=>{
  saveData();
  log("交易设置已保存");
 });
});

initChart();
restoreData();
renderHistory();
updatePnL();
loadPrices();
loadCandles();

setInterval(()=>{
 loadPrices();
},3000);

setInterval(()=>{
 loadCandles();
},15000);

// 页面关闭或刷新前保存账户状态
window.addEventListener("beforeunload",saveData);
</script>
</body>
</html>

