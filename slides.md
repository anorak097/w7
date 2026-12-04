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
            <h2>單板電腦是將一台電腦所需的所有元件都集成在一塊電路板上，通常包括處理器、記憶體、儲存裝置、輸入輸出介面等。<br>來自英國的樹莓派基金會開發的<span style="background:#FFE45E; color:black;">樹莓派 <logos:raspberry-pi/> (Raspberry Pi) 就是一款經典的單板電腦</span>。</h2>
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

---
transition: slide-left
layout: top-title
color: dark
---

::title::

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>TonyPi 介紹</span><span style="font-size: 2rem; color: gray;">或是叫 AI 終結者2.0</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 45%; padding-right: 20px; box-sizing: border-box;">
            <h2>一台<span style="background:#FFE45E; color:black;">以樹莓派 4B (4GB 版本) 為核心的人形機器人</span>，以 <span style="background:#FFE45E; color:black;">16 顆串列匯流排伺服馬達</span>實現 16 <span style="background:#FFE45E; color:black;">自由度 (Degrees of Freedom, DoF)</span> 的肢體動作，並以 2 顆數位伺服馬達控制視訊鏡頭轉動，同時<span style="background:#FFE45E; color:black;">整合馬達擴充板與充電式鋰電池</span>，成為一體化設計。</h2>
		</div>
        <div style="width: 55%; box-sizing: border-box; text-align: center;">
            <img src = "./public/TonyPi_Servos_Control_GUI.png">TonyPi 的伺服馬達控制介面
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
   <span>控制方式</span><span style="font-size: 2rem; color: gray;">VNC Viewer</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 45%; padding-right: 20px; box-sizing: border-box;">
            <h2>VNC Viewer（Virtual Network Computing）是常見的遠端桌面控制工具，可用來遠端操作 TonyPi。<br><br>1. 開機後，連上 TonyPi 的 AP（即 Wi-Fi 名稱，為機體背後貼的編號）<br>2. 連線後，打開 <span style="background:#FFE45E; color:black;">VNC Viewer</span></h2>
		</div>
        <div style="width: 55%; box-sizing: border-box; text-align: center;">
            <img src = "./public/VNC_Viewer.png">VNC Viewer 的遠端桌面控制介面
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
   <span>控制方式</span><span style="font-size: 2rem; color: gray;">新增連線</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 45%; padding-right: 20px; box-sizing: border-box;">
            <h2>1. 打開 VNC Viewer<br>2. 在上方輸入欄填入 IP 位址：<br><span style="background:#FFE45E; color:black;">192.168.149.1</span></h2>
		</div>
        <div style="width: 55%; box-sizing: border-box; text-align: center;">
            <img src = "./public/VNC_Viewer_1.png">新增 VNC Viewer 的連線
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
   <span>控制方式</span><span style="font-size: 2rem; color: gray;">連線登入</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 55%; padding-right: 20px; box-sizing: border-box;">
            <h2>輸入完成後，會出現連線驗證畫面，請依序填入：<br><br>Username：<span style="background:#FFE45E; color:black;">pi</span><br>Password：<span style="background:#FFE45E; color:black;">raspberry</span></h2>
		</div>
        <div style="width: 45%; box-sizing: border-box; text-align: center;">
            <img src = "./public/VNC_Viewer_2.png">樹莓派預設的登入帳號與密碼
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
   <span>控制方式</span><span style="font-size: 2rem; color: gray;">連線成功畫面</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>登入成功後，TonyPi 的桌面環境會像這樣。</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/TonyPi_Desktop.png">TonyPi 的桌面環境
		</div>
	</div>
</div>

---
transition: slide-left
layout: side-title
side: left
titlewidth: is-4
align: rm-lm
color: dark
---

::title::

<h1 style="font-size: 4rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>動作邏輯</span><span style="font-size: 2rem; color: gray;"></span>
</h1>

::content::

<div style="width: 100%; box-sizing: border-box; text-align: center; display: flex; flex-direction: column; align-items: center; gap: 14px;">
  <div style="font-size: 1.4rem; font-weight: bold;">每個動作由三個參數定義</div>
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; width: 100%;">
    <div style="padding: 12px 4px; border-radius: 8px; background: rgba(255,255,255,0.1);">
      <div style="font-size: 0.9rem; opacity: 0.6;">1</div>
      <div style="font-size: 1.15rem; font-weight: bold;">伺服馬達編號</div>
    </div>
    <div style="padding: 12px 4px; border-radius: 8px; background: rgba(255,255,255,0.1);">
      <div style="font-size: 0.9rem; opacity: 0.6;">2</div>
      <div style="font-size: 1.15rem; font-weight: bold;">動作時間</div>
    </div>
    <div style="padding: 12px 4px; border-radius: 8px; background: rgba(255,255,255,0.1);">
      <div style="font-size: 0.9rem; opacity: 0.6;">3</div>
      <div style="font-size: 1.15rem; font-weight: bold;">結束角度</div>
    </div>
  </div>
  <div style="font-size: 1.6rem; opacity: 0.7;">↓</div>
  <div style="font-size: 1.4rem; font-weight: bold;">封裝於圖形化使用者介面（GUI）</div>
  <div style="font-size: 1.6rem; opacity: 0.7;">↓</div>
  <div style="font-size: 1.4rem; font-weight: bold;">將動作儲存為 .d6a 動作檔，之後只要呼叫檔名，<br>就能讀取並執行一連串動作指令</div>
</div>

---
transition: slide-left
layout: top-title
color: dark
---

::title::

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>編輯動作 (Ⅰ)</span><span style="font-size: 2rem; color: gray;">動作調整</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>首先在桌面上找到「動作編輯器」，動作編輯器是將，前面提到的動作參數讀取與編輯做成圖形化介面的圖形使用者介面 (Graphical User Interface, GUI)。</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab1-1.png">動作編輯器在桌面上的位置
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
   <span>編輯動作 (Ⅱ)</span><span style="font-size: 2rem; color: gray;">動作調整</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>左鍵點兩次動作編輯器圖示，選擇「在終端機中執行」</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab1-2.png">選擇「在終端機中執行」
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
   <span>編輯動作 (Ⅲ)</span><span style="font-size: 2rem; color: gray;">動作調整</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>1.<br>選擇「打開動作文件」</h2>
            <h2>2.<br>找到「stand.d6a」</h2>
            <h2>3.<br>選擇「Open」</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab1-3.png">找出原廠預設的動作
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
   <span>編輯動作 (Ⅳ)</span><span style="font-size: 2rem; color: gray;">動作調整</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>Index 是代表動作拆分的片段動作編號。<br>Time 是指定動作的執行時間，單位為毫秒。<br>ID: 1~16 分別代表左圖中的 16 個串列匯流排伺服馬達目標角度。</h2><h2>點選下方「運行」執行當前動作</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab1-4.png">操作介面細節
		</div>
	</div>
</div>

---
transition: slide-left
layout: section
color: dark
---

<h1 style="font-size: 2.5rem; font-weight: bold;">實作體驗 #1</h1>
<h1 style="font-size: 5rem; margin-top: 0px; font-weight: bold;">編輯動作</h1>
<h1 style="font-size: 2.5rem; font-weight: bold;">以動作編輯器編輯一個揮手動作，並取名為Wave_1205.d6a</h1>

---
transition: slide-left
layout: side-title
side: left
titlewidth: is-4
align: rm-lm
color: dark
---

::title::

<h1 style="font-size: 4rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>鏡頭邏輯</span><span style="font-size: 2rem; color: gray;"></span>
</h1>

::content::

<div style="width: 100%; box-sizing: border-box; text-align: center; display: flex; flex-direction: column; align-items: center; gap: 14px;">
  <div style="font-size: 1.4rem; font-weight: bold;">鏡頭畫面交由 OpenCV 處理</div>
  <div style="font-size: 1.6rem; opacity: 0.7;">↓</div>
  <div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; width: 100%;">
    <div style="padding: 14px 8px; border-radius: 8px; background: rgba(255,255,255,0.1);">
      <div style="font-size: 0.9rem; opacity: 0.6;">功能一</div>
      <div style="font-size: 1.25rem; font-weight: bold; margin: 4px 0 6px;">顏色辨識</div>
      <div style="font-size: 1rem;">以不同參數的 Mask<br>篩選出指定顏色</div>
    </div>
    <div style="padding: 14px 8px; border-radius: 8px; background: rgba(255,255,255,0.1);">
      <div style="font-size: 0.9rem; opacity: 0.6;">功能二</div>
      <div style="font-size: 1.25rem; font-weight: bold; margin: 4px 0 6px;">物件辨識</div>
      <div style="font-size: 1rem;">以訓練好的視覺模型<br>辨識畫面中的物件</div>
    </div>
  </div>
  <div style="font-size: 1.6rem; opacity: 0.7;">↓</div>
  <div style="font-size: 1.4rem; font-weight: bold;">依辨識結果驅動伺服馬達，<br>達成追蹤目標的效果</div>
</div>

---
transition: slide-left
layout: top-title
color: dark
---

::title::

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>視訊鏡頭顏色辨識 (Ⅰ)</span><span style="font-size: 2rem; color: gray;">電腦視覺基礎</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>首先，在桌面上找到「LAB_Tool」。這是一套圖形化介面工具，整合了電腦視覺中的色彩空間轉換與二值化操作，並可控制伺服馬達調整鏡頭角度。</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab2-1.png">LAB_Tool 在桌面上的位置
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
   <span>視訊鏡頭顏色辨識 (Ⅱ)</span><span style="font-size: 2rem; color: gray;">電腦視覺基礎</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>左鍵點兩次 LAB_Tool 圖示，選擇「在終端機中執行」</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab2-2.png">LAB_Tool 執行方式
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
   <span>視訊鏡頭顏色辨識 (Ⅲ)</span><span style="font-size: 2rem; color: gray;">電腦視覺基礎</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>點擊「Connect」按鈕讓程式連接至視訊鏡頭。</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab2-3.png">LAB_Tool 鏡頭連線方式
		</div>
	</div>
</div>


---
transition: slide-left
layout: section
color: dark
---

<h1 style="font-size: 2.5rem; font-weight: bold;">實作體驗 #2</h1>
<h1 style="font-size: 5rem; margin-top: 0px; font-weight: bold;">調整顏色</h1>
<h1 style="font-size: 2.5rem; font-weight: bold;">拿出紅球並放置於畫面中，調整LAB_Tool中的參數以精確辨識紅色，並儲存。</h1>

---
transition: slide-left
layout: top-title
color: dark
---

::title::

<h1 style="font-size: 3rem; padding-top: 10px; padding-bottom: 10px; font-weight: bold;  display: flex; justify-content: space-between;">
   <span>人臉識別並互動 (Ⅰ)</span><span style="font-size: 2rem; color: gray;">邊緣視覺模型</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>首先，在檔案管理程式中找到 home → pi → TonyPi → Functions ，Functions 資料夾是原廠提供的函式庫。</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab3-1.png">原廠函式庫的內容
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
   <span>人臉識別並互動 (Ⅱ)</span><span style="font-size: 2rem; color: gray;">邊緣視覺模型</span>
</h1>

::content::

<div style="margin-bottom: 10px;">
    <div style="width: 100%; display: flex; box-sizing: border-box;">
        <div style="width: 30%; padding-right: 20px; box-sizing: border-box;">
            <h2>在 Functions 資料夾中，找到並開啟「FaceDetect.py」檔案，點擊執行按鈕。</h2>
		</div>
        <div style="width: 70%; box-sizing: border-box; text-align: center;">
            <img src = "./public/lab3-2.png">人臉辨識程式的執行方式
		</div>
	</div>
</div>

---
transition: slide-left
layout: section
color: dark
---

<h1 style="font-size: 2.5rem; font-weight: bold;">實作體驗 #3</h1>
<h1 style="font-size: 5rem; margin-top: 0px; font-weight: bold;">改變動作</h1>
<h1 style="font-size: 2.5rem; font-weight: bold;">在人臉辨識程式中，將「wave」改成「Wave_1205」以改變機器人找到人臉時的動作。</h1>

---
transition: slide-left
layout: section
color: dark
---

<h1 style="font-size: 2.5rem; font-weight: bold;">實作體驗 #4</h1>
<h1 style="font-size: 5rem; margin-top: 0px; font-weight: bold;">機器人踢球</h1>
<h1 style="font-size: 2.5rem; font-weight: bold;">在 Functions 資料夾中，找到並開啟「KickBall.py」檔案，點擊執行按鈕。</h1>