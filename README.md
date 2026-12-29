

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Bloxd Music Studio V2</title>

<style>

*{box-sizing:border-box}

body{

  background:#10131d;color:white;

  font-family:Arial,sans-serif;margin:0;

}

main{max-width:900px;margin:auto;padding:16px}

h1{color:#68b8ff}

.panel{

  background:#1c2232;border:1px solid #39445c;

  border-radius:15px;padding:16px;margin:15px 0;

}

input,select,textarea{

  width:100%;padding:12px;border-radius:8px;

  background:#101521;color:white;

  border:1px solid #46516b;font-size:16px;

}

button{

  background:#287cf5;color:white;border:0;

  padding:13px 18px;border-radius:10px;

  font-size:16px;margin:5px 0;cursor:pointer;

}

button:disabled{opacity:.4}

.green{background:#168c59}

label{display:block;margin:12px 0 6px}

.grid{

  display:grid;

  grid-template-columns:repeat(2,minmax(0,1fr));

  gap:12px;

}

textarea{height:300px;font-family:monospace;font-size:12px}

video,audio{width:100%;margin-top:10px}

progress{width:100%}

#status,#info{white-space:pre-wrap;overflow-wrap:anywhere}

small{color:#b5c2da}

@media(max-width:500px){

  .grid{grid-template-columns:1fr}

}

</style>

</head>

<body>

<main>

<h1>♫ Bloxd Music Studio V2</h1>

<p>動画・音楽 → Bloxd World Code</p>

<div class="panel">

<h2>① 動画・音楽を選択</h2>

<input type="file" id="file"

accept="video/*,audio/*,.mp4,.mov,.mp3,.wav,.m4a">

<p id="info">ファイル未選択</p>

<video id="media" controls playsinline

style="display:none"></video>

<button id="reload" disabled>音声を再読み込み</button>

</div>

<div class="panel">

<h2>② 変換設定</h2>

<div class="grid">

<div>

<label>解析間隔</label>

<select id="step">

<option value="0.05">0.05秒</option>

<option value="0.1" selected>0.1秒</option>

<option value="0.15">0.15秒</option>

<option value="0.2">0.2秒</option>

<option value="0.5">0.5秒</option>

</select>

</div>

<div>

<label>同時に鳴らす音</label>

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

<label>変換時間（秒）</label>

<input type="number" id="duration" value="10" min="0">

<small>0で動画全体</small>

</div>

<div>

<label>開始位置（秒）</label>

<input type="number" id="start" value="0" min="0">

</div>

<div>

<label>再生速度</label>

<input type="number" id="speed" value="1"

min="0.25" max="3" step="0.05">

</div>

<div>

<label>音量</label>

<input type="number" id="volume" value="0.5"

min="0.01" max="1" step="0.05">

</div>

<div>

<label>音色</label>

<input id="sound" value="beep">

<small>Bloxdで使用可能な効果音名</small>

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

<button id="convert" disabled>音楽を変換する</button>

<progress id="progress" value="0" max="100"></progress>

<p id="status">動画または音楽を選択してください。</p>

</div>

<div class="panel">

<h2>③ 生成コード</h2>

<p id="count">文字数：0</p>

<textarea id="output" spellcheck="false"

placeholder="ここにコードが生成されます"></textarea>

<button id="copy" disabled>コピー</button>

<button id="save" class="green" disabled>保存</button>

</div>

<div class="panel">

<h2>④ 簡易プレビュー</h2>

<button id="preview" disabled>▶ 試聴</button>

<button id="stop">■ 停止</button>

</div>

</main>

<script>

const $=id=>document.getElementById(id);

let ctx=null;

let buffer=null;

let selected=null;

let events=[];

let nodes=[];

let objectURL=null;

let version=0;

let previewTimer=null;

let generatedVolume=0.5;

let generatedStep=0.1;

function context(){

  if(!ctx){

    const AC=window.AudioContext||

      window.webkitAudioContext;

    if(!AC)throw Error("Web Audio非対応");

    ctx=new AC();

  }

  return ctx;

}

function stopPreview(){

  clearTimeout(previewTimer);

  for(const n of nodes){

    try{n.stop()}catch(e){}

  }

  nodes=[];

}

function reset(){

  stopPreview();

  buffer=null;

  events=[];

  $("convert").disabled=true;

  $("copy").disabled=true;

  $("save").disabled=true;

  $("preview").disabled=true;

  $("output").value="";

  $("count").textContent="文字数：0";

  $("progress").value=0;

}

async function loadFile(f){

  if(!f)return;

  const current=++version;

  reset();

  selected=f;

  $("info").textContent=

    "選択済み："+f.name+

    "\n容量："+(f.size/1024/1024).toFixed(2)+" MB";

  $("reload").disabled=false;

  if(objectURL)URL.revokeObjectURL(objectURL);

  objectURL=URL.createObjectURL(f);

  $("media").src=objectURL;

  $("media").style.display="block";

  try{

    $("status").textContent="音声を読み込み中...";

    const a=context();

    const bytes=await f.arrayBuffer();

    if(current!==version)return;

    const decoded=await new Promise((resolve,reject)=>{

      a.decodeAudioData(bytes,resolve,reject);

    });

    if(current!==version)return;

    buffer=decoded;

    $("info").textContent+=

      "\n音声時間："+buffer.duration.toFixed(2)+"秒";

    $("status").textContent="読み込み成功！変換できます。";

    $("convert").disabled=false;

  }catch(e){

    if(current!==version)return;

    $("status").textContent=

      "音声の読み込みに失敗しました。\n"+

      "ファイル形式："+(f.type||"不明")+"\n"+

      "エラー："+(e.message||String(e))+"\n\n"+

      "MP4やMOVでも、内部の音声形式によっては"+

      "Safariで解析できない場合があります。"+

      "\nMP3・WAV・M4Aの音声ファイルも試してください。";

  }

}

$("file").addEventListener("change",()=>{

  const f=$("file").files[0];

  if(f)loadFile(f);

});

$("reload").onclick=()=>loadFile(selected);

function fft(re,im){

  const n=re.length;

  for(let i=1,j=0;i<n;i++){

    let bit=n>>1;

    for(;j&bit;bit>>=1)j^=bit;

    j^=bit;

    if(i<j){

      [re[i],re[j]]=[re[j],re[i]];

      [im[i],im[j]]=[im[j],im[i]];

    }

  }

  for(let len=2;len<=n;len*=2){

    const angle=-2*Math.PI/len;

    const wr0=Math.cos(angle);

    const wi0=Math.sin(angle);

    for(let i=0;i<n;i+=len){

      let wr=1,wi=0;

      for(let j=0;j<len/2;j++){

        const u=i+j,v=u+len/2;

        const tr=re[v]*wr-im[v]*wi;

        const ti=re[v]*wi+im[v]*wr;

        re[v]=re[u]-tr;

        im[v]=im[u]-ti;

        re[u]+=tr;

        im[u]+=ti;

        const t=wr*wr0-wi*wi0;

        wi=wr*wi0+wi*wr0;

        wr=t;

      }

    }

  }

}

function getNotes(mono,sr,time,poly,threshold){

  const N=8192;

  const re=new Float64Array(N);

  const im=new Float64Array(N);

  const center=Math.floor(time*sr);

  for(let i=0;i<N;i++){

    const p=center+i-N/2;

    const w=0.5-0.5*Math.cos(2*Math.PI*i/N);

    re[i]=(mono[p]||0)*w;

  }

  fft(re,im);

  const mag=new Float64Array(N/2);

  for(let i=1;i<N/2;i++){

    mag[i]=Math.hypot(re[i],im[i]);

  }

  const peaks=[];

  const lo=Math.max(2,Math.floor(65*N/sr));

  const hi=Math.min(N/2-2,Math.ceil(2000*N/sr));

  for(let i=lo;i<=hi;i++){

    if(mag[i]>mag[i-1]&&mag[i]>=mag[i+1]){

      const a=Math.log(mag[i-1]+1e-12);

      const b=Math.log(mag[i]+1e-12);

      const c=Math.log(mag[i+1]+1e-12);

      const d=a-2*b+c;

      const delta=d?

        Math.max(-0.5,Math.min(0.5,0.5*(a-c)/d)):0;

      const freq=(i+delta)*sr/N;

      const midi=Math.round(69+12*Math.log2(freq/440));

      peaks.push({midi,amp:mag[i]});

    }

  }

  peaks.sort((a,b)=>b.amp-a.amp);

  if(!peaks.length||peaks[0].amp<0.01)return [];

  const max=peaks[0].amp;

  const result=[];

  const used=new Set();

  for(const p of peaks){

    if(p.amp<max*threshold)break;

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

    if(result.length>=poly)break;

  }

  return result;

}

$("convert").onclick=async()=>{

  if(!buffer)return;

  stopPreview();

  $("convert").disabled=true;

  $("file").disabled=true;

  $("reload").disabled=true;

  $("copy").disabled=true;

  $("save").disabled=true;

  $("preview").disabled=true;

  try{

    const step=Number($("step").value);

    const poly=Number($("poly").value);

    const start=Math.max(0,Number($("start").value)||0);

    const requested=Math.max(0,Number($("duration").value)||0);

    const duration=Math.min(

      requested>0?requested:buffer.duration,

      buffer.duration-start

    );

    if(duration<=0)throw Error("開始位置が範囲外です。");

    const speed=Math.max(.25,

      Math.min(3,Number($("speed").value)||1));

    const volume=Math.max(.01,

      Math.min(1,Number($("volume").value)||.5));

    const threshold=Number($("threshold").value);

    const sound=$("sound").value.trim()||"beep";

    const sr=buffer.sampleRate;

    const begin=Math.floor(start*sr);

    const end=Math.min(buffer.length,

      Math.ceil((start+duration)*sr));

    const mono=new Float32Array(end-begin);

    for(let ch=0;ch<buffer.numberOfChannels;ch++){

      const data=buffer.getChannelData(ch);

      for(let i=0;i<mono.length;i++){

        mono[i]+=data[begin+i]/buffer.numberOfChannels;

      }

    }

    events=[];

    const frames=Math.ceil(duration/step);

    for(let i=0;i<frames;i++){

      const notes=getNotes(

        mono,sr,i*step+step/2,poly,threshold

      );

      if(notes.length){

        events.push([

          Math.round(i*step*1000/speed),

          notes.map(n=>[

            n.midi,Math.round(n.amp*100)

          ])

        ]);

      }

      if(i%10===0){

        const pct=Math.round(i/frames*100);

        $("progress").value=pct;

        $("status").textContent="解析中... "+pct+"%";

        await new Promise(r=>setTimeout(r,0));

      }

    }

    generatedVolume=volume;

    generatedStep=step/speed;

    const total=Math.round(duration*1000/speed);

    const code=`/*

 BLOXD MUSIC STUDIO V2

*/

const MUSIC_DATA = ${JSON.stringify(events)};

const MUSIC_SOUND = ${JSON.stringify(sound)};

const MUSIC_VOLUME = ${volume};

const MUSIC_LENGTH = ${total};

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

function musicUpdate(){

  if(!musicPlaying) return;

  const elapsed = Date.now() - musicStart;

  let count = 0;

  while(

    musicIndex < MUSIC_DATA.length &&

    MUSIC_DATA[musicIndex][0] <= elapsed &&

    count < 8

  ){

    const frame = MUSIC_DATA[musicIndex++];

    count++;

    if(elapsed - frame[0] > 300) continue;

    for(const note of frame[1]){

      const rate = Math.max(0.5,

        Math.min(4,Math.pow(2,(note[0]-69)/12)));

      const vol = Math.min(1,

        MUSIC_VOLUME*note[1]/100);

      api.broadcastSound(MUSIC_SOUND,vol,rate);

    }

  }

  if(elapsed >= MUSIC_LENGTH){

    musicPlaying = false;

  }

}

function tick(){

  musicUpdate();

}

musicPlay();

`;

    $("output").value=code;

    $("count").textContent=

      "文字数："+code.length.toLocaleString()+

      "\n音符フレーム："+events.length;

    $("progress").value=100;

    $("status").textContent=

      "変換完了！\n再生時間："+(total/1000).toFixed(2)+"秒";

    $("copy").disabled=false;

    $("save").disabled=false;

    $("preview").disabled=false;

  }catch(e){

    $("status").textContent="エラー："+e.message;

  }finally{

    $("convert").disabled=!buffer;

    $("file").disabled=false;

    $("reload").disabled=false;

  }

};

$("copy").onclick=async()=>{

  try{

    await navigator.clipboard.writeText($("output").value);

    $("status").textContent="コピーしました！";

  }catch(e){

    $("output").focus();

    $("output").select();

    const ok=document.execCommand("copy");

    $("status").textContent=ok?

      "コピーしました！":"選択したコードを手動でコピーしてください。";

  }

};

$("save").onclick=()=>{

  const blob=new Blob(

    [$("output").value],{type:"text/javascript"}

  );

  const url=URL.createObjectURL(blob);

  const a=document.createElement("a");

  a.href=url;

  a.download="bloxd_music.js";

  document.body.appendChild(a);

  a.click();

  a.remove();

  setTimeout(()=>URL.revokeObjectURL(url),3000);

};

$("preview").onclick=async()=>{

  stopPreview();

  const a=context();

  await a.resume();

  const base=a.currentTime+.1;

  for(const frame of events){

    for(const note of frame[1]){

      const osc=a.createOscillator();

      const gain=a.createGain();

      const t=base+frame[0]/1000;

      const dur=Math.max(.03,generatedStep);

      osc.type="sine";

      osc.frequency.value=

        440*Math.pow(2,(note[0]-69)/12);

      gain.gain.setValueAtTime(0,t);

      gain.gain.linearRampToValueAtTime(

        generatedVolume*note[1]/100/frame[1].length,

        t+.01

      );

      gain.gain.exponentialRampToValueAtTime(

        .0001,t+dur+.03

      );

      osc.connect(gain);

      gain.connect(a.destination);

      osc.start(t);

      osc.stop(t+dur+.04);

      nodes.push(osc);

    }

  }

  const last=events.length?events[events.length-1][0]:0;

  previewTimer=setTimeout(stopPreview,last+1500);

};

$("stop").onclick=stopPreview;

</script>

</body>

</html>
