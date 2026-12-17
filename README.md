btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AI QUANT PRO V6</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f1f5f9;color:#172033;font-family:Arial,sans-serif;padding:14px}
h1{font-size:23px}
h2{font-size:18px}
.card{background:white;border-radius:13px;padding:15px;margin:12px 0;box-shadow:0 2px 9px #0000000c}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.metric{background:#f1f5f9;padding:12px;border-radius:9px}
.metric small{color:#64748b}
.metric strong{display:block;font-size:19px;margin-top:7px}
.green{color:#059669}.red{color:#dc2626}
button,select,input{padding:11px;border:1px solid #cbd5e1;border-radius:8px;background:white;font-size:14px}
button{background:#172033;color:white;border:0;margin:4px 2px}
button:disabled{opacity:.5}
input,select{max-width:100%}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{padding:9px 5px;border-bottom:1px solid #e2e8f0;text-align:left}
.muted{color:#64748b;font-size:12px}
.news{padding:12px 0;border-bottom:1px solid #e2e8f0}
a{color:#2563eb}
</style>
</head>
<body>

<h1>AI QUANT PRO V6</h1>
<p class="muted">专业量化模拟终端 · Paper Trading</p>

<div class="card">
<h2>账户总览</h2>
<div class="grid">
<div class="metric"><small>虚拟账户余额</small><strong id="balance">1000.00 USDT</strong></div>
<div class="metric"><small>账户权益</small><strong id="equity">1000.00 USDT</strong></div>
<div class="metric"><small>累计盈亏</small><strong id="pnl">0.00 USDT</strong></div>
<div class="metric"><small>历史胜率</small><strong id="winrate">0%</strong></div>
</div>
</div>

<div class="card">
<h2>市场行情</h2>
<div class="muted" id="marketStatus">正在连接公开行情...</div>
<table>
<thead><tr><th>币种</th><th>价格 USDT</th><th>24小时变化</th></tr></thead>
<tbody id="market"></tbody>
</table>
<p class="muted">行情采用公开接口轮询，不保证每秒更新成功。</p>
</div>

<div class="card">
<h2>策略控制中心</h2>
<p>交易模式</p>
<select id="mode">
<option value="auto">全自动模拟</option>
<option value="manual">手动模拟</option>
</select>
<p>策略周期</p>
<select id="period">
<option value="1">1分钟</option>
<option value="5">5分钟</option>
<option value="15">15分钟</option>
</select>
<p>单次模拟金额 USDT</p>
<input id="amount" type="number" value="50" min="5" max="500">
<p>模拟杠杆</p>
<select id="leverage">
<option value="1">1倍</option>
<option value="2">2倍</option>
<option value="3">3倍</option>
<option value="5">5倍</option>
</select>
<p>
<button onclick="startBot()">启动自动策略</button>
<button onclick="pauseBot()">暂停策略</button>
</p>
<div id="botStatus" class="muted">策略尚未启动</div>
</div>

<div class="card">
<h2>手动模拟下单</h2>
<select id="coin">
<option value="BTCUSDT">BTC</option>
<option value="ETHUSDT">ETH</option>
<option value="SOLUSDT">SOL</option>
</select>
<p>
<button onclick="manualOrder('LONG')">模拟做多</button>
<button onclick="manualOrder('SHORT')">模拟做空</button>
<button onclick="closePosition()">平掉当前持仓</button>
</p>
<div id="position">当前没有持仓</div>
</div>

<div class="card">
<h2>技术指标诊断</h2>
<table>
<thead><tr><th>币种</th><th>EMA7</th><th>EMA25</th><th>RSI14</th><th>信号</th></tr></thead>
<tbody id="indicators"></tbody>
</table>
<div id="diagnosis" class="muted">等待指标数据...</div>
</div>

<div class="card">
<h2>模拟交易记录</h2>
<div id="tradeCount" class="muted">交易次数：0</div>
<table>
<thead><tr><th>币种</th><th>方向</th><th>开仓价</th><th>盈亏</th></tr></thead>
<tbody id="trades"></tbody>
</table>
</div>

<div class="card">
<h2>全球加密货币新闻中心</h2>
<div id="newsStatus" class="muted">正在获取新闻...</div>
<div id="newsList">新闻加载中...</div>
</div>

<div class="card">
<h2>系统说明</h2>
<p class="muted">
本系统为学习用途的模拟交易程序。行情来自公开市场接口。
自动策略依据EMA趋势和RSI条件判断，不保证盈利。
模拟交易包含手续费，不发送真实订单。
网页关闭或手机后台休眠时，程序不会持续运行。
</p>
</div>

<script>
const coins=["BTCUSDT","ETHUSDT","SOLUSDT"];
const FEE=0.0005;
let prices={};
let changes={};
let candles={};
let indicators={};
let position=null;
let trades=[];
let running=false;
let lastSignal={};
let lastStrategyTime=0;
let balance=1000;
let peak=1000;
let maxDrawdown=0;

function save(){
 try{
 localStorage.setItem("v6data",JSON.stringify({
 balance,peak,maxDrawdown,trades,position,running
 }));
 }catch(e){}
}

function restore(){
 try{
 const d=JSON.parse(localStorage.getItem("v6data")||"{}");
 if(Number.isFinite(d.balance))balance=d.balance;
 if(Number.isFinite(d.peak))peak=d.peak;
 if(Number.isFinite(d.maxDrawdown))maxDrawdown=d.maxDrawdown;
 if(Array.isArray(d.trades))trades=d.trades;
 if(d.position)position=d.position;
 running=d.running===true;
 }catch(e){}
}

function fmt(n){
 return Number(n||0).toLocaleString("en-US",{
 minimumFractionDigits:2,maximumFractionDigits:2
 });
}

function render(){
 let unrealized=0;
 if(position&&prices[position.coin]){
 unrealized=(prices[position.coin]-position.entry)*position.qty*
 (position.side==="LONG"?1:-1);
 }
 document.getElementById("balance").textContent=fmt(balance)+" USDT";
 document.getElementById("equity").textContent=fmt(balance+unrealized)+" USDT";
 const total=trades.reduce((s,t)=>s+t.pnl,0)+unrealized;
 const pnl=document.getElementById("pnl");
 pnl.textContent=fmt(total)+" USDT";
 pnl.className=total>=0?"green":"red";
 const wins=trades.filter(t=>t.pnl>0).length;
 document.getElementById("winrate").textContent=
 (trades.length?fmt(wins/trades.length*100):"0")+"%";
 document.getElementById("tradeCount").textContent=
 "已平仓交易："+trades.length+" · 最大回撤："+fmt(maxDrawdown)+" USDT";

 document.getElementById("position").textContent=position?
 position.coin+" "+(position.side==="LONG"?"做多":"做空")+
 " · 开仓 "+fmt(position.entry)+" · 数量 "+position.qty.toFixed(6):
 "当前没有持仓";

 document.getElementById("trades").innerHTML=trades.slice(-15).reverse().map(t=>
 `<tr><td>${t.coin}</td><td>${t.side==="LONG"?"做多":"做空"}</td>
 <td>${fmt(t.entry)}</td><td class="${t.pnl>=0?"green":"red"}">${fmt(t.pnl)}</td></tr>`
 ).join("");
}

function ema(values,period){
 if(values.length<period)return null;
 let k=2/(period+1);
 let v=values.slice(0,period).reduce((a,b)=>a+b,0)/period;
 for(let i=period;i<values.length;i++)v=values[i]*k+v*(1-k);
 return v;
}

function rsi(values){
 if(values.length<15)return null;
 let gain=0,loss=0;
 for(let i=values.length-14;i<values.length;i++){
 let d=values[i]-values[i-1];
 if(d>0)gain+=d;else loss-=d;
 }
 if(loss===0)return 100;
 return 100-100/(1+gain/loss);
}

async function getCandles(coin){
 const interval=document.getElementById("period").value+"m";
 const url="https://data-api.binance.vision/api/v3/klines?symbol="+
 coin+"&interval="+interval+"&limit=60";
 const res=await fetch(url);
 if(!res.ok)throw Error("K线接口错误");
 const data=await res.json();
 return data.map(x=>({
 time:x[0],close:Number(x[4]),volume:Number(x[5]),closed:Date.now()>=Number(x[6])
 }));
}

async function updateMarket(){
 try{
 const res=await fetch("https://data-api.binance.vision/api/v3/ticker/24hr");
 if(!res.ok)throw Error("行情接口错误");
 const data=await res.json();
 const map=Object.fromEntries(data.filter(x=>coins.includes(x.symbol)).map(x=>[x.symbol,x]));
 for(const c of coins){
 if(map[c]){
 prices[c]=Number(map[c].lastPrice);
 changes[c]=Number(map[c].priceChangePercent);
 }
 }
 document.getElementById("market").innerHTML=coins.map(c=>
 `<tr><td>${c.replace("USDT","")}</td><td>${prices[c]?fmt(prices[c]):"--"}</td>
 <td class="${(changes[c]||0)>=0?"green":"red"}">${changes[c]===undefined?"--":fmt(changes[c])+"%"}</td></tr>`
 ).join("");
 document.getElementById("marketStatus").textContent=
 "行情更新成功 · "+new Date().toLocaleTimeString();
 checkStops();
 render();
 }catch(e){
 document.getElementById("marketStatus").textContent="行情获取失败："+e.message;
 }
}

async function updateIndicators(){
 let rows=[],reasons=[];
 for(const c of coins){
 try{
 const data=await getCandles(c);
 candles[c]=data;
 const closed=data.filter(x=>x.closed);
 const values=closed.map(x=>x.close);
 const e7=ema(values,7),e25=ema(values,25),rv=rsi(values);
 if(e7===null||e25===null||rv===null)continue;
 let signal="观望",reason="趋势或RSI条件未同时满足";
 if(e7>e25&&rv>=50&&rv<70)signal="做多";
 if(e7<e25&&rv<=50&&rv>30)signal="做空";
 indicators[c]={e7,e25,rv,signal};
 rows.push(`<tr><td>${c.replace("USDT","")}</td>
 <td>${fmt(e7)}</td><td>${fmt(e25)}</td><td>${fmt(rv)}</td><td>${signal}</td></tr>`);
 reasons.push(c.replace("USDT","")+": "+(signal==="观望"?reason:"检测到"+signal+"信号"));
 if(running&&document.getElementById("mode").value==="auto"){
 const period=Number(document.getElementById("period").value)*60000;
 const candleTime=closed[closed.length-1].time;
 if(signal!=="观望"&&lastSignal[c]!==candleTime&&
 (!position||position.coin!==c)){
 if(!position)openPosition(c,signal==="做多"?"LONG":"SHORT");
 lastSignal[c]=candleTime;
 }
 }
 }catch(e){
 reasons.push(c+": 指标获取失败");
 }
 }
 document.getElementById("indicators").innerHTML=rows.join("");
 document.getElementById("diagnosis").textContent=reasons.join("；");
 render();
}

function openPosition(coin,side){
 if(position)return;
 const price=prices[coin];
 const amount=Number(document.getElementById("amount").value);
 const leverage=Number(document.getElementById("leverage").value);
 if(!price||!Number.isFinite(amount)||amount<5||amount>500)return;
 const margin=amount;
 if(margin>balance){
 document.getElementById("botStatus").textContent="虚拟余额不足";
 return;
 }
 const notional=margin*leverage;
 const qty=notional/price;
 const fee=notional*FEE;
 balance-=fee;
 position={coin,side,entry:price,qty,margin,leverage,fee};
 document.getElementById("botStatus").textContent=
 "已模拟开仓："+coin+" "+(side==="LONG"?"做多":"做空");
 save();render();
}

function manualOrder(side){
 if(position){alert("已有持仓，请先平仓");return;}
 openPosition(document.getElementById("coin").value,side);
}

function closePosition(){
 if(!position)return;
 const p=prices[position.coin];
 if(!p)return;
 const gross=(p-position.entry)*position.qty*
 (position.side==="LONG"?1:-1);
 const exitFee=p*position.qty*FEE;
 const pnl=gross-exitFee;
 balance+=position.margin+pnl;
 trades.push({
 coin:position.coin,side:position.side,entry:position.entry,
 exit:p,pnl:pnl,time:Date.now()
 });
 peak=Math.max(peak,balance);
 maxDrawdown=Math.max(maxDrawdown,peak-balance);
 position=null;
 save();render();
}

function checkStops(){
 if(!position)return;
 const p=prices[position.coin];
 if(!p)return;
 const change=(p-position.entry)/position.entry*
 (position.side==="LONG"?1:-1);
 if(change<=-0.015||change>=0.025)closePosition();
}

function startBot(){
 running=true;
 document.getElementById("botStatus").textContent="自动策略运行中：等待有效信号";
 save();
}

function pauseBot(){
 running=false;
 document.getElementById("botStatus").textContent="自动策略已暂停";
 save();
}

async function translateToChinese(text){
 if(!text)return "";
 try{
 const url="https://api.mymemory.translated.net/get?q="+
 encodeURIComponent(text.slice(0,450))+"&langpair=en|zh-CN";
 const res=await fetch(url);
 if(!res.ok)throw Error("翻译接口错误");
 const data=await res.json();
 return data.responseData?.translatedText||text;
 }catch(e){return text;}
}

function safe(s){
 return String(s||"").replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 }[c]));
}

async function refreshNews(){
 const status=document.getElementById("newsStatus");
 const list=document.getElementById("newsList");
 status.textContent="正在获取新闻并翻译...";
 try{
 const res=await fetch("https://cryptocurrency.cv/api/news");
 if(!res.ok)throw Error("新闻接口暂不可用");
 const data=await res.json();
 const articles=Array.isArray(data.articles)?data.articles.slice(0,3):[];
 if(!articles.length)throw Error("暂无新闻");
 const output=await Promise.all(articles.map(async a=>{
 const title=await translateToChinese(a.title||"");
 const desc=await translateToChinese(a.description||"");
 return {a,title,desc};
 }));
 list.innerHTML=output.map(({a,title,desc})=>{
 const link=String(a.link||"");
 const url=/^https:\/\//i.test(link)?link:"#";
 return `<div class="news">
 <strong>${safe(title)}</strong>
 <p>${safe(desc)}</p>
 <div class="muted">来源：${safe(a.source||"新闻来源")} · ${safe(a.pubDate||"")}</div>
 <a href="${url}" target="_blank" rel="noopener noreferrer">阅读原文</a>
 </div>`;
 }).join("");
 status.textContent="新闻更新成功 · "+new Date().toLocaleTimeString();
 }catch(e){status.textContent="新闻获取失败："+e.message;}
}

restore();
render();
if(running)document.getElementById("botStatus").textContent="自动策略已恢复，等待行情";
updateMarket();
updateIndicators();
refreshNews();

setInterval(updateMarket,5000);
setInterval(updateIndicators,30000);
setInterval(refreshNews,300000);
</script>
</body>
</html>


