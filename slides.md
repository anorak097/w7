---
theme: neversink
routerMode: hash
title: \#8 邊緣人工智慧
class: text-center
transition: slide-left
comark: true
slide_info: false
neversink_slug: 'AI 概論與實作體驗 #8 邊緣人工智慧'
---

<h1 style="font-size: 2.5rem; font-weight: bold;">AI 概論與實作體驗</h1>
<h1 style="font-size: 5rem; margin-top: 0px; font-weight: bold;">#8 邊緣人工智慧</h1>

---
transition: slide-left
layout: iframe-right
url: https://wiki.hiwonder.com/projects/TonyPi/en/latest/docs/1.getting_ready.html#_1-1-tonypi-instruction
color: dark
---

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold; ">
   <span>邊緣 AI 範例</span><br><span style="font-size: 2rem; color: gray;">人形機器人</span>
</h1>
<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <h2><span style="background:#FFE45E; color:black;">邊緣人工智慧 (Edge AI)</span> 是指將人工智慧<span style="background:#FFE45E; color:black;">模型直接部署在邊緣設備上運行</span>，無須完全依賴雲端伺服器。<br>今天的主角，是一台以<span style="background:#FFE45E; color:black;">單板電腦 (Single Board Computer)</span> 為核心，具備視覺辨識與互動能力的人形機器人，正是邊緣人工智慧的典型應用。</h2>
	</div>
</div>

---
transition: slide-left
layout: top-title
color: dark
---

::title::

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>什麼是單板電腦</span><span style="font-size: 2rem; color: gray;">麻雀雖小，五臟俱全</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 50%; padding-right: 20px; box-sizing: border-box;">
            <h2>單板電腦是將一台電腦所需的所有元件都集成在一塊電路板上，通常包括處理器、記憶體、儲存裝置、輸入輸出介面等。<br>來自英國的樹莓派基金會開發的<span style="background:#FFE45E; color:black;">樹莓派 (Raspberry Pi) 就是一款經典的單板電腦</span>。</h2>
		</div>
        <div style="width: 50%; box-sizing: border-box; text-align: center;">
            <img src = "https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiKXYbWgpXWGvjR9KhUxMo-AMxS_DrpoOVYxWYEqBj1RrYF-kLTeAZArUcxfizDw8Pp6lqzGAgQYOvtPGN_c5rfSyNYjr15v1Zm_heNB9xmw0zaYGEwGtwkwIzY1xZwLYfFtKOxXrvc5Hit/s800/computer_single_board.png">
            樹莓派就是一款經典的單板電腦
		</div>
	</div>
</div>


---
transition: slide-left
layout: top-title
color: dark
---

::title::

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>什麼是 Linux <devicon:linux/></span><span style="font-size: 2rem; color: gray;">開源文化的典範</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2><span style="background:#FFE45E; color:black;">Linux</span> 是一個<span style="background:#FFE45E; color:black;">開源的作業系統</span>，它基於 Unix 設計。
            <br>樹莓派中的作業系統 - <span style="background:#FFE45E; color:black;">Raspberry Pi OS</span> (舊稱 Raspbian)，正是基於 Linux 其中一個著名的發行版 Debian 開發的。</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <a href="https://www.youtube.com/watch?v=MShbP3OpASA&t=2996s"><img src = "./public/Linus_Torvalds_at_Aalto_University_2012.png">Linux 開發者 Linus Torvalds 於 2012 年在 Aalto University 演講的名場面</a>  
		</div>
	</div>
</div>

---
transition: slide-left
layout: top-title
color: dark
---

::title::

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>什麼是 Python <devicon:python/></span><span style="font-size: 2rem; color: gray;">被廣泛使用的程式設計語言</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 60%; padding-right: 20px; box-sizing: border-box;">
            <h2><span style="background:#FFE45E; color:black;">Python 是一種高階程式語言</span>，以<span style="background:#FFE45E; color:black;">簡潔易讀的語法和強大的功能</span>著稱。<br>近年來，Python 憑藉完整的開發環境與生態系，在<span style="background:#FFE45E; color:black;">機器學習和資料科學領域</span>尤其受到青睞。</h2>
            <style>
  .tiobe-chart { max-width: 640px; margin: 0 auto; color: inherit; font-family: inherit; }
  .tiobe-chart h3 { margin: 0 0 4px; font-size: 1.15rem; font-weight: 600; }
  .tiobe-chart .tc-sub { margin: 0 0 18px; font-size: .85rem; opacity: .7; }
  .tiobe-chart ul { list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
  .tiobe-chart li { padding: 16px 8px; text-align: center; border-radius: 8px; background: rgba(128,128,128,.12); }
  .tiobe-chart li.tc-top { background: rgba(47,109,181,.16); outline: 2px solid #2f6db5; }
  .tiobe-chart .tc-rank { display: block; font-size: .8rem; opacity: .65; }
  .tiobe-chart .tc-name { display: block; margin: 4px 0 8px; font-weight: 600; font-size: 1.05rem; }
  .tiobe-chart .tc-val { display: block; font-size: 1.8rem; font-weight: 700; font-variant-numeric: tabular-nums; }
  .tiobe-chart figcaption { margin-top: 16px; font-size: .78rem; opacity: .65; line-height: 1.6; }
  .tiobe-chart a { color: inherit; }
  @media (max-width: 420px) {
    .tiobe-chart ul { gap: 8px; }
    .tiobe-chart .tc-val { font-size: 1.4rem; }
  }
</style>

<figure class="tiobe-chart" style="margin:0 auto;">
  <h3>TIOBE 程式語言指數前三名</h3>
  <p class="tc-sub">2026 年 11 月，評分（%）</p>
  <ul>
    <li class="tc-top">
      <span class="tc-rank">第 1 名</span>
      <span class="tc-name">Python</span>
      <span class="tc-val">20.86%</span>
    </li>
    <li>
      <span class="tc-rank">第 2 名</span>
      <span class="tc-name">C</span>
      <span class="tc-val">11.48%</span>
    </li>
    <li>
      <span class="tc-rank">第 3 名</span>
      <span class="tc-name">Java</span>
      <span class="tc-val">8.89%</span>
    </li>
  </ul>
  <figcaption>資料來源：<a href="https://www.tiobe.com/tiobe-index/" target="_blank" rel="noopener">TIOBE Index</a>（2026 年 11 月）。TIOBE 以搜尋引擎關注度衡量程式語言的熱門程度。</figcaption>
</figure>
		</div>
        <div style="width: 40%; box-sizing: border-box; text-align: center;">
            <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiVvmggwCv054s2Hv5PDeyWMAfF4rxCWhhJIct0SIzip29SNqprZcWRI_YTJ5x0zuyJZZoOSQG5JslwXjh9o45YBMeBSn-3FUGVwUyiWmp_NjmqMERBvX4yUV5XKll2zUYmdHCeBU2Hn-b0/s800/computer_punchcard_scientist.png">
            由於 Python 易讀易學，許多跨領域的科學家都選擇使用 Python 進行研究
        </div>
	</div>
</div>