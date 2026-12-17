btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>BTC Quant Simulator V8.5</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b0e11;color:#eaecef;font-family:Arial,"Microsoft YaHei",sans-serif;font-size:14px}
header{padding:16px;background:#151a21;border-bottom:1px solid #252a33}
h2{margin:0;font-size:19px}
.sub{color:#848e9c;font-size:12px;margin-top:6px}
main{padding:12px;max-width:1100px;margin:auto}
.panel{background:#151a21;border:1px solid #252a33;border-radius:10px;padding:13px;margin-bottom:12px}
.panel h3{font-size:15px;margin:0 0 12px}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
.stat{background:#0b0e11;border-radius:8px;padding:11px;min-width:0}
.stat small{display:block;color:#848e9c;font-size:11px;margin-bottom:7px}
.stat strong{font-size:17px;overflow-wrap:anywhere}
.green{color:#0ecb81!important}
.red{color:#f6465d!important}
.yellow{color:#f0b90b!important}
.muted{color:#848e9c}
input,select{background:#0b0e11;border:1px solid #343a46;color:#fff;border-radius:6px;padding:10px;min-width:0}
input{width:85px}
select{max-width:100%}
button{border:0;border-radius:6px;padding:11px 14px;font-weight:bold;color:#fff;background:#303846}
button:active{opacity:.7}
.long{background:#0b8f62}
.short{background:#b93649}
.primary{background:#f0b90b;color:#111}
.danger{background:#a52d3b}
.full{width:100%}
.coin{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid #252a33}
.coin:last-child{border:0}
.coin strong{font-size:17px}
#chart{width:100%;height:280px;display:block;background:#0b0e11;border-radius:7px}
#volume{width:100%;height:65px;display:block;background:#0b0e11}
.position{border:1px solid #343a46;border-radius:9px;padding:13px;margin-top:10px;background:#0b0e11}
.position h4{margin:0 0 10px;font-size:16px}
.posgrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.posgrid small{display:block;color:#848e9c;font-size:11px;margin-bottom:5px}
.posgrid b{font-size:15px;overflow-wrap:anywhere}
table{width:100%;border-collapse:collapse;font-size:12px}
th,td{text-align:left;padding:9px 6px;border-bottom:1px solid #252a33;white-space:nowrap}
.tablewrap{overflow-x:auto}
.log{font-size:12px;color:#aeb6c2;line-height:1.8;max-height:150px;overflow:auto}
label{color:#aeb6c2;font-size:12px;display:block;margin-bottom:5px}
.field{margin-bottom:11px}
.status{font-size:12px;color:#848e9c;line-height:1.7;overflow-wrap:anywhere}
.pill{display:inline-block;border-radius:20px;padding:4px 8px;background:#303846;font-size:11px}
@media(min-width:700px){.grid{grid-template-columns:repeat(4,minmax(0,1fr))}}
</style>
</head>
<body>
<header>
  <h2>量化交易模拟终端 V8.5</h2>
  <div class="sub">OKX 永续公开行情 · 自动杠杆 · 逐仓模拟 · 不连接真实账户</div>
</header>

<main>
<section class="panel">
  <h3>模拟账户</h3>
  <div class="grid">
    <div class="stat"><small>账户权益 USDT</small><strong id="equity">10,000.00</strong></div>
    <div class="stat"><small>可用余额 USDT</small><strong id="available">10,000.00</strong></div>
    <div class="stat"><small>冻结保证金 USDT</small><strong id="locked">0.00</strong></div>
    <div class="stat"><small>累计已实现盈亏</small><strong id="realized">0.00</strong></div>
  </div>
  <div class="row" style="margin-top:12px">
    <button class="primary" onclick="resetAccount()">重置模拟账户</button>
    <span class="pill">初始本金 10,000 USDT</span>
    <span class="pill" id="runStatus">自动策略已停止</span>
  </div>
</section>

<section class="panel">
  <h3>行情监控</h3>
  <div id="prices">
    <div class="status">正在连接公开行情……</div>
  </div>
  <div class="status" id="marketStatus" style="margin-top:8px">等待行情数据</div>
</section>

<section class="panel">
  <h3>K线图与技术指标</h3>
  <div class="row" style="margin-bottom:10px">
    <select id="chartSymbol" onchange="loadChart()">
      <option value="BTC-USDT-SWAP">BTC 永续</option>
      <option value="ETH-USDT-SWAP">ETH 永续</option>
      <option value="SOL-USDT-SWAP">SOL 永续</option>
    </select>
    <select id="timeframe" onchange="loadChart()">
      <option value="1m">1分钟</option>
      <option value="3m">3分钟</option>
      <option value="5m">5分钟</option>
      <option value="15m" selected>15分钟</option>
      <option value="30m">30分钟</option>
      <option value="1H">1小时</option>
      <option value="4H">4小时</option>
      <option value="1D">1天</option>
    </select>
    <button onclick="loadChart()">刷新K线</button>
  </div>
  <canvas id="chart"></canvas>
  <canvas id="volume"></canvas>
  <div class="grid" style="margin-top:10px">
    <div class="stat"><small>EMA20</small><strong id="ema20">--</strong></div>
    <div class="stat"><small>EMA60</small><strong id="ema60">--</strong></div>
    <div class="stat"><small>RSI14</small><strong id="rsi">--</strong></div>
    <div class="stat"><small>MACD</small><strong id="macd">--</strong></div>
  </div>
  <div class="status" id="chartStatus" style="margin-top:8px">等待K线</div>
</section>

<section class="panel">
  <h3>自动量化设置</h3>
  <div class="grid">
    <div class="field">
      <label>每笔保证金 USDT</label>
      <input id="marginInput" type="number" min="5" max="200" value="200">
    </div>
    <div class="field">
      <label>最低自动杠杆</label>
      <input id="minLev" type="number" min="80" max="150" value="80">
    </div>
    <div class="field">
      <label>最高自动杠杆</label>
      <input id="maxLev" type="number" min="80" max="150" value="150">
    </div>
    <div class="field">
      <label>扫描间隔（秒）</label>
      <select id="scanSeconds">
        <option value="15">15秒</option>
        <option value="30">30秒</option>
        <option value="60">60秒</option>
      </select>
    </div>
    <div class="field">
      <label>止损比例 %</label>
      <input id="slInput" type="number" min="0.1" max="2" step="0.1" value="0.4">
    </div>
    <div class="field">
      <label>止盈比例 %</label>
      <input id="tpInput" type="number" min="0.2" max="5" step="0.1" value="0.8">
    </div>
  </div>
  <div class="status">
    自动杠杆：根据趋势信号强度在设置范围内选择。<br>
    80–150倍仅用于模拟研究。高杠杆可能使小幅反向波动造成重大损失。
  </div>
  <div class="row" style="margin-top:12px">
    <button class="long" onclick="startAuto()">启动自动量化</button>
    <button class="danger" onclick="stopAuto()">停止自动量化</button>
  </div>
</section>

<section class="panel">
  <h3>手动模拟下单</h3>
  <div class="row">
    <select id="manualSymbol">
      <option value="BTC-USDT-SWAP">BTC</option>
      <option value="ETH-USDT-SWAP">ETH</option>
      <option value="SOL-USDT-SWAP">SOL</option>
    </select>
    <input id="manualLev" type="number" min="1" max="150" value="80" placeholder="杠杆">
  </div>
  <div class="row" style="margin-top:10px">
    <button class="long" onclick="manualOpen('long')">模拟做多</button>
    <button class="short" onclick="manualOpen('short')">模拟做空</button>
  </div>
</section>

<section class="panel">
  <h3>当前持仓</h3>
  <div id="positions"><div class="status">当前没有持仓</div></div>
</section>

<section class="panel">
  <h3>交易统计</h3>
  <div class="grid">
    <div class="stat"><small>总交易次数</small><strong id="tradeCount">0</strong></div>
    <div class="stat"><small>盈利次数</small><strong id="winCount">0</strong></div>
    <div class="stat"><small>亏损次数</small><strong id="lossCount">0</strong></div>
    <div class="stat"><small>胜率</small><strong id="winRate">0%</strong></div>
  </div>
</section>

<section class="panel">
  <h3>历史交易记录</h3>
  <div class="row" style="margin-bottom:10px">
    <button onclick="exportCSV()">导出CSV</button>
    <button onclick="clearHistory()">清空记录</button>
  </div>
  <div class="tablewrap">
    <table>
      <thead><tr><th>时间</th><th>币种</th><th>方向</th><th>杠杆</th><th>保证金</th><th>盈亏</th></tr></thead>
      <tbody id="history"><tr><td colspan="6">暂无记录</td></tr></tbody>
    </table>
  </div>
</section>

<section class="panel">
  <h3>运行日志</h3>
  <div id="logs" class="log">系统启动，等待行情……</div>
</section>
</main>

<script>
const HOSTS=[
 "https://us.okx.com",
 "https://www.okx.com",
 "https://app.okx.com"
];
const SYMBOLS=["BTC-USDT-SWAP","ETH-USDT-SWAP","SOL-USDT-SWAP"];
const NAMES={"BTC-USDT-SWAP":"BTC","ETH-USDT-SWAP":"ETH","SOL-USDT-SWAP":"SOL"};
const FEE=0.0005;
const INITIAL=10000;
let state=loadState();
let prices={};
let candles={};
let indicators={};
let autoTimer=null;
let priceTimer=null;
let chartTimer=null;
let busy=false;
let lastScan=0;

function loadState(){
 try{
  const s=JSON.parse(localStorage.getItem("btcQuantV85")||"null");
  if(s && typeof s.wallet==="number"){
   s.positions=s.positions||{};
   s.history=s.history||[];
   s.realized=s.realized||0;
   s.auto=!!s.auto;
   return s;
  }
 }catch(e){}
 return {wallet:INITIAL,positions:{},history:[],realized:0,auto:false};
}
function saveState(){
 try{localStorage.setItem("btcQuantV85",JSON.stringify(state));}catch(e){}
}
function money(n){return Number(n||0).toLocaleString("en-US",{minimumFractionDigits:2,maximumFractionDigits:2})}
function log(s){
 const el=document.getElementById("logs");
 const t=new Date().toLocaleTimeString();
 el.innerHTML=("["+t+"] "+s+"<br>"+el.innerHTML).slice(0,5000);
}
function nameOf(s){return NAMES[s]||s}
function getMargin(){return Math.max(5,Math.min(200,Number(document.getElementById("marginInput").value)||200))}
function getSL(){return Math.max(.1,Math.min(2,Number(document.getElementById("slInput").value)||.4))/100}
function getTP(){return Math.max(.2,Math.min(5,Number(document.getElementById("tpInput").value)||.8))/100}
function lockedMargin(){
 return Object.values(state.positions).reduce((a,p)=>a+p.margin,0);
}
function unrealized(){
 return Object.values(state.positions).reduce((a,p)=>a+calcPnl(p,prices[p.symbol]||p.entry),0);
}
function equity(){return state.wallet+lockedMargin()+unrealized()}
function available(){return state.wallet-lockedMargin()}
function calcPnl(p,price){
 const diff=p.side==="long"?price-p.entry:p.entry-price;
 return diff*p.qty;
}
function renderAccount(){
 const eq=equity(), av=available(), up=unrealized();
 document.getElementById("equity").textContent=money(eq);
 document.getElementById("available").textContent=money(av);
 document.getElementById("locked").textContent=money(lockedMargin());
 const r=document.getElementById("realized");
 r.textContent=money(state.realized);
 r.className=state.realized>=0?"green":"red";
 document.getElementById("runStatus").textContent=state.auto?"自动策略运行中":"自动策略已停止";
}
async function fetchJSON(url,timeout=9000){
 const controller=new AbortController();
 const timer=setTimeout(()=>controller.abort(),timeout);
 try{
  const res=await fetch(url,{signal:controller.signal,cache:"no-store"});
  if(!res.ok)throw new Error("HTTP "+res.status);
  return await res.json();
 }finally{clearTimeout(timer)}
}
async function requestOKX(path){
 let errors=[];
 for(const host of HOSTS){
  try{
   const data=await fetchJSON(host+path);
   if(data && data.code==="0" && Array.isArray(data.data))return data.data;
   errors.push(host+" 返回异常");
  }catch(e){errors.push(host+" "+e.message)}
 }
 throw new Error(errors.join("；"));
}
async function updatePrices(){
 try{
  const data=await requestOKX("/api/v5/market/tickers?instType=SWAP");
  for(const s of SYMBOLS){
   const item=data.find(x=>x.instId===s);
   if(item)prices[s]=Number(item.last);
  }
  renderPrices();
  renderPositions();
  renderAccount();
  document.getElementById("marketStatus").textContent="OKX 永续行情已更新 · "+new Date().toLocaleTimeString();
 }catch(e){
  document.getElementById("marketStatus").textContent="行情读取失败："+e.message;
 }
}
function renderPrices(){
 const el=document.getElementById("prices");
 el.innerHTML=SYMBOLS.map(s=>{
  const p=prices[s];
  return `<div class="coin"><span><b>${nameOf(s)}</b><br><small class="muted">${s}</small></span><strong>${p?money(p):"--"}</strong></div>`;
 }).join("");
}
function barCode(tf){
 return tf;
}
async function loadChart(){
 const symbol=document.getElementById("chartSymbol").value;
 const tf=barCode(document.getElementById("timeframe").value);
 document.getElementById("chartStatus").textContent="正在读取 "+nameOf(symbol)+" K线……";
 try{
  const data=await requestOKX("/api/v5/market/candles?instId="+encodeURIComponent(symbol)+"&bar="+encodeURIComponent(tf)+"&limit=150");
  const rows=data.slice().reverse().map(x=>({
   time:Number(x[0]),open:Number(x[1]),high:Number(x[2]),low:Number(x[3]),close:Number(x[4]),vol:Number(x[5])
  })).filter(x=>Number.isFinite(x.close));
  if(rows.length<10)throw new Error("K线数量不足");
  candles[symbol]=rows;
  indicators[symbol]=calculate(rows);
  drawChart(rows);
  const ind=indicators[symbol];
  document.getElementById("ema20").textContent=money(ind.ema20);
  document.getElementById("ema60").textContent=money(ind.ema60);
  document.getElementById("rsi").textContent=ind.rsi.toFixed(2);
  document.getElementById("macd").textContent=ind.macd.toFixed(4);
  document.getElementById("chartStatus").textContent="K线加载成功 · "+rows.length+"根 · "+new Date().toLocaleTimeString();
 }catch(e){
  document.getElementById("chartStatus").textContent="K线加载失败："+e.message;
 }
}
function ema(values,period){
 const k=2/(period+1);
 let out=[];
 let v=values[0];
 for(let i=0;i<values.length;i++){
  v=i===0?values[i]:values[i]*k+v*(1-k);
  out.push(v);
 }
 return out;
}
function calculate(rows){
 const c=rows.map(x=>x.close);
 const e20=ema(c,20),e60=ema(c,60);
 let gains=0,losses=0;
 for(let i=Math.max(1,c.length-14);i<c.length;i++){
  const d=c[i]-c[i-1];
  if(d>0)gains+=d;else losses-=d;
 }
 const rsi=losses===0?100:100-100/(1+gains/losses);
 const fast=ema(c,12),slow=ema(c,26);
 const m=fast.map((v,i)=>v-slow[i]);
 const sig=ema(m,9);
 const i=c.length-1;
 return {
  ema20:e20[i],ema60:e60[i],rsi,
  macd:m[i]-sig[i],
  prevMacd:m[i-1]-sig[i-1],
  closes:c
 };
}
function drawChart(rows){
 const canvas=document.getElementById("chart");
 const ctx=canvas.getContext("2d");
 const dpr=window.devicePixelRatio||1;
 const w=canvas.clientWidth,h=canvas.clientHeight;
 canvas.width=w*dpr;canvas.height=h*dpr;
 ctx.scale(dpr,dpr);
 ctx.clearRect(0,0,w,h);
 const highs=rows.map(x=>x.high),lows=rows.map(x=>x.low);
 const max=Math.max(...highs),min=Math.min(...lows);
 const pad=20,plotH=h-35,plotW=w-55;
 const y=v=>pad+(max-v)/(max-min||1)*plotH;
 ctx.strokeStyle="#252a33";ctx.lineWidth=1;
 for(let i=0;i<5;i++){
  const yy=pad+i*plotH/4;
  ctx.beginPath();ctx.moveTo(0,yy);ctx.lineTo(w,yy);ctx.stroke();
  const val=max-(max-min)*i/4;
  ctx.fillStyle="#848e9c";ctx.font="10px Arial";ctx.fillText(val.toFixed(2),w-52,yy-3);
 }
 const step=plotW/rows.length;
 rows.forEach((r,i)=>{
  const x=i*step+2;
  const up=r.close>=r.open;
  const color=up?"#0ecb81":"#f6465d";
  ctx.strokeStyle=color;ctx.fillStyle=color;
  ctx.beginPath();ctx.moveTo(x+step/2,y(r.high));ctx.lineTo(x+step/2,y(r.low));ctx.stroke();
  const top=y(Math.max(r.open,r.close)),bottom=y(Math.min(r.open,r.close));
  ctx.fillRect(x+step*.15,top,Math.max(1,step*.7),Math.max(1,bottom-top));
 });
 const c=rows.map(x=>x.close);
 const e20=ema(c,20),e60=ema(c,60);
 function drawLine(vals,color){
  ctx.strokeStyle=color;ctx.lineWidth=1.4;ctx.beginPath();
  vals.forEach((v,i)=>{const x=i*step+step/2;if(i===0)ctx.moveTo(x,y(v));else ctx.lineTo(x,y(v));});
  ctx.stroke();
 }
 drawLine(e20,"#f0b90b");drawLine(e60,"#4b9cff");
 const vc=document.getElementById("volume"),vctx=vc.getContext("2d");
 vc.width=vc.clientWidth*dpr;vc.height=vc.clientHeight*dpr;
 vctx.scale(dpr,dpr);
 const vw=vc.clientWidth,vh=vc.clientHeight;
 vctx.clearRect(0,0,vw,vh);
 const vmax=Math.max(...rows.map(x=>x.vol))||1;
 rows.forEach((r,i)=>{
  vctx.fillStyle=r.close>=r.open?"#0b8f62":"#b93649";
  const bh=r.vol/vmax*(vh-8);
  vctx.fillRect(i*step+2,vh-bh,Math.max(1,step*.7),bh);
 });
}
async function getCandles(symbol,tf){
 const data=await requestOKX("/api/v5/market/candles?instId="+encodeURIComponent(symbol)+"&bar="+encodeURIComponent(tf)+"&limit=100");
 return data.slice().reverse().map(x=>({
  time:Number(x[0]),open:Number(x[1]),high:Number(x[2]),low:Number(x[3]),close:Number(x[4]),vol:Number(x[5])
 })).filter(x=>Number.isFinite(x.close));
}
function chooseLeverage(score){
 let min=Math.max(80,Math.min(150,Number(document.getElementById("minLev").value)||80));
 let max=Math.max(80,Math.min(150,Number(document.getElementById("maxLev").value)||150));
 if(min>max){const t=min;min=max;max=t;}
 return Math.round(min+(max-min)*Math.max(0,Math.min(1,(score-2)/4)));
}
function signal(rows){
 if(rows.length<70)return null;
 const ind=calculate(rows);
 const p=rows[rows.length-1].close;
 let score=0,side=null;
 if(ind.ema20>ind.ema60)score++;
 if(ind.ema20<ind.ema60)score--;
 if(ind.macd>0)score++;
 if(ind.macd<0)score--;
 if(ind.rsi>50 && ind.rsi<70)score++;
 if(ind.rsi<50 && ind.rsi>30)score--;
 if(score>=2 && ind.ema20>ind.ema60)side="long";
 if(score<=-2 && ind.ema20<ind.ema60)side="short";
 return {side,score,price:p,ind};
}
async function scanMarket(){
 if(!state.auto||busy)return;
 busy=true;
 try{
  const tf=document.getElementById("timeframe").value;
  for(const s of SYMBOLS){
   if(!state.auto)break;
   if(state.positions[s])continue;
   const rows=await getCandles(s,tf);
   candles[s]=rows;
   const sig=signal(rows);
   if(!sig||!sig.side)continue;
   const strength=Math.abs(sig.score);
   if(strength<2)continue;
   const lev=chooseLeverage(strength);
   openPosition(s,sig.side,lev,getMargin(),"AUTO");
  }
 }catch(e){log("扫描失败："+e.message)}
 finally{busy=false}
}
function openPosition(symbol,side,lev,margin,source){
 if(state.positions[symbol])return false;
 const price=prices[symbol];
 if(!price||!Number.isFinite(price)){log(nameOf(symbol)+"没有有效行情，取消开仓");return false;}
 lev=Math.max(1,Math.min(150,Number(lev)||80));
 margin=Math.max(5,Math.min(200,Number(margin)||200));
 const notional=margin*lev;
 const entryFee=notional*FEE;
 if(available()<margin+entryFee){
  log("余额不足，无法开仓："+nameOf(symbol));
  return false;
 }
 const qty=notional/price;
 const sl=getSL(),tp=getTP();
 const p={
  symbol,side,entry:price,price,lev,margin,notional,qty,
  entryFee,sl,tp,source,
  stop:side==="long"?price*(1-sl):price*(1+sl),
  take:side==="long"?price*(1+tp):price*(1-tp),
  time:Date.now()
 };
 state.wallet-=entryFee;
 state.positions[symbol]=p;
 saveState();renderAll();
 log("开仓 "+nameOf(symbol)+" "+(side==="long"?"做多":"做空")+" · "+lev+"倍 · 保证金 "+money(margin)+"U");
 return true;
}
function manualOpen(side){
 const s=document.getElementById("manualSymbol").value;
 const lev=Number(document.getElementById("manualLev").value)||80;
 if(lev>150||lev<1){alert("手动杠杆范围为1–150倍");return;}
 openPosition(s,side,lev,getMargin(),"MANUAL");
}
function closePosition(symbol,reason){
 const p=state.positions[symbol];
 if(!p)return;
 const price=prices[symbol]||p.entry;
 const pnl=calcPnl(p,price);
 const exitFee=p.qty*price*FEE;
 const net=pnl-exitFee;
 state.wallet+=p.margin+net;
 state.realized+=net-p.entryFee;
 state.history.unshift({
  time:new Date().toLocaleString(),
  symbol:nameOf(symbol),side:p.side,lev:p.lev,
  margin:p.margin,pnl:net-p.entryFee,reason
 });
 if(state.history.length>300)state.history.length=300;
 delete state.positions[symbol];
 saveState();renderAll();
 log("平仓 "+nameOf(symbol)+" · "+reason+" · 净盈亏 "+money(net-p.entryFee)+"U");
}
function monitorPositions(){
 for(const s of Object.keys(state.positions)){
  const p=state.positions[s],price=prices[s];
  if(!price)continue;
  p.price=price;
  const pnl=calcPnl(p,price);
  const move=p.side==="long"?(price-p.entry)/p.entry:(p.entry-price)/p.entry;
  if(move<=-p.sl){closePosition(s,"止损");continue;}
  if(move>=p.tp){closePosition(s,"止盈");continue;}
  // 简化模拟强平线：仅作风险提示，不代表交易所真实强平算法
  const adverse=p.side==="long"?(p.entry-price)/p.entry:(price-p.entry)/p.entry;
  if(adverse>=0.0065){closePosition(s,"模拟风险强制平仓");continue;}
 }
 renderPositions();renderAccount();
}
function renderPositions(){
 const el=document.getElementById("positions");
 const ps=Object.values(state.positions);
 if(!ps.length){el.innerHTML='<div class="status">当前没有持仓</div>';return;}
 el.innerHTML=ps.map(p=>{
  const price=prices[p.symbol]||p.entry;
  const pnl=calcPnl(p,price)-p.qty*price*FEE-p.entryFee;
  const direction=p.side==="long"?"做多":"做空";
  const cls=pnl>=0?"green":"red";
  return `<div class="position">
   <h4>${nameOf(p.symbol)} 永续 <span class="pill">${direction}</span> <span class="pill">${p.lev}倍</span></h4>
   <div class="posgrid">
    <div><small>保证金</small><b>${money(p.margin)} USDT</b></div>
    <div><small>名义仓位</small><b>${money(p.notional)} USDT</b></div>
    <div><small>开仓价格</small><b>${money(p.entry)}</b></div>
    <div><small>实时价格</small><b>${money(price)}</b></div>
    <div><small>未实现盈亏（估算）</small><b class="${cls}">${money(pnl)} USDT</b></div>
    <div><small>持仓数量</small><b>${p.qty.toFixed(6)}</b></div>
    <div><small>止盈价格</small><b class="green">${money(p.take)}</b></div>
    <div><small>止损价格</small><b class="red">${money(p.stop)}</b></div>
   </div>
   <button class="danger full" style="margin-top:12px" onclick="closePosition('${p.symbol}','手动平仓')">模拟平仓</button>
  </div>`;
 }).join("");
}
function renderHistory(){
 const el=document.getElementById("history");
 if(!state.history.length){el.innerHTML='<tr><td colspan="6">暂无记录</td></tr>';return;}
 el.innerHTML=state.history.slice(0,100).map(x=>
 `<tr><td>${x.time}</td><td>${x.symbol}</td><td>${x.side==="long"?"多":"空"}</td><td>${x.lev}x</td><td>${money(x.margin)}</td><td class="${x.pnl>=0?"green":"red"}">${money(x.pnl)}</td></tr>`
 ).join("");
 const wins=state.history.filter(x=>x.pnl>0).length;
 const losses=state.history.filter(x=>x.pnl<=0).length;
 document.getElementById("tradeCount").textContent=state.history.length;
 document.getElementById("winCount").textContent=wins;
 document.getElementById("lossCount").textContent=losses;
 document.getElementById("winRate").textContent=state.history.length?(wins/state.history.length*100).toFixed(1)+"%":"0%";
}
function renderAll(){renderAccount();renderPositions();renderHistory();}
function startAuto(){
 state.auto=true;saveState();renderAccount();
 if(autoTimer)clearInterval(autoTimer);
 const seconds=Number(document.getElementById("scanSeconds").value)||15;
 scanMarket();
 autoTimer=setInterval(scanMarket,seconds*1000);
 log("自动量化已启动，正在扫描市场");
}
function stopAuto(){
 state.auto=false;saveState();
 if(autoTimer)clearInterval(autoTimer);
 autoTimer=null;renderAccount();
 log("自动量化已停止，现有持仓仍会监控");
}
function resetAccount(){
 if(!confirm("确定清空模拟账户、持仓和历史交易吗？"))return;
 stopAuto();
 state={wallet:INITIAL,positions:{},history:[],realized:0,auto:false};
 saveState();renderAll();log("模拟账户已重置");
}
function clearHistory(){
 if(!confirm("确定清空历史记录吗？"))return;
 state.history=[];saveState();renderHistory();
}
function exportCSV(){
 const rows=[["时间","币种","方向","杠杆","保证金","盈亏","原因"]];
 state.history.forEach(x=>rows.push([x.time,x.symbol,x.side,x.lev,x.margin,x.pnl,x.reason||""]));
 const csv="\ufeff"+rows.map(r=>r.map(v=>'"'+String(v??"").replace(/"/g,'""')+'"').join(",")).join("\n");
 const blob=new Blob([csv],{type:"text/csv;charset=utf-8"});
 const url=URL.createObjectURL(blob);
 const a=document.createElement("a");a.href=url;a.download="V85交易记录.csv";a.click();
 URL.revokeObjectURL(url);
}
async function refreshAll(){
 await updatePrices();
 monitorPositions();
}
function restoreAuto(){
 if(state.auto){
  log("检测到上次自动运行状态，正在恢复");
  startAuto();
 }
}
renderAll();
updatePrices();
loadChart();
priceTimer=setInterval(refreshAll,5000);
chartTimer=setInterval(()=>{
 const symbol=document.getElementById("chartSymbol").value;
 const tf=document.getElementById("timeframe").value;
 loadChart();
},30000);
restoreAuto();
document.addEventListener("visibilitychange",()=>{
 if(!document.hidden){
  updatePrices();
  if(state.auto&&!autoTimer)startAuto();
 }
});
window.addEventListener("resize",()=>{
 const s=document.getElementById("chartSymbol").value;
 if(candles[s])drawChart(candles[s]);
});
</script>
</body>
</html>


