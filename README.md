<!doctype html>

<html lang="ja">

<head>

<meta charset="utf-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Music Player</title>

<style>

*{box-sizing:border-box}

:root{color-scheme:dark}

body{

 margin:0;

 padding:16px;

 background:#10141c;

 color:#f1f5f9;

 font:16px system-ui,sans-serif

}

main{max-width:720px;margin:auto}

h1{font-size:24px}

section{

 background:#1b2330;

 border:1px solid #344155;

 border-radius:16px;

 padding:18px;

 margin:14px 0

}

button,input{font:inherit}

button,.file-label{

 border:0;

 border-radius:10px;

 padding:12px;

 background:#293548;

 color:white;

 cursor:pointer

}

button:disabled{opacity:.45;cursor:default}

.file-label{

 display:block;

 text-align:center;

 background:#2563eb;

 font-weight:bold

}

input[type=file]{width:100%;margin-top:10px}

input[type=range]{width:100%;accent-color:#60a5fa}

#cover{

 display:grid;

 place-items:center;

 width:100%;

 aspect-ratio:16/9;

 border-radius:12px;

 background:linear-gradient(135deg,#1e40af,#7c3aed);

 font-size:64px

}

#title{font-size:21px;overflow-wrap:anywhere;margin:14px 0 4px}

.muted{color:#aab7c8;font-size:14px}

.row{

 display:flex;

 align-items:center;

 gap:10px

}

.controls{

 display:flex;

 justify-content:center;

 gap:10px;

 margin:16px 0

}

.controls button{flex:1}

#play{background:#2563eb}

#repeat.active{background:#2563eb}

#list{list-style:none;padding:0;margin:0}

#list li{

 display:flex;

 align-items:center;

 gap:8px;

 border-bottom:1px solid #344155;

 padding:6px 0

}

.track{

 flex:1;

 min-width:0;

 text-align:left;

 overflow-wrap:anywhere

}

.track.active{background:#1e40af}

#status{min-height:1.5em}

</style>

</head>

<body>

<main>

<h1>Music Player</h1>

<section>

<label class="file-label" for="files">＋ 音楽ファイルを追加</label>

<input id="files" type="file" accept="audio/*,.mp3,.m4a,.wav,.ogg,.flac" multiple>

<p class="muted">MP3・M4A・WAVなどに対応。再生できる形式はブラウザによって異なります。</p>

</section>

<section>

<div id="cover">♫</div>

<h2 id="title">曲を選んでください</h2>

<div id="artist" class="muted">再生停止中</div>

<input id="seek" type="range" min="0" max="100" value="0"

 aria-label="再生位置" disabled>

<div class="row muted">

<span id="current">0:00</span>

<span style="flex:1"></span>

<span id="duration">0:00</span>

</div>

<div class="controls">

<button id="prev" disabled>⏮ 前へ</button>

<button id="play" disabled>▶ 再生</button>

<button id="next" disabled>次へ ⏭</button>

</div>

<div class="row">

<button id="repeat" aria-pressed="false">リピート：OFF</button>

</div>

<label for="volume">音量 <span id="volText">80%</span></label>

<input id="volume" type="range" min="0" max="100" value="80">

<p id="status" class="muted" aria-live="polite"></p>

<audio id="audio" preload="metadata"></audio>

</section>

<section>

<div class="row">

<h2 style="flex:1">プレイリスト</h2>

<button id="clear">全曲削除</button>

</div>

<p id="empty" class="muted">まだ曲がありません。</p>

<ul id="list"></ul>

</section>

</main>

<script>

const $=id=>document.getElementById(id);

const audio=$("audio");

let tracks=[];

let index=-1;

let repeat=false;

audio.volume=0.8;

function formatTime(s){

 if(!Number.isFinite(s)||s<0)return "0:00";

 s=Math.floor(s);

 return Math.floor(s/60)+":"+String(s%60).padStart(2,"0");

}

function renderList(){

 $("list").replaceChildren();

 $("empty").hidden=tracks.length>0;

 tracks.forEach((track,i)=>{

  const li=document.createElement("li");

  const btn=document.createElement("button");

  btn.className="track"+(i===index?" active":"");

  btn.textContent=(i+1)+". "+track.name;

  btn.onclick=()=>selectTrack(i,true);

  const remove=document.createElement("button");

  remove.textContent="×";

  remove.setAttribute("aria-label",track.name+"を削除");

  remove.onclick=()=>removeTrack(i);

  li.append(btn,remove);

  $("list").append(li);

 });

 const available=tracks.length>0;

 $("play").disabled=!available;

 $("prev").disabled=!available;

 $("next").disabled=!available;

 $("clear").disabled=!available;

}

function updatePlayButton(){

 $("play").textContent=audio.paused?"▶ 再生":"⏸ 一時停止";

 $("artist").textContent=audio.paused?"一時停止中":"再生中";

}

async function playAudio(){

 try{

  await audio.play();

  $("status").textContent="";

 }catch(e){

  $("status").textContent="再生できませんでした。再生ボタンを押すか、別の形式を試してください。";

 }

}

function selectTrack(i,autoplay){

 if(i<0||i>=tracks.length)return;

 index=i;

 audio.src=tracks[i].url;

 $("title").textContent=tracks[i].name;

 $("current").textContent="0:00";

 $("duration").textContent="0:00";

 $("seek").value=0;

 $("seek").disabled=true;

 $("status").textContent="";

 renderList();

 updatePlayButton();

 if(autoplay)playAudio();

}

function removeTrack(i){

 const wasPlaying=!audio.paused;

 const current=index===i;

 const removed=tracks[i];

 if(current){

  audio.pause();

  audio.removeAttribute("src");

  audio.load();

 }

 tracks.splice(i,1);

 URL.revokeObjectURL(removed.url);

 if(!tracks.length){

  index=-1;

  $("title").textContent="曲を選んでください";

  $("artist").textContent="再生停止中";

  $("seek").value=0;

  $("seek").disabled=true;

  $("current").textContent="0:00";

  $("duration").textContent="0:00";

 }else if(current){

  selectTrack(Math.min(i,tracks.length-1),wasPlaying);

 }else if(i<index){

  index--;

 }

 renderList();

}

$("files").onchange=()=>{

 const files=Array.from($("files").files);

 const wasEmpty=tracks.length===0;

 for(const file of files){

  tracks.push({

   name:file.name.replace(/\.[^.]+$/,""),

   url:URL.createObjectURL(file)

  });

 }

 $("files").value="";

 if(wasEmpty&&tracks.length)selectTrack(0,false);

 renderList();

};

$("play").onclick=()=>{

 if(index<0)return;

 if(audio.paused)playAudio();

 else audio.pause();

};

$("next").onclick=()=>{

 if(tracks.length)selectTrack((index+1)%tracks.length,true);

};

$("prev").onclick=()=>{

 if(!tracks.length)return;

 if(audio.currentTime>3){

  audio.currentTime=0;

 }else{

  selectTrack((index-1+tracks.length)%tracks.length,true);

 }

};

$("repeat").onclick=()=>{

 repeat=!repeat;

 audio.loop=repeat;

 $("repeat").textContent="リピート："+(repeat?"ON":"OFF");

 $("repeat").classList.toggle("active",repeat);

 $("repeat").setAttribute("aria-pressed",String(repeat));

};

$("volume").oninput=()=>{

 audio.volume=Number($("volume").value)/100;

 $("volText").textContent=$("volume").value+"%";

};

$("seek").oninput=()=>{

 if(Number.isFinite(audio.duration)){

  audio.currentTime=Number($("seek").value);

 }

};

audio.onloadedmetadata=()=>{

 if(Number.isFinite(audio.duration)){

  $("seek").max=audio.duration;

  $("seek").disabled=false;

  $("duration").textContent=formatTime(audio.duration);

 }

};

audio.ontimeupdate=()=>{

 $("seek").value=audio.currentTime;

 $("current").textContent=formatTime(audio.currentTime);

};

audio.onplay=updatePlayButton;

audio.onpause=updatePlayButton;

audio.onended=()=>{

 if(repeat)return;

 if(index+1<tracks.length){

  selectTrack(index+1,true);

 }else{

  $("artist").textContent="再生終了";

  $("play").textContent="▶ 再生";

 }

};

audio.onerror=()=>{

 $("status").textContent="この音声ファイルを読み込めませんでした。";

};

$("clear").onclick=()=>{

 audio.pause();

 audio.removeAttribute("src");

 audio.load();

 tracks.forEach(t=>URL.revokeObjectURL(t.url));

 tracks=[];

 index=-1;

 $("title").textContent="曲を選んでください";

 $("artist").textContent="再生停止中";

 $("current").textContent="0:00";

 $("duration").textContent="0:00";

 $("seek").value=0;

 $("seek").disabled=true;

 $("status").textContent="";

 renderList();

};

renderList();

</script>

</body>

</html>
