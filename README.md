btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>BTC Quant Simulator V8</title>
<script src="https://unpkg.com/lightweight-charts@4.2.2/dist/lightweight-charts.standalone.production.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b0e11;color:#eaecef;font-family:Arial,"Microsoft YaHei",sans-serif;font-size:13px}
header{padding:15px;background:#151a21;border-bottom:1px solid #252a32;display:flex;justify-content:space-between;align-items:center}
h2{margin:0;color:#f0b90b;font-size:19px}
main{padding:12px;max-width:1200px;margin:auto}
.panel{background:#151a21;border:1px solid #252a32;border-radius:9px;padding:13px;margin-bottom:12px}
.title{font-weight:bold;color:#f0b90b;margin-bottom:12px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
.stat{background:#202630;padding:10px;border-radius:7px;min-width:0}
.stat small{color:#929aa5;display:block;margin-bottom:7px}
.stat strong{font-size:17px;overflow-wrap:anywhere}
.green{color:#0ecb81!important}.red{color:#f6465d!important}.yellow{color:#f0b90b}
input,select,button{background:#202630;color:#eee;border:1px solid #39414d;border-radius:5px;padding:9px;font-size:13px}
input,select{width:100%;margin-top:5px}
button{cursor:pointer}
button:active{opacity:.7}
.btn{padding:10px 14px;font-weight:bold}
.primary{background:#f0b90b;color:#111;border:0}
.long{background:#0b9b69;color:white;border:0}
.short{background:#d93650;color:white;border:0}
.gray{background:#303946}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.row>*{flex:1}
label{color:#aeb6c2;font-size:12px}
#chart{height:310px;width:100%}
#log,#history{max-height:230px;overflow:auto}
.item{padding:9px 3px;border-bottom:1px solid #29303a;line-height:1.6;overflow-wrap:anywhere}
.checks{display:flex;gap:12px;flex-wrap:wrap;margin:10px 0}
.checks label{display:flex;align-items:center;gap:5px}
.checks input{width:auto;margin:0}
table{width:100%;border-collapse:collapse;font-size:12px}
td,th{padding:8px 4px;border-bottom:1px solid #29303a;text-align:left}
.muted{color:#929aa5}
#connection{font-size:11px;color:#f0b90b}
.notice{font-size:11px;color:#929aa5;line-height:1.7}
</style>
</head>
<body>
<header>
 <div><h2>QUANT TERMINAL V8</h2><small>模拟合约 · 动态量化系统</small></div>
 <div id="connection">行情连接中...</div>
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
  <div class="stat"><small>胜率</small><strong id="winrate">0%</strong></div>
 </div>
</div>

<div class="panel">
 <div class="title">实时行情</div>
 <div class="grid">
  <div class="stat"><small>BTC / USDT</small><strong id="BTCUSDT">--</strong></div>
  <div class="stat"><small>ETH / USDT</small><strong id="ETHUSDT">--</strong></div>
  <div class="stat"><small>SOL / USDT</small><strong id="SOLUSDT">--</strong></div>
  <div class="stat"><small>自动扫描状态</small><strong id="scanStatus">待机</strong></div>
 </div>
</div>

<div class="panel">
 <div class="title">K线行情图</div>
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
  <button class="btn gray" id="refreshChart">刷新图表</button>
 </div>
 <div id="chart"></div>
 <div class="notice">图表来自公开永续合约行情。价格更新取决于网络连接。</div>
</div>

<div class="panel">
 <div class="title">自动量化策略</div>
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
  <button class="btn primary" id="autoBtn">启动自动模拟</button>
  <button class="btn gray" id="pauseBtn">暂停自动交易</button>
 </div>
 <p class="notice">策略综合 EMA20/EMA60、RSI14、MACD 和多周期趋势。短周期寻找入场，大周期辅助确认。没有符合条件的信号就观望。</p>
 <div class="stat"><small>最新策略判断</small><strong id="signal">等待行情数据</strong></div>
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
 <p class="notice">动态风控会根据连续亏损和账户权益下调实际保证金。每笔保证金不会超过你的设置，也不会超过风险预算。</p>
</div>

<div class="panel">
 <div class="title">手动模拟下单</div>
 <div class="row">
  <button class="btn long" id="manualLong">模拟做多</button>
  <button class="btn short" id="manualShort">模拟做空</button>
 </div>
 <p class="notice">手动订单同样受余额、保证金和风险限制。所有订单均为虚拟交易。</p>
</div>

<div class="panel">
 <div class="title">当前持仓</div>
 <div id="positions" class="muted">暂无持仓</div>
</div>

<div class="panel">
 <div class="title">交易记录</div>
 <div id="history" class="muted">暂无记录</div>
</div>

<div class="panel">
 <div class="title">系统运行日志</div>
 <div id="log"></div>
</div>

<div class="panel">
 <div class="title">V8 系统说明</div>
 <p class="notice">
  1. 本系统只使用模拟资金，不连接真实交易账户。<br>
  2. 初始模拟资金为10,000 USDT。<br>
  3. 行情使用公开的 USDⓈ-M 永续合约市场数据。<br>
  4. 自动策略属于实验性规则，不保证盈利。<br>
  5. 强平价采用简化估算，不等于交易所实际强平算法。<br>
  6. 网页关闭或手机进入后台后，自动交易可能暂停。<br>
  7. 交易手续费按每边0.05%模拟，未额外模拟滑点。
 </p>
 <button class="btn gray" id="resetBtn">重置模拟账户</button>
</div>
</main>

<script>
const $=id=>document.getElementById(id);
const symbols=["BTCUSDT","ETHUSDT","SOLUSDT"];
const intervals=["1m","3m","5m","15m","30m","1h","4h","1d"];
const FEE=.0005;
let prices={BTCUSDT:0,ETHUSDT:0,SOLUSDT:0};
let candles={},chart,series,ws,auto=false,scanBusy=false;
let positions=[],history=[],logs=[];
let account={balance:10000,realized:0,peak:10000,lossStreak:0};
let lastEntry={},lastSignals={};

function save(){
 localStorage.setItem("quantV8",JSON.stringify({account,positions,history,auto,lastEntry}));
}
function load(){
 try{
  let x=JSON.parse(localStorage.getItem("quantV8"));
  if(x){account=x.account||account;positions=x.positions||[];history=x.history||[];lastEntry=x.lastEntry||{};auto=false;}
 }catch(e){}
}
function log(s){
 logs.unshift(new Date().toLocaleTimeString()+"  "+s);
 logs=logs.slice(0,40);
 $("log").innerHTML=logs.map(x=>`<div class="item">${x}</div>`).join("");
}
function fmt(n){return Number(n||0).toLocaleString("en-US",{minimumFractionDigits:2,maximumFractionDigits:2})}
function unrealized(){
 return positions.reduce((a,p)=>a+p.side*(prices[p.symbol]-p.entry)*p.qty,0);
}
function locked(){
 return positions.reduce((a,p)=>a+p.margin,0);
}
function equity(){return account.balance+locked()+unrealized()}
function render(){
 let u=unrealized(),eq=equity();
 $("equity").textContent=fmt(eq);
 $("balance").textContent=fmt(account.balance);
 $("locked").textContent=fmt(locked());
 $("unrealized").textContent=fmt(u);
 $("realized").textContent=fmt(account.realized);
 ["unrealized","realized"].forEach(id=>{
  $(id).className=(Number($(id).textContent.replaceAll(",",""))>=0?"green":"red");
 });
 let wins=history.filter(x=>x.pnl>0).length;
 $("winrate").textContent=(history.length?Math.round(wins/history.length*100):0)+"%";
 $("positions").innerHTML=positions.length?positions.map(p=>{
  let price=prices[p.symbol]||p.entry;
  let pnl=p.side*(price-p.entry)*p.qty;
  return `<div class="item">
  <b>${p.symbol}</b> <span class="${p.side===1?"green":"red"}">${p.side===1?"做多":"做空"}</span><br>
  开仓价：${fmt(p.entry)}　现价：${fmt(price)}<br>
  保证金：${fmt(p.margin)}　杠杆：${p.leverage}x<br>
  名义仓位：${fmt(p.margin*p.leverage)} USDT<br>
  止损：${fmt(p.sl)}　止盈：${fmt(p.tp)}<br>
  预估盈亏：<b class="${pnl>=0?"green":"red"}">${fmt(pnl)}</b>
  <button onclick="closePosition('${p.id}')" class="gray" style="float:right">模拟平仓</button>
  </div>`;
 }).join(""):"暂无持仓";
 $("history").innerHTML=history.slice(0,30).map(x=>
 `<div class="item">${x.time}　${x.symbol}　${x.side===1?"做多":"做空"}<br>
 开仓 ${fmt(x.entry)} → 平仓 ${fmt(x.exit)}　
 净盈亏 <b class="${x.pnl>=0?"green":"red"}">${fmt(x.pnl)}</b></div>`
 ).join("")||"暂无记录";
 renderStatus();
}
function renderStatus(){
 $("scanStatus").textContent=auto?"自动扫描中":"已暂停";
 $("autoBtn").textContent=auto?"自动运行中":"启动自动模拟";
}
function indicators(data){
 if(data.length<65)return null;
 let closes=data.map(x=>x.close);
 function ema(arr,n){
  let k=2/(n+1),v=arr.slice(0,n).reduce((a,b)=>a+b,0)/n;
  for(let i=n;i<arr.length;i++)v=arr[i]*k+v*(1-k);
  return v;
 }
 let gains=0,losses=0;
 for(let i=closes.length-15;i<closes.length;i++){
  let d=closes[i]-closes[i-1];
  if(d>0)gains+=d;else losses-=d;
 }
 let rs=losses===0?100:gains/Math.max(losses,.0000001);
 let rsi=100-100/(1+rs);
 let macd=ema(closes,12)-ema(closes,26);
 let signal=ema(closes.slice(-35),9);
 return {ema20:ema(closes,20),ema60:ema(closes,60),rsi,macd,signal,last:closes.at(-1)};
}
async function getKlines(symbol,tf,limit=120){
 let url=`https://fapi.binance.com/fapi/v1/klines?symbol=${symbol}&interval=${tf}&limit=${limit}`;
 let r=await fetch(url);
 if(!r.ok)throw Error("K线接口错误 "+r.status);
 let d=await r.json();
 return d.map(x=>({time:Math.floor(x[0]/1000),open:+x[1],high:+x[2],low:+x[3],close:+x[4],volume:+x[5]}));
}
async function loadChart(){
 let sym=$("symbol").value,tf=$("chartTf").value;
 try{
  let data=await getKlines(sym,tf,180);
  if(!chart){
   chart=LightweightCharts.createChart($("chart"),{
    layout:{background:{color:"#151a21"},textColor:"#c7cbd1"},
    grid:{vertLines:{color:"#252a32"},horzLines:{color:"#252a32"}},
    rightPriceScale:{borderColor:"#39414d"},
    timeScale:{borderColor:"#39414d",timeVisible:true},
    crosshair:{mode:0}
   });
   series=chart.addCandlestickSeries({
    upColor:"#0ecb81",downColor:"#f6465d",
    borderUpColor:"#0ecb81",borderDownColor:"#f6465d",
    wickUpColor:"#0ecb81",wickDownColor:"#f6465d"
   });
   new ResizeObserver(()=>chart.applyOptions({width:$("chart").clientWidth})).observe($("chart"));
  }
  series.setData(data);
  chart.timeScale().fitContent();
  $("connection").textContent="K线已更新";
 }catch(e){$("connection").textContent="行情连接失败";log("K线加载失败："+e.message)}
}
function connectWS(){
 if(ws){try{ws.close()}catch(e){}}
 let streams=symbols.map(s=>s.toLowerCase()+"@markPrice@1s");
 ws=new WebSocket("wss://fstream.binance.com/stream?streams="+streams.join("/"));
 ws.onopen=()=>$("connection").textContent="永续合约行情已连接";
 ws.onmessage=e=>{
  try{
   let d=JSON.parse(e.data).data;
   if(d.s&&d.p){
    prices[d.s]=+d.p;
    $(d.s).textContent=fmt(d.p);
    render();
    checkStops(d.s);
   }
  }catch(err){}
 };
 ws.onerror=()=>$("connection").textContent="行情连接异常";
 ws.onclose=()=>{
  $("connection").textContent="行情断开，等待重连";
  setTimeout(connectWS,5000);
 };
}
function selectedTFs(){
 return [...document.querySelectorAll(".tfCheck:checked")].map(x=>x.value);
}
function getParams(){
 let margin=+$("marginInput").value,lev=+$("leverageInput").value;
 let sl=+$("slInput").value,tp=+$("tpInput").value;
 if(!Number.isFinite(margin)||margin<5||margin>200)throw Error("保证金必须在5至200之间");
 if(!Number.isFinite(lev)||lev<1||lev>50)throw Error("杠杆必须在1至50之间");
 if(!Number.isFinite(sl)||sl<.1||sl>10)throw Error("止损范围0.1至10%");
 if(!Number.isFinite(tp)||tp<.1||tp>20)throw Error("止盈范围0.1至20%");
 return {margin,lev,sl:sl/100,tp:tp/100};
}
async function evaluate(symbol){
 let tfs=selectedTFs();
 if(!tfs.length)throw Error("请至少选择一个策略周期");
 let votes=[],details=[];
 for(let tf of tfs){
  let data=await getKlines(symbol,tf,100);
  let ind=indicators(data);
  if(!ind)continue;
  let direction=0;
  if(ind.ema20>ind.ema60&&ind.rsi>50&&ind.rsi<75&&ind.macd>0)direction=1;
  if(ind.ema20<ind.ema60&&ind.rsi<50&&ind.rsi>25&&ind.macd<0)direction=-1;
  votes.push(direction);
  details.push(tf+":"+(direction===1?"多":direction===-1?"空":"观望"));
 }
 if(!votes.length)return 0;
 let longs=votes.filter(x=>x===1).length;
 let shorts=votes.filter(x=>x===-1).length;
 let need=Math.max(1,Math.ceil(votes.length*.6));
 let result=longs>=need?1:shorts>=need?-1:0;
 lastSignals[symbol]=details.join(" / ");
 return result;
}
async function openPosition(symbol,side,source="自动策略"){
 if(positions.some(p=>p.symbol===symbol))return;
 let price=prices[symbol];
 if(!price||!Number.isFinite(price))throw Error("尚未取得有效行情");
 let cfg=getParams();
 let eq=equity();
 let riskFactor=account.lossStreak>=3?.25:account.lossStreak===2?.5:account.lossStreak===1?.75:1;
 let riskBudget=eq*.005*riskFactor;
 let marginCap=riskBudget/(cfg.lev*cfg.sl);
 let margin=Math.min(cfg.margin,marginCap,account.balance/(1+cfg.lev*FEE));
 if(margin<5)throw Error("风险预算或余额不足，暂不允许开仓");
 let notional=margin*cfg.lev;
 let fee=notional*FEE;
 let qty=notional/price;
 let sl=price*(1-side*cfg.sl),tp=price*(1+side*cfg.tp);
 account.balance-=margin+fee;
 let p={id:String(Date.now())+Math.random().toString(16).slice(2),symbol,side,entry:price,margin,leverage:cfg.lev,qty,sl,tp,fee,notional};
 positions.push(p);
 lastEntry[symbol]=Date.now();
 log(`${source}：${symbol} ${side===1?"做多":"做空"}，保证金 ${fmt(margin)}，${cfg.lev}倍`);
 save();render();
}
function closePosition(id,reason="手动平仓"){
 let i=positions.findIndex(p=>p.id===id);
 if(i<0)return;
 let p=positions[i],price=prices[p.symbol]||p.entry;
 let gross=p.side*(price-p.entry)*p.qty;
 let closeFee=p.qty*price*FEE;
 let net=gross-p.fee-closeFee;
 account.balance+=p.margin+gross-closeFee;
 account.realized+=net;
 account.lossStreak=net<0?account.lossStreak+1:0;
 account.peak=Math.max(account.peak,equity());
 history.unshift({time:new Date().toLocaleString(),symbol:p.symbol,side:p.side,entry:p.entry,exit:price,pnl:net});
 history=history.slice(0,200);
 positions.splice(i,1);
 log(`${p.symbol} ${reason}，净盈亏 ${fmt(net)} USDT`);
 save();render();
}
window.closePosition=closePosition;
function checkStops(symbol){
 for(let p of [...positions]){
  if(p.symbol!==symbol)continue;
  let price=prices[symbol];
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
  for(let s of symbols){
   if(!auto)break;
   if(positions.some(p=>p.symbol===s))continue;
   if(Date.now()-(lastEntry[s]||0)<60000)continue;
   let side=await evaluate(s);
   $("signal").textContent=s+"："+(side===1?"多头机会":side===-1?"空头机会":"暂时观望")+"；"+(lastSignals[s]||"");
   if(side)await openPosition(s,side);
  }
 }catch(e){log("扫描提示："+e.message)}
 finally{scanBusy=false}
}
$("autoBtn").onclick=()=>{
 try{getParams();if(!selectedTFs().length)throw Error("请先选择策略周期");auto=true;renderStatus();log("自动模拟交易已启动");scan()}
 catch(e){alert(e.message)}
};
$("pauseBtn").onclick=()=>{auto=false;renderStatus();log("自动开仓已暂停，持仓止盈止损仍继续监控")};
$("manualLong").onclick=()=>{try{openPosition($("symbol").value,1,"手动操作")}catch(e){alert(e.message)}};
$("manualShort").onclick=()=>{try{openPosition($("symbol").value,-1,"手动操作")}catch(e){alert(e.message)}};
$("refreshChart").onclick=loadChart;
$("symbol").onchange=loadChart;
$("chartTf").onchange=loadChart;
$("resetBtn").onclick=()=>{
 if(!confirm("确定清空所有模拟账户数据并恢复10,000 USDT吗？"))return;
 auto=false;positions=[];history=[];logs=[];
 account={balance:10000,realized:0,peak:10000,lossStreak:0};
 lastEntry={};localStorage.removeItem("quantV8");
 log("模拟账户已重置");render();
};
load();
render();
connectWS();
loadChart();
setInterval(()=>{if(auto)scan()},15000);
setInterval(()=>{if(!chart)loadChart()},30000);
setInterval(()=>{if(chart)loadChart()},60000);
log("V8 系统启动。正在连接公开永续合约行情。");
</script>
</body>
</html>


