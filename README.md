<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Para Ray | Feliz Navidad 2026</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,700;1,400&display=swap" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        vino: {
                            DEFAULT: '#610808',
                            claro: '#6c1d2f',
                            oscuro: '#120608'
                        },
                        dorado: {
                            DEFAULT: '#d4af37',
                            claro: '#f3e5ab',
                            oscuro: '#aa8218'
                        },
                        crema: '#fdf8f0'
                    },
                    fontFamily: {
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['"Inter"', 'sans-serif']
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background: radial-gradient(circle at top center, #6c1d2f 0%, #3a0812 40%, #120608 100%);
            background-attachment: fixed;
            color: #fdf8f0;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* Canvas de nieve sutil en el fondo */
        #snowCanvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        /* Tarjetas glassmorphism con borde dorado */
        .gold-card {
            background: rgba(24, 8, 12, 0.78);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(212, 175, 55, 0.35);
            box-shadow: 0 12px 35px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(243, 229, 171, 0.15);
        }

        .gold-text-gradient {
            background: linear-gradient(135deg, #f3e5ab 0%, #d4af37 50%, #f3e5ab 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .gold-btn {
            background: linear-gradient(135deg, #d4af37 0%, #aa8218 100%);
            color: #120608;
            box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3);
            transition: all 0.25s ease;
        }
        .gold-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(212, 175, 55, 0.5);
            filter: brightness(1.08);
        }
        .gold-btn:active {
            transform: translateY(0px);
        }

        /* Navegación por pestañas */
        .section-panel {
            display: none;
            animation: fadeInUp 0.45s ease forwards;
        }
        .section-panel.active {
            display: block;
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Esfera de cristal */
        .crystal-ball {
            background: radial-gradient(circle at 32% 30%, rgba(255, 250, 230, 0.45) 0%, rgba(212, 175, 55, 0.18) 35%, rgba(97, 8, 8, 0.65) 85%, rgba(18, 6, 8, 0.95) 100%);
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.3), inset 0 0 30px rgba(243, 229, 171, 0.25);
            border: 1.5px solid rgba(243, 229, 171, 0.5);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .crystal-ball.shaking {
            animation: shakeGlow 0.6s ease-in-out;
        }
        @keyframes shakeGlow {
            0%, 100% { transform: scale(1) rotate(0deg); }
            20% { transform: scale(1.05) rotate(-5deg); box-shadow: 0 0 70px rgba(243, 229, 171, 0.7); }
            40% { transform: scale(1.06) rotate(5deg); }
            60% { transform: scale(1.05) rotate(-3deg); }
            80% { transform: scale(1.03) rotate(3deg); }
        }

        /* Boleto Dorado */
        .golden-ticket {
            background: linear-gradient(135deg, #b88a1e 0%, #f3e5ab 28%, #d4af37 52%, #fff3c4 75%, #9f7314 100%);
            color: #2b1804;
            border: 2px solid #fff3c4;
            box-shadow: 0 18px 45px rgba(0, 0, 0, 0.65), 0 0 28px rgba(212, 175, 55, 0.35);
            position: relative;
            overflow: hidden;
            transition: transform 0.4s ease;
        }
        .golden-ticket::before {
            content: "";
            position: absolute;
            inset: 8px;
            border: 1.5px dashed rgba(61, 34, 6, 0.55);
            border-radius: 10px;
            pointer-events: none;
        }
        .ticket-punch-mark {
            position: absolute;
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: #1a060a;
            box-shadow: inset 0 0 8px rgba(0,0,0,0.9);
            transform: scale(0);
            transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
            z-index: 20;
        }
        .golden-ticket.punched .ticket-punch-mark {
            transform: scale(1);
        }

        /* Flip Cards (Polaroids giratorias 3D) */
        .flip-card {
            perspective: 1000px;
            height: 290px;
        }
        .flip-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.7s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
            cursor: pointer;
        }
        .flip-card.flipped .flip-card-inner {
            transform: rotateY(180deg);
        }
        .flip-card-front, .flip-card-back {
            position: absolute;
            inset: 0;
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
            border-radius: 12px;
        }
        .flip-card-front {
            background: #fdf8f0;
            color: #1f1214;
            padding: 10px 10px 16px 10px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
        }
        .flip-card-back {
            background: linear-gradient(145deg, #2b0910, #120508);
            color: #fdf8f0;
            border: 1.5px solid rgba(212, 175, 55, 0.6);
            transform: rotateY(180deg);
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
        }

        /* Slider Antes/Después */
        .ba-container {
            position: relative;
            overflow: hidden;
            border-radius: 14px;
            user-select: none;
        }
        .ba-after {
            position: absolute;
            inset: 0;
            overflow: hidden;
            clip-path: inset(0 0 0 50%);
        }
        .ba-handle {
            position: absolute;
            top: 0;
            bottom: 0;
            left: 50%;
            width: 3px;
            background: #f3e5ab;
            box-shadow: 0 0 10px rgba(243, 229, 171, 0.9);
            pointer-events: none;
        }
        .ba-knob {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: linear-gradient(135deg, #f3e5ab, #d4af37);
            color: #120608;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            box-shadow: 0 4px 14px rgba(0,0,0,0.6);
        }

        /* Animación de vapor para la Cabina de Chocolate Caliente */
        .steam {
            position: absolute;
            bottom: 100%;
            width: 8px;
            height: 32px;
            border-radius: 999px;
            background: rgba(255, 250, 240, 0.6);
            filter: blur(4px);
            opacity: 0;
        }
        .steam-active .steam {
            animation: riseSteam 2.4s infinite ease-in-out;
        }
        .steam-active .steam:nth-child(1) { left: 26%; animation-delay: 0s; }
        .steam-active .steam:nth-child(2) { left: 48%; animation-delay: 0.7s; }
        .steam-active .steam:nth-child(3) { left: 70%; animation-delay: 1.3s; }
        @keyframes riseSteam {
            0% { transform: translateY(0) scaleX(1); opacity: 0; }
            35% { opacity: 0.85; }
            100% { transform: translateY(-48px) scaleX(1.8); opacity: 0; }
        }

        /* Campana de plata */
        .silver-bell {
            color: #e5e7eb;
            filter: drop-shadow(0 0 18px rgba(243, 229, 171, 0.45));
            transition: transform 0.2s ease;
            transform-origin: top center;
        }
        .silver-bell.ringing {
            animation: ringBell 0.9s ease-in-out;
        }
        @keyframes ringBell {
            0%, 100% { transform: rotate(0deg); }
            15% { transform: rotate(18deg); }
            30% { transform: rotate(-16deg); }
            45% { transform: rotate(12deg); }
            60% { transform: rotate(-9deg); }
            75% { transform: rotate(5deg); }
        }

        /* Confeti / chispas doradas */
        .confetti-piece {
            position: fixed;
            top: -15px;
            width: 10px;
            height: 10px;
            z-index: 9999;
            pointer-events: none;
            animation: fallConfetti linear forwards;
        }
        @keyframes fallConfetti {
            to {
                transform: translateY(105vh) rotate(720deg);
                opacity: 0;
            }
        }

        #gameCanvas {
            touch-action: none;
            display: block;
            width: 100%;
            height: 100%;
        }

        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #120608; }
        ::-webkit-scrollbar-thumb { background: rgba(212, 175, 55, 0.45); border-radius: 10px; }
    </style>
</head>
<body class="relative pb-28">

    <!-- Fondo de nieve sutil -->
    <canvas id="snowCanvas"></canvas>

    <!-- Notificación Toast -->
    <div id="toast" class="fixed top-5 left-1/2 -translate-x-1/2 z-50 px-5 py-2.5 rounded-full bg-[#1a070b] border border-dorado/60 text-dorado-claro text-sm shadow-2xl opacity-0 pointer-events-none transition-all duration-300 flex items-center gap-2">
        <i class="fa-solid fa-sparkles text-dorado"></i>
        <span id="toastText">Mensaje</span>
    </div>

    <div class="relative z-10 max-w-5xl mx-auto px-4 pt-6 md:pt-9">

        <!-- Encabezado -->
        <header class="text-center mb-6">
            <p class="text-xs md:text-sm uppercase tracking-[0.3em] text-dorado-claro/80 mb-2">
                <i class="fa-solid fa-star text-[10px] mr-1 text-dorado"></i>
                Navidad 2026
                <i class="fa-solid fa-star text-[10px] ml-1 text-dorado"></i>
            </p>
            <h1 class="font-serif text-3xl sm:text-4xl md:text-5xl font-bold gold-text-gradient drop-shadow-md">
                Un regalo para ti, Ray
            </h1>
            <p class="text-crema/75 text-sm md:text-base mt-2 max-w-xl mx-auto font-light">
                Un pequeño rincón hecho con mucho cariño para guardar nuestros momentos, planes y lo especial que eres.
            </p>
        </header>

        <!-- Barra de Navegación -->
        <nav class="flex flex-wrap justify-center gap-2 sm:gap-3 mb-7">
            <button onclick="switchSection('juego')" id="tab-juego" class="nav-tab px-4 py-2 rounded-full text-xs sm:text-sm font-medium border border-dorado/40 bg-dorado text-vino-oscuro shadow-lg transition-all flex items-center gap-2">
                <i class="fa-solid fa-football"></i> <span>Rugby #33</span>
            </button>
            <button onclick="switchSection('capsulas')" id="tab-capsulas" class="nav-tab px-4 py-2 rounded-full text-xs sm:text-sm font-medium border border-dorado/30 bg-vino-oscuro/60 text-crema/85 hover:border-dorado transition-all flex items-center gap-2">
                <i class="fa-solid fa-wand-magic-sparkles"></i> <span>Cápsulas</span>
            </button>
            <button onclick="switchSection('expreso')" id="tab-expreso" class="nav-tab px-4 py-2 rounded-full text-xs sm:text-sm font-medium border border-dorado/30 bg-vino-oscuro/60 text-crema/85 hover:border-dorado transition-all flex items-center gap-2">
                <i class="fa-solid fa-train"></i> <span>El Expreso (Fotos)</span>
            </button>
            <button onclick="switchSection('carta')" id="tab-carta" class="nav-tab px-4 py-2 rounded-full text-xs sm:text-sm font-medium border border-dorado/30 bg-vino-oscuro/60 text-crema/85 hover:border-dorado transition-all flex items-center gap-2">
                <i class="fa-solid fa-envelope-open-text"></i> <span>Carta</span>
            </button>
        </nav>

        <!-- =======================================================
             1. JUEGO "RUGBY NAVIDEÑO #33" (3 NIVELES)
        ======================================================== -->
        <section id="section-juego" class="section-panel active">
            <div class="gold-card rounded-3xl p-5 sm:p-7 max-w-2xl mx-auto">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                    <div>
                        <h2 class="font-serif text-2xl sm:text-3xl text-dorado-claro">Rugby Navideño #33</h2>
                        <p id="levelSubtitle" class="text-xs sm:text-sm text-dorado/90 mt-0.5 font-medium">
                            Nivel 1: Calentamiento en la Cancha (Meta: 100 pts)
                        </p>
                    </div>
                    <button onclick="switchSection('expreso')" class="text-xs text-dorado-claro/80 hover:text-dorado underline underline-offset-4 self-start sm:self-center">
                        Ir a El Expreso →
                    </button>
                </div>

                <!-- Indicadores de Nivel, Vidas y Puntuación -->
                <div class="mb-4">
                    <div class="flex flex-wrap justify-between items-center text-xs sm:text-sm font-medium mb-1.5 gap-2">
                        <span class="px-2.5 py-0.5 rounded-full bg-dorado/20 border border-dorado/40 text-dorado-claro text-xs">
                            Nivel <span id="levelDisplay">1</span> / 3
                        </span>
                        <span class="text-crema/85">Vidas: <span id="livesDisplay" class="tracking-widest">❤️❤️❤️</span></span>
                        <span class="text-dorado font-semibold"><span id="scoreDisplay">0</span> / <span id="goalDisplay">100</span> pts</span>
                    </div>
                    <div class="w-full h-3 bg-vino-oscuro/90 rounded-full border border-dorado/30 overflow-hidden">
                        <div id="progressBar" class="h-full bg-gradient-to-r from-dorado-oscuro via-dorado to-dorado-claro transition-all duration-300" style="width: 0%;"></div>
                    </div>
                </div>

                <!-- Canvas del Juego -->
                <div class="relative w-full h-[380px] sm:h-[430px] rounded-2xl overflow-hidden border border-dorado/40 bg-[#0d1912] shadow-inner">
                    <canvas id="gameCanvas"></canvas>

                    <!-- Overlay inicial -->
                    <div id="gameStartOverlay" class="absolute inset-0 bg-vino-oscuro/82 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center z-10">
                        <div class="text-4xl mb-2 tracking-widest">🏉 🏅 🎄 ✨</div>
                        <h3 class="font-serif text-xl sm:text-2xl text-dorado-claro mb-2">¡Salta al campo, Ray!</h3>
                        <p class="text-xs sm:text-sm text-crema/80 max-w-sm mb-5">
                            Supera los <strong>3 niveles</strong> esquivando conos, muñecos de tackle y regalos. Usa ← → (o A/D) para cambiar de carril, ↑ (W) para saltar y ↓ (S) para deslizarte.
                        </p>
                        <button onclick="startGame()" class="gold-btn px-7 py-3 rounded-full font-semibold text-sm flex items-center gap-2">
                            <i class="fa-solid fa-play"></i> Iniciar Partido
                        </button>
                    </div>

                    <!-- Overlay de cambio de nivel -->
                    <div id="levelUpOverlay" class="hidden absolute inset-0 bg-vino-oscuro/88 backdrop-blur-md flex-col items-center justify-center p-6 text-center z-20">
                        <div class="text-4xl mb-2 animate-bounce">🔥❄️🏆</div>
                        <h3 id="levelUpTitle" class="font-serif text-2xl sm:text-3xl gold-text-gradient font-bold mb-2">¡Nivel 2!</h3>
                        <p id="levelUpDesc" class="text-sm text-crema/85 max-w-sm mb-5"></p>
                        <button onclick="continueNextLevel()" class="gold-btn px-7 py-2.5 rounded-full font-semibold text-sm">
                            Seguir corriendo <i class="fa-solid fa-arrow-right ml-1"></i>
                        </button>
                    </div>

                    <!-- Overlay de Game Over -->
                    <div id="gameOverOverlay" class="hidden absolute inset-0 bg-vino-oscuro/90 backdrop-blur-md flex-col items-center justify-center p-6 text-center z-20">
                        <div class="text-4xl mb-2">🤕🏉</div>
                        <h3 class="font-serif text-2xl sm:text-3xl text-dorado-claro font-bold mb-2">¡Tackleado!</h3>
                        <p class="text-sm text-crema/85 max-w-sm mb-5">
                            Llegaste al Nivel <span id="loseLevel" class="text-dorado font-semibold">1</span> con <span id="finalScoreLose" class="text-dorado font-semibold">0</span> puntos.
                        </p>
                        <button onclick="startGame()" class="gold-btn px-6 py-2.5 rounded-full font-semibold text-sm">
                            <i class="fa-solid fa-rotate-right mr-1"></i> Volver a intentar
                        </button>
                    </div>

                    <!-- Overlay de Victoria Final -->
                    <div id="gameWinOverlay" class="hidden absolute inset-0 bg-vino-oscuro/92 backdrop-blur-md flex-col items-center justify-center p-6 text-center z-20">
                        <div class="text-5xl mb-3 animate-bounce">🏆🎄✨</div>
                        <h3 class="font-serif text-2xl sm:text-3xl gold-text-gradient font-bold mb-2">¡TRY NAVIDEÑO!</h3>
                        <p class="text-sm text-crema/85 max-w-sm mb-6">
                            Completaste los 3 niveles y anotaste el try de la victoria. Tu Carta de Navidad especial ya está desbloqueada.
                        </p>
                        <div class="flex flex-wrap justify-center gap-3">
                            <button onclick="unlockAndGoToLetter()" class="gold-btn px-6 py-2.5 rounded-full font-semibold text-sm">
                                Abrir Carta de Navidad <i class="fa-solid fa-envelope-open-text ml-1"></i>
                            </button>
                            <button onclick="switchSection('expreso')" class="px-5 py-2.5 rounded-full border border-dorado/50 text-dorado-claro text-sm hover:bg-dorado/10 transition">
                                Ir a El Expreso
                            </button>
                            <button onclick="startGame()" class="px-5 py-2.5 rounded-full border border-dorado/30 text-crema/80 text-sm hover:bg-dorado/10 transition">
                                Jugar otra vez
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Controles táctiles para móvil -->
                <div class="flex justify-center items-center gap-3 mt-5 sm:hidden">
                    <button id="btnLeft" class="w-14 h-14 rounded-2xl bg-vino-oscuro border border-dorado/50 text-dorado-claro text-lg active:bg-dorado active:text-vino-oscuro transition shadow-lg">
                        <i class="fa-solid fa-chevron-left"></i>
                    </button>
                    <div class="flex flex-col gap-2">
                        <button id="btnJump" class="w-16 h-11 rounded-xl bg-vino-oscuro border border-dorado/50 text-dorado-claro text-xs font-semibold active:bg-dorado active:text-vino-oscuro transition shadow-lg flex items-center justify-center gap-1">
                            <i class="fa-solid fa-chevron-up"></i> Saltar
                        </button>
                        <button id="btnSlide" class="w-16 h-11 rounded-xl bg-vino-oscuro border border-dorado/50 text-dorado-claro text-xs font-semibold active:bg-dorado active:text-vino-oscuro transition shadow-lg flex items-center justify-center gap-1">
                            <i class="fa-solid fa-chevron-down"></i> Bajar
                        </button>
                    </div>
                    <button id="btnRight" class="w-14 h-14 rounded-2xl bg-vino-oscuro border border-dorado/50 text-dorado-claro text-lg active:bg-dorado active:text-vino-oscuro transition shadow-lg">
                        <i class="fa-solid fa-chevron-right"></i>
                    </button>
                </div>
                <p class="hidden sm:block text-center text-xs text-crema/50 mt-4">
                    <i class="fa-solid fa-keyboard mr-1"></i> Flechas ← → (A/D) carril • ↑ (W) saltar • ↓ (S) deslizarse.
                </p>
            </div>
        </section>

        <!-- =======================================================
             2. MÁQUINA DE CÁPSULAS / RULETA DE RAZONES Y PLANES
        ======================================================== -->
        <section id="section-capsulas" class="section-panel">
            <div class="gold-card rounded-3xl p-6 sm:p-10 max-w-2xl mx-auto text-center">
                <h2 class="font-serif text-2xl sm:text-3xl text-dorado-claro mb-2">Esfera de Razones y Planes</h2>
                <p class="text-xs sm:text-sm text-crema/75 mb-8 max-w-md mx-auto">
                    Presiona la esfera o el botón para sacar un mensaje especial, un recuerdo favorito o un plan que nos espera en el 2027.
                </p>

                <div class="flex flex-col items-center justify-center mb-8">
                    <button id="crystalBallBtn" onclick="drawCapsule()" class="crystal-ball w-44 h-44 sm:w-52 sm:h-52 rounded-full flex flex-col items-center justify-center cursor-pointer group">
                        <i class="fa-solid fa-sparkles text-4xl sm:text-5xl text-dorado-claro mb-2 group-hover:scale-110 transition-transform"></i>
                        <span class="font-serif text-sm sm:text-base text-dorado-claro/90 tracking-wide">Tocar esfera</span>
                    </button>
                    <div class="w-32 h-3 bg-gradient-to-r from-dorado-oscuro via-dorado-claro to-dorado-oscuro rounded-full -mt-1.5 shadow-lg opacity-80"></div>
                </div>

                <button onclick="drawCapsule()" class="gold-btn px-7 py-3 rounded-full font-semibold text-sm inline-flex items-center gap-2 mb-8">
                    <i class="fa-solid fa-wand-magic-sparkles"></i> Sacar un deseo
                </button>

                <div id="capsuleResultCard" class="hidden rounded-2xl border border-dorado/50 bg-gradient-to-br from-[#2a0911] to-[#140508] p-6 sm:p-7 shadow-2xl text-left relative overflow-hidden">
                    <div class="absolute -top-6 -right-6 text-7xl text-dorado/10 pointer-events-none">
                        <i class="fa-solid fa-star"></i>
                    </div>
                    <span id="capsuleCategory" class="inline-block px-3 py-1 rounded-full text-[11px] font-semibold uppercase tracking-wider bg-dorado/20 text-dorado-claro border border-dorado/40 mb-3">
                        Categoría
                    </span>
                    <p id="capsuleText" class="font-serif text-lg sm:text-xl text-crema leading-relaxed"></p>
                    <p id="capsuleCounter" class="text-[11px] text-crema/45 mt-4"></p>
                </div>
            </div>
        </section>

        <!-- =======================================================
             3. APARTADO DE FOTOS: "EL EXPRESO DE NAVIDAD" (10 FOTOS)
        ======================================================== -->
        <section id="section-expreso" class="section-panel">
            <!-- Sub-vista A: El Boleto Dorado -->
            <div id="ticketGate" class="gold-card rounded-3xl p-6 sm:p-10 max-w-2xl mx-auto text-center">
                <p class="text-xs uppercase tracking-[0.25em] text-dorado/80 mb-2">Expreso del Polo Norte • 2026</p>
                <h2 class="font-serif text-2xl sm:text-3xl text-dorado-claro mb-3">El Boleto Dorado</h2>
                <p class="text-xs sm:text-sm text-crema/75 max-w-md mx-auto mb-7">
                    Antes de entrar a nuestro recorrido de 10 recuerdos, presenta tu boleto para perforarlo y abordar el tren.
                </p>

                <div id="goldenTicketCard" onclick="punchTicket()" class="golden-ticket max-w-md mx-auto rounded-2xl p-6 sm:p-7 cursor-pointer hover:scale-[1.02] transition-transform text-left">
                    <div class="ticket-punch-mark top-3 right-12"></div>
                    <div class="flex justify-between items-start border-b border-[#3d2206]/30 pb-3 mb-4">
                        <div>
                            <p class="text-[10px] uppercase tracking-[0.2em] font-bold opacity-80">Pase de Primera Clase</p>
                            <h3 class="font-serif text-2xl sm:text-3xl font-bold leading-tight">EL EXPRESO</h3>
                        </div>
                        <i class="fa-solid fa-train text-2xl opacity-80"></i>
                    </div>
                    <div class="flex justify-between items-end">
                        <div>
                            <p class="text-[10px] uppercase tracking-wider font-semibold opacity-75">Pasajero Especial</p>
                            <p class="font-serif text-2xl font-bold tracking-wide">RAY</p>
                        </div>
                        <div class="text-right">
                            <p class="text-[10px] uppercase tracking-wider font-semibold opacity-75">Palabra Secreta</p>
                            <p class="font-mono text-base font-bold tracking-[0.18em] bg-[#3d2206]/10 px-2.5 py-0.5 rounded">CREER / TRY</p>
                        </div>
                    </div>
                    <div class="mt-5 pt-3 border-t border-[#3d2206]/30 flex justify-between items-center text-[11px] font-semibold">
                        <span>N.º 33 • Ida al Polo Norte</span>
                        <span id="ticketCtaText" class="underline">Tocar para perforar ✂️</span>
                    </div>
                </div>
            </div>

            <!-- Sub-vista B: Las Estaciones del Tren (se revela al perforar el boleto) -->
            <div id="trainJourney" class="hidden space-y-8">
                <!-- Barra de progreso de estaciones -->
                <div class="gold-card rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-2 text-dorado-claro text-sm font-serif">
                        <i class="fa-solid fa-train text-dorado"></i>
                        <span>A bordo de El Expreso de Navidad</span>
                    </div>
                    <div class="flex flex-wrap gap-2 text-xs">
                        <a href="#estacion-1" class="px-3 py-1 rounded-full bg-vino-oscuro border border-dorado/30 hover:border-dorado transition">1. Cancha</a>
                        <a href="#estacion-2" class="px-3 py-1 rounded-full bg-vino-oscuro border border-dorado/30 hover:border-dorado transition">2. Favoritos</a>
                        <a href="#estacion-3" class="px-3 py-1 rounded-full bg-vino-oscuro border border-dorado/30 hover:border-dorado transition">3. Álbum</a>
                        <a href="#cabina-chocolate" class="px-3 py-1 rounded-full bg-vino-oscuro border border-dorado/30 hover:border-dorado transition">☕ Cabina</a>
                        <a href="#polo-norte" class="px-3 py-1 rounded-full bg-dorado/20 border border-dorado/50 text-dorado-claro transition">🔔 Campana</a>
                    </div>
                </div>

                <!-- ESTACIÓN 1: Mañanas de entreno / Cancha (3 fotos) -->
                <div id="estacion-1" class="gold-card rounded-3xl p-6 sm:p-8">
                    <div class="mb-6">
                        <span class="text-[11px] uppercase tracking-[0.2em] text-dorado font-semibold">Estación 1 • 3 Fotos</span>
                        <h3 class="font-serif text-2xl sm:text-3xl text-dorado-claro">Mañanas de entreno / Cancha</h3>
                        <p class="text-xs sm:text-sm text-crema/70 mt-1">Rugby, carreras, podios y el slider para comparar la foto real con el personaje animado.</p>
                    </div>

                    <!-- Slider Antes/Después (Foto 1) -->
                    <div class="mb-6">
                        <div class="flex flex-wrap justify-between items-center gap-2 mb-2">
                            <p class="text-xs font-medium text-dorado-claro">Foto 1 — Comparativa: Real vs. Personaje Animado</p>
                            <div class="flex gap-2">
                                <label class="text-[11px] px-2.5 py-1 rounded-full bg-vino-oscuro border border-dorado/40 text-crema cursor-pointer hover:border-dorado">
                                    <i class="fa-solid fa-upload mr-1"></i> Real
                                    <input type="file" accept="image/*" class="hidden" onchange="updateCompareImage('before', event)">
                                </label>
                                <label class="text-[11px] px-2.5 py-1 rounded-full bg-vino-oscuro border border-dorado/40 text-crema cursor-pointer hover:border-dorado">
                                    <i class="fa-solid fa-upload mr-1"></i> Animada
                                    <input type="file" accept="image/*" class="hidden" onchange="updateCompareImage('after', event)">
                                </label>
                            </div>
                        </div>
                        <div class="ba-container w-full h-72 sm:h-80 bg-[#14080b] border border-dorado/40" id="baContainer">
                            <!-- Imagen Antes (Real) -->
                            <img id="baBeforeImg" src="https://placehold.co/900x520/261015/f3e5ab?text=Sube+aqui+la+Foto+Real+de+Ray" alt="Foto real" class="w-full h-full object-cover">
                            <!-- Imagen Después (Animada) -->
                            <div class="ba-after" id="baAfterWrap">
                                <img id="baAfterImg" src="https://placehold.co/900x520/0d2438/67e8f9?text=Sube+aqui+la+Version+Animada+%2333" alt="Versión animada" class="w-full h-full object-cover">
                            </div>
                            <div class="ba-handle" id="baHandle">
                                <div class="ba-knob"><i class="fa-solid fa-left-right"></i></div>
                            </div>
                            <input type="range" min="0" max="100" value="50" id="baSlider" oninput="moveCompareSlider(this.value)" class="absolute inset-0 w-full h-full opacity-0 cursor-ew-resize z-10">
                        </div>
                        <p class="text-[11px] text-crema/50 mt-2 text-center">Desliza de izquierda a derecha para comparar.</p>
                    </div>

                    <!-- Fotos 2 y 3 de la Estación 1 -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5" id="station1Grid"></div>
                </div>

                <!-- ESTACIÓN 2: Momentos favoritos (3 fotos) -->
                <div id="estacion-2" class="gold-card rounded-3xl p-6 sm:p-8">
                    <div class="mb-6">
                        <span class="text-[11px] uppercase tracking-[0.2em] text-dorado font-semibold">Estación 2 • 3 Fotos</span>
                        <h3 class="font-serif text-2xl sm:text-3xl text-dorado-claro">Momentos favoritos</h3>
                        <p class="text-xs sm:text-sm text-crema/70 mt-1">Salidas, risas y recuerdos especiales que siempre quiero guardar. Puedes subir o cambiar cada foto.</p>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-5" id="station2Grid"></div>
                </div>

                <!-- ESTACIÓN 3: El Álbum del Conductor (4 fotos Flip Polaroid) -->
                <div id="estacion-3" class="gold-card rounded-3xl p-6 sm:p-8">
                    <div class="mb-6">
                        <span class="text-[11px] uppercase tracking-[0.2em] text-dorado font-semibold">Estación 3 • 4 Postales Giratorias</span>
                        <h3 class="font-serif text-2xl sm:text-3xl text-dorado-claro">El Álbum del Conductor</h3>
                        <p class="text-xs sm:text-sm text-crema/70 mt-1">Toca cualquier postal para girarla y leer el mensaje secreto en la parte trasera.</p>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5" id="station3Grid"></div>
                </div>

                <!-- LA CABINA DE CHOCOLATE CALIENTE -->
                <div id="cabina-chocolate" class="gold-card rounded-3xl p-6 sm:p-9 text-center relative overflow-hidden">
                    <span class="text-[11px] uppercase tracking-[0.2em] text-dorado font-semibold">Parada Especial</span>
                    <h3 class="font-serif text-2xl sm:text-3xl text-dorado-claro mt-1 mb-2">La Cabina de Chocolate Caliente</h3>
                    <p class="text-xs sm:text-sm text-crema/75 max-w-md mx-auto mb-6">
                        Ponte cómodo mientras miramos la nieve caer por la ventana. Sirve una taza caliente y deja que suene nuestra canción.
                    </p>

                    <div class="flex flex-col items-center justify-center mb-6">
                        <div id="chocolateMug" class="relative w-24 h-20 bg-gradient-to-b from-[#6c1d2f] to-[#3a0812] rounded-b-3xl rounded-t-md border-2 border-dorado/60 flex items-center justify-center shadow-xl mt-6">
                            <!-- Vapor -->
                            <div class="steam"></div>
                            <div class="steam"></div>
                            <div class="steam"></div>
                            <!-- Asa -->
                            <div class="absolute -right-5 top-3 w-6 h-11 border-4 border-dorado/60 rounded-r-full"></div>
                            <i class="fa-solid fa-heart text-dorado-claro/80 text-xl"></i>
                        </div>
                        <div class="w-32 h-2.5 bg-dorado/30 rounded-full mt-1"></div>
                    </div>

                    <button onclick="serveHotChocolate()" class="gold-btn px-7 py-3 rounded-full font-semibold text-sm inline-flex items-center gap-2">
                        <i class="fa-solid fa-mug-hot"></i> Servir chocolate caliente
                    </button>
                    <p id="chocolateMsg" class="text-xs text-dorado-claro/90 mt-4 hidden">
                        ☕ ¡Chocolate servido! Disfruta el calor, la nieve y nuestra canción de fondo.
                    </p>
                </div>

                <!-- EL POLO NORTE: LA CAMPANA DE PLATA -->
                <div id="polo-norte" class="gold-card rounded-3xl p-7 sm:p-10 text-center border-2 border-dorado/40">
                    <span class="text-[11px] uppercase tracking-[0.2em] text-dorado font-semibold">Última Parada • El Polo Norte</span>
                    <h3 class="font-serif text-2xl sm:text-4xl gold-text-gradient font-bold mt-1 mb-2">La Campana de Plata</h3>
                    <p class="text-xs sm:text-sm text-crema/80 max-w-md mx-auto mb-7">
                        "La campana solo suena para los que creen..." Toca la campana para escucharla y desbloquear tu Carta de Navidad.
                    </p>

                    <button onclick="ringSilverBell()" class="group inline-flex flex-col items-center cursor-pointer focus:outline-none">
                        <i id="silverBellIcon" class="fa-solid fa-bell silver-bell text-7xl sm:text-8xl mb-4 group-hover:scale-105 transition-transform"></i>
                        <span class="gold-btn px-7 py-3 rounded-full font-semibold text-sm">
                            Tocar la Campana ✨
                        </span>
                    </button>
                </div>
            </div>
        </section>

        <!-- =======================================================
             4. CARTA DE NAVIDAD
        ======================================================== -->
        <section id="section-carta" class="section-panel">
            <div class="gold-card rounded-3xl p-6 sm:p-10 max-w-2xl mx-auto">
                <div class="text-center mb-6">
                    <h2 class="font-serif text-2xl sm:text-3xl text-dorado-claro">Carta de Navidad</h2>
                    <p class="text-xs sm:text-sm text-crema/70 mt-1">
                        Haz clic en el sobre para abrir y leer tu mensaje.
                    </p>
                </div>

                <div id="envelopeContainer" class="cursor-pointer max-w-md mx-auto mb-6" onclick="toggleEnvelope()">
                    <div class="relative bg-gradient-to-b from-[#4e0b18] to-[#2e060e] border border-dorado/50 rounded-xl p-6 text-center shadow-2xl">
                        <div class="py-8 flex flex-col items-center justify-center">
                            <div class="w-16 h-16 rounded-full bg-gradient-to-br from-dorado-claro via-dorado to-dorado-oscuro flex items-center justify-center text-vino-oscuro text-2xl shadow-lg mb-4">
                                <i class="fa-solid fa-heart"></i>
                            </div>
                            <p class="font-serif text-xl text-dorado-claro">Para: Ray</p>
                            <p id="envelopeHint" class="text-xs text-crema/60 mt-2">
                                <i class="fa-regular fa-hand-pointer mr-1"></i> Toca aquí para abrir el sobre
                            </p>
                        </div>
                    </div>
                </div>

                <div id="letterPaper" class="hidden bg-[#fdf8f0] text-[#2a1417] rounded-2xl p-6 sm:p-9 shadow-2xl border-2 border-dorado/60">
                    <div class="flex justify-between items-center border-b border-dorado/30 pb-3 mb-5">
                        <span class="font-serif italic text-vino text-sm">24 de diciembre de 2026</span>
                        <button onclick="toggleEditLetter()" id="editLetterBtn" class="text-xs px-3 py-1.5 rounded-full bg-vino/10 text-vino hover:bg-vino hover:text-crema transition font-medium flex items-center gap-1.5">
                            <i class="fa-solid fa-pen"></i> Editar carta
                        </button>
                    </div>

                    <div id="letterReadView" class="font-serif text-base sm:text-lg leading-relaxed whitespace-pre-line"></div>

                    <div id="letterEditView" class="hidden">
                        <textarea id="letterTextarea" rows="10" class="w-full p-3 rounded-xl border border-vino/30 bg-white text-[#2a1417] text-sm font-sans leading-relaxed focus:outline-none focus:border-vino"></textarea>
                        <div class="flex justify-end gap-2 mt-3">
                            <button onclick="toggleEditLetter()" class="px-4 py-2 rounded-full text-xs border border-vino/30 text-vino hover:bg-vino/5">
                                Cancelar
                            </button>
                            <button onclick="saveLetter()" class="px-5 py-2 rounded-full text-xs bg-vino text-dorado-claro hover:bg-vino-claro font-medium">
                                Guardar cambios
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </div>

    <!-- =======================================================
         REPRODUCTOR FLOTANTE DE MÚSICA
    ======================================================== -->
    <div class="fixed bottom-4 left-1/2 -translate-x-1/2 w-[94%] max-w-xl z-40">
        <div class="gold-card rounded-2xl px-4 py-3 flex items-center justify-between gap-3 border border-dorado/50 shadow-2xl">
            <div class="flex items-center gap-3 min-w-0">
                <button id="playPauseBtn" onclick="toggleAudio()" class="w-10 h-10 shrink-0 rounded-full gold-btn flex items-center justify-center text-vino-oscuro text-sm">
                    <i id="playPauseIcon" class="fa-solid fa-play ml-0.5"></i>
                </button>
                <div class="min-w-0">
                    <p class="text-[10px] uppercase tracking-wider text-dorado font-semibold flex items-center gap-1.5">
                        <i class="fa-solid fa-music"></i> Nuestra Canción
                    </p>
                    <p id="songTitleDisplay" class="text-xs sm:text-sm text-crema truncate font-medium">
                        Nuestra canción especial
                    </p>
                </div>
            </div>
            <div class="flex items-center gap-2 shrink-0">
                <input type="file" id="audioFileInput" accept="audio/*" class="hidden">
                <label for="audioFileInput" title="Cargar archivo MP3" class="px-2.5 py-1.5 rounded-lg bg-vino-oscuro/80 border border-dorado/40 text-dorado-claro text-xs cursor-pointer hover:bg-dorado/20 transition flex items-center gap-1">
                    <i class="fa-solid fa-upload"></i> <span class="hidden sm:inline">MP3</span>
                </label>
                <a id="songExternalLink" href="https://open.spotify.com/" target="_blank" rel="noopener noreferrer" title="Escuchar en Spotify / YouTube" class="px-2.5 py-1.5 rounded-lg bg-vino-oscuro/80 border border-dorado/40 text-dorado-claro text-xs hover:bg-dorado/20 transition flex items-center gap-1">
                    <i class="fa-brands fa-spotify"></i> <span class="hidden sm:inline">Abrir</span>
                </a>
            </div>
        </div>
        <audio id="bgAudio" loop></audio>
    </div>

    <script>
        /* =====================================================================
           ZONA DE PERSONALIZACIÓN RÁPIDA (Edita aquí tus textos y canción)
        ===================================================================== */
        const CONFIG_CANCION = {
            titulo: "Nuestra canción especial ❤️",
            enlaceExterno: "https://open.spotify.com/"
        };

        const CARTA_POR_DEFECTO = `Querido Ray,

Quise hacerte algo diferente esta Navidad, un pequeño rincón que puedas abrir cuando quieras recordar lo especial que eres para mí.

Gracias por cada risa, por los entrenamientos, por la música compartida, las pláticas largas y por coincidir conmigo este año. A tu lado hasta los días más simples se vuelven recuerdos favoritos.

Deseo de corazón que esta Navidad esté llena de paz, salud y cosas bonitas para ti, y que el 2027 nos traiga muchísimas metas cumplidas, kilómetros nuevos por correr y momentos inolvidables juntos.

Con todo mi cariño,
Feliz Navidad ✨`;

        const CAPSULAS_DATA = [
            { categoria: "Razón especial", texto: "Por la forma en que siempre logras sacarme una sonrisa incluso en los días pesados." },
            { categoria: "Razón especial", texto: "Por tu disciplina y las ganas que le pones a todo lo que haces; siempre inspiras." },
            { categoria: "Razón especial", texto: "Porque contigo se puede hablar de cualquier cosa durante horas sin aburrirse." },
            { categoria: "Razón especial", texto: "Por tu energía bonita y lo auténtico que eres en todo momento." },
            { categoria: "Recuerdo favorito", texto: "Cada vez que hemos salido a correr y terminamos riéndonos del cansancio." },
            { categoria: "Recuerdo favorito", texto: "Las pláticas interminables acompañadas de buena música o un buen café." },
            { categoria: "Recuerdo favorito", texto: "Esos entrenamientos en los que el tiempo se pasó volando." },
            { categoria: "Recuerdo favorito", texto: "Todas las veces que una canción nueva nos hizo pensar en el otro." },
            { categoria: "Plan 2027", texto: "Ir juntos a una carrera nueva y celebrar la medalla al terminar." },
            { categoria: "Plan 2027", texto: "Un día de concierto o festival cantando nuestras canciones favoritas." },
            { categoria: "Plan 2027", texto: "Más tardes de entrenar y probar lugares ricos de café después." },
            { categoria: "Plan 2027", texto: "Una escapada de fin de semana para descansar, reír y tomar mil fotos." }
        ];

        // Textos iniciales para las 9 fotos editables (Estación 1 tiene 2 + el slider = 3; Estación 2 tiene 3; Estación 3 tiene 4 = 10 total)
        const STATION_SLOTS = {
            s1: [
                { id: 's1_2', title: 'Foto 2 — Día de partido', note: 'Tu entrega en cada jugada siempre se nota.' },
                { id: 's1_3', title: 'Foto 3 — Podio / Meta', note: '¡Una medalla más bien ganada!' }
            ],
            s2: [
                { id: 's2_1', title: 'Foto 4 — Risas', note: 'De esos momentos que se quedan grabados.' },
                { id: 's2_2', title: 'Foto 5 — Salida especial', note: 'La mejor compañía para cualquier plan.' },
                { id: 's2_3', title: 'Foto 6 — Recuerdo 2026', note: 'Un día simple que se volvió favorito.' }
            ],
            s3: [
                { id: 's3_1', title: 'Foto 7', backMsg: 'Gracias por estar en las buenas y en las no tan buenas. ✨' },
                { id: 's3_2', title: 'Foto 8', backMsg: 'Admiro muchísimo tu constancia y tu corazón. 💛' },
                { id: 's3_3', title: 'Foto 9', backMsg: 'Por muchísimas más aventuras juntos en el 2027. 🎄' },
                { id: 's3_4', title: 'Foto 10', backMsg: 'Siempre vas a ser alguien muy especial para mí. ❤️' }
            ]
        };

        /* =====================================================================
           UTILIDADES Y AUDIO (Web Audio API para silbato y campana)
        ===================================================================== */
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastText').textContent = msg;
            toast.classList.remove('opacity-0', 'pointer-events-none');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                toast.classList.add('opacity-0', 'pointer-events-none');
            }, 2600);
        }

        function switchSection(sectionId) {
            document.querySelectorAll('.section-panel').forEach(p => p.classList.remove('active'));
            document.getElementById('section-' + sectionId).classList.add('active');

            document.querySelectorAll('.nav-tab').forEach(btn => {
                btn.classList.remove('bg-dorado', 'text-vino-oscuro', 'shadow-lg', 'border-dorado/40');
                btn.classList.add('bg-vino-oscuro/60', 'text-crema/85', 'border-dorado/30');
            });
            const activeTab = document.getElementById('tab-' + sectionId);
            activeTab.classList.remove('bg-vino-oscuro/60', 'text-crema/85', 'border-dorado/30');
            activeTab.classList.add('bg-dorado', 'text-vino-oscuro', 'shadow-lg', 'border-dorado/40');

            if (sectionId === 'juego') resizeGameCanvas();
        }

        function playTrainWhistle() {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const now = ctx.currentTime;
                [523.25, 659.25].forEach(freq => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now);
                    gain.gain.setValueAtTime(0.001, now);
                    gain.gain.linearRampToValueAtTime(0.14, now + 0.08);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.85);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(now);
                    osc.stop(now + 0.9);
                });
            } catch (e) {}
        }

        function playSilverBellSound() {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const now = ctx.currentTime;
                [1396.91, 2093.0, 2793.83].forEach((freq, i) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(freq, now);
                    gain.gain.setValueAtTime(0.18 / (i + 1), now);
                    gain.gain.exponentialRampToValueAtTime(0.0008, now + 2.2);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(now);
                    osc.stop(now + 2.3);
                });
            } catch (e) {}
        }

        function launchConfetti(count = 45) {
            const colors = ['#d4af37', '#f3e5ab', '#ffffff', '#6c1d2f'];
            for (let i = 0; i < count; i++) {
                const piece = document.createElement('div');
                piece.className = 'confetti-piece';
                piece.style.left = Math.random() * 100 + 'vw';
                piece.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                piece.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
                piece.style.animationDuration = (Math.random() * 2 + 2) + 's';
                document.body.appendChild(piece);
                setTimeout(() => piece.remove(), 4200);
            }
        }

        /* =====================================================================
           FONDO DE NIEVE
        ===================================================================== */
        const snowCanvas = document.getElementById('snowCanvas');
        const snowCtx = snowCanvas.getContext('2d');
        let snowflakes = [];
        let snowIntensity = 1;

        function resizeSnow() {
            snowCanvas.width = window.innerWidth;
            snowCanvas.height = window.innerHeight;
        }
        window.addEventListener('resize', () => {
            resizeSnow();
            resizeGameCanvas();
        });
        resizeSnow();

        for (let i = 0; i < 75; i++) {
            snowflakes.push({
                x: Math.random() * snowCanvas.width,
                y: Math.random() * snowCanvas.height,
                r: Math.random() * 2.2 + 0.6,
                speed: Math.random() * 0.7 + 0.25,
                drift: Math.random() * 0.5 - 0.25,
                alpha: Math.random() * 0.45 + 0.15
            });
        }

        function animateSnow() {
            snowCtx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);
            snowflakes.forEach(f => {
                snowCtx.beginPath();
                snowCtx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                snowCtx.fillStyle = `rgba(243, 229, 171, ${f.alpha})`;
                snowCtx.fill();
                f.y += f.speed * snowIntensity;
                f.x += f.drift * snowIntensity;
                if (f.y > snowCanvas.height) {
                    f.y = -5;
                    f.x = Math.random() * snowCanvas.width;
                }
                if (f.x > snowCanvas.width) f.x = 0;
                if (f.x < 0) f.x = snowCanvas.width;
            });
            requestAnimationFrame(animateSnow);
        }
        animateSnow();

        /* =====================================================================
           1. JUEGO "RUGBY NAVIDEÑO #33" (3 NIVELES, ESTILO SUBWAY SURFERS)
        ===================================================================== */
        const gameCanvas = document.getElementById('gameCanvas');
        const gCtx = gameCanvas.getContext('2d');

        const LEVELS = {
            1: { name: 'Calentamiento en la Cancha', goal: 100, speed: 0.011, spawnRate: 52, skyTop: '#09030b', skyBot: '#3a141e' },
            2: { name: 'Medio Tiempo Nevado', goal: 200, speed: 0.0145, spawnRate: 42, skyTop: '#06111c', skyBot: '#1b3145' },
            3: { name: 'Final en el Polo Norte', goal: 300, speed: 0.018, spawnRate: 34, skyTop: '#0f0419', skyBot: '#4a1228' }
        };

        let currentLevel = 1;
        let gameRunning = false;
        let score = 0;
        let lives = 3;
        let roadOffset = 0;
        let spawnTimer = 0;
        let animFrame = 0;
        let entities = [];
        let floatingTexts = [];
        let hurtFlash = 0;

        let player = {
            targetLane: 0,
            lanePos: 0,
            jumpY: 0,
            jumpVel: 0,
            isJumping: false,
            slideTimer: 0
        };

        const COLLECTIBLES = [
            { emoji: '🏉', points: 10 },
            { emoji: '🏅', points: 15 },
            { emoji: '👟', points: 10 },
            { emoji: '⭐', points: 15 }
        ];
        const OBSTACLES = [
            { type: 'cone', jumpable: true },
            { type: 'tackle', jumpable: true },
            { type: 'gift', jumpable: false }
        ];

        function resizeGameCanvas() {
            const parent = gameCanvas.parentElement;
            if (!parent) return;
            const rect = parent.getBoundingClientRect();
            if (rect.width === 0 || rect.height === 0) return;
            gameCanvas.width = rect.width;
            gameCanvas.height = rect.height;
        }
        resizeGameCanvas();

        function startGame() {
            resizeGameCanvas();
            currentLevel = 1;
            score = 0;
            lives = 3;
            spawnTimer = 0;
            roadOffset = 0;
            entities = [];
            floatingTexts = [];
            hurtFlash = 0;
            snowIntensity = 1;
            player = { targetLane: 0, lanePos: 0, jumpY: 0, jumpVel: 0, isJumping: false, slideTimer: 0 };
            gameRunning = true;
            updateScoreUI();
            ['gameStartOverlay', 'gameOverOverlay', 'gameWinOverlay', 'levelUpOverlay'].forEach(id => {
                const el = document.getElementById(id);
                el.classList.add('hidden');
                el.classList.remove('flex');
            });
            gameLoop();
        }

        function continueNextLevel() {
            document.getElementById('levelUpOverlay').classList.add('hidden');
            document.getElementById('levelUpOverlay').classList.remove('flex');
            entities = [];
            spawnTimer = 0;
            gameRunning = true;
            updateScoreUI();
            gameLoop();
        }

        function updateScoreUI() {
            const lvl = LEVELS[currentLevel];
            document.getElementById('levelDisplay').textContent = currentLevel;
            document.getElementById('levelSubtitle').textContent = `Nivel ${currentLevel}: ${lvl.name} (Meta: ${lvl.goal} pts)`;
            document.getElementById('goalDisplay').textContent = lvl.goal;
            document.getElementById('scoreDisplay').textContent = score;
            document.getElementById('livesDisplay').textContent = '❤️'.repeat(Math.max(0, lives)) + '🖤'.repeat(Math.max(0, 3 - lives));
            const pct = Math.min(100, (score / 300) * 100);
            document.getElementById('progressBar').style.width = `${pct}%`;
        }

        function project(lane, z) {
            const w = gameCanvas.width;
            const h = gameCanvas.height;
            const horizonY = h * 0.30;
            const groundH = h - horizonY;
            const easeZ = Math.pow(z, 1.8);
            const y = horizonY + easeZ * groundH;
            const scale = 0.20 + easeZ * 0.95;
            const roadHalfWidth = w * (0.09 + easeZ * 0.42);
            const x = w / 2 + lane * (roadHalfWidth * 0.66);
            return { x, y, scale, roadHalfWidth, horizonY };
        }

        function drawRugbyBackground() {
            const w = gameCanvas.width;
            const h = gameCanvas.height;
            const horizonY = h * 0.30;
            const lvl = LEVELS[currentLevel];

            // Cielo nocturno adaptado al nivel
            const skyGrad = gCtx.createLinearGradient(0, 0, 0, horizonY);
            skyGrad.addColorStop(0, lvl.skyTop);
            skyGrad.addColorStop(1, lvl.skyBot);
            gCtx.fillStyle = skyGrad;
            gCtx.fillRect(0, 0, w, horizonY);

            // Estrellas
            gCtx.fillStyle = currentLevel === 3 ? '#ffd95a' : 'rgba(243, 229, 171, 0.78)';
            for (let i = 0; i < (currentLevel === 3 ? 34 : 22); i++) {
                const sx = (i * 73) % w;
                const sy = (i * 29) % (horizonY * 0.85);
                gCtx.beginPath();
                gCtx.arc(sx, sy, i % 3 === 0 ? 1.9 : 1, 0, Math.PI * 2);
                gCtx.fill();
            }

            // Luna cálida
            gCtx.beginPath();
            gCtx.arc(w * 0.82, horizonY * 0.35, 18, 0, Math.PI * 2);
            gCtx.fillStyle = '#fdf8f0';
            gCtx.shadowColor = '#f3e5ab';
            gCtx.shadowBlur = 18;
            gCtx.fill();
            gCtx.shadowBlur = 0;

            // Postes H de rugby con luces doradas
            drawGoalPost(w * 0.5, horizonY + 2, 0.9);
            drawGoalPost(w * 0.17, horizonY + 4, 0.45);
            drawGoalPost(w * 0.83, horizonY + 4, 0.45);

            // Césped de rugby
            const grassGrad = gCtx.createLinearGradient(0, horizonY, 0, h);
            grassGrad.addColorStop(0, currentLevel === 2 ? '#16352e' : '#102b1a');
            grassGrad.addColorStop(1, currentLevel === 2 ? '#235247' : '#1a472a');
            gCtx.fillStyle = grassGrad;
            gCtx.fillRect(0, horizonY, w, h - horizonY);

            // Franjas del campo
            for (let i = 0; i < 10; i++) {
                const z1 = ((i / 10) + roadOffset) % 1;
                const z2 = (((i + 0.5) / 10) + roadOffset) % 1;
                if (z1 < z2) {
                    const p1 = project(0, z1);
                    const p2 = project(0, z2);
                    gCtx.fillStyle = 'rgba(255, 255, 255, 0.05)';
                    gCtx.fillRect(0, p1.y, w, p2.y - p1.y);
                }
            }

            // Líneas horizontales blancas
            gCtx.strokeStyle = 'rgba(253, 248, 240, 0.45)';
            gCtx.lineWidth = 2;
            for (let i = 0; i < 4; i++) {
                const z = ((i / 4) + roadOffset) % 1;
                const p = project(0, z);
                gCtx.beginPath();
                gCtx.moveTo(w / 2 - p.roadHalfWidth, p.y);
                gCtx.lineTo(w / 2 + p.roadHalfWidth, p.y);
                gCtx.stroke();
            }

            // Líneas de carriles
            const drawLaneLine = (ratio, color, width) => {
                const t = project(0, 0);
                const b = project(0, 1);
                gCtx.strokeStyle = color;
                gCtx.lineWidth = width;
                gCtx.beginPath();
                gCtx.moveTo(w / 2 + ratio * t.roadHalfWidth, t.y);
                gCtx.lineTo(w / 2 + ratio * b.roadHalfWidth, b.y);
                gCtx.stroke();
            };
            drawLaneLine(-1, 'rgba(243, 229, 171, 0.78)', 3);
            drawLaneLine(1, 'rgba(243, 229, 171, 0.78)', 3);
            drawLaneLine(-0.33, 'rgba(255, 255, 255, 0.35)', 2);
            drawLaneLine(0.33, 'rgba(255, 255, 255, 0.35)', 2);

            // Pinos nevados y vallas navideñas
            for (let i = 0; i < 6; i++) {
                const z = ((i / 6) + roadOffset) % 1;
                const p = project(0, z);
                const treeSize = 18 + p.scale * 38;
                drawPineTree(w / 2 - p.roadHalfWidth - treeSize * 0.65, p.y, treeSize);
                drawPineTree(w / 2 + p.roadHalfWidth + treeSize * 0.65, p.y, treeSize);
            }

            // Nieve intensa dentro del campo en nivel 2 y 3
            if (currentLevel >= 2) {
                gCtx.fillStyle = currentLevel === 3 ? 'rgba(243, 229, 171, 0.8)' : 'rgba(255, 255, 255, 0.75)';
                for (let i = 0; i < 18; i++) {
                    const nx = ((i * 59 + animFrame * 1.6) % w);
                    const ny = ((i * 43 + animFrame * 3.8) % h);
                    gCtx.beginPath();
                    gCtx.arc(nx, ny, currentLevel === 3 ? 2.2 : 1.7, 0, Math.PI * 2);
                    gCtx.fill();
                }
            }
        }

        function drawGoalPost(cx, baseY, scale) {
            const postH = 68 * scale;
            const postW = 36 * scale;
            const barY = baseY - postH * 0.38;
            gCtx.save();
            gCtx.strokeStyle = '#f3e5ab';
            gCtx.lineWidth = Math.max(2, 4 * scale);
            gCtx.beginPath();
            gCtx.moveTo(cx - postW / 2, baseY);
            gCtx.lineTo(cx - postW / 2, baseY - postH);
            gCtx.moveTo(cx + postW / 2, baseY);
            gCtx.lineTo(cx + postW / 2, baseY - postH);
            gCtx.moveTo(cx - postW / 2, barY);
            gCtx.lineTo(cx + postW / 2, barY);
            gCtx.stroke();

            for (let i = 0; i <= 5; i++) {
                const lx = (cx - postW / 2) + (postW / 5) * i;
                const pulse = Math.sin(animFrame * 0.1 + i) > 0;
                gCtx.fillStyle = pulse ? '#ffd95a' : '#d4af37';
                gCtx.beginPath();
                gCtx.arc(lx, barY, Math.max(1.8, 3 * scale), 0, Math.PI * 2);
                gCtx.fill();
            }
            gCtx.restore();
        }

        function drawPineTree(x, baseY, size) {
            gCtx.save();
            gCtx.fillStyle = '#3a2216';
            gCtx.fillRect(x - size * 0.08, baseY - size * 0.15, size * 0.16, size * 0.18);
            gCtx.fillStyle = '#123823';
            gCtx.beginPath();
            gCtx.moveTo(x, baseY - size);
            gCtx.lineTo(x - size * 0.42, baseY - size * 0.15);
            gCtx.lineTo(x + size * 0.42, baseY - size * 0.15);
            gCtx.closePath();
            gCtx.fill();
            gCtx.fillStyle = '#fdf8f0';
            gCtx.beginPath();
            gCtx.moveTo(x, baseY - size);
            gCtx.lineTo(x - size * 0.16, baseY - size * 0.65);
            gCtx.lineTo(x + size * 0.16, baseY - size * 0.65);
            gCtx.closePath();
            gCtx.fill();
            gCtx.restore();
        }

        // Personaje adaptado: cabello chino negro, jersey azul marino/negro con detalles cian y #33, mangas azules, rodilleras, guantes, tacos azul/rojo/cian, medalla dorada y balón blanco con líneas azul/negro
        function drawPlayer() {
            const p = project(player.lanePos, 0.90);
            const x = p.x;
            const groundY = p.y;
            const isSliding = player.slideTimer > 0;
            const y = groundY - player.jumpY;

            gCtx.save();
            const shadowScale = Math.max(0.4, 1 - player.jumpY / 110);
            gCtx.fillStyle = 'rgba(0, 0, 0, 0.48)';
            gCtx.beginPath();
            gCtx.ellipse(x, groundY + 6, 26 * shadowScale, 8 * shadowScale, 0, 0, Math.PI * 2);
            gCtx.fill();

            const stride = Math.sin(animFrame * 0.28) * (player.isJumping ? 2 : 9);
            const bob = isSliding ? 14 : Math.abs(Math.cos(animFrame * 0.28)) * 3;
            const torsoY = y - 56 + bob;

            // Piernas
            gCtx.strokeStyle = '#c68642';
            gCtx.lineWidth = 9;
            gCtx.lineCap = 'round';
            gCtx.beginPath();
            gCtx.moveTo(x - 10, torsoY + 34);
            gCtx.lineTo(x - 12, y - 6 + (isSliding ? 6 : stride));
            gCtx.stroke();
            gCtx.beginPath();
            gCtx.moveTo(x + 10, torsoY + 34);
            gCtx.lineTo(x + 12, y - 6 - (isSliding ? 6 : stride));
            gCtx.stroke();

            // Rodilleras negras
            gCtx.fillStyle = '#111827';
            gCtx.beginPath();
            gCtx.ellipse(x - 11, torsoY + 43 + (isSliding ? 2 : stride * 0.35), 6.5, 5, 0, 0, Math.PI * 2);
            gCtx.ellipse(x + 11, torsoY + 43 - (isSliding ? 2 : stride * 0.35), 6.5, 5, 0, 0, Math.PI * 2);
            gCtx.fill();

            // Tacos azul / rojo / cian
            const drawCleat = (cx, cy) => {
                gCtx.fillStyle = '#0f3460';
                gCtx.fillRect(cx, cy, 13, 7);
                gCtx.fillStyle = '#e11d48';
                gCtx.fillRect(cx + 2, cy, 5, 4);
                gCtx.fillStyle = '#22d3ee';
                gCtx.fillRect(cx + 8, cy + 3, 4, 3);
            };
            drawCleat(x - 18, y - 8 + (isSliding ? 6 : stride));
            drawCleat(x + 5, y - 8 - (isSliding ? 6 : stride));

            // Short negro
            gCtx.fillStyle = '#111318';
            gCtx.beginPath();
            gCtx.roundRect(x - 18, torsoY + 26, 36, 16, 5);
            gCtx.fill();

            // Jersey azul marino/negro con detalles cian
            gCtx.fillStyle = '#0b1b33';
            gCtx.beginPath();
            gCtx.roundRect(x - 22, torsoY, 44, 34, 8);
            gCtx.fill();
            gCtx.strokeStyle = '#22d3ee';
            gCtx.lineWidth = 1.6;
            gCtx.stroke();

            // Detalles cian en hombros
            gCtx.fillStyle = '#0284c7';
            gCtx.fillRect(x - 21, torsoY + 3, 12, 5);
            gCtx.fillRect(x + 9, torsoY + 3, 12, 5);

            // Listón rojo de la medalla dorada al cuello
            gCtx.strokeStyle = '#b91c1c';
            gCtx.lineWidth = 3;
            gCtx.beginPath();
            gCtx.moveTo(x - 8, torsoY);
            gCtx.lineTo(x + 8, torsoY);
            gCtx.stroke();

            // Número 33 bien visible en la espalda
            gCtx.fillStyle = '#f8fafc';
            gCtx.font = 'bold 18px "Inter", sans-serif';
            gCtx.textAlign = 'center';
            gCtx.textBaseline = 'middle';
            gCtx.fillText('33', x, torsoY + 21);

            // Mangas de compresión azules + guantes negros
            gCtx.strokeStyle = '#0ea5e9';
            gCtx.lineWidth = 7.5;
            gCtx.beginPath();
            gCtx.moveTo(x - 22, torsoY + 8);
            gCtx.lineTo(x - 30, torsoY + 22 - stride * 0.65);
            gCtx.stroke();
            gCtx.beginPath();
            gCtx.moveTo(x + 22, torsoY + 8);
            gCtx.lineTo(x + 30, torsoY + 20);
            gCtx.stroke();

            gCtx.fillStyle = '#111827';
            gCtx.beginPath();
            gCtx.arc(x - 30, torsoY + 23 - stride * 0.65, 4.5, 0, Math.PI * 2);
            gCtx.arc(x + 30, torsoY + 21, 4.5, 0, Math.PI * 2);
            gCtx.fill();

            // Balón de rugby blanco con líneas azul/negro
            gCtx.save();
            gCtx.translate(x + 28, torsoY + 20);
            gCtx.rotate(0.45);
            gCtx.fillStyle = '#f8fafc';
            gCtx.beginPath();
            gCtx.ellipse(0, 0, 12.5, 7.8, 0, 0, Math.PI * 2);
            gCtx.fill();
            gCtx.strokeStyle = '#0284c7';
            gCtx.lineWidth = 1.8;
            gCtx.beginPath();
            gCtx.ellipse(0, 0, 12.5, 7.8, 0, 0, Math.PI * 2);
            gCtx.stroke();
            gCtx.strokeStyle = '#111827';
            gCtx.lineWidth = 1.5;
            gCtx.beginPath();
            gCtx.moveTo(-7, 0);
            gCtx.lineTo(7, 0);
            gCtx.stroke();
            gCtx.restore();

            // Cabeza y cabello chino/rizado negro
            const headY = torsoY - 14;
            gCtx.fillStyle = '#c68642';
            gCtx.beginPath();
            gCtx.arc(x, headY, 13, 0, Math.PI * 2);
            gCtx.fill();

            gCtx.fillStyle = '#141110';
            [[-10,-6,6.5],[10,-6,6.5],[-6,-12,7],[0,-14,7.5],[6,-12,7],[-11,0,5.5],[11,0,5.5],[-5,-5,6.5],[5,-5,6.5],[0,-7,7]]
                .forEach(([cx, cy, cr]) => {
                    gCtx.beginPath();
                    gCtx.arc(x + cx, headY + cy, cr, 0, Math.PI * 2);
                    gCtx.fill();
                });

            gCtx.restore();
        }

        function drawEntity(ent) {
            const p = project(ent.lane, ent.z);
            const s = p.scale;
            gCtx.save();
            if (ent.kind === 'collectible') {
                const floatY = Math.sin(animFrame * 0.12 + ent.z * 6) * 6 * s;
                gCtx.font = `${Math.round(30 * s)}px sans-serif`;
                gCtx.textAlign = 'center';
                gCtx.textBaseline = 'middle';
                gCtx.shadowColor = '#f3e5ab';
                gCtx.shadowBlur = 12;
                gCtx.fillText(ent.emoji, p.x, p.y - 24 * s + floatY);
            } else {
                if (ent.type === 'cone') {
                    const cw = 26 * s, ch = 34 * s;
                    gCtx.fillStyle = '#ff6b1a';
                    gCtx.beginPath();
                    gCtx.moveTo(p.x, p.y - ch);
                    gCtx.lineTo(p.x - cw / 2, p.y);
                    gCtx.lineTo(p.x + cw / 2, p.y);
                    gCtx.closePath();
                    gCtx.fill();
                    gCtx.fillStyle = '#fdf8f0';
                    gCtx.fillRect(p.x - cw * 0.25, p.y - ch * 0.45, cw * 0.5, ch * 0.16);
                } else if (ent.type === 'tackle') {
                    const tw = 34 * s, th = 50 * s;
                    gCtx.fillStyle = '#6c1d2f';
                    gCtx.beginPath();
                    gCtx.roundRect(p.x - tw / 2, p.y - th, tw, th, 8 * s);
                    gCtx.fill();
                    gCtx.strokeStyle = '#d4af37';
                    gCtx.lineWidth = Math.max(1.5, 2.5 * s);
                    gCtx.stroke();
                    gCtx.fillStyle = '#fdf8f0';
                    gCtx.fillRect(p.x - tw / 2, p.y - th * 0.55, tw, th * 0.14);
                } else {
                    const gw = 38 * s, gh = 42 * s;
                    gCtx.fillStyle = '#8b0000';
                    gCtx.fillRect(p.x - gw / 2, p.y - gh, gw, gh);
                    gCtx.fillStyle = '#d4af37';
                    gCtx.fillRect(p.x - gw * 0.12, p.y - gh, gw * 0.24, gh);
                    gCtx.fillRect(p.x - gw / 2, p.y - gh * 0.58, gw, gh * 0.18);
                }
            }
            gCtx.restore();
        }

        function spawnWave() {
            const lanes = [-1, 0, 1];
            const colLane = lanes[Math.floor(Math.random() * lanes.length)];
            const colData = COLLECTIBLES[Math.floor(Math.random() * COLLECTIBLES.length)];
            entities.push({ kind: 'collectible', lane: colLane, z: 0.02, emoji: colData.emoji, points: colData.points });

            const rem = lanes.filter(l => l !== colLane);
            const obsLane = rem[Math.floor(Math.random() * rem.length)];
            const obsData = OBSTACLES[Math.floor(Math.random() * OBSTACLES.length)];
            entities.push({ kind: 'obstacle', lane: obsLane, z: 0.02, type: obsData.type, jumpable: obsData.jumpable });
        }

        function playerJump() {
            if (!gameRunning || player.isJumping) return;
            player.isJumping = true;
            player.slideTimer = 0;
            player.jumpVel = 12.8;
        }
        function playerSlide() {
            if (!gameRunning || player.isJumping) return;
            player.slideTimer = 28;
        }
        function playerMove(dir) {
            if (!gameRunning) return;
            player.targetLane = Math.max(-1, Math.min(1, player.targetLane + dir));
        }

        function gameLoop() {
            if (!gameRunning) return;
            const lvl = LEVELS[currentLevel];
            animFrame++;
            roadOffset = (roadOffset + lvl.speed * 1.45) % 1;

            player.lanePos += (player.targetLane - player.lanePos) * 0.22;
            if (player.isJumping) {
                player.jumpY += player.jumpVel;
                player.jumpVel -= 0.72;
                if (player.jumpY <= 0) {
                    player.jumpY = 0;
                    player.jumpVel = 0;
                    player.isJumping = false;
                }
            }
            if (player.slideTimer > 0) player.slideTimer--;

            spawnTimer++;
            if (spawnTimer > lvl.spawnRate) {
                spawnWave();
                spawnTimer = 0;
            }

            drawRugbyBackground();
            entities.sort((a, b) => a.z - b.z);

            for (let i = entities.length - 1; i >= 0; i--) {
                const ent = entities[i];
                ent.z += lvl.speed;
                drawEntity(ent);

                if (ent.z >= 0.86 && ent.z <= 0.95 && Math.abs(ent.lane - player.lanePos) < 0.42) {
                    if (ent.kind === 'collectible') {
                        score += ent.points;
                        updateScoreUI();
                        const p = project(ent.lane, ent.z);
                        floatingTexts.push({ x: p.x, y: p.y - 45, text: `+${ent.points}`, life: 30 });
                        entities.splice(i, 1);

                        if (score >= lvl.goal) {
                            gameRunning = false;
                            if (currentLevel < 3) {
                                currentLevel++;
                                snowIntensity = currentLevel === 2 ? 1.8 : 2.3;
                                document.getElementById('levelUpTitle').textContent = `¡Nivel ${currentLevel}: ${LEVELS[currentLevel].name}!`;
                                document.getElementById('levelUpDesc').textContent = currentLevel === 2
                                    ? '¡Sube la velocidad y llega la nieve al campo! Meta: 200 pts.'
                                    : '¡Último nivel en el Polo Norte! Luces doradas y máxima velocidad. Meta: 300 pts.';
                                document.getElementById('levelUpOverlay').classList.remove('hidden');
                                document.getElementById('levelUpOverlay').classList.add('flex');
                                launchConfetti(28);
                            } else {
                                document.getElementById('gameWinOverlay').classList.remove('hidden');
                                document.getElementById('gameWinOverlay').classList.add('flex');
                                launchConfetti(55);
                            }
                            return;
                        }
                        continue;
                    } else {
                        if (ent.jumpable && player.jumpY > 36) continue;
                        lives--;
                        hurtFlash = 14;
                        updateScoreUI();
                        entities.splice(i, 1);
                        if (lives <= 0) {
                            gameRunning = false;
                            document.getElementById('loseLevel').textContent = currentLevel;
                            document.getElementById('finalScoreLose').textContent = score;
                            document.getElementById('gameOverOverlay').classList.remove('hidden');
                            document.getElementById('gameOverOverlay').classList.add('flex');
                            return;
                        }
                        continue;
                    }
                }
                if (ent.z > 1.12) entities.splice(i, 1);
            }

            drawPlayer();

            for (let i = floatingTexts.length - 1; i >= 0; i--) {
                const ft = floatingTexts[i];
                ft.y -= 1.2;
                ft.life--;
                gCtx.save();
                gCtx.fillStyle = `rgba(243, 229, 171, ${ft.life / 30})`;
                gCtx.font = 'bold 18px "Inter", sans-serif';
                gCtx.textAlign = 'center';
                gCtx.fillText(ft.text, ft.x, ft.y);
                gCtx.restore();
                if (ft.life <= 0) floatingTexts.splice(i, 1);
            }

            if (hurtFlash > 0) {
                gCtx.fillStyle = `rgba(180, 20, 30, ${hurtFlash / 32})`;
                gCtx.fillRect(0, 0, gameCanvas.width, gameCanvas.height);
                hurtFlash--;
            }

            requestAnimationFrame(gameLoop);
        }

        window.addEventListener('keydown', e => {
            if (!gameRunning) return;
            if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') { e.preventDefault(); playerMove(-1); }
            else if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') { e.preventDefault(); playerMove(1); }
            else if (e.key === 'ArrowUp' || e.key.toLowerCase() === 'w' || e.key === ' ') { e.preventDefault(); playerJump(); }
            else if (e.key === 'ArrowDown' || e.key.toLowerCase() === 's') { e.preventDefault(); playerSlide(); }
        });

        document.getElementById('btnLeft').addEventListener('click', () => playerMove(-1));
        document.getElementById('btnRight').addEventListener('click', () => playerMove(1));
        document.getElementById('btnJump').addEventListener('click', () => playerJump());
        document.getElementById('btnSlide').addEventListener('click', () => playerSlide());

        let touchStartX = 0, touchStartY = 0;
        gameCanvas.addEventListener('touchstart', e => {
            if (!e.touches[0]) return;
            touchStartX = e.touches[0].clientX;
            touchStartY = e.touches[0].clientY;
        }, { passive: true });
        gameCanvas.addEventListener('touchend', e => {
            if (!e.changedTouches[0] || !gameRunning) return;
            const dx = e.changedTouches[0].clientX - touchStartX;
            const dy = e.changedTouches[0].clientY - touchStartY;
            if (Math.abs(dx) > Math.abs(dy)) {
                if (dx > 24) playerMove(1);
                else if (dx < -24) playerMove(-1);
            } else {
                if (dy < -24) playerJump();
                else if (dy > 24) playerSlide();
            }
        }, { passive: true });

        /* =====================================================================
           2. MÁQUINA DE CÁPSULAS
        ===================================================================== */
        let remainingCapsules = [...CAPSULAS_DATA];
        let drawnCount = 0;

        function drawCapsule() {
            const ball = document.getElementById('crystalBallBtn');
            ball.classList.remove('shaking');
            void ball.offsetWidth;
            ball.classList.add('shaking');

            if (remainingCapsules.length === 0) remainingCapsules = [...CAPSULAS_DATA];
            const idx = Math.floor(Math.random() * remainingCapsules.length);
            const selected = remainingCapsules.splice(idx, 1)[0];
            drawnCount++;

            setTimeout(() => {
                document.getElementById('capsuleCategory').textContent = selected.categoria;
                document.getElementById('capsuleText').textContent = `"${selected.texto}"`;
                document.getElementById('capsuleCounter').textContent = `Cápsula #${drawnCount} • ¡Quedan ${remainingCapsules.length} por descubrir en esta ronda!`;
                document.getElementById('capsuleResultCard').classList.remove('hidden');
            }, 300);
        }

        /* =====================================================================
           3. EL EXPRESO DE NAVIDAD (BOLETO, 10 FOTOS, CHOCOLATE, CAMPANA)
        ===================================================================== */
        let ticketPunched = false;
        function punchTicket() {
            if (ticketPunched) return;
            ticketPunched = true;
            const card = document.getElementById('goldenTicketCard');
            card.classList.add('punched');
            document.getElementById('ticketCtaText').textContent = '¡Boleto perforado! Abordando...';
            playTrainWhistle();
            launchConfetti(22);
            showToast('¡Todos a bordo de El Expreso de Navidad! 🚂');
            setTimeout(() => {
                document.getElementById('ticketGate').classList.add('hidden');
                document.getElementById('trainJourney').classList.remove('hidden');
            }, 950);
        }

        function moveCompareSlider(val) {
            document.getElementById('baAfterWrap').style.clipPath = `inset(0 0 0 ${val}%)`;
            document.getElementById('baHandle').style.left = `${val}%`;
        }

        function updateCompareImage(which, event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = ev => {
                if (which === 'before') document.getElementById('baBeforeImg').src = ev.target.result;
                else document.getElementById('baAfterImg').src = ev.target.result;
                showToast('Imagen comparativa actualizada');
            };
            reader.readAsDataURL(file);
        }

        function loadStationPhotos() {
            const saved = JSON.parse(localStorage.getItem('ray_expreso_fotos') || '{}');

            // Estación 1 (Fotos 2 y 3)
            const s1 = document.getElementById('station1Grid');
            s1.innerHTML = STATION_SLOTS.s1.map(slot => {
                const src = saved[slot.id] || `https://placehold.co/600x400/261015/f3e5ab?text=${encodeURIComponent(slot.title)}`;
                return `
                    <div class="rounded-2xl bg-[#18070b] border border-dorado/30 overflow-hidden shadow-lg">
                        <div class="relative h-48">
                            <img id="img_${slot.id}" src="${src}" class="w-full h-full object-cover">
                            <label class="absolute bottom-2 right-2 px-2.5 py-1 rounded-full bg-vino/90 border border-dorado/50 text-dorado-claro text-[11px] cursor-pointer hover:bg-dorado hover:text-vino-oscuro transition">
                                <i class="fa-solid fa-camera mr-1"></i> Cambiar
                                <input type="file" accept="image/*" class="hidden" onchange="uploadSlotPhoto('${slot.id}', event)">
                            </label>
                        </div>
                        <div class="p-3.5">
                            <p class="font-serif text-sm text-dorado-claro">${slot.title}</p>
                            <p class="text-xs text-crema/70 mt-0.5">${slot.note}</p>
                        </div>
                    </div>
                `;
            }).join('');

            // Estación 2 (3 fotos)
            const s2 = document.getElementById('station2Grid');
            s2.innerHTML = STATION_SLOTS.s2.map(slot => {
                const src = saved[slot.id] || `https://placehold.co/500x400/261015/f3e5ab?text=${encodeURIComponent(slot.title)}`;
                return `
                    <div class="rounded-2xl bg-[#18070b] border border-dorado/30 overflow-hidden shadow-lg">
                        <div class="relative h-48">
                            <img id="img_${slot.id}" src="${src}" class="w-full h-full object-cover">
                            <label class="absolute bottom-2 right-2 px-2.5 py-1 rounded-full bg-vino/90 border border-dorado/50 text-dorado-claro text-[11px] cursor-pointer hover:bg-dorado hover:text-vino-oscuro transition">
                                <i class="fa-solid fa-camera mr-1"></i> Cambiar
                                <input type="file" accept="image/*" class="hidden" onchange="uploadSlotPhoto('${slot.id}', event)">
                            </label>
                        </div>
                        <div class="p-3.5">
                            <p class="font-serif text-sm text-dorado-claro">${slot.title}</p>
                            <p class="text-xs text-crema/70 mt-0.5">${slot.note}</p>
                        </div>
                    </div>
                `;
            }).join('');

            // Estación 3 (4 Postales giratorias 3D)
            const s3 = document.getElementById('station3Grid');
            s3.innerHTML = STATION_SLOTS.s3.map(slot => {
                const src = saved[slot.id] || `https://placehold.co/400x400/261015/f3e5ab?text=${encodeURIComponent(slot.title)}`;
                return `
                    <div class="flip-card" onclick="this.classList.toggle('flipped')">
                        <div class="flip-card-inner">
                            <div class="flip-card-front flex flex-col">
                                <div class="relative w-full h-48 rounded-lg overflow-hidden bg-[#1a0a0d] mb-2">
                                    <img id="img_${slot.id}" src="${src}" class="w-full h-full object-cover">
                                    <label onclick="event.stopPropagation()" class="absolute bottom-2 right-2 px-2 py-0.5 rounded-full bg-vino/90 border border-dorado/50 text-dorado-claro text-[10px] cursor-pointer">
                                        <i class="fa-solid fa-camera"></i>
                                        <input type="file" accept="image/*" class="hidden" onchange="uploadSlotPhoto('${slot.id}', event)">
                                    </label>
                                </div>
                                <p class="font-serif text-sm font-bold text-center text-[#2a1417]">${slot.title}</p>
                                <p class="text-[10px] text-center text-vino/70 mt-1"><i class="fa-solid fa-rotate mr-1"></i> Toca para girar</p>
                            </div>
                            <div class="flip-card-back">
                                <i class="fa-solid fa-sparkles text-dorado text-xl mb-3"></i>
                                <p class="font-serif italic text-sm leading-relaxed">"${slot.backMsg}"</p>
                                <span class="text-[10px] text-dorado/70 mt-4">Toca para volver</span>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function uploadSlotPhoto(slotId, event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = ev => {
                document.getElementById('img_' + slotId).src = ev.target.result;
                try {
                    const saved = JSON.parse(localStorage.getItem('ray_expreso_fotos') || '{}');
                    saved[slotId] = ev.target.result;
                    localStorage.setItem('ray_expreso_fotos', JSON.stringify(saved));
                } catch (e) {}
                showToast('¡Foto guardada en la estación!');
            };
            reader.readAsDataURL(file);
        }

        function serveHotChocolate() {
            document.getElementById('chocolateMug').classList.add('steam-active');
            document.getElementById('chocolateMsg').classList.remove('hidden');
            snowIntensity = 1.6;
            showToast('☕ Chocolate caliente servido y música activada');
            if (bgAudio.src && bgAudio.paused) {
                bgAudio.play().then(() => {
                    playPauseIcon.className = 'fa-solid fa-pause';
                }).catch(() => {});
            }
        }

        function ringSilverBell() {
            const bell = document.getElementById('silverBellIcon');
            bell.classList.remove('ringing');
            void bell.offsetWidth;
            bell.classList.add('ringing');
            playSilverBellSound();
            launchConfetti(60);
            showToast('🔔 ¡La campana suena para los que creen!');
            setTimeout(() => {
                unlockAndGoToLetter();
            }, 1300);
        }

        function unlockAndGoToLetter() {
            switchSection('carta');
            if (!isEnvelopeOpen) toggleEnvelope();
        }

        /* =====================================================================
           4. CARTA DE NAVIDAD
        ===================================================================== */
        const STORAGE_LETTER_KEY = 'navidad_ray_carta';
        let letterContent = localStorage.getItem(STORAGE_LETTER_KEY) || CARTA_POR_DEFECTO;
        let isEnvelopeOpen = false;
        let isEditingLetter = false;

        document.getElementById('letterReadView').textContent = letterContent;

        function toggleEnvelope() {
            const paper = document.getElementById('letterPaper');
            const hint = document.getElementById('envelopeHint');
            isEnvelopeOpen = !isEnvelopeOpen;
            if (isEnvelopeOpen) {
                paper.classList.remove('hidden');
                hint.innerHTML = '<i class="fa-solid fa-envelope-open mr-1"></i> Carta abierta (toca para guardar)';
            } else {
                paper.classList.add('hidden');
                hint.innerHTML = '<i class="fa-regular fa-hand-pointer mr-1"></i> Toca aquí para abrir el sobre';
            }
        }

        function toggleEditLetter() {
            const readView = document.getElementById('letterReadView');
            const editView = document.getElementById('letterEditView');
            const textarea = document.getElementById('letterTextarea');
            const editBtn = document.getElementById('editLetterBtn');
            isEditingLetter = !isEditingLetter;
            if (isEditingLetter) {
                textarea.value = letterContent;
                readView.classList.add('hidden');
                editView.classList.remove('hidden');
                editBtn.classList.add('hidden');
            } else {
                readView.classList.remove('hidden');
                editView.classList.add('hidden');
                editBtn.classList.remove('hidden');
            }
        }

        function saveLetter() {
            const newText = document.getElementById('letterTextarea').value.trim();
            if (!newText) return;
            letterContent = newText;
            localStorage.setItem(STORAGE_LETTER_KEY, letterContent);
            document.getElementById('letterReadView').textContent = letterContent;
            toggleEditLetter();
            showToast('¡Carta guardada con éxito!');
        }

        /* =====================================================================
           5. REPRODUCTOR DE MÚSICA
        ===================================================================== */
        const bgAudio = document.getElementById('bgAudio');
        const playPauseIcon = document.getElementById('playPauseIcon');
        const songTitleDisplay = document.getElementById('songTitleDisplay');
        const songExternalLink = document.getElementById('songExternalLink');

        songTitleDisplay.textContent = CONFIG_CANCION.titulo;
        songExternalLink.href = CONFIG_CANCION.enlaceExterno;

        document.getElementById('audioFileInput').addEventListener('change', function (e) {
            const file = e.target.files[0];
            if (!file) return;
            bgAudio.src = URL.createObjectURL(file);
            songTitleDisplay.textContent = file.name.replace(/\.[^/.]+$/, "");
            bgAudio.play().then(() => {
                playPauseIcon.className = 'fa-solid fa-pause';
                showToast('Reproduciendo canción cargada');
            }).catch(() => {});
        });

        function toggleAudio() {
            if (!bgAudio.src) {
                showToast('Carga un archivo MP3 o presiona "Abrir" para escucharla.');
                return;
            }
            if (bgAudio.paused) {
                bgAudio.play();
                playPauseIcon.className = 'fa-solid fa-pause';
            } else {
                bgAudio.pause();
                playPauseIcon.className = 'fa-solid fa-play ml-0.5';
            }
        }

        // Inicializar estaciones de fotos
        loadStationPhotos();
    </script>
</body>
</html>
