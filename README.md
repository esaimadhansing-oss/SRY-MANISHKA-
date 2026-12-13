# SRY-MANISHKA-
SRYYYYYYYYYY
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>For Manishka 💌</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }
        html, body {
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            background: linear-gradient(145deg, #fff0f3 0%, #ffe3e8 50%, #f8edeb 100%);
            font-family: 'Poppins', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 16px;
        }

        /* Common Card Styling */
        .card {
            background: rgba(255, 255, 255, 0.96);
            padding: 26px 20px;
            border-radius: 24px;
            box-shadow: 0 15px 35px rgba(255, 75, 110, 0.18);
            width: 100%;
            max-width: 410px;
            max-height: 90dvh;
            text-align: center;
            border: 2px solid #ffe5ec;
            position: relative;
            z-index: 10;
            display: flex;
            flex-direction: column;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Cover Screen */
        .envelope-icon {
            font-size: 4.5rem;
            margin: 10px 0;
            animation: float 2.5s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }

        .badge {
            display: inline-block;
            background: #ffe5ec;
            color: #ff4d6d;
            padding: 5px 14px;
            border-radius: 50px;
            font-size: 0.78rem;
            font-weight: 600;
            margin: 0 auto 12px auto;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            color: #c9184a;
            font-size: 1.7rem;
            margin-bottom: 12px;
            line-height: 1.25;
        }

        .subtext {
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 22px;
            line-height: 1.5;
        }

        /* Scrollable Letter Area for Small Phones */
        .letter-scroll {
            overflow-y: auto;
            padding-right: 4px;
            margin-bottom: 16px;
            text-align: left;
        }
        .letter-scroll::-webkit-scrollbar {
            width: 4px;
        }
        .letter-scroll::-webkit-scrollbar-thumb {
            background: #ffb3c1;
            border-radius: 10px;
        }

        .letter-box {
            background: #fff8f9;
            padding: 18px 16px;
            border-radius: 16px;
            border-left: 4px solid #ff4d6d;
            color: #444;
            font-size: 0.9rem;
            line-height: 1.65;
        }
        .letter-box p {
            margin-bottom: 12px;
        }
        .letter-box p:last-child {
            margin-bottom: 0;
        }
        .highlight {
            color: #c9184a;
            font-weight: 600;
        }
        .sign-off {
            margin-top: 12px;
            font-family: 'Playfair Display', serif;
            font-style: italic;
            font-size: 1.05rem;
            color: #c9184a;
            font-weight: 600;
        }

        .question {
            font-weight: 600;
            color: #333;
            margin-bottom: 14px;
            font-size: 0.95rem;
        }

        .buttons {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            width: 100%;
            flex-shrink: 0;
        }

        button {
            width: 100%;
            max-width: 260px;
            padding: 14px 20px;
            font-size: 0.96rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-family: 'Poppins', sans-serif;
            font-weight: 600;
            transition: transform 0.15s ease;
        }

        .primary-btn {
            background: linear-gradient(135deg, #ff4d6d, #c9184a);
            color: white;
            box-shadow: 0 6px 18px rgba(255, 77, 109, 0.35);
        }
        .primary-btn:active {
            transform: scale(0.96);
        }

        #noBtn {
            background-color: #f1f3f5;
            color: #555;
            width: auto;
            min-width: 180px;
            padding: 11px 22px;
            font-size: 0.88rem;
            touch-action: none;
        }

        /* Music Toggle Pill */
        .music-toggle {
            position: fixed;
            top: 14px;
            right: 14px;
            background: rgba(255, 255, 255, 0.9);
            border: 1.5px solid #ffb3c1;
            color: #c9184a;
            padding: 6px 12px;
            border-radius: 50px;
            font-size: 0.78rem;
            font-weight: 600;
            z-index: 100;
            display: none;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .hidden {
            display: none !important;
        }

        .celebration-icon {
            font-size: 3.5rem;
            margin-bottom: 8px;
            animation: pop 0.6s ease;
        }
        @keyframes pop {
            0% { transform: scale(0.5); }
            70% { transform: scale(1.15); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>

    <!-- Background Music (Upload your song as song.mp3 in the same folder) -->
    <audio id="bgMusic" loop>
        <source src="song.mp3" type="audio/mpeg">
    </audio>

    <div class="music-toggle" id="musicBtn" onclick="toggleMusic()">🎵 Playing</div>

    <!-- SCREEN 1: COVER ENVELOPE -->
    <div class="card" id="coverCard">
        <div class="badge">Private Note 🔒</div>
        <div class="envelope-icon">💌</div>
        <h1>For Manishka</h1>
        <p class="subtext">
            I wrote something from my heart because I really need to apologize to you. Please open this...
        </p>
        <div class="buttons">
            <button class="primary-btn" onclick="openLetter()">Tap to Open 💌</button>
        </div>
    </div>

    <!-- SCREEN 2: FULL APOLOGY LETTER -->
    <div class="card hidden" id="letterCard">
        <div class="badge">I'm Really, Truly Sorry 🥺</div>
        <h1>Dear Manishka,</h1>

        <div class="letter-scroll">
            <div class="letter-box">
                <p>
                    I don't even know how to start this properly, except by saying <span class="highlight">I am sorry—really, truly, deeply sorry</span> from the bottom of my heart.
                </p>
                <p>
                    What I said on our call was completely careless. I made a joke without thinking for even a second about how it would make you feel, and knowing that my words hurt you makes me feel terrible. You didn't deserve that at all.
                </p>
                <p>
                    You are my <span class="highlight">best friend</span>, and your happiness and feelings matter way more to me than any stupid joke ever could. Things feel completely off when we're not okay, and I hate that I was the reason behind it.
                </p>
                <p>
                    I'm not making any excuses—I messed up, and I'm genuinely sorry. I promise I will always be more careful with my words from now on.
                </p>
                <div class="sign-off">
                    — Your best friend who's really sorry 🙏❤️
                </div>
            </div>
        </div>

        <div class="question">Please forgive me, Manishka? 🥺</div>

        <div class="buttons">
            <button class="primary-btn" onclick="forgiveMe()">Yes, I Forgive You ❤️</button>
            <button id="noBtn">Still Mad 😤</button>
        </div>
    </div>

    <!-- SCREEN 3: CELEBRATION SCREEN -->
    <div class="card hidden" id="celebrationCard">
        <div class="celebration-icon">🥹💖✨</div>
        <h1>Thank You So Much, Manishka!</h1>
        <div class="letter-box" style="text-align: center; border-left: none; margin-top: 8px;">
            <p>
                You have the purest heart ever. Thank you for forgiving me and giving me another chance.
            </p>
            <p>
                No more stupid jokes on call—only good vibes and being there for you always!
            </p>
            <p class="highlight" style="margin-top: 10px;">
                Best Friends Forever 🤝🎀
            </p>
        </div>
    </div>

    <script>
        const bgMusic = document.getElementById('bgMusic');
        const musicBtn = document.getElementById('musicBtn');
        const noBtn = document.getElementById('noBtn');
        let isPlaying = false;

        function openLetter() {
            document.getElementById('coverCard').classList.add('hidden');
            document.getElementById('letterCard').classList.remove('hidden');

            // Attempt to play song.mp3 if uploaded
            bgMusic.play().then(() => {
                isPlaying = true;
                musicBtn.style.display = 'block';
                musicBtn.innerText = '🎵 Playing';
            }).catch(() => {
                // If no song.mp3 file is uploaded yet, ignore silently
            });
        }

        function toggleMusic() {
            if (isPlaying) {
                bgMusic.pause();
                musicBtn.innerText = '🔇 Muted';
                isPlaying = false;
            } else {
                bgMusic.play();
                musicBtn.innerText = '🎵 Playing';
                isPlaying = true;
            }
        }

        let dodgeCount = 0;
        const noTexts = [
            "Still Mad 😤",
            "Please don't tap this 🥺",
            "I'm really sorry!! 😭",
            "Forgive me please 🙏",
            "Tap the pink button! 👆"
        ];

        function dodge(e) {
            if (e) e.preventDefault();
            dodgeCount++;
            noBtn.innerText = noTexts[dodgeCount % noTexts.length];

            const btnWidth = noBtn.offsetWidth;
            const btnHeight = noBtn.offsetHeight;
            
            const safeMargin = 20;
            const maxX = window.innerWidth - btnWidth - safeMargin;
            const maxY = window.innerHeight - btnHeight - safeMargin;

            const randomX = Math.max(safeMargin, Math.floor(Math.random() * maxX));
            const randomY = Math.max(safeMargin, Math.floor(Math.random() * maxY));

            noBtn.style.position = 'fixed';
            noBtn.style.left = randomX + 'px';
            noBtn.style.top = randomY + 'px';
            noBtn.style.zIndex = '999';
        }

        noBtn.addEventListener('touchstart', dodge, { passive: false });
        noBtn.addEventListener('mouseover', dodge);
        noBtn.addEventListener('click', dodge);

        function forgiveMe() {
            document.getElementById('letterCard').classList.add('hidden');
            document.getElementById('celebrationCard').classList.remove('hidden');
            noBtn.style.display = 'none';
        }
    </script>

</body>
</html>
