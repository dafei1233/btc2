btc-quant-simulator
index.html

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>量化模拟交易 V4.5</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:14px;background:#f2f5fa;color:#182235;font-family:Arial,sans-serif}
h2{font-size:21px;margin:8px 0}
h3{font-size:16px;margin:0 0 12px}
.card{background:white;border:1px solid #e0e6ef;border-radius:13px;padding:15px;margin:12px 0;box-shadow:0 2px 7px #1822350a}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.metric{background:#f5f7fb;padding:12px;border-radius:9px}
.metric small{color:#65748b;display:block;margin-bottom:7px}
.value{font-size:20px;font-weight:bold;overflow-wrap:anywhere}
.green{color:#079765}.red{color:#dc3545}.orange{color:#bd7900}
.muted{color:#65748b;font-size:13px;line-height:1.6}
button{border:0;border-radius:8px;padding:12px 15px;background:#246fe5;color:white;font-size:14px;margin:4px 3px 4px 0}
button.stop{background:#d94b5b}
button.gray{background:#65748b}
table{width:100%;border-collapse:collapse;font-size:12px}
th,td{text-align:left;padding:10px 5px;border-bottom:1px solid #e7ebf2;white-space:nowrap}
.tablewrap{overflow-x:auto}
.signal{font-weight:bold}
.status{padding:8px 10px;border-radius:8px;background:#eef5ff;color:#246fe5;font-size:13px}
input{padding:9px;border:1px solid #d6deea;border-radius:7px;width:85px}
canvas{width:100%;height:180px;display:block}
</style>
</head>
<body>

<h2>量化自动模拟交易 V4</h2>
<div class="status" id="status">正在初始化...</div>

<div class="card">
<h3>账户总览</h3>
<div class="grid">
 <div class="metric"><small>账户权益</small><div class="value" id="equity">1000.00</div></div>
 <div class="metric"><small>可用余额</small><div class="value" id="balance">1000.00</div></div>
 <div class="metric"><small>累计已实现盈亏</small><div class="value" id="profit">0.00</div></div>
 <div class="metric"><small>当前浮动盈亏</small><div class="value" id="floating">0.00</div></div>
 <div class="metric"><small>完成交易</small><div class="value" id="count">0</div></div>
 <div class="metric"><small>胜率</small><div class="value" id="winrate">暂无</div></div>
 <div class="metric"><small>最大回撤</small><div class="value" id="drawdown">0.00%</div></div>
 <div class="metric"><small>当前持仓</small><div class="value" id="positionCount">0</div></div>
</div>
</div>

<div class="card">
<h3>自动策略控制</h3>
<p class="muted">虚拟本金1000 USDT｜无真实订单｜无真实资金风险</p>
<p>单笔保证金 <input id="stake" type="number" value="50" min="5" max="1000"> USDT</p>
<p>止损比例 <input id="sl" type="number" value="1" min="0.1" step="0.1"> %</p>
<p>止盈比例 <input id="tp" type="number" value="2" min="0.1" step="0.1"> %</p>
<button onclick="startBot()">启动自动模拟</button>
<button class="stop" onclick="stopBot()">停止策略</button>
<button class="gray" onclick="manualRefresh()">立即刷新行情</button>
<p class="muted" id="lastUpdate">等待行情数据</p>
</div>

<div class="card">
<h3>实时行情看板</h3>
<div class="tablewrap">
<table>
<thead><tr><th>币种</th><th>实时价格</th><th>24小时涨跌</th><th>策略信号</th></tr></thead>
<tbody id="market"><tr><td colspan="4">正在获取行情...</td></tr></tbody>
</table>
</div>
</div>

<div class="card">
<h3>技术指标诊断</h3>
<div class="tablewrap">
<table>
<thead><tr><th>币种</th><th>EMA7</th><th>EMA25</th><th>RSI14</th><th>趋势</th></tr></thead>
<tbody id="indicators"><tr><td colspan="5">等待数据</td></tr></tbody>
</table>
</div>
<div id="diagnosis" class="muted">等待分析</div>
</div>

<div class="card">
<h3>ETH价格走势</h3>
<canvas id="chart" width="700" height="180"></canvas>
<div class="muted">展示最近获取的价格变化，仅作观察参考。</div>
</div>

<div class="card">
<h3>当前模拟持仓</h3>
<div class="tablewrap">
<table>
<thead><tr><th>币种</th><th>方向</th><th>入场价</th><th>现价</th><th>浮盈亏</th></tr></thead>
<tbody id="positions"><tr><td colspan="5">暂无持仓</td></tr></tbody>
</table>
</div>
</div>

<div class="card">
<h3>历史模拟交易</h3>
<div class="tablewrap">
<table>
<thead><tr><th>币种</th><th>方向</th><th>盈亏</th><th>原因</th></tr></thead>
<tbody id="history"><tr><td colspan="4">暂无记录</td></tr></tbody>
</table>
</div>
</div>

<div class="card">
<h3>全球加密货币新闻中心</h3>
<div class="muted" id="newsStatus">正在获取最新新闻...</div>
<div id="newsList">
<p>新闻加载中...</p>
</div>
<button onclick="refreshNews()">手动刷新新闻</button>
</div>

<div class="card">
<h3>系统说明</h3>
<p class="muted">
行情约每5秒刷新一次，技术指标及交易信号约每30秒检查一次。
策略使用15分钟K线的EMA7、EMA25、RSI14及成交量。
模拟账户数据保存在当前浏览器本地。
刷新网页可以恢复账户及运行状态，但网页关闭或后台休眠期间不会继续交易。
清除浏览器网站数据、换设备或更换浏览器可能导致数据无法恢复。
</p>
<button class="stop" onclick="resetAccount()">清空模拟账户</button>
</div>

<script>
const KEY="quant_v4_account";
const symbols=["BTCUSDT","ETHUSDT","BNBUSDT"];

let state={
 balance:1000,
 positions:{},
 records:[],
 running:false,
 lastCandles:{},
 peak:1000,
 priceHistory:[]
};

let market={};
let busy=false;
let priceTimer=null;
let strategyTimer=null;
let saving=false;

const $=id=>document.getElementById(id);
const fmt=n=>Number(n||0).toFixed(2);
const pretty=s=>s.replace("USDT","");

function save(){
 if(saving)return;
 try{
  localStorage.setItem(KEY,JSON.stringify(state));
 }catch(e){
  $("status").textContent="保存失败，请检查浏览器存储空间";
 }
}

function escapeNewsText(s){
 return String(s||"").replace(/[&<>"']/g,c=>({
  "&":"&amp;",
  "<":"&lt;",
  ">":"&gt;",
  '"':"&quot;",
  "'":"&#39;"
 }[c]));
}


async function translateToChinese(text){
  if(!text) return "";
  try{
    const url="https://api.mymemory.translated.net/get?q="
      +encodeURIComponent(text.slice(0,450))
      +"&langpair=en|zh-CN";

    const res=await fetch(url);
    if(!res.ok) throw new Error("翻译接口错误");

    const data=await res.json();
    return data.responseData?.translatedText || text;
  }catch(e){
    return text;
  }
}

async function refreshNews(){
  const status=document.getElementById("newsStatus");
  const list=document.getElementById("newsList");

  status.textContent="正在获取新闻并翻译成中文...";

  try{
    const response=await fetch("https://cryptocurrency.cv/api/news");
    if(!response.ok) throw new Error("新闻接口暂不可用");

    const data=await response.json();
    const articles=Array.isArray(data.articles)
      ?data.articles.slice(0,3):[];

    if(!articles.length) throw new Error("暂时没有新闻");

    const results=await Promise.all(articles.map(async a=>{
      const originalTitle=a.title||"无标题";
      const originalDesc=a.description||"暂无摘要";

      const title=await translateToChinese(originalTitle);
      const desc=await translateToChinese(originalDesc);

      return {a,title,desc};
    }));

    list.innerHTML=results.map(({a,title,desc})=>{
      const safe=(s)=>String(s||"").replace(/[&<>"']/g,c=>({
        "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
      }[c]));

      const url=String(a.link||"");
      const safeUrl=/^https:\/\//i.test(url)?url:"#";

      return `
        <div style="padding:12px 0;border-bottom:1px solid #ddd">
          <div style="font-weight:bold;color:#172033">
            ${safe(title)}
          </div>
          <p style="color:#64748b">${safe(desc)}</p>
          <div style="font-size:12px;color:#8793a5">
            来源：${safe(a.source||"加密货币新闻")}
          </div>
          <a href="${safeUrl}" target="_blank"
             rel="noopener noreferrer">阅读英文原文</a>
        </div>
      `;
    }).join("");

    status.textContent="中文新闻更新成功 · "+new Date().toLocaleTimeString();

  }catch(error){
    status.textContent="新闻获取失败："+error.message;
  }
}


function load(){
 try{
  const raw=localStorage.getItem(KEY);
  if(raw){
   const old=JSON.parse(raw);
   state={...state,...old};
  }
 }catch(e){
  $("status").textContent="本地数据读取失败";
 }
}

function ema(a,n){
 let k=2/(n+1),v=a[0];
 for(let i=1;i<a.length;i++)v=a[i]*k+v*(1-k);
 return v;
}

function calcRsi(a){
 let gain=0,loss=0;
 for(let i=a.length-14;i<a.length;i++){
  let d=a[i]-a[i-1];
  if(d>0)gain+=d;
  else loss-=d;
 }
 if(loss===0)return 100;
 return 100-100/(1+gain/loss);
}

async function fetchPrice(s){
 const r=await fetch("https://data-api.binance.vision/api/v3/ticker/24hr?symbol="+s);
 if(!r.ok)throw Error("价格接口错误");
 const d=await r.json();
 return {price:Number(d.lastPrice),change:Number(d.priceChangePercent)};
}

async function fetchCandles(s){
 const url="https://data-api.binance.vision/api/v3/klines?symbol="+s+"&interval=15m&limit=60";
 const r=await fetch(url);
 if(!r.ok)throw Error("K线接口错误");
 const d=await r.json();
 return d.map(x=>({time:Number(x[0]),close:Number(x[4]),volume:Number(x[5])}));
}

function analyze(d){
 // 使用已完成的K线，避免未收盘K线导致信号反复变化
 const closed=d.slice(0,-1);
 const a=closed.map(x=>x.close);
 const fast=ema(a.slice(-30),7);
 const slow=ema(a.slice(-50),25);
 const strength=calcRsi(a);
 const recent=closed.slice(-5).reduce((s,x)=>s+x.volume,0)/5;
 const previous=closed.slice(-10,-5).reduce((s,x)=>s+x.volume,0)/5;
 const volumeUp=recent>previous;
 let side="观望",reason="趋势、RSI或成交量条件尚未同时满足";
 const up=fast>slow;
 const down=fast<slow;
 if(up&&strength>50&&strength<70&&volumeUp){
  side="做多";reason="均线偏多、RSI确认、成交量高于前期";
 }else if(down&&strength<50&&strength>30&&volumeUp){
  side="做空";reason="均线偏空、RSI确认、成交量高于前期";
 }else if(strength>=70){
  reason="RSI达到70或以上，避免追涨";
 }else if(strength<=30){
  reason="RSI达到30或以下，避免追跌";
 }else if(!volumeUp){
  reason="成交量没有高于前5根K线均值";
 }else if(up){
  reason="均线偏多，但RSI未满足做多条件";
 }else if(down){
  reason="均线偏空，但RSI未满足做空条件";
 }
 return {fast,slow,strength,side,reason,trend:up?"偏多":down?"偏空":"横盘",candleTime:closed[closed.length-1].time};
}

function unrealized(){
 let total=0;
 for(const [s,p] of Object.entries(state.positions)){
  const price=market[s]?.price||p.entry;
  total+=p.side==="多"?(price-p.entry)/p.entry*p.stake:(p.entry-price)/p.entry*p.stake;
 }
 return total;
}

function equity(){
 return state.balance+Object.values(state.positions).reduce((sum,p)=>sum+p.stake,0)+unrealized();
}

function openPosition(s,side,price,candleTime){
 if(state.positions[s])return;
 const stake=Number($("stake").value);
 if(!Number.isFinite(stake)||stake<5||stake>state.balance)return;
 const sl=Math.max(.1,Number($("sl").value))/100;
 const tp=Math.max(.1,Number($("tp").value))/100;
 if(!Number.isFinite(sl)||!Number.isFinite(tp))return;
 state.balance-=stake;
 state.positions[s]={
  side,entry:price,stake,
  sl:side==="多"?price*(1-sl):price*(1+sl),
  tp:side==="多"?price*(1+tp):price*(1-tp),
  candleTime
 };
 save();
}

function closePosition(s,price,reason){
 const p=state.positions[s];
 if(!p)return;
 const change=p.side==="多"?(price-p.entry)/p.entry:(p.entry-price)/p.entry;
 const pnl=p.stake*change;
 state.balance+=p.stake+pnl;
 state.records.unshift({
  s,side:p.side,pnl,reason,time:new Date().toLocaleString()
 });
 delete state.positions[s];
 save();
}

function manage(s,price){
 const p=state.positions[s];
 if(!p)return;
 if(p.side==="多"){
  if(price<=p.sl)closePosition(s,price,"止损");
  else if(price>=p.tp)closePosition(s,price,"止盈");
 }else{
  if(price>=p.sl)closePosition(s,price,"止损");
  else if(price<=p.tp)closePosition(s,price,"止盈");
 }
}

async function refreshPrices(){
 if(busy)return;
 busy=true;
 try{
  for(const s of symbols){
   const d=await fetchPrice(s);
   market[s]={...market[s],...d};
   manage(s,d.price);
  }
  const eth=market.ETHUSDT?.price;
  if(eth){
   state.priceHistory.push(eth);
   if(state.priceHistory.length>50)state.priceHistory.shift();
   drawChart();
  }
  render();
  $("lastUpdate").textContent="最后行情更新时间："+new Date().toLocaleTimeString();
  $("status").textContent=state.running?"自动模拟运行中":"策略已停止";
 }catch(e){
  $("status").textContent="行情读取失败："+e.message;
 }finally{
  busy=false;
 }
}

async function strategyScan(){
 try{
  for(const s of symbols){
   const d=await fetchCandles(s);
   const a=analyze(d);
   market[s]={...market[s],...a};
   const p=market[s].price;
   if(!p)continue;
   manage(s,p);
   if(state.running&&!state.positions[s]){
    const last=state.lastCandles[s];
    // 同一根已完成K线只允许尝试一次
    if(last!==a.candleTime){
     state.lastCandles[s]=a.candleTime;
     if(a.side==="做多")openPosition(s,"多",p,a.candleTime);
     if(a.side==="做空")openPosition(s,"空",p,a.candleTime);
    }
   }
  }
  render();
  save();
 }catch(e){
  $("status").textContent="策略分析失败："+e.message;
 }
}

function startBot(){
 state.running=true;
 save();
 runTimers();
 $("status").textContent="自动模拟运行中";
}

function stopBot(){
 state.running=false;
 save();
 clearTimers();
 $("status").textContent="策略已停止";
}

function runTimers(){
 clearTimers();
 refreshPrices();
 strategyScan();
 priceTimer=setInterval(refreshPrices,5000);
 strategyTimer=setInterval(strategyScan,30000);
}

function clearTimers(){
 if(priceTimer)clearInterval(priceTimer);
 if(strategyTimer)clearInterval(strategyTimer);
 priceTimer=null;
 strategyTimer=null;
}

function manualRefresh(){
 refreshPrices();
 strategyScan();
}

function resetAccount(){
 if(!confirm("确定清空全部模拟账户、持仓和交易记录吗？此操作无法撤销。"))return;
 stopBot();
 state={
  balance:1000,positions:{},records:[],
  running:false,lastCandles:{},peak:1000,priceHistory:[]
 };
 save();
 render();
 $("status").textContent="模拟账户已重置";
}

function drawChart(){
 const c=$("chart"),ctx=c.getContext("2d");
 const w=c.width,h=c.height;
 ctx.clearRect(0,0,w,h);
 const a=state.priceHistory;
 if(a.length<2)return;
 const min=Math.min(...a),max=Math.max(...a);
 const span=max-min||1;
 ctx.beginPath();
 ctx.strokeStyle="#246fe5";
 ctx.lineWidth=3;
 a.forEach((v,i)=>{
  const x=i/(a.length-1)*w;
  const y=h-12-(v-min)/span*(h-24);
  if(i===0)ctx.moveTo(x,y);else ctx.lineTo(x,y);
 });
 ctx.stroke();
 ctx.fillStyle="#65748b";
 ctx.font="14px Arial";
 ctx.fillText("ETH",8,16);
}

function render(){
 let u=unrealized();
 let eq=equity();
 let realized=state.records.reduce((s,x)=>s+x.pnl,0);
 let wins=state.records.filter(x=>x.pnl>0).length;
 state.peak=Math.max(state.peak||1000,eq);
 let dd=state.peak>0?(state.peak-eq)/state.peak*100:0;
 $("equity").textContent=fmt(eq)+" USDT";
 $("balance").textContent=fmt(state.balance)+" USDT";
 $("profit").textContent=fmt(realized)+" USDT";
 $("floating").textContent=fmt(u)+" USDT";
 $("count").textContent=state.records.length;
 $("winrate").textContent=state.records.length?(wins/state.records.length*100).toFixed(1)+"%":"暂无";
 $("drawdown").textContent=dd.toFixed(2)+"%";
 $("positionCount").textContent=Object.keys(state.positions).length;

 $("market").innerHTML=symbols.map(s=>{
  const x=market[s]||{};
  return "<tr><td>"+pretty(s)+"</td><td>"+(x.price?x.price.toFixed(4):"--")+"</td><td class='"+(x.change>=0?"green":"red")+"'>"+(x.change==null?"--":x.change.toFixed(2)+"%")+"</td><td class='signal'>"+(x.side||"等待")+"</td></tr>";
 }).join("");

 $("indicators").innerHTML=symbols.map(s=>{
  const x=market[s]||{};
  return "<tr><td>"+pretty(s)+"</td><td>"+(x.fast?x.fast.toFixed(3):"--")+"</td><td>"+(x.slow?x.slow.toFixed(3):"--")+"</td><td>"+(x.strength?x.strength.toFixed(1):"--")+"</td><td>"+(x.trend||"--")+"</td></tr>";
 }).join("");

 $("diagnosis").innerHTML=symbols.map(s=>{
  const x=market[s]||{};
  return "<p><b>"+pretty(s)+"：</b>"+(x.side||"等待数据")+"；"+(x.reason||"等待分析")+"</p>";
 }).join("");

 const entries=Object.entries(state.positions);
 $("positions").innerHTML=entries.length?entries.map(([s,p])=>{
  const price=market[s]?.price||p.entry;
  const pnl=p.side==="多"?(price-p.entry)/p.entry*p.stake:(p.entry-price)/p.entry*p.stake;
  return "<tr><td>"+pretty(s)+"</td><td>"+p.side+"</td><td>"+p.entry.toFixed(3)+"</td><td>"+price.toFixed(3)+"</td><td class='"+(pnl>=0?"green":"red")+"'>"+fmt(pnl)+"</td></tr>";
 }).join(""):"<tr><td colspan='5'>暂无持仓</td></tr>";

 $("history").innerHTML=state.records.length?state.records.slice(0,50).map(x=>
  "<tr><td>"+pretty(x.s)+"</td><td>"+x.side+"</td><td class='"+(x.pnl>=0?"green":"red")+"'>"+fmt(x.pnl)+"</td><td>"+x.reason+"</td></tr>"
 ).join(""):"<tr><td colspan='4'>暂无交易记录</td></tr>";
 save();
}

load();
render();
if(state.running){
 $("status").textContent="正在恢复自动模拟...";
 runTimers();
}else{
 $("status").textContent="策略已停止，可点击启动";
 refreshPrices();
}
</script>
</body>
</html>

