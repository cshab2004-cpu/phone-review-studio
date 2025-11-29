# phone-review-studio
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smartphone Review Script Template</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Urbanist:wght@500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        /* CORE SETUP */
        * {
            box-sizing: border-box;
        }

        body {
            background-color: #0f172a; /* Slate 900 */
            display: grid;
            gap: 20px;
            grid-template-columns: 1fr;
            margin: 0;
            min-height: 100vh;
            padding: 20px 0;
            place-items: center;
            font-family: 'Inter', sans-serif;
        }

        .slide-container {
            align-items: center;
            background-color: #020617; /* Slate 950 - Darker tech background */
            border-radius: 12px;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5), 0 8px 10px -6px rgba(0, 0, 0, 0.5);
            display: flex;
            flex-direction: column;
            height: 720px;
            justify-content: center;
            overflow: hidden;
            padding: 60px;
            position: relative;
            width: 1280px;
        }

        /* ABSTRACT BACKGROUND SHAPES */
        .slide-container::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -20%;
            width: 80%;
            height: 100%;
            background: radial-gradient(circle, rgba(56, 189, 248, 0.05) 0%, rgba(2, 6, 23, 0) 70%);
            z-index: 0;
            pointer-events: none;
        }

        .slide-container::after {
            content: '';
            position: absolute;
            bottom: -30%;
            right: -10%;
            width: 60%;
            height: 80%;
            background: radial-gradient(circle, rgba(129, 140, 248, 0.05) 0%, rgba(2, 6, 23, 0) 70%);
            z-index: 0;
            pointer-events: none;
        }

        .slide-container > * {
            position: relative;
            z-index: 1;
        }

        /* TYPOGRAPHY */
        h1, h2, h3 {
            color: #f8fafc;
            font-family: 'Urbanist', sans-serif;
            margin: 0;
        }

        h1 {
            font-size: 64px;
            font-weight: 700;
            letter-spacing: -0.02em;
            line-height: 1.1;
        }

        .slide-title {
            color: #38bdf8; /* Sky 400 */
            font-size: 42px;
            font-weight: 700;
            margin-bottom: 40px;
            text-align: left;
            width: 100%;
            border-bottom: 2px solid #1e293b;
            padding-bottom: 20px;
        }

        p, li {
            color: #cbd5e1; /* Slate 300 */
            font-size: 20px;
            line-height: 1.6;
            margin: 0;
        }

        /* LAYOUT UTILITIES */
        .content-area {
            align-items: center;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
            justify-content: center;
            width: 100%;
        }

        /* Title Slide */
        .title-layout {
            text-align: center;
            max-width: 900px;
        }

        .title-layout h1 {
            background: linear-gradient(to right, #38bdf8, #818cf8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 24px;
        }

        .title-layout p {
            font-size: 24px;
            color: #94a3b8;
        }

        /* Two Column Layouts */
        .two-column {
            align-items: center;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            width: 100%;
        }

        .two-column.tiled {
            align-items: stretch;
        }

        .two-column.tiled > div {
            background-color: #1e293b;
            border: 1px solid #334155;
            border-radius: 16px;
            padding: 40px;
        }

        .two-column.tiled h3 {
            color: #f8fafc;
            font-size: 28px;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .two-column.tiled h3 i {
            color: #38bdf8;
            font-size: 24px;
        }

        /* Images */
        .image-wrapper {
            border-radius: 16px;
            height: 400px;
            overflow: hidden;
            width: 100%;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.3);
            border: 1px solid #334155;
        }

        .image-wrapper img {
            height: 100%;
            width: 100%;
            object-fit: cover;
        }
        
        .two-column .image-wrapper img {
             object-fit: contain; /* Specifically for Image Right Text Left */
             background-color: #0f172a;
        }

        /* Tiled Content */
        .tiled-content {
            align-items: stretch;
            display: flex;
            gap: 30px;
            justify-content: center;
            width: 100%;
        }

        .tile {
            background-color: #1e293b;
            border: 1px solid #334155;
            border-radius: 16px;
            display: flex;
            flex-direction: column;
            flex: 1;
            padding: 30px;
            text-align: center;
            transition: transform 0.2s ease;
        }

        .tile:hover {
            border-color: #38bdf8;
        }

        .tile .icon {
            background: rgba(56, 189, 248, 0.1);
            border-radius: 50%;
            color: #38bdf8;
            font-size: 32px;
            height: 70px;
            width: 70px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
        }

        .tile h3 {
            font-size: 24px;
            margin-bottom: 12px;
        }

        .tile p {
            font-size: 16px;
            color: #94a3b8;
        }

        /* Bleed Image Layout - Strict Implementation */
        .slide-container.bleed-image-layout {
            align-items: start;
            display: grid;
            gap: 0;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            padding: 0;
        }

        .slide-container.bleed-image-layout > .content-container {
            padding: 80px 60px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            height: 100%;
        }

        .slide-container.bleed-image-layout > .image-container {
            height: 100%;
            width: 100%;
            position: relative;
        }

        .slide-container.bleed-image-layout img.bleed-image-side {
            display: block;
            height: 100%;
            max-height: 720px;
            object-fit: cover;
            width: 100%;
        }
        
        .slide-container.bleed-image-layout .slide-title {
            margin-top: 0;
            border-bottom: none;
            padding-bottom: 0;
            margin-bottom: 30px;
        }

        .bleed-stat {
            margin-bottom: 30px;
        }
        
        .bleed-stat strong {
            display: block;
            color: #f8fafc;
            font-size: 24px;
            font-family: 'Urbanist', sans-serif;
            margin-bottom: 8px;
        }

        /* Bullet Points */
        .bullet-list {
            width: 100%;
            max-width: 1000px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
        }

        .bullet-list li {
            background-color: #1e293b;
            border-radius: 12px;
            padding: 24px;
            padding-left: 24px; /* Reset padding for flex layout */
            display: flex;
            align-items: flex-start;
            gap: 16px;
            border: 1px solid #334155;
        }

        .bullet-list i {
            color: #38bdf8;
            font-size: 24px;
            margin-top: 4px;
            flex-shrink: 0; /* Prevent icon shrinking */
            position: static; /* Reset absolute positioning from template */
        }
        
        .bullet-list div {
            display: flex;
            flex-direction: column;
        }

        .bullet-list strong {
            color: #f8fafc;
            font-size: 20px;
            margin-bottom: 6px;
            font-weight: 600;
        }
        
        .bullet-list span {
            font-size: 16px;
            color: #94a3b8;
        }

        /* Tiled Images specific */
        .image-tile {
            flex: 1;
            text-align: center;
        }
        .image-tile .image-wrapper {
             height: 250px;
             margin-bottom: 20px;
        }
        .image-tile h4 {
            color: #f8fafc;
            font-size: 20px;
            font-weight: 600;
            margin: 10px 0 5px 0;
            font-family: 'Urbanist', sans-serif;
        }
        
        /* Q&A */
        .qa-layout h2 {
            font-size: 80px;
            background: linear-gradient(to right, #38bdf8, #818cf8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>

<!-- Slide 1: Title -->
<div class="slide-container" id="slide1">
    <div class="title-layout">
        <h1>Smartphone Review Script Template</h1>
        <p>A comprehensive 8-step structure for creating engaging, professional tech reviews.</p>
    </div>
</div>

<!-- Slide 2: The Hook (Image Right) -->
<div class="slide-container" id="slide2">
    <h2 class="slide-title">1. The Hook (0:00 – 1:00)</h2>
    <div class="content-area">
        <div class="two-column">
            <div>
                <p style="margin-bottom: 20px; font-size: 24px; color: #f8fafc;">Goal: Grab attention immediately.</p>
                <ul style="list-style: none; padding: 0;">
                    <li style="margin-bottom: 15px; display: flex; gap: 10px;">
                        <i class="fa-solid fa-check" style="color: #38bdf8; margin-top: 5px;"></i>
                        <span><strong>State the Price:</strong> Anchor the value proposition early.</span>
                    </li>
                    <li style="margin-bottom: 15px; display: flex; gap: 10px;">
                        <i class="fa-solid fa-check" style="color: #38bdf8; margin-top: 5px;"></i>
                        <span><strong>The "Thesis":</strong> Best deal? Confusing mess? Strictly for gamers?</span>
                    </li>
                    <li style="margin-bottom: 15px; display: flex; gap: 10px;">
                        <i class="fa-solid fa-video" style="color: #38bdf8; margin-top: 5px;"></i>
                        <span><strong>Visual:</strong> Hero shot gleaming in dramatic light.</span>
                    </li>
                </ul>
            </div>
            <div class="image-wrapper">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/2340980111593796472" alt="Modern smartphone hero shot with dramatic lighting on black background">
            </div>
        </div>
    </div>
</div>

<!-- Slide 3: Design & Build (Tiled Text) -->
<div class="slide-container" id="slide3">
    <h2 class="slide-title">2. Design & Build (1:00 – 2:30)</h2>
    <div class="content-area">
        <div class="tiled-content">
            <div class="tile">
                <div class="icon"><i class="fa-solid fa-layer-group"></i></div>
                <h3>Materials</h3>
                <p>Is it Glass, Plastic, or Metal? Does it feel premium or cheap in the hand?</p>
            </div>
            <div class="tile">
                <div class="icon"><i class="fa-solid fa-hand-holding-dollar"></i></div>
                <h3>Ergonomics</h3>
                <p>Curved vs. Boxy. Is it slippery? A "fingerprint magnet"? Test the buttons.</p>
            </div>
            <div class="tile">
                <div class="icon"><i class="fa-solid fa-shield-water"></i></div>
                <h3>Durability</h3>
                <p>Mention the IP rating (Water/Dust resistance) and screen protection.</p>
            </div>
        </div>
    </div>
</div>

<!-- Slide 4: Display (Bleed Image Right) -->
<div class="slide-container bleed-image-layout" id="slide4">
    <div class="content-container">
        <h2 class="slide-title">3. The Display (2:30 – 3:30)</h2>
        <div class="bleed-stat">
            <strong>The Specs</strong>
            <p>Size, Panel Type (AMOLED/LCD), and Refresh Rate (120Hz/60Hz).</p>
        </div>
        <div class="bleed-stat">
            <strong>Brightness & Usage</strong>
            <p>Is it legible outdoors? Are the bezels distracting or razor-thin?</p>
        </div>
        <div class="bleed-stat">
            <strong>Visual Cues</strong>
            <p>B-Roll: Scrolling feeds, watching high-res video, outdoor sun test.</p>
        </div>
    </div>
    <div class="image-container">
        <img class="bleed-image-side" src="http://googleusercontent.com/image_collection/image_retrieval/17650503258225175994" alt="Vibrant smartphone display close up with abstract colorful wallpaper">
    </div>
</div>

<!-- Slide 5: Performance (Two Column Tiled) -->
<div class="slide-container" id="slide5">
    <h2 class="slide-title">4. Performance & Software (3:30 – 5:00)</h2>
    <div class="content-area">
        <div class="two-column tiled">
            <div>
                <h3><i class="fa-solid fa-microchip"></i> Power & Gaming</h3>
                <p><strong>The Engine:</strong> Processor Name & RAM.</p>
                <p style="margin-top: 10px;"><strong>Gaming Test:</strong> Run a heavy game (e.g., Genshin Impact). Note heat management and frame rate stability.</p>
            </div>
            <div>
                <h3><i class="fa-brands fa-android"></i> Software Experience</h3>
                <p><strong>The Skin:</strong> Clean or bloated? Smooth animations or stuttery?</p>
                <p style="margin-top: 10px;"><strong>Longevity:</strong> How many years of OS updates does the manufacturer promise?</p>
            </div>
        </div>
    </div>
</div>

<!-- Slide 6: Cameras (Tiled Images) -->
<div class="slide-container" id="slide6">
    <h2 class="slide-title">5. The Cameras (5:00 – 7:30)</h2>
    <div class="content-area">
        <div class="tiled-content">
            <div class="image-tile">
                <div class="image-wrapper">
                    <img src="http://googleusercontent.com/image_collection/image_retrieval/13387105785901239130" alt="Smartphone triple camera lens module close up">
                </div>
                <h4>Main Sensor</h4>
                <p>Focus on sharpness, dynamic range, and color accuracy in daylight.</p>
            </div>
            <div class="image-tile">
                <div class="image-wrapper">
                    <img src="http://googleusercontent.com/image_collection/image_retrieval/3853632239064964089" alt="City street night photography low light sample">
                </div>
                <h4>Low Light / Night</h4>
                <p>Does it brighten the scene artificially? How does it handle noise?</p>
            </div>
            <div class="image-tile">
                <div class="image-wrapper">
                    <img src="http://googleusercontent.com/image_collection/image_retrieval/3554771389866382682" alt="Smartphone camera interface recording 4k video">
                </div>
                <h4>Video & Zoom</h4>
                <p>Check 4K stabilization, audio pickup, and zoom lens utility.</p>
            </div>
        </div>
    </div>
</div>

<!-- Slide 7: Battery & Audio (Bullet Points) -->
<div class="slide-container" id="slide7">
    <h2 class="slide-title">6 & 7. Battery, Audio & Haptics</h2>
    <div class="content-area">
        <div class="bullet-list">
            <li>
                <i class="fa-solid fa-battery-full"></i>
                <div>
                    <strong>Battery Life</strong>
                    <span>Mention mAh capacity and Screen-On Time (SoT). Does it last a full day?</span>
                </div>
            </li>
            <li>
                <i class="fa-solid fa-bolt"></i>
                <div>
                    <strong>Charging Speed</strong>
                    <span>Wattage and 0-100% time. Is wireless charging included?</span>
                </div>
            </li>
            <li>
                <i class="fa-solid fa-volume-high"></i>
                <div>
                    <strong>Speakers</strong>
                    <span>Stereo separation, bass response, and maximum volume clarity.</span>
                </div>
            </li>
            <li>
                <i class="fa-solid fa-mobile-screen-button"></i>
                <div>
                    <strong>Haptics</strong>
                    <span>Vibration motor feel: Tight and precise vs. buzzing and loose.</span>
                </div>
            </li>
        </div>
    </div>
</div>

<!-- Slide 8: Verdict (Two Column Tiled) -->
<div class="slide-container" id="slide8">
    <h2 class="slide-title">8. The Verdict (9:00 – End)</h2>
    <div class="content-area">
        <div class="two-column tiled">
            <div style="border-top: 4px solid #4ade80;"> <!-- Green top border -->
                <h3><i class="fa-solid fa-thumbs-up" style="color: #4ade80;"></i> The Good</h3>
                <p>Recap the 3 strongest selling points (e.g., Best-in-class Display, All-day Battery).</p>
                <p style="margin-top: 15px; color: #fff;"><strong>Recommendation:</strong> "Buy this if you are a [Target Audience]."</p>
            </div>
            <div style="border-top: 4px solid #f87171;"> <!-- Red top border -->
                <h3><i class="fa-solid fa-thumbs-down" style="color: #f87171;"></i> The Bad</h3>
                <p>Recap the 2 main deal-breakers (e.g., Bloatware, Slow Charging).</p>
                <p style="margin-top: 15px; color: #fff;"><strong>Competition:</strong> "Consider [Rival Phone] if you need better cameras."</p>
            </div>
        </div>
    </div>
</div>

<!-- Slide 9: B-Roll Checklist -->
<div class="slide-container" id="slide9">
    <h2 class="slide-title">Production: B-Roll Checklist</h2>
    <div class="content-area">
        <div class="bullet-list" style="grid-template-columns: 1fr 1fr 1fr;">
            <li>
                <i class="fa-solid fa-rotate"></i>
                <div>
                    <strong>Lazy Susan</strong>
                    <span>Spinning product shot</span>
                </div>
            </li>
             <li>
                <i class="fa-solid fa-camera"></i>
                <div>
                    <strong>Module Close-up</strong>
                    <span>Focus on lenses</span>
                </div>
            </li>
             <li>
                <i class="fa-solid fa-gamepad"></i>
                <div>
                    <strong>Gameplay</strong>
                    <span>Fast-paced action</span>
                </div>
            </li>
             <li>
                <i class="fa-solid fa-sun"></i>
                <div>
                    <strong>Outdoor</strong>
                    <span>Screen visibility test</span>
                </div>
            </li>
             <li>
                <i class="fa-solid fa-plug"></i>
                <div>
                    <strong>Charging</strong>
                    <span>Plugging in cable</span>
                </div
