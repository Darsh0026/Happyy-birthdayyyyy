# Happyy-birthdayyyyy
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Artwork Showcase | Interactive Comparison</title>
    <style>
        :root {
            --bg-color: #0d1117;
            --card-bg: rgba(22, 27, 34, 0.75);
            --accent-color: #58a6ff;
            --accent-gradient: linear-gradient(135deg, #1f6feb, #2ea44f);
            --text-main: #f0f6fc;
            --text-muted: #8b949e;
            --border-color: rgba(240, 246, 252, 0.1);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            min-height: 100vh;
            padding: 40px 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
            max-width: 600px;
        }

        header h1 {
            font-size: 2.5rem;
            font-weight: 700;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 12px;
        }

        header p {
            color: var(--text-muted);
            font-size: 1.05rem;
        }

        .container {
            width: 100%;
            max-width: 1000px;
            display: flex;
            flex-direction: column;
            gap: 40px;
        }

        /* Interactive Split Slider */
        .slider-section {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 24px;
            backdrop-filter: blur(12px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
        }

        .slider-section h2 {
            font-size: 1.4rem;
            margin-bottom: 16px;
            color: var(--text-main);
        }

        .comparison-slider {
            position: relative;
            width: 100%;
            max-width: 700px;
            height: 500px;
            margin: 0 auto;
            overflow: hidden;
            border-radius: 12px;
            border: 1px solid var(--border-color);
        }

        .comparison-slider img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: contain;
            background: #161b22;
        }

        .img-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 50%;
            height: 100%;
            overflow: hidden;
        }

        .slider-control {
            position: absolute;
            top: 0;
            bottom: 0;
            left: 50%;
            width: 3px;
            background: #ffffff;
            cursor: ew-resize;
            transform: translateX(-50%);
            z-index: 10;
        }

        .slider-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 36px;
            height: 36px;
            background: #ffffff;
            border-radius: 50%;
            box-shadow: 0 0 10px rgba(0,0,0,0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            color: #0d1117;
            font-weight: bold;
            font-size: 12px;
        }

        /* Side-by-Side Cards */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }

        .card {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            overflow: hidden;
            backdrop-filter: blur(12px);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .card:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 24px rgba(0, 0, 0, 0.3);
        }

        .card-img-wrapper {
            width: 100%;
            height: 320px;
            background: #161b22;
            display: flex;
            align-items: center;
            justify-content: center;
            border-bottom: 1px solid var(--border-color);
        }

        .card-img-wrapper img {
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
        }

        .card-body {
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            flex-grow: 1;
        }

        .badge {
            display: inline-block;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            margin-bottom: 10px;
        }

        .badge-before {
            background: rgba(248, 81, 73, 0.15);
            color: #f85149;
        }

        .badge-after {
            background: rgba(46, 164, 79, 0.15);
            color: #3fb950;
        }

        .card-title {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .card-desc {
            color: var(--text-muted);
            font-size: 0.9rem;
            line-height: 1.5;
            margin-bottom: 20px;
        }

        .btn {
            display: block;
            text-align: center;
            padding: 10px 16px;
            background: var(--accent-gradient);
            color: #ffffff;
            text-decoration: none;
            font-weight: 600;
            border-radius: 8px;
            transition: opacity 0.2s ease;
        }

        .btn:hover {
            opacity: 0.9;
        }
    </style>
</head>
<body>

    <header>
        <h1>Sketch Analysis Showcase</h1>
        <p>Interactive metadata and image structure review tool.</p>
    </header>

    <div class="container">
        
        <!-- Interactive Image Comparison -->
        <div class="slider-section">
            <h2>Interactive Comparison</h2>
            <div class="comparison-slider" id="slider">
                <!-- After Image (Base) -->
                <img src="./1000227781.png" alt="Modified Artwork">
                
                <!-- Before Image (Overlay) -->
                <div class="img-overlay" id="overlay">
                    <img src="./1000227780.png" alt="Original Artwork">
                </div>

                <div class="slider-control" id="control">
                    <div class="slider-button">↔</div>
                </div>
            </div>
        </div>

        <!-- Download Cards -->
        <div class="grid">
            <div class="card">
                <div class="card-img-wrapper">
                    <img src="./1000227780.png" alt="Original Sketch">
                </div>
                <div class="card-body">
                    <div>
                        <span class="badge badge-before">Original File</span>
                        <div class="card-title">Initial Image</div>
                        <p class="card-desc">Contains embedded origin metadata credentials (C2PA signal present).</p>
                    </div>
                    <a href="./1000227780.png" target="_blank" class="btn">View Original File</a>
                </div>
            </div>

            <div class="card">
                <div class="card-img-wrapper">
                    <img src="./1000227781.png" alt="Processed Sketch">
                </div>
                <div class="card-body">
                    <div>
                        <span class="badge badge-after">Processed File</span>
                        <div class="card-title">Modified Image</div>
                        <p class="card-desc">Processed version with digital footprint signals cleared.</p>
                    </div>
                    <a href="./1000227781.png" target="_blank" class="btn">View Modified File</a>
                </div>
            </div>
        </div>

    </div>

    <script>
        const slider = document.getElementById('slider');
        const overlay = document.getElementById('overlay');
        const control = document.getElementById('control');
        let isDragging = false;

        const moveSlider = (x) => {
            const rect = slider.getBoundingClientRect();
            let position = x - rect.left;
            if (position < 0) position = 0;
            if (position > rect.width) position = rect.width;

            const percentage = (position / rect.width) * 100;
            overlay.style.width = `${percentage}%`;
            control.style.left = `${percentage}%`;
        };

        const onMove = (e) => {
            if (!isDragging) return;
            const x = e.touches ? e.touches[0].clientX : e.clientX;
            moveSlider(x);
        };

        slider.addEventListener('mousedown', (e) => { isDragging = true; moveSlider(e.clientX); });
        window.addEventListener('mouseup', () => isDragging = false);
        window.addEventListener('mousemove', onMove);

        slider.addEventListener('touchstart', (e) => { isDragging = true; moveSlider(e.touches[0].clientX); });
        window.addEventListener('touchend', () => isDragging = false);
        window.addEventListener('touchmove', onMove);
    </script>
</body>
</html>
