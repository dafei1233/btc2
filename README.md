btc-quant-simulator
index.html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>BTC Quant Simulator V8.2</title>
<script src="https://unpkg.com/lightweight-charts@4.2.2/dist/lightweight-charts.standalone.production.js"></script>
<style>
:root{color-scheme:dark;--bg:#0b1220;--panel:#111c2e;--panel2:#162338;--line:#26364d;--muted:#8fa3bd;--txt:#e8eef7;--green:#20c997;--red:#ff647c;--blue:#63a5ff;--gold:#f4c15d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--txt);font:14px -apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{padding:16px 14px;background:#0e192a;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5}
h1{font-size:18px;margin:0 0 5px}small,.muted{color:var(--muted)}.wrap{max-width:1200px;margin:auto;padding:12px}
.row{display:flex;gap:9px;flex-wrap:wrap;align-items:center}.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:9px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:12px;margin-bottom:10px;min-width:0}
.kpi{font-size:12px;color:var(--muted)}.num{font-size:20px;font-weight:700;margin-top:6px;word-break:break-word}
button,select,input{background:var(--panel2);color:var(--txt);border:1px solid #344861;border-radius:8px;padding:9px;font-size:14px}
button{cursor:pointer}button.primary{background:#1767c2;border-color:#1767c2}button.good{background:#087e62;border-color:#087e62}button.danger{background:#a52d46;border-color:#a52d46}
button:disabled{opacity:.45;cursor:not-allowed}input{width:90px}select{max-width:100%}
label{display:flex;align-items:center;gap:6px;color:var(--muted);font-size:12px}
.section-title{font-weight:700;margin:0 0 10px;font-size:15px}
#chart{height:340px;width:100%}.symbol{font-weight:700}.price{font-size:22px;font-weight:700}.up{color:var(--green)}.down{color:var(--red)}
.pill{display:inline-block;padding:4px 8px;border-radius:99px;background:#26364d;color:#c7d7ea;font-size:11px}
.status{font-size:12px;color:var(--muted);line-height:1.6}.signal{font-weight:700}.scroll{overflow:auto}table{width:100%;border-collapse:collapse;min-width:540px}th,td{text-align:left;padding:8px;border-bottom:1px solid var(--line);font-size:12px;white-space:nowrap}th{color:var(--muted)}
.news-item{padding:10px 0;border-bottom:1px solid var(--line)}.news-item a{color:#8fc0ff;text-decoration:none}.news-item p{margin:5px 0;color:#c2cfdf;line-height:1.5}
.warning{border:1px solid #735a2b;background:#2b2416;color:#f4d28c;padding:10px;border-radius:9px;line-height:1.5}
@media(max-width:700px){.grid{grid-template-columns:repeat(2,minmax(0,1fr))}#chart{height:280px}.num{font-size:18px}.wrap{padding:9px}}
</style></head>
<body>
<header><h1>BTC Quant Simulator <span class="pill">V8.2 模拟版</span></h1><small>OKX 永续合约公开行情 · 自动量化模拟 · 不连接真实账户</small></header>
<div class="wrap">
<div class="warning">仅用于学习和模拟，不会向交易所下单。50倍杠杆风险极高；模拟结果不代表实盘表现。iPhone网页进入后台或关闭后，自动扫描可能暂停。</div>
<div class="grid" style="margin-top:10px">
 <div class="card"><div class="kpi">模拟权益 USDT</div><div class="num" id="equity">10,000.00</div></div>
 <div class="card"><div class="kpi">可用余额 USDT</div><div class="num" id="available">10,000.00</div></div>
 <div class="card"><div class="kpi">冻结保证金 USDT</div><div class="num" id="locked">0.00</div></div>
 <div class="card"><div class="kpi">累计已实现盈亏</div><div class="num" id="realized">0.00</div></div>
</div>
<div class="card">
 <div class="row" style="justify-content:space-between"><div><div class="section-title">市场行情</div><div class="status" id="connection">正在连接 OKX 公开行情…</div></div><button id="refreshBtn">立即刷新</button></div>
 <div class="grid" id="quotes">
  <div><div class="kpi">BTC-USDT-SWAP</div><div class="price" id="pBTC">--</div><small id="sBTC">等待行情</small></div>
  <div><div class="kpi">ETH-USDT-SWAP</div><div class="price" id="pETH">--</div><small id="sETH">等待行情</small></div>
  <div><div class="kpi">SOL-USDT-SWAP</div><div class="price" id="pSOL">--</div><small id="sSOL">等待行情</small></div>
  <div><div class="kpi">当前数据源</div><div class="num" style="font-size:17px">OKX SWAP</div><small>永续合约公开行情</small></div>
 </div>
</div>
<div class="card">
 <div class="row" style="justify-content:space-between"><div class="section-title">K线与技术指标</div><div class="row">
 <select id="chartSymbol"><option value="BTC">BTC</option><option value="ETH">ETH</option><option value="SOL">SOL</option></select>
 <select id="timeframe"><option value="1m">1分钟</option><option value="3m">3分钟</option><option value="5m">5分钟</option><option value="15m" selected>15分钟</option><option value="30m">30分钟</option><option value="1H">1小时</option><option value="4H">4小时</option><option value="1D">1天</option></select>
 </div></div>
 <div id="chart"></div><div class="status" id="chartStatus">图表加载中…</div>
 <div class="row" style="margin-top:8px"><span class="pill">EMA20</span><span class="pill">EMA60</span><span class="pill">RSI14</span><span class="pill">MACD(12,26,9)</span><span class="pill" id="indicatorSignal">等待指标</span></div>
</div>
<div class="card">
 <div class="section-title">自动量化设置</div>
 <div class="row">
  <label>每笔保证金 <input id="margin" type="number" min="5" max="200" step="1" value="20"> USDT</label>
  <label>杠杆 <input id="leverage" type="number" min="1" max="50" value="5"> 倍</label>
  <label>止损 <input id="stopPct" type="number" min="0.2" max="10" step="0.1" value="1.5"> %</label>
  <label>止盈 <input id="takePct" type="number" min="0.2" max="20" step="0.1" value="2.5"> %</label>
  <label>扫描周期<select id="scanTf"><option>1m</option><option>3m</option><option>5m</option><option selected>15m</option><option>30m</option><option>1H</option><option>4H</option><option>1D</option></select></label>
 </div>
 <div class="row" style="margin-top:12px">
  <button class="good" id="autoStart">启动自动模拟</button><button class="danger" id="autoStop">暂停自动模拟</button>
  <span class="pill" id="autoState">自动策略：已暂停</span>
 </div>
 <div class="status" style="margin-top:8px">策略：EMA20/EMA60 趋势 + RSI14 + MACD 确认；每15秒扫描所选周期。每个币种最多一笔持仓，开仓冷却60秒。连续亏损后自动降低保证金预算。</div>
 <div id="strategyLog" class="status">等待策略扫描…</div>
</div>
<div class="card">
 <div class="section-title">手动模拟下单</div>
 <div class="row"><select id="manualSymbol"><option value="BTC">BTC</option><option value="ETH">ETH</option><option value="SOL">SOL</option></select>
 <button class="good" id="manualLong">模拟做多</button><button class="danger" id="manualShort">模拟做空</button>
 <span class="status">按上方保证金、杠杆和止盈止损设置执行</span></div>
</div>
<div class="card"><div class="section-title">当前模拟持仓</div><div class="scroll"><table><thead><tr><th>合约</th><th>方向</th><th>开仓价</th><th>标记价</th><th>保证金</th><th>杠杆</th><th>未实现盈亏</th><th>止损/止盈</th><th>操作</th></tr></thead><tbody id="positions"><tr><td colspan="9">暂无持仓</td></tr></tbody></table></div></div>
<div class="card"><div class="row" style="justify-content:space-between"><div class="section-title">交易记录</div><button id="exportCsv">导出CSV</button></div><div class="scroll"><table><thead><tr><th>时间</th><th>合约</th><th>方向</th><th>开仓价</th><th>平仓价</th><th>保证金</th><th>净盈亏</th><th>原因</th></tr></thead><tbody id="history"><tr><td colspan="8">暂无交易记录</td></tr></tbody></table></div><div class="status" id="stats">胜率：0% · 已平仓：0笔 · 最大回撤：0.00 USDT</div></div>
<div class="card"><div class="section-title">国际加密新闻</div><div class="status">新闻来自公开 RSS 聚合；翻译服务不可用时会保留英文原文，不会编造新闻。</div><div id="news"><div class="status">正在加载新闻…</div></div><button id="newsRefresh">刷新新闻</button></div>
<div class="status" style="text-align:center;padding:12px">V8.2 · 仅本机浏览器保存模拟数据 · 不构成投资建议</div>
</div>
<script>
(()=>{
'use strict';
const $=id=>document.getElementById(id), symbols=['BTC','ETH','SOL'];
const inst=s=>s+'-USDT-SWAP', base='https://us.okx.com';
const state=loadState();
let prices={},priceTs={},candles=[],chart=null,candleSeries=null,volumeSeries=null,ws=null,wsReady=false,scanBusy=false,lastScan=0,lastOpen={},consecutiveLoss=0,peak=10000,maxDD=0,newsBusy=false;
function loadState(){try{let x=JSON.parse(localStorage.getItem('btcQuantV82')||'{}');return Object.assign({balance:10000,initial:10000,positions:[],history:[],auto:false,realized:0,peak:10000,maxDD:0,consecutiveLoss:0},x)}catch(e){return {balance:10000,initial:10000,positions:[],history:[],auto:false,realized:0,peak:10000,maxDD:0,consecutiveLoss:0}}}
function save(){state.peak=peak;state.maxDD=maxDD;state.consecutiveLoss=consecutiveLoss;try{localStorage.setItem('btcQuantV82',JSON.stringify(state))}catch(e){}}
const fmt=(n,d=2)=>Number(n||0).toLocaleString('en-US',{minimumFractionDigits:d,maximumFractionDigits:d});
const now=()=>new Date().toLocaleString('zh-CN',{hour12:false});
function notify(t){$('strategyLog').textContent=now()+' · '+t}
function equity(){return state.balance+state.positions.reduce((a,p)=>a+p.margin+unreal(p),0)}
function locked(){return state.positions.reduce((a,p)=>a+p.margin,0)}
function unreal(p){let px=prices[p.symbol];if(!px)return 0;let dir=p.side==='LONG'?1:-1;return (px-p.entry)*dir*p.qty}
function render(){
 let eq=equity();$('equity').textContent=fmt(eq);$('available').textContent=fmt(state.balance);$('locked').textContent=fmt(locked());$('realized').textContent=fmt(state.realized);
 $('autoState').textContent=state.auto?'自动策略：运行中':'自动策略：已暂停';
 $('autoState').style.color=state.auto?'#20c997':'#f4c15d';
 $('positions').innerHTML=state.positions.length?state.positions.map(p=>{let px=prices[p.symbol]||p.entry,u=unreal(p);return `<tr><td>${p.symbol}-USDT-SWAP</td><td class="${p.side==='LONG'?'up':'down'}">${p.side==='LONG'?'做多':'做空'}</td><td>${fmt(p.entry,4)}</td><td>${fmt(px,4)}</td><td>${fmt(p.margin)}</td><td>${p.lev}x</td><td class="${u>=0?'up':'down'}">${fmt(u)}</td><td>${fmt(p.sl,4)} / ${fmt(p.tp,4)}</td><td><button data-close="${p.id}" class="danger">平仓</button></td></tr>`}).join(''):'<tr><td colspan="9">暂无持仓</td></tr>';
 $('history').innerHTML=state.history.length?state.history.slice().reverse().slice(0,100).map(h=>`<tr><td>${h.time}</td><td>${h.symbol}-USDT-SWAP</td><td>${h.side==='LONG'?'做多':'做空'}</td><td>${fmt(h.entry,4)}</td><td>${fmt(h.exit,4)}</td><td>${fmt(h.margin)}</td><td class="${h.pnl>=0?'up':'down'}">${fmt(h.pnl)}</td><td>${h.reason}</td></tr>`).join(''):'<tr><td colspan="8">暂无交易记录</td></tr>';
 let wins=state.history.filter(h=>h.pnl>0).length,total=state.history.length;$('stats').textContent=`胜率：${total?(wins/total*100).toFixed(1):0}% · 已平仓：${total}笔 · 最大回撤：${fmt(maxDD)} USDT · 连亏：${consecutiveLoss}次`;
}
async function getJSON(url){let r=await fetch(url,{cache:'no-store'});if(!r.ok)throw Error('HTTP '+r.status);let j=await r.json();if(j.code!=='0')throw Error(j.msg||'OKX返回错误');return j.data||[]}
async function refreshPrices(){
 let ok=0,errors=[];
 for(let s of symbols){try{let d=await getJSON(`${base}/api/v5/market/ticker?instId=${inst(s)}`);if(!d[0])throw Error('无ticker数据');let px=Number(d[0].last);if(!(px>0))throw Error('价格无效');prices[s]=px;priceTs[s]=Date.now();$('p'+s).textContent=fmt(px, s==='BTC'?1:2);$('s'+s).textContent='OKX 永续合约 · '+new Date(Number(d[0].ts)).toLocaleTimeString('zh-CN');ok++}catch(e){errors.push(s+':'+e.message);$('s'+s).textContent='行情获取失败';}}
 $('connection').textContent=ok===3?'OKX 永续合约行情正常 · '+new Date().toLocaleTimeString('zh-CN'):`OKX行情 ${ok}/3 可用 · ${errors.join('；')}`;
 $('connection').style.color=ok===3?'#20c997':'#f4c15d';render();checkStops();
 if(ok>0)drawCurrentPrice();
}
function mapBar(tf){return {'1m':'1m','3m':'3m','5m':'5m','15m':'15m','30m':'30m','1H':'1H','4H':'4H','1D':'1D'}[tf]||'15m'}
async function loadCandles(){
 let s=$('chartSymbol').value,tf=mapBar($('timeframe').value);$('chartStatus').textContent='正在获取 '+s+' '+tf+' 永续合约K线…';
 try{let d=await getJSON(`${base}/api/v5/market/candles?instId=${inst(s)}&bar=${tf}&limit=150`);
 candles=d.map(a=>({time:Math.floor(Number(a[0])/1000),open:+a[1],high:+a[2],low:+a[3],close:+a[4],vol:+a[5]})).reverse().filter(x=>Number.isFinite(x.time));
 if(!candles.length)throw Error('K线为空');if(candleSeries){candleSeries.setData(candles);volumeSeries.setData(candles.map(c=>({time:c.time,value:c.vol,color:c.close>=c.open?'#167d62':'#9b4052'})));}
 $('chartStatus').textContent=`${s}-USDT-SWAP · ${tf} · ${candles.length}根K线 · 数据源OKX`;updateIndicators(candles);
 }catch(e){$('chartStatus').textContent='K线加载失败：'+e.message; $('indicatorSignal').textContent='指标不可用';}
}
function setupChart(){if(!window.LightweightCharts){$('chartStatus').textContent='图表组件加载失败，请检查网络后刷新页面';return}
 chart=LightweightCharts.createChart($('chart'),{layout:{background:{color:'#111c2e'},textColor:'#aabbd0'},grid:{vertLines:{color:'#1e2b3e'},horzLines:{color:'#1e2b3e'}},rightPriceScale:{borderColor:'#344861'},timeScale:{borderColor:'#344861',timeVisible:true},crosshair:{mode:0}});
 candleSeries=chart.addCandlestickSeries({upColor:'#20c997',downColor:'#ff647c',borderUpColor:'#20c997',borderDownColor:'#ff647c',wickUpColor:'#20c997',wickDownColor:'#ff647c'});
 volumeSeries=chart.addHistogramSeries({priceFormat:{type:'volume'},priceScaleId:'',scaleMargins:{top:.82,bottom:0}});
 loadCandles();
}
function drawCurrentPrice(){if(!candles.length||!candleSeries)return;let s=$('chartSymbol').value,px=prices[s];if(!px)return;let last=candles[candles.length-1],t=Math.floor(Date.now()/1000);let bar=Math.floor(t/intervalSec($('timeframe').value))*intervalSec($('timeframe').value);let point={time:Math.max(last.time,bar),open:last.open,high:Math.max(last.high,px),low:Math.min(last.low,px),close:px};candleSeries.update(point)}
function intervalSec(tf){return {'1m':60,'3m':180,'5m':300,'15m':900,'30m':1800,'1H':3600,'4H':14400,'1D':86400}[tf]||900}
function ema(arr,n){let k=2/(n+1),v=arr[0];return arr.map((x,i)=>{v=i?x*k+v*(1-k):x;return v})}
function calcIndicators(rows){
 let c=rows.map(x=>x.close),e20=ema(c,20),e60=ema(c,60),g=0,l=0;
 for(let i=Math.max(1,c.length-14);i<c.length;i++){let d=c[i]-c[i-1];if(d>0)g+=d;else l-=d}
 let rs=l===0?100:g/l,rsi=100-100/(1+rs);
 let e12=ema(c,12),e26=ema(c,26),m=c.map((_,i)=>e12[i]-e26[i]),sig=ema(m,9);
 return {e20:e20.at(-1),e60:e60.at(-1),rsi,macd:m.at(-1),signal:sig.at(-1),hist:m.at(-1)-sig.at(-1)};
}
function updateIndicators(rows){if(rows.length<65)return;let x=calcIndicators(rows);let side=x.e20>x.e60&&x.rsi>50&&x.hist>0?'偏多':x.e20<x.e60&&x.rsi<50&&x.hist<0?'偏空':'观望';$('indicatorSignal').textContent=`EMA20 ${fmt(x.e20,2)} · EMA60 ${fmt(x.e60,2)} · RSI ${fmt(x.rsi,1)} · MACD ${side}`}
async function getSignal(s,tf){
 let d=await getJSON(`${base}/api/v5/market/candles?instId=${inst(s)}&bar=${mapBar(tf)}&limit=100`);
 let rows=d.map(a=>({time:+a[0],open:+a[1],high:+a[2],low:+a[3],close:+a[4]})).reverse();
 if(rows.length<65)throw Error('K线数量不足');let x=calcIndicators(rows);
 let long=x.e20>x.e60&&x.rsi>=52&&x.rsi<=72&&x.hist>0;
 let short=x.e20<x.e60&&x.rsi<=48&&x.rsi>=28&&x.hist<0;
 return {side:long?'LONG':short?'SHORT':null,why:long?'趋势、RSI和MACD同时偏多':short?'趋势、RSI和MACD同时偏空':'指标未同时确认',ind:x};
}
function settings(){let margin=Math.max(5,Math.min(200,Number($('margin').value)||20)),lev=Math.max(1,Math.min(50,Number($('leverage').value)||5)),sl=Math.max(.2,Math.min(10,Number($('stopPct').value)||1.5))/100,tp=Math.max(.2,Math.min(20,Number($('takePct').value)||2.5))/100;return {margin,lev,sl,tp}}
function openPosition(s,side,automatic=false){
 let px=prices[s];if(!px||Date.now()-(priceTs[s]||0)>20000){notify(s+'行情过期，禁止开仓');return false}
 if(state.positions.some(p=>p.symbol===s)){if(automatic)notify(s+'已有持仓，跳过');return false}
 if(Date.now()-(lastOpen[s]||0)<60000){if(automatic)notify(s+'处于60秒冷却期');return false}
 let st=settings(),eq=equity(),riskBudget=eq*.005,margin=Math.min(st.margin,riskBudget/(st.lev*st.sl));
 if(consecutiveLoss>=3)margin=Math.min(margin,st.margin*.35);
 else if(consecutiveLoss===2)margin=Math.min(margin,st.margin*.5);
 else if(consecutiveLoss===1)margin=Math.min(margin,st.margin*.75);
 let notional=margin*st.lev,fee=notional*.0005;
 if(margin+fee>state.balance){notify('可用余额不足，无法开仓');return false}
 let qty=notional/px,dir=side==='LONG'?1:-1;
 let p={id:Date.now()+Math.random(),symbol:s,side,entry:px,qty,margin,lev,fee,sl:px*(1-dir*st.sl),tp:px*(1+dir*st.tp),time:now(),auto:automatic};
 state.balance-=margin+fee;state.positions.push(p);lastOpen[s]=Date.now();save();render();notify(`${automatic?'自动':'手动'}模拟${side==='LONG'?'做多':'做空'} ${s}，保证金${fmt(margin)} USDT，${st.lev}倍`);return true;
}
function closePosition(id,reason='手动平仓'){
 let i=state.positions.findIndex(p=>String(p.id)===String(id));if(i<0)return;let p=state.positions[i],px=prices[p.symbol]||p.entry,raw=unreal(p),closeFee=(p.qty*px)*.0005,net=raw-p.fee-closeFee;
 state.balance+=p.margin+raw-closeFee;state.realized+=net;state.history.push({time:now(),symbol:p.symbol,side:p.side,entry:p.entry,exit:px,margin:p.margin,pnl:net,reason});state.positions.splice(i,1);
 if(net<0)consecutiveLoss++;else consecutiveLoss=0;
 save();render();notify(`${p.symbol}已平仓，净盈亏 ${fmt(net)} USDT（${reason}）`);
}
function checkStops(){for(let p of [...state.positions]){let px=prices[p.symbol];if(!px)continue;if((p.side==='LONG'&&px<=p.sl)||(p.side==='SHORT'&&px>=p.sl))closePosition(p.id,'触发止损');else if((p.side==='LONG'&&px>=p.tp)||(p.side==='SHORT'&&px<=p.tp))closePosition(p.id,'触发止盈')}}
async function scan(){
 if(!state.auto||scanBusy)return;scanBusy=true;let tf=$('scanTf').value,lines=[];
 try{for(let s of symbols){if(state.positions.some(p=>p.symbol===s)){lines.push(s+'：已有持仓');continue}
 if(!prices[s]||Date.now()-(priceTs[s]||0)>20000){lines.push(s+'：行情不可用');continue}
 try{let sig=await getSignal(s,tf);lines.push(`${s}：${sig.why}（RSI ${fmt(sig.ind.rsi,1)}）`);if(sig.side)openPosition(s,sig.side,true)}catch(e){lines.push(s+'：指标读取失败 '+e.message)}
 }$('strategyLog').textContent=now()+' · '+lines.join('；');lastScan=Date.now();
 }finally{scanBusy=false;save();render()}
}
function connectWS(){
 try{ws=new WebSocket('wss://ws.okx.com:8443/ws/v5/public');ws.onopen=()=>{wsReady=true;$('connection').textContent='OKX WebSocket已连接，REST补充K线';ws.send(JSON.stringify({op:'subscribe',args:symbols.map(s=>({channel:'tickers',instId:inst(s)}))}))};
 ws.onmessage=e=>{if(e.data==='ping'){ws.send('pong');return}try{let j=JSON.parse(e.data);if(j.arg?.channel==='tickers'&&j.data?.[0]){let d=j.data[0],s=d.instId.split('-')[0],px=+d.last;if(px>0){prices[s]=px;priceTs[s]=Date.now();$('p'+s).textContent=fmt(px,s==='BTC'?1:2);$('s'+s).textContent='OKX永续实时推送';render();checkStops();drawCurrentPrice()}}}catch(_){}};
 ws.onerror=()=>{wsReady=false};ws.onclose=()=>{wsReady=false;setTimeout(connectWS,8000)};
 }catch(e){wsReady=false;setTimeout(connectWS,10000)}
}
async function translate(t){try{let u='https://api.mymemory.translated.net/get?q='+encodeURIComponent(t.slice(0,450))+'&langpair=en|zh-CN';let r=await fetch(u);let j=await r.json();if(j.responseStatus===200&&j.responseData?.translatedText)return j.responseData.translatedText}catch(e){}return '中文翻译暂不可用，原文：'+t}
async function refreshNews(){
 if(newsBusy)return;newsBusy=true;$('news').innerHTML='<div class="status">正在获取国际新闻…</div>';
 try{
  let rss='https://www.coindesk.com/arc/outboundfeeds/rss/',url='https://api.rss2json.com/v1/api.json?rss_url='+encodeURIComponent(rss);
  let r=await fetch(url,{cache:'no-store'});if(!r.ok)throw Error('新闻聚合服务HTTP '+r.status);let j=await r.json();let items=(j.items||[]).slice(0,6);if(!items.length)throw Error('RSS没有返回新闻');
  $('news').innerHTML='';for(let it of items){let title=it.title||'Untitled',zh=await translate(title);let a=document.createElement('div');a.className='news-item';let link=document.createElement('a');try{let u=new URL(it.link);if(u.protocol==='https:'){link.href=u.href;link.target='_blank';link.rel='noopener noreferrer'}}catch(e){}link.textContent=title;let p=document.createElement('p');p.textContent=zh;let meta=document.createElement('small');meta.textContent=(it.pubDate||'')+' · CoinDesk';a.append(link,p,meta);$('news').appendChild(a)}
 }catch(e){$('news').textContent='新闻更新失败：'+e.message+'。行情与模拟交易不受影响。'}
 finally{newsBusy=false}
}
$('refreshBtn').onclick=()=>{refreshPrices();loadCandles()};$('chartSymbol').onchange=loadCandles;$('timeframe').onchange=loadCandles;
$('autoStart').onclick=()=>{state.auto=true;save();render();notify('自动模拟已启动');scan()};
$('autoStop').onclick=()=>{state.auto=false;save();render();notify('自动模拟已暂停')};
$('manualLong').onclick=()=>openPosition($('manualSymbol').value,'LONG');$('manualShort').onclick=()=>openPosition($('manualSymbol').value,'SHORT');
$('positions').onclick=e=>{let b=e.target.closest('[data-close]');if(b)closePosition(b.dataset.close,'手动平仓')};
$('newsRefresh').onclick=refreshNews;
$('exportCsv').onclick=()=>{let rows=[['time','symbol','side','entry','exit','margin','net_pnl','reason'],...state.history.map(h=>[h.time,h.symbol,h.side,h.entry,h.exit,h.margin,h.pnl,h.reason])];let csv='\ufeff'+rows.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(',')).join('\n');let blob=new Blob([csv],{type:'text/csv;charset=utf-8'}),a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='V82-trades.csv';a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000)};
setupChart();connectWS();refreshPrices();refreshNews();setInterval(refreshPrices,5000);setInterval(()=>{loadCandles()},60000);setInterval(scan,15000);setInterval(()=>{if(state.auto&&Date.now()-lastScan>20000)scan()},5000);setInterval(refreshNews,300000);
if(state.auto){render();notify('已从本机保存状态恢复自动模拟；请确认行情正常');setTimeout(scan,2000)}else render();
document.addEventListener('visibilitychange',()=>{if(!document.hidden){refreshPrices();loadCandles();if(state.auto)scan()}});
})();
</script></body></html>

