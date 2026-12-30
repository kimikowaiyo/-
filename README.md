

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Bloxd Music Studio V3</title>

<style>

*{box-sizing:border-box}

body{

 margin:0;background:#10131d;color:white;

 font-family:Arial,sans-serif

}

main{max-width:900px;margin:auto;padding:16px}

h1{color:#69baff}

.panel{

 background:#1c2232;border:1px solid #39445c;

 border-radius:15px;padding:16px;margin:15px 0

}

input,select,textarea{

 width:100%;padding:12px;border-radius:8px;

 background:#101521;color:white;

 border:1px solid #46516b;font-size:16px

}

button{

 background:#287cf5;color:white;border:0;

 padding:14px 18px;border-radius:10px;

 font-size:16px;margin:5px 0;cursor:pointer

}

button:disabled{opacity:.4}

.green{background:#168c59}

.red{background:#bd4141}

label{display:block;margin:12px 0 6px}

.grid{

 display:grid;

 grid-template-columns:repeat(2,minmax(0,1fr));

 gap:12px

}

textarea{height:300px;font-family:monospace;font-size:12px}

video{width:100%;max-height:300px;margin-top:10px}

progress{width:100%;height:22px}

#status,#info{white-space:pre-wrap;overflow-wrap:anywhere}

small{color:#b5c2da}

@media(max-width:500px){

 .grid{grid-template-columns:1fr}

}

</style>

</head>

<body>

<main>

<h1>♫ Bloxd Music Studio V3</h1>

<p>動画の音声をリアルタイムで解析</p>

<div class="panel">

<h2>① 動画を選択</h2>

<input type="file" id="file"

accept="video/*,audio/*,.mp4,.mov,.mp3,.wav,.m4a">

<p id="info">ファイル未選択</p>

<video id="media" playsinline

webkit-playsinline preload="metadata"

controls style="display:none"></video>

</div>

<div class="panel">

<h2>② 解析設定</h2>

<div class="grid">

<div>

<label>解析間隔</label>

<select id="step">

<option value="50">0.05秒</option>

<option value="100" selected>0.1秒</option>

<option value="150">0.15秒</option>

<option value="200">0.2秒</option>

<option value="500">0.5秒</option>

</select>

</div>

<div>

<label>同時音数</label>

<select id="poly">

<option value="1">1音</option>

<option value="2">2音</option>

<option value="3" selected>3音</option>

<option value="4">4音</option>

<option value="5">5音</option>

<option value="6">6音</option>

</select>

</div>

<div>

<label>解析時間（秒）</label>

<input id="duration" type="number"

min="0" value="0">

<small>0で動画全体</small>

</div>

<div>

<label>開始位置（秒）</label>

<input id="start" type="number"

min="0" value="0">

</div>

<div>

<label>再生速度</label>

<input id="speed" type="number"

min="0.25" max="3" step="0.05" value="1">

</div>

<div>

<label>音量</label>

<input id="volume" type="number"

min="0.01" max="1" step="0.05" value="0.5">

</div>

<div>

<label>効果音名</label>

<input id="sound" value="beep">

</div>

<div>

<label>検出感度</label>

<select id="threshold">

<option value="0.12">高</option>

<option value="0.22" selected>普通</option>

<option value="0.4">低</option>

</select>

</div>

</div>

</div>

<div class="panel">

<h2>③ 音声を解析</h2>

<button id="analyze" disabled>

▶ 再生して解析開始

</button>

<button id="cancel" class="red" disabled>

■ 解析を中止

</button>

<progress id="progress" value="0" max="100"></progress>

<p id="percent">0%</p>

<p id="status">動画を選択してください。</p>

</div>

<div class="panel">

<h2>④ Bloxd用コード</h2>

<p id="count">文字数：0</p>

<textarea id="output" spellcheck="false"

placeholder="解析完了後にコードが生成されます"></textarea>

<button id="copy" disabled>コピー</button>

<button id="save" class="green" disabled>保存</button>

</div>

</main>

<script>

const $=id=>document.getElementById(id);

const media=$("media");

let ctx=null;

let source=null;

let analyser=null;

let silent=null;

let url=null;

let running=false;

let timer=null;

let watchdog=null;

let events=[];

let config=null;

let lastTime=-1;

let endTime=0;

let lastAdvance=0;

let ready=false;

function status(s){

 $("status").textContent=s;

}

function clearOutput(){

 $("output").value="";

 $("count").textContent="文字数：0";

 $("copy").disabled=true;

 $("save").disabled=true;

}

function setupAudio(){

 if(!ctx){

  const AC=window.AudioContext||

   window.webkitAudioContext;

  if(!AC)throw Error("Web Audio非対応");

  ctx=new AC();

  source=ctx.createMediaElementSource(media);

  analyser=ctx.createAnalyser();

  analyser.fftSize=8192;

  analyser.smoothingTimeConstant=0.15;

  silent=ctx.createGain();

  silent.gain.value=0;

  source.connect(analyser);

  analyser.connect(ctx.destination);

  analyser.connect(silent);

  silent.connect(ctx.destination);

 }

}

function stopTimers(){

 clearInterval(timer);

 clearInterval(watchdog);

 timer=null;

 watchdog=null;

}

function setRunning(value){

 running=value;

 $("file").disabled=value;

 $("analyze").disabled=value||!ready;

 $("cancel").disabled=!value;

 for(const id of [

  "step","poly","duration","start",

  "speed","volume","sound","threshold"

 ]){

  $(id).disabled=value;

 }

}

function cancelAnalysis(){

 running=false;

 stopTimers();

 media.pause();

 events=[];

 setRunning(false);

 $("progress").value=0;

 $("percent").textContent="0%";

 clearOutput();

 status("解析を中止しました。");

}

$("file").addEventListener("change",()=>{

 const f=$("file").files[0];

 if(!f)return;

 running=false;

 stopTimers();

 media.pause();

 ready=false;

 events=[];

 clearOutput();

 setRunning(false);

 if(url)URL.revokeObjectURL(url);

 $("info").textContent=

  "選択済み："+f.name+

  "\n容量："+(f.size/1048576).toFixed(2)+" MB";

 $("progress").value=0;

 $("percent").textContent="0%";

 status("動画の情報を読み込み中...");

 url=URL.createObjectURL(f);

 media.src=url;

 media.style.display="block";

 media.load();

});

media.addEventListener("loadedmetadata",()=>{

 if(!Number.isFinite(media.duration)||

 media.duration<=0){

  status("動画の長さを取得できませんでした。");

  return;

 }

 ready=true;

 setRunning(false);

 $("info").textContent+=

  "\n長さ："+media.duration.toFixed(2)+"秒";

 status("準備完了！解析開始ボタンを押してください。");

});

media.addEventListener("error",()=>{

 if(running){

  running=false;

  stopTimers();

 }

 ready=false;

 setRunning(false);

 status(

  "動画を読み込めませんでした。\n"+

  "エラー番号："+(media.error?

  media.error.code:"不明")+

  "\n別の動画でも試してください。"

 );

});

function getNotes(){

 const bins=analyser.frequencyBinCount;

 const spectrum=new Float32Array(bins);

 analyser.getFloatFrequencyData(spectrum);

 const sr=ctx.sampleRate;

 const N=analyser.fftSize;

 const peaks=[];

 const low=Math.max(2,Math.floor(65*N/sr));

 const high=Math.min(bins-2,Math.ceil(2000*N/sr));

 for(let i=low;i<=high;i++){

  const b=spectrum[i];

  if(!Number.isFinite(b)||b<-85)continue;

  if(b>spectrum[i-1]&&b>=spectrum[i+1]){

   const a=spectrum[i-1];

   const c=spectrum[i+1];

   const d=a-2*b+c;

   let delta=0;

   if(Number.isFinite(d)&&d!==0){

    delta=Math.max(-0.5,

     Math.min(0.5,0.5*(a-c)/d));

   }

   const freq=(i+delta)*sr/N;

   const midi=Math.round(

    69+12*Math.log2(freq/440)

   );

   peaks.push({

    midi,

    amp:Math.pow(10,b/20)

   });

  }

 }

 peaks.sort((a,b)=>b.amp-a.amp);

 if(!peaks.length)return [];

 const max=peaks[0].amp;

 const result=[];

 const used=new Set();

 for(const p of peaks){

  if(p.amp<max*config.threshold)break;

  if(used.has(p.midi))continue;

  let harmonic=false;

  for(const q of result){

   const diff=p.midi-q.midi;

   if([12,19,24,28,31].includes(diff)

    &&p.amp<q.amp*0.65){

    harmonic=true;

    break;

   }

  }

  if(harmonic)continue;

  used.add(p.midi);

  result.push({

   midi:p.midi,

   amp:p.amp/max

  });

  if(result.length>=config.poly)break;

 }

 return result;

}

function analyzeFrame(){

 if(!running||media.seeking||media.paused)return;

 const t=media.currentTime;

 if(t>lastTime+0.001){

  lastAdvance=Date.now();

 }

 if(t>=endTime){

  finish();

  return;

 }

 const elapsed=t-config.start;

 const frame=Math.floor(

  elapsed*1000/config.step

 );

 const pct=Math.min(100,Math.max(0,

  elapsed/(endTime-config.start)*100

 ));

 $("progress").value=pct;

 $("percent").textContent=pct.toFixed(1)+"%";

 status(

  "解析中... "+elapsed.toFixed(1)+

  " / "+(endTime-config.start).toFixed(1)+

  "秒\n検出フレーム："+events.length

 );

 if(frame<=lastTimeFrame)return;

 lastTimeFrame=frame;

 lastTime=t;

 const notes=getNotes();

 if(notes.length){

  events.push([

   Math.round(frame*config.step/config.speed),

   notes.map(n=>[

    n.midi,Math.round(n.amp*100)

   ])

  ]);

 }

}

let lastTimeFrame=-1;

function finish(){

 if(!running)return;

 running=false;

 stopTimers();

 media.pause();

 setRunning(false);

 $("progress").value=100;

 $("percent").textContent="100%";

 if(!events.length){

  status(

   "音程を検出できませんでした。\n"+

   "動画に音声があるか確認してください。"

  );

  return;

 }

 const length=Math.round(

  (endTime-config.start)*1000/config.speed

 );

 const code=`/*

 BLOXD MUSIC STUDIO V3

*/

const MUSIC_DATA = ${JSON.stringify(events)};

const MUSIC_SOUND = ${JSON.stringify(config.sound)};

const MUSIC_VOLUME = ${config.volume};

const MUSIC_LENGTH = ${length};

let musicPlaying = false;

let musicStart = 0;

let musicIndex = 0;

function musicPlay(){

 musicIndex = 0;

 musicStart = Date.now();

 musicPlaying = true;

}

function musicStop(){

 musicPlaying = false;

 musicIndex = 0;

}

function tick(){

 if(!musicPlaying)return;

 const elapsed = Date.now()-musicStart;

 let count = 0;

 while(

  musicIndex<MUSIC_DATA.length &&

  MUSIC_DATA[musicIndex][0]<=elapsed &&

  count<8

 ){

  const frame=MUSIC_DATA[musicIndex++];

  count++;

  if(elapsed-frame[0]>300)continue;

  for(const note of frame[1]){

   const rate=Math.max(0.5,

    Math.min(4,Math.pow(2,(note[0]-69)/12))

   );

   const vol=Math.min(1,

    MUSIC_VOLUME*note[1]/100

   );

   api.broadcastSound(MUSIC_SOUND,vol,rate);

  }

 }

 if(elapsed>=MUSIC_LENGTH){

  musicPlaying=false;

 }

}

musicPlay();

`;

 $("output").value=code;

 $("count").textContent=

  "文字数："+code.length.toLocaleString()+

  "\nフレーム数："+events.length;

 $("copy").disabled=false;

 $("save").disabled=false;

 status(

  "変換完了！\n再生時間："+(length/1000).toFixed(2)+

  "秒\nコードをコピーできます。"

 );

}

$("analyze").onclick=async()=>{

 if(!ready||running)return;

 clearOutput();

 events=[];

 lastTime=-1;

 lastTimeFrame=-1;

 const start=Math.max(0,Number($("start").value)||0);

 const duration=Math.max(0,Number($("duration").value)||0);

 if(start>=media.duration){

  status("開始位置が動画の長さを超えています。");

  return;

 }

 config={

  start,

  step:Number($("step").value),

  poly:Number($("poly").value),

  speed:Math.max(.25,Math.min(3,

   Number($("speed").value)||1)),

  volume:Math.max(.01,Math.min(1,

   Number($("volume").value)||.5)),

  threshold:Number($("threshold").value),

  sound:$("sound").value.trim()||"beep"

 };

 endTime=duration>0?

  Math.min(media.duration,start+duration):

  media.duration;

 try{

  setupAudio();

  await ctx.resume();

  media.pause();

  media.currentTime=start;

  media.playbackRate=1;

  media.muted=false;

  media.volume=1;

  running=true;

  setRunning(true);

  lastAdvance=Date.now();

  $("progress").value=0;

  $("percent").textContent="0%";

  status("動画を再生しています...");

  await media.play();

  if(!running)return;

  timer=setInterval(()=>{

   try{

    analyzeFrame();

   }catch(e){

    cancelAnalysis();

    status("解析エラー："+e.message);

   }

  },config.step);

  watchdog=setInterval(()=>{

   if(!running)return;

   if(media.ended){

    finish();

    return;

   }

   if(Date.now()-lastAdvance>15000){

    cancelAnalysis();

    status(

     "再生が15秒以上停止したため中断しました。\n"+

     "動画を確認して、もう一度試してください。"

    );

   }

  },1000);

 }catch(e){

  running=false;

  stopTimers();

  media.pause();

  setRunning(false);

  status(

   "再生・解析に失敗しました。\n"+

   (e.message||String(e))+

   "\nSafariで動画を直接再生できるか確認してください。"

  );

 }

};

media.addEventListener("ended",()=>{

 if(running)finish();

});

$("cancel").onclick=cancelAnalysis;

$("copy").onclick=async()=>{

 const code=$("output").value;

 try{

  await navigator.clipboard.writeText(code);

  status("コードをコピーしました！");

 }catch(e){

  $("output").focus();

  $("output").select();

  let ok=false;

  try{ok=document.execCommand("copy")}catch(err){}

  status(ok?"コピーしました！":

   "コード欄を長押ししてコピーしてください。");

 }

};

$("save").onclick=()=>{

 const blob=new Blob(

  [$("output").value],

  {type:"text/javascript"}

 );

 const link=document.createElement("a");

 const fileURL=URL.createObjectURL(blob);

 link.href=fileURL;

 link.download="bloxd_music_v3.js";

 document.body.appendChild(link);

 link.click();

 link.remove();

 setTimeout(()=>URL.revokeObjectURL(fileURL),5000);

};

</script>

</body>

</html>
