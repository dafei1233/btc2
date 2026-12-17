btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>量化模拟交易 V2</title>
<style>
body{margin:0;background:#101827;color:#e8edf5;font-family:Arial,sans-serif;padding:16px}
h2{margin:8px 0 16px}
.card{background:#1c293b;padding:15px;border-radius:12px;margin:12px 0}
.big{font-size:25px;font-weight:bold}
.green{color:#22c88a}.red{color:#ff6577}.muted{color:#9eabc0}
button{border:0;border-radius:8px;padding:12px;background:#2878ed;color:white;font-size:15px}
button.stop{background:#b83b50}
input{padding:10px;width:90px;border-radius:6px;border:0}
.row{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
table{width:100%;font-size:13px;border-collapse:collapse}
td,th{padding:9px 4px;border-bottom:1px solid #344258;text-align:left}
</style>
</head>
<body>
<h2>ETH / BTC / BNB 自动量化模拟器</h2>
<div class="card">
 <div class="muted">模拟账户余额</div>
 <div class="big" id="balance">1000.00 USDT</div>
 <div class="row">
  <span>累计盈亏：<b id="profit">0.00</b></span>
  <span>交易次数：<b id="count">0</b></span>
 </div>
</div>

<div class="card">
 <div class="row">
  <b>自动策略状态</b>
  <b id="status" class="red">未启动</b>
 </div>
 <p class="muted">策略：15分钟 EMA7 / EMA25 + RSI14</p>
 <p>交易本金：<input id="stake" type="number" value="50" min="5"> USDT</p>
 <p>止损比例：<input id="sl" type="number" value="1" min="0.1" step="0.1"> %</p>
 <p>止盈比例：<input id="tp" type="number" value="2" min="0.1" step="0.1"> %</p>
 <button id="start" onclick="startBot()">启动自动模拟</button>
 <button class="stop" onclick="stopBot()">停止策略</button>
 <p class="muted">每30秒检查一次；只在模拟账户中交易。</p>
</div>

<div class="card">
 <b>实时行情与策略信号</b>
 <table>
 <thead><tr><th>币种</th><th>价格</th><th>信号</th></tr></thead>
 <tbody id="markets"></tbody>
 </table>
</div>

<div class="card">
 <b>当前模拟持仓</b>
 <div id="positions" class="muted">暂无持仓</div>
</div>

<div class="card">
 <b>交易记录</b>
 <table>
 <thead><tr><th>币种</th><th>方向</th><th>盈亏</th><th>原因</th></tr></thead>
 <tbody id="history"></tbody>
 </table>
</div>

<script>
const symbols=["BTCUSDT","ETHUSDT","BNBUSDT"];
let balance=1000;
let positions={};
let history=[];
let running=false;
let timer=null;
let busy=false;
let signals={};
let prices={};

const $=id=>document.getElementById(id);
const money=n=>Number(n).toFixed(2);

function ema(values,period){
 let k=2/(period+1),v=values[0];
 for(let i=1;i<values.length;i++)v=values[i]*k+v*(1-k);
 return v;
}
function rsi(values,period=14){
 let gains=0,losses=0;
 for(let i=values.length-period;i<values.length;i++){
  let d=values[i]-values[i-1];
  if(d>0)gains+=d;else losses-=d;
 }
 if(losses===0)return 100;
 return 100-100/(1+gains/losses);
}
async function getData(symbol){
 const url="https://data-api.binance.vision/api/v3/klines?symbol="+symbol+"&interval=15m&limit=60";
 const res=await fetch(url);
 if(!res.ok)throw Error("行情请求失败");
 const data=await res.json();
 if(!Array.isArray(data)||data.length<30)throw Error("K线数据不足");
 return data.map(x=>({
  close:Number(x[4]),
  high:Number(x[2]),
  low:Number(x[3]),
  time:Number(x[0])
 }));
}
function signal(data){
 const closes=data.map(x=>x.close);
 const fast=ema(closes.slice(-30),7);
 const slow=ema(closes.slice(-50),25);
 const strength=rsi(closes,14);
 const last=closes[closes.length-1];
 if(fast>slow&&strength>50&&strength<70)return "做多";
 if(fast<slow&&strength<50&&strength>30)return "做空";
 return "观望";
}
function openPosition(symbol,side,price){
 if(positions[symbol])return;
 const stake=Math.max(0,Number($("stake").value));
 if(stake<5||stake>balance)return;
 const stop=Math.max(.1,Number($("sl").value))/100;
 const target=Math.max(.1,Number($("tp").value))/100;
 positions[symbol]={
  side,entry:price,stake,
  sl:side==="多"?price*(1-stop):price*(1+stop),
  tp:side==="多"?price*(1+target):price*(1-target)
 };
 balance-=stake;
 render();
}
function closePosition(symbol,price,reason){
 const p=positions[symbol];
 if(!p)return;
 const change=p.side==="多"?(price-p.entry)/p.entry:(p.entry-price)/p.entry;
 const pnl=p.stake*change;
 balance+=p.stake+pnl;
 history.unshift({symbol,side:p.side,pnl,reason});
 delete positions[symbol];
 render();
}
function managePosition(symbol,price){
 const p=positions[symbol];
 if(!p)return;
 if(p.side==="多"){
  if(price<=p.sl)closePosition(symbol,price,"止损");
  else if(price>=p.tp)closePosition(symbol,price,"止盈");
 }else{
  if(price>=p.sl)closePosition(symbol,price,"止损");
  else if(price<=p.tp)closePosition(symbol,price,"止盈");
 }
}
async function scan(){
 if(busy)return;
 busy=true;
 try{
  for(const symbol of symbols){
   const data=await getData(symbol);
   const price=data[data.length-1].close;
   const s=signal(data);
   prices[symbol]=price;
   signals[symbol]=s;
   managePosition(symbol,price);
   if(running&&!positions[symbol]){
    if(s==="做多")openPosition(symbol,"多",price);
    if(s==="做空")openPosition(symbol,"空",price);
   }
  }
  render();
  $("status").textContent=running?"自动运行中":"已停止";
  $("status").className=running?"green":"red";
 }catch(e){
  $("status").textContent="行情读取失败："+e.message;
  $("status").className="red";
 }finally{busy=false;}
}
function startBot(){
 if(running)return;
 running=true;
 $("status").textContent="启动中";
 scan();
 timer=setInterval(scan,30000);
}
function stopBot(){
 running=false;
 if(timer)clearInterval(timer);
 timer=null;
 $("status").textContent="已停止";
 $("status").className="red";
}
function render(){
 $("balance").textContent=money(balance)+" USDT";
 const total=history.reduce((a,b)=>a+b.pnl,0);
 $("profit").textContent=money(total);
 $("profit").className=total>=0?"green":"red";
 $("count").textContent=history.length;
 $("markets").innerHTML=symbols.map(s=>{
  const price=prices[s];
  return "<tr><td>"+s+"</td><td>"+(price?price.toFixed(4):"--")+"</td><td>"+(signals[s]||"等待数据")+"</td></tr>";
 }).join("");
 $("positions").innerHTML=Object.keys(positions).length?
 Object.entries(positions).map(([s,p])=>
  s+" / "+p.side+" / 入场 "+p.entry.toFixed(4)+
  " / 止损 "+p.sl.toFixed(4)+" / 止盈 "+p.tp.toFixed(4)
 ).join("<br>"):"暂无持仓";
 $("history").innerHTML=history.slice(0,30).map(x=>
 "<tr><td>"+x.symbol+"</td><td>"+x.side+"</td><td class='"+(x.pnl>=0?"green":"red")+"'>"+money(x.pnl)+"</td><td>"+x.reason+"</td></tr>"
 ).join("");
}
render();
</script>
</body>
</html>
