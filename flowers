<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Bouquet for You ✨</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            min-height: 100vh;
            background: linear-gradient(135deg, #ffe6eb 0%, #def3f8 100%);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            overflow-x: hidden;
        }

        .card {
            background: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(10px);
            padding: 30px 25px;
            border-radius: 24px;
            box-shadow: 0 15px 35px rgba(230, 150, 170, 0.25);
            text-align: center;
            max-width: 420px;
            width: 100%;
            position: relative;
            z-index: 2;
            animation: fadeIn 1.2s ease-out;
        }

        .date-badge {
            display: inline-block;
            background: #ff758c;
            color: white;
            font-weight: 600;
            font-size: 0.85rem;
            padding: 6px 16px;
            border-radius: 20px;
            margin-bottom: 12px;
            letter-spacing: 1px;
            box-shadow: 0 4px 10px rgba(255, 117, 140, 0.3);
        }

        h1 {
            color: #d83a56;
            font-size: 1.7rem;
            margin-bottom: 8px;
        }

        .subtitle {
            color: #888;
            font-size: 0.95rem;
            margin-bottom: 15px;
        }

        .bouquet-container {
            width: 230px;
            height: 250px;
            margin: 0 auto 15px auto;
            position: relative;
        }

        .message-box {
            background: rgba(255, 240, 243, 0.8);
            border-left: 4px solid #ff758c;
            border-radius: 12px;
            padding: 15px;
            margin-top: 10px;
            text-align: left;
        }

        .message-box p {
            color: #444;
            font-size: 0.95rem;
            line-height: 1.6;
            margin-bottom: 8px;
        }

        .message-box p:last-child {
            margin-bottom: 0;
            font-weight: 600;
            color: #d83a56;
            text-align: right;
        }

        /* SVG Bloom Animations */
        .flower {
            transform-origin: bottom center;
            animation: bloom 1.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        .f1 { animation-delay: 0.2s; }
        .f2 { animation-delay: 0.5s; }
        .f3 { animation-delay: 0.8s; }

        @keyframes bloom {
            0% {
                transform: scale(0) rotate(-10deg);
                opacity: 0;
            }
            100% {
                transform: scale(1) rotate(0deg);
                opacity: 1;
            }
        }

        /* Floating Hearts background */
        .heart {
            position: absolute;
            color: #ff8fa3;
            font-size: 18px;
            animation: float 4s infinite linear;
            opacity: 0;
            z-index: 1;
        }

        @keyframes float {
            0% {
                transform: translateY(100vh) scale(0.5);
                opacity: 0;
            }
            50% {
                opacity: 0.8;
            }
            100% {
                transform: translateY(-10vh) scale(1.2);
                opacity: 0;
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <!-- Floating Background Hearts -->
    <div id="hearts-container"></div>

    <div class="card">
        <div class="date-badge">AUGUST 1 🌸</div>
        <h1>Happy National Girlfriend Day!</h1>
        <div class="subtitle">A special bouquet just for you 💕</div>

        <div class="bouquet-container">
            <svg viewBox="0 0 300 350" width="100%" height="100%">
                <!-- Bouquet Ribbon & Wrap -->
                <path d="M 110,220 L 190,220 L 170,330 L 130,330 Z" fill="#fbc5d8" />
                <path d="M 100,200 L 200,200 L 190,240 L 110,240 Z" fill="#f7a8c4" />
                <!-- Ribbon Bow -->
                <circle cx="150" cy="220" r="10" fill="#d83a56" />
                <path d="M 150,220 Q 130,200 120,225 Q 135,235 150,220 Z" fill="#ff758c" />
                <path d="M 150,220 Q 170,200 180,225 Q 165,235 150,220 Z" fill="#ff758c" />

                <!-- Stem Lines -->
                <line x1="150" y1="120" x2="150" y2="220" stroke="#7bb661" stroke-width="6" stroke-linecap="round" />
                <line x1="100" y1="130" x2="140" y2="220" stroke="#6ba352" stroke-width="6" stroke-linecap="round" />
                <line x1="200" y1="130" x2="160" y2="220" stroke="#6ba352" stroke-width="6" stroke-linecap="round" />

                <!-- Left Flower (Pink Rose) -->
                <g class="flower f1">
                    <circle cx="100" cy="120" r="30" fill="#ff8fa3" />
                    <circle cx="90" cy="110" r="20" fill="#ffb3c1" />
                    <circle cx="105" cy="125" r="12" fill="#ff758c" />
                    <circle cx="100" cy="120" r="6" fill="#fff" />
                </g>

                <!-- Right Flower (Purple Blossom) -->
                <g class="flower f2">
                    <circle cx="200" cy="120" r="30" fill="#b5179e" />
                    <circle cx="190" cy="110" r="20" fill="#c77dff" />
                    <circle cx="205" cy="125" r="12" fill="#7209b7" />
                    <circle cx="200" cy="120" r="6" fill="#fff" />
                </g>

                <!-- Center Flower (Golden Sunflower/Daisy) -->
                <g class="flower f3">
                    <circle cx="150" cy="90" r="36" fill="#ffb703" />
                    <circle cx="150" cy="90" r="28" fill="#fd9e02" />
                    <circle cx="150" cy="90" r="16" fill="#603808" />
                </g>
            </svg>
        </div>

        <div class="message-box">
            <p>
                I just wanted to take a moment to tell you how incredibly grateful I am to have you in my life. You make every day brighter, easier, and so much happier just by being you. 💖
            </p>
            <p>
                Thank you for all the sweet moments, the laughs, and for being my favorite person. I appreciate you more than words can say! ✨
            </p>
            <p>Always thankful for you 🥰</p>
        </div>
    </div>

    <script>
        // Generate floating background particles
        const container = document.getElementById('hearts-container');
        const heartSymbols = ['💖', '🌸', '✨', '🌷', '💕'];

        for (let i = 0; i < 25; i++) {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerText = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (Math.random() * 3 + 3) + 's';
            heart.style.animationDelay = (Math.random() * 5) + 's';
            heart.style.fontSize = (Math.random() * 10 + 15) + 'px';
            container.appendChild(heart);
        }
    </script>
</body>
</html>
