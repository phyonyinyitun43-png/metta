<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>မေတ္တာသုတ် အဓိဋ္ဌာန်</title>
    <style>
        :root {
            --bg-color: #000000;
            --card-bg: #1a1a1a;
            --gold: #ffd700;
            --text-main: #ffffff;
            --text-sub: #b0b0b0;
            --accent: #4CAF50;
        }

        html, body {
            height: 100%; margin: 0; padding: 0;
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: 'Segoe UI', sans-serif;
            overflow: hidden;
            -webkit-user-select: none;
        }

        .app-container {
            display: flex; flex-direction: column;
            height: 100vh; width: 100vw;
        }

        header {
            padding: 15px; text-align: center;
            font-size: 1.2rem; font-weight: bold;
            color: var(--gold); border-bottom: 1px solid #333;
        }

        .main-content {
            flex: 1; overflow-y: auto;
            padding: 20px; -webkit-overflow-scrolling: touch;
        }

        .card {
            background: var(--card-bg); border-radius: 16px;
            padding: 20px; margin-bottom: 15px;
            text-align: center; border: 1px solid #333;
        }

        .progress-box {
            width: 100px; height: 100px;
            border: 4px solid var(--gold); border-radius: 50%;
            margin: 15px auto; display: flex;
            align-items: center; justify-content: center;
            font-size: 1.5rem; color: var(--gold);
        }

        .tap-circle {
            width: 170px; height: 170px;
            border-radius: 50%; border: 8px solid var(--gold);
            margin: 30px auto; display: flex;
            align-items: center; justify-content: center;
            font-size: 4rem; color: white; cursor: pointer;
            transition: 0.1s; -webkit-tap-highlight-color: transparent;
        }
        .tap-circle:active { transform: scale(0.9); background: rgba(255, 215, 0, 0.1); }
        .tap-circle.disabled { border-color: #444; color: #444; }

        .btn-action {
            width: 100%; padding: 16px;
            background: #333; border: 1px solid #555;
            color: white; border-radius: 12px;
            font-size: 1rem; font-weight: bold; margin-top: 10px;
        }
        .btn-action:disabled { opacity: 0.5; }

        .nav-bar {
            height: 70px; background: #111;
            display: flex; justify-content: space-around;
            align-items: center; border-top: 1px solid #333;
            padding-bottom: env(safe-area-inset-bottom);
        }

        .nav-tab { color: var(--text-sub); text-align: center; font-size: 0.75rem; flex: 1; }
        .nav-tab.active { color: var(--gold); }

        .scripture-text {
            line-height: 2; font-size: 1.1rem; text-align: left;
            color: #f0f0f0; white-space: pre-line;
        }
        
        .hide { display: none; }
    </style>
</head>
<body>

<div class="app-container">
    <header id="app-title">ပင်မစာမျက်နှာ</header>

    <div class="main-content">
        <div id="home-screen">
            <div class="card">
                <p>အဓိဋ္ဌာန် အောင်မြင်မှု</p>
                <div class="progress-box" id="home-percent">0%</div>
                <h2 id="home-days">0 / 81 ရက်</h2>
                <p id="home-left" style="color: var(--text-sub); font-size: 0.9rem;">ကျန်ရှိရက် - 81 ရက်</p>
            </div>
            <button class="btn-action" id="start-btn" onclick="showScreen('counter')">ယနေ့အတွက် ရွတ်ဆိုမည်</button>
        </div>

        <div id="counter-screen" class="hide">
            <div style="text-align: center;">
                <div id="lotus-icon" style="font-size: 50px; display: none;">🪷</div>
                <h3 id="counter-status">မေတ္တာသုတ် (၉) ခေါက်</h3>
                <div class="tap-circle" id="tap-btn" onclick="handleTap()">0</div>
                <p id="finish-msg" style="color: var(--gold); font-weight: bold;"></p>
                <button class="btn-action" onclick="showScreen('home')">နောက်သို့</button>
            </div>
        </div>

        <div id="scripture-screen" class="hide">
            <div class="card">
                <div class="scripture-text">
                    ၁။ ယဿာနုဘာဝတော ယက္ခာ၊ နေဝ ဒဿေန္တိ ဘီသနံ။
                    ယဥှိ စေဝါနုယုဉ္ဇန္တော၊ ရတ္တိန္ဒိဝ မတန္ဒိတော။

                    ၂။ သုခံ သုပတိ သုတ္တော စ၊ ပါပံ ကိဉ္စိ န ပဿတိ။
                    ဧဝမာဒိဂုဏူပေတံ၊ ပရိတ္တံ တံ ဘဏာမ ဟေ။

                    ၃။ ကရဏီယ မတ္ထကုသလေန၊ ယန္တ သန္တံ ပဒံ အဘိသမေစ္စ။
                    သက္ကော ဥဇူ စ သုဟုဇူ စ၊ သုဝစော စဿ မုဒု အနတိမာနီ။

                    ၄။ သန္တုဿကော စ သုဘရော စ၊ အပ္ပကိစ္စော စ သလ္လဟုကဝုတ္တိ။
                    သန္တိန္ဒြိယော စ နိပကော စ၊ အပ္ပဂဗ္ဘော ကုလေသွနနုဂိဒ္ဓေါ။

                    ၅။ န စ ခုဒ္ဒ မာစရေ ကိဉ္စိ၊ ယေန ဝိညူ ပရေ ဥပဝဒေယျုံ။
                    သုခိနော ဝ အန္တိနော ဟောန္တု၊ သဗ္ဗသတ္တာ ဘဝန္တု သုခိတတ္တာ။

                    ၆။ ယေ ကေစိ ပါဏဘူတတ္ထိ၊ တသာ ဝါ ထာဝရာ ဝါ အနဝသေသာ။
                    ဒီဃာ ဝါ ယေ မဟန္တာ ဝါ၊ မဇ္ဈိမာ ရဿကာ အဏုကထူလာ။

                    ၇။ ဒိဋ္ဌာ ဝါ ယေဝ အဒိဋ္ဌာ၊ ယေ စ ဒူရေ ဝသန္တိ အဝိဒူရေ။
                    ဘူတာ ဝါ သမ္ဘဝေ သီ ဝါ၊ သဗ္ဗသတ္တာ ဘဝန္တု သုခိတတ္တာ။

                    ၈။ န ပရော ပရံ နိကုဗ္ဗေထ၊ နာတိမညေထ ကတ်ထစိ နံ ကိဉ်စိ။
                    ဗျာရောသနာ ပဋိဃသည၊ နာညမညဿ ဒုက္ခမိစ္ဆေယျ။

                    ၉။ မာတာ ယထာ နိယံ ပုတ္တ၊ မာယုသာ ဧကပုတ္တ မနုရက္ခေ။
                    ဧဝမ္ပိ သဗ္ဗဘူတေသု၊ မာနသံ ဘာဝယေ အပရိမာဏံ။

                    ၁၀။ မေတ္တဉ္စ သဗ္ဗလောကသ္မိံ၊ မာနသံ ဘာဝယေ အပရိမာဏံ။
                    ဥဒ္ဓံ အဓော စ တိရိယဉ္စ၊ အသမ္ဗာဓံ အဝေရ မသပတ္တံ။

                    ၁၁။ တိဋ္ဌံ စရံ နိသိန္နော ဝါ၊ သယာနော ဝါ ယာဝတဿ ဝိဂတမိဒ္ဓေါ။
                    ဧတံ သတိံ အဓိဋ္ေယျ၊ ဗြဟ္မ မေတံ ဝိဟာရ မိဓ မာဟု။

                    ၁၂။ ဒိဋ္ဌိဉ္စ အနုပဂမ္မ၊ သီလဝါ ဒဿနေန သမ္ပန္နော။
                    ကာမေသု ဝိနယ ဂေဓံ၊ န ဟိ ဇာတု ဂဗ္ဘသေယျံ ပုန ရေတီတိ။
                </div>
            </div>
        </div>

        <div id="history-screen" class="hide">
            <div id="history-list"></div>
        </div>
    </div>

    <nav class="nav-bar">
        <div class="nav-tab active" id="tab-home" onclick="showScreen('home')">🏠<br>ပင်မ</div>
        <div class="nav-tab" id="tab-scripture" onclick="showScreen('scripture')">📖<br>စာသား</div>
        <div class="nav-tab" id="tab-history" onclick="showScreen('history')">📜<br>မှတ်တမ်း</div>
    </nav>
</div>

<script>
    let db = JSON.parse(localStorage.getItem('MettaFinalDB')) || { days: 0, history: [], lastDate: "" };
    let sessionCount = 0;

    function save() { localStorage.setItem('MettaFinalDB', JSON.stringify(db)); }

    function showScreen(name) {
        ['home', 'counter', 'scripture', 'history'].forEach(s => {
            document.getElementById(s + '-screen').classList.add('hide');
        });
        document.getElementById(name + '-screen').classList.remove('hide');

        document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
        if(name !== 'counter') document.getElementById('tab-' + name).classList.add('active');

        const titles = { home: 'ပင်မစာမျက်နှာ', counter: 'ရွတ်ဆိုခြင်း', scripture: 'မေတ္တာသုတ်တော်', history: 'မှတ်တမ်း' };
        document.getElementById('app-title').innerText = titles[name];

        if(name === 'home') refreshHome();
        if(name === 'history') refreshHistory();
        if(name === 'counter') resetCounter();
    }

    function refreshHome() {
        const today = new Date().toLocaleDateString();
        const btn = document.getElementById('start-btn');
        if(db.lastDate === today) {
            btn.innerText = "ယနေ့အတွက် ပြီးစီးပါပြီ 🙏";
            btn.disabled = true;
        } else {
            btn.innerText = "ယနေ့အတွက် ရွတ်ဆိုမည်";
            btn.disabled = false;
        }
        document.getElementById('home-days').innerText = db.days + " / 81 ရက်";
        document.getElementById('home-left').innerText = "ကျန်ရှိရက် - " + (81 - db.days) + " ရက်";
        document.getElementById('home-percent').innerText = Math.min(100, Math.round((db.days/81)*100)) + "%";
    }

    function resetCounter() {
        sessionCount = 0;
        const btn = document.getElementById('tap-btn');
        btn.innerText = "0";
        btn.classList.remove('disabled');
        document.getElementById('lotus-icon').style.display = 'none';
        document.getElementById('finish-msg').innerText = "";
    }

    function handleTap() {
        if(sessionCount >= 9) return;
        sessionCount++;
        const btn = document.getElementById('tap-btn');
        btn.innerText = sessionCount;

        if(sessionCount === 9) {
            btn.classList.add('disabled');
            document.getElementById('lotus-icon').style.display = 'block';
            document.getElementById('finish-msg').innerText = "ယနေ့အတွက် အောင်မြင်ပါပြီ 🙏";
            completeDay();
        }
    }

    function completeDay() {
        const today = new Date().toLocaleDateString();
        if(db.lastDate === today) return;
        db.days++;
        db.lastDate = today;
        const now = new Date();
        db.history.unshift({
            time: now.toLocaleDateString() + " " + now.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'}),
            dayNum: db.days
        });
        save();
    }

    function refreshHistory() {
        const list = document.getElementById('history-list');
        list.innerHTML = db.history.length ? "" : "<p style='text-align:center; color:gray; margin-top:50px;'>မှတ်တမ်းမရှိသေးပါ</p>";
        db.history.forEach(item => {
            list.innerHTML += `<div class="card" style="text-align:left;">
                <div style="display:flex; justify-content:space-between; color:var(--text-sub); font-size:0.8rem;">
                    <span>ရက်မြောက် - ${item.dayNum}</span>
                    <span>ပြီးဆုံး</span>
                </div>
                <div style="color:var(--gold); font-size:1.1rem; margin:5px 0;">မေတ္တာသုတ်ရွတ်ဆိုခြင်း</div>
                <div style="color:var(--text-sub); font-size:0.75rem; border-top:1px solid #333; padding-top:5px;">${item.time}</div>
            </div>`;
        });
    }

    refreshHome();
</script>
</body>
</html>
