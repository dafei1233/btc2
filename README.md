btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>V7 USDT永续合约模拟终端</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f3f5f8;color:#172033;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{background:#111c32;color:white;padding:18px}
header h2{margin:0 0 6px;font-size:21px}
header p{margin:0;color:#b9c6dc;font-size:12px}
main{max-width:1000px;margin:auto;padding:12px}
.card{background:white;border:1px solid #e4e8ef;border-radius:13px;padding:14px;margin-bottom:12px}
h3{font-size:15px;margin:0 0 12px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
.stat{background:#f5f7fa;padding:11px;border-radius:9px}
.stat small{color:#738096;display:block;margin-bottom:6px}
.stat strong{font-size:18px;word-break:break-word}
.green{color:#07966b}.red{color:#df4354}.muted{color:#778397}
label{font-size:12px;color:#667085;display:block;margin:10px 0 5px}
input,select{width:100%;padding:11px;border:1px solid #dce2eb;border-radius:8px;background:white;color:#172033;font-size:15px}
button{border:0;border-radius:8px;padding:12px 13px;font-size:14px;font-weight:650;cursor:pointer}
button:disabled{opacity:.4}
.btnrow{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-top:10px}
.long{background:#078c68;color:white}.short{background:#d94354;color:white}
.neutral{background:#e9edf4;color:#263247}.blue{background:#285bd6;color:white}
.danger{background:#fff0f1;color:#c52e43}
.full{width:100%;margin-top:8px}
table{width:100%;border-collapse:collapse;font-size:12px;min-width:520px}
th,td{padding:9px 7px;text-align:left;border-bottom:1px solid #edf0f4;white-space:nowrap}
th{color:#778397;background:#f8f9fb}
.tablewrap{overflow-x:auto}
.log{font-size:12px;border-bottom:1px solid #edf0f4;padding:9px 0;line-height:1.6}
.signal{font-size:19px;font-weight:800}
.pill{display:inline-block;border-radius:20px;padding:4px 9px;background:#edf1f7;font-size:11px}
.notice{font-size:12px;line-height:1.65;color:#667085}
.status{font-size:12px;padding:8px;background:#f5f7fa;border-radius:8px;line-height:1.6}
hr{border:0;border-top:1px solid #edf0f4;margin:12px 0}
@media(min-width:650px){.grid{grid-template-columns:repeat(4,minmax(0,1fr))}}
</style>
</head>
<body>
<header>
<h2>V7 · USDT 永续合约模拟终端</h2>
<p>逐仓保证金 · 最高50倍 · 自动策略 · 模拟交易</p>
</header>
<main>

<div class="card">
<h3>账户总览</h3>
<div class="grid">
<div class="stat"><small>账户权益</small><strong id="equity">1000.00</strong></div>
<div class="stat"><small>可用余额</small><strong id="balance">1000.00</strong></div>
<div class="stat"><small>累计已实现盈亏</small><strong id="totalPnl">0.00</strong></div>
<div class="stat"><small>最大回撤</small><strong id="drawdown">0.00%</strong></div>
</div>
</div>

<div class="card">
<h3>市场行情</h3>
<div class="grid">
<div class="stat"><small>BTC / USDT</small><strong id="BTCUSDT">加载中</strong></div>
<div class="stat"><small>ETH / USDT</small><strong id="ETHUSDT">加载中</strong></div>
<div class="stat"><small>SOL / USDT</small><strong id="SOLUSDT">加载中</strong></div>
<div class="stat"><small>行情连接</small><strong id="connection" style="font-size:14px">连接中</strong></div>
</div>
<p class="notice" id="lastUpdate">等待行情数据……</p>
</div>

<div class="card">
<h3>交易设置</h3>
<label>交易币种</label>
<select id="symbol">
<option value="BTCUSDT">BTC / USDT</option>
<option value="ETHUSDT">ETH / USDT</option>
<option value="SOLUSDT">SOL / USDT</option>
</select>
<label>策略周期</label>
<select id="interval">
<option value="1m">1分钟</option>
<option value="5m">5分钟</option>
<option value="15m" selected>15分钟</option>
</select>
<label>逐仓杠杆（1—50倍）</label>
<input id="leverage" type="number" min="1" max="50" value="5">
<label>每笔保证金（USDT）</label>
<input id="marginInput" type="number" min="5" step="1" value="20">
<label>止损比例（%）</label>
<input id="slInput" type="number" min="0.1" max="50" step="0.1" value="1.5">
<label>止盈比例（%）</label>
<input id="tpInput" type="number" min="0.1" max="100" step="0.1" value="2.5">
<label>自动策略</label>
<select id="strategy">
<option value="trend">EMA趋势 + RSI过滤 + MACD确认</option>
</select>
<div class="status" id="settingInfo">逐仓模式：每笔仓位独立计算保证金。模拟手续费按每边0.05%计算。</div>
</div>

<div class="card">
<h3>策略驾驶舱</h3>
<div class="grid">
<div class="stat"><small>当前策略信号</small><strong id="signal" class="signal">等待数据</strong></div>
<div class="stat"><small>EMA 7 / EMA 25</small><strong id="ema" style="font-size:13px">--</strong></div>
<div class="stat"><small>RSI 14</small><strong id="rsi">--</strong></div>
<div class="stat"><small>MACD</small><strong id="macd">--</strong></div>
</div>
<p class="notice" id="reason">正在读取K线并计算指标……</p>
<p class="notice" id="strategyStatus">自动交易：关闭</p>
<button class="blue full" id="autoBtn">开启自动模拟交易</button>
</div>

<div class="card">
<h3>手动模拟下单</h3>
<p class="notice">使用上方选定币种、保证金、杠杆和止盈止损参数。</p>
<div class="btnrow">
<button class="long" id="longBtn">模拟开多</button>
<button class="short" id="shortBtn">模拟开空</button>
</div>
<button class="danger full" id="closeBtn">立即模拟平仓</button>
</div>

<div class="card">
<h3>当前逐仓持仓</h3>
<div id="position">当前没有持仓</div>
</div>

<div class="card">
<h3>订单执行日志</h3>
<div id="logs"><p class="notice">等待交易事件……</p></div>
</div>

<div class="card">
<h3>历史交易记录</h3>
<div class="tablewrap">
<table>
<thead><tr><th>时间</th><th>币种</th><th>方向</th><th>开仓价</th><th>平仓价</th><th>杠杆</th><th>净盈亏</th><th>原因</th></tr></thead>
<tbody id="trades"><tr><td colspan="8">暂无交易</td></tr></tbody>
</table>
</div>
</div>

<div class="card">
<h3>交易统计</h3>
<div class="grid">
<div class="stat"><small>总交易次数</small><strong id="tradeCount">0</strong></div>
<div class="stat"><small>盈利次数</small><strong id="winCount">0</strong></div>
<div class="stat"><small>胜率</small><strong id="winRate">0%</strong></div>
<div class="stat"><small>累计手续费</small><strong id="fees">0.00</strong></div>
</div>
</div>

<div class="card">
<h3>新闻中心</h3>
<div id="news"><p class="notice">新闻接口尚未连接或暂时不可用。</p></div>
</div>

<div class="card">
<h3>系统说明与风险提示</h3>
<p class="notice">
本程序是学习用途的模拟系统，不会向币安发送订单，不会连接真实账户。
行情来自公开市场接口，可能延迟或中断。
自动策略是演示规则，不代表盈利预测。
模拟强平采用简化估算，不等于交易所真实强平价格。
杠杆会放大盈亏，50倍杠杆风险极高。
数据保存在当前浏览器本地，清除浏览器数据可能导致记录丢失。
页面关闭或手机进入后台休眠时，策略不会持续运行。
</p>
<button class="neutral full" id="resetBtn">重置虚拟账户（清除所有记录）</button>
</div>
</main>

<script>
"use strict";

const $ = id => document.getElementById(id);
const FEE = 0.0005;
const MMR = 0.005;
const STORE = "btc_quant_v7_isolated";

let prices = {};
let indicators = {};
let position = null;
let trades = [];
let logs = [];
let balance = 1000;
let peak = 1000;
let maxDrawdown = 0;
let totalFees = 0;
let running = false;
let lastSignal = {};
let busy = false;

function num(v,d=2){
  return Number(v).toLocaleString("en-US",{minimumFractionDigits:d,maximumFractionDigits:d});
}
function stamp(){
  return new Date().toLocaleString("zh-CN",{hour12:false});
}
function log(msg){
  logs.unshift({time:stamp(),msg});
  logs=logs.slice(0,100);
  renderLogs();
}
function save(){
  try{
    localStorage.setItem(STORE,JSON.stringify({
      balance,peak,maxDrawdown,totalFees,position,trades,logs,running,lastSignal
    }));
  }catch(e){console.warn("保存失败",e)}
}
function restore(){
  try{
    const x=JSON.parse(localStorage.getItem(STORE)||"null");
    if(!x)return;
    balance=Number(x.balance??1000);
    peak=Number(x.peak??1000);
    maxDrawdown=Number(x.maxDrawdown??0);
    totalFees=Number(x.totalFees??0);
    position=x.position||null;
    trades=Array.isArray(x.trades)?x.trades:[];
    logs=Array.isArray(x.logs)?x.logs:[];
    running=!!x.running;
    lastSignal=x.lastSignal||{};
  }catch(e){console.warn("读取存档失败",e)}
}
function currentPrice(symbol){
  return Number(prices[symbol]||0);
}
function equity(){
  let value=balance;
  if(position){
    const p=currentPrice(position.symbol);
    const mark=p||position.entry;
    value+=position.margin+grossPnl(position,mark);
  }
  return value;
}
function grossPnl(pos,price){
  return (price-pos.entry)*pos.qty*(pos.side==="LONG"?1:-1);
}
function updateDrawdown(){
  const e=equity();
  peak=Math.max(peak,e);
  if(peak>0)maxDrawdown=Math.max(maxDrawdown,(peak-e)/peak*100);
}
function renderAccount(){
  const e=equity();
  $("equity").textContent=num(e);
  $("balance").textContent=num(balance);
  const realized=trades.reduce((s,t)=>s+t.pnl,0);
  $("totalPnl").textContent=num(realized);
  $("totalPnl").className=realized>=0?"green":"red";
  $("drawdown").textContent=num(maxDrawdown)+"%";
}
function renderLogs(){
  $("logs").innerHTML=logs.length?logs.map(x=>
    `<div class="log"><span class="muted">${escapeHtml(x.time)}</span><br>${escapeHtml(x.msg)}</div>`
  ).join(""):'<p class="notice">暂无日志</p>';
}
function escapeHtml(s){
  return String(s??"").replace(/[&<>"']/g,c=>({
    "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
  }[c]));
}
function renderPosition(){
  if(!position){
    $("position").innerHTML='<p class="muted">当前没有持仓</p>';
    return;
  }
  const p=currentPrice(position.symbol)||position.entry;
  const upnl=grossPnl(position,p);
  $("position").innerHTML=`
  <div class="grid">
    <div class="stat"><small>合约</small><strong>${position.symbol}</strong></div>
    <div class="stat"><small>方向</small><strong class="${position.side==="LONG"?"green":"red"}">${position.side==="LONG"?"做多":"做空"}</strong></div>
    <div class="stat"><small>开仓价格</small><strong>${num(position.entry,4)}</strong></div>
    <div class="stat"><small>当前价格</small><strong>${num(p,4)}</strong></div>
    <div class="stat"><small>杠杆</small><strong>${position.leverage}倍</strong></div>
    <div class="stat"><small>逐仓保证金</small><strong>${num(position.margin)}</strong></div>
    <div class="stat"><small>名义价值</small><strong>${num(position.notional)}</strong></div>
    <div class="stat"><small>浮动盈亏</small><strong class="${upnl>=0?"green":"red"}">${num(upnl)} USDT</strong></div>
    <div class="stat"><small>止盈价格</small><strong>${num(position.tp,4)}</strong></div>
    <div class="stat"><small>止损价格</small><strong>${num(position.sl,4)}</strong></div>
    <div class="stat"><small>预估强平价格</small><strong class="red">${num(position.liq,4)}</strong></div>
    <div class="stat"><small>开仓手续费</small><strong>${num(position.entryFee)}</strong></div>
  </div>
  <p class="notice">浮动盈亏未扣除预计平仓手续费；强平价为简化估算值。</p>`;
}
function renderTrades(){
  $("trades").innerHTML=trades.length?trades.slice(0,100).map(t=>`
    <tr>
      <td>${escapeHtml(t.time)}</td><td>${escapeHtml(t.symbol)}</td>
      <td class="${t.side==="LONG"?"green":"red"}">${t.side==="LONG"?"多":"空"}</td>
      <td>${num(t.entry,4)}</td><td>${num(t.exit,4)}</td>
      <td>${t.leverage}x</td>
      <td class="${t.pnl>=0?"green":"red"}">${num(t.pnl)}</td>
      <td>${escapeHtml(t.reason)}</td>
    </tr>`).join(""):'<tr><td colspan="8">暂无交易</td></tr>';
  const wins=trades.filter(t=>t.pnl>0).length;
  $("tradeCount").textContent=trades.length;
  $("winCount").textContent=wins;
  $("winRate").textContent=(trades.length?num(wins/trades.length*100,1):"0")+"%";
  $("fees").textContent=num(totalFees);
}
function render(){
  updateDrawdown();
  renderAccount();
  renderPosition();
  renderTrades();
  renderLogs();
  $("autoBtn").textContent=running?"停止自动模拟交易":"开启自动模拟交易";
  $("strategyStatus").textContent="自动交易："+(running?"运行中":"已关闭");
}
function settings(){
  const leverage=Math.floor(Number($("leverage").value));
  const margin=Number($("marginInput").value);
  const sl=Number($("slInput").value);
  const tp=Number($("tpInput").value);
  if(!Number.isFinite(leverage)||leverage<1||leverage>50)throw Error("杠杆必须为1至50倍");
  if(!Number.isFinite(margin)||margin<5)throw Error("保证金至少5 USDT");
  if(!Number.isFinite(sl)||sl<=0||sl>50)throw Error("止损比例不正确");
  if(!Number.isFinite(tp)||tp<=0||tp>100)throw Error("止盈比例不正确");
  return {leverage,margin,sl,tp};
}
function liquidationPrice(side,entry,leverage){
  // 简化逐仓估算，非交易所真实强平公式
  const buffer=1/leverage-MMR;
  return side==="LONG"?entry*(1-buffer):entry*(1+buffer);
}
function openPosition(side,reason="手动下单"){
  if(position){alert("当前已有持仓，请先平仓。");return}
  const symbol=$("symbol").value;
  const price=currentPrice(symbol);
  if(!price){alert("当前没有有效行情，暂时不能下单。");return}
  let s;
  try{s=settings()}catch(e){alert(e.message);return}
  if(s.margin>balance){alert("可用余额不足，无法支付保证金。");return}
  const notional=s.margin*s.leverage;
  const qty=notional/price;
  const entryFee=notional*FEE;
  if(s.margin+entryFee>balance){alert("余额不足以支付保证金和开仓手续费。");return}
  const sl=side==="LONG"?price*(1-s.sl/100):price*(1+s.sl/100);
  const tp=side==="LONG"?price*(1+s.tp/100):price*(1-s.tp/100);
  const liq=liquidationPrice(side,price,s.leverage);
  balance-=s.margin+entryFee;
  totalFees+=entryFee;
  position={
    symbol,side,entry:price,qty,margin:s.margin,leverage:s.leverage,
    notional,entryFee,sl,tp,liq,opened:stamp(),reason
  };
  log(`开仓成功：${symbol} ${side==="LONG"?"做多":"做空"}；入场 ${num(price,4)}；保证金 ${num(s.margin)} USDT；${s.leverage}倍；原因：${reason}`);
  save();render();
}
function closePosition(reason="手动平仓",forcedPrice=null){
  if(!position)return;
  const pos=position;
  const market=currentPrice(pos.symbol)||pos.entry;
  const exit=forcedPrice||market;
  const gross=grossPnl(pos,exit);
  const exitFee=pos.qty*exit*FEE;
  const net=gross-pos.entryFee-exitFee;
  // 开仓已扣除保证金和开仓费；平仓退回保证金并结算毛盈亏和出场费
  balance+=pos.margin+gross-exitFee;
  totalFees+=exitFee;
  trades.unshift({
    time:stamp(),symbol:pos.symbol,side:pos.side,entry:pos.entry,
    exit,leverage:pos.leverage,pnl:net,reason
  });
  trades=trades.slice(0,300);
  log(`平仓完成：${pos.symbol}；平仓价 ${num(exit,4)}；毛盈亏 ${num(gross)}；开仓费 ${num(pos.entryFee)}；平仓费 ${num(exitFee)}；净盈亏 ${num(net)} USDT；原因：${reason}`);
  position=null;
  save();render();
}
function checkPosition(){
  if(!position)return;
  const p=currentPrice(position.symbol);
  if(!p)return;
  if(position.side==="LONG"){
    if(p<=position.liq){closePosition("触发模拟强平",position.liq);return}
    if(p<=position.sl){closePosition("触发止损",position.sl);return}
    if(p>=position.tp){closePosition("触发止盈",position.tp);return}
  }else{
    if(p>=position.liq){closePosition("触发模拟强平",position.liq);return}
    if(p>=position.sl){closePosition("触发止损",position.sl);return}
    if(p<=position.tp){closePosition("触发止盈",position.tp);return}
  }
}
async function fetchPrices(){
  try{
    const r=await fetch("https://data-api.binance.vision/api/v3/ticker/price?symbols=%5B%22BTCUSDT%22,%22ETHUSDT%22,%22SOLUSDT%22%5D",{cache:"no-store"});
    if(!r.ok)throw Error("行情HTTP "+r.status);
    const data=await r.json();
    data.forEach(x=>prices[x.symbol]=Number(x.price));
    for(const s of ["BTCUSDT","ETHUSDT","SOLUSDT"]){
      $(s).textContent=prices[s]?num(prices[s],2):"--";
    }
    $("connection").textContent="已连接";
    $("connection").className="green";
    $("lastUpdate").textContent="最近更新："+stamp()+"（公开行情，不保证零延迟）";
    checkPosition();render();
  }catch(e){
    $("connection").textContent="连接失败";
    $("connection").className="red";
    $("lastUpdate").textContent="行情更新失败："+e.message+"。当前显示价格可能已过期。";
  }
}
function ema(values,period){
  if(values.length<period)return null;
  const k=2/(period+1);
  let v=values.slice(0,period).reduce((a,b)=>a+b,0)/period;
  for(let i=period;i<values.length;i++)v=values[i]*k+v*(1-k);
  return v;
}
function rsi(values,period=14){
  if(values.length<=period)return null;
  let gain=0,loss=0;
  for(let i=values.length-period;i<values.length;i++){
    const d=values[i]-values[i-1];
    if(d>0)gain+=d;else loss-=d;
  }
  if(loss===0)return 100;
  const rs=(gain/period)/(loss/period);
  return 100-100/(1+rs);
}
function macd(values){
  const fast=[],slow=[];
  for(let i=0;i<values.length;i++){
    fast.push(ema(values.slice(0,i+1),12));
    slow.push(ema(values.slice(0,i+1),26));
  }
  const dif=fast.map((v,i)=>v==null||slow[i]==null?null:v-slow[i]).filter(v=>v!=null);
  if(dif.length<9)return null;
  const dea=ema(dif,9);
  return {dif:dif[dif.length-1],dea};
}
async function updateStrategy(){
  if(busy)return;
  busy=true;
  try{
    const symbol=$("symbol").value;
    const interval=$("interval").value;
    const url=`https://data-api.binance.vision/api/v3/klines?symbol=${symbol}&interval=${interval}&limit=100`;
    const r=await fetch(url,{cache:"no-store"});
    if(!r.ok)throw Error("K线HTTP "+r.status);
    const raw=await r.json();
    const now=Date.now();
    const closed=raw.filter(x=>Number(x[6])<now-1000);
    const closes=closed.map(x=>Number(x[4]));
    if(closes.length<35)throw Error("有效K线不足");
    const e7=ema(closes,7),e25=ema(closes,25);
    const rv=rsi(closes,14),m=macd(closes);
    indicators[symbol]={e7,e25,rv,m,time:closed[closed.length-1][6]};
    $("ema").textContent=num(e7,2)+" / "+num(e25,2);
    $("rsi").textContent=num(rv,1);
    $("macd").textContent=m?num(m.dif,4)+" / "+num(m.dea,4):"--";
    let signal="观望",reason="指标条件不完整，等待下一根K线。";
    if(e7>e25&&rv>=50&&rv<=70&&m&&m.dif>m.dea){
      signal="做多";
      reason="EMA7高于EMA25，RSI处于50—70，MACD DIF高于DEA，多头条件同时满足。";
    }else if(e7<e25&&rv>=30&&rv<=50&&m&&m.dif<m.dea){
      signal="做空";
      reason="EMA7低于EMA25，RSI处于30—50，MACD DIF低于DEA，空头条件同时满足。";
    }else{
      reason="未满足全部入场条件。系统选择观望，避免仅凭单一指标开仓。";
    }
    $("signal").textContent=signal;
    $("signal").className="signal "+(signal==="做多"?"green":signal==="做空"?"red":"");
    $("reason").textContent=reason;
    if(running&&signal!=="观望"&&!position){
      const candleId=String(closed[closed.length-1][0]);
      if(lastSignal[symbol]!==candleId){
        lastSignal[symbol]=candleId;
        openPosition(signal==="做多"?"LONG":"SHORT","自动策略："+reason);
      }
    }
    save();
  }catch(e){
    $("reason").textContent="策略数据更新失败："+e.message;
  }finally{busy=false}
}
async function refreshNews(){
  try{
    const r=await fetch("https://cryptocurrency.cv/api/news",{cache:"no-store"});
    if(!r.ok)throw Error("新闻接口HTTP "+r.status);
    const data=await r.json();
    const list=Array.isArray(data)?data:(data.data||data.news||[]);
    if(!list.length)throw Error("暂无新闻");
    $("news").innerHTML=list.slice(0,5).map(n=>{
      const title=n.title||n.name||"未命名新闻";
      const desc=n.description||n.summary||"";
      const url=n.url||n.link||"";
      const safeUrl=/^https:\/\//i.test(url)?url:"";
      return `<div class="log"><strong>${escapeHtml(title)}</strong><br>${escapeHtml(desc)}${safeUrl?`<br><a href="${escapeHtml(safeUrl)}" target="_blank" rel="noopener">阅读原文</a>`:""}</div>`;
    }).join("");
  }catch(e){
    $("news").innerHTML=`<p class="notice">新闻暂时不可用：${escapeHtml(e.message)}。不影响模拟行情和交易。</p>`;
  }
}
$("longBtn").addEventListener("click",()=>openPosition("LONG"));
$("shortBtn").addEventListener("click",()=>openPosition("SHORT"));
$("closeBtn").addEventListener("click",()=>{
  if(position)closePosition("手动平仓");
  else alert("当前没有持仓");
});
$("autoBtn").addEventListener("click",()=>{
  running=!running;
  log(running?"自动模拟交易已开启":"自动模拟交易已停止");
  save();render();
  if(running)updateStrategy();
});
$("symbol").addEventListener("change",updateStrategy);
$("interval").addEventListener("change",updateStrategy);
$("resetBtn").addEventListener("click",()=>{
  if(!confirm("确定清空虚拟账户、持仓和全部交易记录吗？此操作无法撤销。"))return;
  localStorage.removeItem(STORE);
  balance=1000;peak=1000;maxDrawdown=0;totalFees=0;
  position=null;trades=[];logs=[];running=false;lastSignal={};
  log("虚拟账户已重置，初始余额1000 USDT");
  save();render();
});
restore();
log("V7 模拟终端已启动；当前为虚拟账户。");
render();
fetchPrices();
updateStrategy();
refreshNews();
setInterval(fetchPrices,5000);
setInterval(updateStrategy,15000);
setInterval(refreshNews,300000);
</script>
</body>
</html>

