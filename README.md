btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>BTC Quant Simulator V8.1</title>
<script src="https://unpkg.com/lightweight-charts@4.2.2/dist/lightweight-charts.standalone.production.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b0e11;color:#eaecef;font:13px Arial,"Microsoft YaHei",sans-serif}
header{background:#151a21;padding:15px;border-bottom:1px solid #303846;display:flex;justify-content:space-between;gap:8px;align-items:center}
h2{margin:0;color:#f0b90b;font-size:19px}
main{max-width:1100px;margin:auto;padding:12px}
.panel{background:#151a21;border:1px solid #303846;border-radius:9px;padding:13px;margin-bottom:12px}
.title{font-weight:bold;color:#f0b90b;margin-bottom:12px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
.stat{background:#202630;border-radius:7px;padding:10px;min-width:0}
.stat small{display:block;color:#929aa5;margin-bottom:7px}
.stat strong{font-size:17px;overflow-wrap:anywhere}
input,select,button{background:#202630;color:#eee;border:1px solid #39414d;border-radius:5px;padding:10px;font-size:13px}
input,select{width:100%;margin-top:5px}
button{cursor:pointer}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.row>*{flex:1}
label{font-size:12px;color:#aeb6c2}
.btn{font-weight:bold}
.primary{background:#f0b90b;color:#111;border:0}
.long{background:#0b9b69;color:white;border:0}
.short{background:#d93650;color:white;border:0}
.gray{background:#303946}
.green{color:#0ecb81!important}
.red{color:#f6465d!important}
.yellow{color:#f0b90b}
.muted,.notice{color:#929aa5}
.notice{font-size:11px;line-height:1.7}
#chart{height:300px;width:100%;margin-top:10px}
#log,#history,#news{max-height:300px;overflow:auto}
.item{padding:9px 3px;border-bottom:1px solid #29303a;line-height:1.7;overflow-wrap:anywhere}
.item a{color:#f0b90b;text-decoration:none}
.checks{display:flex;gap:12px;flex-wrap:wrap;margin:10px 0}
.checks label{display:flex;align-items:center;gap:5px}
.checks input{width:auto;margin:0}
table{width:100%;border-collapse:collapse;font-size:12px}
td,th{padding:8px 4px;border-bottom:1px solid #29303a;text-align:left}
</style>
</head>
<body>
<header>
 <div><h2>QUANT TERMINAL V8.1</h2><small>全自动模拟合约交易终端</small></div>
 <div id="connection" class="yellow">正在连接行情...</div>
</header>
<main>

<div class="panel">
 <div class="title">账户总览 · USDT</div>
 <div class="grid">
  <div class="stat"><small>账户总权益</small><strong id="equity">10,000.00</strong></div>
  <div class="stat"><small>可用余额</small><strong id="balance">10,000.00</strong></div>
  <div class="stat"><small>冻结保证金</small><strong id="locked">0.00</strong></div>
  <div class="stat"><small>未实现盈亏</small><strong id="unrealized">0.00</strong></div>
  <div class="stat"><small>累计已实现盈亏</small><strong id="realized">0.00</strong></div>
  <div class="stat"><small>历史胜率</small><strong id="winrate">0%</strong></div>
 </div>
</div>

<div class="panel">
 <div class="title">实时合约行情</div>
 <div class="grid">
  <div class="stat"><small>BTC / USDT</small><strong id="BTCUSDT">等待数据</strong></div>
  <div class="stat"><small>ETH / USDT</small><strong id="ETHUSDT">等待数据</strong></div>
  <div class="stat"><small>SOL / USDT</small><strong id="SOLUSDT">等待数据</strong></div>
  <div class="stat"><small>数据来源</small><strong id="sourceName">连接中</strong></div>
 </div>
 <p class="notice" id="marketTime">行情更新时间：等待数据</p>
</div>

<div class="panel">
 <div class="title">专业 K 线图</div>
 <div class="row">
  <select id="symbol">
   <option value="BTCUSDT">BTC / USDT</option>
   <option value="ETHUSDT">ETH / USDT</option>
   <option value="SOLUSDT">SOL / USDT</option>
  </select>
  <select id="chartTf">
   <option value="1m">1分钟</option>
   <option value="3m">3分钟</option>
   <option value="5m">5分钟</option>
   <option value="15m" selected>15分钟</option>
   <option value="30m">30分钟</option>
   <option value="1h">1小时</option>
   <option value="4h">4小时</option>
   <option value="1d">1天</option>
  </select>
  <button class="gray" id="refreshChart">刷新K线</button>
 </div>
 <div id="chart"></div>
 <p class="notice" id="chartStatus">等待K线数据</p>
</div>

<div class="panel">
 <div class="title">自动量化交易策略</div>
 <div class="checks">
  <label><input type="checkbox" class="tfCheck" value="1m" checked>1分钟</label>
  <label><input type="checkbox" class="tfCheck" value="3m">3分钟</label>
  <label><input type="checkbox" class="tfCheck" value="5m" checked>5分钟</label>
  <label><input type="checkbox" class="tfCheck" value="15m" checked>15分钟</label>
  <label><input type="checkbox" class="tfCheck" value="30m">30分钟</label>
  <label><input type="checkbox" class="tfCheck" value="1h">1小时</label>
  <label><input type="checkbox" class="tfCheck" value="4h">4小时</label>
  <label><input type="checkbox" class="tfCheck" value="1d">1天</label>
 </div>
 <div class="row">
  <button class="primary btn" id="autoBtn">启动自动模拟</button>
  <button class="gray btn" id="pauseBtn">暂停新开仓</button>
 </div>
 <div class="stat" style="margin-top:10px">
  <small>最新策略判断</small>
  <strong id="signal">等待行情</strong>
 </div>
 <p class="notice">策略结合 EMA20、EMA60、RSI14、MACD 和多周期趋势。行情持续扫描，但只在信号达到条件时尝试开仓。暂停新开仓不会关闭现有持仓。</p>
</div>

<div class="panel">
 <div class="title">交易参数设置</div>
 <div class="grid">
  <label>每笔保证金（5–200 USDT）
   <input id="marginInput" type="number" min="5" max="200" value="200">
  </label>
  <label>杠杆（1–50倍）
   <input id="leverageInput" type="number" min="1" max="50" value="5">
  </label>
  <label>止损幅度（%）
   <input id="slInput" type="number" min=".1" max="10" step=".1" value="1.2">
  </label>
  <label>止盈幅度（%）
   <input id="tpInput" type="number" min=".1" max="20" step=".1" value="2.5">
  </label>
 </div>
 <p class="notice">动态风控：根据连续亏损降低实际保证金。保证金设置200 USDT不代表每次都必须使用200 USDT。</p>
</div>

<div class="panel">
 <div class="title">手动模拟交易</div>
 <div class="row">
  <button class="long btn" id="manualLong">模拟做多</button>
  <button class="short btn" id="manualShort">模拟做空</button>
 </div>
</div>

<div class="panel">
 <div class="title">当前持仓</div>
 <div id="positions" class="muted">暂无持仓</div>
</div>

<div class="panel">
 <div class="title">完整交易记录</div>
 <div class="row">
  <button class="gray" id="exportHistory">导出交易记录</button>
  <span class="muted" id="historyCount">0笔交易</span>
 </div>
 <div id="history" class="muted" style="margin-top:8px">暂无记录</div>
</div>

<div class="panel">
 <div class="title">国际加密货币新闻 · 中文版</div>
 <div class="row">
  <button class="primary" id="refreshNews">立即更新新闻</button>
  <span id="newsStatus" class="muted">等待更新</span>
 </div>
 <div id="news" style="margin-top:10px">新闻加载中...</div>
 <p class="notice">显示英文原文、中文翻译、新闻来源和原文链接。翻译服务可能有额度或网络限制。</p>
</div>

<div class="panel">
 <div class="title">系统运行日志</div>
 <div id="log"></div>
</div>

<div class="panel">
 <div class="title">系统设置与说明</div>
 <p class="notice">
 初始模拟本金：10,000 USDT。<br>
 逐仓保证金：5–200 USDT。<br>
 杠杆：1–50倍。<br>
 手续费：每边0.05%。<br>
 只进行虚拟交易，不连接真实账户。<br>
 自动运行状态和交易记录保存在本机浏览器。<br>
 手机后台休眠期间，策略无法保证持续运行。<br>
 强平价为简化估算，不代表交易所真实强平价格。
 </p>
 <button class="gray" id="resetBtn">重置模拟账户</button>
</div>
</main>

<script>
const $=id=>document.getElementById(id);
const symbols=["BTCUSDT","ETHUSDT","SOLUSDT"];
const FEE=.0005;
let prices={BTCUSDT:0,ETHUSDT:0,SOLUSDT:0};
let priceSource={};
let priceTime={};
let ws=null,chart=null,candleSeries=null;
let auto=false,scanBusy=false,logs=[];
let positions=[],history=[];
let account={balance:10000,realized:0,peak:10000,lossStreak:0};
let lastEntry={},lastSignal={},chartData=[];
let newsItems=[];
let spotFallback={};
let wsRetry=0;

function save(){
 try{
  localStorage.setItem("quantV81",JSON.stringify({
   account,positions,history,lastEntry,auto,
   newsItems,settings:{
    margin:$("marginInput").value,
    leverage:$("leverageInput").value,
    sl:$("slInput").value,tp:$("tpInput").value,
    symbol:$("symbol").value,chartTf:$("chartTf").value,
    tfs:selectedTFs()
   }
  }));
 }catch(e){log("本地保存失败："+e.message)}
}
function load(){
 try{
  const x=JSON.parse(localStorage.getItem("quantV81"));
  if(!x)return;
  account=x.account||account;
  positions=x.positions||[];
  history=x.history||[];
  lastEntry=x.lastEntry||{};
  auto=!!x.auto;
  newsItems=x.newsItems||[];
  const s=x.settings||{};
  if(s.margin)$("marginInput").value=s.margin;
  if(s.leverage)$("leverageInput").value=s.leverage;
  if(s.sl)$("slInput").value=s.sl;
  if(s.tp)$("tpInput").value=s.tp;
  if(s.symbol)$("symbol").value=s.symbol;
  if(s.chartTf)$("chartTf").value=s.chartTf;
  if(s.tfs){
   document.querySelectorAll(".tfCheck").forEach(c=>c.checked=s.tfs.includes(c.value));
  }
 }catch(e){console.log(e)}
}
function fmt(n){
 return Number(n||0).toLocaleString("en-US",{minimumFractionDigits:2,maximumFractionDigits:2});
}
function log(s){
 logs.unshift(new Date().toLocaleTimeString()+"　"+s);
 logs=logs.slice(0,60);
 $("log").innerHTML=logs.map(x=>`<div class="item">${x}</div>`).join("");
}
function locked(){return positions.reduce((a,p)=>a+p.margin,0)}
function unrealized(){
 return positions.reduce((a,p)=>{
  const price=prices[p.symbol]||p.entry;
  return a+p.side*(price-p.entry)*p.qty;
 },0);
}
function equity(){return account.balance+locked()+unrealized()}
function render(){
 const eq=equity(),u=unrealized();
 $("equity").textContent=fmt(eq);
 $("balance").textContent=fmt(account.balance);
 $("locked").textContent=fmt(locked());
 $("unrealized").textContent=fmt(u);
 $("realized").textContent=fmt(account.realized);
 $("unrealized").className=u>=0?"green":"red";
 $("realized").className=account.realized>=0?"green":"red";
 const wins=history.filter(x=>x.pnl>0).length;
 $("winrate").textContent=(history.length?Math.round(wins/history.length*100):0)+"%";
 $("historyCount").textContent=history.length+"笔交易";
 $("positions").innerHTML=positions.length?positions.map(p=>{
  const price=prices[p.symbol]||p.entry;
  const pnl=p.side*(price-p.entry)*p.qty;
  return `<div class="item">
   <b>${p.symbol}</b>　
   <span class="${p.side===1?"green":"red"}">${p.side===1?"模拟做多":"模拟做空"}</span><br>
   开仓价：${fmt(p.entry)}　当前价：${fmt(price)}<br>
   保证金：${fmt(p.margin)}　杠杆：${p.leverage}倍<br>
   名义仓位：${fmt(p.notional)} USDT<br>
   止损：${fmt(p.sl)}　止盈：${fmt(p.tp)}<br>
   浮动盈亏：<b class="${pnl>=0?"green":"red"}">${fmt(pnl)}</b>
   <button class="gray" onclick="closePosition('${p.id}')">模拟平仓</button>
  </div>`;
 }).join(""):"暂无持仓";
 $("history").innerHTML=history.slice(0,100).map(x=>
  `<div class="item">
  ${x.time}<br>
  ${x.symbol}　${x.side===1?"做多":"做空"}　${x.reason}<br>
  开仓：${fmt(x.entry)}　平仓：${fmt(x.exit)}<br>
  保证金：${fmt(x.margin)}　杠杆：${x.leverage}倍<br>
  净盈亏：<b class="${x.pnl>=0?"green":"red"}">${fmt(x.pnl)} USDT</b>
  </div>`
 ).join("")||"暂无记录";
 $("autoBtn").textContent=auto?"自动运行中":"启动自动模拟";
 $("signal").textContent=lastSignal.text||"等待行情";
}
function selectedTFs(){
 return [...document.querySelectorAll(".tfCheck:checked")].map(x=>x.value);
}
function getParams(){
 const margin=+$("marginInput").value;
 const lev=+$("leverageInput").value;
 const sl=+$("slInput").value;
 const tp=+$("tpInput").value;
 if(!Number.isFinite(margin)||margin<5||margin>200)throw Error("保证金必须在5至200之间");
 if(!Number.isFinite(lev)||lev<1||lev>50)throw Error("杠杆必须在1至50之间");
 if(!Number.isFinite(sl)||sl<.1||sl>10)throw Error("止损范围0.1至10%");
 if(!Number.isFinite(tp)||tp<.1||tp>20)throw Error("止盈范围0.1至20%");
 return {margin,lev,sl:sl/100,tp:tp/100};
}
async function fetchJSON(url,timeout=10000){
 const controller=new AbortController();
 const timer=setTimeout(()=>controller.abort(),timeout);
 try{
  const r=await fetch(url,{signal:controller.signal,cache:"no-store"});
  if(!r.ok)throw Error("HTTP "+r.status);
  return await r.json();
 }finally{clearTimeout(timer)}
}

/* 永续合约标记价格主源 */
async function restPrice(symbol){
 const d=await fetchJSON("https://fapi.binance.com/fapi/v1/premiumIndex?symbol="+symbol);
 const p=Number(d.markPrice);
 if(!Number.isFinite(p)||p<=0)throw Error("合约价格无效");
 return p;
}
/* 现货备用源，必须明确标注 */
async function spotPrice(symbol){
 const d=await fetchJSON("https://data-api.binance.vision/api/v3/ticker/price?symbol="+symbol);
 const p=Number(d.price);
 if(!Number.isFinite(p)||p<=0)throw Error("备用价格无效");
 return p;
}
function setPrice(symbol,p,source){
 if(!Number.isFinite(p)||p<=0)return;
 prices[symbol]=p;
 priceSource[symbol]=source;
 priceTime[symbol]=Date.now();
 $(symbol).textContent=fmt(p);
 const allFresh=symbols.every(s=>prices[s]>0&&Date.now()-priceTime[s]<20000);
 $("sourceName").textContent=source;
 $("marketTime").textContent="最近行情更新："+new Date().toLocaleTimeString();
 $("connection").textContent=allFresh?"行情正常":"部分行情等待更新";
 $("connection").className=allFresh?"green":"yellow";
 render();
 checkStops(symbol);
}
function connectWS(){
 try{if(ws)ws.close()}catch(e){}
 const streams=symbols.map(s=>s.toLowerCase()+"@markPrice@1s");
 const url="wss://fstream.binance.com/market/stream?streams="+streams.join("/");
 try{ws=new WebSocket(url)}catch(e){log("WebSocket创建失败");return}
 ws.onopen=()=>{
  wsRetry=0;
  $("connection").textContent="合约行情已连接";
  log("合约标记价格连接成功");
 };
 ws.onmessage=e=>{
  try{
   const packet=JSON.parse(e.data);
   const d=packet.data||packet;
   if(d.s&&d.p)setPrice(d.s,Number(d.p),"永续合约");
  }catch(err){}
 };
 ws.onerror=()=>{$("connection").textContent="WebSocket异常，尝试备用行情"};
 ws.onclose=()=>{
  $("connection").textContent="行情断开，等待重连";
  if(wsRetry<20){
   wsRetry++;
   setTimeout(connectWS,Math.min(5000*wsRetry,30000));
  }
 };
}
async function refreshPrices(){
 for(const s of symbols){
  if(Date.now()- (priceTime[s]||0)<4000)continue;
  try{
   const p=await restPrice(s);
   setPrice(s,p,"永续合约REST");
   spotFallback[s]=false;
  }catch(e){
   try{
    const p=await spotPrice(s);
    setPrice(s,p,"备用现货参考价");
    spotFallback[s]=true;
   }catch(err){
    $("connection").textContent="行情源不可用";
    $("sourceName").textContent="连接失败";
    log(s+"行情获取失败："+err.message);
   }
  }
 }
}

/* 历史K线：先尝试永续合约，再尝试现货备用数据 */
async function getKlines(symbol,tf,limit=150){
 let data,source="永续合约K线";
 try{
  data=await fetchJSON(`https://fapi.binance.com/fapi/v1/klines?symbol=${symbol}&interval=${tf}&limit=${limit}`);
 }catch(e){
  source="现货备用K线";
  data=await fetchJSON(`https://data-api.binance.vision/api/v3/klines?symbol=${symbol}&interval=${tf}&limit=${limit}`);
 }
 return {
  source,
  data:data.map(x=>({
   time:Math.floor(x[0]/1000),
   open:+x[1],high:+x[2],low:+x[3],close:+x[4]
  }))
 };
}
function createChart(){
 if(chart)return;
 if(!window.LightweightCharts)throw Error("K线图组件加载失败");
 chart=LightweightCharts.createChart($("chart"),{
  width:$("chart").clientWidth,height:300,
  layout:{background:{color:"#151a21"},textColor:"#c7cbd1"},
  grid:{vertLines:{color:"#252a32"},horzLines:{color:"#252a32"}},
  rightPriceScale:{borderColor:"#39414d"},
  timeScale:{borderColor:"#39414d",timeVisible:true},
  crosshair:{mode:0}
 });
 candleSeries=chart.addCandlestickSeries({
  upColor:"#0ecb81",downColor:"#f6465d",
  borderUpColor:"#0ecb81",borderDownColor:"#f6465d",
  wickUpColor:"#0ecb81",wickDownColor:"#f6465d"
 });
 if(window.ResizeObserver){
  new ResizeObserver(()=>chart.applyOptions({width:$("chart").clientWidth})).observe($("chart"));
 }
}
async function loadChart(){
 $("chartStatus").textContent="正在获取K线...";
 try{
  const sym=$("symbol").value,tf=$("chartTf").value;
  const result=await getKlines(sym,tf,180);
  createChart();
  chartData=result.data;
  candleSeries.setData(chartData);
  chart.timeScale().fitContent();
  $("chartStatus").textContent="K线加载成功 · "+result.source+" · "+new Date().toLocaleTimeString();
 }catch(e){
  $("chartStatus").textContent="K线加载失败："+e.message;
  log("K线加载失败："+e.message);
 }
}

/* 技术指标 */
function ema(values,n){
 if(values.length<n)return null;
 let v=values.slice(0,n).reduce((a,b)=>a+b,0)/n;
 const k=2/(n+1);
 for(let i=n;i<values.length;i++)v=values[i]*k+v*(1-k);
 return v;
}
function indicators(data){
 if(data.length<65)return null;
 const c=data.map(x=>x.close);
 let gain=0,loss=0;
 for(let i=c.length-14;i<c.length;i++){
  const d=c[i]-c[i-1];
  if(d>0)gain+=d;else loss-=d;
 }
 const rs=loss===0?100:gain/Math.max(loss,.0000001);
 const rsi=100-100/(1+rs);
 const e12=ema(c,12),e26=ema(c,26);
 const macd=e12-e26;
 const macdSeries=[];
 for(let i=25;i<c.length;i++){
  macdSeries.push(ema(c.slice(0,i+1),12)-ema(c.slice(0,i+1),26));
 }
 const signal=ema(macdSeries,9);
 return {ema20:ema(c,20),ema60:ema(c,60),rsi,macd,signal,last:c[c.length-1]};
}
async function evaluate(symbol){
 const tfs=selectedTFs();
 if(!tfs.length)throw Error("至少选择一个策略周期");
 let votes=[],details=[];
 for(const tf of tfs){
  const result=await getKlines(symbol,tf,100);
  const ind=indicators(result.data);
  if(!ind)continue;
  let dir=0;
  if(ind.ema20>ind.ema60&&ind.rsi>50&&ind.rsi<75&&ind.macd>ind.signal)dir=1;
  if(ind.ema20<ind.ema60&&ind.rsi<50&&ind.rsi>25&&ind.macd<ind.signal)dir=-1;
  votes.push(dir);
  details.push(tf+":"+(dir===1?"多":dir===-1?"空":"观望"));
 }
 const longs=votes.filter(x=>x===1).length;
 const shorts=votes.filter(x=>x===-1).length;
 const need=Math.max(1,Math.ceil(votes.length*.6));
 const side=longs>=need?1:shorts>=need?-1:0;
 lastSignal={text:symbol+"："+(side===1?"多头机会":side===-1?"空头机会":"观望")+" | "+details.join(" / ")};
 return side;
}

/* 模拟逐仓开仓 */
async function openPosition(symbol,side,source="自动策略"){
 if(positions.some(p=>p.symbol===symbol))throw Error("该币种已有持仓");
 const price=prices[symbol];
 if(!price||Date.now()-(priceTime[symbol]||0)>20000)throw Error("行情过期，禁止开仓");
 const cfg=getParams();
 const riskFactor=account.lossStreak>=3?.25:account.lossStreak===2?.5:account.lossStreak===1?.75:1;
 const riskBudget=Math.max(0,equity()*.005*riskFactor);
 const marginCap=riskBudget/(cfg.lev*cfg.sl);
 const margin=Math.min(cfg.margin,marginCap,account.balance/(1+cfg.lev*FEE));
 if(margin<5)throw Error("风险预算不足，暂不允许开仓");
 const notional=margin*cfg.lev;
 const fee=notional*FEE;
 const qty=notional/price;
 const p={
  id:String(Date.now())+Math.random().toString(16).slice(2),
  symbol,side,entry:price,margin,leverage:cfg.lev,qty,
  notional,fee,sl:price*(1-side*cfg.sl),tp:price*(1+side*cfg.tp),
  time:new Date().toLocaleString()
 };
 account.balance-=margin+fee;
 positions.push(p);
 lastEntry[symbol]=Date.now();
 log(source+"："+symbol+" "+(side===1?"模拟做多":"模拟做空")+" 保证金 "+fmt(margin));
 save();render();
}
function closePosition(id,reason="手动平仓"){
 const i=positions.findIndex(p=>p.id===id);
 if(i<0)return;
 const p=positions[i];
 const price=prices[p.symbol]||p.entry;
 const gross=p.side*(price-p.entry)*p.qty;
 const closeFee=p.qty*price*FEE;
 const net=gross-p.fee-closeFee;
 account.balance+=p.margin+gross-closeFee;
 account.realized+=net;
 account.lossStreak=net<0?account.lossStreak+1:0;
 account.peak=Math.max(account.peak,equity());
 history.unshift({
  time:new Date().toLocaleString(),symbol:p.symbol,side:p.side,
  entry:p.entry,exit:price,margin:p.margin,leverage:p.leverage,
  pnl:net,reason
 });
 history=history.slice(0,500);
 positions.splice(i,1);
 log(p.symbol+" "+reason+"，净盈亏 "+fmt(net)+" USDT");
 save();render();
}
window.closePosition=closePosition;
function checkStops(symbol){
 for(const p of [...positions]){
  if(p.symbol!==symbol)continue;
  const price=prices[symbol];
  if(p.side===1&&price<=p.sl)closePosition(p.id,"触发止损");
  else if(p.side===-1&&price>=p.sl)closePosition(p.id,"触发止损");
  else if(p.side===1&&price>=p.tp)closePosition(p.id,"触发止盈");
  else if(p.side===-1&&price<=p.tp)closePosition(p.id,"触发止盈");
 }
}
async function scan(){
 if(!auto||scanBusy)return;
 scanBusy=true;
 try{
  for(const s of symbols){
   if(!auto)break;
   if(!prices[s]||Date.now()-(priceTime[s]||0)>20000)continue;
   if(positions.some(p=>p.symbol===s))continue;
   if(Date.now()-(lastEntry[s]||0)<60000)continue;
   const side=await evaluate(s);
   if(side){
    if(spotFallback[s]){log(s+"当前使用现货备用价格，不使用该价格开新仓");continue}
    await openPosition(s,side);
   }
   save();
  }
 }catch(e){log("策略扫描提示："+e.message)}
 finally{scanBusy=false;render()}
}

/* 新闻和中文翻译 */
async function translateText(text){
 try{
  const url="https://api.mymemory.translated.net/get?q="+encodeURIComponent(text.slice(0,450))+"&langpair=en|zh-CN";
  const d=await fetchJSON(url,12000);
  const translated=d.responseData&&d.responseData.translatedText;
  if(translated&&d.responseStatus===200)return translated;
  return "暂时无法翻译，请查看英文原文。";
 }catch(e){return "中文翻译暂时不可用，请查看英文原文。"}
}
function safeText(s){
 return String(s||"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
async function refreshNews(){
 $("newsStatus").textContent="正在获取国际新闻...";
 try{
  const d=await fetchJSON("https://cryptocurrency.cv/api/news",15000);
  const list=Array.isArray(d)?d:(d.data||d.news||d.results||[]);
  if(!list.length)throw Error("新闻接口没有返回新闻");
  newsItems=[];
  for(const item of list.slice(0,8)){
   const title=item.title||item.name||"Untitled";
   const url=item.url||item.link||"";
   const source=item.source||item.source_name||item.domain||"国际新闻";
   const translated=await translateText(title);
   newsItems.push({
    title,translated,url,source,
    date:item.published_at||item.published||item.created_at||""
   });
  }
  save();
  renderNews();
  $("newsStatus").textContent="更新成功："+new Date().toLocaleTimeString();
  log("国际新闻更新成功，共 "+newsItems.length+" 条");
 }catch(e){
  $("newsStatus").textContent="新闻获取失败："+e.message;
  if(newsItems.length)renderNews();
  else $("news").textContent="新闻接口暂时无法访问，请稍后重试。";
  log("新闻更新失败："+e.message);
 }
}
function renderNews(){
 $("news").innerHTML=newsItems.map(n=>
  `<div class="item">
   <b>${safeText(n.translated)}</b><br>
   <span class="muted">英文原文：${safeText(n.title)}</span><br>
   <span class="muted">来源：${safeText(n.source)} ${safeText(n.date)}</span><br>
   ${n.url?`<a href="${safeText(n.url)}" target="_blank" rel="noopener">阅读新闻原文</a>`:""}
  </div>`
 ).join("")||"暂无新闻";
}

/* 交易记录导出 */
$("exportHistory").onclick=()=>{
 if(!history.length){alert("目前没有交易记录");return}
 const rows=[["时间","币种","方向","开仓价","平仓价","保证金","杠杆","净盈亏","平仓原因"]];
 history.forEach(x=>rows.push([x.time,x.symbol,x.side===1?"做多":"做空",x.entry,x.exit,x.margin,x.leverage,x.pnl,x.reason]));
 const csv="\uFEFF"+rows.map(r=>r.map(v=>'"'+String(v??"").replaceAll('"','""')+'"').join(",")).join("\n");
 const a=document.createElement("a");
 const blob=new Blob([csv],{type:"text/csv;charset=utf-8"});
 a.href=URL.createObjectURL(blob);a.download="V8交易记录.csv";a.click();
 URL.revokeObjectURL(a.href);
};

/* 按钮 */
$("autoBtn").onclick=()=>{
 try{
  getParams();
  if(!selectedTFs().length)throw Error("至少选择一个策略周期");
  auto=true;save();render();
  log("自动模拟扫描已启动");
  scan();
 }catch(e){alert(e.message)}
};
$("pauseBtn").onclick=()=>{
 auto=false;save();render();
 log("自动新开仓已暂停，现有持仓仍监控止盈止损");
};
$("manualLong").onclick=async()=>{
 try{await openPosition($("symbol").value,1,"手动操作")}
 catch(e){alert(e.message)}
};
$("manualShort").onclick=async()=>{
 try{await openPosition($("symbol").value,-1,"手动操作")}
 catch(e){alert(e.message)}
};
$("refreshChart").onclick=loadChart;
$("symbol").onchange=()=>{save();loadChart()};
$("chartTf").onchange=()=>{save();loadChart()};
document.querySelectorAll(".tfCheck").forEach(c=>c.onchange=save);
["marginInput","leverageInput","slInput","tpInput"].forEach(id=>$(id).onchange=save);
$("refreshNews").onclick=refreshNews;

$("resetBtn").onclick=()=>{
 if(!confirm("确定重置账户、持仓和全部交易记录吗？"))return;
 auto=false;
 positions=[];history=[];
 account={balance:10000,realized:0,peak:10000,lossStreak:0};
 lastEntry={};
 localStorage.removeItem("quantV81");
 log("模拟账户已重置");
 save();render();
};

/* 启动 */
load();
render();
if(newsItems.length)renderNews();
connectWS();
refreshPrices();
loadChart();
refreshNews();

setInterval(refreshPrices,5000);
setInterval(()=>{if(auto)scan()},15000);
setInterval(()=>{
 if(document.visibilityState==="visible")loadChart();
},60000);
setInterval(()=>{
 if(document.visibilityState==="visible")refreshNews();
},300000);

/* 页面恢复时重新检查行情和自动策略 */
document.addEventListener("visibilitychange",()=>{
 if(document.visibilityState==="visible"){
  refreshPrices();
  if(auto)scan();
  log("页面重新进入前台，恢复行情检查");
 }
});
window.addEventListener("beforeunload",save);
log("V8.1 已启动，等待行情和新闻数据");
</script>
</body>
</html>


