

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Bloxd Music Studio</title>

<style>

*{box-sizing:border-box}

body{

  margin:0;

  background:#10131d;

  color:#fff;

  font-family:Arial,sans-serif;

}

main{

  max-width:900px;

  margin:auto;

  padding:20px;

}

h1{color:#69baff;font-size:28px}

h2{font-size:19px}

.panel{

  background:#1c2232;

  border:1px solid #343d54;

  border-radius:15px;

  padding:18px;

  margin:16px 0;

}

label{display:block;margin:12px 0 6px}

input,select,textarea{

  width:100%;

  background:#101521;

  color:white;

  border:1px solid #414c65;

  padding:12px;

  border-radius:8px;

  font-size:16px;

}

button{

  background:#287cf5;

  color:white;

  border:none;

  border-radius:10px;

  padding:13px 18px;

  font-size:16px;

  cursor:pointer;

  margin:5px 0;

}

button:disabled{opacity:.45;cursor:default}

button:hover{filter:brightness(1.15)}

.green{background:#168c59}

.red{background:#bd4141}

.grid{

  display:grid;

  grid-template-columns:repeat(2,minmax(0,1fr));

  gap:12px;

}

textarea{

  height:350px;

  font-family:monospace;

  font-size:12px;

  resize:vertical;

}

small{color:#b1bed7}

progress{width:100%;height:20px}

audio{width:100%;margin-top:12px}

#status{white-space:pre-wrap;line-height:1.6}

@media(max-width:500px){

  .grid{grid-template-columns:1fr}

  main{padding:12px}

}

</style>

</head>

<body>

<main>

<h1>♫ Bloxd Music Studio</h1>

<p>音楽ファイル → Bloxd World Code</p>

<div class="panel">

<h2>1. 音楽を選択</h2>

<input type="file" id="file" accept="audio/*">

<audio id="audio" controls></audio>

<p id="fileInfo">ファイル未選択</p>

</div>

<div class="panel">

<h2>2. 変換設定</h2>

<div class="grid">

<div>

<label>解析間隔</label>

<select id="step">

<option value="0.05">0.05秒（高精度）</option>

<option value="0.1" selected>0.1秒</option>

<option value="0.15">0.15秒</option>

<option value="0.2">0.2秒</option>

<option value="0.25">0.25秒</option>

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

<label>変換する長さ（秒）</label>

<input type="number" id="duration" min="0" value="30">

<small>0で曲全体</small>

</div>

<div>

<label>開始位置（秒）</label>

<input type="number" id="start" min="0" value="0">

</div>

<div>

<label>再生速度</label>

<input type="number" id="speed"

min="0.25" max="3" step="0.05" value="1">

</div>

<div>

<label>音量</label>

<input type="number" id="volume"

min="0.01" max="1" step="0.05" value="0.5">

</div>

<div>

<label>音色</label>

<select id="sound">

<option value="beep">beep</option>

<option value="pickUp">pickUp</option>

<option value="levelup">levelup</option>

<option value="glass1">glass1</option>

</select>

</div>

<div>

<label>音の検出感度</label>

<select id="threshold">

<option value="0.12">高</option>

<option value="0.22" selected>普通</option>

<option value="0.35">低</option>

<option value="0.5">かなり低</option>

</select>

</div>

</div>

<button id="convert" disabled>音楽を変換する</button>

<progress id="progress" value="0" max="100"></progress>

<p id="status">音楽ファイルを選択してください。</p>

</div>

<div class="panel">

<h2>3. 生成されたコード</h2>

<p id="count">文字数：0</p>

<textarea id="output" spellcheck="false"

placeholder="ここにWorld Codeが生成されます"></textarea>

<button id="copy" disabled>コピー</button>

<button id="save" class="green" disabled>

コードを保存

</button>

</div>

<div class="panel">

<h2>4. 変換データの試聴</h2>

<small>ブラウザでは簡易シンセサイザーで試聴します。Bloxdの音色とは異なります。</small>

<br>

<button id="preview" disabled>▶ 試聴</button>

<button id="stop" class="red">■ 停止</button>

</div>

</main>

<script>

const $=id=>document.getElementById(id);

let buffer=null;

let ctx=null;

let events=[];

let previewNodes=[];

let previewTimer=null;

let generatedSpeed=1;

let generatedVolume=0.5;

function audioContext(){

  if(!ctx){

    ctx=new (window.AudioContext||

      window.webkitAudioContext)();

  }

  return ctx;

}

function stopPreview(){

  clearTimeout(previewTimer);

  for(const n of previewNodes){

    try{n.stop()}catch(e){}

  }

  previewNodes=[];

}

$("file").onchange=async()=>{

  stopPreview();

  buffer=null;

  events=[];

  $("convert").disabled=true;

  $("preview").disabled=true;

  $("copy").disabled=true;

  $("save").disabled=true;

  $("output").value="";

  $("count").textContent="文字数：0";

  const f=$("file").files[0];

  if(!f)return;

  try{

    $("status").textContent="音楽を読み込み中...";

    const a=audioContext();

    buffer=await a.decodeAudioData(

      await f.arrayBuffer()

    );

    $("audio").src=URL.createObjectURL(f);

    $("fileInfo").textContent=

      f.name+" / "+buffer.duration.toFixed(2)+"秒";

    $("convert").disabled=false;

    $("status").textContent="変換できます。";

  }catch(e){

    $("status").textContent=

      "読み込み失敗："+e.message;

  }

};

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

      const delta=d?Math.max(-0.5,

        Math.min(0.5,0.5*(a-c)/d)):0;

      const freq=(i+delta)*sr/N;

      const midi=Math.round(

        69+12*Math.log2(freq/440)

      );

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

    // 倍音と思われる音を一部除外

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

  $("preview").disabled=true;

  $("copy").disabled=true;

  $("save").disabled=true;

  try{

    const step=Number($("step").value);

    const poly=Number($("poly").value);

    const start=Math.max(0,Number($("start").value));

    const requested=Number($("duration").value);

    const duration=Math.min(

      requested>0?requested:buffer.duration,

      buffer.duration-start

    );

    const speed=Math.max(.25,

      Math.min(3,Number($("speed").value)||1));

    const volume=Math.max(.01,

      Math.min(1,Number($("volume").value)||.5));

    const threshold=Number($("threshold").value);

    const sound=$("sound").value;

    if(duration<=0)throw Error("開始位置が曲の長さを超えています。");

    const sr=buffer.sampleRate;

    const mono=new Float32Array(buffer.length);

    for(let ch=0;ch<buffer.numberOfChannels;ch++){

      const data=buffer.getChannelData(ch);

      for(let i=0;i<data.length;i++){

        mono[i]+=data[i]/buffer.numberOfChannels;

      }

    }

    events=[];

    const frames=Math.ceil(duration/step);

    for(let i=0;i<frames;i++){

      const t=start+i*step;

      const notes=getNotes(

        mono,sr,t+step/2,poly,threshold

      );

      if(notes.length){

        events.push([

          Math.round(i*step*1000/speed),

          notes.map(n=>[

            n.midi,

            Math.round(n.amp*100)

          ])

        ]);

      }

      if(i%20===0){

        const pct=Math.round(i/frames*100);

        $("progress").value=pct;

        $("status").textContent=

          "解析中... "+pct+"%";

        await new Promise(r=>setTimeout(r,0));

      }

    }

    generatedSpeed=speed;

    generatedVolume=volume;

    const total=Math.round(duration*1000/speed);

    const code=`/*

 BLOXD MUSIC STUDIO

 World Code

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

    const frame = MUSIC_DATA[musicIndex];

    musicIndex++;

    count++;

    if(elapsed - frame[0] > 300) continue;

    for(const note of frame[1]){

      let rate = Math.pow(2,(note[0]-69)/12);

      rate = Math.max(0.5,Math.min(4,rate));

      const vol = Math.min(1,

        MUSIC_VOLUME * note[1]/100

      );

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

// 自動再生

musicPlay();

`;

    $("output").value=code;

    $("count").textContent=

      "文字数："+code.length.toLocaleString()+

      " / 音符フレーム："+events.length.toLocaleString();

    $("progress").value=100;

    $("status").textContent=

      "変換完了！\n再生時間："+(total/1000).toFixed(2)+

      "秒\n生成フレーム数："+events.length;

    $("copy").disabled=false;

    $("save").disabled=false;

    $("preview").disabled=false;

  }catch(e){

    $("status").textContent="エラー："+e.message;

  }finally{

    $("convert").disabled=false;

  }

};

$("copy").onclick=async()=>{

  try{

    await navigator.clipboard.writeText(

      $("output").value

    );

    $("status").textContent="コピーしました！";

  }catch(e){

    $("output").focus();

    $("output").select();

    document.execCommand("copy");

    $("status").textContent=

      "コードを選択しました。コピーを確認してください。";

  }

};

$("save").onclick=()=>{

  const blob=new Blob(

    [$("output").value],

    {type:"text/javascript"}

  );

  const url=URL.createObjectURL(blob);

  const a=document.createElement("a");

  a.href=url;

  a.download="bloxd_music.js";

  a.click();

  setTimeout(()=>URL.revokeObjectURL(url),1000);

};

$("preview").onclick=async()=>{

  stopPreview();

  const a=audioContext();

  await a.resume();

  if(!events.length)return;

  const base=a.currentTime+.1;

  const end=events[events.length-1][0];

  for(const frame of events){

    for(const note of frame[1]){

      const osc=a.createOscillator();

      const gain=a.createGain();

      const t=base+frame[0]/1000;

      const dur=Math.max(.03,

        Number($("step").value)/generatedSpeed);

      osc.type="sine";

      osc.frequency.value=

        440*Math.pow(2,(note[0]-69)/12);

      gain.gain.setValueAtTime(0,t);

      gain.gain.linearRampToValueAtTime(

        generatedVolume*note[1]/100/

        Math.max(1,frame[1].length),t+.01

      );

      gain.gain.exponentialRampToValueAtTime(

        .0001,t+dur+.03

      );

      osc.connect(gain);

      gain.connect(a.destination);

      osc.start(t);

      osc.stop(t+dur+.04);

      previewNodes.push(osc);

    }

  }

  previewTimer=setTimeout(

    stopPreview,end+1500

  );

};

$("stop").onclick=stopPreview;

</script>

</body>

</html>
