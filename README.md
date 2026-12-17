btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1">
<title>量化模拟终端 V8.4</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1220;color:#e7edf7;font:14px -apple-system,BlinkMacSystemFont,Arial}
header{padding:15px;background:#111d30;border-bottom:1px solid #263750;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px}
h2{font-size:19px;margin:0}
main{max-width:1100px;margin:auto;padding:12px}
.panel{background:#111d30;border:1px solid #263750;border-radius:12px;padding:13px;margin-bottom:12px}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.kpi{background:#0b1729;border-radius:8px;padding:11px;min-width:0}
.kpi span{display:block;color:#91a4bd;font-size:12px;margin-bottom:7px}
.kpi b{font-size:17px;overflow-wrap:anywhere}
.row{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.title{font-weight:bold;margin-bottom:12px}
small,.muted,.note{color:#91a4bd}
.note{font-size:12px;line-height:1.6}
button,select,input{background:#1b2b42;color:#edf3fc;border:1px solid #3a506d;border-radius:7px;padding:9px;font-size:14px}
button{cursor:pointer}
button.green{background:#087b58}
button.red{background:#a83243}
input{width:85px}
.status{padding:5px 9px;border-radius:20px;background:#263750;font-size:12px}
.good{color:#20d49a}.bad{color:#ff687b}.yellow{color:#f5c451}
.coin{display:flex;justify-content:space-between;padding:10px 2px;border-bottom:1px solid #263750}
.coin:last-child{border:0}
#chart{width:100%;height:330px;display:block;background:#091321;border-radius:8px}
#chartStatus{font-size:12px;margin-top:8px;line-height:1.5;color:#f5c451;overflow-wrap:anywhere}
.tablewrap{overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:570px;font-size:12px}
th,td{padding:9px 6px;border-bottom:1px solid #263750;text-align:left}
@media(max-width:650px){.grid{grid-template-columns:repeat(2,1fr)}#chart{height:290px}}
</style>
</head>
<body>
<header>
 <div><h2>QUANT SIMULATOR V8.4</h2><small>OKX永续行情 · 纯模拟交易 · 无新闻模块</small></div>
 <span id="connection" class="status">正在连接</span>
</header>
<main>

<div class="panel">
 <div class="grid">
  <div class="kpi"><span>账户权益 USDT</span><b id="equity">10000.00</b></div>
  <div class="kpi"><span>可用余额 USDT</span><b id="available">10000.00</b></div>
  <div class="kpi"><span>冻结保证金 USDT</span><b id="frozen">0.00</b></div>
  <div class="kpi"><span>已实现盈亏 USDT</span><b id="realized">0.00</b></div>
 </div>
</div>

<div class="panel">
 <div class="title">实时永续行情</div>
 <div id="prices">
  <div class="coin"><span>BTC</span><b>等待行情</b></div>
  <div class="coin"><span>ETH</span><b>等待行情</b></div>
  <div class="coin"><span>SOL</span><b>等待行情</b></div>
 </div>
 <p id="priceStatus" class="note">行情数据来自 OKX 公开市场接口。</p>
</div>

<div class="panel">
 <div class="title">K线图表</div>
 <div class="row" style="margin-bottom:10px">
  <select id="symbol">
   <option value="BTC">BTC</option>
   <option value="ETH">ETH</option>
   <option value="SOL">SOL</option>
  </select>
  <select id="timeframe">
   <option value="1m">1分钟</option>
   <option value="3m">3分钟</option>
   <option value="5m">5分钟</option>
   <option value="15m" selected>15分钟</option>
   <option value="30m">30分钟</option>
   <option value="1H">1小时</option>
   <option value="2H">2小时</option>
   <option value="4H">4小时</option>
   <option value="1D">1天</option>
  </select>
  <button id="refreshChart">刷新K线</button>
 </div>
 <canvas id="chart"></canvas>
 <div id="chartStatus">等待K线数据……</div>
 <p class="note">蜡烛图、成交量、EMA20、EMA60。切换币种或周期会重新读取数据。</p>
</div>

<div class="panel">
 <div class="title">技术指标</div>
 <div class="grid">
  <div class="kpi"><span>EMA20</span><b id="ema20">--</b></div>
  <div class="kpi"><span>EMA60</span><b id="ema60">--</b></div>
  <div class="kpi"><span>RSI14</span><b id="rsi">--</b></div>
  <div class="kpi"><span>MACD柱</span><b id="macd">--</b></div>
 </div>
 <p id="signalText" class="yellow">等待指标计算</p>
</div>

<div class="panel">
 <div class="title">交易参数</div>
 <div class="row">
  <label>每笔保证金</label><input id="marginInput" type="number" min="5" max="200" value="20">
  <span>USDT（5—200）</span>
 </div>
 <div class="row" style="margin-top:10px">
  <label>杠杆</label>
  <select id="leverage">
   <option>1</option><option>2</option><option>3</option><option selected>5</option>
   <option>10</option><option>15</option><option>20</option><option>25</option>
   <option>30</option><option>40</option><option>50</option>
  </select>
  <span>倍</span>
 </div>
 <div class="row" style="margin-top:10px">
  <label>止损%</label><input id="slInput" type="number" value="1.5" min=".1" max="20" step=".1">
  <label>止盈%</label><input id="tpInput" type="number" value="2.5" min=".1" max="50" step=".1">
 </div>
 <div class="row" style="margin-top:10px">
  <label>策略扫描</label>
  <select id="scanInterval">
   <option value="5">5秒</option><option value="10">10秒</option>
   <option value="15" selected>15秒</option><option value="30">30秒</option>
   <option value="60">60秒</option>
  </select>
 </div>
 <p class="note">自动模式根据账户权益、止损距离和连续亏损情况动态调整保证金。设置的保证金是上限，不代表每次都会用满。</p>
</div>

<div class="panel">
 <div class="title">自动量化模拟</div>
 <div class="row">
  <button id="autoBtn" class="green">启动自动模拟</button>
  <button id="stopBtn" class="red">停止自动模拟</button>
  <span id="autoStatus" class="status">已停止</span>
 </div>
 <p id="riskText" class="yellow">动态风控：正常</p>
 <p class="note">EMA20/EMA60、RSI14、MACD综合判断。行情失联时不自动开仓。每个币种最多一个持仓，开仓有冷却时间。</p>
</div>

<div class="panel">
 <div class="title">手动模拟下单</div>
 <div class="row">
  <button id="longBtn" class="green">模拟做多</button>
  <button id="shortBtn" class="red">模拟做空</button>
 </div>
 <p class="note">当前选择币种：<b id="selectedCoin">BTC</b>。仅使用虚拟资金。</p>
</div>

<div class="panel">
 <div class="title">当前持仓</div>
 <div class="tablewrap">
  <table>
   <thead><tr><th>币种</th><th>方向</th><th>开仓价</th><th>现价</th><th>保证金</th><th>杠杆</th><th>浮盈亏</th><th>操作</th></tr></thead>
   <tbody id="positions"><tr><td colspan="8">暂无持仓</td></tr></tbody>
  </table>
 </div>
</div>

<div class="panel">
 <div class="title">交易统计</div>
 <div class="grid">
  <div class="kpi"><span>交易次数</span><b id="tradeCount">0</b></div>
  <div class="kpi"><span>盈利次数</span><b id="wins">0</b></div>
  <div class="kpi"><span>胜率</span><b id="winRate">0%</b></div>
  <div class="kpi"><span>最大回撤</span><b id="maxDD">0%</b></div>
 </div>
</div>

<div class="panel">
 <div class="row" style="justify-content:space-between">
  <div class="title">历史交易记录</div>
  <button id="exportBtn">导出CSV</button>
 </div>
 <div class="tablewrap">
  <table>
   <thead><tr><th>时间</th><th>币种</th><th>方向</th><th>开仓价</th><th>平仓价</th><th>净盈亏</th><th>原因</th></tr></thead>
   <tbody id="history"><tr><td colspan="7">暂无记录</td></tr></tbody>
  </table>
 </div>
</div>

<div class="panel">
 <button id="resetBtn" class="red">重置模拟账户</button>
 <p class="note">模拟本金10,000 USDT，不连接交易所账户，不会真实下单。手续费按开仓和平仓各0.05%简化计算。强平机制没有完整模拟。网页关闭或手机进入后台时，自动策略可能暂停。模拟结果不代表真实盈利能力。</p>
</div>
</main>

<script>
"use strict";
const HOSTS=[
 "https://us.okx.com",
 "https://www.okx.com",
 "https://app.okx.com"
];
const COINS=["BTC","ETH","SOL"];
const STORE="btcQuantV84";
const FEE=.0005;
const $=id=>document.getElementById(id);

let state={
 balance:10000,positions:[],history:[],auto:false,
 lossStreak:0,peak:10000,maxDD:0,prices:{},lastOpen:{},
 settings:{margin:20,leverage:5,sl:1.5,tp:2.5,interval:15}
};
let candles=[];
let priceBusy=false,chartBusy=false,scanBusy=false;
let lastPriceTime=0;
let scanTimer=null,priceTimer=null,chartTimer=null;
let lastHost={price:"",candle:""};

function save(){
 try{localStorage.setItem(STORE,JSON.stringify(state))}catch(e){}
}
function load(){
 try{
  const old=JSON.parse(localStorage.getItem(STORE)||"null");
  if(old){
   state={...state,...old};
   state.settings={...state.settings,...(old.settings||{})};
  }
 }catch(e){}
 $("marginInput").value=state.settings.margin;
 $("leverage").value=String(state.settings.leverage);
 $("slInput").value=state.settings.sl;
 $("tpInput").value=state.settings.tp;
 $("scanInterval").value=String(state.settings.interval);
}
function fmt(n,d=2){
 return Number.isFinite(Number(n))?Number(n).toLocaleString("en-US",{minimumFractionDigits:d,maximumFractionDigits:d}):"--";
}
function instrument(c){return c+"-USDT-SWAP"}
function price(c){return Number(state.prices[c]||0)}
function equity(){
 return state.balance+state.positions.reduce((a,p)=>a+p.margin+pnl(p),0);
}
function usedMargin(){return state.positions.reduce((a,p)=>a+p.margin,0)}
function pnl(p){
 const now=price(p.coin);
 if(!now||!p.entry)return 0;
 const direction=p.side==="LONG"?1:-1;
 return p.margin*p.leverage*(now-p.entry)/p.entry*direction;
}
function updateDD(){
 const e=equity();
 state.peak=Math.max(state.peak,e);
 if(state.peak>0)state.maxDD=Math.max(state.maxDD,(state.peak-e)/state.peak*100);
}
function settingsSave(){
 state.settings.margin=Math.max(5,Math.min(200,Number($("marginInput").value)||20));
 state.settings.leverage=Math.max(1,Math.min(50,Number($("leverage").value)||5));
 state.settings.sl=Math.max(.1,Math.min(20,Number($("slInput").value)||1.5));
 state.settings.tp=Math.max(.1,Math.min(50,Number($("tpInput").value)||2.5));
 state.settings.interval=Math.max(5,Math.min(60,Number($("scanInterval").value)||15));
 save();
}
async function requestJSON(path){
 let errors=[];
 for(const host of HOSTS){
  try{
   const controller=new AbortController();
   const timer=setTimeout(()=>controller.abort(),10000);
   let response;
   try{
    response=await fetch(host+path,{method:"GET",cache:"no-store",signal:controller.signal});
   }finally{clearTimeout(timer)}
   if(!response.ok)throw new Error("HTTP "+response.status);
   const data=await response.json();
   if(data.code!==undefined&&String(data.code)!=="0"){
    throw new Error("OKX "+data.code+" "+(data.msg||""));
   }
   if(!Array.isArray(data.data))throw new Error("返回数据格式不正确");
   return {data:data.data,host};
  }catch(e){
   errors.push(host.replace("https://","")+": "+(e.message||"请求失败"));
  }
 }
 throw new Error(errors.join("；"));
}
async function refreshPrices(){
 if(priceBusy)return;
 priceBusy=true;
 try{
  const result=await requestJSON("/api/v5/market/tickers?instType=SWAP");
  let count=0;
  for(const c of COINS){
   const item=result.data.find(x=>x.instId===instrument(c));
   if(item&&Number(item.last)>0){
    state.prices[c]=Number(item.last);count++;
   }
  }
  if(!count)throw new Error("没有找到BTC、ETH、SOL永续行情");
  lastPriceTime=Date.now();
  lastHost.price=result.host;
  $("connection").textContent="行情已连接";
  $("connection").className="status good";
  $("priceStatus").textContent="行情正常 · 数据源 "+result.host;
  checkStops();updateDD();render();
 }catch(e){
  $("connection").textContent="行情连接失败";
  $("connection").className="status bad";
  $("priceStatus").textContent="行情读取失败："+e.message;
 }finally{priceBusy=false}
}
function bar(){return $("timeframe").value}
async function loadCandles(){
 if(chartBusy)return;
 chartBusy=true;
 $("chartStatus").textContent="正在读取K线数据……";
 const coin=$("symbol").value;
 const period=bar();
 try{
  const path="/api/v5/market/candles?instId="+instrument(coin)+"&bar="+encodeURIComponent(period)+"&limit=300";
  const result=await requestJSON(path);
  const rows=result.data.slice().reverse();
  const parsed=rows.map(x=>({
   time:Number(x[0]),open:Number(x[1]),high:Number(x[2]),
   low:Number(x[3]),close:Number(x[4]),volume:Number(x[5]||0)
  })).filter(x=>x.time>0&&x.open>0&&x.high>0&&x.low>0&&x.close>0);
  if(parsed.length<60)throw new Error("有效K线不足60根，收到"+parsed.length+"根");
  candles=parsed;
  lastHost.candle=result.host;
  calculateIndicators();
  drawChart();
  $("chartStatus").className="good";
  $("chartStatus").textContent=coin+" 永续合约 · "+period+" · "+candles.length+"根 · 来源 "+result.host+" · "+new Date().toLocaleTimeString();
 }catch(e){
  $("chartStatus").className="bad";
  $("chartStatus").textContent="K线/指标读取失败："+e.message;
  drawChart();
 }finally{chartBusy=false}
}
function ema(values,n){
 if(!values.length)return [];
 const k=2/(n+1),out=[];
 let previous=values[0];
 values.forEach((v,i)=>{
  previous=i===0?v:v*k+previous*(1-k);
  out.push(previous);
 });
 return out;
}
function calcRSI(values,n=14){
 if(values.length<=n)return 50;
 let gain=0,loss=0;
 for(let i=values.length-n;i<values.length;i++){
  const d=values[i]-values[i-1];
  if(d>0)gain+=d;else loss-=d;
 }
 if(loss===0)return 100;
 return 100-100/(1+gain/loss);
}
function calculateIndicators(){
 if(candles.length<60)return;
 const closes=candles.map(x=>x.close);
 const e20=ema(closes,20),e60=ema(closes,60);
 const fast=ema(closes,12),slow=ema(closes,26);
 const line=fast.map((v,i)=>v-slow[i]);
 const sig=ema(line,9);
 const hist=line.map((v,i)=>v-sig[i]);
 candles.forEach((c,i)=>{c.e20=e20[i];c.e60=e60[i]});
 const rsi=calcRSI(closes),macd=hist.at(-1);
 $("ema20").textContent=fmt(e20.at(-1));
 $("ema60").textContent=fmt(e60.at(-1));
 $("rsi").textContent=fmt(rsi,1);
 $("macd").textContent=fmt(macd,5);
 let message="观望：指标条件尚未同时满足";
 if(e20.at(-1)>e60.at(-1)&&rsi>=52&&rsi<=72&&macd>0)message="偏多：EMA、RSI、MACD条件一致";
 if(e20.at(-1)<e60.at(-1)&&rsi>=28&&rsi<=48&&macd<0)message="偏空：EMA、RSI、MACD条件一致";
 $("signalText").textContent=message;
 $("signalText").className=message.startsWith("偏多")?"good":message.startsWith("偏空")?"bad":"yellow";
}
function drawChart(){
 const canvas=$("chart"),rect=canvas.getBoundingClientRect();
 const dpr=Math.min(devicePixelRatio||1,2);
 const w=Math.max(280,rect.width),h=rect.height||300;
 canvas.width=Math.floor(w*dpr);canvas.height=Math.floor(h*dpr);
 const ctx=canvas.getContext("2d");
 ctx.setTransform(dpr,0,0,dpr,0,0);
 ctx.fillStyle="#091321";ctx.fillRect(0,0,w,h);
 if(!candles.length){
  ctx.fillStyle="#f5c451";ctx.font="14px sans-serif";
  ctx.fillText("暂无K线数据，请检查上方错误提示",12,30);return;
 }
 const left=8,right=65,top=20,bottom=43;
 const pw=w-left-right,ph=h-top-bottom;
 let max=Math.max(...candles.map(x=>x.high));
 let min=Math.min(...candles.map(x=>x.low));
 const extra=(max-min)*.07||max*.002;
 max+=extra;min-=extra;
 const y=v=>top+(max-v)/(max-min)*ph;
 ctx.strokeStyle="#203148";ctx.lineWidth=1;
 for(let i=0;i<=4;i++){
  const yy=top+i*ph/4;
  ctx.beginPath();ctx.moveTo(left,yy);ctx.lineTo(w-right,yy);ctx.stroke();
  ctx.fillStyle="#94a8c0";ctx.font="10px sans-serif";
  ctx.fillText((max-(max-min)*i/4).toFixed(2),w-right+3,yy+3);
 }
 const step=pw/candles.length;
 const maxVol=Math.max(...candles.map(x=>x.volume),1);
 const volY=top+ph+7,volH=bottom-13;
 candles.forEach((c,i)=>{
  const x=left+i*step+step/2;
  const up=c.close>=c.open,color=up?"#16bd8c":"#ed5a70";
  ctx.strokeStyle=color;ctx.fillStyle=color;
  ctx.beginPath();ctx.moveTo(x,y(c.high));ctx.lineTo(x,y(c.low));ctx.stroke();
  const bodyTop=y(Math.max(c.open,c.close));
  const bodyBottom=y(Math.min(c.open,c.close));
  ctx.fillRect(x-Math.max(1,step*.3),bodyTop,Math.max(2,step*.6),Math.max(1,bodyBottom-bodyTop));
  ctx.globalAlpha=.5;
  ctx.fillRect(x-Math.max(1,step*.3),volY,Math.max(2,step*.6),c.volume/maxVol*volH);
  ctx.globalAlpha=1;
 });
 function drawLine(key,color){
  ctx.beginPath();ctx.strokeStyle=color;ctx.lineWidth=1.5;
  candles.forEach((c,i)=>{
   const x=left+i*step+step/2,yy=y(c[key]);
   if(i===0)ctx.moveTo(x,yy);else ctx.lineTo(x,yy);
  });
  ctx.stroke();
 }
 drawLine("e20","#f4c84b");drawLine("e60","#4ba6ff");
 ctx.fillStyle="#f4c84b";ctx.font="11px sans-serif";ctx.fillText("EMA20",left,12);
 ctx.fillStyle="#4ba6ff";ctx.fillText("EMA60",left+55,12);
 ctx.fillStyle="#e7edf7";ctx.fillText("最新收盘 "+fmt(candles.at(-1).close),left,h-7);
}
function riskMargin(){
 settingsSave();
 const e=equity();
 const factor=state.lossStreak===0?1:state.lossStreak===1?.75:state.lossStreak===2?.5:.35;
 const riskBudget=e*.005;
 const riskCap=riskBudget/(state.settings.leverage*state.settings.sl/100);
 return Math.max(0,Math.min(state.settings.margin,state.settings.margin*factor,riskCap,state.balance));
}
function openPosition(coin,side,automatic=false){
 const now=Date.now(),p=price(coin);
 if(!p||now-lastPriceTime>20000){
  if(!automatic)alert("行情失联，暂时不能下单");
  return false;
 }
 if(state.positions.some(x=>x.coin===coin)){
  if(!automatic)alert("该币种已有持仓");
  return false;
 }
 if(automatic&&now-(state.lastOpen[coin]||0)<60000)return false;
 const margin=automatic?riskMargin():Math.min(state.settings.margin,state.balance);
 const lev=state.settings.leverage,notional=margin*lev,fee=notional*FEE;
 if(margin<5||state.balance<margin+fee){
  if(!automatic)alert("可用模拟资金不足");
  return false;
 }
 const sl=state.settings.sl/100,tp=state.settings.tp/100;
 state.balance-=margin+fee;
 state.positions.push({
  coin,side,entry:p,margin,leverage:lev,notional,fee,
  stop:side==="LONG"?p*(1-sl):p*(1+sl),
  take:side==="LONG"?p*(1+tp):p*(1-tp),
  opened:now
 });
 state.lastOpen[coin]=now;
 save();render();return true;
}
function closePosition(coin,reason="手动平仓"){
 const i=state.positions.findIndex(p=>p.coin===coin);
 if(i<0)return;
 const p=state.positions[i],now=price(coin);
 if(!now)return;
 const gross=pnl(p);
 const closeFee=p.notional*(now/p.entry)*FEE;
 const net=gross-p.fee-closeFee;
 state.balance+=p.margin+gross-closeFee;
 state.history.unshift({
  time:new Date().toLocaleString(),coin:p.coin,side:p.side,
  entry:p.entry,exit:now,pnl:net,reason
 });
 state.history=state.history.slice(0,500);
 state.lossStreak=net<0?state.lossStreak+1:0;
 state.positions.splice(i,1);
 updateDD();save();render();
}
function checkStops(){
 for(const p of [...state.positions]){
  const now=price(p.coin);
  if(!now)continue;
  if(p.side==="LONG"&&now<=p.stop)closePosition(p.coin,"触发止损");
  else if(p.side==="LONG"&&now>=p.take)closePosition(p.coin,"触发止盈");
  else if(p.side==="SHORT"&&now>=p.stop)closePosition(p.coin,"触发止损");
  else if(p.side==="SHORT"&&now<=p.take)closePosition(p.coin,"触发止盈");
 }
}
async function scan(){
 if(!state.auto||scanBusy||Date.now()-lastPriceTime>20000)return;
 scanBusy=true;
 try{
  settingsSave();
  for(const coin of COINS){
   if(!state.auto)break;
   if(state.positions.some(p=>p.coin===coin))continue;
   if(Date.now()-(state.lastOpen[coin]||0)<60000)continue;
   try{
    const result=await requestJSON("/api/v5/market/candles?instId="+instrument(coin)+"&bar=1m&limit=100");
    const rows=result.data.slice().reverse();
    if(rows.length<65)continue;
    const close=rows.map(x=>Number(x[4]));
    const e20=ema(close,20),e60=ema(close,60);
    const fast=ema(close,12),slow=ema(close,26);
    const m=fast.map((v,i)=>v-slow[i]),sig=ema(m,9);
    const hist=m.map((v,i)=>v-sig[i]);
    const rsi=calcRSI(close),h=hist.at(-1);
    if(e20.at(-1)>e60.at(-1)&&rsi>=52&&rsi<=72&&h>0)openPosition(coin,"LONG",true);
    else if(e20.at(-1)<e60.at(-1)&&rsi>=28&&rsi<=48&&h<0)openPosition(coin,"SHORT",true);
   }catch(e){
    $("autoStatus").textContent="扫描数据暂不可用";
   }
  }
 }finally{scanBusy=false;render()}
}
function scheduleScan(){
 if(scanTimer)clearInterval(scanTimer);
 scanTimer=setInterval(scan,state.settings.interval*1000);
 scan();
}
function startAuto(){
 settingsSave();state.auto=true;save();
 $("autoStatus").textContent="自动策略运行中";
 $("autoStatus").className="status good";
 scheduleScan();
}
function stopAuto(){
 state.auto=false;save();
 if(scanTimer)clearInterval(scanTimer);
 $("autoStatus").textContent="自动策略已停止";
 $("autoStatus").className="status";
}
function render(){
 $("equity").textContent=fmt(equity());
 $("available").textContent=fmt(state.balance);
 $("frozen").textContent=fmt(usedMargin());
 $("realized").textContent=fmt(state.history.reduce((a,x)=>a+x.pnl,0));
 $("prices").innerHTML=COINS.map(c=>{
  const p=price(c);
  return `<div class="coin"><span>${c}-USDT-SWAP</span><b>${p?fmt(p,p<1?5:2):"等待行情"}</b></div>`;
 }).join("");
 $("selectedCoin").textContent=$("symbol").value;
 $("positions").innerHTML=state.positions.length?state.positions.map(p=>{
  const v=pnl(p);
  return `<tr><td>${p.coin}</td><td class="${p.side==="LONG"?"good":"bad"}">${p.side==="LONG"?"做多":"做空"}</td><td>${fmt(p.entry)}</td><td>${fmt(price(p.coin))}</td><td>${fmt(p.margin)}</td><td>${p.leverage}x</td><td class="${v>=0?"good":"bad"}">${fmt(v)}</td><td><button data-close="${p.coin}">平仓</button></td></tr>`;
 }).join(""):'<tr><td colspan="8">暂无持仓</td></tr>';
 $("history").innerHTML=state.history.length?state.history.map(x=>
  `<tr><td>${x.time}</td><td>${x.coin}</td><td>${x.side==="LONG"?"做多":"做空"}</td><td>${fmt(x.entry)}</td><td>${fmt(x.exit)}</td><td class="${x.pnl>=0?"good":"bad"}">${fmt(x.pnl)}</td><td>${x.reason}</td></tr>`
 ).join(""):'<tr><td colspan="7">暂无记录</td></tr>';
 const n=state.history.length,w=state.history.filter(x=>x.pnl>0).length;
 $("tradeCount").textContent=n;$("wins").textContent=w;
 $("winRate").textContent=n?fmt(w/n*100,1)+"%":"0%";
 $("maxDD").textContent=fmt(state.maxDD,2)+"%";
 $("riskText").textContent="动态风控：连续亏损 "+state.lossStreak+" 次；"+(state.lossStreak===0?"正常":state.lossStreak===1?"仓位降低25%":state.lossStreak===2?"仓位降低50%":"仓位降低65%");
 $("autoStatus").textContent=state.auto?"自动策略运行中":"自动策略已停止";
 $("autoStatus").className=state.auto?"status good":"status";
}
function exportCSV(){
 const rows=[["时间","币种","方向","开仓价","平仓价","净盈亏","原因"]];
 state.history.forEach(x=>rows.push([x.time,x.coin,x.side,x.entry,x.exit,x.pnl,x.reason]));
 const csv="\uFEFF"+rows.map(r=>r.map(v=>'"'+String(v??"").replaceAll('"','""')+'"').join(",")).join("\n");
 const url=URL.createObjectURL(new Blob([csv],{type:"text/csv;charset=utf-8"}));
 const a=document.createElement("a");a.href=url;a.download="模拟交易记录.csv";a.click();
 setTimeout(()=>URL.revokeObjectURL(url),1000);
}
function resetAccount(){
 if(!confirm("确定清空模拟账户、持仓和历史记录吗？"))return;
 stopAuto();
 state={balance:10000,positions:[],history:[],auto:false,lossStreak:0,peak:10000,maxDD:0,prices:{},lastOpen:{},settings:{margin:20,leverage:5,sl:1.5,tp:2.5,interval:15}};
 save();load();render();loadCandles();
}

$("autoBtn").onclick=startAuto;
$("stopBtn").onclick=stopAuto;
$("longBtn").onclick=()=>openPosition($("symbol").value,"LONG");
$("shortBtn").onclick=()=>openPosition($("symbol").value,"SHORT");
$("exportBtn").onclick=exportCSV;
$("resetBtn").onclick=resetAccount;
$("refreshChart").onclick=loadCandles;
$("symbol").onchange=()=>{render();loadCandles()};
$("timeframe").onchange=loadCandles;
$("positions").addEventListener("click",e=>{
 const coin=e.target.dataset.close;if(coin)closePosition(coin);
});
["marginInput","leverage","slInput","tpInput","scanInterval"].forEach(id=>{
 $(id).addEventListener("change",()=>{
  settingsSave();
  if(state.auto)scheduleScan();
 });
});
window.addEventListener("resize",drawChart);
document.addEventListener("visibilitychange",()=>{
 if(!document.hidden){
  refreshPrices();loadCandles();
  if(state.auto)scheduleScan();
 }
});
load();
render();
refreshPrices();
loadCandles();
priceTimer=setInterval(refreshPrices,5000);
chartTimer=setInterval(loadCandles,60000);
if(state.auto)startAuto();
</script>
</body>
</html>

