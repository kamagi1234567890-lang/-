<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>세계관 설정집</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@500;700&family=Noto+Sans+KR:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#f3f1ec; --panel:#ffffff; --ink:#1d2433; --muted:#6a7080; --line:#d9d6cc;
  --accent:#2f6f73; --accent-soft:#dcebea; --side:#1d2433; --side-ink:#e6e3d9;
  --serif:"Noto Serif KR","Nanum Myeongjo",serif; --sans:"Noto Sans KR","Malgun Gothic",sans-serif;
}
@media (prefers-color-scheme:dark){
  :root{--bg:#141a26; --panel:#1c2434; --ink:#e6e3d9; --muted:#9aa1b2; --line:#2e384d;
        --accent:#7cc4c0; --accent-soft:#233b45; --side:#0f141e; --side-ink:#d9d6cc;}
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.8 var(--sans)}
a{color:var(--accent)}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.layout{display:grid;grid-template-columns:280px 1fr;min-height:100vh}
aside{background:var(--side);color:var(--side-ink);padding:28px 20px;position:sticky;top:0;height:100vh;overflow:auto}
aside h1{font:700 22px/1.3 var(--serif);margin:0 0 4px;cursor:pointer}
aside .sub{font-size:13px;color:#9aa1b2;margin:0 0 20px}
#q{width:100%;padding:9px 12px;border:1px solid #3a455c;background:transparent;color:inherit;border-radius:6px;font:inherit;font-size:14px}
#q::placeholder{color:#8a91a3}
nav{margin-top:20px;display:flex;flex-direction:column;gap:2px}
nav button{all:unset;cursor:pointer;padding:7px 10px;border-radius:6px;font-size:15px;display:flex;justify-content:space-between}
nav button:hover{background:rgba(255,255,255,.07)}
nav button[aria-current=true]{background:var(--accent);color:#0f141e;font-weight:500}
nav .n{opacity:.6;font-size:13px}
main{padding:48px clamp(20px,5vw,64px);max-width:860px;width:100%}
main h2{font:700 30px/1.35 var(--serif);margin:0 0 8px}
.lead{color:var(--muted);margin:0 0 32px}
.list{display:grid;gap:12px}
.card{all:unset;display:block;cursor:pointer;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:16px 20px}
.card:hover{border-color:var(--accent)}
.card b{font:700 18px var(--serif);display:block}
.card span{color:var(--muted);font-size:14px}
.tag{display:inline-block;font-size:12.5px;background:var(--accent-soft);color:var(--accent);padding:1px 9px;border-radius:99px;margin:0 6px 6px 0}
article p{max-width:42em;margin:0 0 1.1em}
.facts{display:grid;grid-template-columns:auto 1fr;gap:6px 18px;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:16px 20px;margin:0 0 28px;font-size:15px}
.facts dt{color:var(--muted)} .facts dd{margin:0}
.back{all:unset;cursor:pointer;color:var(--accent);font-size:14px;margin-bottom:18px;display:inline-block}
.empty{color:var(--muted);padding:24px 0}
@media (max-width:820px){
  .layout{grid-template-columns:1fr}
  aside{position:static;height:auto;padding:20px}
  nav{flex-direction:row;flex-wrap:wrap;gap:6px}
  nav button{border:1px solid #3a455c}
}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<div class="layout">
  <aside>
    <h1 id="title" tabindex="0"></h1>
    <p class="sub" id="subtitle"></p>
    <input id="q" type="search" placeholder="설정 검색" aria-label="설정 검색">
    <nav id="nav" aria-label="분류"></nav>
  </aside>
  <main id="main"></main>
</div>

<script>
/* =====================================================================
   여기만 고치면 됩니다.
   1) SITE: 사이트 이름과 한 줄 소개
   2) CATS: 분류 목록 (id는 영문, name은 화면에 보이는 이름)
   3) ENTRIES: 설정 항목. 아래 예시를 복사해서 늘려가세요.
      - id: 영문/숫자 (다른 항목과 겹치면 안 됨)
      - cat: 위 분류의 id
      - facts: 표로 보이는 짧은 정보 (없으면 빼도 됨)
      - body: 문단 배열. 다른 항목을 링크하려면 [[항목id]] 라고 쓰기
   ===================================================================== */
const SITE = { title: "세계관 설정집", subtitle: "(여기에 세계 이름이나 한 줄 소개)" };

const CATS = [
  { id: "overview", name: "세계 개요" },
  { id: "geo",      name: "지리" },
  { id: "race",     name: "종족" },
  { id: "faction",  name: "세력·국가" },
  { id: "person",   name: "인물" },
  { id: "history",  name: "역사" },
  { id: "system",   name: "마법·기술" },
  { id: "term",     name: "용어집" }
];

const ENTRIES = [
  { id: "world", cat: "overview", title: "세계 한눈에 보기",
    summary: "이 세계의 핵심 설정을 요약한 문서",
    facts: { "세계 이름": "(예시) 아르카디아", "장르": "(예시) 다크 판타지", "시대": "(예시) 제3시대 412년" },
    body: ["이곳에 세계관의 가장 큰 그림을 적으세요. 이 세계는 어떤 곳이고, 무엇이 특별한가요?",
           "다른 설정으로 연결하려면 이렇게 씁니다. 수도는 [[capital]], 주요 종족은 [[elves]]입니다."] },

  { id: "capital", cat: "geo", title: "(예시) 은빛항",
    summary: "대륙 동쪽 해안의 무역 도시",
    facts: { "위치": "동부 해안", "인구": "약 12만", "통치": "[[guild]]" },
    body: ["도시의 모습, 분위기, 중요한 장소를 적으세요.", "이 도시에서 일어난 사건은 [[war]]에서 볼 수 있습니다."] },

  { id: "elves", cat: "race", title: "(예시) 월영족",
    summary: "숲에서 살아가는 장수 종족",
    facts: { "수명": "약 400년", "거주지": "서부 숲", "특징": "야간 시력" },
    body: ["외형, 문화, 사회 구조, 다른 종족과의 관계를 적으세요."] },

  { id: "guild", cat: "faction", title: "(예시) 상인 연합",
    summary: "은빛항을 실질적으로 다스리는 상인 조직",
    facts: { "수장": "[[hero]]", "목적": "무역로 독점" },
    body: ["조직의 목표, 구성원, 내부 갈등, 다른 세력과의 관계를 적으세요."] },

  { id: "hero", cat: "person", title: "(예시) 세라 벨몬트",
    summary: "상인 연합의 젊은 수장",
    facts: { "나이": "34세", "소속": "[[guild]]", "종족": "인간" },
    body: ["성격, 과거, 목표, 비밀을 적으세요."] },

  { id: "war", cat: "history", title: "(예시) 해안 전쟁",
    summary: "제3시대 389년~395년, 항구 도시들의 분쟁",
    facts: { "기간": "389년 ~ 395년", "결과": "[[capital]]의 독립" },
    body: ["전쟁의 원인, 전개, 결과를 시간 순서대로 적으세요."] },

  { id: "magic", cat: "system", title: "(예시) 마나 공명",
    summary: "이 세계의 마법이 작동하는 원리",
    facts: { "대가": "체력 소모", "한계": "하루 3회" },
    body: ["마법이나 기술의 규칙, 한계, 대가를 적으세요. 규칙이 분명할수록 이야기가 탄탄해집니다."] },

  { id: "term1", cat: "term", title: "(예시) 새벽종",
    summary: "하루의 시작을 알리는 종소리, 또는 그 의식",
    body: ["이 세계에서만 쓰는 단어를 뜻과 함께 정리하세요."] }
];

/* ===================== 아래는 사이트 동작 코드 (수정 불필요) ===================== */
const $ = s => document.querySelector(s);
const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const byId = id => ENTRIES.find(e => e.id === id);
const link = s => esc(s).replace(/\[\[([^\]]+)\]\]/g, (m, id) => {
  const e = byId(id); return e ? `<a href="#e/${esc(id)}">${esc(e.title)}</a>` : esc(id);
});

let state = { cat: null, q: "" };

function renderNav(){
  $("#nav").innerHTML = `<button data-c="" aria-current="${!state.cat}">전체<span class="n">${ENTRIES.length}</span></button>` +
    CATS.map(c => `<button data-c="${c.id}" aria-current="${state.cat===c.id}">${esc(c.name)}<span class="n">${ENTRIES.filter(e=>e.cat===c.id).length}</span></button>`).join("");
}

function renderList(){
  const q = state.q.trim().toLowerCase();
  const items = ENTRIES.filter(e =>
    (!state.cat || e.cat === state.cat) &&
    (!q || (e.title + e.summary + (e.body||[]).join(" ")).toLowerCase().includes(q)));
  const cat = CATS.find(c => c.id === state.cat);
  $("#main").innerHTML = `<h2>${esc(cat ? cat.name : "전체 설정")}</h2>
    <p class="lead">${q ? `"${esc(state.q)}" 검색 결과 ${items.length}건` : `${items.length}개의 항목`}</p>
    <div class="list">${items.map(e => `<button class="card" data-e="${esc(e.id)}"><b>${esc(e.title)}</b><span>${esc(e.summary||"")}</span></button>`).join("") || '<p class="empty">일치하는 항목이 없습니다. 다른 단어로 검색해 보세요.</p>'}</div>`;
}

function renderEntry(e){
  const cat = CATS.find(c => c.id === e.cat);
  const facts = e.facts ? `<dl class="facts">${Object.entries(e.facts).map(([k,v]) => `<dt>${esc(k)}</dt><dd>${link(v)}</dd>`).join("")}</dl>` : "";
  const refs = ENTRIES.filter(o => o.id !== e.id && JSON.stringify(o).includes(`[[${e.id}]]`));
  $("#main").innerHTML = `<button class="back" data-back>← ${esc(cat ? cat.name : "목록")}으로 돌아가기</button>
    <article><h2>${esc(e.title)}</h2><p class="lead">${esc(e.summary||"")}</p>${facts}
    ${(e.body||[]).map(p => `<p>${link(p)}</p>`).join("")}
    ${refs.length ? `<p style="margin-top:32px">이 항목을 언급한 설정: ${refs.map(r => `<a href="#e/${esc(r.id)}">${esc(r.title)}</a>`).join(", ")}</p>` : ""}</article>`;
  document.title = e.title + " | " + SITE.title;
  window.scrollTo(0, 0);
}

function route(){
  const m = location.hash.match(/^#e\/(.+)$/);
  const e = m && byId(decodeURIComponent(m[1]));
  if (e){ state.cat = e.cat; renderNav(); renderEntry(e); }
  else { document.title = SITE.title; renderNav(); renderList(); }
}

$("#title").textContent = SITE.title;
$("#subtitle").textContent = SITE.subtitle;
$("#title").onclick = () => { state = {cat:null,q:""}; $("#q").value = ""; location.hash = ""; route(); };
$("#nav").onclick = ev => { const b = ev.target.closest("button"); if(!b) return;
  state.cat = b.dataset.c || null; location.hash = ""; route(); };
$("#q").oninput = ev => { state.q = ev.target.value; location.hash = ""; renderNav(); renderList(); };
$("#main").onclick = ev => {
  const c = ev.target.closest("[data-e]"); if (c) location.hash = "#e/" + c.dataset.e;
  if (ev.target.closest("[data-back]")) { location.hash = ""; route(); }
};
window.onhashchange = route;
route();
</script>
</body>
</html>
