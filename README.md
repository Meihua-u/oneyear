<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>一周年 · 我们的星空纪念册</title>
<style>
  @import url('https://miaoda.feishu.cn/fonts/css2?family=Noto+Serif+SC:wght@400;600;700&family=Noto+Sans+SC:wght@300;400;500;700&display=swap');

  * { margin:0; padding:0; box-sizing:border-box; }

  :root{
    --ink: #eef1ff;
    --dim: rgba(238,241,255,.55);
  }

  html, body {
    height:100%; width:100%;
    overflow:hidden;
    background:#04030d;
    color:var(--ink);
    font-family:'Noto Sans SC', -apple-system, 'PingFang SC', 'Microsoft YaHei', sans-serif;
    -webkit-font-smoothing:antialiased;
  }

  /* ===== 背景：星云 ===== */
  .sky{ position:fixed; inset:0; z-index:0; overflow:hidden; background:
      radial-gradient(120% 90% at 50% 0%, #14123a 0%, #0a0820 45%, #04030d 100%); }
  .blob{ position:absolute; border-radius:50%; filter:blur(70px); opacity:.5; }
  .b1{ width:46vw; height:46vw; left:-12vw; top:-14vw; background:#3b2d7a; }
  .b2{ width:40vw; height:40vw; right:-10vw; top:18vh; background:#123a63; opacity:.42; }
  .b3{ width:52vw; height:34vw; left:18vw; bottom:-18vw; background:#4a1f52; opacity:.34; }

  /* 小白点星空（装饰，不可点） */
  .dust{ position:absolute; width:2px; height:2px; border-radius:50%; background:#fff; opacity:.6; }

  /* ===== 标题 ===== */
  header{
    position:fixed; top:0; left:0; right:0; z-index:30;
    padding:22px 24px 0; text-align:center; pointer-events:none;
  }
  .kicker{
    display:inline-block; font-size:11px; letter-spacing:.42em; color:rgba(238,241,255,.45);
    text-transform:uppercase; margin-bottom:8px;
  }
  h1{
    font-family:'Noto Serif SC', serif; font-weight:600;
    font-size:clamp(20px, 2.6vw, 34px); letter-spacing:.12em; line-height:1.3;
    background:linear-gradient(92deg,#ffd0e0,#ffe6b0,#c6f5d8,#bcd8ff,#e2c6ff);
    -webkit-background-clip:text; background-clip:text; color:transparent;
    text-shadow:0 0 34px rgba(190,170,255,.35);
  }
  header p{ margin-top:8px; font-size:12px; color:var(--dim); letter-spacing:.08em; }

  /* ===== 彩虹时间轴 ===== */
  .rail-scroll{
    position:fixed; left:0; right:0; top:0; bottom:0; z-index:10;
    overflow-x:auto; overflow-y:hidden;
    scrollbar-width:none; cursor:grab;
  }
  .rail-scroll::-webkit-scrollbar{ display:none; }
  .rail-scroll.dragging{ cursor:grabbing; }
  .rail{ position:relative; height:100%; width:2600px; }

  /* 彩虹本体 */
  .rainbow{
    position:absolute; left:0; right:0; top:50%; transform:translateY(-50%);
    height:18px; border-radius:99px;
    background-image:repeating-linear-gradient(90deg,
      #ff5e7a 0px, #ff9a4d 100px, #ffd93d 200px, #5ee6a8 300px,
      #4dd7ff 400px, #7b8cff 500px, #c86bff 600px, #ff5e7a 700px);
    background-size:700px 100%;
    animation:flow 6s linear infinite;
    box-shadow:0 0 26px rgba(255,255,255,.22), inset 0 0 12px rgba(255,255,255,.4);
  }
  .rainbow-glow{
    position:absolute; left:-1%; right:-1%; top:50%; transform:translateY(-50%);
    height:56px; border-radius:99px; filter:blur(28px); opacity:.5;
    background-image:repeating-linear-gradient(90deg,
      #ff5e7a 0px, #ff9a4d 100px, #ffd93d 200px, #5ee6a8 300px,
      #4dd7ff 400px, #7b8cff 500px, #c86bff 600px, #ff5e7a 700px);
    background-size:700px 100%;
    animation:flow 6s linear infinite;
  }
  @keyframes flow{
    from{ background-position:0px 0; }
    to{ background-position:700px 0; }
  }

  /* 节点 */
  .node{
    position:absolute; width:168px; transform:translateX(-50%);
    display:flex; flex-direction:column; align-items:center;
  }
  .node.up{ bottom:calc(50% + 12px); }
  .node.down{ top:calc(50% + 12px); flex-direction:column-reverse; }

  .stem{ width:1px; background:linear-gradient(to bottom, rgba(255,255,255,.55), rgba(255,255,255,.15)); }
  .node.up .stem{ height:22px; }
  .node.down .stem{ height:22px; background:linear-gradient(to top, rgba(255,255,255,.55), rgba(255,255,255,.15)); }
  .dot{
    width:9px; height:9px; border-radius:50%; background:#fff;
    box-shadow:0 0 10px 3px rgba(255,255,255,.65), 0 0 22px 8px rgba(150,190,255,.35);
    margin-bottom:-4px;
  }
  .node.down .dot{ margin-bottom:0; margin-top:-4px; }
  .node.up .dot{ margin-bottom:-4px; }

  .card{
    width:168px; padding:9px 9px 11px; border-radius:16px;
    background:linear-gradient(180deg, rgba(38,34,74,.72), rgba(20,18,42,.82));
    border:1px solid rgba(180,180,255,.16);
    box-shadow:0 14px 40px rgba(0,0,0,.45), inset 0 1px 0 rgba(255,255,255,.08);
    backdrop-filter:blur(10px); -webkit-backdrop-filter:blur(10px);
    transition:transform .35s cubic-bezier(.2,.8,.3,1), box-shadow .35s, border-color .35s;
  }
  .node:hover .card{
    transform:translateY(-6px);
    border-color:rgba(200,190,255,.42);
    box-shadow:0 22px 54px rgba(120,110,255,.32), inset 0 1px 0 rgba(255,255,255,.14);
  }
  .card img{
    width:100%; height:86px; object-fit:cover; border-radius:11px; display:block;
    filter:saturate(1.05);
  }
  .date{
    display:block; margin:9px 0 3px; font-size:10px; letter-spacing:.14em;
    background:linear-gradient(90deg,#ffd0e0,#bcd8ff);
    -webkit-background-clip:text; background-clip:text; color:transparent;
    font-weight:500;
  }
  .ttl{ font-size:13px; font-weight:500; line-height:1.45; color:#f2f0ff; }
  .desc{ margin-top:4px; font-size:11px; line-height:1.6; color:rgba(238,241,255,.52); }

  /* ===== 粉丝星星 ===== */
  .fan{
    position:fixed; z-index:20; width:14px; height:14px; margin:-7px 0 0 -7px;
    cursor:pointer; border:none; background:none; padding:0;
  }
  .fan .core{
    position:absolute; inset:0; border-radius:50%;
    background:radial-gradient(circle, #fff 0%, #fdfbff 35%, rgba(190,205,255,.55) 62%, rgba(150,170,255,0) 72%);
    animation:breathe 3.4s ease-in-out infinite;
  }
  .fan .cross{ position:absolute; left:50%; top:50%; width:26px; height:1px; transform:translate(-50%,-50%);
    background:linear-gradient(90deg, transparent, rgba(255,255,255,.75), transparent); opacity:.65; }
  .fan .cross.v{ transform:translate(-50%,-50%) rotate(90deg); }
  .fan .halo{
    position:absolute; left:50%; top:50%; width:34px; height:34px; margin:-17px 0 0 -17px;
    border-radius:50%; background:radial-gradient(circle, rgba(180,200,255,.35), transparent 68%);
    transition:transform .3s, opacity .3s; opacity:.7;
  }
  @keyframes breathe{ 0%,100%{ opacity:.55; transform:scale(.86);} 50%{ opacity:1; transform:scale(1.08);} }

  .fan .name{
    position:absolute; left:50%; top:20px; transform:translateX(-50%) translateY(4px);
    white-space:nowrap; font-size:11px; letter-spacing:.06em; color:#e9ecff;
    padding:2px 8px; border-radius:99px; background:rgba(20,18,44,.78);
    border:1px solid rgba(180,180,255,.22);
    opacity:0; pointer-events:none; transition:opacity .25s, transform .25s;
  }
  .fan:hover{ z-index:26; }
  .fan:hover .halo{ transform:scale(1.5); opacity:1; }
  .fan:hover .name{ opacity:1; transform:translateX(-50%) translateY(0); }
  .fan:hover .core{ animation-play-state:paused; }

  /* ===== 弹窗：粉丝录音 ===== */
  .mask{
    position:fixed; inset:0; z-index:60; background:rgba(4,3,13,.66);
    backdrop-filter:blur(6px); -webkit-backdrop-filter:blur(6px);
    opacity:0; pointer-events:none; transition:opacity .3s;
  }
  .mask.on{ opacity:1; pointer-events:auto; }

  .panel{
    position:fixed; z-index:70; left:50%; top:50%;
    width:min(400px, calc(100vw - 36px));
    transform:translate(-50%,-46%) scale(.96);
    padding:26px 24px 22px; border-radius:22px;
    background:linear-gradient(165deg, rgba(44,40,86,.94), rgba(16,14,34,.96));
    border:1px solid rgba(190,185,255,.26);
    box-shadow:0 30px 90px rgba(0,0,0,.7), inset 0 1px 0 rgba(255,255,255,.1);
    opacity:0; pointer-events:none; transition:opacity .32s, transform .32s cubic-bezier(.2,.8,.3,1);
    text-align:center;
  }
  .panel.on{ opacity:1; pointer-events:auto; transform:translate(-50%,-50%) scale(1); }

  .avatar{
    width:56px; height:56px; margin:0 auto 12px; border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    font-family:'Noto Serif SC', serif; font-size:20px; color:#0b0920; font-weight:700;
    background:linear-gradient(140deg,#ffe1c4,#f8c8ff 45%,#bcd8ff);
    box-shadow:0 0 26px rgba(200,180,255,.45);
  }
  .p-name{ font-family:'Noto Serif SC', serif; font-size:17px; letter-spacing:.06em; }
  .p-sub{ margin-top:5px; font-size:11px; letter-spacing:.16em; color:rgba(238,241,255,.42); }

  .player{
    margin:18px 0 4px; padding:14px 16px; border-radius:16px;
    background:rgba(10,8,26,.6); border:1px solid rgba(160,160,255,.16);
    display:flex; align-items:center; gap:14px;
  }
  .play{
    flex:0 0 auto; width:40px; height:40px; border-radius:50%; border:none; cursor:pointer;
    background:linear-gradient(140deg,#ffd0e0,#bcd8ff); color:#12102a;
    font-size:14px; display:flex; align-items:center; justify-content:center;
    transition:transform .2s, box-shadow .2s; box-shadow:0 0 18px rgba(190,190,255,.4);
  }
  .play:hover{ transform:scale(1.08); }
  .wave{ flex:1; display:flex; align-items:center; justify-content:space-between; height:30px; gap:3px; }
  .wave i{
    flex:1; display:block; border-radius:99px; height:6px;
    background:linear-gradient(180deg,#dbe4ff,#8f9dff); opacity:.42;
    transition:opacity .3s;
  }
  .panel.playing .wave i{ opacity:.95; animation:bar .9s ease-in-out infinite; }
  @keyframes bar{ 0%,100%{ height:6px; } 50%{ height:26px; } }

  .p-msg{
    margin-top:16px; font-size:13.5px; line-height:2; text-align:left;
    color:rgba(240,240,255,.86); letter-spacing:.02em;
  }
  .p-tip{ margin-top:14px; font-size:10.5px; color:rgba(238,241,255,.3); letter-spacing:.06em; }

  .close{
    position:absolute; top:12px; right:16px; width:30px; height:30px; border:none; cursor:pointer;
    background:none; color:rgba(238,241,255,.5); font-size:22px; line-height:1;
    transition:color .2s, transform .2s;
  }
  .close:hover{ color:#fff; transform:rotate(90deg); }

  /* ===== 提示 ===== */
  .hint{
    position:fixed; left:50%; bottom:22px; transform:translateX(-50%); z-index:30;
    font-size:11.5px; letter-spacing:.16em; color:rgba(238,241,255,.4);
    white-space:nowrap; pointer-events:none;
  }
  .edge{ position:fixed; top:0; bottom:0; width:110px; z-index:15; pointer-events:none; }
  .edge.l{ left:0; background:linear-gradient(90deg,#04030d, transparent); }
  .edge.r{ right:0; background:linear-gradient(270deg,#04030d, transparent); }

  /* ===== 开场 ===== */
  .intro{
    position:fixed; inset:0; z-index:90; background:#04030d;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    gap:14px; animation:fadeOut 1s ease 1.9s forwards;
  }
  .intro h2{
    font-family:'Noto Serif SC', serif; font-size:clamp(18px,2.4vw,30px); letter-spacing:.3em;
    background:linear-gradient(92deg,#ffd0e0,#ffe6b0,#c6f5d8,#bcd8ff,#e2c6ff);
    -webkit-background-clip:text; background-clip:text; color:transparent;
    animation:fadeUp .9s ease both;
  }
  .intro span{ font-size:11px; letter-spacing:.4em; color:rgba(238,241,255,.35); animation:fadeUp 1s .25s ease both; }
  @keyframes fadeUp{ from{ opacity:0; transform:translateY(12px);} to{ opacity:1; transform:none;} }
  @keyframes fadeOut{ to{ opacity:0; visibility:hidden; } }

  @media (max-width:760px){
    .rail{ width:1900px; }
    .node{ width:132px; }
    .card{ width:132px; padding:7px 7px 9px; }
    .card img{ height:66px; }
    .desc{ display:none; }
    .ttl{ font-size:11.5px; }
    header{ padding-top:16px; }
    header p{ font-size:10.5px; }
    .hint{ font-size:10px; bottom:14px; }
    .edge{ width:56px; }
  }
</style>
</head>
<body>

<!-- ===== 背景 ===== -->
<div class="sky" id="sky">
  <div class="blob b1"></div>
  <div class="blob b2"></div>
  <div class="blob b3"></div>
</div>

<!-- ===== 标题 ===== -->
<header>
  <span class="kicker">One Year Anniversary</span>
  <h1>你抬头看到的每一颗星，都是我们</h1>
  <p>沿着这条彩虹往回走，是我们一起走过的十二个月</p>
</header>

<!-- ===== 彩虹时间轴 ===== -->
<div class="rail-scroll" id="scroller">
  <div class="rail" id="rail">
    <div class="rainbow-glow"></div>
    <div class="rainbow"></div>

    <!-- 在这里增删节点：up = 在彩虹上方，down = 在彩虹下方 -->
    <div class="node up" style="left:4%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/DufEbHb6iovuuXxPNfNcy3JRnqc" alt="第一次开播">
        <span class="date">2025.01.05</span>
        <div class="ttl">第一次开播</div>
        <div class="desc">直播间只有七个人，你对着镜头说"先自我介绍一下吧"，然后笑了很久。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>

    <div class="node down" style="left:17%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/IQsqbkTHyoRj11xSXgdcYPtunXg" alt="第一次百人同屏">
        <span class="date">2025.03.12</span>
        <div class="ttl">同时在线破百</div>
        <div class="desc">你念弹幕念到嗓子哑，说"今天是我最开心的一天"。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>

    <div class="node up" style="left:30%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Pg6JblmG4oTAYQxmVrrcF1QjnPh" alt="第一场联动">
        <span class="date">2025.05.20</span>
        <div class="ttl">第一场联动直播</div>
        <div class="desc">两个屏幕连在一起，你们隔空碰了一次杯。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>

    <div class="node down" style="left:43%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/DufEbHb6iovuuXxPNfNcy3JRnqc" alt="粉丝破万">
        <span class="date">2025.07.08</span>
        <div class="ttl">关注破万</div>
        <div class="desc">你盯着数字半天没说话，最后只说了句"谢谢你们愿意留下来"。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>

    <div class="node up" style="left:56%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/IQsqbkTHyoRj11xSXgdcYPtunXg" alt="深夜电台">
        <span class="date">2025.09.23</span>
        <div class="ttl">那场凌晨电台</div>
        <div class="desc">凌晨三点你还开着直播，说别一个人熬，我陪你到天亮。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>

    <div class="node down" style="left:69%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Pg6JblmG4oTAYQxmVrrcF1QjnPh" alt="第一次线下">
        <span class="date">2025.11.16</span>
        <div class="ttl">第一次线下见面</div>
        <div class="desc">第一次不是隔着屏幕，你说"原来你们真的存在"。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>

    <div class="node up" style="left:82%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/IQsqbkTHyoRj11xSXgdcYPtunXg" alt="春节特别节目">
        <span class="date">2026.02.17</span>
        <div class="ttl">春节全家福</div>
        <div class="desc">那天连麦连了三十多个人，截图里挤满了头像。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>

    <div class="node down" style="left:95%">
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/TXXjbjEUboLajjxllaUc0FlUnUh" alt="一周年">
        <span class="date">2026.12.17</span>
        <div class="ttl">一周年 · 我们还在</div>
        <div class="desc">十二个月，三百多场直播，一颗星星都没少。</div>
      </div>
      <div class="stem"></div><div class="dot"></div>
    </div>
  </div>
</div>

<div class="edge l"></div>
<div class="edge r"></div>
<div class="hint">← 拖动 / 滚轮左右滑动这条彩虹 →　·　点亮的星星都是我们</div>

<!-- ===== 粉丝弹窗 ===== -->
<div class="mask" id="mask"></div>
<div class="panel" id="panel">
  <button class="close" id="closeBtn" aria-label="关闭">×</button>
  <div class="avatar" id="avatar"><span>星</span></div>
  <div class="p-name" id="pName">昵称</div>
  <div class="p-sub" id="pSub">FAN NO.01</div>
  <div class="player">
    <button class="play" id="playBtn" aria-label="播放录音">▶</button>
    <div class="wave" id="wave"></div>
  </div>
  <p class="p-msg" id="pMsg"></p>
  <p class="p-tip" id="pTip">点播放，听听 TA 想说的话</p>
</div>

<!-- ===== 开场 ===== -->
<div class="intro">
  <h2>周年 · 纪念册</h2>
  <span>为一个人，聚成一片星海</span>
</div>

<script>
/* ================= 数据区：改这里就行 ================= */

// —— 时间轴节点直接改上面 HTML 里的 .node，图片换成你自己的截图即可 ——

// —— 粉丝星星：name 昵称 / msg 想说的话 / audio 录音地址（留空则文字朗读）——
const FANS = [
  { name:'小满', msg:'我是从你第一次开播就在的那个人。那时候你紧张得一直喝水，我就想，这个人我一定要看下去。一年了，你没变，真好。', audio:'' },
  { name:'橘子汽水', msg:'去年冬天我状态特别差，每天最期待的就是晚上八点。现在想想，是你把我从那段时间里拖出来的。', audio:'' },
  { name:'晚风', msg:'生日快乐，虽然你说不喜欢过生日。但这一年值得被记住，你值得。', audio:'' },
  { name:'阿柚', msg:'别人问我为什么天天看同一个人的直播，我说不上来。后来想明白了，是因为你讲话的时候，会认真看着镜头。', audio:'' },
  { name:'夜航星', msg:'凌晨三点那场直播我在。你说"别一个人熬"，我在地铁站哭得像个傻子。', audio:'' },
  { name:'桃夭', msg:'第一年就赶上了，运气真好。第二年、第三年，我都想在。', audio:'' },
  { name:'三明治', msg:'你老是说自己不够好。可是你不知道，你随手的一句话，救过多少人。', audio:'' },
  { name:'海盐', msg:'祝你以后每场直播都开开心心的，不用再为了数据焦虑了。我们就想看你笑。', audio:'' },
  { name:'麦芽', msg:'从路人到老粉，我花了三个月。现在我妈都知道晚上八点别打扰我。', audio:'' },
  { name:'周一', msg:'谢谢你每次下播前都会说"早点睡"。虽然我从来没听，但听到就很安心。', audio:'' },
  { name:'九号星', msg:'那天你说"我们不是主播和观众，是一起长大的人"。这句话我截图存了一年。', audio:'' },
  { name:'青柠', msg:'希望你也能被好好照顾。你一直在接住别人，也要有人接住你。', audio:'' },
  { name:'雪球', msg:'第一次线下见到你，比屏幕里瘦好多。下次见面我要给你塞吃的，不许拒绝。', audio:'' },
  { name:'老陈', msg:'我年纪比你们都大，一开始只是打发时间。后来发现这个直播间挺干净的，就一直待着了。', audio:'' },
  { name:'星星糖', msg:'周年快乐！希望明年这个时候，我们还能在这里说同样的话。', audio:'' },
  { name:'南栀', msg:'你不需要成为多厉害的人。你只要还是你，我们就还在。', audio:'' },
  { name:'一只鹿', msg:'谢谢你在每个我想放弃的晚上，刚好在直播。', audio:'' },
  { name:'豆乳', msg:'话不多，但每一场都在。以后也是。', audio:'' }
];

/* ================= 以下为逻辑，一般不用改 ================= */

const sky = document.getElementById('sky');
const scroller = document.getElementById('scroller');
const rail = document.getElementById('rail');

/* ---- 背景装饰星点 ---- */
(function dust(){
  const frag = document.createDocumentFragment();
  for (let i = 0; i < 150; i++){
    const d = document.createElement('div');
    d.className = 'dust';
    const s = Math.random() * 2 + 0.6;
    d.style.cssText = `width:${s}px;height:${s}px;left:${Math.random()*100}%;top:${Math.random()*100}%;opacity:${(Math.random()*.5+.15).toFixed(2)};`;
    d.animate(
      [{opacity: .08}, {opacity: .75}, {opacity: .08}],
      {duration: 2400 + Math.random()*4200, iterations: Infinity, delay: Math.random()*3000, easing:'ease-in-out'}
    );
    frag.appendChild(d);
  }
  sky.appendChild(frag);
})();

/* ---- 生成粉丝星星：上下两带随机散布，避免重叠 ---- */
(function makeFans(){
  const placed = [];
  const MAX_W = window.innerWidth;
  let tries = 0;

  FANS.forEach((fan, idx) => {
    let x, y, ok = false;
    while (tries++ < 4000){
      x = 4 + Math.random() * 92;
      const topZone = Math.random() < 0.5;
      y = topZone ? 15 + Math.random()*13 : 76 + Math.random()*13;
      ok = placed.every(p => {
        const dx = (p.x - x) * 1.0;
        const dy = (p.y - y) * 1.9;
        return Math.sqrt(dx*dx + dy*dy) > 8.2;
      });
      if (ok) break;
    }
    placed.push({x, y});

    const btn = document.createElement('button');
    btn.className = 'fan';
    btn.style.left = x + '%';
    btn.style.top = y + '%';
    btn.style.animationDelay = (Math.random()*3).toFixed(2) + 's';
    btn.innerHTML =
      '<span class="halo"></span>' +
      '<span class="core" style="animation-delay:' + (Math.random()*3).toFixed(2) + 's"></span>' +
      '<span class="cross"></span><span class="cross v"></span>' +
      '<span class="name">' + fan.name + '</span>';
    btn.addEventListener('click', () => openFan(idx));
    document.body.appendChild(btn);
  });
})();

/* ---- 弹窗逻辑 ---- */
const mask = document.getElementById('mask');
const panel = document.getElementById('panel');
const closeBtn = document.getElementById('closeBtn');
const playBtn = document.getElementById('playBtn');
const wave = document.getElementById('wave');
const pName = document.getElementById('pName');
const pSub = document.getElementById('pSub');
const pMsg = document.getElementById('pMsg');
const pTip = document.getElementById('pTip');
const avatar = document.getElementById('avatar');

for (let i = 0; i < 22; i++){
  const b = document.createElement('i');
  b.style.animationDelay = (Math.random() * .9).toFixed(2) + 's';
  b.style.animationDuration = (0.75 + Math.random() * .6).toFixed(2) + 's';
  b.style.height = (4 + Math.random() * 15).toFixed(0) + 'px';
  wave.appendChild(b);
}

let current = null, audioEl = null;

function stopAll(){
  panel.classList.remove('playing');
  playBtn.textContent = '▶';
  if (audioEl){ audioEl.pause(); audioEl.currentTime = 0; }
  if (window.speechSynthesis) window.speechSynthesis.cancel();
}

function openFan(idx){
  const fan = FANS[idx];
  stopAll();
  current = idx;
  pName.textContent = fan.name;
  pSub.textContent = 'FAN NO.' + String(idx + 1).padStart(2, '0');
  avatar.innerHTML = '<span>' + fan.name.slice(0, 1) + '</span>';
  pMsg.textContent = fan.msg;
  pTip.textContent = fan.audio ? '点播放，听听 TA 的声音' : '点播放，听 TA 说给你听';

  mask.classList.add('on');
  panel.classList.add('on');
}

function closePanel(){
  mask.classList.remove('on');
  panel.classList.remove('on');
  stopAll();
}

closeBtn.addEventListener('click', closePanel);
mask.addEventListener('click', closePanel);
document.addEventListener('keydown', e => { if (e.key === 'Escape') closePanel(); });

playBtn.addEventListener('click', () => {
  const fan = FANS[current];
  if (!fan) return;

  if (fan.audio){
    if (!audioEl){ audioEl = new Audio(); }
    audioEl.src = fan.audio;
    if (panel.classList.contains('playing')){
      stopAll();
      return;
    }
    audioEl.play();
    audioEl.onended = stopAll;
    panel.classList.add('playing');
    playBtn.textContent = '❚❚';
    return;
  }

  if (!('speechSynthesis' in window)){
    pTip.textContent = '这个浏览器不支持朗读，先看看文字吧';
    return;
  }

  if (panel.classList.contains('playing')){
    stopAll();
    return;
  }

  const u = new SpeechSynthesisUtterance(fan.msg);
  u.lang = 'zh-CN';
  u.rate = 0.95;
  u.pitch = 1.05;
  const v = speechSynthesis.getVoices().find(v => /zh|Chinese/i.test(v.lang));
  if (v) u.voice = v;
  u.onstart = () => { panel.classList.add('playing'); playBtn.textContent = '❚❚'; };
  u.onend = stopAll;
  u.onerror = stopAll;
  speechSynthesis.speak(u);
});

/* ---- 滚轮 / 拖动 横向滚动 ---- */
scroller.addEventListener('wheel', e => {
  if (Math.abs(e.deltaY) > Math.abs(e.deltaX)){
    scroller.scrollLeft += e.deltaY;
    e.preventDefault();
  }
}, { passive:false });

let down = false, startX = 0, startLeft = 0, moved = 0;
scroller.addEventListener('mousedown', e => {
  down = true; moved = 0;
  startX = e.clientX; startLeft = scroller.scrollLeft;
  scroller.classList.add('dragging');
});
window.addEventListener('mousemove', e => {
  if (!down) return;
  const d = e.clientX - startX;
  moved = Math.abs(d);
  scroller.scrollLeft = startLeft - d;
});
window.addEventListener('mouseup', () => {
  down = false;
  scroller.classList.remove('dragging');
});

/* ---- 初始停在时间轴起点 ---- */
scroller.scrollLeft = 0;

/* ---- 让时间轴垂直居中于视口 ---- */
function fitRail(){ rail.style.height = window.innerHeight + 'px'; }
fitRail();
window.addEventListener('resize', fitRail);
</script>
</body>
</html>
