
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUANT V11.0 开奖数据中心</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#070b11;color:#fff;font-family:Arial,"Microsoft YaHei",sans-serif;padding:12px}
h2{font-size:20px;margin:8px 0 15px}
h3{font-size:15px;color:#ffd166;margin:0 0 12px}
.card{background:#111923;border:1px solid #26364b;border-radius:12px;padding:14px;margin-bottom:13px}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.small{font-size:12px;color:#aab8c9}
.green{color:#39dda0}
.yellow{color:#ffd166}
button{background:#17436a;color:white;border:1px solid #3975a6;padding:9px 13px;border-radius:7px}
iframe{display:block;width:100%;border:0;border-radius:9px;background:#0b1119}
.info{font-size:13px;line-height:1.9;color:#c3cede}
a{color:#6bbcff;text-decoration:none}
.statusdot{display:inline-block;width:8px;height:8px;background:#39dda0;border-radius:50%;margin-right:6px}
</style>
</head>
<body>

<h2>QUANT V11.0｜六合彩数据中心</h2>

<div class="card">
 <div class="row">
  <div><span class="statusdot"></span><b class="green">自动数据挂件模式</b></div>
  <button onclick="refreshAll()">立即刷新</button>
 </div>
 <div class="row" style="margin-top:12px">
  <div class="small">澳门时间：<b id="clock">--</b></div>
  <div class="small">刷新检查：<b id="refreshTime">等待启动</b></div>
 </div>
 <div class="small" style="margin-top:8px">
  监控时间：每天澳门时间21:30—22:30，每分钟刷新；其他时间每5分钟刷新。
 </div>
</div>

<div class="card">
 <h3>最新一期开奖结果</h3>
 <iframe id="latestFrame"
 src="https://1386668.com/widgets/latest/"
 height="210"
 loading="eager"
 title="最新一期开奖"></iframe>
</div>

<div class="card">
 <h3>历史开奖记录</h3>
 <iframe id="historyFrame"
 src="https://1386668.com/widgets/history/"
 height="460"
 loading="eager"
 title="历史开奖记录"></iframe>
</div>

<div class="card">
 <h3>十二生肖历史统计</h3>
 <iframe id="zodiacFrame"
 src="https://1386668.com/widgets/zodiac/"
 height="390"
 loading="eager"
 title="生肖频次统计"></iframe>
</div>

<div class="card">
 <h3>其他数据分析工具</h3>
 <div class="info">
  <p><a href="https://1386668.com/latest/" target="_blank">查看最新开奖详情</a></p>
  <p><a href="https://1386668.com/" target="_blank">进入数据分析中心</a></p>
  <p><a href="https://1386668.com/open-data/" target="_blank">查看数据接口及历史数据</a></p>
  <p><a href="https://1386668.com/data/xinao-history.csv" target="_blank">查看完整历史CSV数据</a></p>
 </div>
</div>

<div class="card">
 <h3>自动运行记录</h3>
 <div id="logs" class="info">系统启动，等待数据挂件加载。</div>
</div>

<div class="card">
 <h3>数据说明</h3>
 <div class="info">
  数据来源：1386668.com公开数据中心。<br>
  数据展示由第三方挂件提供，本网页不再直接请求跨域JSON接口。<br>
  每日21:35后重点检查数据更新。<br>
  历史记录和生肖统计以数据源实际同步结果为准。<br>
  历史频率不代表下一期中奖概率，不构成投注建议。
 </div>
</div>

<script>
const urls={
 latest:"https://1386668.com/widgets/latest/",
 history:"https://1386668.com/widgets/history/",
 zodiac:"https://1386668.com/widgets/zodiac/"
};

let lastRefresh=0;
let refreshing=false;

function macauParts(){
 const parts=new Intl.DateTimeFormat("en-GB",{
  timeZone:"Asia/Macau",
  hour:"2-digit",
  minute:"2-digit",
  second:"2-digit",
  hourCycle:"h23"
 }).formatToParts(new Date());
 const obj={};
 parts.forEach(p=>obj[p.type]=p.value);
 return {hour:Number(obj.hour),minute:Number(obj.minute),
 second:Number(obj.second)};
}

function macauString(){
 return new Date().toLocaleString("zh-CN",{
  timeZone:"Asia/Macau",hour12:false
 });
}

function log(msg){
 const el=document.getElementById("logs");
 el.innerHTML="["+macauString()+"] "+msg+"<br>"+el.innerHTML;
}

function reloadFrame(id,url){
 const frame=document.getElementById(id);
 frame.src=url+"?refresh="+Date.now();
}

function refreshAll(){
 if(refreshing)return;
 refreshing=true;

 reloadFrame("latestFrame",urls.latest);
 reloadFrame("historyFrame",urls.history);
 reloadFrame("zodiacFrame",urls.zodiac);

 lastRefresh=Date.now();
 document.getElementById("refreshTime").textContent=
  new Date().toLocaleTimeString("zh-CN",{hour12:false});

 log("已重新加载最新开奖、历史记录及生肖挂件。");

 setTimeout(()=>{refreshing=false;},5000);
}

function checkRefresh(){
 const t=macauParts();
 const peak=(t.hour===21&&t.minute>=30)||
            (t.hour===22&&t.minute<=30);
 const interval=peak?60000:300000;

 if(Date.now()-lastRefresh>=interval){
  refreshAll();
 }
}

function updateClock(){
 document.getElementById("clock").textContent=macauString();
}

updateClock();
setInterval(updateClock,1000);

// 打开页面立即加载
refreshAll();

// 每10秒检查是否到了下一次刷新时间
setInterval(checkRefresh,10000);

// 页面重新打开或恢复网络时刷新
document.addEventListener("visibilitychange",()=>{
 if(!document.hidden)refreshAll();
});
window.addEventListener("online",refreshAll);
</script>
</body>
</html>
