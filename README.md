```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, viewport-fit=cover">
    <title>Para Evelyn Joselyne (Joss) ✨💖</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts: Playfair Display & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        titulo: ['"Playfair Display"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        rosaFondo: '#FFF7FA',
                        rosaSuave: '#FFEBF2',
                        rosaBorde: '#F7C6D9',
                        rosaBebe: '#FFD6E7',
                        fiusha: '#E62E7A',
                        fiushaVivo: '#FF1E7A',
                        rojoCereza: '#C81D38',
                        tinta: '#3A1222',
                        textoSuave: '#6E3249'
                    }
                }
            }
        }
    </script>

    <style>
        /* Reset y prevención estricta de desbordamiento horizontal en Android e iPhone */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            max-width: 100%;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            -webkit-text-size-adjust: 100%;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(165deg, #FFF7FA 0%, #FFEBF2 55%, #FFD6E7 100%);
            min-height: 100vh;
            min-height: 100dvh;
            color: #3A1222;
            padding-top: max(16px, env(safe-area-inset-top));
            padding-bottom: max(24px, env(safe-area-inset-bottom));
            position: relative;
        }

        /* Contenedor principal fluido */
        .app-container {
            width: 100%;
            max-width: 460px;
            margin: 0 auto;
            padding-left: 16px;
            padding-right: 16px;
        }

        /* Tipografía fluida con clamp() */
        .titulo-hero {
            font-size: clamp(1.75rem, 6.5vw, 2.25rem);
            line-height: 1.18;
        }

        .titulo-seccion {
            font-size: clamp(1.3rem, 5.2vw, 1.65rem);
            line-height: 1.25;
        }

        .texto-cuerpo {
            font-size: clamp(0.92rem, 3.8vw, 1rem);
            line-height: 1.65;
        }

        /* Canvas fijo de estrellitas y destellos */
        #starsCanvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 40;
        }

        /* Tarjetas limpias editoriales */
        .card-editorial {
            background: rgba(255, 255, 255, 0.96);
            border: 1px solid #F7C6D9;
            box-shadow:
                0 16px 36px -14px rgba(230, 46, 122, 0.14),
                0 4px 12px -4px rgba(200, 29, 56, 0.05);
        }

        /* Botones y mini pestañitas optimizados para tacto móvil (>= 40px de área táctil) */
        .mini-pill, .btn-touch, .flip-card-grid, .star-node {
            touch-action: manipulation;
            cursor: pointer;
            user-select: none;
            -webkit-user-select: none;
        }

        .mini-pill {
            min-height: 40px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
        }

        .mini-pill:active {
            transform: scale(0.94);
        }

        @keyframes wigglePill {
            0%, 100% { transform: rotate(0deg) scale(1); }
            25% { transform: rotate(-2.5deg) scale(1.04); }
            75% { transform: rotate(2.5deg) scale(1.04); }
        }

        .pill-wiggle {
            animation: wigglePill 0.35s ease;
        }

        /* Sobre interactivo compatible con Safari iOS */
        .sobre-caja {
            background: #FFFFFF;
            border: 1px solid #F7C6D9;
            box-shadow:
                0 20px 44px -14px rgba(230, 46, 122, 0.18),
                0 6px 16px -6px rgba(200, 29, 56, 0.08);
            transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.5s ease;
        }

        .solapa-superior {
            background: linear-gradient(180deg, #FFEBF2 0%, #FFD6E7 100%);
            -webkit-clip-path: polygon(0 0, 100% 0, 50% 62%);
            clip-path: polygon(0 0, 100% 0, 50% 62%);
            transform-origin: top center;
            -webkit-transform-origin: top center;
            transition: transform 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
            border-bottom: 1px solid #F7C6D9;
        }

        .sobre-abierto .solapa-superior {
            -webkit-transform: rotateX(180deg);
            transform: rotateX(180deg);
        }

        /* Latido del sello de corazón rojo cereza */
        @keyframes latidoCorazon {
            0%, 100% { transform: scale(1); }
            18% { transform: scale(1.08); }
            36% { transform: scale(0.97); }
            54% { transform: scale(1.04); }
        }

        .sello-corazon {
            animation: latidoCorazon 2.2s infinite ease-in-out;
            background: linear-gradient(135deg, #C81D38 0%, #FF1E7A 100%);
            box-shadow: 0 10px 24px -6px rgba(200, 29, 56, 0.45);
        }

        /* TARJETAS FLIP 3D CON GRID 1/1 (100% COMPATIBLE CON iOS SAFARI Y ANDROID) */
        .flip-card-grid {
            -webkit-perspective: 1000px;
            perspective: 1000px;
            width: 100%;
        }

        .flip-inner-grid {
            display: grid;
            width: 100%;
            -webkit-transform-style: preserve-3d;
            transform-style: preserve-3d;
            transition: transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1);
            -webkit-transition: -webkit-transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        .flip-card-grid.volteada .flip-inner-grid {
            -webkit-transform: rotateY(180deg);
            transform: rotateY(180deg);
        }

        .flip-face-grid {
            grid-area: 1 / 1;
            width: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            border-radius: 1.25rem;
            padding: 1.35rem 1.25rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
        }

        .flip-front-grid {
            background: #FFFFFF;
            border: 1px solid #F7C6D9;
            box-shadow: 0 8px 20px -10px rgba(230, 46, 122, 0.14);
        }

        .flip-back-grid {
            -webkit-transform: rotateY(180deg);
            transform: rotateY(180deg);
            background: linear-gradient(135deg, #C81D38 0%, #E62E7A 100%);
            color: #FFFFFF;
            border: 1px solid #E62E7A;
            box-shadow: 0 12px 26px -10px rgba(200, 29, 56, 0.35);
        }

        /* Botón principal degradado */
        .btn-principal {
            min-height: 48px;
            background: linear-gradient(135deg, #C81D38 0%, #FF1E7A 100%);
            box-shadow: 0 10px 24px -8px rgba(200, 29, 56, 0.45);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .btn-principal:active {
            transform: scale(0.97);
        }

        /* Nodos de constelación */
        .star-node {
            min-height: 40px;
            transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.25s ease, border-color 0.25s ease, color 0.25s ease;
        }

        .star-node.encendida {
            background: linear-gradient(135deg, #C81D38 0%, #E62E7A 100%);
            color: #FFFFFF;
            border-color: #C81D38;
            box-shadow: 0 0 0 4px rgba(230, 46, 122, 0.18);
            transform: scale(1.04);
        }

        /* Centelleo y animaciones */
        @keyframes twinkle {
            0%, 100% { opacity: 0.5; transform: scale(0.92); }
            50% { opacity: 1; transform: scale(1.12); }
        }

        .star-twinkle {
            animation: twinkle 2.5s infinite ease-in-out;
        }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(16px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .fade-up {
            animation: fadeUp 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes hopMilo {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            40% { transform: translateY(-8px) rotate(-3deg); }
            75% { transform: translateY(-3px) rotate(3deg); }
        }

        .milo-hop {
            animation: hopMilo 0.45s ease;
        }
    </style>
</head>
<body class="selection:bg-fiusha selection:text-white">

    <!-- Canvas de estrellitas y corazones -->
    <canvas id="starsCanvas"></canvas>

    <!-- =========================================================
         BOTÓN FLOTANTE DE MÚSICA (RESPETANDO SAFE-AREA DE iPHONE)
         ========================================================= -->
    <button id="musicBtn" aria-label="Pausar o reanudar cajita musical"
        style="top: max(14px, env(safe-area-inset-top)); right: 16px;"
        class="mini-pill fixed z-50 gap-1.5 px-3.5 py-2 rounded-full bg-white/95 border border-rosaBorde text-fiusha text-xs font-semibold shadow-sm backdrop-blur-md">
        <span id="musicIcon">🎵</span>
        <span id="musicText">Música</span>
    </button>

    <!-- =========================================================
         1. PANTALLA DE BIENVENIDA TIPO SOBRE INTERACTIVO
         ========================================================= -->
    <main id="screenEnvelope" class="relative z-10 min-h-[100dvh] flex flex-col items-center justify-center py-12">
        <div class="app-container flex flex-col items-center">

            <!-- Mini pestañitas interactivas arriba del sobre -->
            <div class="w-full flex flex-wrap items-center justify-center gap-2 mb-3">
                <button type="button" onclick="tapWelcomePill(this, '✨ Pista 1: Tienes los ojitos chinos más bonitos que he visto.')"
                    class="mini-pill px-3.5 py-1.5 rounded-full bg-white/95 border border-rosaBorde text-fiusha text-xs font-semibold shadow-xs">
                    <span>✨ Ojitos chinos</span>
                </button>
                <button type="button" onclick="tapWelcomePill(this, '💖 Pista 2: Me derrite lo linda que eres con mi primita y mi familia.')"
                    class="mini-pill px-3.5 py-1.5 rounded-full bg-white/95 border border-rosaBorde text-rojoCereza text-xs font-semibold shadow-xs">
                    <span>💖 Corazón lindo</span>
                </button>
                <button type="button" onclick="tapWelcomePill(this, '🐾 Pista 3: Nuestro hijo Camilo &quot;Milo&quot; también está aquí.')"
                    class="mini-pill px-3.5 py-1.5 rounded-full bg-white/95 border border-rosaBorde text-fiusha text-xs font-semibold shadow-xs">
                    <span>🐾 Milo</span>
                </button>
            </div>

            <!-- Mensajito tierno flotante al tocar las mini pestañitas -->
            <div id="welcomePillBanner"
                class="w-full mb-5 px-4 py-2.5 rounded-2xl bg-white/90 border border-rosaBorde text-center text-xs text-textoSuave font-medium shadow-xs transition-all">
                Toca las pestañitas de arriba o abre tu sobre ✨
            </div>

            <!-- Sobre en tonos rosa bebé, fiusha y rojo cereza -->
            <div id="envelopeBox" class="sobre-caja relative w-full rounded-3xl overflow-hidden pt-24 pb-8 px-5 text-center">
                <!-- Solapa superior -->
                <div class="solapa-superior absolute inset-x-0 top-0 h-32 pointer-events-none"></div>

                <!-- Sello de corazón pulsante -->
                <button id="sealHeartBtn" type="button" aria-label="Abrir sobre con corazón"
                    class="sello-corazon btn-touch relative z-10 mx-auto -mt-12 mb-5 w-16 h-16 rounded-full flex items-center justify-center text-white border-2 border-white">
                    <svg class="w-7 h-7" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                    </svg>
                </button>

                <p class="text-[11px] uppercase tracking-widest text-textoSuave/80 font-semibold">
                    Para una personita muy especial
                </p>
                <h1 class="font-titulo titulo-hero font-bold text-tinta mt-1">
                    Evelyn Joselyne
                </h1>
                <p class="text-sm text-fiusha font-semibold mt-1">
                    (aunque prefiero decirte Joss ✨)
                </p>

                <!-- Botón principal Abrir carta -->
                <div class="mt-7">
                    <button id="openLetterBtn" type="button"
                        class="btn-principal btn-touch w-full py-3.5 px-6 rounded-full text-white text-sm font-semibold tracking-wide inline-flex items-center justify-center gap-2">
                        <span>Abrir carta 💌</span>
                    </button>
                </div>
            </div>

        </div>
    </main>

    <!-- =========================================================
         CONTENIDO PRINCIPAL DESPLEGADO
         ========================================================= -->
    <section id="screenMain" class="relative z-10 hidden pt-14 pb-12">
        <div class="app-container space-y-6">

            <!-- =========================================================
                 2. CARTA ÍNTIMA CON MINI PESTAÑITAS INTERACTIVAS
                 ========================================================= -->
            <article class="card-editorial rounded-3xl p-5 sm:p-6 space-y-4">
                <!-- Fila de mini pestañitas interactivas -->
                <div class="flex flex-wrap items-center gap-2">
                    <button type="button" onclick="toggleExtraNote(this, 'note-joss')"
                        class="mini-pill px-3.5 py-1.5 rounded-full bg-rosaSuave border border-rosaBorde text-fiusha text-xs font-semibold">
                        <span>✨ ¿Por qué Joss?</span>
                    </button>
                    <button type="button" onclick="toggleExtraNote(this, 'note-suerte')"
                        class="mini-pill px-3.5 py-1.5 rounded-full bg-rosaSuave border border-rosaBorde text-rojoCereza text-xs font-semibold">
                        <span>💖 Qué bonito coincidir</span>
                    </button>
                </div>

                <!-- Detalles extra desplegables de las mini pestañitas -->
                <div id="note-joss" class="hidden p-3.5 rounded-2xl bg-rosaFondo border border-fiusha/30 text-xs text-fiusha font-medium leading-relaxed">
                    ✨ <strong>Evelyn Joselyne</strong> es un nombre hermoso, pero decirte <strong>Joss</strong> se siente más cerquita, más tierno y muy nuestro.
                </div>

                <div id="note-suerte" class="hidden p-3.5 rounded-2xl bg-rosaFondo border border-rojoCereza/30 text-xs text-rojoCereza font-medium leading-relaxed">
                    💖 De verdad me alegra muchísimo haber coincidido contigo; desde que estás, mis días tienen una sonrisa extra.
                </div>

                <h2 class="font-titulo titulo-seccion font-bold text-tinta">
                    Un detallito hecho solo para ti
                </h2>

                <div class="texto-cuerpo space-y-3.5 text-textoSuave">
                    <p>
                        Hola <strong class="text-tinta font-semibold">Evelyn Joselyne</strong>, aunque tú sabes que yo prefiero decirte <strong class="text-fiusha font-semibold">Joss</strong> ✨ porque suena más dulce, más cercano y me encanta cómo se escucha.
                    </p>
                    <p>
                        Quise hacerte este rincón lleno de estrellitas para recordarte lo mucho que me gustas y lo bien que se siente compartir contigo. Coincidir contigo ha sido de las cosas más bonitas que me han pasado.
                    </p>
                    <p>
                        Desde tus <strong class="text-tinta font-semibold">ojitos chinos</strong> que me encantan cada vez que te ríes, hasta lo <strong class="text-tinta font-semibold">súper linda que eres con mi primita</strong> y lo <strong class="text-tinta font-semibold">súper amable que siempre eres con mi familia</strong>... todo en ti suma bonito.
                    </p>
                </div>
            </article>

            <!-- =========================================================
                 3. CONSTELACIÓN INTERACTIVA ("NUESTRA CONSTELACIÓN ✨")
                 ========================================================= -->
            <section class="card-editorial rounded-3xl p-5 sm:p-6">
                <div class="flex items-center justify-between gap-2 mb-1.5">
                    <h3 class="font-titulo titulo-seccion font-bold text-tinta">
                        Nuestra constelación ✨
                    </h3>
                    <span id="constellationCounter" class="px-3 py-1 rounded-full bg-rosaSuave border border-rosaBorde text-fiusha text-xs font-semibold shrink-0">
                        0/4 ✨
                    </span>
                </div>
                <p class="text-xs text-textoSuave mb-4">
                    Toca las 4 estrellitas para unirlas y descubrir el mensaje oculto:
                </p>

                <!-- Recuadro responsivo con líneas SVG y 4 estrellas -->
                <div class="relative w-full h-56 rounded-2xl bg-gradient-to-b from-rosaFondo to-rosaSuave border border-rosaBorde overflow-hidden">
                    <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 320 220" preserveAspectRatio="none">
                        <line id="cLine0" x1="72" y1="54" x2="245" y2="50" stroke="#E62E7A" stroke-width="2.2" stroke-dasharray="4 4" opacity="0.22" />
                        <line id="cLine1" x1="245" y1="50" x2="88" y2="165" stroke="#E62E7A" stroke-width="2.2" stroke-dasharray="4 4" opacity="0.22" />
                        <line id="cLine2" x1="88" y1="165" x2="246" y2="160" stroke="#C81D38" stroke-width="2.2" stroke-dasharray="4 4" opacity="0.22" />
                    </svg>

                    <!-- Estrella 1 -->
                    <button type="button" onclick="lightStar(0, this)"
                        style="top: 12%; left: 6%;"
                        class="star-node absolute inline-flex items-center gap-1.5 px-3 py-2 rounded-full bg-white border border-rosaBorde text-tinta text-xs font-semibold shadow-xs">
                        <span>✨</span>
                        <span>Ojitos chinos</span>
                    </button>

                    <!-- Estrella 2 -->
                    <button type="button" onclick="lightStar(1, this)"
                        style="top: 10%; right: 6%;"
                        class="star-node absolute inline-flex items-center gap-1.5 px-3 py-2 rounded-full bg-white border border-rosaBorde text-tinta text-xs font-semibold shadow-xs">
                        <span>💖</span>
                        <span>Con mi primita</span>
                    </button>

                    <!-- Estrella 3 -->
                    <button type="button" onclick="lightStar(2, this)"
                        style="bottom: 12%; left: 8%;"
                        class="star-node absolute inline-flex items-center gap-1.5 px-3 py-2 rounded-full bg-white border border-rosaBorde text-tinta text-xs font-semibold shadow-xs">
                        <span>🌸</span>
                        <span>Con mi familia</span>
                    </button>

                    <!-- Estrella 4 -->
                    <button type="button" onclick="lightStar(3, this)"
                        style="bottom: 14%; right: 7%;"
                        class="star-node absolute inline-flex items-center gap-1.5 px-3 py-2 rounded-full bg-white border border-rosaBorde text-tinta text-xs font-semibold shadow-xs">
                        <span>🐾</span>
                        <span>Nuestro Milo</span>
                    </button>
                </div>

                <!-- Mensaje dinámico / oculto al completar las 4 estrellas -->
                <div id="constellationBox" class="mt-3.5 p-3.5 rounded-2xl bg-rosaFondo border border-rosaBorde text-xs sm:text-sm text-textoSuave text-center font-medium leading-relaxed">
                    Toca cada estrella para ir encendiendo nuestra constelación ✨
                </div>
            </section>

            <!-- =========================================================
                 4. TRES TARJETAS INTERACTIVAS (FLIP 3D CON GRID 1/1)
                 ========================================================= -->
            <section class="space-y-3.5">
                <div class="text-center px-2">
                    <h3 class="font-titulo titulo-seccion font-bold text-tinta">
                        Tres cosas que me encantan de ti
                    </h3>
                    <p class="text-xs text-textoSuave mt-1">
                        Toca cada tarjeta para darle la vuelta ✨
                    </p>
                </div>

                <!-- Tarjeta 1: Tus ojitos chinos -->
                <div class="flip-card-grid" onclick="toggleFlipGrid(this)">
                    <div class="flip-inner-grid">
                        <!-- Cara frontal -->
                        <div class="flip-face-grid flip-front-grid">
                            <span class="px-3 py-1 rounded-full bg-rosaSuave border border-rosaBorde text-fiusha text-[11px] font-bold mb-2">
                                01 · Mirada ✨
                            </span>
                            <h4 class="font-titulo text-lg font-bold text-tinta">
                                Tus ojitos chinos
                            </h4>
                            <p class="text-xs text-textoSuave mt-1.5">
                                Toca para leer ↻
                            </p>
                        </div>
                        <!-- Cara trasera -->
                        <div class="flip-face-grid flip-back-grid">
                            <p class="text-xs sm:text-sm leading-relaxed font-medium">
                                Me gustan muchísimo tus <strong>ojitos chinos</strong>; tienen un brillo súper dulce y cuando te ríes se ven todavía más bonitos ✨💖.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Tarjeta 2: Cómo eres con mi primita -->
                <div class="flip-card-grid" onclick="toggleFlipGrid(this)">
                    <div class="flip-inner-grid">
                        <!-- Cara frontal -->
                        <div class="flip-face-grid flip-front-grid">
                            <span class="px-3 py-1 rounded-full bg-rosaSuave border border-rosaBorde text-fiusha text-[11px] font-bold mb-2">
                                02 · Ternura 💖
                            </span>
                            <h4 class="font-titulo text-lg font-bold text-tinta">
                                Cómo eres con mi primita
                            </h4>
                            <p class="text-xs text-textoSuave mt-1.5">
                                Toca para leer ↻
                            </p>
                        </div>
                        <!-- Cara trasera -->
                        <div class="flip-face-grid flip-back-grid">
                            <p class="text-xs sm:text-sm leading-relaxed font-medium">
                                Me encanta ver lo <strong>súper linda, paciente y dulce que eres con mi primita</strong>. Dice muchísimo del corazón tan bonito que tienes 💖✨.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Tarjeta 3: Tu calidez con mi familia -->
                <div class="flip-card-grid" onclick="toggleFlipGrid(this)">
                    <div class="flip-inner-grid">
                        <!-- Cara frontal -->
                        <div class="flip-face-grid flip-front-grid">
                            <span class="px-3 py-1 rounded-full bg-rosaSuave border border-rosaBorde text-rojoCereza text-[11px] font-bold mb-2">
                                03 · Calidez 🌸
                            </span>
                            <h4 class="font-titulo text-lg font-bold text-tinta">
                                Tu calidez con mi familia
                            </h4>
                            <p class="text-xs text-textoSuave mt-1.5">
                                Toca para leer ↻
                            </p>
                        </div>
                        <!-- Cara trasera -->
                        <div class="flip-face-grid flip-back-grid">
                            <p class="text-xs sm:text-sm leading-relaxed font-medium">
                                Valoro con el alma que seas <strong>súper amable y genuina con mi familia</strong>. Haces que todo se sienta natural, bonito y especial ❤️✨.
                            </p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- =========================================================
                 5. SECCIÓN POLAROID DE CAMILO "MILO" — NUESTRO HIJO 🐾
                 ========================================================= -->
            <section class="card-editorial rounded-3xl p-5 sm:p-6 text-center">
                <!-- Mini pestañitas interactivas arriba de la Polaroid -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-4">
                    <button type="button" id="miloPosePill"
                        class="mini-pill px-3.5 py-1.5 rounded-full bg-rosaSuave border border-rosaBorde text-fiusha text-xs font-semibold">
                        <span>🐾 Camilo "Milo" · Nuestro hijo</span>
                    </button>
                    <button type="button" id="miloMoodPill"
                        class="mini-pill px-3.5 py-1.5 rounded-full bg-rosaFondo border border-rosaBorde text-rojoCereza text-xs font-semibold">
                        <span>✨ Cambiar carita</span>
                    </button>
                </div>

                <!-- Tarjeta estilo Polaroid limpia -->
                <div class="w-full max-w-[320px] mx-auto bg-white border border-rosaBorde rounded-2xl p-4 pb-5 shadow-xs">
                    <div class="relative rounded-xl bg-gradient-to-b from-rosaFondo to-rosaSuave border border-rosaBorde/80 py-5 px-4 flex flex-col items-center">
                        <!-- Estrellitas decorativas -->
                        <span class="absolute top-2.5 left-3 text-xs text-fiusha star-twinkle">✦</span>
                        <span class="absolute top-2.5 right-3 text-xs text-rojoCereza star-twinkle">✦</span>

                        <!-- Ilustración SVG tierna de perrito Milo -->
                        <svg id="miloSvg" class="w-28 h-28" viewBox="0 0 140 140" fill="none" aria-label="Ilustración de Camilo Milo">
                            <!-- Orejas -->
                            <ellipse id="miloEarL" cx="36" cy="64" rx="13" ry="25" transform="rotate(16 36 64)" fill="#A86B43"/>
                            <ellipse id="miloEarR" cx="104" cy="64" rx="13" ry="25" transform="rotate(-16 104 64)" fill="#A86B43"/>
                            <!-- Cabeza -->
                            <circle cx="70" cy="68" r="35" fill="#D99B66"/>
                            <circle cx="84" cy="60" r="13" fill="#A86B43" opacity="0.45"/>
                            <!-- Hocico -->
                            <ellipse cx="70" cy="80" rx="17" ry="13" fill="#FFF8F2"/>

                            <!-- Carita 0: Ojitos tiernos -->
                            <g id="miloFace0">
                                <circle cx="56" cy="62" r="4.2" fill="#3A1222"/>
                                <circle cx="54.5" cy="60.5" r="1.4" fill="#FFFFFF"/>
                                <circle cx="84" cy="62" r="4.2" fill="#3A1222"/>
                                <circle cx="82.5" cy="60.5" r="1.4" fill="#FFFFFF"/>
                            </g>

                            <!-- Carita 1: Ojitos de corazón -->
                            <g id="miloFace1" class="hidden">
                                <path d="M56 66 C51 61, 51 56, 56 59 C61 56, 61 61, 56 66 Z" fill="#C81D38"/>
                                <path d="M84 66 C79 61, 79 56, 84 59 C89 56, 89 61, 84 66 Z" fill="#C81D38"/>
                            </g>

                            <!-- Carita 2: Ojitos chinos sonrientes -->
                            <g id="miloFace2" class="hidden">
                                <path d="M51 63 Q56 57 61 63" stroke="#3A1222" stroke-width="2.6" stroke-linecap="round"/>
                                <path d="M79 63 Q84 57 89 63" stroke="#3A1222" stroke-width="2.6" stroke-linecap="round"/>
                            </g>

                            <!-- Chapitas -->
                            <ellipse cx="47" cy="72" rx="5" ry="2.8" fill="#E62E7A" opacity="0.4"/>
                            <ellipse cx="93" cy="72" rx="5" ry="2.8" fill="#E62E7A" opacity="0.4"/>

                            <!-- Nariz y lengua -->
                            <ellipse cx="70" cy="74" rx="5.5" ry="4" fill="#3A1222"/>
                            <path d="M62 82 Q70 88 78 82" stroke="#3A1222" stroke-width="2.3" stroke-linecap="round"/>
                            <path d="M67 85 Q70 92 73 85" fill="#FF1E7A"/>

                            <!-- Collar rojo cereza con placa de corazón -->
                            <path d="M45 98 Q70 107 95 98" stroke="#C81D38" stroke-width="6.5" stroke-linecap="round"/>
                            <path d="M70 112 C63 106, 63 100, 70 104 C77 100, 77 106, 70 112 Z" fill="#FF1E7A" stroke="#FFFFFF" stroke-width="1.2"/>
                        </svg>
                    </div>

                    <!-- Burbuja de diálogo tocable con frases aleatorias de Milo -->
                    <button type="button" id="miloBubbleBtn"
                        class="btn-touch w-full mt-3.5 p-3 rounded-xl bg-rosaFondo border border-rosaBorde text-xs text-textoSuave font-medium leading-relaxed text-center">
                        "¡Guau! Dice Camilo 'Milo' que eres la mejor mamá del universo ✨"
                    </button>

                    <!-- Botón Dar mimitos a Milo -->
                    <button type="button" id="petMiloBtn"
                        class="mini-pill mt-3.5 w-full px-4 py-2.5 rounded-full bg-rosaSuave border border-rosaBorde text-fiusha text-xs font-semibold gap-2">
                        <span>Dar mimitos a Milo 🐾</span>
                        <span id="miloCounter" class="px-2 py-0.5 rounded-full bg-fiusha text-white text-[11px] font-bold">0</span>
                    </button>
                </div>
            </section>

            <!-- =========================================================
                 6. CIERRE INTERACTIVO
                 ========================================================= -->
            <footer class="card-editorial rounded-3xl p-5 sm:p-6 text-center space-y-4">
                <p class="font-titulo titulo-seccion font-bold text-tinta">
                    Gracias por existir y coincidir conmigo, Joss 💖
                </p>

                <!-- Mini pestañitas interactivas de cierre -->
                <div class="flex flex-wrap items-center justify-center gap-2">
                    <button type="button" onclick="tapFooterPill(this, '✨ Que nunca se apaguen tus ojitos chinos al reír.')"
                        class="mini-pill px-3.5 py-1.5 rounded-full bg-rosaFondo border border-rosaBorde text-fiusha text-xs font-semibold">
                        <span>✨ Siempre tú</span>
                    </button>
                    <button type="button" onclick="tapFooterPill(this, '🐾 Milo y yo te mandamos el abrazo más fuerte.')"
                        class="mini-pill px-3.5 py-1.5 rounded-full bg-rosaFondo border border-rosaBorde text-rojoCereza text-xs font-semibold">
                        <span>🐾 Abrazo doble</span>
                    </button>
                </div>

                <p id="footerPillMessage" class="text-xs text-textoSuave font-medium min-h-[18px]">
                    Toca el botón de abajo para llenar tu pantalla de estrellitas ✨
                </p>

                <!-- Botón final de lluvia de estrellitas -->
                <button type="button" id="starShowerBtn"
                    class="btn-principal btn-touch w-full py-3.5 px-6 rounded-full text-white text-sm font-semibold tracking-wide inline-flex items-center justify-center gap-2">
                    <span>Lluvia de estrellitas para Joss ✨💖</span>
                </button>
            </footer>

        </div>
    </section>

    <script>
        // =========================================================
        // 1. CANVAS DE ESTRELLITAS Y CORAZONES (OPTIMIZADO MÓVIL)
        // =========================================================
        const canvas = document.getElementById('starsCanvas');
        const ctx = canvas.getContext('2d');
        let width = 0;
        let height = 0;

        function resizeCanvas() {
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            width = window.innerWidth;
            height = window.innerHeight;
            canvas.width = width * dpr;
            canvas.height = height * dpr;
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        resizeCanvas();
        window.addEventListener('resize', resizeCanvas);

        const palette = [
            '#E62E7A', // Rosa fiusha
            '#FF1E7A', // Fiusha vivo
            '#C81D38', // Rojo cereza
            '#F2C97D'  // Dorado pastel
        ];

        const ambientStars = [];
        const bursts = [];

        function drawStar4(x, y, r, color, alpha, rot) {
            ctx.save();
            ctx.translate(x, y);
            ctx.rotate(rot);
            ctx.globalAlpha = Math.max(0, Math.min(1, alpha));
            ctx.fillStyle = color;
            ctx.beginPath();
            const inner = r * 0.28;
            for (let i = 0; i < 8; i++) {
                const rad = i % 2 === 0 ? r : inner;
                const ang = (i * Math.PI) / 4;
                const px = Math.cos(ang) * rad;
                const py = Math.sin(ang) * rad;
                if (i === 0) ctx.moveTo(px, py);
                else ctx.lineTo(px, py);
            }
            ctx.closePath();
            ctx.fill();
            ctx.restore();
        }

        function drawHeart(x, y, size, color, alpha, rot) {
            ctx.save();
            ctx.translate(x, y);
            ctx.rotate(rot);
            ctx.globalAlpha = Math.max(0, Math.min(1, alpha));
            ctx.fillStyle = color;
            ctx.beginPath();
            const top = size * 0.3;
            ctx.moveTo(0, top);
            ctx.bezierCurveTo(0, 0, -size / 2, 0, -size / 2, top);
            ctx.bezierCurveTo(-size / 2, (size + top) / 2, 0, (size + top) / 1.35, 0, size);
            ctx.bezierCurveTo(0, (size + top) / 1.35, size / 2, (size + top) / 2, size / 2, top);
            ctx.bezierCurveTo(size / 2, 0, 0, 0, 0, top);
            ctx.closePath();
            ctx.fill();
            ctx.restore();
        }

        function initAmbientStars() {
            const count = Math.min(24, Math.floor((width * height) / 22000));
            for (let i = 0; i < count; i++) {
                ambientStars.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    r: 3.5 + Math.random() * 4.5,
                    vy: -0.15 - Math.random() * 0.22,
                    vx: (Math.random() - 0.5) * 0.16,
                    phase: Math.random() * Math.PI * 2,
                    speed: 0.018 + Math.random() * 0.02,
                    rot: Math.random() * Math.PI,
                    rotSpeed: (Math.random() - 0.5) * 0.01,
                    color: palette[i % palette.length]
                });
            }
        }

        function spawnSparkles(x, y, count = 12, speedMax = 4.2, includeHearts = false) {
            for (let i = 0; i < count; i++) {
                const ang = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.4;
                const spd = 1.2 + Math.random() * speedMax;
                bursts.push({
                    x,
                    y,
                    vx: Math.cos(ang) * spd,
                    vy: Math.sin(ang) * spd - 0.9,
                    g: 0.05,
                    r: 4.5 + Math.random() * 5.5,
                    alpha: 1,
                    decay: 0.018 + Math.random() * 0.012,
                    rot: Math.random() * Math.PI,
                    rotSpeed: (Math.random() - 0.5) * 0.08,
                    color: palette[Math.floor(Math.random() * palette.length)],
                    isHeart: includeHearts && i % 3 === 0
                });
            }
        }

        function launchStarRain() {
            for (let i = 0; i < 46; i++) {
                setTimeout(() => {
                    bursts.push({
                        x: Math.random() * width,
                        y: -14,
                        vx: (Math.random() - 0.5) * 1.6,
                        vy: 1.8 + Math.random() * 2.6,
                        g: 0.025,
                        r: 5 + Math.random() * 6.5,
                        alpha: 1,
                        decay: 0.008 + Math.random() * 0.004,
                        rot: Math.random() * Math.PI,
                        rotSpeed: (Math.random() - 0.5) * 0.06,
                        color: palette[Math.floor(Math.random() * palette.length)],
                        isHeart: i % 3 === 0
                    });
                }, i * 28);
            }
        }

        function animateCanvas() {
            ctx.clearRect(0, 0, width, height);

            for (const s of ambientStars) {
                s.x += s.vx;
                s.y += s.vy;
                s.phase += s.speed;
                s.rot += s.rotSpeed;

                if (s.y < -15) { s.y = height + 15; s.x = Math.random() * width; }
                if (s.x < -15) s.x = width + 15;
                if (s.x > width + 15) s.x = -15;

                const alpha = 0.25 + ((Math.sin(s.phase) + 1) / 2) * 0.48;
                drawStar4(s.x, s.y, s.r, s.color, alpha, s.rot);
            }

            for (let i = bursts.length - 1; i >= 0; i--) {
                const b = bursts[i];
                b.x += b.vx;
                b.y += b.vy;
                b.vy += b.g;
                b.rot += b.rotSpeed;
                b.alpha -= b.decay;

                if (b.alpha <= 0) {
                    bursts.splice(i, 1);
                    continue;
                }
                if (b.isHeart) drawHeart(b.x, b.y, b.r * 1.6, b.color, b.alpha, b.rot * 0.25);
                else drawStar4(b.x, b.y, b.r, b.color, b.alpha, b.rot);
            }

            requestAnimationFrame(animateCanvas);
        }

        initAmbientStars();
        animateCanvas();

        document.addEventListener('pointerdown', (e) => {
            spawnSparkles(e.clientX, e.clientY, 7, 3.0, false);
        });

        // =========================================================
        // 2. AUDIO COMPATIBLE CON iOS SAFARI Y ANDROID
        // =========================================================
        let audioCtx = null;
        let musicPlaying = false;
        let musicInterval = null;
        let noteIndex = 0;

        const melodyNotes = [
            523.25, 659.25, 783.99, 987.77,
            1046.50, 987.77, 783.99, 659.25,
            587.33, 698.46, 880.00, 1046.50,
            880.00, 783.99, 659.25, 523.25
        ];

        function unlockAndStartAudio() {
            try {
                if (!audioCtx) {
                    const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                    audioCtx = new AudioContextClass();
                }
                if (audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }
                // Pulso silencioso para desbloquear hardware de audio en iOS Safari
                const buffer = audioCtx.createBuffer(1, 1, 22050);
                const source = audioCtx.createBufferSource();
                source.buffer = buffer;
                source.connect(audioCtx.destination);
                source.start(0);

                if (!musicPlaying) {
                    musicPlaying = true;
                    updateMusicButton();
                    playMusicBoxNote(melodyNotes[noteIndex % melodyNotes.length]);
                    noteIndex++;

                    musicInterval = setInterval(() => {
                        if (!musicPlaying) return;
                        playMusicBoxNote(melodyNotes[noteIndex % melodyNotes.length]);
                        noteIndex++;
                    }, 640);
                }
            } catch (err) {}
        }

        function playMusicBoxNote(freq) {
            if (!audioCtx || !musicPlaying) return;
            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now);

            gain.gain.setValueAtTime(0.0001, now);
            gain.gain.exponentialRampToValueAtTime(0.045, now + 0.03);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 1.25);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 1.3);
        }

        function pauseAudio() {
            musicPlaying = false;
            clearInterval(musicInterval);
            updateMusicButton();
        }

        function updateMusicButton() {
            const icon = document.getElementById('musicIcon');
            const text = document.getElementById('musicText');
            if (musicPlaying) {
                icon.textContent = '🎶';
                text.textContent = 'Sonando';
            } else {
                icon.textContent = '🎵';
                text.textContent = 'Música';
            }
        }

        document.getElementById('musicBtn').addEventListener('click', (e) => {
            e.stopPropagation();
            wiggleElement(e.currentTarget);
            if (musicPlaying) pauseAudio();
            else unlockAndStartAudio();
        });

        // =========================================================
        // 3. INTERACCIÓN DE MINI PESTAÑITAS Y APERTURA DEL SOBRE
        // =========================================================
        function wiggleElement(el) {
            el.classList.remove('pill-wiggle');
            void el.offsetWidth;
            el.classList.add('pill-wiggle');
        }

        function tapWelcomePill(btn, message) {
            wiggleElement(btn);
            const rect = btn.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top + rect.height / 2, 12, 3.8, true);

            const banner = document.getElementById('welcomePillBanner');
            banner.textContent = message;
            banner.classList.remove('bg-white/90', 'text-textoSuave');
            banner.classList.add('bg-rosaSuave', 'text-rojoCereza', 'border-fiusha');
        }

        function openEnvelope(triggerEl) {
            unlockAndStartAudio();
            const rect = triggerEl.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top + rect.height / 2, 24, 5.8, true);
            launchStarRain();

            const envelopeBox = document.getElementById('envelopeBox');
            envelopeBox.classList.add('sobre-abierto');

            setTimeout(() => {
                envelopeBox.style.opacity = '0';
                envelopeBox.style.transform = 'translateY(-14px) scale(0.98)';
            }, 340);

            setTimeout(() => {
                document.getElementById('screenEnvelope').classList.add('hidden');
                const main = document.getElementById('screenMain');
                main.classList.remove('hidden');
                main.classList.add('fade-up');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }, 680);
        }

        document.getElementById('openLetterBtn').addEventListener('click', function (e) {
            e.stopPropagation();
            openEnvelope(this);
        });

        document.getElementById('sealHeartBtn').addEventListener('click', function (e) {
            e.stopPropagation();
            openEnvelope(this);
        });

        // =========================================================
        // 4. MINI PESTAÑITAS DE LA CARTA ÍNTIMA
        // =========================================================
        function toggleExtraNote(btn, noteId) {
            wiggleElement(btn);
            const rect = btn.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top + rect.height / 2, 12, 3.8, true);

            const noteEl = document.getElementById(noteId);
            const isHidden = noteEl.classList.contains('hidden');

            document.getElementById('note-joss').classList.add('hidden');
            document.getElementById('note-suerte').classList.add('hidden');

            if (isHidden) {
                noteEl.classList.remove('hidden');
            }
        }

        // =========================================================
        // 5. CONSTELACIÓN INTERACTIVA ("NUESTRA CONSTELACIÓN ✨")
        // =========================================================
        const starDescriptions = [
            "✨ Ojitos chinos: Esa mirada tuya que me encanta desde el primer segundo.",
            "💖 Con mi primita: Ver lo linda y dulce que eres con ella me derrite.",
            "🌸 Con mi familia: Tu amabilidad y calidez hacen que todos te quieran.",
            "🐾 Nuestro Milo: El hijo perruno más consentido por ti y por mí."
        ];
        const litState = [false, false, false, false];

        function lightStar(idx, btn) {
            litState[idx] = true;
            btn.classList.add('encendida');
            wiggleElement(btn);

            const rect = btn.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top + rect.height / 2, 14, 4.2, true);

            if (litState[0] && litState[1]) {
                const l0 = document.getElementById('cLine0');
                l0.setAttribute('opacity', '0.88');
                l0.removeAttribute('stroke-dasharray');
            }
            if (litState[1] && litState[2]) {
                const l1 = document.getElementById('cLine1');
                l1.setAttribute('opacity', '0.88');
                l1.removeAttribute('stroke-dasharray');
            }
            if (litState[2] && litState[3]) {
                const l2 = document.getElementById('cLine2');
                l2.setAttribute('opacity', '0.88');
                l2.removeAttribute('stroke-dasharray');
            }

            const total = litState.filter(Boolean).length;
            document.getElementById('constellationCounter').textContent = `${total}/4 ✨`;

            const box = document.getElementById('constellationBox');
            if (total === 4) {
                box.classList.remove('bg-rosaFondo', 'text-textoSuave');
                box.classList.add('bg-rosaSuave', 'text-rojoCereza', 'border-fiusha');
                box.innerHTML = '✨ <strong>¡Constelación completa!</strong> Todo eso junto es lo que hace que seas tan especial para mí, Joss 💖.';
                launchStarRain();
            } else {
                box.textContent = starDescriptions[idx];
            }
        }

        // =========================================================
        // 6. TARJETAS FLIP 3D CON GRID 1/1
        // =========================================================
        function toggleFlipGrid(card) {
            card.classList.toggle('volteada');
            const rect = card.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top + rect.height / 2, 12, 3.8, true);
        }

        // =========================================================
        // 7. POLAROID DE CAMILO "MILO" — NUESTRO HIJO 🐾
        // =========================================================
        let miloMood = 0;
        const miloSvg = document.getElementById('miloSvg');

        function hopMilo() {
            miloSvg.classList.remove('milo-hop');
            void miloSvg.offsetWidth;
            miloSvg.classList.add('milo-hop');
        }

        function cycleMiloMood(btn) {
            wiggleElement(btn);
            miloMood = (miloMood + 1) % 3;

            document.getElementById('miloFace0').classList.toggle('hidden', miloMood !== 0);
            document.getElementById('miloFace1').classList.toggle('hidden', miloMood !== 1);
            document.getElementById('miloFace2').classList.toggle('hidden', miloMood !== 2);

            const earL = document.getElementById('miloEarL');
            const earR = document.getElementById('miloEarR');
            if (miloMood === 2) {
                earL.setAttribute('transform', 'rotate(28 36 64)');
                earR.setAttribute('transform', 'rotate(-28 104 64)');
            } else {
                earL.setAttribute('transform', 'rotate(16 36 64)');
                earR.setAttribute('transform', 'rotate(-16 104 64)');
            }

            hopMilo();
            const rect = btn.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top + rect.height / 2, 12, 4, true);
        }

        document.getElementById('miloPosePill').addEventListener('click', function (e) {
            e.stopPropagation();
            cycleMiloMood(this);
        });

        document.getElementById('miloMoodPill').addEventListener('click', function (e) {
            e.stopPropagation();
            cycleMiloMood(this);
        });

        const miloPhrases = [
            "\"¡Guau! Dice Camilo 'Milo' que eres la mejor mamá del universo ✨\"",
            "\"Milo mueve su colita cada vez que escucha tu nombre, Joss 🐾\"",
            "\"¡Más mimitos por favor! Milo te manda muchos lengüetazos 💖\"",
            "\"Dice Milo que tus ojitos chinos son sus favoritos ✨🐶\"",
            "\"Nuestro hijo Milo está súper orgulloso de ti 🌟\"",
            "\"¡Guau guau! Milo pide paseo contigo y premio doble 🦴\"",
            "\"Milo dice que haces muy feliz a papá ❤️🐾\"",
            "\"¡Qué ricos mimitos! Milo ya se quiere dormir contigo 💤\"",
            "\"Milo te quiere hasta las estrellitas y de regreso ✨💖\""
        ];

        let phraseIdx = 0;
        let miloPets = 0;

        document.getElementById('miloBubbleBtn').addEventListener('click', function (e) {
            e.stopPropagation();
            phraseIdx = (phraseIdx + 1) % miloPhrases.length;
            this.textContent = miloPhrases[phraseIdx];
            hopMilo();
            const rect = this.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top, 10, 3.6, true);
        });

        document.getElementById('petMiloBtn').addEventListener('click', function (e) {
            e.stopPropagation();
            wiggleElement(this);
            miloPets++;
            document.getElementById('miloCounter').textContent = miloPets;

            phraseIdx = (phraseIdx + 1) % miloPhrases.length;
            document.getElementById('miloBubbleBtn').textContent = miloPhrases[phraseIdx];

            hopMilo();
            const rect = this.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top - 20, 16, 4.6, true);
        });

        // =========================================================
        // 8. CIERRE INTERACTIVO
        // =========================================================
        function tapFooterPill(btn, msg) {
            wiggleElement(btn);
            const rect = btn.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top + rect.height / 2, 12, 3.8, true);
            const footerMsg = document.getElementById('footerPillMessage');
            footerMsg.textContent = msg;
            footerMsg.classList.remove('text-textoSuave');
            footerMsg.classList.add('text-rojoCereza');
        }

        document.getElementById('starShowerBtn').addEventListener('click', function (e) {
            e.stopPropagation();
            const rect = this.getBoundingClientRect();
            spawnSparkles(rect.left + rect.width / 2, rect.top, 24, 6.2, true);
            launchStarRain();
        });
    </script>
</body>
</html>
```
