<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grandmaster Chess</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #0f172a;
            --panel-bg: #1e293b;
            --board-light: #e2e8f0;
            --board-dark: #475569;
            --highlight-select: rgba(250, 204, 21, 0.55);
            --highlight-last: rgba(56, 189, 248, 0.35);
            --highlight-check: radial-gradient(circle, rgba(239, 68, 68, 0.85) 0%, rgba(220, 38, 38, 0.4) 60%, transparent 75%);
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-dark);
            color: #f8fafc;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        .mono {
            font-family: 'JetBrains Mono', monospace;
        }

        /* Chess clocks */
        .game-clock {
            min-width: 4.6rem;
            text-align: center;
            font-variant-numeric: tabular-nums;
            transition: background-color 0.2s ease, border-color 0.2s ease, color 0.2s ease;
        }
        .game-clock.clock-active {
            background-color: #064e3b;
            border-color: rgba(52, 211, 153, 0.8);
            color: #ecfdf5;
            box-shadow: 0 0 10px rgba(52, 211, 153, 0.35);
        }
        .game-clock.clock-low {
            color: #fecaca;
            border-color: rgba(239, 68, 68, 0.8);
        }
        .game-clock.clock-active.clock-low {
            background-color: #7f1d1d;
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
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.75), 0 0 0 1px rgba(255, 255, 255, 0.12);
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
            background-color: #cbd5e1;
        }

        .square.dark {
            background-color: #475569;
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
            background-color: rgba(15, 23, 42, 0.32);
            pointer-events: none;
            z-index: 10;
            transition: transform 0.12s ease;
        }

        .square:hover .move-dot {
            transform: scale(1.2);
            background-color: rgba(15, 23, 42, 0.5);
        }

        .capture-ring {
            position: absolute;
            inset: 8%;
            border-radius: 50%;
            border: 4px solid rgba(15, 23, 42, 0.35);
            pointer-events: none;
            z-index: 10;
            transition: transform 0.12s ease;
        }

        .square:hover .capture-ring {
            transform: scale(1.06);
            border-color: rgba(239, 68, 68, 0.7);
        }

        /* Castling Move Indicators */
        .castle-ring {
            position: absolute;
            inset: 10%;
            border-radius: 50%;
            border: 3.5px dashed rgba(16, 185, 129, 0.9);
            background-color: rgba(16, 185, 129, 0.16);
            pointer-events: none;
            z-index: 10;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.12s ease, background-color 0.12s ease;
        }

        .square:hover .castle-ring {
            transform: scale(1.08);
            background-color: rgba(16, 185, 129, 0.3);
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
            background-color: rgba(6, 78, 59, 0.92);
            color: #6ee7b7;
            border: 1px solid rgba(52, 211, 153, 0.6);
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
            width: 88%;
            height: 88%;
            z-index: 5;
            pointer-events: none;
            filter: drop-shadow(0 4px 4px rgba(0, 0, 0, 0.45));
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
            font-size: clamp(0.65rem, 1.1vw, 0.82rem);
            font-weight: 700;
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

        .light .coord-label { color: #475569; }
        .dark .coord-label { color: #cbd5e1; }

        /* Custom Scrollbar for Move History */
        .custom-scroll::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scroll::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.4);
            border-radius: 4px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 4px;
        }
        .custom-scroll::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }

        /* Button Tactile Effects */
        .btn-game {
            transition: all 0.15s ease;
        }
        .btn-game:active:not(:disabled) {
            transform: translateY(1px);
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
<body class="min-h-screen flex flex-col items-center justify-between px-2 py-2 sm:px-4 sm:py-2.5 bg-slate-950 text-slate-100">

    <!-- Top Navigation / Header -->
    <header class="w-full max-w-[1360px] flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-800/80">
        <div id="brand-secret-trigger" class="flex items-center gap-2.5 cursor-pointer group" title="Grandmaster Chess">
            <div id="brand-icon-box" class="w-8 h-8 rounded-xl bg-gradient-to-br from-amber-400 to-amber-600 flex items-center justify-center shadow-lg shadow-amber-500/20 text-slate-950 font-bold text-lg transition-transform group-active:scale-90">
                ♞
            </div>
            <div>
                <h1 class="text-base sm:text-lg font-bold tracking-tight text-white leading-tight">Grandmaster Chess</h1>
                <p class="text-[11px] text-slate-400 hidden sm:block">Standard Rules • Minimax Engine • Infinity Gauntlet • Sandbox</p>
            </div>
        </div>

        <!-- Global Controls -->
        <div class="flex items-center gap-1.5 sm:gap-2">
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
            <button id="btn-new-game" class="btn-game px-3 py-1.5 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-slate-950 font-semibold text-xs sm:text-sm shadow-lg shadow-emerald-500/20 flex items-center gap-1">
                <span>＋</span>
                <span>New Game</span>
            </button>
        </div>
    </header>

    <!-- Main Content Area -->
    <main class="w-full max-w-[1360px] flex-1 flex flex-col lg:flex-row items-center lg:items-center justify-center gap-4 xl:gap-6 my-1.5">

        <!-- Left / Center: Board Column -->
        <div class="w-full lg:w-auto flex flex-col items-center justify-center gap-2">

            <!-- Top Player Bar (Opponent / Black by default) -->
            <div id="top-player-bar" class="player-bar-width flex items-center justify-between bg-slate-900/90 border border-slate-800 rounded-xl px-3.5 py-1.5 shadow-md">
                <div class="flex items-center gap-2.5">
                    <div id="top-avatar" class="w-7 h-7 rounded-lg bg-slate-800 border border-slate-700 flex items-center justify-center text-sm">
                        ♚
                    </div>
                    <div class="flex items-center gap-3">
                        <div class="flex items-center gap-2">
                            <span id="top-name" class="text-xs sm:text-sm font-semibold text-slate-200">Stockfish Lite (Medium)</span>
                            <span id="top-thinking" class="hidden text-[11px] px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/30 animate-pulse">Thinking...</span>
                        </div>
                        <div id="top-captured" class="flex items-center gap-0.5 h-5 text-xs text-slate-400"></div>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <span id="top-advantage" class="text-xs font-bold text-emerald-400 mono"></span>
                    <div id="top-clock" class="game-clock hidden mono text-sm sm:text-lg font-bold px-3 py-0.5 rounded-lg bg-slate-950 border border-slate-800 text-slate-300">
                        10:00
                    </div>
                </div>
            </div>

            <!-- 8x8 Chessboard Container -->
            <div id="board-wrapper" class="board-wrapper rounded-xl overflow-hidden border-4 border-slate-800 relative">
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
                            <button id="btn-play-again" class="btn-game px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-semibold text-sm shadow-lg shadow-emerald-500/20">
                                Play Again
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Bottom Player Bar (User / White by default) -->
            <div id="bottom-player-bar" class="player-bar-width flex items-center justify-between bg-slate-900/90 border border-slate-800 rounded-xl px-3.5 py-1.5 shadow-md">
                <div class="flex items-center gap-2.5">
                    <div id="bottom-avatar" class="w-7 h-7 rounded-lg bg-slate-200 text-slate-900 flex items-center justify-center text-sm font-bold">
                        ♔
                    </div>
                    <div class="flex items-center gap-3">
                        <div class="flex items-center gap-2">
                            <span id="bottom-name" class="text-xs sm:text-sm font-semibold text-slate-200">You (White)</span>
                        </div>
                        <div id="bottom-captured" class="flex items-center gap-0.5 h-5 text-xs text-slate-400"></div>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <span id="bottom-advantage" class="text-xs font-bold text-emerald-400 mono"></span>
                    <div id="bottom-clock" class="game-clock hidden mono text-sm sm:text-lg font-bold px-3 py-0.5 rounded-lg bg-slate-950 border border-slate-800 text-slate-300">
                        10:00
                    </div>
                </div>
            </div>
        </div>

        <!-- Right Side Panel: Settings, Status & Move History -->
        <aside class="player-bar-width lg:w-[310px] xl:w-[330px] lg:max-h-[calc(100vh-90px)] lg:overflow-y-auto custom-scroll flex flex-col gap-3 bg-slate-900/90 border border-slate-800 rounded-2xl p-3.5 shadow-xl">

            <!-- Game Status Banner -->
            <div id="status-banner" class="rounded-xl p-3 bg-slate-950 border border-slate-800 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <span id="turn-indicator-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-[0_0_8px_rgba(52,211,153,0.8)]"></span>
                    <span id="status-text" class="text-xs sm:text-sm font-semibold text-slate-100">White to move</span>
                </div>
                <span id="move-counter" class="text-xs mono text-slate-400">Move 1</span>
            </div>

            <!-- Match Configuration Card -->
            <div class="bg-slate-950/60 border border-slate-800/80 rounded-xl p-3.5 space-y-3">
                <div class="flex items-center justify-between">
                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Game Setup</span>
                    <span class="text-[11px] text-slate-500">Applies on New Game</span>
                </div>

                <!-- Mode Selector -->
                <div class="grid grid-cols-2 gap-2">
                    <div>
                        <label class="block text-[11px] text-slate-400 mb-1">Mode</label>
                        <select id="select-mode" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-amber-500">
                            <option value="ai" selected>Player vs AI</option>
                            <option value="pvp">2 Players (Local)</option>
                            <option value="online">Online (PeerJS)</option>
                            <option value="sandbox">Free Move (Sandbox)</option>
                        </select>
                    </div>
                    <div id="ai-difficulty-group">
                        <label class="block text-[11px] text-slate-400 mb-1">AI Difficulty</label>
                        <select id="select-difficulty" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-amber-500">
                            <option value="1">Easy (Depth 1)</option>
                            <option value="2" selected>Medium (Depth 2)</option>
                            <option value="3">Hard (Depth 3)</option>
                        </select>
                    </div>
                </div>

                <!-- Online (PeerJS) Panel -->
                <div id="online-panel" class="hidden rounded-xl border border-slate-700 bg-slate-900/70 p-2.5 space-y-2">
                    <div class="text-[11px] text-slate-400">🌐 Online game (peer-to-peer) — host plays White, guest plays Black. The host's clock setting applies to both players.</div>
                    <div class="grid grid-cols-2 gap-1.5">
                        <button id="btn-online-create" type="button" class="btn-game px-2 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-bold">Create room</button>
                        <button id="btn-online-leave" type="button" class="btn-game px-2 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-xs font-semibold">Leave</button>
                    </div>
                    <div class="flex gap-1.5">
                        <input id="input-online-code" type="text" maxlength="5" autocomplete="off" placeholder="ROOM CODE" class="min-w-0 flex-1 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 mono uppercase focus:outline-none focus:border-amber-500">
                        <button id="btn-online-join" type="button" class="btn-game px-3 py-1.5 rounded-lg bg-sky-500 hover:bg-sky-400 text-slate-950 text-xs font-bold">Join</button>
                    </div>
                    <div id="online-status" class="text-[11px] text-slate-300 mono break-words">Not connected</div>
                </div>

                <!-- Side & Clock Selector -->
                <div class="grid grid-cols-2 gap-2">
                    <div id="player-side-group">
                        <label class="block text-[11px] text-slate-400 mb-1">Play As</label>
                        <select id="select-side" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-amber-500">
                            <option value="w" selected>White</option>
                            <option value="b">Black</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[11px] text-slate-400 mb-1">Chess Clock</label>
                        <select id="select-clock" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-amber-500">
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
                        <span class="text-[11px] font-semibold text-purple-300 flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-purple-400 animate-pulse"></span>
                            Sandbox Palette
                        </span>
                        <div class="flex items-center gap-1.5">
                            <button id="btn-sandbox-clear" class="px-2 py-1 rounded-md bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/40 text-rose-300 text-[11px] font-medium transition-colors" title="Clear all pieces">
                                Clear Board
                            </button>
                            <button id="btn-sandbox-reset" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 text-[11px] font-medium transition-colors" title="Reset to standard starting position">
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
                            <button id="btn-castle-wK" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-[11px] font-medium transition-colors mono">
                                ♔ White O-O
                            </button>
                            <button id="btn-castle-wQ" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-[11px] font-medium transition-colors mono">
                                ♔ White O-O-O
                            </button>
                            <button id="btn-castle-bK" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-[11px] font-medium transition-colors mono">
                                ♚ Black O-O
                            </button>
                            <button id="btn-castle-bQ" type="button" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 hover:border-emerald-500/50 text-slate-200 hover:text-emerald-300 text-[11px] font-medium transition-colors mono">
                                ♚ Black O-O-O
                            </button>
                        </div>
                    </div>

                    <p id="sandbox-hint" class="text-[11px] text-slate-400 leading-tight">
                        Click any piece to move it, click an Infinity Gauntlet 🧤 to Snap the entire enemy team away, or use the palette to spawn/erase pieces.
                    </p>
                </div>
            </div>

            <!-- Move History (SAN) -->
            <div class="flex-1 flex flex-col min-h-[180px] max-h-[320px] bg-slate-950/60 border border-slate-800/80 rounded-xl overflow-hidden">
                <div class="px-3.5 py-2 border-b border-slate-800/80 flex items-center justify-between bg-slate-900/50">
                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Move History</span>
                    <button id="btn-copy-pgn" class="text-[11px] text-amber-400 hover:text-amber-300 font-medium transition-colors" title="Copy Move List">
                        Copy PGN
                    </button>
                </div>
                <div id="move-history-list" class="flex-1 overflow-y-auto custom-scroll p-2 space-y-0.5 text-xs mono">
                    <div class="text-slate-500 text-center py-8 italic font-sans">No moves yet. Make your first move!</div>
                </div>
            </div>

            <!-- Online Chat (shown only in Online mode) -->
            <div id="chat-panel" class="hidden">
                <div class="flex flex-col min-h-[170px] max-h-[260px] bg-slate-950/60 border border-slate-800/80 rounded-xl overflow-hidden">
                    <div class="px-3.5 py-2 border-b border-slate-800/80 flex items-center justify-between bg-slate-900/50">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">💬 Chat</span>
                        <span id="chat-state" class="text-[11px] text-slate-500">Not connected</span>
                    </div>
                    <div id="chat-messages" class="chat-selectable flex-1 overflow-y-auto custom-scroll p-2 space-y-1 text-xs min-h-[90px]">
                        <div class="text-slate-500 text-center py-4 italic">Messages with your opponent appear here.</div>
                    </div>
                    <div class="flex gap-1.5 p-2 border-t border-slate-800/80 bg-slate-900/40">
                        <input id="chat-input" type="text" maxlength="200" autocomplete="off" placeholder="Message your opponent…" class="min-w-0 flex-1 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-amber-500">
                        <button id="btn-chat-send" type="button" class="btn-game px-3 py-1.5 rounded-lg bg-sky-500 hover:bg-sky-400 text-slate-950 text-xs font-bold">Send</button>
                    </div>
                </div>
            </div>

            <!-- Quick Toast Notification -->
            <div id="toast-msg" class="hidden text-center text-xs py-1.5 px-3 rounded-lg bg-slate-800 text-amber-300 border border-slate-700">
                PGN copied to clipboard!
            </div>
        </aside>
    </main>

    <!-- Admin Panel Toggle (appears only after the password has been entered) -->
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
            <div class="text-[11px] text-slate-400 mt-3 mb-1">Special</div>
            <button id="btn-the-rook" type="button" class="w-full btn-game px-2 py-2 rounded-xl bg-gradient-to-r from-amber-500 to-red-600 hover:from-amber-400 hover:to-red-500 border border-amber-200 text-white font-extrabold text-xs flex items-center justify-center gap-1.5">
                <span>♜</span><span>THE ROOOOOOK!!!!</span>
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
            <input id="admin-password" type="password" autocomplete="off" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-amber-500" placeholder="Password">
            <div id="admin-login-error" class="hidden mt-1.5 text-[11px] text-rose-400">Incorrect password.</div>
            <div class="flex gap-2 mt-3">
                <button id="btn-admin-login-cancel" type="button" class="flex-1 btn-game px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-xs font-semibold">Cancel</button>
                <button id="btn-admin-login-submit" type="button" class="flex-1 btn-game px-3 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-bold">Unlock</button>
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
            t: 1500
        };

        const PIECE_SYMBOLS = {
            w: { k: '♔', q: '♕', r: '♖', b: '♗', n: '♘', p: '♙', g: '🧤', j: '🕶️', t: '💼' },
            b: { k: '♚', q: '♛', r: '♜', b: '♝', n: '♞', p: '♟', g: '🧤', j: '🕶️', t: '💼' }
        };

        // Classic Staunton / Cburnett-style vector chess pieces
        function getPieceSVG(color, type) {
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
                    p: `<svg viewBox="0 0 45 45"><path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03-3 1.06-7.41 5.55-7.41 13.47h23c0-7.92-4.41-12.41-7.41-13.47 1.47-1.19 2.41-3 2.41-5.03 0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z" fill="#1e293b" stroke="#000" stroke-width="1.5" stroke-linecap="round"/></svg>`,
                    r: `<svg viewBox="0 0 45 45"><g fill="#1e293b" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 39h27v-3H9v3zM12.5 32l1.5-2.5h17l1.5 2.5h-20zM12 36v-4h21v4H12z" stroke-linecap="butt"/><path d="M14 29.5v-13h17v13H14z" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M14 16.5L11 14h23l-3 2.5H14zM11 14V9h4v2h5V9h5v2h5V9h4v5H11z" stroke-linecap="butt"/><path d="M12 35.5h21M13 31.5h19M14 29.5h17M14 16.5h17M11 14h23" fill="none" stroke="#fff" stroke-width="1" stroke-linejoin="miter"/></g></svg>`,
                    n: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M 22,10 C 32.5,11 38.5,18 38,39 L 15,39 C 15,30 25,32.5 23,18" fill="#1e293b"/><path d="M 24,18 C 24.38,20.91 18.45,25.37 16,27 C 13,29 13.18,31.34 11,31 C 9.958,30.06 12.41,27.96 11,28 C 10,28 11.19,29.23 10,30 C 9,30 5.997,31 6,26 C 6,24 12,14 12,14 C 12,14 13.89,12.1 14,10.5 C 13.27,9.506 13.5,8.5 13.5,7.5 C 14.5,6.5 16.5,10 16.5,10 L 18.5,10 C 18.5,10 19.28,8.008 21,7 C 22,7 22,10 22,10" fill="#1e293b"/><path d="M 9.5 25.5 A 0.5 0.5 0 1 1 8.5,25.5 A 0.5 0.5 0 1 1 9.5 25.5 z" fill="#fff" stroke="#fff"/><path d="M 15 15.5 A 0.5 1.5 0 1 1 14,15.5 A 0.5 1.5 0 1 1 15 15.5 z" transform="matrix(0.866,0.5,-0.5,0.866,9.693,-5.173)" fill="#fff" stroke="#fff"/><path d="M 24.55,10.4 L 24.1,11.85 L 24.6,12 C 27.75,13 30.25,14.49 32.5,18.75 C 34.75,23.01 35.75,29.06 35.25,39 L 35.2,39.5 L 37.45,39.5 L 37.5,39 C 38,28.94 36.62,22.15 34.25,17.66 C 31.88,13.17 28.46,11.02 25.06,10.5 L 24.55,10.4 z" fill="#fff" stroke="none"/></g></svg>`,
                    b: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><g fill="#1e293b" stroke-linecap="butt"><path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.354.49-2.323.47-3-.5 1.354-1.94 3-2 3-2z"/><path d="M15 32c2.5 2.5 12.5 2.5 15 0 .5-1.5 0-2 0-2 0-2.5-2.5-4-2.5-4 5.5-1.5 6-11.5-5-15.5-11 4-10.5 14-5 15.5 0 0-2.5 1.5-2.5 4 0 0-.5.5 0 2z"/><path d="M25 8a2.5 2.5 0 1 1-5 0 2.5 2.5 0 1 1 5 0z"/></g><path d="M17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" stroke="#fff" stroke-linejoin="miter"/></g></svg>`,
                    q: `<svg viewBox="0 0 45 45"><g fill="#1e293b" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><g stroke="none"><circle cx="6" cy="12" r="2.75"/><circle cx="14" cy="9" r="2.75"/><circle cx="22.5" cy="8" r="2.75"/><circle cx="31" cy="9" r="2.75"/><circle cx="39" cy="12" r="2.75"/></g><path d="M9 26c8.5-1.5 21-1.5 27 0l2.5-12.5L31 25l-.3-14.1-5.2 13.6-3-14.5-3 14.5-5.2-13.6L14 25 6.5 13.5 9 26z" stroke-linecap="butt"/><path d="M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z" stroke-linecap="butt"/><path d="M11 38.5a35 35 1 0 0 23 0" fill="none" stroke-linecap="butt"/><path d="M11 29a35 35 1 0 1 23 0M12.5 31.5h20M11.5 34.5a35 35 1 0 0 22 0M10.5 37.5a35 35 1 0 0 24 0" fill="none" stroke="#fff"/></g></svg>`,
                    k: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#000" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22.5 11.63V6" stroke-linejoin="miter"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" fill="#1e293b" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z" fill="#1e293b"/><path d="M20 8h5" stroke-linejoin="miter"/><path d="M32 29.5s8.5-4 6.03-9.65C34.15 14 25 18 22.5 24.5l.01 2.1-.01-2.1C20 18 9.906 14 6.997 19.85c-2.497 5.65 4.853 9 4.853 9" stroke="#fff"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0" stroke="#fff"/></g></svg>`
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
                            if (p.color === attackerColor && (p.type === 'r' || p.type === 'q' || p.type === 'g' || p.type === 'j' || p.type === 't')) return true;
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
                            if (p.color === attackerColor && (p.type === 'b' || p.type === 'q' || p.type === 'g' || p.type === 'j' || p.type === 't')) return true;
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
                    if (piece.type === 'r' || piece.type === 'q' || piece.type === 'g' || piece.type === 'j' || piece.type === 't') {
                        dirs.push([-1, 0], [1, 0], [0, -1], [0, 1]);
                    }
                    if (piece.type === 'b' || piece.type === 'q' || piece.type === 'g' || piece.type === 'j' || piece.type === 't') {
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
                        this.board[sq.r][sq.c] = { color, type: 'g' };
                        return sq;
                    }
                }
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        if (!this.board[r][c]) {
                            this.board[r][c] = { color, type: 'g' };
                            return { r, c };
                        }
                    }
                }
                this.board[0][0] = { color, type: 'g' };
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
            return `<svg viewBox="0 0 120 150" aria-hidden="true">
                <path d="M10 150 C10 112 34 98 60 98 C86 98 110 112 110 150 Z" fill="#334155" stroke="#0f172a" stroke-width="3"/>
                <rect x="50" y="86" width="20" height="16" fill="#e8b999" stroke="#0f172a" stroke-width="2.5"/>
                <ellipse cx="60" cy="56" rx="30" ry="34" fill="#f1c9a5" stroke="#0f172a" stroke-width="3"/>
                <path d="M30 48 C30 22 48 14 60 14 C74 14 90 24 90 48 C82 36 38 36 30 48 Z" fill="#292524" stroke="#0f172a" stroke-width="2.5"/>
                <path d="M26 60 C22 20 98 20 94 60" fill="none" stroke="#1e293b" stroke-width="6" stroke-linecap="round"/>
                <rect x="18" y="52" width="10" height="20" rx="4" fill="#1e293b"/>
                <rect x="92" y="52" width="10" height="20" rx="4" fill="#1e293b"/>
                <path d="M24 70 Q34 84 48 80" fill="none" stroke="#1e293b" stroke-width="3" stroke-linecap="round"/>
                <circle cx="46" cy="54" r="9" fill="#e0f2fe" stroke="#0f172a" stroke-width="3"/>
                <circle cx="74" cy="54" r="9" fill="#e0f2fe" stroke="#0f172a" stroke-width="3"/>
                <line x1="55" y1="54" x2="65" y2="54" stroke="#0f172a" stroke-width="3"/>
                <circle cx="46" cy="55" r="3" fill="#0f172a"/>
                <circle cx="74" cy="55" r="3" fill="#0f172a"/>
                <path d="M40 74 Q60 100 80 74 Q60 84 40 74 Z" fill="#7f1d1d" stroke="#0f172a" stroke-width="2.5"/>
            </svg>`;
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
                        pieceEl.className = `piece${piece.type === 'g' ? ' gauntlet-piece' : piece.type === 'j' ? ' gojo-piece' : piece.type === 't' ? ' tycoon-piece' : ''}`;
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
                { key: 'erase', kind: 'erase', label: 'Erase Piece' },
                { key: 'b-k', color: 'b', type: 'k', label: 'Black King' },
                { key: 'b-q', color: 'b', type: 'q', label: 'Black Queen' },
                { key: 'b-r', color: 'b', type: 'r', label: 'Black Rook' },
                { key: 'b-b', color: 'b', type: 'b', label: 'Black Bishop' },
                { key: 'b-n', color: 'b', type: 'n', label: 'Black Knight' },
                { key: 'b-p', color: 'b', type: 'p', label: 'Black Pawn' },
                { key: 'b-g', color: 'b', type: 'g', label: 'Black Gauntlet' },
                { key: 'b-j', color: 'b', type: 'j', label: 'Black Gojo' },
                { key: 'b-t', color: 'b', type: 't', label: 'Black Tycoon' }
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

                if (clickedPiece && (clickedPiece.type === 'g' || clickedPiece.type === 'j' || clickedPiece.type === 't') &&
                    selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                    selectedSquare = null;
                    legalMovesForSelected = [];
                    if (clickedPiece.type === 'g') triggerGauntletSnap(r, c);
                    else if (clickedPiece.type === 't') triggerTycoonNuke(r, c);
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

            if (isGameOver || isAiThinking) return;
            if ((gameMode === 'ai' || gameMode === 'online') && engine.turn !== playerSide) return;

            // Admin figures: first click selects (they move like a queen), second click on the same square activates the power
            if (clickedPiece && (clickedPiece.type === 'g' || clickedPiece.type === 'j' || clickedPiece.type === 't') && clickedPiece.color === engine.turn &&
                selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                selectedSquare = null;
                legalMovesForSelected = [];
                if (clickedPiece.type === 'g') triggerGauntletSnap(r, c);
                else if (clickedPiece.type === 't') triggerTycoonNuke(r, c);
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
                return;
            }
            lastNetState = str;
            try {
                netConn.send({ t: 'state', s: str, fx: pendingNetFx, clk: { w: clocks.w, b: clocks.b }, init: clockSecondsInitial });
            } catch (err) {
                netSetStatus('Failed to send move — connection lost?');
            }
            pendingNetFx = null;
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
                updateUI(meta && meta.fx && meta.fx.kind === 'nuke' ? 3000 : undefined);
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
            const finish = () => {
                applyNetState(m.s, m);
                netBusy = false;
                netPump();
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
            netQueue = [];
            netBusy = false;
            lastNetState = '';
            netSetStatus('Not connected');
            chatReset();
            chatSyncState();
        }

        function netRandomCode() {
            const chars = 'ABCDEFGHJKMNPQRSTUVWXYZ23456789';
            let out = '';
            for (let i = 0; i < 5; i++) out += chars[Math.floor(Math.random() * chars.length)];
            return out;
        }

        function netSetupConn(c) {
            netConn = c;
            c.on('open', () => {
                playerSide = onlineSide;
                flippedBoard = playerSide === 'b';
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
                if (netConn === c) {
                    netConn = null;
                    netSetStatus('Opponent disconnected.');
                    chatAdd('sys', 'Opponent disconnected.');
                    chatSyncState();
                    updateUI();
                }
            });
            c.on('error', () => netSetStatus('Connection error.'));
        }

        function netCreateRoom() {
            if (typeof Peer === 'undefined') {
                netSetStatus('PeerJS could not be loaded (blocked network or offline?).');
                return;
            }
            netTeardown();
            netRole = 'host';
            onlineSide = 'w';
            const tryCreate = (attempt) => {
                const code = netRandomCode();
                const peer = new Peer('gmchess-' + code);
                netPeer = peer;
                peer.on('open', () => {
                    netSetStatus(`Room code: ${code} — share it with your opponent and wait…`);
                    updateUI();
                });
                peer.on('connection', (c) => {
                    if (netConn && netConn.open) {
                        c.on('open', () => c.close());
                        return;
                    }
                    netSetupConn(c);
                });
                peer.on('error', (err) => {
                    if (err.type === 'unavailable-id' && attempt < 5) {
                        try { peer.destroy(); } catch (e) {}
                        tryCreate(attempt + 1);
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
            netSetStatus('Connecting…');
            const peer = new Peer();
            netPeer = peer;
            peer.on('open', () => {
                netSetupConn(peer.connect('gmchess-' + code, { reliable: true }));
                setTimeout(() => {
                    if (netPeer === peer && !netConnected()) netSetStatus('Could not reach that room — check the code and try again.');
                }, 12000);
            });
            peer.on('error', (err) => {
                netSetStatus(err.type === 'peer-unavailable' ? 'Room not found — check the code.' : `Connection error: ${err.type}`);
            });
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
        document.getElementById('btn-the-rook').addEventListener('click', triggerTheRook);
        document.getElementById('btn-online-create').addEventListener('click', netCreateRoom);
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

        function initChessApp() {
            syncModeControlsUI();
            syncCornerGauntletButtonUI();
            startNewGame();
            renderBoard();
        }

        window.addEventListener('DOMContentLoaded', initChessApp);
    </script>
</body>
</html>
