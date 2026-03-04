<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>For Athira :))</title>
    <style>
        :root {
            --bg-lavender: #f6efff;
            --deep-purple: #5d3a9b;
            --stem-green: #2d5a27;
        }

        body, html {
            margin: 0; padding: 0;
            width: 100%; height: 100%;
            background: var(--bg-lavender);
            font-family: 'Helvetica Neue', Arial, sans-serif;
            overflow: hidden; touch-action: none;
            display: flex; flex-direction: column;
        }

        /* Top Header */
        .header {
            padding: 20px; text-align: center; z-index: 100;
        }
        h1 { font-size: 1.5rem; color: var(--deep-purple); margin: 0; font-weight: 300; }

        /* Garden Play Area - Middle of screen */
        #garden-area {
            flex-grow: 1; position: relative;
            width: 100%; display: flex; justify-content: center; align-items: flex-end;
            padding-bottom: 20px;
        }

        /* Flower Realistic Styles */
        .flower {
            position: absolute; bottom: 0; transform-origin: bottom center;
            animation: bloom 1s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        @keyframes bloom {
            0% { transform: scale(0) rotate(var(--r)); opacity: 0; }
            100% { transform: scale(1) rotate(var(--r)); opacity: 1; }
        }

        /* Controls at the BOTTOM for Mobile ease-of-use */
        .controls {
            padding: 20px; background: white;
            border-top: 1px solid #e0d5f0; border-radius: 30px 30px 0 0;
            display: flex; flex-direction: column; gap: 10px; z-index: 200;
            box-shadow: 0 -5px 20px rgba(0,0,0,0.05);
        }

        button {
            background: #fff; border: 1px solid #dcd0ff;
            padding: 14px; border-radius: 15px;
            font-size: 0.9rem; color: var(--deep-purple);
            transition: 0.2s; -webkit-tap-highlight-color: transparent;
        }

        button:active { background: #f0eaff; transform: scale(0.98); }

        .surp-btn { border: 1.5px dashed var(--deep-purple); font-weight: bold; background: #faf5ff; }

        /* Kitten Style */
        #kitten {
            position: absolute; width: 65px; z-index: 150;
            display: none; pointer-events: none;
            transition: left 0.6s cubic-bezier(0.45, 0.05, 0.55, 0.95), top 0.6s ease;
        }

        .wiggle { animation: kittenWiggle 0.3s infinite alternate; }
        @keyframes kittenWiggle {
            from { transform: rotate(-5deg); }
            to { transform: rotate(5deg); }
        }

    </style>
</head>
<body>

    <div class="header">
        <h1>Hey Athiraaa :)))))</h1>
    </div>

    <div id="garden-area" onclick="handleTap(event)">
        <div id="flower-container"></div>
        <div id="kitten" class="wiggle">
            <svg viewBox="0 0 100 65" xmlns="http://www.w3.org/2000/svg">
                <path d="M75,45 Q95,15 90,50" stroke="black" stroke-width="6" fill="none" stroke-linecap="round" /> <circle cx="30" cy="30" r="17" fill="black"/> <ellipse cx="55" cy="40" rx="25" ry="17" fill="black"/> <path d="M18,18 L26,5 L34,22" fill="black"/> <path d="M36,22 L44,5 L52,18" fill="black"/> <circle cx="24" cy="28" r="2.5" fill="#dfff00"/> <circle cx="36" cy="28" r="2.5" fill="#dfff00"/> </svg>
        </div>
    </div>

    <div class="controls">
        <button onclick="spawn('sun')">Are you having a bad day? :)</button>
        <button onclick="spawn('mix')">Are you having an okay-okay day? :)</button>
        <button onclick="spawn('purp')">Are you missing me :p or coimbatore :D ?</button>
        <button class="surp-btn" onclick="initKitten()">here is a surprise :D</button>
    </div>

    <script>
        const container = document.getElementById('flower-container');
        const kitten = document.getElementById('kitten');

        function spawn(type) {
            container.innerHTML = '';
            const data = {
                'sun': { color: '#ffc107', secondary: '#ff9800', count: 7, petals: 12 },
                'purp': { color: '#8e24aa', secondary: '#4a148c', count: 12, petals: 22 },
                'mix': { color: 'random', count: 10, petals: 16 }
            };
            const s = data[type];

            for(let i=0; i < s.count; i++) {
                setTimeout(() => {
                    const f = document.createElement('div');
                    f.className = 'flower';
                    const c = s.color === 'random' ? ['#ffc107', '#9c27b0', '#e91e63'][Math.floor(Math.random()*3)] : s.color;
                    
                    const spread = (i - s.count/2) * 25;
                    const rot = spread / 3;
                    const h = 130 + Math.random() * 80;

                    f.style.setProperty('--r', `${rot}deg`);
                    f.style.left = `calc(50% + ${spread}px)`;
                    f.style.zIndex = 100 - i;

                    f.innerHTML = `
                        <div style="width:4px; height:${h}px; background:var(--stem-green); border-radius:4px;">
                            <div style="position:absolute; top:-20px; left:-23px; width:50px; height:50px;">
                                ${createPetals(c, s.secondary || '#000', s.petals)}
                                <div style="position:absolute; width:14px; height:14px; background:#2d1a05; border-radius:50%; top:18px; left:18px; z-index:10; box-shadow: inset 0 0 5px #000;"></div>
                            </div>
                        </div>
                    `;
                    container.appendChild(f);
                }, i * 80);
            }
        }

        function createPetals(color, sec, count) {
            let html = '';
            for(let i=0; i<count; i++) {
                const angle = i * (360/count);
                html += `<div style="position:absolute; width:18px; height:28px; background:${color}; border-radius:50% 50% 40% 40%; top:0; left:16px; transform-origin: 9px 25px; transform: rotate(${angle}deg); opacity:0.9; box-shadow: inset 0 0 8px rgba(0,0,0,0.3), 1px 1px 3px rgba(0,0,0,0.1);"></div>`;
            }
            return html;
        }

        function initKitten() {
            kitten.style.display = 'block';
            kitten.style.left = '40%';
            kitten.style.top = '50%';
        }

        function handleTap(e) {
            if(kitten.style.display === 'block') {
                const rect = document.getElementById('garden-area').getBoundingClientRect();
                const x = e.clientX - 30;
                const y = e.clientY - rect.top - 30;

                kitten.style.left = x + 'px';
                kitten.style.top = y + 'px';
                
                // Flip kitten
                const centerX = window.innerWidth / 2;
                kitten.style.transform = (e.clientX < centerX) ? 'scaleX(1)' : 'scaleX(-1)';
            }
        }
    </script>
</body>
</html>
