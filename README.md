<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>全園桃走中</title>
<style>
  @font-face {
    font-family: "MyCustomFont";
    src: url("./ChenYuluoyan-2.0-Thin.ttf") format("truetype");
    font-weight: 100 900;
    font-style: normal;
    font-display: swap;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; font-family: "MyCustomFont", cursive, sans-serif; }
  html, body {
    width: 100%;
    min-height: 100dvh;
    background: radial-gradient(circle at top, #1f1c1a 0%, #261616 55%, #880000 100%);
    color: #16838d;
    overflow-x: hidden;
  }

  .viewport-fit {
    width: 100%;
    min-height: 100dvh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding-bottom: 18px;
  }

  header {
    width: 100%;
    padding: 8px 12px;
    background: rgba(20, 19, 18, 0.94);
    border-bottom: 1px solid #261616;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
    flex-wrap: wrap;
    z-index: 50;
  }
  h1 { font-size: 1.3rem; font-weight: normal; letter-spacing: 1px; color: #ffffff; }
  .btns { display: flex; gap: 6px; flex-wrap: wrap; }
  button {
    background: #16838d;
    border: 1px solid #16838d;
    color: #880000;
    padding: 4px 11px;
    border-radius: 18px;
    font-size: 0.96rem;
    cursor: pointer;
    white-space: nowrap;
    transition: background 0.2s ease, border-color 0.2s ease;
  }
  button:hover { background: #1c98a3; border-color: #1c98a3; }
  button.pri { background: #16838d; border-color: #16838d; color: #880000; }
  button.on { background: #16838d; border-color: #16838d; color: #880000; }

  .pager-viewport {
    width: 100%;
    flex: 1;
    overflow: hidden;
    position: relative;
  }
  .pager-track {
    display: flex;
    width: 200%;
    transition: transform 0.38s cubic-bezier(0.22, 1, 0.36, 1);
    will-change: transform;
  }
  .page {
    width: 50%;
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 12px 14px 20px;
  }

  .intro-card {
    width: 100%;
    max-width: 520px;
    background: #261616;
    border: 1px solid #261616;
    border-radius: 20px;
    padding: 18px 18px 20px;
    box-shadow: 0 12px 32px rgba(0, 0, 0, 0.55);
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .prologue-card {
    width: 100%;
    background: #000000;
    color: #880000;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 18px;
    padding: 24px 20px 20px;
    text-align: center;
    box-shadow: 0 12px 28px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 255, 255, 0.05);
  }
  .prologue-title {
    font-size: clamp(1.75rem, 6.2vw, 2.2rem);
    font-weight: 600;
    letter-spacing: 3px;
    color: #ffffff;
    text-shadow: 0 2px 12px rgba(0, 0, 0, 0.8);
  }
  .prologue-sub {
    margin-top: 8px;
    font-size: clamp(0.76rem, 2.8vw, 0.92rem);
    letter-spacing: 1.4px;
    color: #9f9890;
    text-transform: uppercase;
  }
  .prologue-divider {
    width: 100%;
    height: 1px;
    background: rgba(255, 255, 255, 0.14);
    margin: 16px 0;
  }
  .prologue-quote {
    font-size: clamp(1.12rem, 4.1vw, 1.38rem);
    line-height: 1.6;
    color: #880000;
    font-weight: 500;
    text-align: center;
  }

  .intro-lead {
    font-size: 1.02rem;
    line-height: 1.6;
    color: #c2b8ad;
  }
  .rule-box {
    background: #000000;
    border: 1px dashed #880000;
    border-radius: 14px;
    padding: 12px 14px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .rule-box h3 {
    font-size: 1.08rem;
    font-weight: normal;
    color: #880000;
  }
  .rule-list {
    padding-left: 18px;
    display: flex;
    flex-direction: column;
    gap: 6px;
    font-size: 0.98rem;
    line-height: 1.5;
    color: #d4a67b;
  }

  .char-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
    margin-top: 2px;
  }
  @media (max-width: 420px) {
    .char-grid { grid-template-columns: 1fr; }
  }
  .char-card {
    background: #000000;
    border: 1px solid #d4a67b;
    border-radius: 14px;
    padding: 10px;
    display: flex;
    gap: 10px;
    align-items: center;
  }
  .char-avatar {
    width: 62px;
    height: 62px;
    border-radius: 12px;
    background: #000000;
    border: 2px solid #880000;
    flex-shrink: 0;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #352f2a;
    font-size: 0.85rem;
  }
  .char-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }
  .char-info {
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 3px;
  }
  .char-name { font-size: 1.02rem; color: #ffffff; }
  .char-role { font-size: 0.82rem; color: #880000; }
  .char-desc { font-size: 0.86rem; color: #d4a67b; line-height: 1.35; }

  .page-nav {
    width: 100%;
    max-width: 520px;
    margin-top: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
  }
  .page-dots {
    display: flex;
    gap: 6px;
    align-items: center;
    font-size: 0.9rem;
    color: #9e9387;
  }
  .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #3d3630;
    transition: width 0.25s ease, background 0.25s ease;
  }
  .dot.active {
    width: 20px;
    border-radius: 999px;
    background: #b55442;
  }
  .flip-cta {
    padding: 9px 18px;
    font-size: 1.05rem;
    border-radius: 22px;
  }

  .deck-sec {
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-top: 6px;
    border-bottom: 1px dashed #352f2a;
    padding-bottom: 4px;
  }
  .deck-sec:last-of-type { border-bottom: none; }
  .sec-head { display: flex; align-items: center; gap: 8px; margin-bottom: 2px; }
  .sec-head h2 { font-size: 1.18rem; font-weight: normal; color: #880000; }
  .hint {
    font-size: 0.86rem;
    color: #b5aa9d;
    background: #1a1817;
    padding: 2px 10px;
    border-radius: 16px;
    border: 1px solid #352f2a;
  }

  .wrap {
    width: 100%;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    display: flex;
    justify-content: center;
    padding: 10px 0 14px;
    scrollbar-width: none;
  }
  .wrap::-webkit-scrollbar { display: none; }
  .wrap.fanned { justify-content: flex-start; }

  .stage {
    position: relative;
    width: 120px;
    height: 180px;
    min-height: 180px;
    flex-shrink: 0;
    perspective: 1000px;
    transition: width 0.35s ease;
  }
  .card {
    position: absolute;
    top: 0;
    left: 0;
    width: 120px;
    height: 180px;
    border-radius: 12px;
    cursor: pointer;
    transform-origin: 50% 120%;
    transition: transform 0.45s ease, left 0.45s ease;
    -webkit-tap-highlight-color: transparent;
  }
  .inner { position: relative; width: 100%; height: 100%; transform-style: preserve-3d; transition: transform 0.6s ease; }
  .card.flip .inner { transform: rotateY(180deg); }
  .face { position: absolute; inset: 0; border-radius: 12px; backface-visibility: hidden; box-shadow: 0 8px 18px rgba(0, 0, 0, 0.55); overflow: hidden; }
  .back { background: #26201c; border: 3px solid #4a3d33; display: flex; align-items: center; justify-content: center; background-size: cover; background-position: center; }
  .back span { background: rgba(14, 13, 12, 0.86); border: 1px solid #5c4b3d; color: #d9b592; padding: 4px 10px; border-radius: 12px; font-size: 0.95rem; }
  .front { background: #1d1b19; border: 3px solid #5c4b3d; transform: rotateY(180deg); }
  .fc { position: relative; width: 100%; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; }
  .tbox { padding: 12px; display: flex; flex-direction: column; align-items: center; justify-content: center; width: 100%; height: 100%; }
  .tbox h3 { font-size: 1.15rem; margin-bottom: 6px; font-weight: normal; color: #f4eee6; }
  .tbox p { font-size: 0.92rem; color: #bfb4a8; line-height: 1.35; }

  .dice-sec {
    width: calc(100% - 12px);
    max-width: 460px;
    margin: 4px 0 4px;
    padding: 10px 14px 12px;
    background: #181716;
    border: 1px solid #332d28;
    border-radius: 18px;
    box-shadow: 0 8px 22px rgba(0, 0, 0, 0.45);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
  }
  .dice-row { display: flex; align-items: center; gap: 14px; }
  .dice {
    width: 74px;
    height: 74px;
    flex-shrink: 0;
    border-radius: 16px;
    background: #000000;
    border: 5px solid #880000;
    box-shadow: 0 8px 18px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.06);
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(3, 1fr);
    padding: 10px;
    gap: 3px;
    cursor: pointer;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
    transition: transform 0.15s ease;
  }
  .dice:active { transform: scale(0.95); }
  .dice.rolling { animation: diceShake 0.45s ease-in-out infinite; }
  @keyframes diceShake {
    0% { transform: rotate(0deg) scale(1); }
    25% { transform: rotate(-16deg) scale(1.08); }
    50% { transform: rotate(14deg) scale(0.96); }
    75% { transform: rotate(-10deg) scale(1.06); }
    100% { transform: rotate(0deg) scale(1); }
  }
  .pip { width: 100%; height: 100%; border-radius: 50%; background: transparent; place-self: center; max-width: 13px; max-height: 13px; }
  .pip.on { background: #f0e8de; }
  .dice.face-1 .pip.on { background: #880000; max-width: 16px; max-height: 16px; box-shadow: 0 0 8px rgba(214, 90, 71, 0.7); }
  .dice-meta { display: flex; flex-direction: column; align-items: flex-start; gap: 5px; }
  .dice-res { font-size: 1.08rem; color: #ffffff; }

  #zoom { display: none; position: fixed; inset: 0; background: rgba(0, 0, 0, 0.82); backdrop-filter: blur(5px); z-index: 150; flex-direction: column; align-items: center; justify-content: center; padding: 20px; }
  #zoom.show { display: flex; }
  #zoom-slot { width: 260px; height: 390px; perspective: 1200px; }
  #zoom-slot .card { position: relative; width: 260px; height: 390px; border-radius: 18px; transform: none !important; left: 0 !important; }
  #zoom-slot .face { border-radius: 18px; border-width: 5px; box-shadow: 0 22px 50px rgba(0, 0, 0, 0.75); }
  #zoom-slot .tbox h3 { font-size: 1.75rem; margin-bottom: 10px; }
  #zoom-slot .tbox p { font-size: 1.35rem; }
  .zoom-tip { margin-top: 16px; color: #f0e8de; font-size: 1.15rem; background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.15); padding: 6px 18px; border-radius: 20px; }
</style>
</head>
<body>

<div class="viewport-fit" id="fitRoot">
  <header>
    <h1 id="mainTitle">全園桃走中</h1>
    <div class="btns">
      <button type="button" id="pageBtn" onclick="togglePage()">進入遊戲</button>
      <button type="button" id="sfxBtn" class="on" onclick="toggleSfx()">音效</button>
      <button type="button" id="musBtn" onclick="toggleMus()">音樂</button>
    </div>
  </header>

  <div class="pager-viewport" id="pagerViewport">
    <div class="pager-track" id="pagerTrack">
      <section class="page" aria-label="遊戲介紹與規則">
        <div class="intro-card">
          <div class="prologue-card">
            <div class="prologue-title">全園桃走中</div>
            <div class="prologue-sub">THE GREAT ESCAPE FROM NO-PHONE</div>
            <div class="prologue-divider"></div>
            <div class="prologue-quote">"人們以為擁有選擇，直到發現<br>連離開都需要被允許"</div>
          </div>

          <p class="intro-lead">NO-PHONE-ZONE管理者始終堅持：「我不要你覺得，我要我覺得。」</p>
          <p class="intro-lead">於是，人們逐漸習慣被安排、被規定、被掌控……他們不再思考下一步該怎麼走，也不清楚自己想去哪裡。</p>
          <div class="prologue-quote">「NO-PHONE·NO FREE」</div>
          <p class="intro-lead">當離開的念頭被變成不安定的因素，提出疑問被視為不必要的麻煩，那些試圖尋找出口的人，能否成功？遊戲開始……讓我們一起</p>
          <div class="prologue-title" style="text-align:center;">⚠️ 逃出生天 ⚠️</div>

          <div class="rule-box">
            <h3>出桃名單</h3>
            <div class="char-grid" id="charGrid"></div>
          </div>

          <div class="rule-box">
            <h3>出逃線索</h3>
            <ul class="rule-list">
              <li><strong>週誌</strong>：<br>透過文字記錄下人們在NO-PHONE-ZONE曾經歷的歷史，可能成為逃出助力，也可能成為逃亡路上的考驗。</li>
              <li><strong>會議記錄</strong>：<br>記錄著NO-PHONE-ZONE內部的對話、通知、傳聞與小道消息，有些消息能幫助你，有些卻可能是誤導，你必須判斷哪些資訊值得相信。</li>
            </ul>
          </div>
        </div>

        <div class="page-nav">
          <div class="page-dots">
            <span class="dot active"></span>
            <span class="dot"></span>
            <span>1 / 2</span>
          </div>
          <button type="button" class="pri flip-cta" onclick="goToPage(1)">翻頁開始遊戲 →</button>
        </div>
      </section>

      <section class="page" aria-label="抽卡與骰子主頁">
        <div class="page-nav" style="margin-top:0;margin-bottom:8px;">
          <button type="button" onclick="goToPage(0)">← 規則與角色</button>
          <div class="page-dots">
            <span class="dot"></span>
            <span class="dot active"></span>
            <span>2 / 2</span>
          </div>
        </div>

        <section class="dice-sec">
          <div class="sec-head">
            <h2>決定你的教育愛</h2>
            <span class="hint">點擊骰子</span>
          </div>
          <div class="dice-row">
            <div id="dice" class="dice face-1" role="button" tabindex="0" aria-label="點擊骰子" onclick="rollDice()">
              <span class="pip" data-p="0"></span><span class="pip" data-p="1"></span><span class="pip" data-p="2"></span>
              <span class="pip" data-p="3"></span><span class="pip" data-p="4"></span><span class="pip" data-p="5"></span>
              <span class="pip" data-p="6"></span><span class="pip" data-p="7"></span><span class="pip" data-p="8"></span>
            </div>
            <div class="dice-meta">
              <div class="dice-res" id="diceRes"></div>
            </div>
          </div>
        </section>

        <section class="deck-sec">
          <div class="sec-head">
            <h2 id="title1">週誌寫了沒</h2>
            <span class="hint" id="hint1">輕觸牌堆展開</span>
          </div>
          <div class="wrap" id="wrap1"><div class="stage" id="stage1"></div></div>
        </section>

        <section class="deck-sec">
          <div class="sec-head">
            <h2 id="title2">是要開奪久</h2>
            <span class="hint" id="hint2">輕觸牌堆展開</span>
          </div>
          <div class="wrap" id="wrap2"><div class="stage" id="stage2"></div></div>
        </section>
      </section>
    </div>
  </div>
</div>

<div id="zoom" onclick="closeZoom()">
  <div id="zoom-slot"></div>
  <div class="zoom-tip">輕觸卡片即可洗牌收合</div>
</div>

<audio id="bgm" src="./bgm.mp3" loop preload="auto"></audio>

<script>
  const FIXED_MAIN_TITLE = "全園桃走中";
  const FIXED_TITLES = { 1: "週誌寫了沒", 2: "是要開奪久" };

  const CHARACTERS = [
    { name: "摸摸摸術師", role: "逃出耆老", desc: "早安！來杯咖啡", img: "./無標題696_20261206023757.png" },
    { name: "彎彎彎的for", role: "逃出出納", desc: "錢能解決的事都不是事", img: "./無標題696_20261206232701.png" },
    { name: "球球球球你", role: "逃不出教務", desc: "沒問題！我想挑戰一下", img: "./無標題696_20261203004910.png" },
    { name: "小玉玉到愛", role: "自由之身", desc: "我是舞擔舞擔是我！", img: "./無標題696_20261201002930.png" },
    { name: "媞媞皮在羊", role: "妄圖桃出", desc: "神明說我會離開裡！", img: "./無標題696_20261203235854.png" },
    { name: "爪爪林志玲", role: "NO-PHONE-ZONE土著", desc: "記住！千萬別踩那個禁忌之地", img: "./無標題693_20261210134403.png" }
  ];

  const decks = {
    1: {
      bTxt: "週誌",
      cards: [
        { t: "教育愛-2", d: "本週舉辦聖誕義賣、冬至搓湯圓、做薑餅人，累都要累死了過什麼聖誕節！" },
        { t: "教育愛-1", d: "NO-PHONE-ZONE 80大壽，你們準備這什麼鬼東西！再加5次彩排" },
        { t: "教育愛+1", d: "期末成果展，你們班小孩如天才般上台演出，不用勞心勞力！" },
        { t: "教育愛+1", d: "這次戶外教學，你們班很多人填不參加，爽！" },
        { t: "教育愛-1", d: "本週舉辦一家一菜，家長帶了糖果餅乾含咖啡因的飲料來，講都講不聽！" },
        { t: "教育愛+1", d: "本週舉辦自衛消防編組暨複合式防災演練，你們班情境是大肌肉時間遇到地震，輕輕鬆鬆！" },
        { t: "教育愛-1", d: "出現腸病毒案例，冰淇淋奪命連環催消殺照片，午休時間還要洗玩具！" },
        { t: "教育愛+1", d: "放寒／暑假啦！" },
        { t: "教育愛-3", d: "上班遇到餓魔，回家說你不讓他吃飯他好餓，家長投訴！" },
        { t: "教育愛+1", d: "大肌肉有累到，午休全班秒睡，獲得喘息時間！" },
        { t: "教育愛+1", d: "正常家長看到你的累，買飲料慰勞！" },
        { t: "教育愛-1", d: "家長表示：「在家都不會這樣！是不是老師不會教！" },
        { t: "教育愛-1", d: "家長深夜傳不知所云的訊息，手機響不停！" },
        { t: "教育愛+1", d: "辛苦的一週過去了，週末約唱歌，爽唱四小時！" },
        { t: "教育愛+1", d: "颱風來襲，無風無雨賺一天颱風假！" },
        { t: "教育愛+1", d: "NO-PHONE-ZONE管理員突然想到請吃八兩雞排！" },
        { t: "教育愛-1", d: "NO-PHONE-ZONE管理員看你們學習區不順眼，不停找麻煩！" },
        { t: "加什麼教育愛!這是我應得的", d: "總額加薪18%，有國旅卡" },
        { t: "教育愛-1", d: "欸！你今年研習還沒聽完" },
        { t: "教育愛-2", d: "我親愛的假日！被派參加管樂踩街、幼兒運動會、教育成果展等" }
      ]
    },
    2: {
      bTxt: "會議記錄",
      cards: [
        { t: "教育愛+1", d: "NO-PHONE-ZONE終於裝飲水機啦" },
        { t: "教育愛+1", d: "NO-PHONE-ZONE管理員不參加此次會議" },
        { t: "教育愛-1", d: "NO-PHONE-ZONE今年有申請培星計畫" },
        { t: "教育愛-1", d: "原本說不辦的萬聖節突然要大辦" },
        { t: "教育愛-3", d: "是時候讓你換搭班了！這是通知不是商量" },
        { t: "教育愛-1", d: "你不能越權匯報！我是皇帝欸" },
        { t: "教育愛-1", d: "大家～我們開會有說過吧！你沒有認真開會" },
        { t: "教育愛-1", d: "說改就改！你怎麼證明我當初說要B？我現在要A！" },
        { t: "教育愛+1", d: "拿出準備好的證據證明你是對的，管理員無話可說" },
        { t: "教育愛+1", d: "從今天開始進入NO-PHONE-ZONE不用打卡" },
        { t: "教育愛+1", d: "這次不用備課日" },
        { t: "教育愛-1", d: "學期中不能出國，你在想什麼天方夜譚？" },
        { t: "教育愛-1", d: "管理員突發奇想要辦新活動，就決定是你來承辦了！" },
        { t: "教育愛-1", d: "管理員說要幫她慶生" },
        { t: "教育愛-1", d: "你們是不是沒有好好建立關係！怎麼一個委員都沒有！這樣怎麼建設NO-PHONE-ZONE" },
        { t: "教育愛+1", d: "最高行政長官宣布取消融合教育" },
        { t: "教育愛-1", d: "你怎麼能沒有發臉書貼文！這樣NO-PHONE-ZONE怎麼會有新居民" },
        { t: "教育愛-1", d: "NO-PHONE-ZONE管理員叫你要幫她登記行程，被迫轉職秘書" },
        { t: "教育愛+3", d: "NO-PHONE-ZONE垮台，你被超額到夢想國度" },
        { t: "教育愛-1", d: "NO-PHONE-ZONE裝設監視器，你的一舉一動都在掌控中" }
      ]
    }
  };

  let curPage = 0;
  let uSfx = localStorage.getItem("hc_sfx") !== "false";
  let activeZoomDeck = null, actx = null;
  let steps = { 1: 0, 2: 0 };
  let userPaused = false;
  let diceRolling = false;

  const charGrid = document.getElementById("charGrid");
  const pagerTrack = document.getElementById("pagerTrack");
  const pagerViewport = document.getElementById("pagerViewport");
  const pageBtn = document.getElementById("pageBtn");
  const bgm = document.getElementById("bgm");
  const musBtn = document.getElementById("musBtn");
  const sfxBtn = document.getElementById("sfxBtn");
  const diceEl = document.getElementById("dice");
  const diceResEl = document.getElementById("diceRes");
  const pips = Array.from(diceEl.querySelectorAll(".pip"));
  bgm.volume = 0.6;

  function shuffleArray(list) {
    const arr = [...list];
    for (let i = arr.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [arr[i], arr[j]] = [arr[j], arr[i]];
    }
    return arr;
  }

  function renderCharacters() {
    charGrid.innerHTML = CHARACTERS.map(ch => `
      <div class="char-card">
        <div class="char-avatar">
          <img src="${ch.img}" alt="${ch.name}" loading="lazy" onerror="this.style.display='none';this.parentNode.textContent='${ch.name.slice(0,2)}';">
        </div>
        <div class="char-info">
          <div class="char-name">${ch.name}</div>
          <div class="char-role">${ch.role}</div>
          <div class="char-desc">${ch.desc}</div>
        </div>
      </div>
    `).join("");
  }

  function syncDots() {
    document.querySelectorAll(".page-dots").forEach(group => {
      const dots = group.querySelectorAll(".dot");
      dots.forEach((d, idx) => d.classList.toggle("active", idx === curPage));
    });
  }

  function goToPage(index) {
    curPage = index === 1 ? 1 : 0;
    pagerTrack.style.transform = `translateX(-${curPage * 50}%)`;
    pageBtn.innerText = curPage === 0 ? "進入遊戲" : "規則與角色";
    pageBtn.classList.toggle("on", curPage === 0);
    syncDots();
    playSfx(false);
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  function togglePage() {
    goToPage(curPage === 0 ? 1 : 0);
  }

  let touchStartX = 0, touchStartY = 0, inDeckWrap = false;
  pagerViewport.addEventListener("touchstart", (e) => {
    const t = e.touches[0];
    touchStartX = t.clientX;
    touchStartY = t.clientY;
    inDeckWrap = Boolean(e.target.closest(".wrap.fanned"));
  }, { passive: true });

  pagerViewport.addEventListener("touchend", (e) => {
    if (inDeckWrap) return;
    const t = e.changedTouches[0];
    const dx = t.clientX - touchStartX;
    const dy = t.clientY - touchStartY;
    if (Math.abs(dx) > 65 && Math.abs(dx) > Math.abs(dy) * 1.4) {
      if (dx < 0 && curPage === 0) goToPage(1);
      else if (dx > 0 && curPage === 1) goToPage(0);
    }
  }, { passive: true });

  const DICE_MAP = {
    1: [4], 2: [2, 6], 3: [2, 4, 6],
    4: [0, 2, 6, 8], 5: [0, 2, 4, 6, 8], 6: [0, 2, 3, 5, 6, 8]
  };

  function renderDiceFace(num) {
    const active = DICE_MAP[num] || DICE_MAP[1];
    diceEl.className = diceEl.className.replace(/\bface-\d\b/g, "").trim() + " face-" + num;
    pips.forEach((p, i) => p.classList.toggle("on", active.includes(i)));
  }

  function rollDice() {
    if (diceRolling) return;
    tryPlayBgm();
    diceRolling = true;
    diceEl.classList.add("rolling");
    diceResEl.innerText = "骰動中...";
    let ticks = 0;
    const timer = setInterval(() => {
      renderDiceFace(Math.floor(Math.random() * 6) + 1);
      playSfx(false);
      ticks++;
      if (ticks >= 7) {
        clearInterval(timer);
        const finalNum = Math.floor(Math.random() * 6) + 1;
        renderDiceFace(finalNum);
        diceEl.classList.remove("rolling");
        diceResEl.innerText = `教育愛+${finalNum}`;
        playSfx(true);
        diceRolling = false;
      }
    }, 75);
  }

  diceEl.addEventListener("keydown", (e) => {
    if (e.key === "Enter" || e.key === " ") {
      e.preventDefault();
      rollDice();
    }
  });

  function syncMusBtn() {
    const playing = !bgm.paused;
    musBtn.classList.toggle("on", playing);
    musBtn.innerText = playing ? "⏸ 暫停" : "音樂";
  }

  function tryPlayBgm() {
    if (userPaused || !bgm.src) return;
    bgm.play().then(syncMusBtn).catch(() => {});
  }

  bgm.addEventListener("play", syncMusBtn);
  bgm.addEventListener("pause", syncMusBtn);
  window.addEventListener("DOMContentLoaded", () => { tryPlayBgm(); });
  document.addEventListener("pointerdown", () => { tryPlayBgm(); }, { once: true });

  function toggleMus() {
    if (!bgm.src) return;
    if (bgm.paused) {
      userPaused = false;
      bgm.play().then(syncMusBtn).catch(() => alert("找不到音檔，請確認 bgm.mp3 是否在同資料夾。"));
    } else {
      userPaused = true;
      bgm.pause();
      syncMusBtn();
    }
  }

  function applyFontBuffer(buf) {
    new FontFace("MyCustomFont", buf).load().then(f => document.fonts.add(f)).catch(() => {});
  }

  const fdb = indexedDB.open("WeeklyJournalFontDB", 1);
  fdb.onupgradeneeded = e => e.target.result.createObjectStore("fonts");
  fdb.onsuccess = e => {
    const req = e.target.result.transaction("fonts", "readonly").objectStore("fonts").get("userFont");
    req.onsuccess = () => { if (req.result) applyFontBuffer(req.result); };
  };

  function playSfx(chime) {
    if (!uSfx) return;
    if (!actx) actx = new (window.AudioContext || window.webkitAudioContext)();
    if (actx.state === "suspended") actx.resume();
    const o = actx.createOscillator(), g = actx.createGain();
    o.type = chime ? "sine" : "triangle";
    o.frequency.setValueAtTime(chime ? 587.33 : 220, actx.currentTime);
    if (chime) o.frequency.exponentialRampToValueAtTime(880, actx.currentTime + 0.18);
    g.gain.setValueAtTime(0.08, actx.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, actx.currentTime + (chime ? 0.5 : 0.12));
    o.connect(g); g.connect(actx.destination);
    o.start(); o.stop(actx.currentTime + (chime ? 0.52 : 0.14));
  }

  function toggleSfx() {
    uSfx = !uSfx; localStorage.setItem("hc_sfx", uSfx);
    sfxBtn.classList.toggle("on", uSfx);
    sfxBtn.innerText = uSfx ? "音效" : "🔕 靜音";
    if (uSfx) playSfx(false);
  }

  function buildCardHtml(d, c) {
    return `<div class="inner"><div class="face back"><span>${d.bTxt}</span></div><div class="face front"><div class="fc"><div class="tbox"><h3>${c.t}</h3><p>${c.d}</p></div></div></div></div>`;
  }

  function draw(id) {
    const d = decks[id];
    document.getElementById("title" + id).innerText = FIXED_TITLES[id];
    const wrap = document.getElementById("wrap" + id);
    const st = document.getElementById("stage" + id);
    const hint = document.getElementById("hint" + id);

    st.innerHTML = ""; steps[id] = 0;
    wrap.classList.remove("fanned");
    st.style.width = "120px";
    hint.innerText = "輕觸牌堆展開";

    shuffleArray(d.cards).forEach((c, i) => {
      const el = document.createElement("div");
      el.className = "card";
      el.style.left = "0px";
      el.style.transform = `translate(${Math.min(i, 10)}px, ${-Math.min(i, 10)}px) rotate(${(i % 2 ? 1 : -1) * 1.5}deg)`;
      el.style.zIndex = i + 1;
      el.innerHTML = buildCardHtml(d, c);

      el.onclick = () => {
        if (steps[id] === 0) {
          tryPlayBgm();
          playSfx(false); steps[id] = 1;
          const all = Array.from(st.children), n = all.length;
          hint.innerText = "左右滑動選牌";
          const gap = 42, pad = Math.max(30, (wrap.clientWidth - (120 + (n - 1) * gap)) / 2);
          const totalW = pad * 2 + 120 + Math.max(0, n - 1) * gap;
          wrap.classList.add("fanned");
          st.style.width = totalW + "px";
          all.forEach((card, idx) => {
            const norm = n === 1 ? 0 : (idx / (n - 1)) * 2 - 1;
            card.style.left = (pad + idx * gap) + "px";
            card.style.transform = `translateY(${Math.pow(norm, 2) * 14}px) rotate(${norm * 12}deg)`;
          });
          setTimeout(() => { wrap.scrollTo({ left: (totalW - wrap.clientWidth) / 2, behavior: "smooth" }); }, 40);
        } else if (steps[id] === 1) {
          playSfx(true);
          activeZoomDeck = id;
          const slot = document.getElementById("zoom-slot");
          slot.innerHTML = `<div class="card" id="zoom-card">${buildCardHtml(d, c)}</div>`;
          document.getElementById("zoom").classList.add("show");
          setTimeout(() => { document.getElementById("zoom-card").classList.add("flip"); }, 40);
        }
      };
      st.appendChild(el);
    });
  }

  function closeZoom() {
    document.getElementById("zoom").classList.remove("show");
    if (activeZoomDeck) {
      playSfx(false);
      draw(activeZoomDeck);
      activeZoomDeck = null;
    }
  }

  document.getElementById("mainTitle").innerText = FIXED_MAIN_TITLE;
  document.title = FIXED_MAIN_TITLE;
  sfxBtn.classList.toggle("on", uSfx); sfxBtn.innerText = uSfx ? "音效" : "🔕 靜音";
  renderCharacters();
  renderDiceFace(1);
  draw(1); draw(2);
</script>
</body>
</html>
