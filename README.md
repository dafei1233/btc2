btc-quant-simulator
index.html


<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>量化模拟交易 V3</title>
<style>
body{background:#101827;color:#eef3fa;font-family:Arial;padding:15px;margin:0}
.card{background:#1d2a3d;border-radius:12px;padding:15px;margin:12px 0}
h2{font-size:21px}
.muted{color:#9baac0;font-size:13px}
.green{color:#26d69a}.red{color:#ff687a}.yellow{color:#f7c65b}
.big{font-size:25px;font-weight:bold}
button{padding:13px;border:0;border-radius:8px;background:#2878ed;color:white;margin:5px 3px}
table{width:100%;font-size:13px;border-collapse:collapse}
td,th{padding:9px 3px;border-bottom:1px solid #34445a;text-align:left}
</style>
</head>
<body>
<h2>自动量化模拟交易 V3</h2>
<div class="card">
 <div class="muted">虚拟账户余额</div>
 <div class="big" id="balance">1000.00 USDT</div>
 <p>累计盈亏：<b id="profit">0.00</b></p>
 <p>已完成交易：<b id="count">0</b></p>
 <p>胜率：<b id="winrate">0%</b></p>
</div>
<div class="card">
 <b>自动策略</b>
 <p id="status" class="yellow">等待启动</p>
 <p>单笔保证金：50 USDT（模拟）</p>
 <button onclick="start()">启动自动模拟</button>
 <button onclick="stop()">停止策略</button>
 <button onclick="reset()">重置模拟账户</button>
</div>
<div class="card">
 <b>行情与技术指标</b>
 <table>
 <thead><tr><th>币种</th><th>价格</th><th>EMA7</th><th>EMA25</th></tr></thead>
 <tbody id="market"></tbody>
 </table>
</div>
<div class="card">
 <b>策略诊断</b>
 <div id="diagnosis" class="muted">等待行情数据</div>
</div>
<div class="card">
 <b>当前模拟持仓</b>
 <div id="positions">暂无持仓</div>
</div>
<div class="card">
 <b>交易记录</b>
 <table><tbody id="history"></tbody></table>
</div>
<script>
const coins=["BTCUSDT","ETHUSDT","BNBUSDT"];
let balance=1000,positions={},records=[],running=false,timer=null,busy=false;
let latest={};
const $=id=>document.getElementById(id);
function ema(a,n){
 let k=2/(n+1),v=a[0];
 for(let i=1;i<a.length;i++)v=a[i]*k+v*(1-k);
 return v;
}
function rsi(a){
 let up=0,down=0;
 for(let i=a.length-14;i<a.length;i++){
  let d=a[i]-a[i-1];
  if(d>0)up+=d;else down-=d;
 }
 return down===0?100:100-100/(1+up/down);
}
async function getData(symbol){
 let url="https://data-api.binance.vision/api/v3/klines?symbol="+symbol+"&interval=15m&limit=60";
 let res=await fetch(url);
 if(!res.ok)throw Error("行情接口错误 "+res.status);
 let d=await res.json();
 if(!Array.isArray(d)||d.length<30)throw Error("K线数据不足");
 return d.map(x=>({c:+x[4],v:+x[5]}));
}
function analyze(d){
 let a=d.map(x=>x.c),fast=ema(a.slice(-30),7),slow=ema(a.slice(-50),25),strength=rsi(a);
 let volume=d.slice(-5).reduce((s,x)=>s+x.v,0)/5;
 let oldVolume=d.slice(-10,-5).reduce((s,x)=>s+x.v,0)/5;
 let trend=fast>slow?"偏多":fast<slow?"偏空":"横盘";
 let side="观望",reason="趋势和动量尚未同时满足";
 if(fast>slow&&strength>50&&strength<70&&volume>oldVolume) {
  side="做多";reason="均线偏多、RSI确认、成交量放大";
 }
 if(fast<slow&&strength<50&&strength>30&&volume>oldVolume) {
  side="做空";reason="均线偏空、RSI确认、成交量放大";
 }
 if(strength>=70)reason="RSI偏高，避免追涨";
 if(strength<=30)reason="RSI偏低，避免追跌";
 return {fast,slow,strength,trend,side,reason};
}
function open(s,side,p){
 if(positions[s]||balance<50)return;
 positions[s]={side,entry:p,stake:50,sl:side==="多"?p*.99:p*1.01,tp:side==="多"?p*1.02:p*.98};
 balance-=50;
}
function close(s,p,reason){
 let x=positions[s];if(!x)return;
 let change=x.side==="多"?(p-x.entry)/x.entry:(x.entry-p)/x.entry;
 let pnl=x.stake*change;
 balance+=x.stake+pnl;
 records.unshift({s,side:x.side,pnl,reason});
 delete positions[s];
}
function manage(s,p){
 let x=positions[s];if(!x)return;
 if(x.side==="多"){
  if(p<=x.sl)close(s,p,"止损");
  else if(p>=x.tp)close(s,p,"止盈");
 }else{
  if(p>=x.sl)close(s,p,"止损");
  else if(p<=x.tp)close(s,p,"止盈");
 }
}
async function scan(){
 if(busy)return;busy=true;
 try{
  let diag=[];
  for(let s of coins){
   let d=await getData(s),p=d[d.length-1].c,a=analyze(d);
   latest[s]={p,...a};
   manage(s,p);
   if(running&&!positions[s]&&a.side!=="观望")open(s,a.side==="做多"?"多":"空",p);
   diag.push("<p><b>"+s+"</b>：趋势 "+a.trend+"，RSI "+a.strength.toFixed(1)+"，信号 "+a.side+"<br>EMA7 "+a.fast.toFixed(4)+" / EMA25 "+a.slow.toFixed(4)+"<br>原因："+a.reason+"</p>");
  }
  $("market").innerHTML=coins.map(s=>{
   let x=latest[s];return "<tr><td>"+s+"</td><td>"+x.p.toFixed(4)+"</td><td>"+x.fast.toFixed(2)+"</td><td>"+x.slow.toFixed(2)+"</td></tr>";
  }).join("");
  $("diagnosis").innerHTML=diag.join("");
  render();
 }catch(e){$("status").textContent="行情错误："+e.message;}
 finally{busy=false;}
}
function render(){
 let pnl=records.reduce((s,x)=>s+x.pnl,0);
 let wins=records.filter(x=>x.pnl>0).length;
 $("balance").textContent=balance.toFixed(2)+" USDT";
 $("profit").textContent=pnl.toFixed(2)+" USDT";
 $("count").textContent=records.length;
 $("winrate").textContent=records.length?(wins/records.length*100).toFixed(1)+"%":"0%";
 $("positions").innerHTML=Object.entries(positions).map(([s,x])=>s+" "+x.side+" 入场："+x.entry.toFixed(4)+" 止损："+x.sl.toFixed(4)+" 止盈："+x.tp.toFixed(4)).join("<br>")||"暂无持仓";
 $("history").innerHTML="<tr><th>币种</th><th>方向</th><th>盈亏</th><th>结果</th></tr>"+records.slice(0,30).map(x=>"<tr><td>"+x.s+"</td><td>"+x.side+"</td><td>"+x.pnl.toFixed(2)+"</td><td>"+x.reason+"</td></tr>").join("");
}
function start(){
 if(running)return;
 running=true;$("status").textContent="自动模拟运行中";
 scan();timer=setInterval(scan,30000);
}
function stop(){
 running=false;if(timer)clearInterval(timer);timer=null;
 $("status").textContent="策略已停止";
}
function reset(){
 stop();balance=1000;positions={};records=[];render();
}
render();
</script>
</body>
</html>

