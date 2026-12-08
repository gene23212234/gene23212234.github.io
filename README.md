<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grandmaster Chess</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        // chess.com-inspired palette: warm dark greys + signature green
        tailwind.config = {
            theme: { extend: { colors: {
                slate: { 50:'#fafaf9', 100:'#efeeed', 200:'#dedddb', 300:'#c3c2bf', 400:'#a3a29f', 500:'#7d7c79', 600:'#5f5d5a', 700:'#4b4947', 800:'#3a3835', 900:'#262421', 950:'#1f1e1b' },
                emerald: { 300:'#bddf8e', 400:'#a3d160', 500:'#81b64c', 600:'#6a9a3e', 700:'#45753c', 900:'#2f4f2a' }
            } } }
        };
    </script>
    <script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #302e2b;
            --panel-bg: #262421;
            --board-light: #ebecd0;
            --board-dark: #739552;
            --cc-green: #81b64c;
            --cc-green-hover: #a3d160;
            --cc-green-shadow: #45753c;
            --highlight-select: rgba(255, 255, 0, 0.5);
            --highlight-last: rgba(255, 255, 0, 0.5);
            --highlight-check: radial-gradient(ellipse at center, rgb(255, 0, 0) 0%, rgb(231, 0, 0) 25%, rgba(169, 0, 0, 0) 89%, rgba(158, 0, 0, 0) 100%);
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-dark);
            color: #ffffff;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        .mono {
            font-family: 'JetBrains Mono', monospace;
        }

        /* Chess clocks (chess.com style) */
        div.game-clock {
            min-width: 5.6rem;
            text-align: right;
            font-variant-numeric: tabular-nums;
            background-color: #262421;
            color: #a3a29f;
            border: 0;
            transition: background-color 0.2s ease, color 0.2s ease;
        }
        .game-clock.clock-active {
            background-color: #ffffff;
            color: #262421;
        }
        .game-clock.clock-low {
            color: #e5675f;
        }
        .game-clock.clock-active.clock-low {
            background-color: #c33a33;
            color: #ffffff;
            animation: pulseCheck 1s infinite;
        }

        /* Chat */
        .chat-selectable, .chat-selectable * {
            user-select: text;
            -webkit-user-select: text;
        }
        .chat-msg { word-break: break-word; line-height: 1.35; }

        /* Chessboard Grid & Aspect Ratio - Expanded to fill viewport cleanly */
        .board-wrapper {
            width: min(92vw, calc(100vh - 180px), 840px);
            height: min(92vw, calc(100vh - 180px), 840px);
            min-width: 280px;
            min-height: 280px;
            aspect-ratio: 1 / 1;
            box-shadow: 0 0 0 1px rgba(0, 0, 0, 0.25), 0 10px 30px rgba(0, 0, 0, 0.4);
        }

        @media (max-width: 1023px) {
            .board-wrapper {
                width: min(94vw, calc(100vh - 210px), 760px);
                height: min(94vw, calc(100vh - 210px), 760px);
            }
        }

        .player-bar-width {
            width: min(92vw, calc(100vh - 180px), 840px);
        }

        @media (max-width: 1023px) {
            .player-bar-width {
                width: min(94vw, calc(100vh - 210px), 760px);
            }
        }



        /* Sidebar width (beats Tailwind utility order) */
        @media (min-width: 1024px) { aside.player-bar-width { width: 400px; flex-shrink: 0; } }
        @media (min-width: 1280px) { aside.player-bar-width { width: 460px; } }
        /* Board shrinks to leave room for the wider sidebar */
        @media (min-width: 1024px) {
            .board-wrapper { width: min(calc(100vw - 460px), calc(100vh - 180px), 840px); height: min(calc(100vw - 460px), calc(100vh - 180px), 840px); }
            main .player-bar-width:not(aside) { width: min(calc(100vw - 460px), calc(100vh - 180px), 840px); }
        }
        @media (min-width: 1280px) {
            .board-wrapper { width: min(calc(100vw - 520px), calc(100vh - 180px), 840px); height: min(calc(100vw - 520px), calc(100vh - 180px), 840px); }
            main .player-bar-width:not(aside) { width: min(calc(100vw - 520px), calc(100vh - 180px), 840px); }
        }

        .chess-grid {
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            grid-template-rows: repeat(8, 1fr);
            width: 100%;
            height: 100%;
        }

        .square {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: background-color 0.15s ease;
        }

        .square.light {
            background-color: #ebecd0;
        }

        .square.dark {
            background-color: #739552;
        }

        /* Highlights */
        .square.last-move::before {
            content: '';
            position: absolute;
            inset: 0;
            background-color: var(--highlight-last);
            pointer-events: none;
        }

        .square.selected::before {
            content: '';
            position: absolute;
            inset: 0;
            background-color: var(--highlight-select);
            pointer-events: none;
        }

        .square.in-check::after {
            content: '';
            position: absolute;
            inset: 0;
            background: var(--highlight-check);
            pointer-events: none;
            animation: pulseCheck 1.5s infinite;
        }

        @keyframes pulseCheck {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.65; }
        }

        /* Move indicators */
        .move-dot {
            width: 28%;
            height: 28%;
            border-radius: 50%;
            background-color: rgba(0, 0, 0, 0.14);
            pointer-events: none;
            z-index: 10;
            transition: transform 0.12s ease;
        }

        .square:hover .move-dot {
            transform: scale(1.25);
            background-color: rgba(0, 0, 0, 0.24);
        }

        .capture-ring {
            position: absolute;
            inset: 2%;
            border-radius: 50%;
            border: clamp(5px, 0.7vw, 8px) solid rgba(0, 0, 0, 0.14);
            pointer-events: none;
            z-index: 10;
            transition: transform 0.12s ease;
        }

        .square:hover .capture-ring {
            transform: scale(1.04);
            border-color: rgba(0, 0, 0, 0.26);
        }

        /* Castling Move Indicators */
        .castle-ring {
            position: absolute;
            inset: 10%;
            border-radius: 50%;
            border: 3.5px dashed rgba(38, 36, 33, 0.75);
            background-color: rgba(38, 36, 33, 0.12);
            pointer-events: none;
            z-index: 10;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.12s ease, background-color 0.12s ease;
        }

        .square:hover .castle-ring {
            transform: scale(1.08);
            background-color: rgba(38, 36, 33, 0.24);
        }

        .castle-badge {
            position: absolute;
            bottom: 3px;
            left: 50%;
            transform: translateX(-50%);
            font-family: 'JetBrains Mono', monospace;
            font-size: clamp(0.52rem, 0.85vw, 0.68rem);
            font-weight: 700;
            padding: 1px 4px;
            border-radius: 4px;
            background-color: rgba(38, 36, 33, 0.95);
            color: #a3d160;
            border: 1px solid rgba(129, 182, 76, 0.7);
            pointer-events: none;
            z-index: 12;
            white-space: nowrap;
            line-height: 1.1;
        }

        .square.castle-rook-target::after {
            content: '';
            position: absolute;
            inset: 4px;
            border-radius: 8px;
            border: 2.5px solid rgba(251, 191, 36, 0.85);
            background-color: rgba(251, 191, 36, 0.15);
            pointer-events: none;
            z-index: 9;
        }

        /* Piece Styling */
        .piece {
            width: 96%;
            height: 96%;
            z-index: 5;
            pointer-events: none;
            filter: drop-shadow(0 2px 2px rgba(0, 0, 0, 0.28));
            transition: transform 0.15s cubic-bezier(0.2, 0.8, 0.2, 1);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .piece svg {
            width: 100%;
            height: 100%;
        }

        .square:hover .piece {
            transform: translateY(-2px);
        }

        /* Infinity Gauntlet Cosmic Aura */
        .piece.gauntlet-piece {
            filter: drop-shadow(0 0 8px rgba(250, 204, 21, 0.85)) drop-shadow(0 0 14px rgba(168, 85, 247, 0.7));
            animation: gauntletPulse 2.2s infinite ease-in-out;
        }

        @keyframes gauntletPulse {
            0%, 100% {
                transform: scale(1);
                filter: drop-shadow(0 0 7px rgba(250, 204, 21, 0.8)) drop-shadow(0 0 12px rgba(168, 85, 247, 0.65));
            }
            50% {
                transform: scale(1.06);
                filter: drop-shadow(0 0 12px rgba(250, 204, 21, 1)) drop-shadow(0 0 20px rgba(192, 132, 252, 0.95));
            }
        }

        /* I HATE CHESS */
        .hate-overlay {
            position: fixed; inset: 0; z-index: 85; overflow: hidden; touch-action: none;
            display: flex; align-items: center; justify-content: center;
            background: radial-gradient(circle at 50% 50%, rgba(30, 27, 75, 0.95), rgba(2, 6, 23, 0.98));
            animation: rookFadeIn 0.35s ease-out forwards;
        }
        .hate-card {
            background: #0f172a; border: 2px solid rgba(250, 204, 21, 0.8); border-radius: 22px;
            padding: 1.6rem 1.8rem; text-align: center; box-shadow: 0 0 40px rgba(250, 204, 21, 0.35);
            max-width: 92vw;
        }
        .hate-q { font-family: 'JetBrains Mono', monospace; font-weight: 900; font-size: clamp(1.3rem, 5vw, 2.2rem); color: #fde68a; margin-bottom: 1.2rem; }
        .hate-btns { display: flex; gap: 1rem; justify-content: center; align-items: center; }
        .hate-btn { padding: 0.6rem 1.8rem; border-radius: 12px; font-weight: 800; font-size: 1.1rem; color: #fff; cursor: pointer; border: 2px solid rgba(255,255,255,0.35); }
        .hate-yes { background: #059669; }
        .hate-no { background: #e11d48; z-index: 2; transition: left 0.16s cubic-bezier(0.2, 0.9, 0.3, 1.25), top 0.16s cubic-bezier(0.2, 0.9, 0.3, 1.25); }
        .hate-stage { position: relative; text-align: center; animation: hatePop 0.55s cubic-bezier(0.2, 1.5, 0.4, 1) both; }
        .hate-photo { display: block; max-width: min(86vw, 560px); max-height: 64vh; border-radius: 14px; border: 3px solid rgba(250, 204, 21, 0.85); box-shadow: 0 0 40px rgba(250, 204, 21, 0.5); }
        .hate-bubble {
            margin-top: 1rem; display: inline-block; padding: 0.5rem 1.4rem; border-radius: 9999px; background: #fff; color: #0f172a;
            font-family: 'JetBrains Mono', monospace; font-weight: 900; font-size: clamp(1.3rem, 5vw, 2.4rem);
            opacity: 0; transform: scale(0.4);
        }
        .hate-bubble.show { opacity: 1; transform: scale(1); transition: all 0.35s cubic-bezier(0.2, 1.6, 0.4, 1); }
        .hate-overlay.shaking { animation: rookFadeIn 0.2s forwards, hateShake 0.2s infinite; }
        @keyframes hateShake {
            0% { transform: translate(0, 0); }
            25% { transform: translate(-1.5px, 1px); }
            50% { transform: translate(1.5px, -1px); }
            75% { transform: translate(-1px, -1.5px); }
            100% { transform: translate(1px, 1.5px); }
        }
        .hate-anim-layer { position: absolute; inset: 0; z-index: 30; pointer-events: auto; }
        .hate-hide-pieces .piece { visibility: hidden; }
        .hate-ghost {
            position: absolute; left: 0; top: 0; width: 12.5%; height: 12.5%;
            display: flex; align-items: center; justify-content: center; will-change: transform;
            transition: transform var(--d, 380ms) cubic-bezier(0.45, 0, 0.2, 1), opacity 0.25s;
        }
        .hate-ghost > div { width: 96%; height: 96%; filter: drop-shadow(0 2px 2px rgba(0, 0, 0, 0.28)); }
        .hate-ghost svg { width: 100%; height: 100%; }
        @keyframes hatePop { from { transform: scale(0.2) rotate(-8deg); opacity: 0; } to { transform: scale(1) rotate(0); opacity: 1; } }

        /* THE ROOOOOOK!!!! */
        .rook-overlay {
            position: fixed;
            inset: 0;
            z-index: 80;
            overflow: hidden;
            background: radial-gradient(circle at 50% 60%, rgba(30, 27, 75, 0.94), rgba(2, 6, 23, 0.97));
            animation: rookFadeIn 0.5s ease-out forwards;
            cursor: default;
        }
        .rook-overlay.shaking { animation: rookFadeIn 0.2s forwards, rookShake 0.12s infinite; }
        @keyframes rookFadeIn { from { opacity: 0; } to { opacity: 1; } }
        @keyframes rookShake {
            0% { transform: translate(0, 0); }
            25% { transform: translate(-7px, 5px); }
            50% { transform: translate(6px, -6px); }
            75% { transform: translate(-5px, -4px); }
            100% { transform: translate(5px, 6px); }
        }
        .rook-streamer {
            position: absolute;
            left: -30%;
            bottom: 8%;
            width: min(32vw, 300px);
            transition: left 0.9s cubic-bezier(0.2, 0.9, 0.3, 1.1);
        }
        .rook-streamer.in { left: 6%; }
        .rook-streamer-img {
            display: block;
            width: 100%;
            height: auto;
            border-radius: 18px;
            border: 3px solid rgba(250, 204, 21, 0.85);
            box-shadow: 0 0 28px rgba(250, 204, 21, 0.5), 0 10px 30px rgba(0, 0, 0, 0.6);
        }
        .rook-nametag {
            position: absolute;
            top: -2.4rem;
            left: 50%;
            transform: translateX(-50%);
            padding: 4px 14px;
            border-radius: 9999px;
            white-space: nowrap;
            font-family: 'JetBrains Mono', monospace;
            font-weight: 800;
            font-size: clamp(0.8rem, 1.8vw, 1.15rem);
            letter-spacing: 0.05em;
            color: #f8fafc;
            background: rgba(15, 23, 42, 0.92);
            border: 1.5px solid rgba(250, 204, 21, 0.85);
            box-shadow: 0 0 18px rgba(250, 204, 21, 0.55);
        }
        .rook-small {
            position: absolute;
            left: 22%;
            bottom: 18%;
            width: min(14vw, 120px);
            opacity: 0;
            transition: left 1.3s ease-in, opacity 0.3s, transform 0.5s;
            filter: drop-shadow(0 0 10px rgba(250, 250, 250, 0.7));
        }
        .rook-small.go { opacity: 1; left: 62%; }
        .rook-small.dead { opacity: 0; transform: scale(0.1) rotate(300deg); }
        .rook-pawn {
            position: absolute;
            left: 66%;
            bottom: 18%;
            width: min(11vw, 95px);
            opacity: 0;
            transition: opacity 0.4s;
        }
        .rook-pawn.show { opacity: 1; }
        .rook-title {
            position: absolute;
            top: 9%;
            left: 50%;
            transform: translateX(-50%);
            font-family: 'JetBrains Mono', monospace;
            font-weight: 900;
            font-size: clamp(1.6rem, 6.5vw, 4.6rem);
            letter-spacing: 0.04em;
            white-space: nowrap;
            color: #fde68a;
            text-shadow: 0 0 18px rgba(250, 204, 21, 0.9), 0 4px 0 #b45309, 0 0 40px rgba(239, 68, 68, 0.7);
            opacity: 0;
        }
        .rook-title.show { opacity: 1; animation: rookTitlePop 0.5s cubic-bezier(0.2, 1.6, 0.4, 1) both, rookShake 0.14s 0.5s infinite; }
        @keyframes rookTitlePop { from { transform: translateX(-50%) scale(0.3); } to { transform: translateX(-50%) scale(1); } }
        .rook-giant {
            position: absolute;
            left: 50%;
            bottom: -90%;
            width: min(70vw, 70vh);
            transform: translateX(-50%) scale(0.5);
            transition: bottom 1.6s cubic-bezier(0.15, 0.8, 0.2, 1), transform 1.6s ease-out;
            filter: drop-shadow(0 0 30px rgba(250, 204, 21, 0.9)) drop-shadow(0 0 70px rgba(239, 68, 68, 0.7));
        }
        .rook-giant.rise { bottom: -4%; transform: translateX(-50%) scale(1); }
        .rook-flash {
            position: absolute;
            inset: 0;
            background: #fff;
            opacity: 0;
            pointer-events: none;
        }
        .rook-flash.boom { animation: rookBoom 0.9s ease-out; }
        @keyframes rookBoom { 0% { opacity: 1; } 100% { opacity: 0; } }

        /* Gojo + Hollow Purple */
        .piece.gojo-piece {
            filter: drop-shadow(0 0 7px rgba(56, 189, 248, 0.9)) drop-shadow(0 0 12px rgba(168, 85, 247, 0.7));
            animation: gauntletPulse 2.6s infinite ease-in-out;
        }
        .hp-orb {
            position: absolute;
            width: 12%;
            aspect-ratio: 1;
            border-radius: 9999px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 47;
        }
        .hp-orb.blue { background: radial-gradient(circle, #e0f2fe 0%, #38bdf8 45%, #0369a1 100%); box-shadow: 0 0 25px 8px rgba(56, 189, 248, 0.85); }
        .hp-orb.red { background: radial-gradient(circle, #fee2e2 0%, #ef4444 45%, #991b1b 100%); box-shadow: 0 0 25px 8px rgba(239, 68, 68, 0.85); }
        .hp-orb.purple { background: radial-gradient(circle, #faf5ff 0%, #c084fc 40%, #6b21a8 100%); box-shadow: 0 0 40px 16px rgba(168, 85, 247, 0.95); }
        .hp-beam {
            position: absolute;
            pointer-events: none;
            z-index: 46;
            background: linear-gradient(90deg, rgba(88, 28, 135, 0) 0%, rgba(168, 85, 247, 0.85) 25%, rgba(250, 245, 255, 0.98) 50%, rgba(168, 85, 247, 0.85) 75%, rgba(88, 28, 135, 0) 100%);
            box-shadow: 0 0 40px 14px rgba(168, 85, 247, 0.75);
            animation: hpBeam 1.5s ease-out forwards;
        }
        @keyframes hpBeam {
            0% { opacity: 0; transform: scaleY(0); }
            20% { opacity: 1; transform: scaleY(1); }
            100% { opacity: 0; transform: scaleY(1); }
        }

        /* Main menu */
        #main-menu {
            background: #302e2b;
        }
        .menu-card {
            transition: transform 0.15s ease, border-color 0.15s ease, background-color 0.15s ease, box-shadow 0.15s ease;
        }
        .menu-card:hover { transform: translateY(-2px); }
        .menu-card.is-selected {
            border-color: #81b64c;
            background-color: #2f3a27;
            box-shadow: 0 0 0 1px rgba(129, 182, 76, 0.7);
        }
        .menu-chip.is-selected {
            background-color: #81b64c;
            border-color: #a3d160;
            color: #ffffff;
            font-weight: 700;
        }


        /* Jupiter (UFO + shooter) */
        .jup-layer { position: absolute; inset: 0; z-index: 52; pointer-events: none; overflow: hidden; }
        .jup-ufo {
            position: absolute;
            transform: translate(-50%, -50%);
            transition: left 1.3s ease-in-out, top 1.3s ease-in-out, opacity 0.6s ease;
            filter: drop-shadow(0 0 14px rgba(134, 239, 172, 0.8));
        }
        .jup-ufo svg { display: block; width: 100%; height: auto; animation: jupWobble 0.9s infinite ease-in-out; }
        @keyframes jupWobble { 0%, 100% { transform: rotate(-3deg); } 50% { transform: rotate(3deg); } }
        .jup-beam {
            position: absolute;
            transform: translateX(-50%);
            opacity: 0;
            clip-path: polygon(40% 0, 60% 0, 100% 100%, 0 100%);
            background: linear-gradient(180deg, rgba(187, 247, 208, 0.95) 0%, rgba(134, 239, 172, 0.45) 60%, rgba(134, 239, 172, 0.12) 100%);
            transition: opacity 0.4s ease;
        }
        .jup-beam.on { opacity: 1; }
        .jup-man {
            position: absolute;
            transform: translate(-50%, -100%);
            opacity: 0;
            transition: top 0.55s cubic-bezier(0.3, 0.9, 0.4, 1), opacity 0.35s ease;
        }
        .jup-man svg { display: block; width: 100%; height: auto; overflow: visible; }
        .jup-man .arm-up { display: none; }
        .jup-man.armed .arm-up { display: block; }
        .jup-man.armed .arm-down { display: none; }
        .jup-man.recoil svg { animation: jupRecoil 0.18s ease-out; }
        @keyframes jupRecoil { 0% { transform: translateX(0); } 40% { transform: translateX(-9px); } 100% { transform: translateX(0); } }
        .jup-bubble {
            position: absolute;
            transform: translate(-50%, -100%);
            padding: 4px 10px;
            border-radius: 12px;
            background: #ffffff;
            color: #0f172a;
            border: 2px solid #0f172a;
            font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
            font-weight: 800;
            font-size: clamp(10px, 1.9vw, 15px);
            white-space: nowrap;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.5);
            animation: jupPop 0.25s ease-out;
        }
        .jup-bubble::after {
            content: '';
            position: absolute;
            left: 50%;
            bottom: -9px;
            width: 12px;
            height: 12px;
            background: #ffffff;
            border-right: 2px solid #0f172a;
            border-bottom: 2px solid #0f172a;
            transform: translateX(-50%) rotate(45deg);
        }
        @keyframes jupPop { 0% { opacity: 0; transform: translate(-50%, -80%) scale(0.5); } 100% { opacity: 1; transform: translate(-50%, -100%) scale(1); } }
        .jup-dim { position: absolute; inset: 0; background: rgba(2, 6, 23, 0.42); opacity: 0; transition: opacity 0.8s ease; }
        .jup-tracer {
            position: absolute;
            height: 4px;
            transform-origin: 0 50%;
            border-radius: 2px;
            background: linear-gradient(90deg, #fffbeb, #fde047 60%, rgba(253, 224, 71, 0));
            box-shadow: 0 0 10px 3px rgba(253, 224, 71, 0.85);
            animation: jupTracer 0.45s ease-out forwards;
        }
        @keyframes jupTracer { 0% { opacity: 1; } 100% { opacity: 0; } }
        .jup-muzzle {
            position: absolute;
            width: 44px;
            height: 44px;
            transform: translate(-50%, -50%);
            border-radius: 9999px;
            background: radial-gradient(circle, #ffffff 0%, #fde047 40%, rgba(249, 115, 22, 0) 72%);
            animation: bombFlash 0.3s ease-out forwards;
        }

        /* Bomber */
        .piece.bomber-piece {
            filter: drop-shadow(0 0 7px rgba(239, 68, 68, 0.9)) drop-shadow(0 0 12px rgba(250, 204, 21, 0.6));
            animation: bomberTick 0.9s infinite ease-in-out;
        }
        @keyframes bomberTick {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.07); }
        }
        .bomb-spark { animation: bombSpark 0.25s infinite alternate; transform-origin: 56px 23px; }
        @keyframes bombSpark { 0% { opacity: 1; transform: scale(1); } 100% { opacity: 0.55; transform: scale(1.35); } }
        .bomb-flash {
            position: absolute;
            width: 38%;
            aspect-ratio: 1;
            border-radius: 9999px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 48;
            background: radial-gradient(circle, #ffffff 0%, #fde68a 28%, #f97316 62%, rgba(127, 29, 29, 0) 100%);
            animation: bombFlash 0.8s ease-out forwards;
        }
        @keyframes bombFlash {
            0% { opacity: 1; transform: translate(-50%, -50%) scale(0.2); }
            35% { opacity: 1; }
            100% { opacity: 0; transform: translate(-50%, -50%) scale(1.5); }
        }
        .bomb-ring {
            position: absolute;
            width: 12%;
            aspect-ratio: 1;
            border-radius: 9999px;
            border: 5px solid rgba(254, 240, 138, 0.95);
            box-shadow: 0 0 26px 8px rgba(249, 115, 22, 0.8);
            pointer-events: none;
            z-index: 47;
            animation: bombRing 0.8s ease-out forwards;
        }
        @keyframes bombRing {
            0% { opacity: 1; transform: translate(-50%, -50%) scale(0.3); }
            100% { opacity: 0; transform: translate(-50%, -50%) scale(4.2); }
        }

        /* Tycoon + Nuke */
        .piece.tycoon-piece {
            filter: drop-shadow(0 0 7px rgba(251, 146, 60, 0.9)) drop-shadow(0 0 12px rgba(239, 68, 68, 0.55));
            animation: gauntletPulse 2.6s infinite ease-in-out;
        }
        .nuke-flash {
            position: absolute;
            inset: 0;
            z-index: 48;
            pointer-events: none;
            background: radial-gradient(circle, #ffffff 0%, #fde68a 30%, #f97316 65%, rgba(127, 29, 29, 0.92) 100%);
            animation: nukeFlash 1.5s ease-out forwards;
        }
        @keyframes nukeFlash { 0% { opacity: 0; } 8% { opacity: 1; } 100% { opacity: 0; } }
        .nuke-ring {
            position: absolute;
            width: 10%;
            aspect-ratio: 1;
            border-radius: 9999px;
            border: 6px solid rgba(254, 240, 138, 0.95);
            box-shadow: 0 0 40px 12px rgba(249, 115, 22, 0.85), inset 0 0 30px rgba(249, 115, 22, 0.7);
            pointer-events: none;
            z-index: 47;
            animation: nukeRing 1.3s ease-out forwards;
        }
        @keyframes nukeRing {
            0% { opacity: 1; transform: translate(-50%, -50%) scale(0.2); }
            100% { opacity: 0; transform: translate(-50%, -50%) scale(14); }
        }
        .nuke-cloud {
            position: absolute;
            left: 50%;
            top: 55%;
            font-size: clamp(3rem, 12vw, 7rem);
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 49;
            animation: nukeCloud 2.2s ease-out forwards;
        }
        @keyframes nukeCloud {
            0% { opacity: 0; transform: translate(-50%, -20%) scale(0.3); }
            25% { opacity: 1; }
            100% { opacity: 0; transform: translate(-50%, -90%) scale(1.6); }
        }
        .nuke-missile {
            position: absolute;
            z-index: 50;
            pointer-events: none;
            filter: drop-shadow(0 0 8px rgba(251, 146, 60, 0.95));
        }
        .nuke-missile svg { display: block; width: 100%; height: auto; }
        .nuke-puff {
            position: absolute;
            width: 12px;
            height: 12px;
            border-radius: 9999px;
            background: radial-gradient(circle, rgba(255, 237, 213, 0.95) 0%, rgba(249, 115, 22, 0.65) 50%, rgba(71, 85, 105, 0) 100%);
            pointer-events: none;
            z-index: 45;
            animation: nukePuff 0.85s ease-out forwards;
        }
        @keyframes nukePuff {
            0% { opacity: 0.95; transform: translate(-50%, -50%) scale(0.6); }
            100% { opacity: 0; transform: translate(-50%, -50%) scale(3.4); }
        }
        .nuke-target {
            position: absolute;
            width: 16%;
            aspect-ratio: 1;
            border-radius: 9999px;
            border: 3px dashed rgba(239, 68, 68, 0.95);
            background: radial-gradient(circle, rgba(239, 68, 68, 0.22) 0%, rgba(239, 68, 68, 0) 70%);
            pointer-events: none;
            z-index: 44;
            transform: translate(-50%, -50%);
            animation: nukeTarget 0.9s linear infinite;
        }
        @keyframes nukeTarget {
            0% { transform: translate(-50%, -50%) scale(1.25) rotate(0deg); opacity: 0.6; }
            50% { opacity: 1; }
            100% { transform: translate(-50%, -50%) scale(0.8) rotate(90deg); opacity: 0.6; }
        }
        .nuke-shake { animation: nukeShake 0.7s linear; }
        @keyframes nukeShake {
            0%, 100% { transform: translate(0, 0); }
            10% { transform: translate(-9px, 5px); }
            25% { transform: translate(8px, -6px); }
            40% { transform: translate(-7px, -4px); }
            55% { transform: translate(6px, 6px); }
            70% { transform: translate(-4px, 3px); }
            85% { transform: translate(3px, -2px); }
        }

        /* Cosmic Snap Shockwave Flash */
        @keyframes snapShockwave {
            0% {
                opacity: 0.95;
                transform: scale(0.25);
            }
            55% {
                opacity: 0.85;
                transform: scale(1.15);
            }
            100% {
                opacity: 0;
                transform: scale(1.65);
            }
        }

        .snap-shockwave-overlay {
            position: absolute;
            inset: 0;
            background: radial-gradient(circle, rgba(254, 240, 138, 0.95) 0%, rgba(250, 204, 21, 0.7) 25%, rgba(168, 85, 247, 0.55) 55%, transparent 80%);
            pointer-events: none;
            z-index: 46;
            animation: snapShockwave 0.85s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        .snap-callout {
            position: absolute;
            font-family: 'JetBrains Mono', monospace;
            font-weight: 800;
            font-size: clamp(0.85rem, 1.5vw, 1.15rem);
            letter-spacing: 0.06em;
            color: #fef08a;
            background: rgba(15, 23, 42, 0.88);
            border: 1.5px solid rgba(250, 204, 21, 0.85);
            padding: 6px 14px;
            border-radius: 9999px;
            box-shadow: 0 0 25px rgba(250, 204, 21, 0.7), 0 0 40px rgba(168, 85, 247, 0.65);
            pointer-events: none;
            z-index: 49;
            white-space: nowrap;
            transform: translate(-50%, -50%);
            animation: snapCalloutFloat 1.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes snapCalloutFloat {
            0% { opacity: 0; transform: translate(-50%, -30%) scale(0.7); }
            15% { opacity: 1; transform: translate(-50%, -55%) scale(1.08); }
            75% { opacity: 1; transform: translate(-50%, -75%) scale(1); }
            100% { opacity: 0; transform: translate(-50%, -105%) scale(0.95); }
        }

        /* Gauntlet Placement Mode Targeting */
        .gauntlet-placing .chess-grid,
        .gauntlet-placing .square {
            cursor: cell !important;
        }

        .gauntlet-placing .square:hover::after {
            content: '🧤';
            position: absolute;
            inset: 4px;
            border-radius: 8px;
            border: 2.5px dashed rgba(250, 204, 21, 0.95);
            background: radial-gradient(circle, rgba(250, 204, 21, 0.28), rgba(168, 85, 247, 0.22));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: clamp(1.1rem, 2.2vw, 1.65rem);
            pointer-events: none;
            z-index: 15;
            box-shadow: 0 0 14px rgba(250, 204, 21, 0.55);
        }

        /* Rank and File Labels */
        .coord-label {
            position: absolute;
            font-size: clamp(0.65rem, 1.1vw, 0.85rem);
            font-weight: 800;
            line-height: 1;
            pointer-events: none;
            z-index: 2;
        }

        .coord-rank {
            top: 4px;
            left: 5px;
        }

        .coord-file {
            bottom: 4px;
            right: 5px;
        }

        .light .coord-label { color: #739552; }
        .dark .coord-label { color: #ebecd0; }

        /* Custom Scrollbar for Move History */
        .custom-scroll::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scroll::-webkit-scrollbar-track {
            background: #262421;
            border-radius: 4px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: #4b4947;
            border-radius: 4px;
        }
        .custom-scroll::-webkit-scrollbar-thumb:hover {
            background: #5f5d5a;
        }

        /* Button Tactile Effects */
        .btn-game {
            transition: all 0.15s ease;
        }
        .btn-game:active:not(:disabled) {
            transform: translateY(1px);
        }
        .btn-chess-green {
            background-color: var(--cc-green);
            color: #ffffff;
            box-shadow: 0 4px 0 var(--cc-green-shadow);
            text-shadow: 0 1px 0 rgba(0, 0, 0, 0.2);
        }
        .btn-chess-green:hover:not(:disabled) { background-color: var(--cc-green-hover); }
        .btn-chess-green:active:not(:disabled) {
            transform: translateY(3px);
            box-shadow: 0 1px 0 var(--cc-green-shadow);
        }

        /* ========================================================================
           SECRET TACTICAL SNIPER RIFLE MODE STYLES
           ======================================================================== */
        .sniper-active .chess-grid,
        .sniper-active .square {
            cursor: crosshair !important;
        }

        @keyframes boardRecoil {
            0% { transform: translate(0, 0) scale(1); }
            18% { transform: translate(-5px, 6px) scale(0.992); }
            40% { transform: translate(4px, -4px) scale(1.004); }
            65% { transform: translate(-2px, 2px) scale(0.998); }
            100% { transform: translate(0, 0) scale(1); }
        }

        .board-recoil {
            animation: boardRecoil 0.32s cubic-bezier(0.22, 1, 0.36, 1);
        }

        @keyframes muzzleFlash {
            0% { opacity: 0.75; }
            100% { opacity: 0; }
        }

        .muzzle-flash-overlay {
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at 85% 95%, rgba(254, 240, 138, 0.85) 0%, rgba(249, 115, 22, 0.45) 35%, transparent 70%);
            pointer-events: none;
            z-index: 45;
            animation: muzzleFlash 0.22s ease-out forwards;
        }

        /* Dynamic Sniper Scope Reticle Overlay */
        #sniper-scope-reticle {
            position: absolute;
            width: 150px;
            height: 150px;
            margin-left: -75px;
            margin-top: -75px;
            border-radius: 50%;
            border: 2px solid rgba(239, 68, 68, 0.85);
            box-shadow: 0 0 0 9999px rgba(2, 6, 23, 0.22), inset 0 0 22px rgba(239, 68, 68, 0.35), 0 0 18px rgba(239, 68, 68, 0.45);
            pointer-events: none;
            z-index: 35;
            transition: transform 0.05s linear, border-color 0.15s ease;
        }

        #sniper-scope-reticle.friendly-target {
            border-color: rgba(250, 204, 21, 0.9);
            box-shadow: 0 0 0 9999px rgba(2, 6, 23, 0.22), inset 0 0 22px rgba(250, 204, 21, 0.35), 0 0 18px rgba(250, 204, 21, 0.45);
        }

        .sniper-laser-dot {
            position: absolute;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background-color: #ef4444;
            box-shadow: 0 0 10px 3px rgba(239, 68, 68, 0.95);
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            pointer-events: none;
        }

        .sniper-callout {
            position: absolute;
            font-family: 'JetBrains Mono', monospace;
            font-weight: 800;
            font-size: 0.78rem;
            letter-spacing: 0.04em;
            color: #fef08a;
            text-shadow: 0 2px 6px rgba(0, 0, 0, 0.95), 0 0 12px rgba(239, 68, 68, 0.9);
            pointer-events: none;
            z-index: 48;
            white-space: nowrap;
            transform: translate(-50%, -50%);
            animation: calloutFloat 1.05s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes calloutFloat {
            0% { opacity: 0; transform: translate(-50%, -20%) scale(0.75); }
            20% { opacity: 1; transform: translate(-50%, -65%) scale(1.08); }
            80% { opacity: 1; transform: translate(-50%, -115%) scale(1); }
            100% { opacity: 0; transform: translate(-50%, -145%) scale(0.95); }
        }

        .bullet-crater {
            position: absolute;
            width: 34%;
            height: 34%;
            border-radius: 50%;
            background: radial-gradient(circle, #090d16 18%, rgba(30, 41, 59, 0.85) 48%, rgba(239, 68, 68, 0.35) 68%, transparent 78%);
            pointer-events: none;
            z-index: 4;
            animation: craterFade 3.5s ease-out forwards;
        }

        @keyframes craterFade {
            0% { opacity: 0.95; transform: scale(0.6); }
            12% { opacity: 0.95; transform: scale(1.05); }
            75% { opacity: 0.65; transform: scale(1); }
            100% { opacity: 0; transform: scale(1); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-between px-2 py-2 sm:px-4 sm:py-2.5 bg-[#302e2b] text-slate-100">

    <!-- Top Navigation / Header -->
    <header class="w-full max-w-[1360px] flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-800/80">
        <div id="brand-secret-trigger" class="flex items-center gap-2.5 cursor-pointer group" title="Grandmaster Chess">
            <div id="brand-icon-box" class="w-8 h-8 rounded-xl bg-[#81b64c] flex items-center justify-center shadow-lg shadow-black/30 text-white font-bold text-lg transition-transform group-active:scale-90">
                ♞
            </div>
            <div>
                <h1 class="text-base sm:text-lg font-bold tracking-tight text-white leading-tight">Grandmaster Chess</h1>
                <p class="text-[11px] text-slate-400 hidden sm:block">Standard Rules • Minimax Engine • Infinity Gauntlet • Sandbox</p>
            </div>
        </div>

        <!-- Global Controls -->
        <div class="flex items-center gap-1.5 sm:gap-2">
            <button id="btn-menu" class="btn-game px-2.5 py-1.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-700/80 text-slate-200 flex items-center gap-1.5 text-xs sm:text-sm font-medium" title="Main Menu">
                <span>☰</span>
                <span class="hidden sm:inline">Menu</span>
            </button>
            <button id="btn-sound" class="btn-game px-2.5 py-1.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-700/80 text-slate-200 flex items-center gap-1.5 text-xs sm:text-sm font-medium" title="Toggle Sound">
                <span id="sound-icon">🔊</span>
                <span class="hidden md:inline">Sound</span>
            </button>
            <button id="btn-flip" class="btn-game px-2.5 py-1.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-700/80 text-slate-200 flex items-center gap-1.5 text-xs sm:text-sm font-medium" title="Flip Board">
                <span>⇅</span>
                <span class="hidden sm:inline">Flip</span>
            </button>
            <button id="btn-undo" class="btn-game px-2.5 py-1.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-700/80 text-slate-200 flex items-center gap-1.5 text-xs sm:text-sm font-medium disabled:opacity-40 disabled:cursor-not-allowed" title="Undo Move">
                <span>↩</span>
                <span class="hidden sm:inline">Undo</span>
            </button>
            <button id="btn-new-game" class="btn-game px-3 py-1.5 rounded-xl btn-chess-green font-semibold text-xs sm:text-sm flex items-center gap-1">
                <span>＋</span>
                <span>New Game</span>
            </button>
        </div>
    </header>

    <!-- Main Content Area -->
    <main class="w-full max-w-[1600px] flex-1 flex flex-col lg:flex-row items-center lg:items-center justify-center gap-4 xl:gap-6 my-1.5">

        <!-- Left / Center: Board Column -->
        <div class="w-full lg:w-auto flex flex-col items-center justify-center gap-2">

            <!-- Top Player Bar (Opponent / Black by default) -->
            <div id="top-player-bar" class="player-bar-width flex items-center justify-between px-0.5 py-0.5">
                <div class="flex items-center gap-2.5">
                    <div id="top-avatar" class="w-10 h-10 rounded bg-slate-700 flex items-center justify-center text-2xl">
                        ♚
                    </div>
                    <div class="flex items-center gap-3">
                        <div class="flex items-center gap-2">
                            <span id="top-name" class="text-sm font-bold text-white">Stockfish Lite (Medium)</span>
                            <span id="top-thinking" class="hidden text-[11px] px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/30 animate-pulse">Thinking...</span>
                        </div>
                        <div id="top-captured" class="flex items-center gap-0.5 h-5 text-xs text-slate-400"></div>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <span id="top-advantage" class="text-xs font-bold text-emerald-400 mono"></span>
                    <div id="top-clock" class="game-clock hidden mono text-lg sm:text-2xl font-bold px-3 py-1 rounded">
                        10:00
                    </div>
                </div>
            </div>

            <!-- 8x8 Chessboard Container -->
            <div id="board-wrapper" class="board-wrapper rounded-[3px] overflow-hidden relative">
                <div id="chessboard" class="chess-grid"></div>

                <!-- Gauntlet Square Placement HUD Banner -->
                <div id="gauntlet-hud" class="hidden absolute top-2.5 left-1/2 -translate-x-1/2 z-30 flex items-center gap-2 px-3.5 py-1 rounded-full bg-slate-950/92 border border-amber-400/80 shadow-lg shadow-purple-950/70 backdrop-blur-sm whitespace-nowrap">
                    <span class="w-2 h-2 rounded-full bg-amber-400 animate-ping"></span>
                    <span id="gauntlet-hud-text" class="mono text-[11px] font-bold tracking-wider text-amber-200">CLICK ANY SQUARE TO PLACE WHITE GAUNTLET • [ESC] CANCEL</span>
                    <button id="btn-cancel-gauntlet" type="button" class="ml-1 px-2 py-0.5 rounded-full bg-rose-500/30 hover:bg-rose-500/50 border border-rose-400/60 text-rose-200 mono text-[10px] font-bold transition-colors">
                        ✕ Unequip
                    </button>
                </div>

                <!-- Tactical Sniper HUD & Scope Overlay (Hidden unless Sniper Mode is active) -->
                <div id="sniper-hud" class="hidden absolute top-2.5 left-1/2 -translate-x-1/2 z-30 pointer-events-none flex items-center gap-2 px-3 py-1 rounded-full bg-slate-950/90 border border-rose-500/70 shadow-lg shadow-rose-950/60 backdrop-blur-sm whitespace-nowrap">
                    <span class="w-2 h-2 rounded-full bg-rose-500 animate-ping"></span>
                    <span id="sniper-hud-text" class="mono text-[11px] font-bold tracking-wider text-rose-300">SNIPER ACTIVE — CLICK PIECE TO FIRE • [ESC/S] EXIT</span>
                </div>

                <div id="sniper-scope-reticle" class="hidden">
                    <svg viewBox="0 0 150 150" class="w-full h-full opacity-90">
                        <line x1="75" y1="6" x2="75" y2="54" stroke="#ef4444" stroke-width="1.2"/>
                        <line x1="75" y1="96" x2="75" y2="144" stroke="#ef4444" stroke-width="1.2"/>
                        <line x1="6" y1="75" x2="54" y2="75" stroke="#ef4444" stroke-width="1.2"/>
                        <line x1="96" y1="75" x2="144" y2="75" stroke="#ef4444" stroke-width="1.2"/>
                        <circle cx="75" cy="75" r="34" fill="none" stroke="#ef4444" stroke-width="1" stroke-dasharray="4 4"/>
                        <!-- Mildot hash ticks -->
                        <line x1="71" y1="32" x2="79" y2="32" stroke="#ef4444" stroke-width="1"/>
                        <line x1="71" y1="118" x2="79" y2="118" stroke="#ef4444" stroke-width="1"/>
                        <line x1="32" y1="71" x2="32" y2="79" stroke="#ef4444" stroke-width="1"/>
                        <line x1="118" y1="71" x2="118" y2="79" stroke="#ef4444" stroke-width="1"/>
                    </svg>
                    <div class="sniper-laser-dot"></div>
                    <div id="sniper-target-tag" class="hidden absolute -bottom-6 left-1/2 -translate-x-1/2 px-2 py-0.5 rounded bg-slate-950/95 border border-rose-500/70 mono text-[10px] font-bold text-rose-200 whitespace-nowrap shadow">
                        LOCKED
                    </div>
                </div>

                <!-- Ballistics & Cosmic Snap FX Canvas -->
                <canvas id="sniper-fx-canvas" class="absolute inset-0 w-full h-full pointer-events-none z-40"></canvas>

                <!-- Pawn Promotion Overlay Modal -->
                <div id="promotion-modal" class="hidden absolute inset-0 bg-slate-950/80 backdrop-blur-sm z-30 flex flex-col items-center justify-center p-4">
                    <div class="bg-slate-900 border border-slate-700 rounded-2xl p-5 shadow-2xl text-center max-w-xs w-full">
                        <h3 class="text-base font-bold text-white mb-1">Promote Pawn</h3>
                        <p class="text-xs text-slate-400 mb-4">Choose a piece for promotion</p>
                        <div id="promotion-choices" class="grid grid-cols-4 gap-2"></div>
                    </div>
                </div>

                <!-- Game Over Overlay Banner -->
                <div id="gameover-modal" class="hidden absolute inset-0 bg-slate-950/75 backdrop-blur-sm z-20 flex flex-col items-center justify-center p-4">
                    <div class="bg-slate-900 border border-slate-700 rounded-2xl p-6 shadow-2xl text-center max-w-sm w-full transform transition-all">
                        <div id="gameover-icon" class="text-4xl mb-2">🏆</div>
                        <h2 id="gameover-title" class="text-xl font-bold text-white mb-1">Checkmate!</h2>
                        <p id="gameover-subtitle" class="text-sm text-slate-300 mb-5">White wins the game.</p>
                        <div class="flex gap-2.5 justify-center">
                            <button id="btn-review-board" class="btn-game px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-sm font-medium text-slate-200">
                                Inspect Board
                            </button>
                            <button id="btn-play-again" class="btn-game px-4 py-2 rounded-xl btn-chess-green font-bold text-sm">
                                Play Again
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Bottom Player Bar (User / White by default) -->
            <div id="bottom-player-bar" class="player-bar-width flex items-center justify-between px-0.5 py-0.5">
                <div class="flex items-center gap-2.5">
                    <div id="bottom-avatar" class="w-10 h-10 rounded bg-slate-200 text-slate-900 flex items-center justify-center text-2xl font-bold">
                        ♔
                    </div>
                    <div class="flex items-center gap-3">
                        <div class="flex items-center gap-2">
                            <span id="bottom-name" class="text-sm font-bold text-white">You (White)</span>
                        </div>
                        <div id="bottom-captured" class="flex items-center gap-0.5 h-5 text-xs text-slate-400"></div>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <span id="bottom-advantage" class="text-xs font-bold text-emerald-400 mono"></span>
                    <div id="bottom-clock" class="game-clock hidden mono text-lg sm:text-2xl font-bold px-3 py-1 rounded">
                        10:00
                    </div>
                </div>
            </div>
        </div>

        <!-- Right Side Panel: Settings, Status & Move History -->
        <aside class="player-bar-width lg:w-[400px] xl:w-[460px] lg:shrink-0 lg:max-h-[calc(100vh-90px)] lg:overflow-y-auto custom-scroll flex flex-col gap-3 bg-slate-900/90 border border-slate-800 rounded-2xl p-4 shadow-xl">

            <!-- Game Status Banner -->
            <div id="status-banner" class="rounded-xl p-3 bg-slate-950 border border-slate-800 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <span id="turn-indicator-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-[0_0_8px_rgba(52,211,153,0.8)]"></span>
                    <span id="status-text" class="text-base sm:text-lg font-semibold text-slate-100">White to move</span>
                </div>
                <span id="move-counter" class="text-sm mono text-slate-400">Move 1</span>
            </div>

            <!-- Match Configuration Card -->
            <div class="bg-slate-950/60 border border-slate-800/80 rounded-xl p-3.5 space-y-3">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold uppercase tracking-wider text-slate-400">Game Setup</span>
                    <span class="text-xs text-slate-500">Applies on New Game</span>
                </div>

                <!-- Mode Selector -->
                <div class="grid grid-cols-2 gap-2">
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">Mode</label>
                        <select id="select-mode" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-2 text-sm text-slate-200 focus:outline-none focus:border-[#81b64c]">
                            <option value="ai" selected>Player vs AI</option>
                            <option value="pvp">2 Players (Local)</option>
                            <option value="online">Online (PeerJS)</option>
                            <option value="sandbox">Free Move (Sandbox)</option>
                        </select>
                    </div>
                    <div id="ai-difficulty-group">
                        <label class="block text-xs text-slate-400 mb-1">AI Difficulty</label>
                        <select id="select-difficulty" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-2 text-sm text-slate-200 focus:outline-none focus:border-[#81b64c]">
                            <option value="1">Easy (Depth 1)</option>
                            <option value="2" selected>Medium (Depth 2)</option>
                            <option value="3">Hard (Depth 3)</option>
                        </select>
                    </div>
                </div>

                <!-- Online (PeerJS) Panel -->
                <div id="online-panel" class="hidden rounded-xl border border-slate-700 bg-slate-900/70 p-2.5 space-y-2">
                    <div class="text-xs text-slate-400">🌐 Online game (peer-to-peer) — host plays White, guest plays Black. The host's clock setting applies to both players.</div>
                    <div class="grid grid-cols-2 gap-1.5">
                        <button id="btn-online-create" type="button" class="btn-game px-2 py-2 rounded-lg btn-chess-green text-sm font-bold">Create room</button>
                        <button id="btn-online-leave" type="button" class="btn-game px-2 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-sm font-semibold">Leave</button>
                    </div>
                    <div class="flex gap-1.5">
                        <input id="input-online-code" type="text" maxlength="5" autocomplete="off" placeholder="ROOM CODE" class="min-w-0 flex-1 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-2 text-sm text-slate-200 mono uppercase focus:outline-none focus:border-[#81b64c]">
                        <button id="btn-online-join" type="button" class="btn-game px-3 py-2 rounded-lg btn-chess-green text-sm font-bold">Join</button>
                    </div>
                    <div id="online-code-row" class="hidden flex items-center gap-1.5">
                        <div id="online-code-value" class="min-w-0 flex-1 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-2 mono text-lg font-bold tracking-widest text-emerald-300 text-center" style="user-select:text;-webkit-user-select:text;cursor:text"></div>
                        <button id="btn-online-copy" type="button" class="btn-game px-3 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-sm font-semibold whitespace-nowrap" title="Copy the room code">📋 Copy</button>
                    </div>
                    <div id="online-status" class="text-xs text-slate-300 mono break-words" style="user-select:text;-webkit-user-select:text">Not connected</div>
                </div>

                <!-- Side & Clock Selector -->
                <div class="grid grid-cols-2 gap-2">
                    <div id="player-side-group">
                        <label class="block text-xs text-slate-400 mb-1">Play As</label>
                        <select id="select-side" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-2 text-sm text-slate-200 focus:outline-none focus:border-[#81b64c]">
                            <option value="w" selected>White</option>
                            <option value="b">Black</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">Chess Clock</label>
                        <select id="select-clock" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-2 text-sm text-slate-200 focus:outline-none focus:border-[#81b64c]">
                            <option value="0">Unlimited</option>
                            <option value="60">1 Min (Bullet)</option>
                            <option value="180">3 Min (Blitz)</option>
                            <option value="300">5 Min (Blitz)</option>
                            <option value="600" selected>10 Min (Rapid)</option>
                            <option value="900">15 Min (Rapid)</option>
                            <option value="1800">30 Min (Classical)</option>
                        </select>
                    </div>
                </div>

                <!-- Sandbox Tools Panel (Shown only in Free Move / Sandbox mode) -->
                <div id="sandbox-tools" class="hidden pt-2.5 border-t border-slate-800/80 space-y-2.5">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-purple-300 flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-purple-400 animate-pulse"></span>
                            Sandbox Palette
                        </span>
                        <div class="flex items-center gap-1.5">
                            <button id="btn-sandbox-clear" class="px-2 py-1 rounded-md bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/40 text-rose-300 text-xs font-medium transition-colors" title="Clear all pieces">
                                Clear Board
                            </button>
                            <button id="btn-sandbox-reset" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 text-xs font-medium transition-colors" title="Reset to standard starting position">
                                Reset
                            </button>
                        </div>
                    </div>

                    <!-- Piece Spawner / Eraser Grid -->
                    <div id="sandbox-palette" class="grid grid-cols-8 gap-1 bg-slate-900/90 p-1.5 rounded-lg border border-slate-800"></div>

                    <!-- Quick Castling Controls in Sandbox -->
                    <div class="space-y-1.5 pt-1">
                        <span class="block text-[10px] font-semibold uppercase tracking-wider text-slate-400">Quick Castle</span>
                        <div class="grid grid-cols-2 gap-1.5">
                            <button id="btn-castle-wK" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-xs font-medium transition-colors mono">
                                ♔ White O-O
                            </button>
                            <button id="btn-castle-wQ" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-xs font-medium transition-colors mono">
                                ♔ White O-O-O
                            </button>
                            <button id="btn-castle-bK" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-xs font-medium transition-colors mono">
                                ♚ Black O-O
                            </button>
                            <button id="btn-castle-bQ" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-xs font-medium transition-colors mono">
                                ♚ Black O-O-O
                            </button>
                        </div>
                    </div>

                    <p id="sandbox-hint" class="text-xs text-slate-400 leading-tight">
                        Click any piece to move it, click an Infinity Gauntlet 🧤 to Snap the entire enemy team away, or use the palette to spawn/erase pieces.
                    </p>
                </div>
            </div>

            <!-- Move History (SAN) -->
            <div class="flex-1 flex flex-col min-h-[180px] max-h-[320px] bg-slate-950/60 border border-slate-800/80 rounded-xl overflow-hidden">
                <div class="px-3.5 py-2 border-b border-slate-800/80 flex items-center justify-between bg-slate-900/50">
                    <span class="text-sm font-semibold uppercase tracking-wider text-slate-400">Move History</span>
                    <button id="btn-copy-pgn" class="text-xs text-emerald-400 hover:text-emerald-300 font-medium transition-colors" title="Copy Move List">
                        Copy PGN
                    </button>
                </div>
                <div id="move-history-list" class="flex-1 overflow-y-auto custom-scroll p-2 space-y-0.5 text-sm mono">
                    <div class="text-slate-500 text-center py-8 italic font-sans">No moves yet. Make your first move!</div>
                </div>
            </div>

            <!-- Online Chat (shown only in Online mode) -->
            <div id="chat-panel" class="hidden">
                <div class="flex flex-col min-h-[170px] max-h-[260px] bg-slate-950/60 border border-slate-800/80 rounded-xl overflow-hidden">
                    <div class="px-3.5 py-2 border-b border-slate-800/80 flex items-center justify-between bg-slate-900/50">
                        <span class="text-sm font-semibold uppercase tracking-wider text-slate-400">💬 Chat</span>
                        <span id="chat-state" class="text-xs text-slate-500">Not connected</span>
                    </div>
                    <div id="chat-messages" class="chat-selectable flex-1 overflow-y-auto custom-scroll p-2 space-y-1 text-sm min-h-[90px]">
                        <div class="text-slate-500 text-center py-4 italic">Messages with your opponent appear here.</div>
                    </div>
                    <div class="flex gap-1.5 p-2 border-t border-slate-800/80 bg-slate-900/40">
                        <input id="chat-input" type="text" maxlength="200" autocomplete="off" placeholder="Message your opponent…" class="min-w-0 flex-1 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-2 text-sm text-slate-200 focus:outline-none focus:border-[#81b64c]">
                        <button id="btn-chat-send" type="button" class="btn-game px-3 py-2 rounded-lg btn-chess-green text-sm font-bold">Send</button>
                    </div>
                </div>
            </div>

            <!-- Quick Toast Notification -->
            <div id="toast-msg" class="hidden text-center text-sm py-2 px-3 rounded-lg bg-slate-800 text-amber-300 border border-slate-700">
                PGN copied to clipboard!
            </div>
        </aside>
    </main>

    <!-- Admin Panel Toggle (appears only after the password has been entered) -->
    <!-- Main Menu -->
    <div id="main-menu" class="fixed inset-0 overflow-y-auto flex items-start sm:items-center justify-center p-4" style="z-index: 70;">
        <div class="w-full max-w-2xl my-auto py-4">
            <div class="text-center mb-6">
                <div class="mx-auto w-16 h-16 rounded-2xl bg-[#81b64c] flex items-center justify-center shadow-2xl shadow-black/40 text-white font-bold text-4xl">♞</div>
                <h1 class="mt-3 text-3xl sm:text-4xl font-extrabold tracking-tight text-white">Grandmaster Chess</h1>
                <p class="mt-1 text-sm text-slate-400">Pick a mode, set the clock, and play.</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <button type="button" data-menu-mode="ai" class="menu-card text-left rounded-xl border-2 border-transparent bg-slate-900 hover:bg-slate-800 p-4">
                    <div class="text-2xl">🤖</div>
                    <div class="mt-1 font-bold text-white">Play vs Computer</div>
                    <div class="text-xs text-slate-400">Minimax engine with three difficulty levels.</div>
                </button>
                <button type="button" data-menu-mode="pvp" class="menu-card text-left rounded-xl border-2 border-transparent bg-slate-900 hover:bg-slate-800 p-4">
                    <div class="text-2xl">👥</div>
                    <div class="mt-1 font-bold text-white">2 Players (Local)</div>
                    <div class="text-xs text-slate-400">Pass and play on the same screen.</div>
                </button>
                <button type="button" data-menu-mode="online" class="menu-card text-left rounded-xl border-2 border-transparent bg-slate-900 hover:bg-slate-800 p-4">
                    <div class="text-2xl">🌐</div>
                    <div class="mt-1 font-bold text-white">Play Online</div>
                    <div class="text-xs text-slate-400">Peer-to-peer with a room code, clocks and chat.</div>
                </button>
                <button type="button" data-menu-mode="sandbox" class="menu-card text-left rounded-xl border-2 border-transparent bg-slate-900 hover:bg-slate-800 p-4">
                    <div class="text-2xl">🧪</div>
                    <div class="mt-1 font-bold text-white">Free Move (Sandbox)</div>
                    <div class="text-xs text-slate-400">Move any piece anywhere. Set up positions and experiment.</div>
                </button>
            </div>

            <div class="mt-4 rounded-2xl border border-slate-800 bg-slate-900/60 p-4 space-y-3">
                <div id="menu-ai-options" class="space-y-3">
                    <div>
                        <div class="text-[11px] uppercase tracking-wider text-slate-400 mb-1.5">Difficulty</div>
                        <div class="flex flex-wrap gap-1.5">
                            <button type="button" data-menu-diff="1" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">Easy</button>
                            <button type="button" data-menu-diff="2" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">Medium</button>
                            <button type="button" data-menu-diff="3" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">Hard</button>
                        </div>
                    </div>
                    <div>
                        <div class="text-[11px] uppercase tracking-wider text-slate-400 mb-1.5">Play as</div>
                        <div class="flex flex-wrap gap-1.5">
                            <button type="button" data-menu-side="w" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">White</button>
                            <button type="button" data-menu-side="b" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">Black</button>
                            <button type="button" data-menu-side="r" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">Random</button>
                        </div>
                    </div>
                </div>

                <div id="menu-clock-group">
                    <div class="text-[11px] uppercase tracking-wider text-slate-400 mb-1.5">Time control</div>
                    <div class="flex flex-wrap gap-1.5">
                        <button type="button" data-menu-clock="0" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">Unlimited</button>
                        <button type="button" data-menu-clock="60" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">1 min</button>
                        <button type="button" data-menu-clock="180" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">3 min</button>
                        <button type="button" data-menu-clock="300" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">5 min</button>
                        <button type="button" data-menu-clock="600" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">10 min</button>
                        <button type="button" data-menu-clock="900" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">15 min</button>
                        <button type="button" data-menu-clock="1800" class="menu-chip btn-game px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-200 text-xs">30 min</button>
                    </div>
                </div>

                <div id="menu-online-group" class="hidden space-y-2">
                    <div class="text-[11px] text-slate-400">The host plays White, the guest plays Black. The host's time control applies to both players.</div>
                    <button id="btn-menu-create" type="button" class="btn-game w-full px-4 py-2.5 rounded-xl btn-chess-green font-bold text-sm">Create room</button>
                    <div class="flex gap-2">
                        <input id="menu-online-code" type="text" maxlength="5" autocomplete="off" placeholder="ROOM CODE" class="min-w-0 flex-1 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm text-slate-200 mono uppercase focus:outline-none focus:border-[#81b64c]">
                        <button id="btn-menu-join" type="button" class="btn-game px-5 py-2 rounded-xl btn-chess-green font-bold text-sm">Join</button>
                    </div>
                    <div id="menu-online-error" class="hidden text-[11px] text-rose-400">Enter the 5-character room code first.</div>
                </div>
            </div>

            <div class="mt-4 flex flex-col sm:flex-row gap-2">
                <button id="btn-menu-start" type="button" class="btn-game flex-1 px-5 py-3 rounded-xl btn-chess-green font-extrabold text-base">▶ Start Game</button>
                <button id="btn-menu-resume" type="button" class="hidden btn-game px-5 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 font-semibold text-sm">Resume current game</button>
            </div>
        </div>
    </div>

    <button id="btn-admin-toggle" type="button" class="hidden fixed bottom-3 right-3 z-40 btn-game px-3 py-2 rounded-xl bg-slate-900/95 hover:bg-slate-800 border border-slate-600 text-slate-200 font-semibold text-xs shadow-xl shadow-black/50 backdrop-blur-md items-center gap-1.5" title="Toggle admin panel">
        <span>🛠️</span>
        <span>Admin</span>
    </button>

    <!-- Admin Panel -->
    <div id="admin-panel" class="hidden fixed bottom-14 right-3 z-40 w-64 rounded-2xl bg-slate-900/97 border border-slate-600 shadow-2xl shadow-black/60 backdrop-blur-md p-3">
        <div class="flex items-center justify-between mb-2.5">
            <h3 class="text-xs font-bold tracking-wider text-slate-200 uppercase">🛠️ Admin Panel</h3>
            <button id="btn-admin-close" type="button" class="text-slate-400 hover:text-white text-sm leading-none px-1" title="Close [ESC]">✕</button>
        </div>

        <div class="mb-3">
            <div class="text-[11px] text-slate-400 mb-1">Tactical Sniper Rifle <span class="mono text-slate-500">[S]</span></div>
            <button id="btn-corner-sniper" type="button" class="w-full btn-game px-3 py-2 rounded-xl bg-slate-950 hover:bg-rose-950/90 border border-rose-500/55 text-rose-200 font-semibold text-xs flex items-center justify-center gap-1.5">
                <span>🎯</span>
                <span id="btn-corner-sniper-label">Equip Sniper</span>
            </button>
        </div>

        <div>
            <div class="text-[11px] text-slate-400 mb-1">Infinity Gauntlet <span class="mono text-slate-500">[G / W / B] • click twice</span></div>
            <div class="grid grid-cols-2 gap-1.5">
                <button id="btn-gauntlet-w" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-purple-950/90 border border-amber-400/65 text-amber-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>🧤</span><span>White</span>
                </button>
                <button id="btn-gauntlet-b" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-purple-950/90 border border-amber-400/65 text-amber-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>🧤</span><span>Black</span>
                </button>
            </div>
            <div class="text-[11px] text-slate-400 mt-3 mb-1">Satoru Gojo <span class="mono text-slate-500">(click twice: Hollow Purple)</span></div>
            <div class="grid grid-cols-2 gap-1.5">
                <button id="btn-gojo-w" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-indigo-950/90 border border-violet-400/65 text-violet-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>🕶️</span><span>White</span>
                </button>
                <button id="btn-gojo-b" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-indigo-950/90 border border-violet-400/65 text-violet-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>🕶️</span><span>Black</span>
                </button>
            </div>
            <div class="text-[11px] text-slate-400 mt-3 mb-1">The Tycoon <span class="mono text-slate-500">(moves like a queen • click twice: NUKE)</span></div>
            <div class="grid grid-cols-2 gap-1.5">
                <button id="btn-tycoon-w" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-orange-950/90 border border-orange-400/65 text-orange-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>💼</span><span>White</span>
                </button>
                <button id="btn-tycoon-b" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-orange-950/90 border border-orange-400/65 text-orange-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>💼</span><span>Black</span>
                </button>
            </div>
            <div class="text-[11px] text-slate-400 mt-3 mb-1">The Bomber <span class="mono text-slate-500">(moves like a queen • click twice or kill it: BOOM)</span></div>
            <div class="grid grid-cols-2 gap-1.5">
                <button id="btn-bomber-w" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-red-950/90 border border-red-400/65 text-red-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>💣</span><span>White</span>
                </button>
                <button id="btn-bomber-b" type="button" class="btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-red-950/90 border border-red-400/65 text-red-200 font-semibold text-xs flex items-center justify-center gap-1">
                    <span>💣</span><span>Black</span>
                </button>
            </div>
            <div class="text-[11px] text-slate-400 mt-3 mb-1">Move Everything <span class="mono text-slate-500">[M] • any piece, any square</span></div>
            <button id="btn-move-everything" type="button" class="w-full btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-sky-950/90 border border-sky-400/65 text-sky-200 font-semibold text-xs flex items-center justify-center gap-1.5">
                <span>✋</span><span id="btn-move-everything-label">Move Everything: OFF</span>
            </button>
            <div class="text-[11px] text-slate-400 mt-3 mb-1">Special</div>
            <button id="btn-the-rook" type="button" class="w-full btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-amber-500 to-red-600 hover:from-amber-400 hover:to-red-500 border border-amber-200 text-white font-extrabold text-xs flex items-center justify-center gap-1.5">
                <span>♜</span><span>THE ROOOOOOK!!!!</span>
            </button>
            <button id="btn-i-hate-chess" type="button" class="mt-1.5 w-full btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-slate-700 to-rose-800 hover:from-slate-600 hover:to-rose-700 border border-rose-300/70 text-white font-extrabold text-xs flex items-center justify-center gap-1.5" title="Ask your opponent if they hate chess">
                <span>😤</span><span>I Hate Chess</span>
            </button>
            <button id="btn-jupiter" type="button" class="mt-1.5 w-full btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-emerald-600 to-sky-700 hover:from-emerald-500 hover:to-sky-600 border border-emerald-200/80 text-white font-extrabold text-xs flex items-center justify-center gap-1.5" title="A UFO lands and shoots the enemy king">
                <span>🛸</span><span>Jupiter</span>
            </button>
            <button id="btn-unequip-gauntlet" type="button" class="hidden mt-1.5 w-full btn-game px-2.5 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 border border-rose-300 text-white font-bold text-xs items-center justify-center gap-1" title="Unequip [ESC]">
                <span>✕</span>
                <span>Unequip</span>
            </button>
        </div>
    </div>

    <!-- Admin Password Prompt -->
    <div id="admin-login" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm">
        <div class="w-72 rounded-2xl bg-slate-900 border border-slate-600 shadow-2xl p-4">
            <h3 class="text-sm font-bold text-slate-100 mb-1">🔒 Admin Access</h3>
            <p class="text-[11px] text-slate-400 mb-2.5">Enter the password to continue.</p>
            <input id="admin-password" type="password" autocomplete="off" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-[#81b64c]" placeholder="Password">
            <div id="admin-login-error" class="hidden mt-1.5 text-[11px] text-rose-400">Incorrect password.</div>
            <div class="flex gap-2 mt-3">
                <button id="btn-admin-login-cancel" type="button" class="flex-1 btn-game px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-xs font-semibold">Cancel</button>
                <button id="btn-admin-login-submit" type="button" class="flex-1 btn-game px-3 py-1.5 rounded-lg btn-chess-green text-xs font-bold">Unlock</button>
            </div>
        </div>
    </div>

    <script>
        const FILES = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];

        const PIECE_VALUES = {
            p: 100,
            n: 320,
            b: 330,
            r: 500,
            q: 900,
            k: 20000,
            g: 1500,
            j: 1500,
            t: 1500,
            x: 900
        };

        const PIECE_SYMBOLS = {
            w: { k: '♔', q: '♕', r: '♖', b: '♗', n: '♘', p: '♙', g: '🧤', j: '🕶️', t: '💼', x: '💣' },
            b: { k: '♚', q: '♛', r: '♜', b: '♝', n: '♞', p: '♟', g: '🧤', j: '🕶️', t: '💼', x: '💣' }
        };

        // Classic Staunton / Cburnett-style vector chess pieces
        function getPieceSVG(color, type) {
            if (type === 'x') {
                const coat = color === 'w' ? '#334155' : '#111827';
                const trim = color === 'w' ? '#f8fafc' : '#f97316';
                const hair = color === 'w' ? '#e5e7eb' : '#7c3aed';
                return `<svg viewBox="0 0 64 64" aria-hidden="true">
                    <ellipse cx="32" cy="60" rx="20" ry="3.5" fill="rgba(0,0,0,0.35)"/>
                    <path d="M9 60 C9 46 19 40 32 40 C45 40 55 46 55 60 Z" fill="${coat}" stroke="${trim}" stroke-width="2.5" stroke-linejoin="round"/>
                    <rect x="27" y="35" width="10" height="8" fill="#f1c9a5" stroke="#7c2d12" stroke-width="1.3"/>
                    <path d="M13 22 L7 12 L17 15 L16 3 L25 11 L32 0 L39 11 L48 3 L47 15 L57 12 L51 22 Z" fill="${hair}" stroke="#1f2937" stroke-width="1.6" stroke-linejoin="round"/>
                    <ellipse cx="32" cy="26" rx="14" ry="14.5" fill="#f8d4b4" stroke="#7c2d12" stroke-width="2"/>
                    <path d="M14 21 C20 16 44 16 50 21" fill="none" stroke="#1f2937" stroke-width="3" stroke-linecap="round"/>
                    <circle cx="24" cy="24" r="6.4" fill="#e0f2fe" stroke="#1f2937" stroke-width="2.2"/>
                    <circle cx="40" cy="24" r="6.4" fill="#e0f2fe" stroke="#1f2937" stroke-width="2.2"/>
                    <circle cx="25.5" cy="24.5" r="2.6" fill="#111827"/>
                    <circle cx="38.5" cy="23.5" r="2.6" fill="#111827"/>
                    <circle cx="26.2" cy="23.7" r="0.9" fill="#fff"/>
                    <circle cx="39.2" cy="22.7" r="0.9" fill="#fff"/>
                    <path d="M17 17.5 L28 20.5 M47 17.5 L36 20.5" stroke="#1f2937" stroke-width="2.6" stroke-linecap="round"/>
                    <path d="M18 32 Q32 46 46 32 Q32 37 18 32 Z" fill="#7f1d1d" stroke="#1f2937" stroke-width="1.6" stroke-linejoin="round"/>
                    <path d="M22 33.2 L24 36 L26 34.2 L28 37 L30 34.8 L32 37.4 L34 34.8 L36 37 L38 34.2 L40 36 L42 33.2" fill="#fff" stroke="none"/>
                    <g transform="rotate(-18 50 46)">
                        <rect x="43" y="36" width="5" height="19" rx="1.5" fill="#dc2626" stroke="#7f1d1d" stroke-width="1"/>
                        <rect x="48" y="36" width="5" height="19" rx="1.5" fill="#ef4444" stroke="#7f1d1d" stroke-width="1"/>
                        <rect x="53" y="36" width="5" height="19" rx="1.5" fill="#dc2626" stroke="#7f1d1d" stroke-width="1"/>
                        <rect x="42" y="42" width="17" height="3.4" fill="#111827"/>
                        <path d="M50.5 36 C50.5 30 56 31 56 25" fill="none" stroke="#a16207" stroke-width="2" stroke-linecap="round"/>
                    </g>
                    <g class="bomb-spark">
                        <circle cx="56" cy="23" r="3" fill="#facc15"/>
                        <path d="M56 17.5 L57 20.5 L60 21.5 L57 23.5 L56 27 L55 23.5 L52 21.5 L55 20.5 Z" fill="#fb923c"/>
                    </g>
                </svg>`;
            }
            if (type === 't') {
                const base = color === 'w' ? '#f8fafc' : '#1e293b';
                const rim = color === 'w' ? '#64748b' : '#e2e8f0';
                return `<svg viewBox="0 0 64 64" aria-hidden="true">
                    <ellipse cx="32" cy="58" rx="21" ry="4" fill="${base}" stroke="${rim}" stroke-width="1.5"/>
                    <path d="M10 58 C10 44 20 38 32 38 C44 38 54 44 54 58 Z" fill="#0b0f19" stroke="${rim}" stroke-width="2" stroke-linejoin="round"/>
                    <path d="M24 38 L32 52 L40 38 Z" fill="#f8fafc"/>
                    <path d="M30 41 L34 41 L35.5 54 L32 57 L28.5 54 Z" fill="#dc2626" stroke="#7f1d1d" stroke-width="1"/>
                    <path d="M29.3 40.5 L34.7 40.5 L33.3 44 L30.7 44 Z" fill="#b91c1c"/>
                    <rect x="28" y="33" width="8" height="7" fill="#ea8a2f"/>
                    <ellipse cx="32" cy="24" rx="12" ry="13" fill="#f59e42" stroke="#9a4a0b" stroke-width="2"/>
                    <path d="M19 23 C16 9 34 4 45 12 C49 15 47 20 45 23 C41 15 28 14 19 23 Z" fill="#facc15" stroke="#a16207" stroke-width="1.5" stroke-linejoin="round"/>
                    <circle cx="27" cy="25" r="1.7" fill="#1f2937"/>
                    <circle cx="37" cy="25" r="1.7" fill="#1f2937"/>
                    <path d="M24.5 21.5 L29.5 22.5 M39.5 21.5 L34.5 22.5" stroke="#a16207" stroke-width="1.4" stroke-linecap="round"/>
                    <path d="M27 31 Q32 34 37 31" fill="none" stroke="#7c2d12" stroke-width="1.8" stroke-linecap="round"/>
                </svg>`;
            }
            if (type === 'j') {
                const uniform = color === 'w' ? '#1e293b' : '#0f172a';
                const trim = color === 'w' ? '#e2e8f0' : '#a78bfa';
                return `<svg viewBox="0 0 64 64" aria-hidden="true">
                    <path d="M12 60 C12 44 22 38 32 38 C42 38 52 44 52 60 Z" fill="${uniform}" stroke="${trim}" stroke-width="2.5" stroke-linejoin="round"/>
                    <rect x="28" y="34" width="8" height="8" fill="#f1d9c4" stroke="#1e1b4b" stroke-width="1.5"/>
                    <ellipse cx="32" cy="24" rx="12" ry="13" fill="#f8e5d3" stroke="#1e1b4b" stroke-width="2"/>
                    <path d="M18 24 L14 8 L24 15 L27 3 L32 14 L38 2 L40 15 L50 7 L46 24 C44 14 20 14 18 24 Z" fill="#f8fafc" stroke="#475569" stroke-width="2" stroke-linejoin="round"/>
                    <rect x="19" y="21" width="26" height="7" rx="2" fill="#0f172a" stroke="#38bdf8" stroke-width="1.2"/>
                    <path d="M27 34 Q32 37 37 34" fill="none" stroke="#7c2d12" stroke-width="1.8" stroke-linecap="round"/>
                    <circle cx="22" cy="52" r="3" fill="#38bdf8"/>
                    <circle cx="42" cy="52" r="3" fill="#ef4444"/>
                </svg>`;
            }
            if (type === 'g') {
                const isWhite = color === 'w';
                const cuffFill = isWhite ? '#f8fafc' : '#311042';
                const cuffStroke = isWhite ? '#b45309' : '#facc15';
                const gemGlow = isWhite ? '#fef08a' : '#e879f9';
                const uid = `${color}-${Math.random().toString(36).slice(2, 7)}`;
                return `<svg viewBox="0 0 64 64" aria-hidden="true">
                    <defs>
                        <linearGradient id="gauntletGrad-${uid}" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="${isWhite ? '#fef08a' : '#facc15'}"/>
                            <stop offset="55%" stop-color="${isWhite ? '#f59e0b' : '#b45309'}"/>
                            <stop offset="100%" stop-color="${isWhite ? '#d97706' : '#6b21a8'}"/>
                        </linearGradient>
                    </defs>
                    <rect x="18" y="42" width="28" height="12" rx="4" fill="${cuffFill}" stroke="${cuffStroke}" stroke-width="2.5"/>
                    <path d="M20 42 L16 20 C16 16 22 16 22 20 L24 31 L25 13 C25 9 31 9 31 13 L31 30 L33 11 C33 7 39 7 39 11 L38 30 L41 15 C42 11 48 12 47 16 L43 42 Z" fill="url(#gauntletGrad-${uid})" stroke="#1e1b4b" stroke-width="2.5" stroke-linejoin="round"/>
                    <circle cx="24" cy="48" r="2.6" fill="#ef4444"/>
                    <circle cx="30" cy="48" r="2.6" fill="#38bdf8"/>
                    <circle cx="36" cy="48" r="2.6" fill="#facc15"/>
                    <circle cx="42" cy="48" r="2.6" fill="#22c55e"/>
                    <circle cx="32" cy="36" r="3.6" fill="${gemGlow}" stroke="#1e1b4b" stroke-width="1.5"/>
                </svg>`;
            }

            const SVGS = {
                w: {
                    p: `<svg viewBox="0 0 45 45"><path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03-3 1.06-7.41 5.55-7.41 13.47h23c0-7.92-4.41-12.41-7.41-13.47 1.47-1.19 2.41-3 2.41-5.03 0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z" fill="#fff" stroke="#000" stroke-width="1.5" stroke-linecap="round"/></svg>`,
                    r: `<svg viewBox="0 0 45 45"><g fill="#fff" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 39h27v-3H9v3zM12 36v-4h21v4H12zM11 14V9h4v2h5V9h5v2h5V9h4v5" stroke-linecap="butt"/><path d="M34 14l-3 3H14l-3-3"/><path d="M31 17v12.5H14V17" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M31 29.5l1.5 2.5h-20l1.5-2.5"/><path d="M11 14h23" fill="none" stroke-linejoin="miter"/></g></svg>`,
                    n: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M 22,10 C 32.5,11 38.5,18 38,39 L 15,39 C 15,30 25,32.5 23,18" fill="#fff"/><path d="M 24,18 C 24.38,20.91 18.45,25.37 16,27 C 13,29 13.18,31.34 11,31 C 9.958,30.06 12.41,27.96 11,28 C 10,28 11.19,29.23 10,30 C 9,30 5.997,31 6,26 C 6,24 12,14 12,14 C 12,14 13.89,12.1 14,10.5 C 13.27,9.506 13.5,8.5 13.5,7.5 C 14.5,6.5 16.5,10 16.5,10 L 18.5,10 C 18.5,10 19.28,8.008 21,7 C 22,7 22,10 22,10" fill="#fff"/><path d="M 9.5 25.5 A 0.5 0.5 0 1 1 8.5,25.5 A 0.5 0.5 0 1 1 9.5 25.5 z" fill="#000"/><path d="M 15 15.5 A 0.5 1.5 0 1 1 14,15.5 A 0.5 1.5 0 1 1 15 15.5 z" transform="matrix(0.866,0.5,-0.5,0.866,9.693,-5.173)" fill="#000"/></g></svg>`,
                    b: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><g fill="#fff" stroke-linecap="butt"><path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.354.49-2.323.47-3-.5 1.354-1.94 3-2 3-2z"/><path d="M15 32c2.5 2.5 12.5 2.5 15 0 .5-1.5 0-2 0-2 0-2.5-2.5-4-2.5-4 5.5-1.5 6-11.5-5-15.5-11 4-10.5 14-5 15.5 0 0-2.5 1.5-2.5 4 0 0-.5.5 0 2z"/><path d="M25 8a2.5 2.5 0 1 1-5 0 2.5 2.5 0 1 1 5 0z"/></g><path d="M17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" stroke-linejoin="miter"/></g></svg>`,
                    q: `<svg viewBox="0 0 45 45"><g fill="#fff" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M8 12a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM24.5 7.5a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM41 12a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM16 8.5a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM33 9a2 2 0 1 1-4 0 2 2 0 1 1 4 0z"/><path d="M9 26c8.5-1.5 21-1.5 27 0l2-12-7 11V11l-5.5 13.5-3-15-3 15-5.5-14V25L7 14l2 12z" stroke-linecap="butt"/><path d="M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z" stroke-linecap="butt"/><path d="M11.5 30c3.5-1 18.5-1 22 0M12 33.5c6-1 15-1 21 0" fill="none"/></g></svg>`,
                    k: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22.5 11.63V6M20 8h5" stroke-linejoin="miter"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" fill="#fff" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z" fill="#fff"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0"/></g></svg>`
                },
                b: {
                    p: `<svg viewBox="0 0 45 45"><path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03-3 1.06-7.41 5.55-7.41 13.47h23c0-7.92-4.41-12.41-7.41-13.47 1.47-1.19 2.41-3 2.41-5.03 0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z" fill="#4a4744" stroke="#000" stroke-width="1.5" stroke-linecap="round"/></svg>`,
                    r: `<svg viewBox="0 0 45 45"><g fill="#4a4744" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 39h27v-3H9v3zM12.5 32l1.5-2.5h17l1.5 2.5h-20zM12 36v-4h21v4H12z" stroke-linecap="butt"/><path d="M14 29.5v-13h17v13H14z" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M14 16.5L11 14h23l-3 2.5H14zM11 14V9h4v2h5V9h5v2h5V9h4v5H11z" stroke-linecap="butt"/><path d="M12 35.5h21M13 31.5h19M14 29.5h17M14 16.5h17M11 14h23" fill="none" stroke="#fff" stroke-width="1" stroke-linejoin="miter"/></g></svg>`,
                    n: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M 22,10 C 32.5,11 38.5,18 38,39 L 15,39 C 15,30 25,32.5 23,18" fill="#4a4744"/><path d="M 24,18 C 24.38,20.91 18.45,25.37 16,27 C 13,29 13.18,31.34 11,31 C 9.958,30.06 12.41,27.96 11,28 C 10,28 11.19,29.23 10,30 C 9,30 5.997,31 6,26 C 6,24 12,14 12,14 C 12,14 13.89,12.1 14,10.5 C 13.27,9.506 13.5,8.5 13.5,7.5 C 14.5,6.5 16.5,10 16.5,10 L 18.5,10 C 18.5,10 19.28,8.008 21,7 C 22,7 22,10 22,10" fill="#4a4744"/><path d="M 9.5 25.5 A 0.5 0.5 0 1 1 8.5,25.5 A 0.5 0.5 0 1 1 9.5 25.5 z" fill="#fff" stroke="#fff"/><path d="M 15 15.5 A 0.5 1.5 0 1 1 14,15.5 A 0.5 1.5 0 1 1 15 15.5 z" transform="matrix(0.866,0.5,-0.5,0.866,9.693,-5.173)" fill="#fff" stroke="#fff"/><path d="M 24.55,10.4 L 24.1,11.85 L 24.6,12 C 27.75,13 30.25,14.49 32.5,18.75 C 34.75,23.01 35.75,29.06 35.25,39 L 35.2,39.5 L 37.45,39.5 L 37.5,39 C 38,28.94 36.62,22.15 34.25,17.66 C 31.88,13.17 28.46,11.02 25.06,10.5 L 24.55,10.4 z" fill="#fff" stroke="none"/></g></svg>`,
                    b: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><g fill="#4a4744" stroke-linecap="butt"><path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.354.49-2.323.47-3-.5 1.354-1.94 3-2 3-2z"/><path d="M15 32c2.5 2.5 12.5 2.5 15 0 .5-1.5 0-2 0-2 0-2.5-2.5-4-2.5-4 5.5-1.5 6-11.5-5-15.5-11 4-10.5 14-5 15.5 0 0-2.5 1.5-2.5 4 0 0-.5.5 0 2z"/><path d="M25 8a2.5 2.5 0 1 1-5 0 2.5 2.5 0 1 1 5 0z"/></g><path d="M17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" stroke="#fff" stroke-linejoin="miter"/></g></svg>`,
                    q: `<svg viewBox="0 0 45 45"><g fill="#4a4744" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><g stroke="none"><circle cx="6" cy="12" r="2.75"/><circle cx="14" cy="9" r="2.75"/><circle cx="22.5" cy="8" r="2.75"/><circle cx="31" cy="9" r="2.75"/><circle cx="39" cy="12" r="2.75"/></g><path d="M9 26c8.5-1.5 21-1.5 27 0l2.5-12.5L31 25l-.3-14.1-5.2 13.6-3-14.5-3 14.5-5.2-13.6L14 25 6.5 13.5 9 26z" stroke-linecap="butt"/><path d="M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z" stroke-linecap="butt"/><path d="M11 38.5a35 35 1 0 0 23 0" fill="none" stroke-linecap="butt"/><path d="M11 29a35 35 1 0 1 23 0M12.5 31.5h20M11.5 34.5a35 35 1 0 0 22 0M10.5 37.5a35 35 1 0 0 24 0" fill="none" stroke="#fff"/></g></svg>`,
                    k: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22.5 11.63V6" stroke-linejoin="miter"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" fill="#4a4744" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z" fill="#4a4744"/><path d="M20 8h5" stroke-linejoin="miter"/><path d="M32 29.5s8.5-4 6.03-9.65C34.15 14 25 18 22.5 24.5l.01 2.1-.01-2.1C20 18 9.906 14 6.997 19.85c-2.497 5.65 4.853 9 4.853 9" stroke="#fff"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0" stroke="#fff"/></g></svg>`
                }
            };

            return SVGS[color]?.[type] || '';
        }

        // Web Audio Sound Synthesizer
        class SoundFX {
            constructor() {
                this.enabled = true;
                this.ctx = null;
            }

            ensureContext() {
                if (!this.enabled) return null;
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume().catch(() => {});
                }
                return this.ctx;
            }

            play(type) {
                const ctx = this.ensureContext();
                if (!ctx) return;

                try {
                    const now = ctx.currentTime;
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.connect(gain);
                    gain.connect(ctx.destination);

                    if (type === 'move') {
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(240, now);
                        osc.frequency.exponentialRampToValueAtTime(120, now + 0.08);
                        gain.gain.setValueAtTime(0.16, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.085);
                        osc.start(now);
                        osc.stop(now + 0.09);
                    } else if (type === 'capture') {
                        osc.type = 'sawtooth';
                        osc.frequency.setValueAtTime(190, now);
                        osc.frequency.exponentialRampToValueAtTime(65, now + 0.14);
                        gain.gain.setValueAtTime(0.22, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
                        osc.start(now);
                        osc.stop(now + 0.15);
                    } else if (type === 'check') {
                        osc.type = 'square';
                        osc.frequency.setValueAtTime(520, now);
                        osc.frequency.setValueAtTime(690, now + 0.08);
                        gain.gain.setValueAtTime(0.14, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
                        osc.start(now);
                        osc.stop(now + 0.21);
                    } else if (type === 'sniper') {
                        osc.type = 'sawtooth';
                        osc.frequency.setValueAtTime(980, now);
                        osc.frequency.exponentialRampToValueAtTime(52, now + 0.26);
                        gain.gain.setValueAtTime(0.32, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.27);
                        osc.start(now);
                        osc.stop(now + 0.28);
                    } else if (type === 'snap') {
                        osc.type = 'sine';
                        osc.frequency.setValueAtTime(180, now);
                        osc.frequency.exponentialRampToValueAtTime(760, now + 0.35);
                        gain.gain.setValueAtTime(0.25, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.42);
                        osc.start(now);
                        osc.stop(now + 0.43);
                    } else if (type === 'launch') {
                        osc.type = 'sawtooth';
                        osc.frequency.setValueAtTime(90, now);
                        osc.frequency.exponentialRampToValueAtTime(520, now + 1.4);
                        gain.gain.setValueAtTime(0.05, now);
                        gain.gain.linearRampToValueAtTime(0.16, now + 1.2);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 1.5);
                        osc.start(now);
                        osc.stop(now + 1.52);
                    } else if (type === 'nuke') {
                        osc.type = 'sawtooth';
                        osc.frequency.setValueAtTime(900, now);
                        osc.frequency.exponentialRampToValueAtTime(35, now + 1.1);
                        gain.gain.setValueAtTime(0.38, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 1.2);
                        osc.start(now);
                        osc.stop(now + 1.22);
                    } else if (type === 'boom') {
                        osc.type = 'sawtooth';
                        osc.frequency.setValueAtTime(260, now);
                        osc.frequency.exponentialRampToValueAtTime(40, now + 0.6);
                        gain.gain.setValueAtTime(0.34, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.65);
                        osc.start(now);
                        osc.stop(now + 0.66);
                    } else if (type === 'gameover') {
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(440, now);
                        osc.frequency.setValueAtTime(554.37, now + 0.12);
                        osc.frequency.setValueAtTime(659.25, now + 0.24);
                        gain.gain.setValueAtTime(0.18, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.45);
                        osc.start(now);
                        osc.stop(now + 0.46);
                    }
                } catch (err) {
                    // Ignore audio errors on restricted devices
                }
            }
        }

        // Core Chess Rules Engine
        class ChessEngine {
            constructor() {
                this.reset();
            }

            reset() {
                this.board = [
                    [
                        { color: 'b', type: 'r' }, { color: 'b', type: 'n' }, { color: 'b', type: 'b' }, { color: 'b', type: 'q' },
                        { color: 'b', type: 'k' }, { color: 'b', type: 'b' }, { color: 'b', type: 'n' }, { color: 'b', type: 'r' }
                    ],
                    Array.from({ length: 8 }, () => ({ color: 'b', type: 'p' })),
                    Array.from({ length: 8 }, () => null),
                    Array.from({ length: 8 }, () => null),
                    Array.from({ length: 8 }, () => null),
                    Array.from({ length: 8 }, () => null),
                    Array.from({ length: 8 }, () => ({ color: 'w', type: 'p' })),
                    [
                        { color: 'w', type: 'r' }, { color: 'w', type: 'n' }, { color: 'w', type: 'b' }, { color: 'w', type: 'q' },
                        { color: 'w', type: 'k' }, { color: 'w', type: 'b' }, { color: 'w', type: 'n' }, { color: 'w', type: 'r' }
                    ]
                ];
                this.turn = 'w';
                this.castling = { wK: true, wQ: true, bK: true, bQ: true };
                this.enPassant = null;
                this.halfmoveClock = 0;
                this.fullmoveNumber = 1;
                this.history = [];
                this.captured = { w: [], b: [] };
                this.lastMove = null;
                this.forcedResult = null;
            }

            clearBoard() {
                this.board = Array.from({ length: 8 }, () => Array.from({ length: 8 }, () => null));
                this.turn = 'w';
                this.castling = { wK: false, wQ: false, bK: false, bQ: false };
                this.enPassant = null;
                this.halfmoveClock = 0;
                this.fullmoveNumber = 1;
                this.history = [];
                this.captured = { w: [], b: [] };
                this.lastMove = null;
            }

            cloneBoard(b = this.board) {
                return b.map(row => row.map(cell => (cell ? { ...cell } : null)));
            }

            inBounds(r, c) {
                return r >= 0 && r < 8 && c >= 0 && c < 8;
            }

            findKing(color, b = this.board) {
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        const p = b[r][c];
                        if (p && p.color === color && p.type === 'k') {
                            return { r, c };
                        }
                    }
                }
                return null;
            }

            isSquareAttacked(r, c, attackerColor, b = this.board) {
                const pawnDir = attackerColor === 'w' ? 1 : -1;
                const pr = r + pawnDir;
                if (this.inBounds(pr, c - 1) && b[pr][c - 1]?.color === attackerColor && b[pr][c - 1]?.type === 'p') return true;
                if (this.inBounds(pr, c + 1) && b[pr][c + 1]?.color === attackerColor && b[pr][c + 1]?.type === 'p') return true;

                const knightOffsets = [
                    [-2, -1], [-2, 1], [-1, -2], [-1, 2],
                    [1, -2], [1, 2], [2, -1], [2, 1]
                ];
                for (const [dr, dc] of knightOffsets) {
                    const nr = r + dr;
                    const nc = c + dc;
                    if (this.inBounds(nr, nc) && b[nr][nc]?.color === attackerColor && b[nr][nc]?.type === 'n') {
                        return true;
                    }
                }

                for (let dr = -1; dr <= 1; dr++) {
                    for (let dc = -1; dc <= 1; dc++) {
                        if (dr === 0 && dc === 0) continue;
                        const nr = r + dr;
                        const nc = c + dc;
                        if (this.inBounds(nr, nc) && b[nr][nc]?.color === attackerColor && b[nr][nc]?.type === 'k') {
                            return true;
                        }
                    }
                }

                const orthoDirs = [[-1, 0], [1, 0], [0, -1], [0, 1]];
                for (const [dr, dc] of orthoDirs) {
                    let nr = r + dr;
                    let nc = c + dc;
                    while (this.inBounds(nr, nc)) {
                        const p = b[nr][nc];
                        if (p) {
                            if (p.color === attackerColor && (p.type === 'r' || p.type === 'q' || p.type === 'g' || p.type === 'j' || p.type === 't' || p.type === 'x')) return true;
                            break;
                        }
                        nr += dr;
                        nc += dc;
                    }
                }

                const diagDirs = [[-1, -1], [-1, 1], [1, -1], [1, 1]];
                for (const [dr, dc] of diagDirs) {
                    let nr = r + dr;
                    let nc = c + dc;
                    while (this.inBounds(nr, nc)) {
                        const p = b[nr][nc];
                        if (p) {
                            if (p.color === attackerColor && (p.type === 'b' || p.type === 'q' || p.type === 'g' || p.type === 'j' || p.type === 't' || p.type === 'x')) return true;
                            break;
                        }
                        nr += dr;
                        nc += dc;
                    }
                }

                return false;
            }

            isInCheck(color, b = this.board) {
                const kingPos = this.findKing(color, b);
                if (!kingPos) return false;
                const enemy = color === 'w' ? 'b' : 'w';
                return this.isSquareAttacked(kingPos.r, kingPos.c, enemy, b);
            }

            getPseudoLegalMoves(r, c, b = this.board, ep = this.enPassant, castling = this.castling) {
                const piece = b[r][c];
                if (!piece) return [];

                const moves = [];
                const color = piece.color;
                const enemy = color === 'w' ? 'b' : 'w';

                if (piece.type === 'p') {
                    const dir = color === 'w' ? -1 : 1;
                    const startRow = color === 'w' ? 6 : 1;
                    const promoRow = color === 'w' ? 0 : 7;

                    const oneR = r + dir;
                    if (this.inBounds(oneR, c) && !b[oneR][c]) {
                        if (oneR === promoRow) {
                            for (const promo of ['q', 'r', 'b', 'n']) {
                                moves.push({ from: { r, c }, to: { r: oneR, c }, promotion: promo });
                            }
                        } else {
                            moves.push({ from: { r, c }, to: { r: oneR, c } });
                            const twoR = r + dir * 2;
                            if (r === startRow && this.inBounds(twoR, c) && !b[twoR][c]) {
                                moves.push({
                                    from: { r, c },
                                    to: { r: twoR, c },
                                    doublePawn: true,
                                    newEnPassant: { r: oneR, c }
                                });
                            }
                        }
                    }

                    for (const dc of [-1, 1]) {
                        const nc = c + dc;
                        if (!this.inBounds(oneR, nc)) continue;
                        const target = b[oneR][nc];
                        if (target && target.color === enemy) {
                            if (oneR === promoRow) {
                                for (const promo of ['q', 'r', 'b', 'n']) {
                                    moves.push({ from: { r, c }, to: { r: oneR, c: nc }, capture: target, promotion: promo });
                                }
                            } else {
                                moves.push({ from: { r, c }, to: { r: oneR, c: nc }, capture: target });
                            }
                        } else if (ep && ep.r === oneR && ep.c === nc) {
                            const epCaptured = b[r][nc];
                            if (epCaptured && epCaptured.color === enemy && epCaptured.type === 'p') {
                                moves.push({
                                    from: { r, c },
                                    to: { r: oneR, c: nc },
                                    capture: epCaptured,
                                    enPassantCapture: { r, c: nc }
                                });
                            }
                        }
                    }
                } else if (piece.type === 'n') {
                    const offsets = [
                        [-2, -1], [-2, 1], [-1, -2], [-1, 2],
                        [1, -2], [1, 2], [2, -1], [2, 1]
                    ];
                    for (const [dr, dc] of offsets) {
                        const nr = r + dr;
                        const nc = c + dc;
                        if (!this.inBounds(nr, nc)) continue;
                        const target = b[nr][nc];
                        if (!target) {
                            moves.push({ from: { r, c }, to: { r: nr, c: nc } });
                        } else if (target.color === enemy) {
                            moves.push({ from: { r, c }, to: { r: nr, c: nc }, capture: target });
                        }
                    }
                } else if (piece.type === 'k') {
                    for (let dr = -1; dr <= 1; dr++) {
                        for (let dc = -1; dc <= 1; dc++) {
                            if (dr === 0 && dc === 0) continue;
                            const nr = r + dr;
                            const nc = c + dc;
                            if (!this.inBounds(nr, nc)) continue;
                            const target = b[nr][nc];
                            if (!target) {
                                moves.push({ from: { r, c }, to: { r: nr, c: nc } });
                            } else if (target.color === enemy) {
                                moves.push({ from: { r, c }, to: { r: nr, c: nc }, capture: target });
                            }
                        }
                    }

                    const homeRow = color === 'w' ? 7 : 0;
                    if (r === homeRow && c === 4 && !this.isSquareAttacked(homeRow, 4, enemy, b)) {
                        const kRight = color === 'w' ? castling.wK : castling.bK;
                        if (
                            kRight &&
                            !b[homeRow][5] &&
                            !b[homeRow][6] &&
                            b[homeRow][7]?.color === color &&
                            b[homeRow][7]?.type === 'r' &&
                            !this.isSquareAttacked(homeRow, 5, enemy, b) &&
                            !this.isSquareAttacked(homeRow, 6, enemy, b)
                        ) {
                            moves.push({
                                from: { r: homeRow, c: 4 },
                                to: { r: homeRow, c: 6 },
                                castle: 'K',
                                rookFrom: { r: homeRow, c: 7 },
                                rookTo: { r: homeRow, c: 5 }
                            });
                        }

                        const qRight = color === 'w' ? castling.wQ : castling.bQ;
                        if (
                            qRight &&
                            !b[homeRow][3] &&
                            !b[homeRow][2] &&
                            !b[homeRow][1] &&
                            b[homeRow][0]?.color === color &&
                            b[homeRow][0]?.type === 'r' &&
                            !this.isSquareAttacked(homeRow, 3, enemy, b) &&
                            !this.isSquareAttacked(homeRow, 2, enemy, b)
                        ) {
                            moves.push({
                                from: { r: homeRow, c: 4 },
                                to: { r: homeRow, c: 2 },
                                castle: 'Q',
                                rookFrom: { r: homeRow, c: 0 },
                                rookTo: { r: homeRow, c: 3 }
                            });
                        }
                    }
                } else {
                    const dirs = [];
                    if (piece.type === 'r' || piece.type === 'q' || piece.type === 'g' || piece.type === 'j' || piece.type === 't' || piece.type === 'x') {
                        dirs.push([-1, 0], [1, 0], [0, -1], [0, 1]);
                    }
                    if (piece.type === 'b' || piece.type === 'q' || piece.type === 'g' || piece.type === 'j' || piece.type === 't' || piece.type === 'x') {
                        dirs.push([-1, -1], [-1, 1], [1, -1], [1, 1]);
                    }

                    for (const [dr, dc] of dirs) {
                        let nr = r + dr;
                        let nc = c + dc;
                        while (this.inBounds(nr, nc)) {
                            const target = b[nr][nc];
                            if (!target) {
                                moves.push({ from: { r, c }, to: { r: nr, c: nc } });
                            } else {
                                if (target.color === enemy) {
                                    moves.push({ from: { r, c }, to: { r: nr, c: nc }, capture: target });
                                }
                                break;
                            }
                            nr += dr;
                            nc += dc;
                        }
                    }
                }

                return moves;
            }

            applyMoveToBoard(move, b, castling) {
                const nextB = this.cloneBoard(b);
                const nextCastling = { ...castling };
                const piece = nextB[move.from.r][move.from.c];
                if (!piece) return { board: nextB, castling: nextCastling };

                nextB[move.from.r][move.from.c] = null;

                if (move.enPassantCapture) {
                    nextB[move.enPassantCapture.r][move.enPassantCapture.c] = null;
                }

                nextB[move.to.r][move.to.c] = {
                    color: piece.color,
                    type: move.promotion || piece.type
                };

                if (move.castle && move.rookFrom && move.rookTo) {
                    const rook = nextB[move.rookFrom.r][move.rookFrom.c];
                    nextB[move.rookFrom.r][move.rookFrom.c] = null;
                    nextB[move.rookTo.r][move.rookTo.c] = rook;
                }

                if (piece.type === 'k') {
                    if (piece.color === 'w') {
                        nextCastling.wK = false;
                        nextCastling.wQ = false;
                    } else {
                        nextCastling.bK = false;
                        nextCastling.bQ = false;
                    }
                }
                if (piece.type === 'r') {
                    if (move.from.r === 7 && move.from.c === 7) nextCastling.wK = false;
                    if (move.from.r === 7 && move.from.c === 0) nextCastling.wQ = false;
                    if (move.from.r === 0 && move.from.c === 7) nextCastling.bK = false;
                    if (move.from.r === 0 && move.from.c === 0) nextCastling.bQ = false;
                }
                if (move.to.r === 7 && move.to.c === 7) nextCastling.wK = false;
                if (move.to.r === 7 && move.to.c === 0) nextCastling.wQ = false;
                if (move.to.r === 0 && move.to.c === 7) nextCastling.bK = false;
                if (move.to.r === 0 && move.to.c === 0) nextCastling.bQ = false;

                return { board: nextB, castling: nextCastling };
            }

            getLegalMovesForSquare(r, c) {
                const piece = this.board[r][c];
                if (!piece || piece.color !== this.turn) return [];
                const pseudo = this.getPseudoLegalMoves(r, c);
                return pseudo.filter(move => {
                    const sim = this.applyMoveToBoard(move, this.board, this.castling);
                    return !this.isInCheck(piece.color, sim.board);
                });
            }

            getAllLegalMoves(color = this.turn) {
                const all = [];
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        const p = this.board[r][c];
                        if (p && p.color === color) {
                            const pseudo = this.getPseudoLegalMoves(r, c);
                            for (const move of pseudo) {
                                const sim = this.applyMoveToBoard(move, this.board, this.castling);
                                if (!this.isInCheck(color, sim.board)) {
                                    all.push(move);
                                }
                            }
                        }
                    }
                }
                return all;
            }

            formatSAN(move, boardBefore, givesCheck, isCheckmate) {
                if (move.castle === 'K') return isCheckmate ? 'O-O#' : givesCheck ? 'O-O+' : 'O-O';
                if (move.castle === 'Q') return isCheckmate ? 'O-O-O#' : givesCheck ? 'O-O-O+' : 'O-O-O';

                const piece = boardBefore[move.from.r][move.from.c];
                const isCapture = Boolean(move.capture || move.enPassantCapture);
                const destStr = FILES[move.to.c] + (8 - move.to.r);
                let san = '';

                if (piece.type === 'p') {
                    if (isCapture) {
                        san += FILES[move.from.c] + 'x';
                    }
                    san += destStr;
                    if (move.promotion) {
                        san += '=' + move.promotion.toUpperCase();
                    }
                } else {
                    san += piece.type.toUpperCase();
                    if (isCapture) san += 'x';
                    san += destStr;
                }

                if (isCheckmate) san += '#';
                else if (givesCheck) san += '+';

                return san;
            }

            makeMove(move) {
                const boardBefore = this.cloneBoard(this.board);
                const movingPiece = this.board[move.from.r][move.from.c];
                if (!movingPiece) return null;

                const prevSnapshot = {
                    board: boardBefore,
                    turn: this.turn,
                    castling: { ...this.castling },
                    enPassant: this.enPassant ? { ...this.enPassant } : null,
                    halfmoveClock: this.halfmoveClock,
                    fullmoveNumber: this.fullmoveNumber,
                    captured: { w: [...this.captured.w], b: [...this.captured.b] },
                    lastMove: this.lastMove ? { ...this.lastMove } : null
                };

                const capturedPiece = move.capture || (move.enPassantCapture ? boardBefore[move.enPassantCapture.r][move.enPassantCapture.c] : null);
                if (capturedPiece && capturedPiece.type !== 'g') {
                    this.captured[movingPiece.color].push(capturedPiece);
                }

                const sim = this.applyMoveToBoard(move, this.board, this.castling);
                this.board = sim.board;
                this.castling = sim.castling;
                this.enPassant = move.newEnPassant ? { ...move.newEnPassant } : null;

                if (movingPiece.type === 'p' || capturedPiece) {
                    this.halfmoveClock = 0;
                } else {
                    this.halfmoveClock += 1;
                }

                const nextTurn = this.turn === 'w' ? 'b' : 'w';
                if (this.turn === 'b') {
                    this.fullmoveNumber += 1;
                }

                this.lastMove = { from: move.from, to: move.to };
                this.turn = nextTurn;

                const givesCheck = this.isInCheck(nextTurn, this.board);
                const enemyMoves = this.getAllLegalMoves(nextTurn);
                const isCheckmate = givesCheck && enemyMoves.length === 0;
                const san = this.formatSAN(move, boardBefore, givesCheck, isCheckmate);

                this.history.push({
                    move,
                    san,
                    snapshot: prevSnapshot
                });

                return {
                    san,
                    captured: capturedPiece,
                    givesCheck,
                    isCheckmate
                };
            }

            undo() {
                this.forcedResult = null;
                if (this.history.length === 0) return false;
                const last = this.history.pop();
                const snap = last.snapshot;
                this.board = this.cloneBoard(snap.board);
                this.turn = snap.turn;
                this.castling = { ...snap.castling };
                this.enPassant = snap.enPassant ? { ...snap.enPassant } : null;
                this.halfmoveClock = snap.halfmoveClock;
                this.fullmoveNumber = snap.fullmoveNumber;
                this.captured = { w: [...snap.captured.w], b: [...snap.captured.b] };
                this.lastMove = snap.lastMove ? { ...snap.lastMove } : null;
                return true;
            }

            hasInsufficientMaterial() {
                const pieces = [];
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        const p = this.board[r][c];
                        if (p) pieces.push({ ...p, r, c });
                    }
                }
                if (pieces.length <= 2) return true;
                if (pieces.length === 3 && pieces.some(p => p.type === 'n' || p.type === 'b')) return true;
                if (pieces.length === 4) {
                    const bishops = pieces.filter(p => p.type === 'b');
                    if (bishops.length === 2 && bishops[0].color !== bishops[1].color) {
                        const c1 = (bishops[0].r + bishops[0].c) % 2;
                        const c2 = (bishops[1].r + bishops[1].c) % 2;
                        if (c1 === c2) return true;
                    }
                }
                return false;
            }

            getGameStatus() {
                if (this.forcedResult) return this.forcedResult;
                const wKing = this.findKing('w');
                const bKing = this.findKing('b');
                if (!wKing && !bKing) {
                    return { state: 'gameover', reason: 'both_kings_eliminated', winner: null };
                }
                if (!wKing) {
                    return { state: 'gameover', reason: 'king_eliminated', winner: 'b' };
                }
                if (!bKing) {
                    return { state: 'gameover', reason: 'king_eliminated', winner: 'w' };
                }

                const inCheck = this.isInCheck(this.turn);
                const legalMoves = this.getAllLegalMoves(this.turn);

                if (legalMoves.length === 0) {
                    if (inCheck) {
                        return {
                            state: 'gameover',
                            reason: 'checkmate',
                            winner: this.turn === 'w' ? 'b' : 'w'
                        };
                    }
                    return { state: 'gameover', reason: 'stalemate', winner: null };
                }

                if (this.halfmoveClock >= 100) {
                    return { state: 'gameover', reason: 'fifty_move', winner: null };
                }

                if (this.hasInsufficientMaterial()) {
                    return { state: 'gameover', reason: 'insufficient_material', winner: null };
                }

                return { state: 'playing', inCheck, turn: this.turn };
            }

            // Sandbox & Special Helpers
            setPieceAt(r, c, pieceObj) {
                if (!this.inBounds(r, c)) return;
                this.board[r][c] = pieceObj ? { ...pieceObj } : null;
            }

            spawnGauntletPiece(color, preferredSquare = null, pieceType = 'g') {
                if (preferredSquare && this.inBounds(preferredSquare.r, preferredSquare.c)) {
                    this.board[preferredSquare.r][preferredSquare.c] = { color, type: pieceType };
                    return { r: preferredSquare.r, c: preferredSquare.c };
                }
                const homeRow = color === 'w' ? 7 : 0;
                const candidates = [
                    { r: homeRow, c: 3 },
                    { r: homeRow, c: 4 },
                    { r: homeRow, c: 2 },
                    { r: homeRow, c: 5 }
                ];
                for (const sq of candidates) {
                    const existing = this.board[sq.r][sq.c];
                    if (!existing || existing.type !== 'k') {
                        this.board[sq.r][sq.c] = { color, type: pieceType };
                        return sq;
                    }
                }
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        if (!this.board[r][c]) {
                            this.board[r][c] = { color, type: pieceType };
                            return { r, c };
                        }
                    }
                }
                this.board[0][0] = { color, type: pieceType };
                return { r: 0, c: 0 };
            }

            // Hollow Purple: erases every enemy piece in a 3-file-wide beam heading toward the enemy side.
            // Enemy Gojo is immune (Limitless).
            hollowPurpleErase(color, square) {
                const dir = color === 'w' ? -1 : 1;
                const erased = [];
                for (let r = square.r + dir; r >= 0 && r < 8; r += dir) {
                    for (let c = Math.max(0, square.c - 1); c <= Math.min(7, square.c + 1); c++) {
                        const p = this.board[r][c];
                        if (p && p.color !== color && p.type !== 'j') {
                            erased.push({ r, c, piece: { ...p } });
                            if (p.type !== 'g') this.captured[color].push({ color: p.color, type: p.type });
                            this.board[r][c] = null;
                        }
                    }
                }
                this.lastMove = { from: square, to: square };
                return erased;
            }

            // Bomber: everything in the 3x3 area around the blast square dies (friend and foe, kings included).
            // Other Bombers caught in the blast chain-react.
            bombBlast(r, c, bomberColor) {
                const centers = [];
                const victims = [];
                const queue = [{ r, c, color: bomberColor }];
                const seen = new Set();
                while (queue.length) {
                    const q = queue.shift();
                    const key = q.r * 8 + q.c;
                    if (seen.has(key)) continue;
                    seen.add(key);
                    centers.push({ r: q.r, c: q.c });
                    for (let dr = -1; dr <= 1; dr++) {
                        for (let dc = -1; dc <= 1; dc++) {
                            const nr = q.r + dr;
                            const nc = q.c + dc;
                            if (!this.inBounds(nr, nc)) continue;
                            const p = this.board[nr][nc];
                            if (!p) continue;
                            victims.push({ r: nr, c: nc, piece: { ...p } });
                            if (p.type !== 'g') {
                                const taker = p.color === q.color ? (q.color === 'w' ? 'b' : 'w') : q.color;
                                this.captured[taker].push({ color: p.color, type: p.type });
                            }
                            this.board[nr][nc] = null;
                            if (p.type === 'x' && !(nr === q.r && nc === q.c)) {
                                queue.push({ r: nr, c: nc, color: p.color });
                            }
                        }
                    }
                }
                this.lastMove = { from: { r, c }, to: { r, c } };
                return { centers, victims };
            }

            snapEnemyArmy(snapperColor, snapperSquare) {
                const enemy = snapperColor === 'w' ? 'b' : 'w';
                const snappedSquares = [];
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        const p = this.board[r][c];
                        if (p && p.color === enemy) {
                            snappedSquares.push({ r, c, piece: { ...p } });
                            if (p.type !== 'g') {
                                this.captured[snapperColor].push({ color: p.color, type: p.type });
                            }
                            this.board[r][c] = null;
                        }
                    }
                }
                if (snapperSquare && this.inBounds(snapperSquare.r, snapperSquare.c)) {
                    this.lastMove = { from: snapperSquare, to: snapperSquare };
                }
                return snappedSquares;
            }

            executeSandboxCastle(color, side) {
                const homeRow = color === 'w' ? 7 : 0;
                const kingTargetCol = side === 'K' ? 6 : 2;
                const rookStartCol = side === 'K' ? 7 : 0;
                const rookTargetCol = side === 'K' ? 5 : 3;

                let kingFrom = null;
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        const p = this.board[r][c];
                        if (p && p.color === color && p.type === 'k') {
                            kingFrom = { r, c };
                            this.board[r][c] = null;
                        }
                    }
                }

                const rookPiece = this.board[homeRow][rookStartCol];
                if (rookPiece && rookPiece.color === color && rookPiece.type === 'r') {
                    this.board[homeRow][rookStartCol] = null;
                }

                this.board[homeRow][kingTargetCol] = { color, type: 'k' };
                this.board[homeRow][rookTargetCol] = { color, type: 'r' };
                this.lastMove = {
                    from: kingFrom || { r: homeRow, c: 4 },
                    to: { r: homeRow, c: kingTargetCol }
                };
            }
        }

        // Minimax Chess AI
        class ChessAI {
            constructor(depth = 2) {
                this.depth = depth;
            }

            evaluateBoard(engine) {
                let score = 0;
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        const p = engine.board[r][c];
                        if (!p) continue;
                        let val = PIECE_VALUES[p.type] || 100;
                        const centerBonus = (3.5 - Math.abs(3.5 - r)) * 4 + (3.5 - Math.abs(3.5 - c)) * 4;
                        val += centerBonus;
                        score += p.color === 'w' ? val : -val;
                    }
                }
                return score;
            }

            minimax(engine, depth, alpha, beta, maximizing) {
                const legalMoves = engine.getAllLegalMoves(engine.turn);
                if (depth === 0 || legalMoves.length === 0) {
                    if (legalMoves.length === 0 && engine.isInCheck(engine.turn)) {
                        return maximizing ? -99999 - depth * 100 : 99999 + depth * 100;
                    }
                    return this.evaluateBoard(engine);
                }

                legalMoves.sort((a, b) => (b.capture ? 10 : 0) - (a.capture ? 10 : 0));

                if (maximizing) {
                    let maxEval = -Infinity;
                    for (const move of legalMoves) {
                        const sim = engine.applyMoveToBoard(move, engine.board, engine.castling);
                        const savedBoard = engine.board;
                        const savedCastling = engine.castling;
                        const savedTurn = engine.turn;
                        engine.board = sim.board;
                        engine.castling = sim.castling;
                        engine.turn = savedTurn === 'w' ? 'b' : 'w';

                        const ev = this.minimax(engine, depth - 1, alpha, beta, false);

                        engine.board = savedBoard;
                        engine.castling = savedCastling;
                        engine.turn = savedTurn;

                        maxEval = Math.max(maxEval, ev);
                        alpha = Math.max(alpha, ev);
                        if (beta <= alpha) break;
                    }
                    return maxEval;
                } else {
                    let minEval = Infinity;
                    for (const move of legalMoves) {
                        const sim = engine.applyMoveToBoard(move, engine.board, engine.castling);
                        const savedBoard = engine.board;
                        const savedCastling = engine.castling;
                        const savedTurn = engine.turn;
                        engine.board = sim.board;
                        engine.castling = sim.castling;
                        engine.turn = savedTurn === 'w' ? 'b' : 'w';

                        const ev = this.minimax(engine, depth - 1, alpha, beta, true);

                        engine.board = savedBoard;
                        engine.castling = savedCastling;
                        engine.turn = savedTurn;

                        minEval = Math.min(minEval, ev);
                        beta = Math.min(beta, ev);
                        if (beta <= alpha) break;
                    }
                    return minEval;
                }
            }

            chooseBestMove(engine) {
                const moves = engine.getAllLegalMoves(engine.turn);
                if (moves.length === 0) return null;

                const isWhite = engine.turn === 'w';
                let bestMove = moves[0];
                let bestScore = isWhite ? -Infinity : Infinity;

                for (const move of moves) {
                    const sim = engine.applyMoveToBoard(move, engine.board, engine.castling);
                    const savedBoard = engine.board;
                    const savedCastling = engine.castling;
                    const savedTurn = engine.turn;
                    engine.board = sim.board;
                    engine.castling = sim.castling;
                    engine.turn = isWhite ? 'b' : 'w';

                    const score = this.minimax(engine, Math.max(0, this.depth - 1), -Infinity, Infinity, !isWhite) + (Math.random() * 8 - 4);

                    engine.board = savedBoard;
                    engine.castling = savedCastling;
                    engine.turn = savedTurn;

                    if (isWhite ? score > bestScore : score < bestScore) {
                        bestScore = score;
                        bestMove = move;
                    }
                }
                return bestMove;
            }
        }

        // Application State
        const sfx = new SoundFX();
        const engine = new ChessEngine();

        let gameMode = 'ai'; // 'ai' | 'pvp' | 'sandbox'
        let aiDifficulty = 2;
        let playerSide = 'w';
        let flippedBoard = false;
        let selectedSquare = null;
        let legalMovesForSelected = [];
        let pendingPromotionMoves = null;
        let isGameOver = false;
        let isAiThinking = false;
        let aiTimeoutId = null;
        let gameOverModalTimer = null;

        // Sandbox Palette State
        let sandboxSelectedTool = null; // null | { kind: 'erase' } | { kind: 'piece', color, type }

        // Clock State
        let clockSecondsInitial = 0;
        let clocks = { w: 600, b: 600 };
        let clockInterval = null;
        let clockLastTick = 0;

        // Secret Sniper Mode State
        let sniperUnlocked = false;
        let adminPanelOpen = false;
        let sniperActive = false;
        let moveEverythingActive = false;
        let secretClickCount = 0;
        let secretClickTimer = null;
        let secretKeyBuffer = '';
        let sniperParticles = [];
        let sniperTracers = [];
        let sniperAnimFrame = null;
        let bulletCraters = [];

        // Infinity Gauntlet Corner Button State
        let gauntletSpawnColor = 'w';
        let gauntletPlacingMode = false;
        let spawnPieceType = 'g'; // 'g' = Gauntlet, 'j' = Gojo, 't' = Tycoon
        function spawnInfo(type) {
            if (type === 'j') return { emoji: '🕶️', name: 'Gojo', power: 'use Hollow Purple' };
            if (type === 't') return { emoji: '💼', name: 'Tycoon', power: 'NUKE the enemy' };
            if (type === 'x') return { emoji: '💣', name: 'Bomber', power: 'detonate (3x3 blast)' };
            return { emoji: '🧤', name: 'Gauntlet', power: 'Snap' };
        }

        // Online (PeerJS) state
        let netPeer = null;
        let netConn = null;
        let netRole = null; // 'host' | 'guest'
        let onlineSide = 'w';
        let lastNetState = '';
        let pendingNetFx = null;
        let netApplying = false;
        let netBusy = false;
        let netQueue = [];
        let hollowPurpleBusy = false;
        let nukeBusy = false;
        let nukeToken = 0;
        let pendingBombFx = null;

        // DOM Elements
        const chessboardEl = document.getElementById('chessboard');
        const boardWrapperEl = document.getElementById('board-wrapper');
        const statusTextEl = document.getElementById('status-text');
        const turnDotEl = document.getElementById('turn-indicator-dot');
        const moveCounterEl = document.getElementById('move-counter');
        const moveHistoryEl = document.getElementById('move-history-list');
        const promoModalEl = document.getElementById('promotion-modal');
        const promoChoicesEl = document.getElementById('promotion-choices');
        const gameOverModalEl = document.getElementById('gameover-modal');
        const gameOverIconEl = document.getElementById('gameover-icon');
        const gameOverTitleEl = document.getElementById('gameover-title');
        const gameOverSubtitleEl = document.getElementById('gameover-subtitle');
        const toastEl = document.getElementById('toast-msg');

        const sniperHudEl = document.getElementById('sniper-hud');
        const sniperHudTextEl = document.getElementById('sniper-hud-text');
        const sniperScopeEl = document.getElementById('sniper-scope-reticle');
        const sniperTargetTagEl = document.getElementById('sniper-target-tag');
        const sniperFxCanvas = document.getElementById('sniper-fx-canvas');
        const gauntletHudEl = document.getElementById('gauntlet-hud');
        const gauntletHudTextEl = document.getElementById('gauntlet-hud-text');

        let toastTimer = null;
        function showToast(msg, duration = 2200) {
            toastEl.textContent = msg;
            toastEl.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toastEl.classList.add('hidden');
            }, duration);
        }

        function fillRookModal(winner) {
            gameOverIconEl.textContent = '♜';
            gameOverTitleEl.textContent = 'THE ROOOOOOK!!!!';
            gameOverSubtitleEl.textContent = `${winner === 'w' ? 'White' : 'Black'} wins — the giant rook has spoken.`;
        }

        function scheduleGameOverModal(delayMs = 750) {
            clearTimeout(gameOverModalTimer);
            if (gameMode === 'sandbox' || document.getElementById('select-mode').value === 'sandbox') {
                isGameOver = false;
                gameOverModalEl.classList.add('hidden');
                return;
            }
            const status = engine.getGameStatus();
            if (status.state !== 'gameover') return;

            isGameOver = true;
            stopClock();

            gameOverModalTimer = setTimeout(() => {
                if (gameMode === 'sandbox' || document.getElementById('select-mode').value === 'sandbox') {
                    isGameOver = false;
                    gameOverModalEl.classList.add('hidden');
                    return;
                }
                const currentStatus = engine.getGameStatus();
                if (currentStatus.state !== 'gameover') return;

                if (currentStatus.reason === 'checkmate') {
                    gameOverIconEl.textContent = '🏆';
                    gameOverTitleEl.textContent = 'Checkmate!';
                    gameOverSubtitleEl.textContent = currentStatus.winner === 'w' ? 'White wins the game.' : 'Black wins the game.';
                    if (isFiveQueenMate()) gameOverSubtitleEl.textContent += ' Nothing beats the Fischer.';
                } else if (currentStatus.reason === 'king_eliminated') {
                    gameOverIconEl.textContent = '🎯';
                    gameOverTitleEl.textContent = 'King Eliminated!';
                    gameOverSubtitleEl.textContent = currentStatus.winner === 'w' ? 'White wins by elimination.' : 'Black wins by elimination.';
                } else if (currentStatus.reason === 'both_kings_eliminated') {
                    gameOverIconEl.textContent = '💥';
                    gameOverTitleEl.textContent = 'Draw — Both Kings Eliminated';
                    gameOverSubtitleEl.textContent = 'Neither king survived on the board.';
                } else if (currentStatus.reason === 'stalemate') {
                    gameOverIconEl.textContent = '🤝';
                    gameOverTitleEl.textContent = 'Stalemate';
                    gameOverSubtitleEl.textContent = 'Game drawn — no legal moves available.';
                } else if (currentStatus.reason === 'fifty_move') {
                    gameOverIconEl.textContent = '⏳';
                    gameOverTitleEl.textContent = 'Draw — 50-Move Rule';
                    gameOverSubtitleEl.textContent = '50 moves without capture or pawn advance.';
                } else if (currentStatus.reason === 'insufficient_material') {
                    gameOverIconEl.textContent = '⚖️';
                    gameOverTitleEl.textContent = 'Draw — Insufficient Material';
                    gameOverSubtitleEl.textContent = 'Neither side has enough pieces to checkmate.';
                } else if (currentStatus.reason === 'timeout') {
                    gameOverIconEl.textContent = '⏰';
                    gameOverTitleEl.textContent = 'Time Out!';
                    gameOverSubtitleEl.textContent = currentStatus.winner === 'w' ? 'White wins on time.' : 'Black wins on time.';
                } else if (currentStatus.reason === 'giant_rook') {
                    fillRookModal(currentStatus.winner);
                }

                gameOverModalEl.classList.remove('hidden');
            }, delayMs);
        }

        // Clock Functions
        function formatClock(sec) {
            if (sec > 0 && sec < 10) {
                const t = Math.floor(sec * 10) / 10;
                return `00:0${t.toFixed(1)}`;
            }
            const safe = Math.max(0, Math.ceil(sec - 0.001));
            const m = Math.floor(safe / 60);
            const ss = safe % 60;
            return `${String(m).padStart(2, '0')}:${String(ss).padStart(2, '0')}`;
        }

        function stopClock() {
            if (clockInterval) {
                clearInterval(clockInterval);
                clockInterval = null;
            }
        }

        // Clock is timestamp-based (stays accurate in background tabs) and only
        // starts running after the first move has been played.
        function startClock() {
            stopClock();
            if (clockSecondsInitial <= 0 || isGameOver || gameMode === 'sandbox') return;
            clockLastTick = Date.now();
            clockInterval = setInterval(clockTick, 200);
        }

        function clockTick() {
            const now = Date.now();
            const dt = (now - clockLastTick) / 1000;
            clockLastTick = now;
            if (isGameOver || pendingPromotionMoves || gameMode === 'sandbox') return;
            if (engine.history.length === 0) return;
            if (gameMode === 'online' && (!netConnected() || netBusy)) return;
            const activeColor = engine.turn;
            clocks[activeColor] = Math.max(0, clocks[activeColor] - dt);
            updateClockUI();
            if (clocks[activeColor] <= 0) declareTimeout(activeColor);
        }

        function declareTimeout(loser) {
            if (engine.forcedResult || isGameOver) return;
            stopClock();
            clocks[loser] = 0;
            const winner = loser === 'w' ? 'b' : 'w';
            engine.forcedResult = { state: 'gameover', reason: 'timeout', winner };
            isGameOver = true;
            sfx.play('gameover');
            updateUI(150); // in online games this also syncs the result to the opponent
        }

        function clockRunning() {
            return !!clockInterval && !isGameOver && engine.history.length > 0 && gameMode !== 'sandbox';
        }

        function updateClockUI() {
            const showClock = clockSecondsInitial > 0 && gameMode !== 'sandbox';
            const topClockEl = document.getElementById('top-clock');
            const bottomClockEl = document.getElementById('bottom-clock');

            topClockEl.classList.toggle('hidden', !showClock);
            bottomClockEl.classList.toggle('hidden', !showClock);

            if (!showClock) return;

            const topColor = flippedBoard ? 'w' : 'b';
            const bottomColor = flippedBoard ? 'b' : 'w';
            const running = clockRunning();

            [[topClockEl, topColor], [bottomClockEl, bottomColor]].forEach(([el, color]) => {
                el.textContent = formatClock(clocks[color]);
                el.classList.toggle('clock-active', running && engine.turn === color);
                el.classList.toggle('clock-low', clocks[color] <= Math.min(30, clockSecondsInitial * 0.1 + 10));
            });
        }

        // Canvas Ballistics & Cosmic Snap FX
        function resizeFxCanvas() {
            const rect = boardWrapperEl.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;
            sniperFxCanvas.width = Math.max(1, Math.floor(rect.width * dpr));
            sniperFxCanvas.height = Math.max(1, Math.floor(rect.height * dpr));
            const ctx = sniperFxCanvas.getContext('2d');
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        function getSquareCenterPx(r, c) {
            const rect = boardWrapperEl.getBoundingClientRect();
            const sqSize = rect.width / 8;
            const dispRow = flippedBoard ? 7 - r : r;
            const dispCol = flippedBoard ? 7 - c : c;
            return {
                x: (dispCol + 0.5) * sqSize,
                y: (dispRow + 0.5) * sqSize
            };
        }

        function spawnSniperBurst(r, c, color = '#ef4444', count = 28) {
            const pt = getSquareCenterPx(r, c);
            for (let i = 0; i < count; i++) {
                const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.4;
                const speed = 1.8 + Math.random() * 5.2;
                sniperParticles.push({
                    x: pt.x,
                    y: pt.y,
                    vx: Math.cos(angle) * speed,
                    vy: Math.sin(angle) * speed,
                    size: 2.5 + Math.random() * 4,
                    color: i % 3 === 0 ? '#fef08a' : color,
                    alpha: 1,
                    decay: 0.022 + Math.random() * 0.02
                });
            }
        }

        function spawnSnapDisintegration(squares) {
            for (const item of squares) {
                const pt = getSquareCenterPx(item.r, item.c);
                for (let i = 0; i < 18; i++) {
                    const angle = Math.random() * Math.PI * 2;
                    const speed = 0.8 + Math.random() * 3.4;
                    const palette = ['#facc15', '#c084fc', '#f472b6', '#60a5fa', '#fef08a'];
                    sniperParticles.push({
                        x: pt.x + (Math.random() - 0.5) * 20,
                        y: pt.y + (Math.random() - 0.5) * 20,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed - 0.8,
                        size: 2 + Math.random() * 3.8,
                        color: palette[i % palette.length],
                        alpha: 1,
                        decay: 0.015 + Math.random() * 0.014
                    });
                }
            }
        }

        function startFxLoop() {
            if (sniperAnimFrame) return;
            const ctx = sniperFxCanvas.getContext('2d');

            const step = () => {
                const rect = boardWrapperEl.getBoundingClientRect();
                ctx.clearRect(0, 0, rect.width, rect.height);

                for (let i = sniperTracers.length - 1; i >= 0; i--) {
                    const tr = sniperTracers[i];
                    ctx.save();
                    ctx.globalAlpha = tr.alpha;
                    ctx.strokeStyle = tr.color || '#fef08a';
                    ctx.lineWidth = tr.width || 3;
                    ctx.shadowColor = '#ef4444';
                    ctx.shadowBlur = 12;
                    ctx.beginPath();
                    ctx.moveTo(tr.x1, tr.y1);
                    ctx.lineTo(tr.x2, tr.y2);
                    ctx.stroke();
                    ctx.restore();
                    tr.alpha -= 0.06;
                    if (tr.alpha <= 0) sniperTracers.splice(i, 1);
                }

                for (let i = sniperParticles.length - 1; i >= 0; i--) {
                    const p = sniperParticles[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    p.alpha -= p.decay;
                    if (p.alpha <= 0) {
                        sniperParticles.splice(i, 1);
                        continue;
                    }
                    ctx.save();
                    ctx.globalAlpha = Math.max(0, p.alpha);
                    ctx.fillStyle = p.color;
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.restore();
                }

                if (sniperParticles.length > 0 || sniperTracers.length > 0) {
                    sniperAnimFrame = requestAnimationFrame(step);
                } else {
                    sniperAnimFrame = null;
                }
            };

            sniperAnimFrame = requestAnimationFrame(step);
        }

        function showFloatingCallout(r, c, text, className = 'sniper-callout') {
            const pt = getSquareCenterPx(r, c);
            const el = document.createElement('div');
            el.className = className;
            el.textContent = text;
            el.style.left = `${pt.x}px`;
            el.style.top = `${pt.y}px`;
            boardWrapperEl.appendChild(el);
            setTimeout(() => el.remove(), 1850);
        }

        function addBulletCrater(r, c) {
            const exists = bulletCraters.some(cr => cr.r === r && cr.c === c);
            if (!exists) {
                bulletCraters.push({ r, c });
            }
        }

        function fireSniperAtSquare(r, c) {
            const piece = engine.board[r][c];
            const rect = boardWrapperEl.getBoundingClientRect();
            const targetPt = getSquareCenterPx(r, c);

            boardWrapperEl.classList.remove('board-recoil');
            void boardWrapperEl.offsetWidth;
            boardWrapperEl.classList.add('board-recoil');

            const flash = document.createElement('div');
            flash.className = 'muzzle-flash-overlay';
            boardWrapperEl.appendChild(flash);
            setTimeout(() => flash.remove(), 240);

            sniperTracers.push({
                x1: rect.width * 0.92,
                y1: rect.height * 0.96,
                x2: targetPt.x,
                y2: targetPt.y,
                color: '#fef08a',
                width: 3.5,
                alpha: 1
            });

            sfx.play('sniper');
            addBulletCrater(r, c);

            if (!piece) {
                spawnSniperBurst(r, c, '#94a3b8', 14);
                showFloatingCallout(r, c, 'MISS');
                startFxLoop();
                renderBoard();
                return;
            }

            if (piece.type === 'g') {
                spawnSniperBurst(r, c, '#facc15', 34);
                showFloatingCallout(r, c, 'GAUNTLET DEFLECTED!');
                startFxLoop();
                showToast('🧤 Infinity Gauntlet deflected the shot!');
                return;
            }

            engine.setPieceAt(r, c, null);
            const takerColor = piece.color === 'w' ? 'b' : 'w';
            engine.captured[takerColor].push({ color: piece.color, type: piece.type });
            if (piece.type === 'x') detonateBomb(r, c, piece.color);

            spawnSniperBurst(r, c, piece.type === 'k' ? '#ef4444' : '#f97316', piece.type === 'k' ? 44 : 26);
            showFloatingCallout(r, c, piece.type === 'k' ? 'KING ELIMINATED!' : 'HEADSHOT!');
            startFxLoop();

            const status = engine.getGameStatus();
            if (status.state === 'gameover') {
                updateUI(1350);
                scheduleGameOverModal(1350);
            } else {
                updateUI();
            }
        }

        const NUKE_MISSILE_SVG = `<svg viewBox="0 0 24 64" aria-hidden="true">
            <path d="M8 46 L16 46 L12 63 Z" fill="#fb923c"/>
            <path d="M9.5 46 L14.5 46 L12 56 Z" fill="#fef08a"/>
            <path d="M6 36 L0 54 L6 48 Z M18 36 L24 54 L18 48 Z" fill="#b91c1c" stroke="#7f1d1d" stroke-width="1"/>
            <path d="M12 0 C16 8 18 18 18 30 L18 46 L6 46 L6 30 C6 18 8 8 12 0 Z" fill="#e5e7eb" stroke="#475569" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M12 0 C14.6 5 16 10 16.6 15 L7.4 15 C8 10 9.4 5 12 0 Z" fill="#dc2626"/>
            <rect x="6.5" y="24" width="11" height="5" fill="#facc15"/>
            <circle cx="12" cy="38" r="2.4" fill="#475569"/>
        </svg>`;

        function nukeFlight(from, to, done) {
            const rect = boardWrapperEl.getBoundingClientRect();
            const sq = rect.width / 8;
            const missile = document.createElement('div');
            missile.className = 'nuke-missile';
            missile.style.width = `${sq * 0.5}px`;
            missile.innerHTML = NUKE_MISSILE_SVG;
            const dx = to.x - from.x;
            const dy = to.y - from.y;
            const ang = Math.atan2(dy, dx) + Math.PI / 2; // missile art points up
            missile.style.left = `${from.x}px`;
            missile.style.top = `${from.y}px`;
            missile.style.transform = `translate(-50%, -50%) rotate(${ang}rad)`;
            boardWrapperEl.appendChild(missile);

            const dist = Math.hypot(dx, dy);
            const dur = Math.max(1500, Math.min(2400, 1200 + dist * 1.4));
            const t0 = performance.now();
            let lastPuff = 0;
            const step = (now) => {
                const t = Math.min(1, (now - t0) / dur);
                const e = t * t; // slow launch, then accelerates toward the target
                const x = from.x + dx * e;
                const y = from.y + dy * e;
                missile.style.left = `${x}px`;
                missile.style.top = `${y}px`;
                if (now - lastPuff > 40) {
                    lastPuff = now;
                    const puff = document.createElement('div');
                    puff.className = 'nuke-puff';
                    const back = sq * 0.55;
                    const ux = dist > 0 ? dx / dist : 0;
                    const uy = dist > 0 ? dy / dist : 1;
                    puff.style.left = `${x - ux * back}px`;
                    puff.style.top = `${y - uy * back}px`;
                    boardWrapperEl.appendChild(puff);
                    setTimeout(() => puff.remove(), 900);
                }
                if (t < 1) {
                    requestAnimationFrame(step);
                } else {
                    missile.remove();
                    done();
                }
            };
            requestAnimationFrame(step);
        }

        function nukeExplosion(pt, goneCount) {
            sfx.play('nuke');
            const rect = boardWrapperEl.getBoundingClientRect();

            const flash = document.createElement('div');
            flash.className = 'nuke-flash';
            boardWrapperEl.appendChild(flash);
            setTimeout(() => flash.remove(), 1550);

            const ring = document.createElement('div');
            ring.className = 'nuke-ring';
            ring.style.left = `${pt.x}px`;
            ring.style.top = `${pt.y}px`;
            boardWrapperEl.appendChild(ring);
            setTimeout(() => ring.remove(), 1350);

            const cloud = document.createElement('div');
            cloud.className = 'nuke-cloud';
            cloud.textContent = '☢️';
            cloud.style.left = `${pt.x}px`;
            cloud.style.top = `${pt.y}px`;
            boardWrapperEl.appendChild(cloud);
            setTimeout(() => cloud.remove(), 2250);

            const callout = document.createElement('div');
            callout.className = 'snap-callout';
            callout.textContent = goneCount > 0 ? `☢️ DIRECT HIT! (${goneCount} GONE)` : '☢️ DIRECT HIT!';
            callout.style.left = `${rect.width * 0.5}px`;
            callout.style.top = `${rect.height * 0.5}px`;
            boardWrapperEl.appendChild(callout);
            setTimeout(() => callout.remove(), 1950);

            boardWrapperEl.classList.add('nuke-shake');
            setTimeout(() => boardWrapperEl.classList.remove('nuke-shake'), 750);
        }

        function spawnNukeDebris(squares) {
            const palette = ['#fb923c', '#f97316', '#facc15', '#ef4444', '#94a3b8', '#fef3c7'];
            for (const item of squares) {
                const pt = getSquareCenterPx(item.r, item.c);
                for (let i = 0; i < 26; i++) {
                    const angle = Math.random() * Math.PI * 2;
                    const speed = 1.2 + Math.random() * 4.2;
                    sniperParticles.push({
                        x: pt.x + (Math.random() - 0.5) * 22,
                        y: pt.y + (Math.random() - 0.5) * 22,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed - 1.2,
                        size: 2.5 + Math.random() * 4.5,
                        color: palette[i % palette.length],
                        alpha: 1,
                        decay: 0.007 + Math.random() * 0.009
                    });
                }
            }
        }

        // ===== Bomber =====
        function playBombFx(centers, victims) {
            sfx.play('boom');
            for (const ctr of centers) {
                const pt = getSquareCenterPx(ctr.r, ctr.c);
                const flash = document.createElement('div');
                flash.className = 'bomb-flash';
                flash.style.left = `${pt.x}px`;
                flash.style.top = `${pt.y}px`;
                boardWrapperEl.appendChild(flash);
                setTimeout(() => flash.remove(), 850);
                const ring = document.createElement('div');
                ring.className = 'bomb-ring';
                ring.style.left = `${pt.x}px`;
                ring.style.top = `${pt.y}px`;
                boardWrapperEl.appendChild(ring);
                setTimeout(() => ring.remove(), 850);
            }
            const rect = boardWrapperEl.getBoundingClientRect();
            const first = centers[0] ? getSquareCenterPx(centers[0].r, centers[0].c) : { x: rect.width / 2, y: rect.height / 2 };
            const callout = document.createElement('div');
            callout.className = 'snap-callout';
            callout.textContent = victims.length > 0 ? `💣 BOOM! (${victims.length} GONE)` : '💣 BOOM!';
            callout.style.left = `${Math.min(rect.width * 0.8, Math.max(rect.width * 0.2, first.x))}px`;
            callout.style.top = `${Math.max(24, first.y - rect.width / 8)}px`;
            boardWrapperEl.appendChild(callout);
            setTimeout(() => callout.remove(), 1850);
            spawnNukeDebris(victims);
            startFxLoop();
            boardWrapperEl.classList.remove('nuke-shake');
            void boardWrapperEl.offsetWidth;
            boardWrapperEl.classList.add('nuke-shake');
            setTimeout(() => boardWrapperEl.classList.remove('nuke-shake'), 750);
        }

        // Blast the 3x3 area around (r, c). Used when a Bomber is double-clicked or killed.
        function detonateBomb(r, c, bomberColor) {
            const res = engine.bombBlast(r, c, bomberColor);
            playBombFx(res.centers, res.victims);
            const prev = pendingBombFx || { centers: [], victims: [] };
            pendingBombFx = {
                centers: prev.centers.concat(res.centers),
                victims: prev.victims.concat(res.victims.map(v => ({ r: v.r, c: v.c })))
            };
            return res;
        }

        // Bomb every Bomber in a list of just-removed pieces (nuke / snap victims).
        function chainDetonateFrom(goneList) {
            let blew = false;
            for (const g of goneList || []) {
                if (g.piece && g.piece.type === 'x') {
                    detonateBomb(g.r, g.c, g.piece.color);
                    blew = true;
                }
            }
            return blew;
        }

        function triggerBomberDetonate(r, c) {
            const bomber = engine.board[r][c];
            if (!bomber || bomber.type !== 'x') return;
            selectedSquare = null;
            legalMovesForSelected = [];
            detonateBomb(r, c, bomber.color);
            const status = engine.getGameStatus();
            if (status.state === 'gameover') {
                updateUI(1600);
            } else {
                updateUI();
            }
        }

        // Launch -> flight -> impact. onImpact(pt, enemySquares) runs at the moment of the explosion.
        function runNukeSequence(r, c, color, onImpact) {
            const rect = boardWrapperEl.getBoundingClientRect();
            const enemies = [];
            let sx = 0, sy = 0;
            for (let rr = 0; rr < 8; rr++) {
                for (let cc = 0; cc < 8; cc++) {
                    const pc = engine.board[rr][cc];
                    if (pc && pc.color !== color) {
                        const pt = getSquareCenterPx(rr, cc);
                        enemies.push({ r: rr, c: cc, piece: { ...pc } });
                        sx += pt.x;
                        sy += pt.y;
                    }
                }
            }
            const to = enemies.length ? { x: sx / enemies.length, y: sy / enemies.length } : { x: rect.width / 2, y: rect.height / 2 };
            const from = getSquareCenterPx(r, c);

            sfx.play('launch');

            const target = document.createElement('div');
            target.className = 'nuke-target';
            target.style.left = `${to.x}px`;
            target.style.top = `${to.y}px`;
            boardWrapperEl.appendChild(target);

            const warn = document.createElement('div');
            warn.className = 'snap-callout';
            warn.textContent = '☢️ NUKE LAUNCHED!';
            warn.style.left = `${Math.min(rect.width * 0.8, Math.max(rect.width * 0.2, from.x))}px`;
            warn.style.top = `${Math.min(rect.height - 20, from.y + rect.width / 8 * 0.95)}px`;
            boardWrapperEl.appendChild(warn);
            setTimeout(() => warn.remove(), 1850);

            nukeFlight(from, to, () => {
                target.remove();
                onImpact(to, enemies);
            });
        }

        function triggerTycoonNuke(r, c) {
            const tycoon = engine.board[r][c];
            if (!tycoon || tycoon.type !== 't' || nukeBusy) return;
            nukeBusy = true;
            const token = ++nukeToken;
            selectedSquare = null;
            legalMovesForSelected = [];
            renderBoard();

            runNukeSequence(r, c, tycoon.color, () => {
                if (token !== nukeToken) return; // game was reset mid-flight
                const gone = engine.snapEnemyArmy(tycoon.color, { r, c });
                nukeExplosion(lastNukePoint(gone), gone.length);
                spawnNukeDebris(gone);
                startFxLoop();
                pendingNetFx = { kind: 'nuke', r, c, color: tycoon.color };
                chainDetonateFrom(gone);

                const status = engine.getGameStatus();
                // Hold the game-over screen back so the explosion can be seen
                updateUI(status.state === 'gameover' ? 3600 : 750);
                nukeBusy = false;
            });
        }

        function lastNukePoint(gone) {
            const rect = boardWrapperEl.getBoundingClientRect();
            if (!gone.length) return { x: rect.width / 2, y: rect.height / 2 };
            let sx = 0, sy = 0;
            for (const g of gone) {
                const pt = getSquareCenterPx(g.r, g.c);
                sx += pt.x;
                sy += pt.y;
            }
            return { x: sx / gone.length, y: sy / gone.length };
        }

        function triggerGauntletSnap(r, c) {
            const gauntletPiece = engine.board[r][c];
            if (!gauntletPiece || gauntletPiece.type !== 'g') return;

            const snapped = engine.snapEnemyArmy(gauntletPiece.color, { r, c });
            sfx.play('snap');

            const shock = document.createElement('div');
            shock.className = 'snap-shockwave-overlay';
            boardWrapperEl.appendChild(shock);
            setTimeout(() => shock.remove(), 900);

            const rect = boardWrapperEl.getBoundingClientRect();
            const callout = document.createElement('div');
            callout.className = 'snap-callout';
            callout.textContent = snapped.length > 0 ? `🧤 SNAP! (${snapped.length} GONE)` : '🧤 SNAP!';
            callout.style.left = `${rect.width * 0.5}px`;
            callout.style.top = `${rect.height * 0.45}px`;
            boardWrapperEl.appendChild(callout);
            setTimeout(() => callout.remove(), 1850);

            spawnSnapDisintegration(snapped);
            startFxLoop();
            pendingNetFx = { kind: 'snap' };
            chainDetonateFrom(snapped);

            const status = engine.getGameStatus();
            if (status.state === 'gameover') {
                updateUI(1450);
                scheduleGameOverModal(1450);
            } else {
                updateUI();
            }
        }

        function triggerHollowPurple(r, c, opts = {}) {
            const fxOnly = !!opts.fxOnly; // true = remote player's view: visuals only, state arrives via sync
            const gojo = engine.board[r][c];
            if (hollowPurpleBusy) {
                if (fxOnly && opts.done) setTimeout(opts.done, 2500);
                return;
            }
            if (!fxOnly && (!gojo || gojo.type !== 'j')) return;
            hollowPurpleBusy = true;
            const color = fxOnly ? opts.color : gojo.color;

            const pt = getSquareCenterPx(r, c);
            const rect = boardWrapperEl.getBoundingClientRect();
            const sq = rect.width / 8;
            const pct = (v) => `${(v / rect.width) * 100}%`;
            const cx = pt.x, cy = pt.y;

            const mk = (cls, x, y) => {
                const el = document.createElement('div');
                el.className = `hp-orb ${cls}`;
                el.style.left = pct(x);
                el.style.top = `${(y / rect.height) * 100}%`;
                boardWrapperEl.appendChild(el);
                return el;
            };

            const callout = document.createElement('div');
            callout.className = 'snap-callout';
            callout.textContent = '🔵 Lapse: Blue  •  🔴 Reversal: Red';
            callout.style.left = '50%';
            callout.style.top = '45%';
            callout.style.animationDuration = '3.4s';
            boardWrapperEl.appendChild(callout);
            setTimeout(() => callout.remove(), 3450);

            sfx.play('sniper');
            const blue = mk('blue', cx - sq * 1.1, cy);
            const red = mk('red', cx + sq * 1.1, cy);
            blue.style.transition = red.style.transition = 'left 1.3s ease-in, top 1.3s ease-in';
            requestAnimationFrame(() => requestAnimationFrame(() => {
                blue.style.left = red.style.left = pct(cx);
            }));

            setTimeout(() => {
                blue.remove();
                red.remove();
                const purple = mk('purple', cx, cy);
                purple.style.transition = 'transform 0.9s ease-out';
                requestAnimationFrame(() => { purple.style.transform = 'translate(-50%, -50%) scale(1.6)'; });
                callout.textContent = '🟣 HOLLOW PURPLE';
                sfx.play('snap');

                setTimeout(() => {
                    purple.remove();
                    // Beam geometry in display space
                    const dispCol = flippedBoard ? 7 - c : c;
                    const dispRow = flippedBoard ? 7 - r : r;
                    const towardTop = (color === 'w') !== flippedBoard;
                    const leftCol = Math.max(0, dispCol - 1);
                    const rightCol = Math.min(7, dispCol + 1);
                    const beam = document.createElement('div');
                    beam.className = 'hp-beam';
                    beam.style.left = `${leftCol * 12.5}%`;
                    beam.style.width = `${(rightCol - leftCol + 1) * 12.5}%`;
                    const startPct = (dispRow + 0.5) * 12.5;
                    if (towardTop) {
                        beam.style.top = '0%';
                        beam.style.height = `${startPct}%`;
                        beam.style.transformOrigin = 'bottom';
                    } else {
                        beam.style.top = `${startPct}%`;
                        beam.style.height = `${100 - startPct}%`;
                        beam.style.transformOrigin = 'top';
                    }
                    boardWrapperEl.appendChild(beam);
                    setTimeout(() => beam.remove(), 1550);

                    const erased = fxOnly ? [] : engine.hollowPurpleErase(color, { r, c });
                    for (const item of erased) {
                        const ep = getSquareCenterPx(item.r, item.c);
                        for (let i = 0; i < 20; i++) {
                            const angle = Math.random() * Math.PI * 2;
                            const speed = 0.8 + Math.random() * 3.6;
                            const palette = ['#c084fc', '#a855f7', '#faf5ff', '#38bdf8', '#ef4444'];
                            sniperParticles.push({
                                x: ep.x + (Math.random() - 0.5) * 20,
                                y: ep.y + (Math.random() - 0.5) * 20,
                                vx: Math.cos(angle) * speed,
                                vy: Math.sin(angle) * speed,
                                size: 2 + Math.random() * 3.8,
                                color: palette[i % palette.length],
                                alpha: 1,
                                decay: 0.015 + Math.random() * 0.014
                            });
                        }
                    }
                    startFxLoop();
                    if (!fxOnly) showToast(erased.length ? `🟣 Hollow Purple erased ${erased.length} piece${erased.length === 1 ? '' : 's'}!` : '🟣 Hollow Purple — nothing in the path', 2600);
                    hollowPurpleBusy = false;
                    if (fxOnly) {
                        if (opts.done) opts.done();
                        return;
                    }
                    pendingNetFx = { kind: 'hollow', r, c, color };
                    chainDetonateFrom(erased);

                    const status = engine.getGameStatus();
                    if (status.state === 'gameover') {
                        updateUI(900);
                        scheduleGameOverModal(900);
                    } else {
                        updateUI();
                    }
                }, 900);
            }, 1400);
        }

        // THE ROOOOOOK!!!! — generic cartoon streamer sacrifices a rook, a giant rook appears, the activating side wins
        let rookAnimBusy = false;
        function streamerSVG() {
            return `<img class="rook-streamer-img" alt="Levy Rozman" src="data:image/png;base64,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A7Wgwww5XpYRJymzTC5TS8fiLMvoqlfcRaREbJ7n3CFnZqZnpqevTV9r4WhaPLRvuxIqRmyC+VM0y0qCIct8wAKVQjIT7ZrKMtpyBkAtXIQxOi9yjoXNJrJxKtNXrlzBeM6dO8el8f33P+DfqVMnT5/+EHOawYL87TE4FmttlvHKwL39YoTpKTGPynFWLHG3gtetQ688z6mI/r6hVpB/+fJlfCYNnTlz9ty58zx5Qiaq4oG3bNmKJ+QqgTTAMYGzwMTEJOPEqw2KoS1GzqsNHO8HJ08eP378PQ8eWYP333//9OnTiP34449xjGyReAyEcFpBvojk6JHnhqORdX8aCN1g6ELHLCtWEF3KMorhz5GAkz975uzlTz9lrBLlnpsyv/TUDW/qhpEDDmcTTjEP3H8/HV+3bh0CEMVwQ2CHYUDgozljeOrUKTQ8c+ZMeOrGIHBf0NodT7ixozBGQBMqcWdStni0vXrlKo9oUCBLU5oGyAeMA+WNMXSQKrXMKZVl3TIUqyJLUwpk6ZxcatXr7M9dkATdRH02IJ/LGmlyAUQ/yjqeoEwfWGwB8J1WmUtB1+sN7uoQkxMTtEJWlmWJCqarGAq6SQwgApLE56q4ZKpYuSyFF0jcmyoGukQO1Wp1mh1gCl3CaiPsodYafCJrBNqtCBbFLFht8AoMROcdcx0Ulk3ZaGtzW3Qor3W7gLCFsRcuXcaA/vr2sVdff/0Pr77+6mt/eu1PR/989M3jx98//t77Z8980moWRbvTbrZOvHf8V7/875df/M7z//L8157/+tdf+MbXnn/hn//pn17416/C55kti4ClidZGawfjYvTkQIs3BrkuAM7QQwojWiygYHOmefTo0R//+D9eeuk7L7740rd8ePHFF19++WU4xC9/77vf/bfvvfxv3/ve97//0ndf/taL336J7Jde/M53Xnrx29/+1je++b2Xv/vrX71y8sT7jGpkrS30lU8v8xiZh0yvvPLK97///W9+85vf+MY3vvnC157/l6/8n//1v7/yz//yza9/46Vvv/i1578K5ytf+crXvvbCCy989avPu0D7P/rRj377298cO/Yulka/wPlz5958441f/OLnP/zhD4O0b33j29/9zvd+9IMf/vQ/fvKzn/3s5z//+S98YEB+88orv/jZ/yXr+99zBch68803z58/j5mxKfzmN79B/o///d9/+pP/+vGPf/LDH/zoF7/4FY++T508NTMzw+qhuQ7rotmZmWmDy5evnT378fHjbCmnL168nOcaFIUBRtPbyBb64scX3jl2jNfgaPL9H/yAUfz2t7/59W99/fkX/vW7//by71/9/Xsnjr/1ztsU+OV///evX/ntieMfNK81W9Pt82c+fvsvb7/yy1//9Mc/feWXr7z6+1d/9ctX/usn//Xaq69+8vEFDhomLz69ePEvb7zxc0T/9D//9Mc/fXT6jO7kVuui3Tn+7ru//fWv/vMnP/71r355/N1jRbtlitzk2mpj0K/oC4bVDYyNAsREIO9Ip20KqvZAstXSAdABbThtZrig1w55gW7FnNApilloso2mdBdWs95AgWrWQHSkAG2T5zbPdYHjOvvx+dMf/e3Nv76FHbz62lGP1zGK1//85p+O/gVAkPzj638Gfzr6xtE33nrrr++8/c47xzggvXv8gw9Onfrw7Id/O/f/AQAA//8nkyzFAAAABklEQVQDAJeJPjQYYH20AAAAAElFTkSuQmCC">`;
        }

        function playRookOverlay(onDone) {
            rookAnimBusy = true;
            const ov = document.createElement('div');
            ov.className = 'rook-overlay';
            ov.innerHTML = `
                <div class="rook-title" id="rk-title">THE ROOOOOOK!!!!</div>
                <div class="rook-streamer" id="rk-streamer"><div class="rook-nametag">Levy Rozman</div>${streamerSVG()}</div>
                <div class="rook-pawn" id="rk-pawn">${getPieceSVG('b', 'p')}</div>
                <div class="rook-small" id="rk-small">${getPieceSVG('w', 'r')}</div>
                <div class="rook-giant" id="rk-giant">${getPieceSVG('w', 'r')}</div>
                <div class="rook-flash" id="rk-flash"></div>`;
            document.body.appendChild(ov);
            const $ = (id) => ov.querySelector('#' + id);
            const T = (fn, ms) => setTimeout(fn, ms);

            T(() => $('rk-streamer').classList.add('in'), 100);
            T(() => { $('rk-pawn').classList.add('show'); }, 900);
            T(() => { $('rk-small').classList.add('go'); sfx.play('sniper'); }, 1500);
            // sacrifice: rook reaches pawn and is captured
            T(() => {
                $('rk-small').classList.add('dead');
                $('rk-title').classList.add('show');
                sfx.play('capture');
            }, 3000);
            T(() => { ov.classList.add('shaking'); sfx.play('check'); }, 3600);
            // giant rook rises
            T(() => { $('rk-giant').classList.add('rise'); sfx.play('snap'); }, 4200);
            T(() => {
                $('rk-flash').classList.add('boom');
                sfx.play('gameover');
            }, 5900);
            T(() => { ov.classList.remove('shaking'); }, 6300);
            T(() => {
                ov.style.transition = 'opacity 0.6s';
                ov.style.opacity = '0';
            }, 6900);
            T(() => {
                ov.remove();
                rookAnimBusy = false;
                onDone();
            }, 7500);
        }

        // ===== I HATE CHESS — "Do you hate chess?" (the No button runs away) → photo → mated by five queens =====
        let hateBusy = false;
        const HATE_PHOTO = "data:image/jpeg;base64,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";

        function hateOverlay() {
            const ov = document.createElement('div');
            ov.className = 'hate-overlay';
            document.body.appendChild(ov);
            return ov;
        }

        function hateAsk(ov, onYes) {
            ov.innerHTML = `<div class="hate-card"><div class="hate-q">Do you hate chess?</div>
                <div class="hate-btns"><button type="button" class="hate-btn hate-yes" id="hate-yes">Yes</button>
                <button type="button" class="hate-btn hate-no" id="hate-no">No</button></div></div>`;
            const no = ov.querySelector('#hate-no');
            let asking = true, lastJump = 0;
            const dodge = (px, py) => {
                const now = performance.now();
                if (now - lastJump < 90) return;
                lastJump = now;
                const rect = no.getBoundingClientRect();
                if (!no.dataset.fixed) {
                    const ph = document.createElement('span');
                    ph.style.cssText = `display:inline-block;width:${rect.width}px;height:${rect.height}px;`;
                    no.parentNode.insertBefore(ph, no);
                    no.style.position = 'fixed';
                    no.style.left = rect.left + 'px';
                    no.style.top = rect.top + 'px';
                    no.dataset.fixed = '1';
                    void no.offsetWidth;
                }
                const W = window.innerWidth, H = window.innerHeight, bw = rect.width, bh = rect.height;
                const minD = Math.max(180, Math.min(W, H) * 0.35);
                let best = null, bestD = -1;
                for (let i = 0; i < 40; i++) {
                    const x = 12 + Math.random() * Math.max(1, W - bw - 24);
                    const y = 12 + Math.random() * Math.max(1, H - bh - 24);
                    const d = Math.hypot(x + bw / 2 - px, y + bh / 2 - py);
                    if (d > bestD) { bestD = d; best = { x, y }; }
                    if (d >= minD) break;
                }
                no.style.left = best.x + 'px';
                no.style.top = best.y + 'px';
            };
            const dodgeFromEvent = (e) => { if (!asking) return; e.preventDefault(); dodge(e.clientX ?? 0, e.clientY ?? 0); };
            ov.addEventListener('pointermove', (e) => {
                if (!asking) return;
                const r = no.getBoundingClientRect();
                if (Math.hypot(e.clientX - (r.left + r.width / 2), e.clientY - (r.top + r.height / 2)) < Math.max(r.width, r.height) * 1.5 + 40) dodge(e.clientX, e.clientY);
            });
            no.addEventListener('pointerdown', dodgeFromEvent);
            no.addEventListener('touchstart', dodgeFromEvent, { passive: false });
            no.addEventListener('mouseenter', dodgeFromEvent);
            no.addEventListener('click', (e) => { e.preventDefault(); e.stopPropagation(); const r = no.getBoundingClientRect(); dodge(r.left + r.width / 2, r.top + r.height / 2); });
            no.addEventListener('focus', () => { no.blur(); const r = no.getBoundingClientRect(); dodge(r.left + r.width / 2, r.top + r.height / 2); });
            ov.querySelector('#hate-yes').addEventListener('click', () => { asking = false; onYes(); });
        }

        function hateReveal(ov, done) {
            const T = (fn, ms) => setTimeout(fn, ms);
            ov.innerHTML = `<div class="hate-stage"><img class="hate-photo" alt="" src="${HATE_PHOTO}"><div class="hate-bubble" id="hate-bubble">I love chess</div></div>`;
            sfx.play('check');
            T(() => { ov.querySelector('#hate-bubble').classList.add('show'); sfx.play('snap'); }, 700);
            T(() => { ov.classList.add('shaking'); sfx.play('capture'); }, 1500);
            T(() => { ov.style.transition = 'opacity 0.6s'; ov.style.opacity = '0'; done(); }, 3300); // board appears as the overlay fades
            T(() => ov.remove(), 3900);
        }

        // Final mate: victim king on h8 (mirrored for White) mated by a diagonal line of five queens (a8-b7-c6-d5-e4).
        function fiveQueenLayout(victim) {
            const R = (r) => (victim === 'w' ? 7 - r : r);
            return { vk: [R(0), 7], ak: [R(7), 0], queens: [[0, 0], [1, 1], [2, 2], [3, 3], [4, 4]].map(([r, c]) => [R(r), c]) };
        }

        // Turn-based animation: five queens capture the opponent's pieces one at a time, the opponent moves in between,
        // then the queens line up one by one and the enemy king walks into the mate.
        async function hateSlide(victim, quiet) {
            const atk = victim === 'w' ? 'b' : 'w';
            const L = fiveQueenLayout(victim);
            const dir = victim === 'b' ? 1 : -1; // enemy pawns march toward the attacker
            const sleep = (ms) => new Promise(r => setTimeout(r, ms));
            const layer = document.createElement('div');
            layer.className = 'hate-anim-layer';
            if (getComputedStyle(boardWrapperEl).position === 'static') boardWrapperEl.style.position = 'relative';
            boardWrapperEl.appendChild(layer);
            chessboardEl.classList.add('hate-hide-pieces');
            stopClock();
            const place = (g, r, c, s = 1) => {
                g.r = r; g.c = c;
                const x = (flippedBoard ? 7 - c : c) * 100, y = (flippedBoard ? 7 - r : r) * 100;
                g.el.style.transform = `translate(${x}%, ${y}%) scale(${s})`;
            };
            const mk = (color, type, r, c, s = 1) => {
                const el = document.createElement('div');
                el.className = 'hate-ghost';
                el.innerHTML = `<div>${getPieceSVG(color, type)}</div>`;
                const g = { el, color, type, r, c, dead: false };
                place(g, r, c, s);
                layer.appendChild(el);
                return g;
            };
            const setType = (g, type) => { g.type = type; g.el.innerHTML = `<div>${getPieceSVG(g.color, type)}</div>`; };
            const move = (g, r, c, ms, s = 1) => { g.el.style.setProperty('--d', ms + 'ms'); place(g, r, c, s); };
            const promote = async (g) => { // pop into a queen
                if (g.type === 'q') return;
                setType(g, 'q'); move(g, g.r, g.c, 130, 1.3); sfx.play('snap');
                await sleep(150); move(g, g.r, g.c, 90, 1); await sleep(100);
            };
            try {
                const ghosts = [];
                for (let r = 0; r < 8; r++) for (let c = 0; c < 8; c++) {
                    const p = engine.board[r][c];
                    if (p) ghosts.push(mk(p.color, p.type, r, c));
                }
                const vK = ghosts.find(g => g.color === victim && g.type === 'k');
                const aK = ghosts.find(g => g.color === atk && g.type === 'k');
                const victims = ghosts.filter(g => g.color === victim && g.type !== 'k');
                const attackers = ghosts.filter(g => g.color === atk && g.type !== 'k');
                while (attackers.length < 5) { const g = mk(atk, 'q', aK ? aK.r : L.ak[0], aK ? aK.c : L.ak[1], 0.2); move(g, g.r, g.c, 200, 1); attackers.push(g); } // top up to five queens
                attackers.sort((a, b) => (b.type === 'q') - (a.type === 'q'));
                const queens = attackers.slice(0, 5), rest = attackers.slice(5);

                // enemy plays a (loose) move of its own between our captures
                const enemyMove = async (ms) => {
                    const cands = victims.filter(g => !g.dead).sort(() => Math.random() - 0.5);
                    for (const g of cands) {
                        const opts = [];
                        if (g.type === 'p') opts.push([g.r + dir, g.c]);
                        else if (g.type === 'n') [[1, 2], [2, 1], [-1, 2], [-2, 1], [1, -2], [2, -1], [-1, -2], [-2, -1]].forEach(([a, b]) => opts.push([g.r + a, g.c + b]));
                        else [[1, 0], [-1, 0], [0, 1], [0, -1], [1, 1], [1, -1], [-1, 1], [-1, -1]].forEach(([a, b]) => [1, 2].forEach(s => opts.push([g.r + a * s, g.c + b * s])));
                        const free = opts.filter(([r, c]) => r >= 0 && r < 8 && c >= 0 && c < 8 && !ghosts.some(o => !o.dead && o !== g && o.r === r && o.c === c));
                        if (free.length) {
                            const [r, c] = free[Math.floor(Math.random() * free.length)];
                            move(g, r, c, ms); sfx.play('move');
                            await sleep(ms + 40);
                            return;
                        }
                    }
                };
                const rank = (q, v) => { // prefer targets on a queen line, then the nearest
                    const dr = Math.abs(v.r - q.r), dc = Math.abs(v.c - q.c);
                    return ((dr === 0 || dc === 0 || dr === dc) ? 0 : 100) + Math.max(dr, dc);
                };

                const total = victims.length;
                const speed = Math.min(1, 6 / Math.max(1, total)); // lots of pieces -> quicker turns
                const capMs = Math.round(Math.max(130, 380 * speed)), enemyMs = Math.round(Math.max(110, 300 * speed));
                await sleep(550); // let the photo overlay finish fading

                for (let i = 0; i < total; i++) {
                    const q = queens[i % 5];
                    await promote(q);
                    const v = victims.filter(x => !x.dead).sort((a, b) => rank(q, a) - rank(q, b))[0];
                    move(q, v.r, v.c, capMs);
                    await sleep(capMs * 0.85);
                    v.dead = true;
                    v.el.style.setProperty('--d', '220ms'); v.el.style.opacity = '0'; place(v, v.r, v.c, 0.2);
                    sfx.play('capture');
                    await sleep(capMs * 0.2);
                    if (i < total - 1 && (total <= 8 || i % 2 === 0)) await enemyMove(enemyMs); // with lots of pieces the enemy replies every other turn
                }

                // queens take their final squares, one by one
                rest.forEach(g => { g.el.style.opacity = '0'; move(g, g.r, g.c, 300, 0.2); });
                for (let i = 0; i < 5; i++) {
                    await promote(queens[i]);
                    move(queens[i], L.queens[i][0], L.queens[i][1], 320);
                    sfx.play('move');
                    await sleep(200);
                }
                if (aK) move(aK, L.ak[0], L.ak[1], 250);
                await sleep(250);
                if (vK) { move(vK, L.vk[0], L.vk[1], 380); await sleep(380); sfx.play('check'); } // the enemy king walks into the mate
                await sleep(150);
            } finally {
                applyFiveQueenMate(victim, quiet);
                layer.remove();
                chessboardEl.classList.remove('hate-hide-pieces');
                hateBusy = false;
            }
        }

        // Clears the board down to the mated king, the winner's king and five queens.
        function applyFiveQueenMate(victim, quiet) {
            const atk = victim === 'w' ? 'b' : 'w';
            const L = fiveQueenLayout(victim);
            const B = Array.from({ length: 8 }, () => Array(8).fill(null));
            B[L.vk[0]][L.vk[1]] = { color: victim, type: 'k' };
            B[L.ak[0]][L.ak[1]] = { color: atk, type: 'k' };
            L.queens.forEach(([r, c]) => { B[r][c] = { color: atk, type: 'q' }; });
            engine.board = B;
            engine.turn = victim;
            engine.castling = { wK: false, wQ: false, bK: false, bQ: false };
            engine.enPassant = null;
            engine.halfmoveClock = 0;
            engine.forcedResult = null;
            engine.lastMove = null;
            selectedSquare = null;
            legalMovesForSelected = [];
            pendingPromotionMoves = null;
            promoModalEl.classList.add('hidden');
            clearTimeout(gameOverModalTimer);
            const HOLD_MS = 1500; // let the five-knight mate sit on the board before the end screen
            const run = () => { updateUI(HOLD_MS); scheduleGameOverModal(HOLD_MS); };
            if (quiet) {
                netApplying = true; // the other side already builds the same position; don't echo it back
                try { lastNetState = serializeNetState(); run(); } finally { netApplying = false; }
            } else run();
        }

        function isFiveQueenMate() {
            let queens = 0, others = 0;
            engine.board.forEach(row => row.forEach(p => { if (!p || p.type === 'k') return; if (p.type === 'q') queens++; else others++; }));
            return queens >= 5 && others === 0;
        }

        function hateOnNet(kind) {
            if (kind === 'ask') { // we are the one being asked
                if (hateBusy || gameMode !== 'online') return;
                hateBusy = true;
                clearTimeout(aiTimeoutId);
                if (sniperActive) toggleSniperMode(false);
                if (gauntletPlacingMode) setGauntletPlacingMode(false);
                const ov = hateOverlay();
                hateAsk(ov, () => {
                    if (netConnected()) { try { netConn.send({ t: 'hate-yes' }); } catch (e) {} }
                    hateReveal(ov, () => hateSlide(playerSide, true));
                });
            } else if (kind === 'yes' && hateBusy) { // the opponent said yes
                hateReveal(hateOverlay(), () => hateSlide(playerSide === 'w' ? 'b' : 'w', false));
            }
        }

        function triggerHateChess() {
            if (hateBusy || rookAnimBusy || pendingPromotionMoves) return;
            clearTimeout(aiTimeoutId);
            isAiThinking = false;
            if (sniperActive) toggleSniperMode(false);
            if (gauntletPlacingMode) setGauntletPlacingMode(false);
            setAdminPanelOpen(false);
            if (isGameOver) { showToast('The game is already over', 1800); return; }

            if (gameMode === 'online') {
                if (!netConnected()) { showToast('🌐 No opponent connected', 1800); return; }
                hateBusy = true;
                try { netConn.send({ t: 'hate' }); } catch (e) { hateBusy = false; return; }
                showToast('😤 Asking your opponent if they hate chess…', 4000);
                setTimeout(() => { hateBusy = false; }, 90000); // give up waiting if they never answer
                return;
            }
            const activator = gameMode === 'ai' ? playerSide : engine.turn;
            const victim = activator === 'w' ? 'b' : 'w';
            hateBusy = true;
            const ov = hateOverlay();
            hateAsk(ov, () => hateReveal(ov, () => hateSlide(victim, false)));
        }

        function triggerTheRook() {
            if (rookAnimBusy || pendingPromotionMoves) return;
            clearTimeout(aiTimeoutId);
            isAiThinking = false;
            if (sniperActive) toggleSniperMode(false);
            if (gauntletPlacingMode) setGauntletPlacingMode(false);
            setAdminPanelOpen(false);

            const winner = (gameMode === 'ai' || gameMode === 'online') ? playerSide : engine.turn;

            playRookOverlay(() => {
                clearTimeout(gameOverModalTimer);
                stopClock();
                if (gameMode === 'sandbox') {
                    fillRookModal(winner);
                    gameOverModalEl.classList.remove('hidden');
                } else {
                    engine.forcedResult = { state: 'gameover', reason: 'giant_rook', winner };
                    isGameOver = true;
                    pendingNetFx = { kind: 'rook' };
                    updateUI();
                    scheduleGameOverModal(200);
                }
            });
        }

        // ===== Jupiter: a UFO drops off a gunman who shoots the enemy king =====
        const JUP_UFO_SVG = `<svg viewBox="0 0 120 56" aria-hidden="true">
            <ellipse cx="60" cy="22" rx="24" ry="20" fill="#bae6fd" fill-opacity="0.85" stroke="#0369a1" stroke-width="2.5"/>
            <ellipse cx="52" cy="14" rx="7" ry="4" fill="#ffffff" fill-opacity="0.6"/>
            <ellipse cx="60" cy="34" rx="56" ry="14" fill="#94a3b8" stroke="#334155" stroke-width="3"/>
            <ellipse cx="60" cy="31" rx="46" ry="8" fill="#cbd5e1"/>
            <circle cx="22" cy="38" r="4" fill="#facc15"/><circle cx="42" cy="43" r="4" fill="#4ade80"/>
            <circle cx="60" cy="45" r="4" fill="#facc15"/><circle cx="78" cy="43" r="4" fill="#4ade80"/>
            <circle cx="98" cy="38" r="4" fill="#facc15"/>
        </svg>`;
        const JUP_MAN_SVG = `<svg viewBox="0 0 48 64" aria-hidden="true">
            <rect x="15" y="44" width="7" height="17" rx="2" fill="#1e293b"/><rect x="26" y="44" width="7" height="17" rx="2" fill="#1e293b"/>
            <rect x="13" y="59" width="10" height="4" rx="1.5" fill="#0f172a"/><rect x="25" y="59" width="10" height="4" rx="1.5" fill="#0f172a"/>
            <path d="M12 46 L13 26 C13 22 17 20 24 20 C31 20 35 22 35 26 L36 46 Z" fill="#334155" stroke="#0f172a" stroke-width="2" stroke-linejoin="round"/>
            <path d="M21 20 L24 34 L27 20 Z" fill="#f8fafc"/>
            <rect x="21" y="14" width="6" height="7" fill="#e8b890"/>
            <ellipse cx="24" cy="10" rx="9" ry="9.5" fill="#f1c9a5" stroke="#7c2d12" stroke-width="1.6"/>
            <path d="M14 8 C14 0 34 0 34 8 L34 6 C30 2 18 2 14 6 Z" fill="#7f1d1d" stroke="#450a0a" stroke-width="1.2"/>
            <path d="M33 5 L43 7 L33 9 Z" fill="#7f1d1d" stroke="#450a0a" stroke-width="1"/>
            <rect x="15" y="8" width="18" height="5" rx="1.5" fill="#0f172a"/>
            <path d="M20 17.5 Q24 20 28 17.5" fill="none" stroke="#7c2d12" stroke-width="1.6" stroke-linecap="round"/>
            <g class="arm-down">
                <rect x="6" y="24" width="7" height="20" rx="3" fill="#334155" stroke="#0f172a" stroke-width="1.5"/>
                <rect x="35" y="24" width="7" height="20" rx="3" fill="#334155" stroke="#0f172a" stroke-width="1.5"/>
            </g>
            <g class="arm-up">
                <rect x="6" y="24" width="7" height="20" rx="3" fill="#334155" stroke="#0f172a" stroke-width="1.5"/>
                <rect x="34" y="24" width="14" height="6" rx="3" fill="#334155" stroke="#0f172a" stroke-width="1.5"/>
                <rect x="44" y="21" width="3" height="6" rx="1" fill="#f1c9a5"/>
                <rect x="41" y="18" width="12" height="4.5" rx="1" fill="#111827" stroke="#000" stroke-width="1"/>
                <rect x="41" y="20" width="4" height="8" rx="1" fill="#111827"/>
            </g>
        </svg>`;

        // Plays the whole scene. onHit() runs at the moment the shot lands, done() when everything has left.
        // The scene is staged in the middle of the board (big and readable) and the shot crosses the board to the king.
        function playJupiterSequence(kr, kc, shooterColor, cb) {
            const token = nukeToken;
            const rect = boardWrapperEl.getBoundingClientRect();
            const sq = rect.width / 8;
            const kp = getSquareCenterPx(kr, kc);
            // Staged next to the king (on the side with room, a few rows toward the middle of the board)
            const side = kp.x > rect.width / 2 ? -1 : 1;
            const cx = Math.min(rect.width - sq * 1.1, Math.max(sq * 1.1, kp.x + side * sq * 2.4));
            const ufoW = sq * 3.1;
            const ufoH = ufoW * 56 / 120;
            const manW = sq * 1.45;
            const manH = manW * 64 / 48;
            const towardMiddle = kp.y < rect.height / 2 ? 1 : -1;
            const feetY = Math.min(rect.height - sq * 0.15, Math.max(manH + ufoH + sq * 0.9, kp.y + towardMiddle * sq * 3.0 + sq * 0.4));
            const ufoY = feetY - manH - ufoH * 0.5 - sq * 0.25;
            const flip = kp.x < cx;
            const dir = flip ? -1 : 1;

            const layer = document.createElement('div');
            layer.className = 'jup-layer';
            boardWrapperEl.appendChild(layer);
            const alive = () => {
                if (token !== nukeToken) { layer.remove(); return false; }
                return true;
            };
            const at = (ms, fn) => setTimeout(() => { if (alive()) fn(); }, ms);

            const ufo = document.createElement('div');
            ufo.className = 'jup-ufo';
            ufo.style.width = `${ufoW}px`;
            ufo.style.left = `${cx - sq * 4}px`;
            ufo.style.top = `${-ufoH}px`;
            ufo.innerHTML = JUP_UFO_SVG;
            layer.appendChild(ufo);

            const beamTop = ufoY + ufoH * 0.4;
            const beam = document.createElement('div');
            beam.className = 'jup-beam';
            beam.style.left = `${cx}px`;
            beam.style.top = `${beamTop}px`;
            beam.style.width = `${sq * 2.2}px`;
            beam.style.height = `${Math.max(10, feetY - beamTop + sq * 0.1)}px`;
            layer.appendChild(beam);

            const man = document.createElement('div');
            man.className = 'jup-man';
            man.style.left = `${cx}px`;
            man.style.width = `${manW}px`;
            man.style.top = `${ufoY + manH * 0.3}px`;
            man.innerHTML = JUP_MAN_SVG;
            if (flip) man.querySelector('svg').style.transform = 'scaleX(-1)';
            layer.appendChild(man);

            sfx.play('launch');
            requestAnimationFrame(() => requestAnimationFrame(() => {
                ufo.style.left = `${cx}px`;
                ufo.style.top = `${ufoY}px`;
            }));

            at(1400, () => { beam.classList.add('on'); sfx.play('snap'); });
            at(1800, () => { man.style.opacity = '1'; man.style.top = `${feetY}px`; });
            at(2600, () => {
                const b = document.createElement('div');
                b.className = 'jup-bubble';
                b.textContent = 'The Keys wanted it';
                b.style.left = `${cx}px`;
                b.style.top = `${feetY - manH - 4}px`;
                layer.appendChild(b);
                setTimeout(() => b.remove(), 1800);
            });
            at(3700, () => { beam.classList.remove('on'); man.classList.add('armed'); });
            at(4300, () => {
                // gun tip in the figure's drawing: about (53, 22) of a 48x64 box centred on x=24
                const gx = cx + dir * ((53 - 24) / 48) * manW;
                const gy = feetY - manH + (22.5 / 64) * manH;
                const flash = document.createElement('div');
                flash.className = 'jup-muzzle';
                flash.style.left = `${gx}px`;
                flash.style.top = `${gy}px`;
                layer.appendChild(flash);
                setTimeout(() => flash.remove(), 320);
                man.classList.remove('recoil');
                void man.offsetWidth;
                man.classList.add('recoil');
                const tr = document.createElement('div');
                tr.className = 'jup-tracer';
                const dx = kp.x - gx, dy = kp.y - gy;
                tr.style.left = `${gx}px`;
                tr.style.top = `${gy}px`;
                tr.style.width = `${Math.hypot(dx, dy)}px`;
                tr.style.transform = `rotate(${Math.atan2(dy, dx)}rad)`;
                layer.appendChild(tr);
                setTimeout(() => tr.remove(), 450);
                sfx.play('sniper');
                setTimeout(() => { if (alive() && cb.onHit) cb.onHit(); }, 140);
            });
            at(5600, () => {
                man.style.transition = 'opacity 0.5s ease';
                man.style.opacity = '0';
                ufo.style.top = `${-ufoH}px`;
                ufo.style.left = `${cx + sq * 4}px`;
            });
            at(7000, () => {
                layer.remove();
                if (cb.done) cb.done();
            });
        }

        function triggerJupiter() {
            if (nukeBusy || rookAnimBusy || pendingPromotionMoves) return;
            const shooter = (gameMode === 'ai' || gameMode === 'online') ? playerSide : engine.turn;
            const victim = shooter === 'w' ? 'b' : 'w';
            const king = engine.findKing(victim);
            if (!king) {
                showToast('🛸 Jupiter found no enemy king to shoot', 2200);
                return;
            }
            clearTimeout(aiTimeoutId);
            isAiThinking = false;
            if (sniperActive) toggleSniperMode(false);
            if (gauntletPlacingMode) setGauntletPlacingMode(false);
            setAdminPanelOpen(false);
            selectedSquare = null;
            legalMovesForSelected = [];
            renderBoard();

            nukeBusy = true;
            playJupiterSequence(king.r, king.c, shooter, {
                onHit: () => {
                    engine.setPieceAt(king.r, king.c, null);
                    engine.captured[shooter].push({ color: victim, type: 'k' });
                    engine.lastMove = { from: { r: king.r, c: king.c }, to: { r: king.r, c: king.c } };
                    spawnSniperBurst(king.r, king.c, '#ef4444', 44);
                    sfx.play('capture');
                    startFxLoop();
                    renderBoard();
                },
                done: () => {
                    nukeBusy = false;
                    pendingNetFx = { kind: 'jupiter', r: king.r, c: king.c, color: shooter };
                    updateUI(300);
                }
            });
        }

        // Render Board
        function renderBoard() {
            chessboardEl.innerHTML = '';

            const status = engine.getGameStatus();
            const wKingPos = engine.findKing('w');
            const bKingPos = engine.findKing('b');
            const wInCheck = wKingPos && engine.isInCheck('w');
            const bInCheck = bKingPos && engine.isInCheck('b');

            const castleDestKeys = new Set();
            const castleRookKeys = new Set();
            for (const m of legalMovesForSelected) {
                if (m.castle) {
                    castleDestKeys.add(`${m.to.r},${m.to.c}`);
                    if (m.rookTo) {
                        castleRookKeys.add(`${m.rookTo.r},${m.rookTo.c}`);
                    }
                }
            }

            for (let dispR = 0; dispR < 8; dispR++) {
                for (let dispC = 0; dispC < 8; dispC++) {
                    const r = flippedBoard ? 7 - dispR : dispR;
                    const c = flippedBoard ? 7 - dispC : dispC;

                    const sqEl = document.createElement('div');
                    const isLight = (r + c) % 2 === 0;
                    sqEl.className = `square ${isLight ? 'light' : 'dark'}`;
                    sqEl.dataset.r = r;
                    sqEl.dataset.c = c;

                    if (engine.lastMove && ((engine.lastMove.from.r === r && engine.lastMove.from.c === c) || (engine.lastMove.to.r === r && engine.lastMove.to.c === c))) {
                        sqEl.classList.add('last-move');
                    }

                    if (selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                        sqEl.classList.add('selected');
                    }

                    if ((wInCheck && wKingPos.r === r && wKingPos.c === c) || (bInCheck && bKingPos.r === r && bKingPos.c === c)) {
                        sqEl.classList.add('in-check');
                    }

                    if (castleRookKeys.has(`${r},${c}`)) {
                        sqEl.classList.add('castle-rook-target');
                    }

                    if (dispC === 0) {
                        const rankLabel = document.createElement('span');
                        rankLabel.className = 'coord-label coord-rank';
                        rankLabel.textContent = String(8 - r);
                        sqEl.appendChild(rankLabel);
                    }
                    if (dispR === 7) {
                        const fileLabel = document.createElement('span');
                        fileLabel.className = 'coord-label coord-file';
                        fileLabel.textContent = FILES[c];
                        sqEl.appendChild(fileLabel);
                    }

                    if (bulletCraters.some(cr => cr.r === r && cr.c === c)) {
                        const crater = document.createElement('div');
                        crater.className = 'bullet-crater';
                        sqEl.appendChild(crater);
                    }

                    const piece = engine.board[r][c];
                    if (piece) {
                        const pieceEl = document.createElement('div');
                        pieceEl.className = `piece${piece.type === 'g' ? ' gauntlet-piece' : piece.type === 'j' ? ' gojo-piece' : piece.type === 't' ? ' tycoon-piece' : piece.type === 'x' ? ' bomber-piece' : ''}`;
                        pieceEl.innerHTML = getPieceSVG(piece.color, piece.type);
                        sqEl.appendChild(pieceEl);
                    }

                    const matchingMoves = legalMovesForSelected.filter(m => m.to.r === r && m.to.c === c);
                    if (matchingMoves.length > 0 && gameMode !== 'sandbox') {
                        const castleMove = matchingMoves.find(m => m.castle);
                        if (castleMove) {
                            const ring = document.createElement('div');
                            ring.className = 'castle-ring';
                            sqEl.appendChild(ring);

                            const badge = document.createElement('span');
                            badge.className = 'castle-badge';
                            badge.textContent = castleMove.castle === 'K' ? 'O-O' : 'O-O-O';
                            sqEl.appendChild(badge);
                        } else if (piece) {
                            const capRing = document.createElement('div');
                            capRing.className = 'capture-ring';
                            sqEl.appendChild(capRing);
                        } else {
                            const dot = document.createElement('div');
                            dot.className = 'move-dot';
                            sqEl.appendChild(dot);
                        }
                    }

                    sqEl.addEventListener('click', () => handleSquareClick(r, c));
                    chessboardEl.appendChild(sqEl);
                }
            }

            if (status.state === 'playing') {
                gameOverModalEl.classList.add('hidden');
            }
        }

        // Sandbox Palette Renderer with clear White/Black SVG pieces & color badges
        function renderSandboxPalette() {
            const paletteEl = document.getElementById('sandbox-palette');
            paletteEl.innerHTML = '';

            const items = [
                { key: 'w-k', color: 'w', type: 'k', label: 'White King' },
                { key: 'w-q', color: 'w', type: 'q', label: 'White Queen' },
                { key: 'w-r', color: 'w', type: 'r', label: 'White Rook' },
                { key: 'w-b', color: 'w', type: 'b', label: 'White Bishop' },
                { key: 'w-n', color: 'w', type: 'n', label: 'White Knight' },
                { key: 'w-p', color: 'w', type: 'p', label: 'White Pawn' },
                { key: 'w-g', color: 'w', type: 'g', label: 'White Gauntlet' },
                { key: 'w-j', color: 'w', type: 'j', label: 'White Gojo' },
                { key: 'w-t', color: 'w', type: 't', label: 'White Tycoon' },
                { key: 'w-x', color: 'w', type: 'x', label: 'White Bomber' },
                { key: 'erase', kind: 'erase', label: 'Erase Piece' },
                { key: 'b-k', color: 'b', type: 'k', label: 'Black King' },
                { key: 'b-q', color: 'b', type: 'q', label: 'Black Queen' },
                { key: 'b-r', color: 'b', type: 'r', label: 'Black Rook' },
                { key: 'b-b', color: 'b', type: 'b', label: 'Black Bishop' },
                { key: 'b-n', color: 'b', type: 'n', label: 'Black Knight' },
                { key: 'b-p', color: 'b', type: 'p', label: 'Black Pawn' },
                { key: 'b-g', color: 'b', type: 'g', label: 'Black Gauntlet' },
                { key: 'b-j', color: 'b', type: 'j', label: 'Black Gojo' },
                { key: 'b-t', color: 'b', type: 't', label: 'Black Tycoon' },
                { key: 'b-x', color: 'b', type: 'x', label: 'Black Bomber' }
            ];

            for (const item of items) {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.title = item.label;

                const isSelected =
                    (item.kind === 'erase' && sandboxSelectedTool?.kind === 'erase') ||
                    (item.color && sandboxSelectedTool?.kind === 'piece' && sandboxSelectedTool.color === item.color && sandboxSelectedTool.type === item.type);

                if (item.kind === 'erase') {
                    btn.className = `relative h-9 rounded-md flex items-center justify-center text-sm font-bold transition-all border ${
                        isSelected
                            ? 'bg-rose-500/35 border-rose-400 text-rose-100 ring-2 ring-rose-400 scale-105'
                            : 'bg-rose-950/60 hover:bg-rose-900/70 border-rose-500/45 text-rose-300'
                    }`;
                    btn.textContent = '✕';
                } else {
                    const isWhite = item.color === 'w';
                    btn.className = `relative h-9 rounded-md flex items-center justify-center p-0.5 transition-all border ${
                        isSelected
                            ? 'bg-amber-400/30 border-amber-300 ring-2 ring-amber-300 scale-105'
                            : isWhite
                            ? 'bg-slate-600/80 hover:bg-slate-500/80 border-slate-400/50'
                            : 'bg-slate-800/95 hover:bg-slate-700/95 border-slate-600/70'
                    }`;
                    const badge = isWhite
                        ? `<span class="absolute top-0.5 right-0.5 text-[8px] leading-none font-extrabold px-1 py-0.5 rounded bg-slate-100 text-slate-950 shadow">W</span>`
                        : `<span class="absolute top-0.5 right-0.5 text-[8px] leading-none font-extrabold px-1 py-0.5 rounded bg-slate-950 text-amber-300 border border-slate-600 shadow">B</span>`;
                    btn.innerHTML = `<div class="w-6 h-6 pointer-events-none drop-shadow">${getPieceSVG(item.color, item.type)}</div>${badge}`;
                }

                btn.addEventListener('click', () => {
                    if (isSelected) {
                        sandboxSelectedTool = null;
                    } else if (item.kind === 'erase') {
                        sandboxSelectedTool = { kind: 'erase' };
                    } else {
                        sandboxSelectedTool = { kind: 'piece', color: item.color, type: item.type };
                    }
                    renderSandboxPalette();
                });

                paletteEl.appendChild(btn);
            }
        }

        // Promotion Modal
        function promptPromotion(moves) {
            pendingPromotionMoves = moves;
            promoChoicesEl.innerHTML = '';
            const promoOrder = ['q', 'r', 'b', 'n'];
            const color = engine.turn;

            for (const promoType of promoOrder) {
                const moveObj = moves.find(m => m.promotion === promoType);
                if (!moveObj) continue;

                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = 'p-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 flex items-center justify-center h-14 transition-colors';
                btn.innerHTML = `<div class="w-10 h-10">${getPieceSVG(color, promoType)}</div>`;
                btn.addEventListener('click', () => {
                    promoModalEl.classList.add('hidden');
                    pendingPromotionMoves = null;
                    finalizeMove(moveObj);
                });
                promoChoicesEl.appendChild(btn);
            }

            promoModalEl.classList.remove('hidden');
        }

        function finalizeMove(move) {
            const res = engine.makeMove(move);
            if (!res) return;

            selectedSquare = null;
            legalMovesForSelected = [];

            // Killing a Bomber sets it off: the capturing piece and everything around the square die too
            if (res.captured && res.captured.type === 'x') {
                detonateBomb(move.to.r, move.to.c, res.captured.color);
                const st = engine.getGameStatus();
                if (st.state === 'gameover') {
                    updateUI(1600);
                    return;
                }
                updateUI();
                if (gameMode === 'ai' && engine.turn !== playerSide && !isGameOver) {
                    scheduleAiTurn();
                }
                return;
            }

            if (res.isCheckmate) {
                sfx.play('gameover');
                updateUI(750);
                scheduleGameOverModal(750);
                return;
            } else if (res.givesCheck) {
                sfx.play('check');
            } else if (res.captured) {
                sfx.play('capture');
            } else {
                sfx.play('move');
            }

            updateUI();

            const status = engine.getGameStatus();
            if (status.state === 'gameover') {
                sfx.play('gameover');
                scheduleGameOverModal(750);
                return;
            }

            if (gameMode === 'ai' && engine.turn !== playerSide && !isGameOver) {
                scheduleAiTurn();
            }
        }

        // Square Click Handler
        function handleSquareClick(r, c) {
            if (nukeBusy) return;
            // Hidden admin trigger: click g4 five times in quick succession
            if (r === 4 && c === 6) {
                secretClickCount++;
                clearTimeout(secretClickTimer);
                secretClickTimer = setTimeout(() => { secretClickCount = 0; }, 1600);
                if (secretClickCount >= 5) {
                    secretClickCount = 0;
                    openAdminLogin();
                    return;
                }
            } else {
                secretClickCount = 0;
            }

            if (pendingPromotionMoves) return;

            if (gameMode === 'online' && !netConnected()) {
                showToast('🌐 Create or join a room to play online', 1800);
                return;
            }

            if (gauntletPlacingMode) {
                engine.spawnGauntletPiece(gauntletSpawnColor, { r, c }, spawnPieceType);
                setGauntletPlacingMode(false);
                clearTimeout(gameOverModalTimer);
                isGameOver = false;
                gameOverModalEl.classList.add('hidden');
                selectedSquare = null;
                legalMovesForSelected = [];
                sandboxSelectedTool = null;
                if (gameMode === 'sandbox') renderSandboxPalette();

                sfx.play('check');
                updateUI();

                const sideLabel = gauntletSpawnColor === 'w' ? 'White' : 'Black';
                const sqLabel = FILES[c] + (8 - r);
                showToast(`${spawnInfo(spawnPieceType).emoji} ${sideLabel} ${spawnInfo(spawnPieceType).name} spawned on ${sqLabel}! Click it twice to ${spawnInfo(spawnPieceType).power}.`, 3400);
                return;
            }

            if (sniperActive) {
                fireSniperAtSquare(r, c);
                return;
            }

            const clickedPiece = engine.board[r][c];

            if (gameMode === 'sandbox') {
                if (sandboxSelectedTool) {
                    if (sandboxSelectedTool.kind === 'erase') {
                        engine.setPieceAt(r, c, null);
                        sfx.play('capture');
                    } else if (sandboxSelectedTool.kind === 'piece') {
                        engine.setPieceAt(r, c, { color: sandboxSelectedTool.color, type: sandboxSelectedTool.type });
                        sfx.play(sandboxSelectedTool.type === 'g' ? 'snap' : 'move');
                    }
                    selectedSquare = null;
                    legalMovesForSelected = [];
                    updateUI();
                    return;
                }

                if (clickedPiece && (clickedPiece.type === 'g' || clickedPiece.type === 'j' || clickedPiece.type === 't' || clickedPiece.type === 'x') &&
                    selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                    selectedSquare = null;
                    legalMovesForSelected = [];
                    if (clickedPiece.type === 'g') triggerGauntletSnap(r, c);
                    else if (clickedPiece.type === 't') triggerTycoonNuke(r, c);
                    else if (clickedPiece.type === 'x') triggerBomberDetonate(r, c);
                    else triggerHollowPurple(r, c);
                    return;
                }

                if (selectedSquare) {
                    if (selectedSquare.r === r && selectedSquare.c === c) {
                        selectedSquare = null;
                        legalMovesForSelected = [];
                        renderBoard();
                        return;
                    }
                    const movingPiece = engine.board[selectedSquare.r][selectedSquare.c];
                    if (movingPiece) {
                        const targetExisting = engine.board[r][c];
                        engine.setPieceAt(r, c, movingPiece);
                        engine.setPieceAt(selectedSquare.r, selectedSquare.c, null);
                        engine.lastMove = { from: { r: selectedSquare.r, c: selectedSquare.c }, to: { r, c } };
                        selectedSquare = null;
                        legalMovesForSelected = [];
                        sfx.play(targetExisting ? 'capture' : 'move');
                        if (targetExisting && targetExisting.type === 'x') detonateBomb(r, c, targetExisting.color);
                        updateUI();
                        return;
                    }
                }

                if (clickedPiece) {
                    selectedSquare = { r, c };
                    legalMovesForSelected = [];
                    renderBoard();
                } else {
                    selectedSquare = null;
                    legalMovesForSelected = [];
                    renderBoard();
                }
                return;
            }

            if (moveEverythingActive) {
                handleMoveEverythingClick(r, c);
                return;
            }

            if (isGameOver || isAiThinking) return;
            if ((gameMode === 'ai' || gameMode === 'online') && engine.turn !== playerSide) return;

            // Admin figures: first click selects (they move like a queen), second click on the same square activates the power
            if (clickedPiece && (clickedPiece.type === 'g' || clickedPiece.type === 'j' || clickedPiece.type === 't' || clickedPiece.type === 'x') && clickedPiece.color === engine.turn &&
                selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                selectedSquare = null;
                legalMovesForSelected = [];
                if (clickedPiece.type === 'g') triggerGauntletSnap(r, c);
                else if (clickedPiece.type === 't') triggerTycoonNuke(r, c);
                else if (clickedPiece.type === 'x') triggerBomberDetonate(r, c);
                else triggerHollowPurple(r, c);
                return;
            }

            if (selectedSquare) {
                const matching = legalMovesForSelected.filter(m => m.to.r === r && m.to.c === c);
                if (matching.length > 0) {
                    if (matching[0].promotion) {
                        promptPromotion(matching);
                    } else {
                        finalizeMove(matching[0]);
                    }
                    return;
                }
            }

            if (clickedPiece && clickedPiece.color === engine.turn) {
                selectedSquare = { r, c };
                legalMovesForSelected = engine.getLegalMovesForSquare(r, c);
                renderBoard();
                if (clickedPiece.type === 'g') showToast('🧤 Click the Gauntlet again to Snap — or move it like a queen', 2200);
                if (clickedPiece.type === 'j') showToast('🟣 Click Gojo again for Hollow Purple — or move him like a queen', 2200);
                if (clickedPiece.type === 't') showToast('☢️ Click the Tycoon again to NUKE — or move him like a queen', 2200);
                if (clickedPiece.type === 'x') showToast('💣 Click the Bomber again to DETONATE — or move it like a queen', 2200);
            } else {
                selectedSquare = null;
                legalMovesForSelected = [];
                renderBoard();
            }
        }

        // AI Turn Scheduling
        function scheduleAiTurn() {
            clearTimeout(aiTimeoutId);
            if (gameMode !== 'ai' || isGameOver || engine.turn === playerSide) return;

            isAiThinking = true;
            updateUI();

            aiTimeoutId = setTimeout(() => {
                isAiThinking = false;
                if (gameMode !== 'ai' || isGameOver || engine.turn === playerSide) {
                    updateUI();
                    return;
                }
                const ai = new ChessAI(aiDifficulty);
                const best = ai.chooseBestMove(engine);
                if (best) {
                    finalizeMove(best);
                } else {
                    updateUI();
                }
            }, 260);
        }

        // UI & History Updates
        function updatePlayerBars() {
            const topColor = flippedBoard ? 'w' : 'b';
            const bottomColor = flippedBoard ? 'b' : 'w';

            const topNameEl = document.getElementById('top-name');
            const bottomNameEl = document.getElementById('bottom-name');
            const topAvatarEl = document.getElementById('top-avatar');
            const bottomAvatarEl = document.getElementById('bottom-avatar');
            const topThinkingEl = document.getElementById('top-thinking');

            const sideLabel = (c) => (c === 'w' ? 'White' : 'Black');

            if (gameMode === 'ai') {
                const diffLabels = { 1: 'Easy', 2: 'Medium', 3: 'Hard' };
                if (playerSide === 'w') {
                    topNameEl.textContent = `Stockfish Lite (${diffLabels[aiDifficulty]})`;
                    bottomNameEl.textContent = 'You (White)';
                } else {
                    topNameEl.textContent = `Stockfish Lite (${diffLabels[aiDifficulty]})`;
                    bottomNameEl.textContent = 'You (Black)';
                }
            } else if (gameMode === 'online') {
                topNameEl.textContent = netConnected() ? `Opponent (${sideLabel(topColor)})` : 'Waiting for opponent…';
                bottomNameEl.textContent = `You (${sideLabel(bottomColor)})`;
            } else if (gameMode === 'sandbox') {
                topNameEl.textContent = `${sideLabel(topColor)} (Sandbox)`;
                bottomNameEl.textContent = `${sideLabel(bottomColor)} (Sandbox)`;
            } else {
                topNameEl.textContent = `${sideLabel(topColor)} Player`;
                bottomNameEl.textContent = `${sideLabel(bottomColor)} Player`;
            }

            topAvatarEl.textContent = topColor === 'w' ? '♔' : '♚';
            bottomAvatarEl.textContent = bottomColor === 'w' ? '♔' : '♚';

            topThinkingEl.classList.toggle('hidden', !(isAiThinking && engine.turn === topColor));

            const renderCap = (takerColor) => {
                const list = engine.captured[takerColor] || [];
                return list.map(p => PIECE_SYMBOLS[p.color]?.[p.type] || '').join('');
            };

            document.getElementById('top-captured').textContent = renderCap(bottomColor);
            document.getElementById('bottom-captured').textContent = renderCap(topColor);

            const sumVal = (c) => (engine.captured[c] || []).reduce((acc, p) => acc + (PIECE_VALUES[p.type] || 0), 0);
            const diff = Math.round((sumVal('w') - sumVal('b')) / 100);
            const topAdvEl = document.getElementById('top-advantage');
            const bottomAdvEl = document.getElementById('bottom-advantage');
            topAdvEl.textContent = '';
            bottomAdvEl.textContent = '';

            if (diff > 0) {
                if (bottomColor === 'w') bottomAdvEl.textContent = `+${diff}`;
                else topAdvEl.textContent = `+${diff}`;
            } else if (diff < 0) {
                const absDiff = Math.abs(diff);
                if (bottomColor === 'b') bottomAdvEl.textContent = `+${absDiff}`;
                else topAdvEl.textContent = `+${absDiff}`;
            }

            updateClockUI();
        }

        function updateMoveHistoryUI() {
            if (engine.history.length === 0) {
                moveHistoryEl.innerHTML = '<div class="text-slate-500 text-center py-8 italic font-sans">No moves yet. Make your first move!</div>';
                return;
            }

            const pairs = [];
            for (let i = 0; i < engine.history.length; i += 2) {
                pairs.push({
                    num: Math.floor(i / 2) + 1,
                    w: engine.history[i]?.san || '',
                    b: engine.history[i + 1]?.san || ''
                });
            }

            moveHistoryEl.innerHTML = pairs
                .map(
                    p => `<div class="grid grid-cols-[2.4rem_1fr_1fr] items-center px-2 py-1 rounded hover:bg-slate-800/70">
                        <span class="text-slate-500">${p.num}.</span>
                        <span class="text-slate-100 font-medium">${p.w}</span>
                        <span class="text-slate-300 font-medium">${p.b}</span>
                    </div>`
                )
                .join('');
            moveHistoryEl.scrollTop = moveHistoryEl.scrollHeight;
        }

        function updateUI(gameOverDelayMs = 750) {
            netMaybeSync();
            renderBoard();
            updatePlayerBars();
            updateMoveHistoryUI();

            document.getElementById('btn-undo').disabled = engine.history.length === 0 || isAiThinking;
            moveCounterEl.textContent = `Move ${engine.fullmoveNumber}`;

            if (gameMode === 'sandbox' || document.getElementById('select-mode').value === 'sandbox') {
                clearTimeout(gameOverModalTimer);
                isGameOver = false;
                gameOverModalEl.classList.add('hidden');
                statusTextEl.textContent = 'Sandbox Mode — Free Play';
                turnDotEl.className = 'w-2.5 h-2.5 rounded-full bg-purple-400 shadow-[0_0_8px_rgba(192,132,252,0.8)]';
                return;
            }

            const status = engine.getGameStatus();
            if (status.state === 'gameover') {
                statusTextEl.textContent = 'Game Over';
                turnDotEl.className = 'w-2.5 h-2.5 rounded-full bg-rose-500';
                scheduleGameOverModal(gameOverDelayMs);
                return;
            }

            const turnName = engine.turn === 'w' ? 'White' : 'Black';
            if (status.inCheck) {
                statusTextEl.textContent = `${turnName} to move — Check!`;
                turnDotEl.className = 'w-2.5 h-2.5 rounded-full bg-rose-500 shadow-[0_0_8px_rgba(239,68,68,0.9)]';
            } else {
                statusTextEl.textContent = `${turnName} to move`;
                turnDotEl.className = 'w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-[0_0_8px_rgba(52,211,153,0.8)]';
            }
        }

        // ===== Online play (PeerJS, peer-to-peer) =====
        function netConnected() {
            return !!(netConn && netConn.open);
        }

        function netSetStatus(text) {
            const el = document.getElementById('online-status');
            if (el) el.textContent = text;
        }

        function serializeNetState() {
            return JSON.stringify({
                board: engine.board,
                turn: engine.turn,
                castling: engine.castling,
                enPassant: engine.enPassant,
                halfmoveClock: engine.halfmoveClock,
                fullmoveNumber: engine.fullmoveNumber,
                history: engine.history,
                captured: engine.captured,
                lastMove: engine.lastMove,
                forcedResult: engine.forcedResult || null,
                craters: bulletCraters
            });
        }

        function loadNetState(str) {
            const d = JSON.parse(str);
            engine.board = d.board;
            engine.turn = d.turn;
            engine.castling = d.castling;
            engine.enPassant = d.enPassant;
            engine.halfmoveClock = d.halfmoveClock;
            engine.fullmoveNumber = d.fullmoveNumber;
            engine.history = d.history;
            engine.captured = d.captured;
            engine.lastMove = d.lastMove;
            engine.forcedResult = d.forcedResult || null;
            bulletCraters = d.craters || [];
        }

        // Called from updateUI(): any change to the game is sent to the opponent automatically.
        function netMaybeSync() {
            if (gameMode !== 'online' || !netConnected() || netApplying) return;
            const str = serializeNetState();
            if (str === lastNetState) {
                pendingNetFx = null;
                pendingBombFx = null;
                return;
            }
            lastNetState = str;
            try {
                netConn.send({ t: 'state', s: str, fx: pendingNetFx, bomb: pendingBombFx, clk: { w: clocks.w, b: clocks.b }, init: clockSecondsInitial });
            } catch (err) {
                netSetStatus('Failed to send move — connection lost?');
            }
            pendingNetFx = null;
            pendingBombFx = null;
        }

        function applyNetState(str, meta) {
            netApplying = true;
            try {
                clearTimeout(gameOverModalTimer);
                loadNetState(str);
                selectedSquare = null;
                legalMovesForSelected = [];
                pendingPromotionMoves = null;
                promoModalEl.classList.add('hidden');
                isGameOver = false;
                gameOverModalEl.classList.add('hidden');
                lastNetState = serializeNetState();
                if (meta && typeof meta.init === 'number') {
                    clockSecondsInitial = meta.init;
                    if (meta.clk && isFinite(meta.clk.w) && isFinite(meta.clk.b)) {
                        clocks = { w: Number(meta.clk.w), b: Number(meta.clk.b) };
                    }
                }
                const st = engine.getGameStatus();
                if (st.state === 'gameover') {
                    stopClock();
                    sfx.play('gameover');
                } else {
                    sfx.play('move');
                    if (clockSecondsInitial > 0) startClock(); else stopClock();
                }
                updateUI(meta && meta.fx && meta.fx.kind === 'nuke' ? 3000 : (isFiveQueenMate() ? 1500 : undefined));
            } finally {
                netApplying = false;
            }
        }

        function playSnapVisual(done) {
            sfx.play('snap');
            const shock = document.createElement('div');
            shock.className = 'snap-shockwave-overlay';
            boardWrapperEl.appendChild(shock);
            setTimeout(() => shock.remove(), 900);
            const rect = boardWrapperEl.getBoundingClientRect();
            const callout = document.createElement('div');
            callout.className = 'snap-callout';
            callout.textContent = '🧤 SNAP!';
            callout.style.left = `${rect.width * 0.5}px`;
            callout.style.top = `${rect.height * 0.45}px`;
            boardWrapperEl.appendChild(callout);
            setTimeout(() => callout.remove(), 1850);
            setTimeout(done, 900);
        }

        function netPump() {
            if (netBusy || netQueue.length === 0) return;
            netBusy = true;
            const m = netQueue.shift();
            const finishState = () => {
                applyNetState(m.s, m);
                netBusy = false;
                netPump();
            };
            // Bomber explosions play over the old board, then the new state lands
            const finish = () => {
                if (m.bomb && m.bomb.centers && m.bomb.centers.length) {
                    playBombFx(m.bomb.centers, (m.bomb.victims || []).map(v => ({ r: v.r, c: v.c })));
                    setTimeout(finishState, 950);
                } else {
                    finishState();
                }
            };
            const fx = m.fx;
            if (fx && fx.kind === 'hollow') triggerHollowPurple(fx.r, fx.c, { fxOnly: true, color: fx.color, done: finish });
            else if (fx && fx.kind === 'snap') playSnapVisual(finish);
            else if (fx && fx.kind === 'nuke') {
                nukeBusy = true;
                runNukeSequence(fx.r, fx.c, fx.color || (engine.board[fx.r]?.[fx.c]?.color) || 'w', (pt, enemies) => {
                    nukeExplosion(pt, enemies.length);
                    spawnNukeDebris(enemies);
                    startFxLoop();
                    setTimeout(() => { nukeBusy = false; finish(); }, 700);
                });
            }
            else if (fx && fx.kind === 'jupiter') {
                nukeBusy = true;
                playJupiterSequence(fx.r, fx.c, fx.color || 'w', {
                    onHit: () => { spawnSniperBurst(fx.r, fx.c, '#ef4444', 44); startFxLoop(); },
                    done: () => { nukeBusy = false; finish(); }
                });
            }
            else if (fx && fx.kind === 'rook' && !rookAnimBusy) playRookOverlay(finish);
            else finish();
        }

        function chatAdd(kind, text) {
            const box = document.getElementById('chat-messages');
            if (!box) return;
            if (!box.dataset.started) {
                box.innerHTML = '';
                box.dataset.started = '1';
            }
            const row = document.createElement('div');
            row.className = 'chat-msg';
            if (kind === 'sys') {
                row.className += ' text-center text-[11px] italic text-slate-500';
                row.textContent = text;
            } else {
                const who = document.createElement('span');
                const theirSide = onlineSide === 'w' ? 'Black' : 'White';
                who.className = kind === 'me' ? 'font-semibold text-emerald-400' : 'font-semibold text-amber-300';
                who.textContent = (kind === 'me' ? 'You' : theirSide) + ': ';
                const body = document.createElement('span');
                body.className = 'text-slate-200';
                body.textContent = text;
                row.appendChild(who);
                row.appendChild(body);
            }
            box.appendChild(row);
            while (box.children.length > 200) box.removeChild(box.firstChild);
            box.scrollTop = box.scrollHeight;
        }

        function chatReset() {
            const box = document.getElementById('chat-messages');
            if (!box) return;
            delete box.dataset.started;
            box.innerHTML = '<div class="text-slate-500 text-center py-4 italic">Messages with your opponent appear here.</div>';
        }

        function chatSyncState() {
            const el = document.getElementById('chat-state');
            if (!el) return;
            el.textContent = netConnected() ? 'Connected' : 'Not connected';
            el.className = netConnected() ? 'text-[11px] text-emerald-400' : 'text-[11px] text-slate-500';
        }

        function chatSend() {
            const input = document.getElementById('chat-input');
            const text = input.value.replace(/[\u0000-\u001f\u007f]/g, ' ').trim().slice(0, 200);
            if (!text) return;
            if (!netConnected()) {
                chatAdd('sys', 'Not connected — message not sent.');
                return;
            }
            try {
                netConn.send({ t: 'chat', text });
                chatAdd('me', text);
                input.value = '';
            } catch (err) {
                chatAdd('sys', 'Failed to send message.');
            }
        }

        function netHandleData(m) {
            if (m && m.t === 'hate') { hateOnNet('ask'); return; }
            if (m && m.t === 'hate-yes') { hateOnNet('yes'); return; }
            if (m && m.t === 'chat' && typeof m.text === 'string') {
                const clean = m.text.replace(/[\u0000-\u001f\u007f]/g, ' ').trim().slice(0, 200);
                if (clean) {
                    chatAdd('them', clean);
                    sfx.play('move');
                }
                return;
            }
            if (!m || m.t !== 'state' || typeof m.s !== 'string') return;
            netQueue.push(m);
            netPump();
        }

        function netTeardown() {
            try { if (netConn) netConn.close(); } catch (e) {}
            try { if (netPeer) netPeer.destroy(); } catch (e) {}
            netConn = null;
            netPeer = null;
            netRole = null;
            netShowCode(null);
            netQueue = [];
            netBusy = false;
            lastNetState = '';
            netSetStatus('Not connected');
            chatReset();
            chatSyncState();
        }

        // Shows (or hides) the copyable room code box
        function netShowCode(code) {
            const row = document.getElementById('online-code-row');
            if (!row) return;
            document.getElementById('online-code-value').textContent = code || '';
            row.classList.toggle('hidden', !code);
        }

        function netCopyCode() {
            const code = (document.getElementById('online-code-value').textContent || '').trim();
            if (!code) return;
            const btn = document.getElementById('btn-online-copy');
            const done = () => {
                btn.textContent = '✓ Copied';
                showToast('📋 Room code copied', 1600);
                setTimeout(() => { btn.textContent = '📋 Copy'; }, 1600);
            };
            const fallback = () => {
                const ta = document.createElement('textarea');
                ta.value = code;
                ta.style.position = 'fixed';
                ta.style.opacity = '0';
                document.body.appendChild(ta);
                ta.select();
                let ok = false;
                try { ok = document.execCommand('copy'); } catch (e) {}
                ta.remove();
                if (ok) done(); else showToast('Select the code and copy it manually (Ctrl+C)', 2600);
            };
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(code).then(done, fallback);
            } else {
                fallback();
            }
        }

        function netRandomCode() {
            const chars = 'ABCDEFGHJKMNPQRSTUVWXYZ23456789';
            let out = '';
            for (let i = 0; i < 5; i++) out += chars[Math.floor(Math.random() * chars.length)];
            return out;
        }

        // STUN + TURN relays: without a relay, connections fail whenever either player is behind a strict
        // router / mobile network / school or work Wi-Fi. (openrelay is a free public relay; swap in your own TURN
        // credentials here if you ever need something more reliable.)
        const NET_PEER_OPTS = {
            debug: 0,
            config: {
                iceCandidatePoolSize: 4,
                iceServers: [
                    { urls: 'stun:stun.l.google.com:19302' },
                    { urls: 'stun:stun1.l.google.com:19302' },
                    { urls: 'stun:global.stun.twilio.com:3478' },
                    { urls: 'turn:openrelay.metered.ca:80', username: 'openrelayproject', credential: 'openrelayproject' },
                    { urls: 'turn:openrelay.metered.ca:443', username: 'openrelayproject', credential: 'openrelayproject' },
                    { urls: 'turns:openrelay.metered.ca:443?transport=tcp', username: 'openrelayproject', credential: 'openrelayproject' }
                ]
            }
        };

        function netSetupConn(c) {
            netConn = c;
            c.on('open', () => {
                if (c._abandoned) return;
                playerSide = onlineSide;
                flippedBoard = playerSide === 'b';
                netShowCode(null);
                netSetStatus(`Connected — you are ${playerSide === 'w' ? 'White' : 'Black'}`);
                showToast('🌐 Opponent connected!', 2000);
                chatAdd('sys', 'Opponent connected.');
                chatSyncState();
                if (netRole === 'host') {
                    startNewGame(); // fresh game, sent to the guest automatically
                } else {
                    updateUI();
                }
            });
            c.on('data', netHandleData);
            c.on('close', () => {
                if (c._abandoned) return;
                if (netConn === c) {
                    netConn = null;
                    netSetStatus('Opponent disconnected.');
                    chatAdd('sys', 'Opponent disconnected.');
                    chatSyncState();
                    updateUI();
                }
            });
            c.on('iceStateChanged', (s) => {
                if (c._abandoned) return;
                if (s === 'failed' && !c.open) netSetStatus('Connection failed — the network blocked the link. Retrying…');
            });
            c.on('error', (err) => {
                if (c._abandoned) return;
                netSetStatus(`Connection error${err && err.type ? ': ' + err.type : ''}.`);
            });
        }

        function netCreateRoom() {
            if (typeof Peer === 'undefined') {
                netSetStatus('PeerJS could not be loaded (blocked network or offline?).');
                return;
            }
            netTeardown();
            netRole = 'host';
            onlineSide = 'w';
            let reconnects = 0;
            const tryCreate = (attempt) => {
                const code = netRandomCode();
                const peer = new Peer('gmchess-' + code, NET_PEER_OPTS);
                netPeer = peer;
                const showCode = () => {
                    if (netPeer !== peer || netConnected()) return;
                    netSetStatus(`Room code: ${code} — share it with your opponent and wait…`);
                    netShowCode(code);
                };
                peer.on('open', () => {
                    reconnects = 0;
                    showCode();
                    updateUI();
                });
                peer.on('connection', (c) => {
                    if (netConn && netConn.open) {
                        c.on('open', () => c.close());
                        return;
                    }
                    netSetupConn(c);
                });
                // The signalling connection drops after a while on some networks: win it back so the code keeps working
                peer.on('disconnected', () => {
                    if (netPeer !== peer || peer.destroyed) return;
                    if (reconnects++ < 20) {
                        setTimeout(() => { try { if (netPeer === peer && !peer.destroyed) peer.reconnect(); } catch (e) {} }, 1500);
                    }
                });
                peer.on('error', (err) => {
                    if (netPeer !== peer) return;
                    if (err.type === 'unavailable-id' && attempt < 8) {
                        try { peer.destroy(); } catch (e) {}
                        tryCreate(attempt + 1);
                    } else if (['network', 'server-error', 'socket-error', 'socket-closed'].includes(err.type) && reconnects++ < 20) {
                        netSetStatus('Reconnecting to the room server…');
                        setTimeout(() => { try { if (netPeer === peer && !peer.destroyed) peer.reconnect(); } catch (e) {} }, 2000);
                    } else {
                        netSetStatus(`Connection error: ${err.type}`);
                    }
                });
            };
            tryCreate(0);
        }

        function netJoinRoom(rawCode) {
            const code = (rawCode || '').trim().toUpperCase();
            if (!code) {
                netSetStatus('Enter the room code first.');
                return;
            }
            if (typeof Peer === 'undefined') {
                netSetStatus('PeerJS could not be loaded (blocked network or offline?).');
                return;
            }
            netTeardown();
            netRole = 'guest';
            onlineSide = 'b';
            const MAX_TRIES = 4;
            let attempt = 0;
            const start = () => {
                attempt++;
                netSetStatus(attempt > 1 ? `Connecting… (try ${attempt}/${MAX_TRIES})` : 'Connecting…');
                const peer = new Peer(undefined, NET_PEER_OPTS);
                netPeer = peer;
                let settled = false;
                let conn = null;
                const retry = (msg, maxTries = MAX_TRIES) => {
                    if (settled || netPeer !== peer) return;
                    settled = true;
                    if (conn) { conn._abandoned = true; try { conn.close(); } catch (e) {} }
                    try { peer.destroy(); } catch (e) {}
                    if (attempt < maxTries) {
                        setTimeout(() => { if (netRole === 'guest') start(); }, 1200);
                    } else {
                        netConn = null;
                        netSetStatus(msg);
                    }
                };
                peer.on('open', () => {
                    conn = peer.connect('gmchess-' + code, { reliable: true });
                    netSetupConn(conn);
                    conn.on('open', () => { settled = true; });
                    setTimeout(() => {
                        if (netPeer === peer && !settled && !netConnected()) {
                            retry('Could not reach that room — check the code and try again.');
                        }
                    }, 10000);
                });
                peer.on('error', (err) => {
                    if (netPeer !== peer || settled) return;
                    if (err.type === 'peer-unavailable') retry('Room not found — check the code.', 2);
                    else retry(`Connection error: ${err.type}`);
                });
                peer.on('disconnected', () => {
                    if (netPeer === peer && !settled && !netConnected()) retry('Lost the connection to the room server.');
                });
            };
            start();
        }

        // Mode & Game Lifecycle
        function syncModeControlsUI() {
            const modeVal = document.getElementById('select-mode').value;
            document.getElementById('ai-difficulty-group').classList.toggle('hidden', modeVal !== 'ai');
            document.getElementById('player-side-group').classList.toggle('hidden', modeVal !== 'ai');
            document.getElementById('sandbox-tools').classList.toggle('hidden', modeVal !== 'sandbox');
            document.getElementById('online-panel').classList.toggle('hidden', modeVal !== 'online');
            document.getElementById('chat-panel').classList.toggle('hidden', modeVal !== 'online');
            if (modeVal !== 'online' && (netPeer || netConn)) netTeardown();
            if (modeVal === 'sandbox') {
                gameMode = 'sandbox';
                clearTimeout(gameOverModalTimer);
                isGameOver = false;
                gameOverModalEl.classList.add('hidden');
                renderSandboxPalette();
                updateUI();
            }
        }

        function startNewGame() {
            nukeToken++;
            nukeBusy = false;
            clearTimeout(aiTimeoutId);
            clearTimeout(gameOverModalTimer);
            stopClock();

            gameMode = document.getElementById('select-mode').value;
            aiDifficulty = parseInt(document.getElementById('select-difficulty').value, 10) || 2;
            playerSide = document.getElementById('select-side').value || 'w';
            clockSecondsInitial = parseInt(document.getElementById('select-clock').value, 10) || 0;
            if (gameMode === 'online') {
                playerSide = onlineSide;
            }

            clocks = {
                w: clockSecondsInitial > 0 ? clockSecondsInitial : 600,
                b: clockSecondsInitial > 0 ? clockSecondsInitial : 600
            };

            engine.reset();
            selectedSquare = null;
            legalMovesForSelected = [];
            pendingPromotionMoves = null;
            sandboxSelectedTool = null;
            bulletCraters = [];
            isGameOver = false;
            isAiThinking = false;
            flippedBoard = (gameMode === 'ai' || gameMode === 'online') && playerSide === 'b';

            promoModalEl.classList.add('hidden');
            gameOverModalEl.classList.add('hidden');

            if (gameMode === 'sandbox') {
                renderSandboxPalette();
            }

            resizeFxCanvas();
            updateUI();
            startClock();

            if (gameMode === 'ai' && engine.turn !== playerSide) {
                scheduleAiTurn();
            }
        }

        // Corner Buttons: Sniper (bottom-left) & Gauntlet (bottom-right)
        function syncCornerGauntletButtonUI() {
            const unequipBtn = document.getElementById('btn-unequip-gauntlet');
            const IDLE_G = 'btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-purple-950/90 border border-amber-400/65 text-amber-200 font-semibold text-xs flex items-center justify-center gap-1';
            const ACTIVE_G = 'btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-amber-400 to-purple-500 border border-amber-200 text-slate-950 font-bold text-xs flex items-center justify-center gap-1 ring-2 ring-amber-300';
            const IDLE_J = 'btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-indigo-950/90 border border-violet-400/65 text-violet-200 font-semibold text-xs flex items-center justify-center gap-1';
            const ACTIVE_J = 'btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-sky-400 to-fuchsia-500 border border-violet-200 text-slate-950 font-bold text-xs flex items-center justify-center gap-1 ring-2 ring-violet-300';
            const on = (type, color) => gauntletPlacingMode && spawnPieceType === type && gauntletSpawnColor === color;

            document.getElementById('btn-gauntlet-w').className = on('g', 'w') ? ACTIVE_G : IDLE_G;
            document.getElementById('btn-gauntlet-b').className = on('g', 'b') ? ACTIVE_G : IDLE_G;
            document.getElementById('btn-gojo-w').className = on('j', 'w') ? ACTIVE_J : IDLE_J;
            document.getElementById('btn-gojo-b').className = on('j', 'b') ? ACTIVE_J : IDLE_J;
            const IDLE_T = 'btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-orange-950/90 border border-orange-400/65 text-orange-200 font-semibold text-xs flex items-center justify-center gap-1';
            const ACTIVE_T = 'btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-orange-400 to-red-500 border border-orange-200 text-slate-950 font-bold text-xs flex items-center justify-center gap-1 ring-2 ring-orange-300';
            document.getElementById('btn-tycoon-w').className = on('t', 'w') ? ACTIVE_T : IDLE_T;
            document.getElementById('btn-tycoon-b').className = on('t', 'b') ? ACTIVE_T : IDLE_T;
            const IDLE_X = 'btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-red-950/90 border border-red-400/65 text-red-200 font-semibold text-xs flex items-center justify-center gap-1';
            const ACTIVE_X = 'btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-red-500 to-yellow-400 border border-red-200 text-slate-950 font-bold text-xs flex items-center justify-center gap-1 ring-2 ring-red-300';
            document.getElementById('btn-bomber-w').className = on('x', 'w') ? ACTIVE_X : IDLE_X;
            document.getElementById('btn-bomber-b').className = on('x', 'b') ? ACTIVE_X : IDLE_X;
            unequipBtn.classList.toggle('hidden', !gauntletPlacingMode);
            unequipBtn.classList.toggle('flex', gauntletPlacingMode);
        }

        function setGauntletSpawnColor(color) {
            gauntletSpawnColor = color;
            syncCornerGauntletButtonUI();
            if (gauntletPlacingMode) {
                const sideName = color === 'w' ? 'White' : 'Black';
                gauntletHudTextEl.textContent = `CLICK ANY SQUARE TO SPAWN ${sideName.toUpperCase()} ${spawnInfo(spawnPieceType).name.toUpperCase()} • [ESC] CANCEL`;
            }
        }

        function setGauntletPlacingMode(active) {
            gauntletPlacingMode = active;

            if (active) {
                if (sniperActive) toggleSniperMode(false);
                selectedSquare = null;
                legalMovesForSelected = [];
                renderBoard();

                const sideName = gauntletSpawnColor === 'w' ? 'White' : 'Black';
                gauntletHudTextEl.textContent = `CLICK ANY SQUARE TO SPAWN ${sideName.toUpperCase()} ${spawnInfo(spawnPieceType).name.toUpperCase()} • [ESC] CANCEL`;
                gauntletHudEl.classList.remove('hidden');
                boardWrapperEl.classList.add('gauntlet-placing');
                showToast(`${spawnInfo(spawnPieceType).emoji} ${sideName} ${spawnInfo(spawnPieceType).name} equipped — click any square to spawn or click Unequip`, 3400);
            } else {
                gauntletHudEl.classList.add('hidden');
                boardWrapperEl.classList.remove('gauntlet-placing');
            }
            syncCornerGauntletButtonUI();
        }

        function toggleSniperMode(forceState = null) {
            if (!sniperUnlocked) return;
            sniperActive = forceState !== null ? forceState : !sniperActive;

            const btnCornerSniper = document.getElementById('btn-corner-sniper');
            const sniperLabelEl = document.getElementById('btn-corner-sniper-label');
            const SNIPER_IDLE = 'w-full btn-game px-3 py-2 rounded-xl bg-slate-950 hover:bg-rose-950/90 border border-rose-500/55 text-rose-200 font-semibold text-xs flex items-center justify-center gap-1.5';
            const SNIPER_ON = 'w-full btn-game px-3 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 border border-rose-300 text-white font-bold text-xs flex items-center justify-center gap-1.5 ring-2 ring-rose-400';
            if (sniperActive) {
                if (gauntletPlacingMode) setGauntletPlacingMode(false);
                if (moveEverythingActive) setMoveEverything(false);
                selectedSquare = null;
                legalMovesForSelected = [];
                renderBoard();
                boardWrapperEl.classList.add('sniper-active');
                sniperHudEl.classList.remove('hidden');
                btnCornerSniper.className = SNIPER_ON;
                sniperLabelEl.textContent = 'Unequip Sniper';
            } else {
                boardWrapperEl.classList.remove('sniper-active');
                sniperHudEl.classList.add('hidden');
                sniperScopeEl.classList.add('hidden');
                btnCornerSniper.className = SNIPER_IDLE;
                sniperLabelEl.textContent = 'Equip Sniper';
            }
        }

        // Admin Panel
        // ===== Move Everything (admin): move any piece to any square, capture anything =====
        const MOVEALL_IDLE = 'w-full btn-game px-2 py-2 rounded-xl bg-slate-950 hover:bg-sky-950/90 border border-sky-400/65 text-sky-200 font-semibold text-xs flex items-center justify-center gap-1.5';
        const MOVEALL_ON = 'w-full btn-game px-2 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 border border-sky-200 text-white font-bold text-xs flex items-center justify-center gap-1.5 ring-2 ring-sky-300';

        function setMoveEverything(active) {
            moveEverythingActive = !!active;
            if (moveEverythingActive) {
                if (gauntletPlacingMode) setGauntletPlacingMode(false);
                if (sniperActive) toggleSniperMode(false);
            }
            selectedSquare = null;
            legalMovesForSelected = [];
            document.getElementById('btn-move-everything').className = moveEverythingActive ? MOVEALL_ON : MOVEALL_IDLE;
            document.getElementById('btn-move-everything-label').textContent = moveEverythingActive ? 'Move Everything: ON' : 'Move Everything: OFF';
            renderBoard();
            showToast(moveEverythingActive
                ? '✋ Move Everything ON — click any piece, then any square. Click the piece again to deselect.'
                : '✋ Move Everything OFF — normal rules again', 2600);
        }

        function handleMoveEverythingClick(r, c) {
            if (isAiThinking || nukeBusy) return;
            const clicked = engine.board[r][c];

            // Clicking the selected piece again: special pieces fire their power, others just deselect
            if (selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                selectedSquare = null;
                legalMovesForSelected = [];
                if (clicked && clicked.type === 'g') triggerGauntletSnap(r, c);
                else if (clicked && clicked.type === 't') triggerTycoonNuke(r, c);
                else if (clicked && clicked.type === 'j') triggerHollowPurple(r, c);
                else if (clicked && clicked.type === 'x') triggerBomberDetonate(r, c);
                else renderBoard();
                return;
            }

            if (selectedSquare) {
                const from = { r: selectedSquare.r, c: selectedSquare.c };
                const moving = engine.board[from.r][from.c];
                if (moving) {
                    const target = engine.board[r][c];
                    if (target && target.type !== 'g') {
                        engine.captured[moving.color].push({ color: target.color, type: target.type });
                    }
                    engine.setPieceAt(r, c, moving);
                    engine.setPieceAt(from.r, from.c, null);
                    engine.lastMove = { from, to: { r, c } };

                    // Keep castling rights honest: anything touching a king/rook home square voids them
                    const voidRights = (sr, sc) => {
                        if (sr === 7 && sc === 4) { engine.castling.wK = false; engine.castling.wQ = false; }
                        if (sr === 0 && sc === 4) { engine.castling.bK = false; engine.castling.bQ = false; }
                        if (sr === 7 && sc === 7) engine.castling.wK = false;
                        if (sr === 7 && sc === 0) engine.castling.wQ = false;
                        if (sr === 0 && sc === 7) engine.castling.bK = false;
                        if (sr === 0 && sc === 0) engine.castling.bQ = false;
                    };
                    voidRights(from.r, from.c);
                    voidRights(r, c);
                    engine.enPassant = null;
                    engine.halfmoveClock = 0;
                    // Hand the turn to the other side of the piece that just moved, like a normal move
                    // (moving your own piece lets the bot answer; moving an enemy piece costs you no turn)
                    engine.turn = moving.color === 'w' ? 'b' : 'w';

                    clearTimeout(gameOverModalTimer);
                    isGameOver = false;
                    gameOverModalEl.classList.add('hidden');
                    selectedSquare = null;
                    legalMovesForSelected = [];
                    sfx.play(target ? 'capture' : 'move');
                    if (target && target.type === 'x') detonateBomb(r, c, target.color);
                    updateUI();

                    const st = engine.getGameStatus();
                    if (st.state === 'gameover') {
                        sfx.play('gameover');
                        scheduleGameOverModal(750);
                        return;
                    }
                    if (gameMode === 'ai' && engine.turn !== playerSide && !isGameOver) {
                        scheduleAiTurn();
                    }
                    return;
                }
            }

            selectedSquare = clicked ? { r, c } : null;
            legalMovesForSelected = [];
            renderBoard();
            if (clicked && (clicked.type === 'g' || clicked.type === 'j' || clicked.type === 't' || clicked.type === 'x')) {
                showToast('Click this piece again for its power — or click any square to move it', 2200);
            }
        }

        function setAdminPanelOpen(open) {
            adminPanelOpen = open;
            document.getElementById('admin-panel').classList.toggle('hidden', !open);
        }

        // Admin access: hidden trigger (5 clicks on g4) + password
        // To change the password, run cyrb53('your-new-password').toString(16) and paste the result below.
        const ADMIN_PASSWORD_HASH = '1d450f761cee3e';
        function cyrb53(str, seed = 0) {
            let h1 = 0xdeadbeef ^ seed, h2 = 0x41c6ce57 ^ seed;
            for (let i = 0, ch; i < str.length; i++) {
                ch = str.charCodeAt(i);
                h1 = Math.imul(h1 ^ ch, 2654435761);
                h2 = Math.imul(h2 ^ ch, 1597334677);
            }
            h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
            h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
            return 4294967296 * (2097151 & h2) + (h1 >>> 0);
        }

        const adminLoginEl = document.getElementById('admin-login');
        const adminPasswordEl = document.getElementById('admin-password');
        const adminLoginErrorEl = document.getElementById('admin-login-error');
        let adminAuthed = false;

        function openAdminLogin() {
            if (adminAuthed) {
                setAdminPanelOpen(true);
                return;
            }
            if (adminPanelOpen || !adminLoginEl.classList.contains('hidden')) return;
            adminPasswordEl.value = '';
            adminLoginErrorEl.classList.add('hidden');
            adminLoginEl.classList.remove('hidden');
            setTimeout(() => adminPasswordEl.focus(), 30);
        }

        function closeAdminLogin() {
            adminLoginEl.classList.add('hidden');
            adminPasswordEl.value = '';
        }

        function submitAdminLogin() {
            if (cyrb53(adminPasswordEl.value).toString(16) === ADMIN_PASSWORD_HASH) {
                closeAdminLogin();
                adminAuthed = true;
                sniperUnlocked = true;
                const toggleBtn = document.getElementById('btn-admin-toggle');
                toggleBtn.classList.remove('hidden');
                toggleBtn.classList.add('flex');
                setAdminPanelOpen(true);
            } else {
                adminLoginErrorEl.classList.remove('hidden');
                adminPasswordEl.select();
            }
        }

        // Event Listeners
        document.getElementById('select-mode').addEventListener('change', () => {
            syncModeControlsUI();
            // Apply the newly selected mode immediately (previously gameMode stayed 'ai' until New Game was pressed)
            startNewGame();
        });

        document.getElementById('btn-new-game').addEventListener('click', () => {
            startNewGame();
            showToast('New game started');
        });

        document.getElementById('btn-play-again').addEventListener('click', () => {
            startNewGame();
        });

        document.getElementById('btn-review-board').addEventListener('click', () => {
            gameOverModalEl.classList.add('hidden');
        });

        document.getElementById('btn-flip').addEventListener('click', () => {
            flippedBoard = !flippedBoard;
            renderBoard();
            updatePlayerBars();
        });

        document.getElementById('btn-undo').addEventListener('click', () => {
            if (isAiThinking || nukeBusy) return;
            clearTimeout(gameOverModalTimer);
            isGameOver = false;
            gameOverModalEl.classList.add('hidden');

            if (gameMode === 'ai' && engine.history.length >= 2 && engine.turn === playerSide) {
                engine.undo();
                engine.undo();
            } else {
                engine.undo();
            }
            selectedSquare = null;
            legalMovesForSelected = [];
            updateUI();
            startClock();
        });

        document.getElementById('btn-sound').addEventListener('click', () => {
            sfx.enabled = !sfx.enabled;
            document.getElementById('sound-icon').textContent = sfx.enabled ? '🔊' : '🔇';
            showToast(sfx.enabled ? 'Sound enabled' : 'Sound muted', 1400);
        });

        document.getElementById('btn-copy-pgn').addEventListener('click', () => {
            const pairs = [];
            for (let i = 0; i < engine.history.length; i += 2) {
                const num = Math.floor(i / 2) + 1;
                const w = engine.history[i]?.san || '';
                const b = engine.history[i + 1]?.san || '';
                pairs.push(`${num}. ${w}${b ? ' ' + b : ''}`);
            }
            const pgnText = pairs.join(' ') || '*';

            const ta = document.createElement('textarea');
            ta.value = pgnText;
            document.body.appendChild(ta);
            ta.select();
            try {
                document.execCommand('copy');
                showToast('Move list copied to clipboard!');
            } catch (e) {
                showToast('Unable to copy move list');
            }
            document.body.removeChild(ta);
        });

        document.getElementById('btn-sandbox-clear').addEventListener('click', () => {
            clearTimeout(gameOverModalTimer);
            isGameOver = false;
            gameOverModalEl.classList.add('hidden');
            engine.clearBoard();
            selectedSquare = null;
            legalMovesForSelected = [];
            bulletCraters = [];
            updateUI();
            showToast('Board cleared', 1600);
        });

        document.getElementById('btn-sandbox-reset').addEventListener('click', () => {
            clearTimeout(gameOverModalTimer);
            isGameOver = false;
            gameOverModalEl.classList.add('hidden');
            engine.reset();
            selectedSquare = null;
            legalMovesForSelected = [];
            bulletCraters = [];
            updateUI();
            showToast('Board reset to starting position', 1800);
        });

        document.getElementById('btn-castle-wK').addEventListener('click', () => {
            engine.executeSandboxCastle('w', 'K');
            sfx.play('move');
            updateUI();
        });
        document.getElementById('btn-castle-wQ').addEventListener('click', () => {
            engine.executeSandboxCastle('w', 'Q');
            sfx.play('move');
            updateUI();
        });
        document.getElementById('btn-castle-bK').addEventListener('click', () => {
            engine.executeSandboxCastle('b', 'K');
            sfx.play('move');
            updateUI();
        });
        document.getElementById('btn-castle-bQ').addEventListener('click', () => {
            engine.executeSandboxCastle('b', 'Q');
            sfx.play('move');
            updateUI();
        });

        function equipSpawnPiece(type, color) {
            if (isAiThinking || pendingPromotionMoves) return;
            if (gauntletPlacingMode && spawnPieceType === type && gauntletSpawnColor === color) {
                setGauntletPlacingMode(false);
                return;
            }
            spawnPieceType = type;
            setGauntletSpawnColor(color);
            if (!gauntletPlacingMode) setGauntletPlacingMode(true);
            showToast(`${spawnInfo(type).emoji} ${color === 'w' ? 'White' : 'Black'} ${spawnInfo(type).name} selected — click any square to spawn`, 2400);
        }
        document.getElementById('btn-gauntlet-w').addEventListener('click', () => equipSpawnPiece('g', 'w'));
        document.getElementById('btn-gauntlet-b').addEventListener('click', () => equipSpawnPiece('g', 'b'));
        document.getElementById('btn-gojo-w').addEventListener('click', () => equipSpawnPiece('j', 'w'));
        document.getElementById('btn-gojo-b').addEventListener('click', () => equipSpawnPiece('j', 'b'));
        document.getElementById('btn-tycoon-w').addEventListener('click', () => equipSpawnPiece('t', 'w'));
        document.getElementById('btn-tycoon-b').addEventListener('click', () => equipSpawnPiece('t', 'b'));
        document.getElementById('btn-bomber-w').addEventListener('click', () => equipSpawnPiece('x', 'w'));
        document.getElementById('btn-bomber-b').addEventListener('click', () => equipSpawnPiece('x', 'b'));
        document.getElementById('btn-the-rook').addEventListener('click', triggerTheRook);
        document.getElementById('btn-jupiter').addEventListener('click', triggerJupiter);
        document.getElementById('btn-i-hate-chess').addEventListener('click', triggerHateChess);
        document.getElementById('btn-online-create').addEventListener('click', netCreateRoom);
        document.getElementById('btn-online-copy').addEventListener('click', netCopyCode);
        document.getElementById('btn-online-join').addEventListener('click', () => netJoinRoom(document.getElementById('input-online-code').value));
        document.getElementById('input-online-code').addEventListener('keydown', (e) => {
            if (e.key === 'Enter') netJoinRoom(e.target.value);
        });
        document.getElementById('btn-chat-send').addEventListener('click', chatSend);
        document.getElementById('chat-input').addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                chatSend();
            }
        });
        document.getElementById('btn-online-leave').addEventListener('click', () => {
            netTeardown();
            updateUI();
        });
        document.getElementById('btn-admin-toggle').addEventListener('click', () => setAdminPanelOpen(!adminPanelOpen));
        document.getElementById('btn-admin-close').addEventListener('click', () => setAdminPanelOpen(false));
        document.getElementById('btn-admin-login-submit').addEventListener('click', submitAdminLogin);
        document.getElementById('btn-admin-login-cancel').addEventListener('click', closeAdminLogin);
        adminPasswordEl.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') submitAdminLogin();
            if (e.key === 'Escape') closeAdminLogin();
        });

        document.getElementById('btn-unequip-gauntlet').addEventListener('click', () => {
            setGauntletPlacingMode(false);
            showToast('🧤 Gauntlet unequipped', 1800);
        });

        document.getElementById('btn-cancel-gauntlet').addEventListener('click', () => {
            setGauntletPlacingMode(false);
            showToast('🧤 Gauntlet unequipped', 1800);
        });

        document.getElementById('btn-move-everything').addEventListener('click', () => setMoveEverything(!moveEverythingActive));

        document.getElementById('btn-corner-sniper').addEventListener('click', () => {
            if (gauntletPlacingMode) setGauntletPlacingMode(false);
            if (!sniperUnlocked) {
                sniperUnlocked = true;
            }
            toggleSniperMode();
        });

        boardWrapperEl.addEventListener('mousemove', (e) => {
            if (!sniperActive) return;
            const rect = boardWrapperEl.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const y = e.clientY - rect.top;
            sniperScopeEl.classList.remove('hidden');
            sniperScopeEl.style.left = `${x}px`;
            sniperScopeEl.style.top = `${y}px`;

            const colDisp = Math.min(7, Math.max(0, Math.floor((x / rect.width) * 8)));
            const rowDisp = Math.min(7, Math.max(0, Math.floor((y / rect.height) * 8)));
            const r = flippedBoard ? 7 - rowDisp : rowDisp;
            const c = flippedBoard ? 7 - colDisp : colDisp;
            const p = engine.board[r]?.[c];

            if (p) {
                sniperTargetTagEl.classList.remove('hidden');
                sniperTargetTagEl.textContent = `${p.color === 'w' ? 'W' : 'B'} ${p.type.toUpperCase()} @ ${FILES[c]}${8 - r}`;
                sniperScopeEl.classList.toggle('friendly-target', p.color === playerSide);
            } else {
                sniperTargetTagEl.classList.add('hidden');
                sniperScopeEl.classList.remove('friendly-target');
            }
        });

        boardWrapperEl.addEventListener('mouseleave', () => {
            if (sniperActive) {
                sniperScopeEl.classList.add('hidden');
            }
        });

        document.addEventListener('keydown', (e) => {
            if (e.target && (e.target.tagName === 'INPUT' || e.target.tagName === 'SELECT' || e.target.tagName === 'TEXTAREA')) {
                return;
            }

            if (e.key === 'Escape') {
                if (gauntletPlacingMode) {
                    setGauntletPlacingMode(false);
                    return;
                }
                if (sniperActive) {
                    toggleSniperMode(false);
                    return;
                }
                if (adminPanelOpen) {
                    setAdminPanelOpen(false);
                    return;
                }
            }

            // Admin tool shortcuts only work while the admin panel is open
            if (adminPanelOpen && !e.ctrlKey && !e.metaKey && !e.altKey) {
                const k = e.key.toLowerCase();
                if (k === 'm') {
                    setMoveEverything(!moveEverythingActive);
                    return;
                }
                if (k === 's') {
                    if (!sniperUnlocked) sniperUnlocked = true;
                    toggleSniperMode();
                    return;
                }
                if (k === 'g') {
                    spawnPieceType = 'g';
                    setGauntletPlacingMode(!gauntletPlacingMode);
                    return;
                }
                if (k === 'w') {
                    spawnPieceType = 'g';
                    setGauntletSpawnColor('w');
                    if (!gauntletPlacingMode) setGauntletPlacingMode(true);
                    showToast('🧤 White Gauntlet selected — click any square to spawn', 2400);
                    return;
                }
                if (k === 'b') {
                    spawnPieceType = 'g';
                    setGauntletSpawnColor('b');
                    if (!gauntletPlacingMode) setGauntletPlacingMode(true);
                    showToast('🧤 Black Gauntlet selected — click any square to spawn', 2400);
                    return;
                }
            }

        });

        window.addEventListener('resize', () => {
            resizeFxCanvas();
            renderBoard();
        });

        // ---------- Main Menu ----------
        const mainMenuEl = document.getElementById('main-menu');
        const menuState = { mode: 'ai', diff: '2', side: 'w', clock: '600' };
        let menuGameStarted = false;

        function menuRender() {
            const mark = (attr, key) => {
                document.querySelectorAll(`[data-menu-${attr}]`).forEach(el => {
                    el.classList.toggle('is-selected', el.dataset['menu' + attr.charAt(0).toUpperCase() + attr.slice(1)] === menuState[key]);
                });
            };
            mark('mode', 'mode');
            mark('diff', 'diff');
            mark('side', 'side');
            mark('clock', 'clock');
            document.getElementById('menu-ai-options').classList.toggle('hidden', menuState.mode !== 'ai');
            document.getElementById('menu-clock-group').classList.toggle('hidden', menuState.mode === 'sandbox');
            document.getElementById('menu-online-group').classList.toggle('hidden', menuState.mode !== 'online');
            document.getElementById('btn-menu-start').classList.toggle('hidden', menuState.mode === 'online');
            document.getElementById('btn-menu-resume').classList.toggle('hidden', !menuGameStarted);
            document.getElementById('menu-online-error').classList.add('hidden');
        }

        function openMainMenu() {
            menuState.mode = document.getElementById('select-mode').value;
            menuState.diff = document.getElementById('select-difficulty').value;
            menuState.side = document.getElementById('select-side').value;
            menuState.clock = document.getElementById('select-clock').value;
            mainMenuEl.classList.remove('hidden');
            menuRender();
        }

        function closeMainMenu() {
            mainMenuEl.classList.add('hidden');
        }

        function menuApplySettings() {
            let side = menuState.side;
            if (side === 'r') side = Math.random() < 0.5 ? 'w' : 'b';
            document.getElementById('select-mode').value = menuState.mode;
            document.getElementById('select-difficulty').value = menuState.diff;
            document.getElementById('select-side').value = side;
            document.getElementById('select-clock').value = menuState.clock;
            syncModeControlsUI();
        }

        function menuStart() {
            menuApplySettings();
            startNewGame();
            menuGameStarted = true;
            closeMainMenu();
            const names = { ai: 'Player vs Computer', pvp: '2 Players', online: 'Online', sandbox: 'Sandbox' };
            showToast(`New game: ${names[menuState.mode]}`);
        }

        function menuOnline(kind) {
            const codeEl = document.getElementById('menu-online-code');
            const code = codeEl.value.trim().toUpperCase();
            if (kind === 'join' && code.length < 5) {
                document.getElementById('menu-online-error').classList.remove('hidden');
                codeEl.focus();
                return;
            }
            menuApplySettings();
            startNewGame();
            menuGameStarted = true;
            closeMainMenu();
            if (kind === 'create') {
                document.getElementById('btn-online-create').click();
            } else {
                document.getElementById('input-online-code').value = code;
                document.getElementById('btn-online-join').click();
            }
        }

        document.querySelectorAll('[data-menu-mode]').forEach(el => el.addEventListener('click', () => { menuState.mode = el.dataset.menuMode; menuRender(); }));
        document.querySelectorAll('[data-menu-diff]').forEach(el => el.addEventListener('click', () => { menuState.diff = el.dataset.menuDiff; menuRender(); }));
        document.querySelectorAll('[data-menu-side]').forEach(el => el.addEventListener('click', () => { menuState.side = el.dataset.menuSide; menuRender(); }));
        document.querySelectorAll('[data-menu-clock]').forEach(el => el.addEventListener('click', () => { menuState.clock = el.dataset.menuClock; menuRender(); }));
        document.getElementById('btn-menu-start').addEventListener('click', menuStart);
        document.getElementById('btn-menu-create').addEventListener('click', () => menuOnline('create'));
        document.getElementById('btn-menu-join').addEventListener('click', () => menuOnline('join'));
        document.getElementById('btn-menu-resume').addEventListener('click', closeMainMenu);
        document.getElementById('btn-menu').addEventListener('click', openMainMenu);
        document.getElementById('menu-online-code').addEventListener('keydown', (e) => {
            if (e.key === 'Enter') { e.preventDefault(); menuOnline('join'); }
        });
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && menuGameStarted && !mainMenuEl.classList.contains('hidden')) closeMainMenu();
        });

        function initChessApp() {
            syncModeControlsUI();
            syncCornerGauntletButtonUI();
            startNewGame();
            renderBoard();
            openMainMenu();
        }

        window.addEventListener('DOMContentLoaded', initChessApp);
    </script>
</body>
</html>
