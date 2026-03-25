# my-vision-sheet
GitHub Pagesを使って、小野さんの「Career Vision Sheet」を世界に公開する具体的な手順を解説します。
一番の注意点は、元のコード内のCSS変数（--）が一部特殊な記号（–）に化けてしまっているため、そのまま貼るとデザイン（枠線や色）が反映されないという点です。
以下、修正済みコードの準備から公開までの最短ルートです。
STEP 1：修正済みコードのコピー
以下のコードは、ご提示いただいたデザインを維持しつつ、ブラウザで正しく表示されない原因（全角記号の混入）をすべて修正したものです。
まずは、このコードをまるごとコピーして、パソコンのメモ帳などに index.html という名前で保存してください。
<details>
<summary>👉【修正済み】完成版HTMLコードを表示（クリックで展開）</summary>
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Career Vision Sheet — 小野 慶介</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;500;700&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,700;1,300&family=DM+Serif+Display:ital@0;1&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#fafaf8;
  --surface:#ffffff;
  --border:#e8e5de;
  --text:#1a1a18;
  --muted:#6b6960;
  --subtle:#a8a49a;
  --accent:#2a2a28;
  --gold:#c9a85c;
  --tag-bg:#f2efe8;
}
html{scroll-behavior:smooth}
body{
  font-family:'DM Sans','Noto Sans JP',sans-serif;
  background:var(--bg);
  color:var(--text);
  line-height:1.7;
  font-size:15px;
}

/* ── NAV ── */
nav{
position:fixed;top:0;left:0;right:0;z-index:100;
background:rgba(250,250,248,0.92);
backdrop-filter:blur(12px);
border-bottom:1px solid var(--border);
padding:0 2rem;
display:flex;align-items:center;justify-content:space-between;
height:56px;
}
.nav-brand{
font-size:13px;font-weight:500;letter-spacing:.05em;
color:var(--muted);text-decoration:none;
}
.nav-links{
display:flex;gap:1.5rem;list-style:none;
}
.nav-links a{
font-size:12px;letter-spacing:.04em;
color:var(--muted);text-decoration:none;
transition:color .2s;
}
.nav-links a:hover{color:var(--text)}

/* ── HERO ── */
.hero{
min-height:100vh;
display:flex;flex-direction:column;
justify-content:center;align-items:center;
text-align:center;
padding:7rem 2rem 4rem;
position:relative;
overflow:hidden;
}
.hero::before{
content:'';
position:absolute;inset:0;
background:
radial-gradient(ellipse 80% 60% at 20% 80%, rgba(201,168,92,.10) 0%, transparent 60%),
radial-gradient(ellipse 60% 50% at 80% 20%, rgba(180,200,220,.12) 0%, transparent 60%);
pointer-events:none;
}
.hero-eyebrow{
font-size:11px;letter-spacing:.15em;
color:var(--subtle);text-transform:uppercase;
margin-bottom:2rem;
}
.hero-name{
font-family:'DM Serif Display',serif;
font-size:clamp(3.5rem,8vw,7rem);
font-weight:400;
line-height:1.05;
letter-spacing:-.02em;
margin-bottom:.5rem;
}
.hero-name em{
font-style:italic;color:var(--gold);
}
.hero-tagline{
font-size:clamp(1rem,2vw,1.3rem);
color:var(--muted);
font-weight:300;
max-width:560px;
margin:1.5rem auto 0;
line-height:1.6;
}
.hero-meta{
margin-top:3rem;
font-size:12px;color:var(--subtle);
letter-spacing:.05em;
}
.scroll-hint{
position:absolute;bottom:2.5rem;left:50%;transform:translateX(-50%);
display:flex;flex-direction:column;align-items:center;gap:.5rem;
color:var(--subtle);font-size:11px;letter-spacing:.08em;
text-transform:uppercase;
animation:bounce 2s ease-in-out infinite;
}
.scroll-hint svg{width:16px;opacity:.5}
@keyframes bounce{0%,100%{transform:translateX(-50%) translateY(0)}50%{transform:translateX(-50%) translateY(6px)}}

/* ── TOC ── */
.toc-section{
padding:4rem 2rem;
max-width:860px;margin:0 auto;
}
.toc-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:1px;
border:1px solid var(--border);
border-radius:12px;
overflow:hidden;
background:var(--border);
}
.toc-item{
background:var(--surface);
padding:1.5rem;
text-decoration:none;
color:inherit;
transition:background .2s;
display:flex;align-items:center;gap:1rem;
}
.toc-item:hover{background:var(--tag-bg)}
.toc-num{
font-family:'DM Serif Display',serif;
font-size:2rem;color:var(--border);
line-height:1;flex-shrink:0;
}
.toc-label{font-size:13px;font-weight:500;color:var(--text)}
.toc-en{font-size:11px;color:var(--subtle);margin-top:2px}

/* ── SECTIONS ── */
section{
padding:6rem 2rem;
max-width:900px;margin:0 auto;
}
.section-header{
margin-bottom:4rem;
border-bottom:1px solid var(--border);
padding-bottom:2rem;
display:flex;align-items:flex-end;gap:2rem;
}
.section-num{
font-family:'DM Serif Display',serif;
font-size:5rem;color:var(--border);
line-height:1;flex-shrink:0;
}
.section-title-block{}
.section-en{
font-size:11px;letter-spacing:.12em;
color:var(--subtle);text-transform:uppercase;
margin-bottom:.5rem;
}
.section-ja{
font-size:1.6rem;font-weight:500;
}

/* ── PURPOSE ── */
.purpose-headline{
font-family:'DM Serif Display',serif;
font-size:clamp(1.8rem,4vw,3rem);
line-height:1.3;
margin-bottom:2rem;
max-width:720px;
}
.purpose-body{
color:var(--muted);max-width:640px;
line-height:1.9;
}

/* ── MISSION/VISION ── */
.mv-grid{
display:grid;grid-template-columns:1fr 1fr;gap:2rem;
margin-top:2rem;
}
@media(max-width:600px){.mv-grid{grid-template-columns:1fr}}
.mv-card{
background:var(--surface);
border:1px solid var(--border);
border-radius:12px;
padding:2rem;
}
.mv-card-label{
font-size:11px;letter-spacing:.12em;
color:var(--subtle);text-transform:uppercase;
margin-bottom:1rem;
}
.mv-card-heading{
font-family:'DM Serif Display',serif;
font-size:1.4rem;line-height:1.4;
margin-bottom:1rem;
}
.mv-card-body{color:var(--muted);font-size:14px;line-height:1.8}

/* ── VALUES ── */
.value-list{display:flex;flex-direction:column;gap:1px;background:var(--border);border:1px solid var(--border);border-radius:12px;overflow:hidden}
.value-item{
background:var(--surface);
padding:1.5rem 2rem;
display:flex;align-items:flex-start;gap:1.5rem;
}
.value-num{
font-family:'DM Serif Display',serif;
font-size:1.8rem;color:var(--border);
flex-shrink:0;width:2rem;text-align:center;
margin-top:-.2rem;
}
.value-heading{font-weight:500;margin-bottom:.3rem}
.value-body{font-size:13px;color:var(--muted)}

/* ── TIMELINE ── */
.timeline{position:relative;padding-left:2rem}
.timeline::before{
content:'';
position:absolute;left:0;top:.5rem;bottom:0;
width:1px;background:var(--border);
}
.timeline-item{
position:relative;
padding:0 0 3rem 2rem;
}
.timeline-dot{
position:absolute;left:-2.4rem;top:.4rem;
width:8px;height:8px;border-radius:50%;
background:var(--surface);border:2px solid var(--border);
}
.timeline-period{
font-size:11px;letter-spacing:.08em;color:var(--subtle);
margin-bottom:.25rem;
}
.timeline-role{
font-weight:500;font-size:1rem;margin-bottom:.5rem;
}
.timeline-concept{
font-family:'DM Serif Display',serif;
font-style:italic;color:var(--gold);
margin-bottom:.75rem;font-size:1.1rem;
}
.timeline-body{color:var(--muted);font-size:14px;line-height:1.8}
.timeline-values{
margin-top:1rem;
background:var(--tag-bg);
border-radius:8px;
padding:1rem 1.25rem;
font-size:13px;line-height:1.8;
}
.timeline-tags{
margin-top:.75rem;display:flex;flex-wrap:wrap;gap:.5rem;
}
.tag{
font-size:11px;letter-spacing:.04em;
background:var(--tag-bg);border:1px solid var(--border);
border-radius:100px;padding:.2rem .75rem;
color:var(--muted);
}

/* ── STRENGTHS ── */
.strength-grid{
display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;
margin-bottom:3rem;
}
@media(max-width:600px){.strength-grid{grid-template-columns:1fr 1fr}}
.strength-card{
background:var(--surface);border:1px solid var(--border);
border-radius:12px;padding:1.5rem;
}
.strength-rank{
font-family:'DM Serif Display',serif;
font-size:2rem;color:var(--border);margin-bottom:.5rem;
}
.strength-name{font-size:14px;font-weight:500}

.trait-block{margin-bottom:2rem}
.trait-label{
font-size:11px;letter-spacing:.1em;color:var(--subtle);
text-transform:uppercase;margin-bottom:.5rem;
}
.trait-headline{font-weight:500;font-size:1rem;margin-bottom:.5rem}
.trait-body{color:var(--muted);font-size:14px;line-height:1.8}

.mp-grid{
display:grid;grid-template-columns:1fr 1fr;gap:1rem;
margin-top:2rem;
}
@media(max-width:600px){.mp-grid{grid-template-columns:1fr}}
.mp-card{
background:var(--surface);border:1px solid var(--border);
border-radius:10px;padding:1.25rem 1.5rem;
}
.mp-header{
font-size:12px;letter-spacing:.08em;text-transform:uppercase;
margin-bottom:1rem;padding-bottom:.75rem;
border-bottom:1px solid var(--border);
}
.mp-header.good{color:#3a7d44}
.mp-header.bad{color:#7d3a3a}
.mp-items{
display:grid;grid-template-columns:1fr 1fr;gap:.5rem;
}
.mp-item{
font-size:13px;color:var(--muted);
background:var(--tag-bg);border-radius:6px;
padding:.4rem .75rem;
}

/* ── CAPITAL ── */
.capital-section{margin-bottom:3rem}
.capital-title{
font-size:11px;letter-spacing:.1em;color:var(--subtle);
text-transform:uppercase;margin-bottom:1.5rem;
padding-bottom:.75rem;border-bottom:1px solid var(--border);
}
.skill-row{margin-bottom:1.25rem}
.skill-name{
font-size:13px;font-weight:500;margin-bottom:.3rem;
}
.skill-body{font-size:13px;color:var(--muted);line-height:1.7}
.expertise-badge{
display:inline-block;
background:var(--text);color:var(--bg);
font-size:12px;border-radius:6px;
padding:.35rem .85rem;margin:.25rem .25rem 0 0;
}

/* ── VISION ── */
.milestone-grid{
display:grid;grid-template-columns:repeat(3,1fr);
gap:1px;background:var(--border);border:1px solid var(--border);
border-radius:12px;overflow:hidden;
}
@media(max-width:600px){.milestone-grid{grid-template-columns:1fr}}
.milestone-card{
background:var(--surface);
padding:2rem;
}
.milestone-period{
font-size:11px;letter-spacing:.1em;color:var(--subtle);
text-transform:uppercase;margin-bottom:.5rem;
}
.milestone-phase{
font-size:13px;font-weight:500;margin-bottom:1rem;
padding-bottom:.75rem;border-bottom:1px solid var(--border);
}
.milestone-body{font-size:13px;color:var(--muted);line-height:1.8}

/* ── HOBBIES ── */
.hobby-grid{
display:grid;grid-template-columns:1fr 1fr;gap:1rem;
}
@media(max-width:600px){.hobby-grid{grid-template-columns:1fr}}
.hobby-card{
background:var(--surface);border:1px solid var(--border);
border-radius:12px;padding:1.5rem;
}
.hobby-name{font-weight:500;margin-bottom:.5rem}
.hobby-body{font-size:13px;color:var(--muted);line-height:1.8}

/* ── FOOTER ── */
footer{
border-top:1px solid var(--border);
padding:3rem 2rem;
text-align:center;
font-size:12px;color:var(--subtle);
letter-spacing:.05em;
}
.footer-tagline{
font-family:'DM Serif Display',serif;
font-style:italic;
font-size:1.3rem;color:var(--muted);
margin-bottom:1rem;
}

/* ── DIVIDER ── */
.section-divider{
max-width:900px;margin:0 auto;
height:1px;background:var(--border);
}
</style>
</head>
<body>

<nav>
  <a href="#" class="nav-brand">Career Vision Sheet</a>
  <ul class="nav-links">
    <li><a href="#history">History</a></li>
    <li><a href="#purpose">Purpose</a></li>
    <li><a href="#strengths">Strengths</a></li>
    <li><a href="#capital">Capital</a></li>
    <li><a href="#vision">Vision</a></li>
  </ul>
</nav>

<div class="hero">
  <p class="hero-eyebrow">Career Vision Sheet · Produced by Xbet</p>
  <h1 class="hero-name">小野 <em>慶介</em></h1>
  <p class="hero-tagline">
    自分の人生の「地図」を自ら描き、迷いなく<br>
    「人生の主導権」を握れる人を増やす。
  </p>
  <p class="hero-meta">Ver 1.0 · 2026/2/16</p>
  <div class="scroll-hint">
    <span>Scroll</span>
    <svg viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M8 3v10M3 9l5 5 5-5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
  </div>
</div>

<div class="toc-section">
  <div class="toc-grid">
    <a href="#history" class="toc-item">
      <span class="toc-num">01</span>
      <div><div class="toc-label">経歴サマリ</div><div class="toc-en">Life History</div></div>
    </a>
    <a href="#purpose" class="toc-item">
      <span class="toc-num">02</span>
      <div><div class="toc-label">大切にしていること</div><div class="toc-en">Purpose · Mission · Vision · Value</div></div>
    </a>
    <a href="#strengths" class="toc-item">
      <span class="toc-num">03</span>
      <div><div class="toc-label">資質・行動特性</div><div class="toc-en">Strengths</div></div>
    </a>
    <a href="#capital" class="toc-item">
      <span class="toc-num">04</span>
      <div><div class="toc-label">キャリア資産</div><div class="toc-en">Career Capital</div></div>
    </a>
    <a href="#vision" class="toc-item">
      <span class="toc-num">05</span>
      <div><div class="toc-label">キャリアビジョン</div><div class="toc-en">Career Vision</div></div>
    </a>
  </div>
</div>

<div class="section-divider"></div>

<section id="history">
  <div class="section-header">
    <span class="section-num">01</span>
    <div class="section-title-block">
      <div class="section-en">Life History</div>
      <h2 class="section-ja">経歴サマリ</h2>
    </div>
  </div>

  <div class="timeline">
    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-period">1996〜 幼少期</div>
      <div class="timeline-concept">プロ意識の原体験</div>
      <div class="timeline-body">岡山県出身。1階が歯科医院・2階が自宅という職住一体の環境で育つ。両親ともに歯科医師として働く背中を日常的に見て過ごす。小1で岡山〜宇都宮の一人旅を完遂し、自律心の基礎を築く。</div>
      <div class="timeline-values">
        <strong>培われた価値観：</strong>プロ意識の刷り込み—責任ある立場で成果を出すことが「当たり前」という基準が醸成される。圧倒的な自律心—自分のことは自分で調べ、判断し、目的地へ到達する「人生のオーナーシップ」の獲得。
      </div>
      <div class="timeline-tags"><span class="tag">#自律</span><span class="tag">#プロ意識</span></div>
    </div>

    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-period">2002〜 小学校</div>
      <div class="timeline-concept">戦略的公文攻略 · ビジネス感度の芽生え</div>
      <div class="timeline-body">「早く遊びたい」という動機からゴール逆算で小5に数学高校課程を完遂。実家の歯科医院の駐車場の埋まり具合を見て経営状況を子供ながら察知。</div>
      <div class="timeline-values">
        <strong>培われた価値観：</strong>生産性への執着—限られた時間で成果を最大化し、余白を確保する仕組み化の視点。高い自己効用感—戦略を立てて動けば、どんな高い壁も攻略できるという自信。
      </div>
      <div class="timeline-tags"><span class="tag">#戦略思考</span><span class="tag">#逆算</span></div>
    </div>

    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-period">2012〜 高校</div>
      <div class="timeline-concept">自ら環境を再設定</div>
      <div class="timeline-body">15歳で親元を離れ入寮。野球一辺倒のリスクを避け、文武両道を徹底。マルチオプション戦略—野球推薦で入学しつつ「歯科医継承」「大学進学」複数の選択肢を同時保持。</div>
      <div class="timeline-values">
        <strong>培われた価値観：</strong>環境設定の重要性—理想を叶えるために、自ら住む場所や付き合う人間を「配置し直す」実行力。リスクヘッジの思考—一つの手段に固執せず、常に「次の一手」を残しながら勝負するバランス感覚。
      </div>
      <div class="timeline-tags"><span class="tag">#環境設定</span><span class="tag">#リスクヘッジ</span></div>
    </div>

    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-period">2015〜 大学前半</div>
      <div class="timeline-concept">ビジネスへの「仮置き」· 起業家精神の醸成</div>
      <div class="timeline-body">起業を前提に関西学院大学商学部を選択。経営者の子息が集まるゼミで日々ビジネスプランを練り、教授への投資直談判・VC訪問など学生の枠を超えた活動を展開。</div>
      <div class="timeline-values">
        <strong>培われた価値観：</strong>ビジネスの定数化—働く＝会社員ではなく事業を創ることが当たり前という環境への適合。能動的な巻き込み力—アイデアを形にするため、大人や専門家を恐れずに動かす実行力。
      </div>
      <div class="timeline-tags"><span class="tag">#起業家精神</span><span class="tag">#一次情報</span></div>
    </div>

    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-period">2020〜 リクルート</div>
      <div class="timeline-concept">どん底からのハック · 「個のハック」を「組織の勝利」へ</div>
      <div class="timeline-body">コロナ禍で観光業ビジネスが頓挫。コールセンターで3,700人中全国1位を獲得。リクルート入社後も即MVP獲得。ヒト・コト両輪での組織リード。</div>
      <div class="timeline-values">
        <strong>培われた価値観：</strong>数値をハックすれば逆境は突破できる。ナレッジは共有してこそ価値がある—勝利のロジックを移植し組織全体の打点を上げることへのやりがい。
      </div>
      <div class="timeline-tags"><span class="tag">#ポジショニング</span><span class="tag">#組織開発</span></div>
    </div>

    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-period">2025〜 キャディ株式会社</div>
      <div class="timeline-concept">高難易度への挑戦と、構造的課題への再会</div>
      <div class="timeline-body">製造業DXのキャディで自己能力を再検証。超優秀な集団の中でも「キャリアのゴール設計を誰も教えてくれない」という構造的課題を理解。</div>
      <div class="timeline-values">
        <strong>培われた価値観：</strong>「コト」への熱狂だけでは人は真に解放されない。組織の成果と個人の納得感を両立させるにはロジックによる人生の棚卸が不可欠。
      </div>
      <div class="timeline-tags"><span class="tag">#組織変革</span><span class="tag">#キャリア自律</span></div>
    </div>

    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-period">2026〜 Xbet</div>
      <div class="timeline-concept">人が真に輝ける場所を支援したい</div>
      <div class="timeline-body">濱上さんのビジョンへの共鳴。「キャリアについて、企業/個人の意思決定（マッチング）の精度を極限まで高まる社会にしたい」という使命感を持って入社。</div>
      <div class="timeline-tags"><span class="tag">#理想の実現</span><span class="tag">#Xbet</span></div>
    </div>
  </div>
</section>

<div class="section-divider"></div>

<section id="purpose">
  <div class="section-header">
    <span class="section-num">02</span>
    <div class="section-title-block">
      <div class="section-en">Purpose · Mission · Vision · Value</div>
      <h2 class="section-ja">大切にしていること</h2>
    </div>
  </div>

  <div style="margin-bottom:3rem">
    <p style="font-size:11px;letter-spacing:.1em;color:var(--subtle);text-transform:uppercase;margin-bottom:1.5rem">My Purpose — 人生の目的</p>
    <p class="purpose-headline">自分の人生の「地図」を自ら描き、迷いなく「人生の主導権」を握れる人を増やす。</p>
    <p class="purpose-body">人生は、自らの知性と意志で最高の航路を描き出す「自由な旅」である。誰かに用意された答えや、組織の都合に人生のハンドルを委ねるのではなく、誰もが「自分だけの成功の地図」を手に、自律的に未来を切り拓ける社会を創りたい。</p>
  </div>

  <div class="mv-grid" style="margin-bottom:3rem">
    <div class="mv-card">
      <div class="mv-card-label">Vision — 目指す景色</div>
      <div class="mv-card-heading">誰もが自らの「人生の設計者」となり、自律的に未来を切り拓く社会</div>
      <div class="mv-card-body">「どうなるか不安」という状態を、「どう組み立てるかワクワクする」というクリエイティブな状態に変えたい。</div>
    </div>
    <div class="mv-card">
      <div class="mv-card-label">Mission — 具体的な手段</div>
      <div class="mv-card-heading">人生の意思決定精度を最大化させるための「自律的航路」の支援</div>
      <div class="mv-card-body">キャリア3.0時代の「地図」を渡し、最高の一歩を後押しする。</div>
    </div>
  </div>

  <div>
    <p style="font-size:11px;letter-spacing:.1em;color:var(--subtle);text-transform:uppercase;margin-bottom:1.5rem">My Value — 行動の指針</p>
    <div class="value-list">
      <div class="value-item"><span class="value-num">1</span><div><div class="value-heading">「本質」を射抜き、起点とする</div><div class="value-body">最短距離で真の目的を見抜きに行く。</div></div></div>
      <div class="value-item"><span class="value-num">2</span><div><div class="value-heading">実行可能な「攻略の地図」を設計する</div><div class="value-body">戦略的にインパクトと難易度をコントロールする。</div></div></div>
      <div class="value-item"><span class="value-num">3</span><div><div class="value-heading">決断精度を支える「冷徹な誠実さ」</div><div class="value-body">相手の自律的な意思決定をプロデュースする。</div></div></div>
      <div class="value-item"><span class="value-num">4</span><div><div class="value-heading">「自律の体現者」であり続ける</div><div class="value-body">誰よりも自分自身の人生をハックし続ける。</div></div></div>
    </div>
  </div>
</section>

<div class="section-divider"></div>

<section id="strengths">
  <div class="section-header">
    <span class="section-num">03</span>
    <div class="section-title-block">
      <div class="section-en">Strengths</div>
      <h2 class="section-ja">資質・行動特性</h2>
    </div>
  </div>
  <div class="trait-block">
    <div class="trait-label">自己欲求 (Want to)</div>
    <div class="trait-headline">構造の全貌を解明し、不確かな仮説を「必勝の型」へと磨き上げること</div>
    <div class="trait-body">点在する変数を組み合わせて独自の勝利アルゴリズムを構築することに熱狂する内発的エネルギー。</div>
  </div>
  <div class="mp-grid">
    <div class="mp-card">
      <div class="mp-header good">得意な動名詞</div>
      <div class="mp-items">
        <div class="mp-item">仕組みを解読すること</div>
        <div class="mp-item">仮説を研磨すること</div>
        <div class="mp-item">逆算して描くこと</div>
        <div class="mp-item">ロジックを移植すること</div>
      </div>
    </div>
    <div class="mp-card">
      <div class="mp-header bad">苦手な動名詞</div>
      <div class="mp-items">
        <div class="mp-item">決まった型を守ること</div>
        <div class="mp-item">空気に合わせること</div>
        <div class="mp-item">言われた通りに受容すること</div>
        <div class="mp-item">停滞を許容すること</div>
      </div>
    </div>
  </div>
</section>

<div class="section-divider"></div>

<section id="capital">
  <div class="section-header">
    <span class="section-num">04</span>
    <div class="section-title-block">
      <div class="section-en">Career Capital</div>
      <h2 class="section-ja">キャリア資産</h2>
    </div>
  </div>
  <div class="capital-section">
    <div class="capital-title">専門領域 (Expertise)</div>
    <div style="margin-bottom:1rem">
      <span class="expertise-badge">「自律的キャリア設計」の専門家</span>
      <span class="expertise-badge">「リソース最適化」のプロデューサー</span>
    </div>
    <p style="font-size:13px;color:var(--muted);line-height:1.8">求人・営業・心理の知識を統合し、個人の人生に「地図」を授けるプロフェッショナル。</p>
  </div>
</section>

<div class="section-divider"></div>

<section id="vision">
  <div class="section-header">
    <span class="section-num">05</span>
    <div class="section-title-block">
      <div class="section-en">Career Vision</div>
      <h2 class="section-ja">キャリアビジョン</h2>
    </div>
  </div>
  <div class="milestone-grid">
    <div class="milestone-card">
      <div class="milestone-period">短期 1〜3年</div>
      <div class="milestone-phase">専門性を高める</div>
      <div class="milestone-body">「意思決定支援のプロフェッショナル」として確固たる地位を築く。</div>
    </div>
    <div class="milestone-card">
      <div class="milestone-period">中期 3〜5年</div>
      <div class="milestone-phase">仕組みの構築</div>
      <div class="milestone-body">企業の内部情報を可視化し、個人が事実で選べるプラットフォームを構築。</div>
    </div>
    <div class="milestone-card">
      <div class="milestone-period">長期 5〜10年</div>
      <div class="milestone-phase">社会実装</div>
      <div class="milestone-body">キャリア選択の「情報の非対称性」を解消し、誰もが迷いなく決断できる社会を実現。</div>
    </div>
  </div>
</section>

<footer>
  <p class="footer-tagline">Bet on Own Happiness</p>
  <p>©2024 Xbet inc. — CareerVisionSheet v1.0</p>
</footer>

</body>
</html>

</details>
STEP 2：GitHub で公開する
 * GitHubにログイン: GitHub にアクセスし、アカウントをお持ちでなければ作成します。
 * 新しいリポジトリを作成:
   * 右上の「＋」アイコンから [New repository] を選択。
   * Repository name: career-vision など好きな英数字を入力。
   * Public（公開）が選択されていることを確認。
   * 一番下の [Create repository] をクリック。
 * ファイルをアップロード:
   * 画面中央にある「uploading an existing file」というリンクをクリック。
   * 先ほど保存した index.html をドラッグ＆ドロップで枠の中に入れます。
   * 画面下の [Commit changes] ボタンを押します。
 * Webサイト化（GitHub Pages）の設定:
   * リポジトリの画面上部にある [Settings] タブをクリック。
   * 左側のメニューから [Pages] をクリック。
   * 「Build and deployment」セクションの Branch が main (または master)、フォルダが / (root) になっていることを確認し、[Save] ボタンを押します。
STEP 3：サイト確認
 * 数分待つと、同じ [Pages] 画面の上部に 「Your site is live at...」 とURLが表示されます。
 * そのURLをクリックすれば、あなたのビジョンシートが世界中に公開されています！
💡 プロ風に見せるための「仕上げ」
GitHub Pagesでの公開後、以下の工夫をするとさらに信頼感が増します。
 * 独自ドメインの設定: もし ono-keisuke.com などのドメインをお持ちなら、Settingsから紐付け可能です。
 * SNSでのシェア: 公開されたURLをX（旧Twitter）やLinkedIn、名刺のQRコードに載せましょう。「自分の人生をハックし、地図を描く」という小野さんの哲学が、一番伝わりやすい形になります。
もし途中で「エラーが出た」「画面が白くなった」などあれば、すぐに教えてください。修正をお手伝いします！
