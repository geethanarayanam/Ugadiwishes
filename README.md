<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ugadi Subhakankshalu 2026</title>
    <style>
        :root {
            --gold: #D4AF37;
            --maroon: #800000;
            --curtain-yellow: #FFD700;
            --beige: #F5F5DC;
        }

        body, html {
            margin: 0; padding: 0; width: 100%; height: 100%;
            overflow: hidden; font-family: 'Gautami', 'Arial', sans-serif;
        }

        /* --- SLIDE 1: RED BACKGROUND & CURTAINS --- */
        #slide-1 {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background-color: #B71C1C; /* Deep Red */
            z-index: 100; display: flex;
        }

        .curtain {
            width: 50%; height: 100%;
            background: var(--curtain-yellow);
            background-image: repeating-linear-gradient(to right, #FFD700, #FBC02D 40px, #FFD700 80px);
            box-shadow: inset 0 0 50px rgba(0,0,0,0.3);
            transition: transform 2s ease-in-out;
            z-index: 102;
        }
        .left-curtain { transform-origin: left; border-right: 2px solid #B8860B; }
        .right-curtain { transform-origin: right; border-left: 2px solid #B8860B; }

        .open .left-curtain { transform: translateX(-100%); }
        .open .right-curtain { transform: translateX(100%); }

        #gold-btn {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            width: 150px; height: 150px; border-radius: 50%;
            background: radial-gradient(circle, #FFF2CC, var(--gold));
            border: 5px solid white; color: var(--maroon);
            font-size: 1.2rem; font-weight: bold; cursor: pointer;
            z-index: 105; box-shadow: 0 0 30px rgba(0,0,0,0.5);
            transition: 0.3s;
        }
        #gold-btn:hover { scale: 1.1; box-shadow: 0 0 50px var(--gold); }

        /* --- SLIDE 2: BEIGE BACKGROUND --- */
        #slide-2 {
            width: 100%; height: 100%;
            background-color: var(--beige);
            display: flex; flex-direction: column; align-items: center;
            justify-content: center; position: relative;
        }

        #om-symbol {
            font-size: 120px; color: var(--maroon); cursor: pointer;
            transition: 0.5s; z-index: 10;
            text-shadow: 2px 2px 10px rgba(0,0,0,0.1);
        }
        #om-symbol:hover { transform: scale(1.1); color: #E65100; }

        #wishes-text {
            display: none; text-align: center; color: var(--maroon);
            animation: fadeIn 2s forwards; z-index: 11;
        }
        #wishes-text h1 { font-size: 3.5rem; margin: 20px; line-height: 1.5; }

        /* THE BELL */
        #temple-bell {
            font-size: 80px; cursor: pointer; margin-top: 20px;
            animation: swing 2s ease-in-out infinite;
            transform-origin: top center; z-index: 12;
        }
        @keyframes swing { 0%, 100% { transform: rotate(-10deg); } 50% { transform: rotate(10deg); } }

        /* --- ANIMATIONS --- */
        .mango {
            position: absolute; top: -60px; font-size: 40px;
            animation: fall linear forwards; z-index: 5;
        }
        @keyframes fall { to { transform: translateY(110vh) rotate(360deg); } }

        #cuckoo-bird {
            position: absolute; font-size: 60px; top: 10%; left: -100px;
            display: none; z-index: 20;
        }
        .fly-anim { animation: fly-across 6s linear forwards; display: block !important; }
        @keyframes fly-across { to { left: 110%; } }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        
        .green-leaves {
            position: absolute; bottom: 0; width: 100%; display: flex;
            justify-content: space-around; font-size: 40px; padding: 10px;
        }
    </style>
</head>
<body>

    <audio id="bellSound" src="https://assets.mixkit.co/active_storage/sfx/2034/2034-preview.mp3"></audio>
    <audio id="cuckooSound" src="https://assets.mixkit.co/active_storage/sfx/1018/1018-preview.mp3"></audio>

    <div id="slide-1">
        <div class="curtain left-curtain"></div>
        <button id="gold-btn" onclick="openCurtains()">సుభోదయం</button>
        <div class="curtain right-curtain"></div>
    </div>

    <div id="slide-2">
        <div id="om-symbol" onclick="revealWishes()">ॐ</div>
        
        <div id="wishes-text">
            <h1>నీకు మరియు మీ కుటుంబ సభ్యులకు</h1>
            <h1 style="color: #2E7D32;">శ్రీ పరాభవ నామ ఉగాది శుభాకాంక్షలు!</h1>
        </div>

        <div id="temple-bell" onclick="ringBell()">🔔</div>

        <div id="cuckoo-bird">🐦‍⬛</div>

        <div class="green-leaves">
            🍃 🌿 🍃 🌿 🍃 🌿 🍃 🌿 🍃
        </div>
    </div>

    <script>
        function openCurtains() {
            // Animation for Curtains
            document.getElementById('slide-1').classList.add('open');
            document.getElementById('gold-btn').style.display = 'none';
            
            // Remove the red overlay after curtains open
            setTimeout(() => {
                document.getElementById('slide-1').style.pointerEvents = 'none';
            }, 2000);
        }

        function revealWishes() {
            document.getElementById('om-symbol').style.transform = 'scale(0.8)';
            document.getElementById('wishes-text').style.display = 'block';
        }

        function ringBell() {
            // 1. Play Bell Sound
            document.getElementById('bellSound').currentTime = 0;
            document.getElementById('bellSound').play();

            // 2. Play Cuckoo Sound
            document.getElementById('cuckooSound').currentTime = 0;
            document.getElementById('cuckooSound').play();

            // 3. Make Cuckoo Fly
            const bird = document.getElementById('cuckoo-bird');
            bird.classList.remove('fly-anim');
            void bird.offsetWidth; // Trigger reflow to restart animation
            bird.classList.add('fly-anim');

            // 4. Drop Mangoes
            for (let i = 0; i < 15; i++) {
                setTimeout(dropMango, i * 200);
            }
        }

        function dropMango() {
            const mango = document.createElement('div');
            mango.className = 'mango';
            mango.innerText = '🥭';
            mango.style.left = Math.random() * 95 + 'vw';
            mango.style.animationDuration = (Math.random() * 2 + 3) + 's';
            document.body.appendChild(mango);
            
            setTimeout(() => mango.remove(), 5000);
        }
    </script>
</body>
</html>
