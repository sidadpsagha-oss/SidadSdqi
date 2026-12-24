<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ساختەکار - ساختەکاری بگرە</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Vazirmatn Font -->
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;700;800;900&display=swap" rel="stylesheet">
    <!-- Tone.js for sound effects -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.min.js"></script>

    <style>
        body {
            font-family: 'Vazirmatn', sans-serif;
            background-color: #fafafa;
            color: #111827;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        /* دیزاینا کارتێن سەرەکی وەک imposter.app */
        .app-card {
            background: #ffffff;
            border: 1px solid #e5e7eb;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
            border-radius: 1.5rem;
        }

        .menu-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 1rem 1.25rem;
            background: #ffffff;
            border-bottom: 1px solid #f3f4f6;
            cursor: pointer;
            transition: background-color 0.15s ease;
        }
        .menu-row:first-child {
            border-top-left-radius: 1.25rem;
            border-top-right-radius: 1.25rem;
        }
        .menu-row:last-child {
            border-bottom: none;
            border-bottom-left-radius: 1.25rem;
            border-bottom-right-radius: 1.25rem;
        }
        .menu-row:active {
            background-color: #f9fafb;
        }

        /* ئەنیمەیشنا زڤرینا کارتی (Tap to reveal) */
        .perspective-1000 {
            perspective: 1000px;
        }
        .card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            transform-style: preserve-3d;
        }
        .card-flipped {
            transform: rotateY(180deg);
        }
        .card-front, .card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            border-radius: 2rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 2rem;
            box-shadow: 0 15px 35px -10px rgba(0, 0, 0, 0.12);
        }
        .card-back {
            transform: rotateY(180deg);
        }

        /* ستایلێ دوگما سەرەکی */
        .btn-primary {
            background: #111827;
            color: #ffffff;
            border-radius: 1rem;
            font-weight: 800;
            transition: transform 0.1s ease, background-color 0.2s ease;
        }
        .btn-primary:active {
            transform: scale(0.97);
        }
        .btn-primary:disabled {
            background: #e5e7eb;
            color: #9ca3af;
            cursor: not-allowed;
        }

        .btn-secondary {
            background: #f3f4f6;
            color: #111827;
            border-radius: 1rem;
            font-weight: 700;
            transition: background-color 0.2s ease;
        }
        .btn-secondary:hover {
            background: #e5e7eb;
        }

        /* سکروڵبار */
        ::-webkit-scrollbar { width: 5px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #d1d5db; border-radius: 10px; }

        /* تۆست (ئاگادارکردنەوە) */
        #toastBox {
            transition: opacity 0.25s ease, transform 0.25s ease;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center px-4 py-4">

    <!-- سەرپەڕ (Header) -->
    <header class="w-full max-w-md flex items-center justify-between mb-6 pt-2">
        <div class="flex items-center gap-2.5 cursor-pointer" onclick="handleHeaderHomeClick()">
            <div class="w-10 h-10 rounded-2xl bg-black text-white flex items-center justify-center text-xl shadow-md">
                👻
            </div>
            <div>
                <h1 class="text-xl font-black tracking-tight text-gray-900 leading-none">ساختەکار</h1>
                <span class="text-[11px] text-gray-500 font-semibold">ساختەکاری بگرە</span>
            </div>
        </div>
        <div class="flex items-center gap-2">
            <span id="onlineBadge" class="hidden px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold items-center gap-1">
                <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> ئۆنلاین
            </span>
            <button onclick="openModal('howToPlayModal')" class="w-9 h-9 rounded-full bg-white border border-gray-200 flex items-center justify-center text-gray-600 hover:text-black shadow-sm transition" title="چەوانیا یاریێ">
                <i class="fa-solid fa-question text-sm"></i>
            </button>
        </div>
    </header>

    <!-- تۆستا ئاگادارکردنەوێ (Message Box) -->
    <div id="toastBox" class="fixed top-4 left-1/2 -translate-x-1/2 z-[100] hidden opacity-0 bg-gray-900 text-white px-5 py-3 rounded-2xl shadow-xl text-sm font-bold flex items-center gap-2 max-w-[90vw]">
        <i id="toastIcon" class="fa-solid fa-circle-info"></i>
        <span id="toastText"></span>
    </div>

    <!-- ناڤەڕۆکا سەرەکی (Mobile-first width like imposter.app) -->
    <main class="w-full max-w-md flex-1 flex flex-col">

        <!-- 1. شاشەیا سەرەکی (Main Setup Screen) -->
        <section id="homeScreen" class="w-full flex flex-col gap-5">
            <div class="text-center px-2">
                <h2 class="text-2xl font-black text-gray-900 mb-1.5">ساختەکاری بگرە</h2>
                <p class="text-sm text-gray-500 leading-relaxed">
                    ڕێنمایان ڕوون بکە، پاشی مۆبایلێ بدە دەستێ ئێک یان ب شێوێ ئۆنلاین یاریێ بکەن. هەر یاریکەرەک دێ ب نهێنی ڕۆلێ خۆ بینیت — پاشی گۆمان دەستپێدکەت.
                </p>
            </div>

            <!-- هەلبژاردنا جۆرێ یاریێ -->
            <div class="grid grid-cols-2 gap-2.5">
                <button class="p-3 rounded-2xl border-2 border-black bg-white text-right shadow-sm">
                    <div class="text-lg mb-1">📱</div>
                    <div class="font-bold text-sm text-gray-900">مۆبایلێ بدە دەستێ ئێک</div>
                    <div class="text-[11px] text-gray-500">هەمی ل سەر ئێک شاشە</div>
                </button>
                <button onclick="openOnlineMenu()" class="p-3 rounded-2xl border border-gray-200 bg-white text-right shadow-sm hover:border-black transition relative overflow-hidden">
                    <span class="absolute top-2 left-2 px-1.5 py-0.5 rounded-md bg-emerald-100 text-emerald-700 text-[9px] font-black">نوو</span>
                    <div class="text-lg mb-1">🌍</div>
                    <div class="font-bold text-sm text-gray-900">یارییا ئۆنلاین</div>
                    <div class="text-[11px] text-gray-500">ب هەڤرا ژ هەر جهەکێ</div>
                </button>
            </div>

            <!-- لیستا ڕێکخستنان (وەک imposter.app) -->
            <div class="app-card overflow-hidden">
                <!-- یاریکەر -->
                <div class="menu-row" onclick="showScreen('playersScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">☝️</span>
                        <span class="font-bold text-gray-900">یاریکەر</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold">
                        <span id="summaryPlayers">3</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400"></i>
                    </div>
                </div>

                <!-- ساختەکار -->
                <div class="menu-row" onclick="openSubSettings('impostersScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">👻</span>
                        <span class="font-bold text-gray-900">ساختەکار</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold">
                        <span id="summaryImposters">1</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400"></i>
                    </div>
                </div>

                <!-- ئیشارەت بۆ ساختەکاری -->
                <div class="menu-row" onclick="toggleHint()">
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">🔎</span>
                        <span class="font-bold text-gray-900">ئیشارەت بۆ ساختەکاری</span>
                    </div>
                    <label class="relative inline-flex items-center cursor-pointer pointer-events-none">
                        <input type="checkbox" id="hintToggle" checked class="sr-only peer">
                        <div class="w-11 h-6 bg-gray-200 rounded-full peer peer-checked:bg-black after:content-[''] after:absolute after:top-[2px] after:right-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:after:translate-x-[-100%]"></div>
                    </label>
                </div>

                <!-- پۆلێن پەیڤان -->
                <div class="menu-row" onclick="openSubSettings('categoriesScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">👀</span>
                        <span class="font-bold text-gray-900">پۆلێن پەیڤان</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold text-sm">
                        <span id="summaryCategories">پەیڤێن سادە +7</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400"></i>
                    </div>
                </div>

                <!-- پەیڤێن تایبەت (Custom Words) -->
                <div class="menu-row" onclick="openSubSettings('customWordsScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">✍️</span>
                        <span class="font-bold text-gray-900">پەیڤێن تایبەت</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold text-sm">
                        <span id="summaryCustom">0 پەیڤ</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400"></i>
                    </div>
                </div>

                <!-- سنورێ دەمی (Time Limit) -->
                <div class="menu-row" onclick="toggleTimeLimit()">
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">⏰</span>
                        <span class="font-bold text-gray-900">سنورێ دەمی</span>
                    </div>
                    <label class="relative inline-flex items-center cursor-pointer pointer-events-none">
                        <input type="checkbox" id="timeLimitToggle" checked class="sr-only peer">
                        <div class="w-11 h-6 bg-gray-200 rounded-full peer peer-checked:bg-black after:content-[''] after:absolute after:top-[2px] after:right-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:after:translate-x-[-100%]"></div>
                    </label>
                </div>

                <!-- ماوێ یاریێ (Duration) -->
                <div class="menu-row" id="durationRow" onclick="openSubSettings('durationScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">🕒</span>
                        <span class="font-bold text-gray-900">ماوە</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold text-sm">
                        <span id="summaryDuration">3 خولەک</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400"></i>
                    </div>
                </div>
            </div>

            <!-- دوگما دەستپێکرنێ -->
            <button onclick="startGame()" class="btn-primary w-full py-4 text-lg shadow-lg flex items-center justify-center gap-2">
                دەستپێکرنا یاریێ
            </button>
        </section>

        <!-- 2. شاشەیا یاریکەران (Players Sub-screen) -->
        <section id="playersScreen" class="w-full hidden flex-col gap-4">
            <div class="flex items-center justify-between">
                <button onclick="backFromSettings()" class="text-sm font-bold text-gray-600 hover:text-black flex items-center gap-1">
                    <i class="fa-solid fa-arrow-right"></i> زڤرین
                </button>
                <h2 class="text-lg font-black text-gray-900">یاریکەر</h2>
                <button onclick="resetPlayers()" class="text-xs font-bold text-red-500 hover:text-red-700">ژێبرنا هەمیان</button>
            </div>

            <div class="app-card p-3 flex flex-col gap-2" id="playersListContainer"></div>

            <button onclick="addPlayer()" class="btn-secondary w-full py-3.5 text-sm flex items-center justify-center gap-2 border border-gray-200">
                <i class="fa-solid fa-plus"></i> زێدەکرنا یاریکەری
            </button>
        </section>

        <!-- 3. شاشەیا ساختەکاران (Imposters Sub-screen) -->
        <section id="impostersScreen" class="w-full hidden flex-col gap-4">
            <div class="flex items-center justify-between">
                <button onclick="backFromSettings()" class="text-sm font-bold text-gray-600 hover:text-black flex items-center gap-1">
                    <i class="fa-solid fa-arrow-right"></i> زڤرین
                </button>
                <h2 class="text-lg font-black text-gray-900">ساختەکار</h2>
                <div class="w-10"></div>
            </div>

            <div class="app-card p-5 flex flex-col items-center gap-4 text-center">
                <div class="text-5xl">👻</div>
                <p class="text-sm text-gray-500">چەند یاریکەر د ڤێ گەڕێ دا بلا ساختەکار بن؟</p>
                <div class="flex items-center gap-6">
                    <button onclick="changeImposters(-1)" class="w-12 h-12 rounded-2xl bg-gray-100 hover:bg-gray-200 text-2xl font-bold flex items-center justify-center">-</button>
                    <span id="imposterCountDisplay" class="text-4xl font-black text-gray-900 w-10">1</span>
                    <button onclick="changeImposters(1)" class="w-12 h-12 rounded-2xl bg-gray-100 hover:bg-gray-200 text-2xl font-bold flex items-center justify-center">+</button>
                </div>
                <span class="text-xs text-gray-400">هەتا نیڤا ژمارا یاریکەران دکەڤیت</span>
            </div>
        </section>

        <!-- 4. شاشەیا پۆلێن پەیڤان (Categories Sub-screen) -->
        <section id="categoriesScreen" class="w-full hidden flex-col gap-4">
            <div class="flex items-center justify-between">
                <button onclick="backFromSettings()" class="text-sm font-bold text-gray-600 hover:text-black flex items-center gap-1">
                    <i class="fa-solid fa-arrow-right"></i> زڤرین
                </button>
                <h2 class="text-lg font-black text-gray-900">پۆلێن پەیڤان</h2>
                <button onclick="selectAllCategories()" class="text-xs font-bold text-indigo-600">هەمیان هەلبژێرە</button>
            </div>

            <div id="categoriesListContainer" class="app-card overflow-hidden"></div>
        </section>

        <!-- 5. شاشەیا پەیڤێن تایبەت (Custom Words Sub-screen) -->
        <section id="customWordsScreen" class="w-full hidden flex-col gap-4">
            <div class="flex items-center justify-between">
                <button onclick="backFromSettings()" class="text-sm font-bold text-gray-600 hover:text-black flex items-center gap-1">
                    <i class="fa-solid fa-arrow-right"></i> زڤرین
                </button>
                <h2 class="text-lg font-black text-gray-900">پەیڤێن تایبەت</h2>
                <div class="w-10"></div>
            </div>

            <div class="app-card p-4 flex flex-col gap-3">
                <p class="text-xs text-gray-500">پەیڤێن خۆ لێرە زێدە بکە دا پۆلەکا تایبەت بۆ خۆ چێکەی. ب کێمی 3 پەیڤان زێدە بکە.</p>
                <div class="flex gap-2">
                    <input type="text" id="customWordInput" placeholder="پەیڤەکێ بنڤیسە..." class="flex-1 px-4 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-black">
                    <button onclick="addCustomWord()" class="btn-primary px-5 py-2.5 text-sm">زێدەکرن</button>
                </div>
                <div id="customWordsList" class="flex flex-wrap gap-2 mt-2"></div>
            </div>
        </section>

        <!-- 6. شاشەیا ماوێ یاریێ (Duration Sub-screen) -->
        <section id="durationScreen" class="w-full hidden flex-col gap-4">
            <div class="flex items-center justify-between">
                <button onclick="backFromSettings()" class="text-sm font-bold text-gray-600 hover:text-black flex items-center gap-1">
                    <i class="fa-solid fa-arrow-right"></i> زڤرین
                </button>
                <h2 class="text-lg font-black text-gray-900">ماوێ گەڕێ</h2>
                <div class="w-10"></div>
            </div>

            <div class="app-card overflow-hidden" id="durationOptions">
                <div class="menu-row" onclick="setDuration(1)">
                    <span class="font-bold">1 خولەک</span>
                    <i class="fa-solid fa-check text-black hidden check-icon" id="durCheck1"></i>
                </div>
                <div class="menu-row" onclick="setDuration(2)">
                    <span class="font-bold">2 خولەک</span>
                    <i class="fa-solid fa-check text-black hidden check-icon" id="durCheck2"></i>
                </div>
                <div class="menu-row" onclick="setDuration(3)">
                    <span class="font-bold">3 خولەک</span>
                    <i class="fa-solid fa-check text-black check-icon" id="durCheck3"></i>
                </div>
                <div class="menu-row" onclick="setDuration(5)">
                    <span class="font-bold">5 خولەک</span>
                    <i class="fa-solid fa-check text-black hidden check-icon" id="durCheck5"></i>
                </div>
                <div class="menu-row" onclick="setDuration(10)">
                    <span class="font-bold">10 خولەک</span>
                    <i class="fa-solid fa-check text-black hidden check-icon" id="durCheck10"></i>
                </div>
            </div>
        </section>

        <!-- 7. شاشەیا نیشادانا کارتی (Tap to reveal - Local Mode) -->
        <section id="cardScreen" class="w-full hidden flex-col items-center gap-5">
            <div class="w-full flex items-center justify-between px-1">
                <span class="text-sm font-bold text-gray-500" id="cardProgress">1 ژ 3</span>
                <button onclick="openModal('leaveGameModal')" class="text-sm font-bold text-gray-500 hover:text-red-500">داخستن</button>
            </div>

            <div class="w-full h-96 perspective-1000 cursor-pointer" onclick="flipCard()">
                <div id="roleCard" class="card-inner">
                    <div class="card-front bg-white border border-gray-200">
                        <div class="w-16 h-16 rounded-2xl bg-gray-100 flex items-center justify-center text-3xl mb-4">☝️</div>
                        <h3 id="cardPlayerName" class="text-2xl font-black text-gray-900 mb-2">یاریکەرێ 1</h3>
                        <p class="text-sm text-gray-500 max-w-[220px] mb-6 leading-relaxed">
                            ل سەر کارتی بدە دا پەیڤێ ببینی. پشتڕاست بە چ کەسێ دی نابینیت.
                        </p>
                        <div class="px-5 py-2.5 rounded-xl bg-black text-white font-bold text-sm">
                            کلیک بکە بۆ دیتنێ
                        </div>
                    </div>

                    <div id="cardBack" class="card-back text-white">
                        <div id="cardRoleEmoji" class="text-5xl mb-3"></div>
                        <div id="cardRoleLabel" class="text-xs font-bold uppercase tracking-widest px-3 py-1 rounded-full bg-white/20 mb-2"></div>
                        <h3 id="cardSecretWord" class="text-3xl font-black mb-3 text-center"></h3>
                        <p id="cardHintText" class="text-sm opacity-90 max-w-[240px] leading-relaxed text-center"></p>
                    </div>
                </div>
            </div>

            <button id="nextPlayerBtn" onclick="nextPlayer()" class="w-full py-4 rounded-2xl bg-gray-200 text-gray-400 font-bold text-lg transition cursor-not-allowed" disabled>
                یاریکەرێ دی
            </button>
        </section>

        <!-- 8. شاشەیا دەمژمێرێ (Timer Screen - Local Mode) -->
        <section id="timerScreen" class="w-full hidden flex-col items-center gap-5 text-center">
            <div class="w-full flex items-center justify-between px-1">
                <span class="text-sm font-bold text-gray-500">دەمژمێر</span>
                <button onclick="openModal('leaveGameModal')" class="text-sm font-bold text-gray-500 hover:text-red-500">داخستن</button>
            </div>

            <div class="app-card w-full p-8 flex flex-col items-center gap-4">
                <div class="text-sm font-bold text-gray-500">گەنگەشێ بکەن و دەنگێ خۆ بدەن کا کی ساختەکارە</div>
                <div id="timerDisplay" class="text-6xl font-black font-mono text-gray-900 tracking-tight my-2">03:00</div>
                
                <div class="flex gap-3 w-full">
                    <button onclick="toggleTimer()" id="timerToggleBtn" class="btn-secondary flex-1 py-3 text-sm">ڕاوەستاندن</button>
                    <button onclick="closeRound()" class="btn-primary flex-1 py-3 text-sm">داخستنا گەڕێ</button>
                </div>
            </div>

            <div class="app-card w-full p-4 text-right">
                <div class="text-xs font-bold text-gray-400 mb-1">پرسیارا ئێکێ بلا ژ لایێ ڤی بیت:</div>
                <div id="starterPlayerDisplay" class="text-lg font-black text-gray-900">یاریکەرێ 1</div>
            </div>
        </section>

        <!-- 9. شاشەیا ئاشکراکرنێ (Who is it? Reveal Screen - Local Mode) -->
        <section id="revealScreen" class="w-full hidden flex-col items-center gap-5 text-center">
            <div class="app-card w-full p-8 flex flex-col items-center gap-4">
                <div class="text-5xl">🤔</div>
                <h2 class="text-2xl font-black text-gray-900">کی یە؟</h2>
                <p class="text-sm text-gray-500 max-w-xs">
                    گەڕ ب دوماهی هات. گەنگەشێ بکەن و دەنگێ خۆ بدەن کا هەڤالێ کیژ یە ساختەکار!
                </p>
                
                <div id="revealResultsBox" class="hidden w-full flex-col gap-3 mt-2">
                    <div class="p-4 rounded-2xl bg-rose-50 border border-rose-200">
                        <div class="text-xs font-bold text-rose-500 mb-1">ساختەکار ئەڤە بوون:</div>
                        <div id="finalImpostersList" class="text-2xl font-black text-rose-700"></div>
                    </div>
                    <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200">
                        <div class="text-xs font-bold text-emerald-600 mb-1">پەیڤا نهێنی:</div>
                        <div id="finalSecretWord" class="text-2xl font-black text-emerald-800"></div>
                        <div id="finalCategoryName" class="text-xs text-emerald-600 mt-1"></div>
                    </div>
                </div>

                <button id="revealImposterBtn" onclick="showFinalReveal()" class="btn-primary w-full py-4 text-lg mt-2">
                    ئاشکراکرنا ساختەکاری
                </button>

                <div id="afterRevealButtons" class="hidden w-full flex-col gap-2.5 mt-2">
                    <button onclick="startGame()" class="btn-primary w-full py-3.5 text-base">دووبارە دەستپێکرن</button>
                    <button onclick="goHome()" class="btn-secondary w-full py-3.5 text-base">زڤرین بۆ مێنیویا سەرەکی</button>
                </div>
            </div>
        </section>

        <!-- ==================== شاشەیێن ئۆنلاین (Among Us Style) ==================== -->

        <!-- 10. مێنیویا ئۆنلاین (Create / Join) -->
        <section id="onlineMenuScreen" class="w-full hidden flex-col gap-5">
            <div class="flex items-center justify-between">
                <button onclick="showScreen('homeScreen')" class="text-sm font-bold text-gray-600 hover:text-black flex items-center gap-1">
                    <i class="fa-solid fa-arrow-right"></i> زڤرین
                </button>
                <h2 class="text-lg font-black text-gray-900">یارییا ئۆنلاین</h2>
                <div class="w-10"></div>
            </div>

            <div class="app-card p-5 flex flex-col gap-4">
                <div class="text-center">
                    <div class="text-4xl mb-2">🌍</div>
                    <h3 class="text-xl font-black text-gray-900">ب هەڤرا یاریێ بکەن</h3>
                    <p class="text-xs text-gray-500 mt-1">هەر ئێک ب مۆبایلا خۆ! هۆست ژوورەکێ دروست دکەت و هەڤال ب کۆدی جۆین دبن.</p>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-600 mb-1.5">ناڤێ تە</label>
                    <input type="text" id="onlinePlayerName" placeholder="بۆ نموونە: ئارام، دلێر..." maxlength="20" class="w-full px-4 py-3 rounded-xl border border-gray-300 text-sm font-bold focus:outline-none focus:border-black">
                </div>

                <div class="flex flex-col gap-2.5 pt-1">
                    <button id="createRoomBtn" onclick="createOnlineRoom()" class="btn-primary w-full py-3.5 text-base flex items-center justify-center gap-2">
                        <i class="fa-solid fa-crown text-amber-400"></i> دروستکرنا ژوورێ (هۆست)
                    </button>
                    
                    <div class="relative flex py-2 items-center">
                        <div class="flex-grow border-t border-gray-200"></div>
                        <span class="flex-shrink mx-3 text-gray-400 text-xs font-bold">یان چوونا ناڤ ژوورێ</span>
                        <div class="flex-grow border-t border-gray-200"></div>
                    </div>

                    <div class="flex gap-2">
                        <input type="text" id="joinRoomCodeInput" placeholder="کۆدێ ژوورێ" maxlength="4" inputmode="numeric" class="flex-1 px-4 py-3 rounded-xl border border-gray-300 text-center font-mono font-black tracking-widest text-lg focus:outline-none focus:border-black uppercase">
                        <button id="joinRoomBtn" onclick="joinOnlineRoom()" class="btn-secondary px-6 py-3 text-sm font-black border border-gray-200">
                            جۆین
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- 11. ژوورێ چاڤەڕێکرنێ (Online Waiting Lobby) -->
        <section id="onlineLobbyScreen" class="w-full hidden flex-col gap-4">
            <div class="flex items-center justify-between">
                <button onclick="openModal('leaveRoomModal')" class="text-sm font-bold text-red-500 hover:text-red-700 flex items-center gap-1">
                    <i class="fa-solid fa-right-from-bracket"></i> دەرکەتن
                </button>
                <span class="text-xs font-bold text-gray-500">ژوورێ چاڤەڕێکرنێ</span>
                <span id="lobbyPlayerCountBadge" class="px-2.5 py-1 rounded-full bg-gray-900 text-white text-xs font-bold">1</span>
            </div>

            <!-- کۆدێ ژوورێ -->
            <div class="app-card p-5 text-center flex flex-col items-center gap-2 bg-gradient-to-b from-white to-gray-50">
                <span class="text-xs font-bold text-gray-500">کۆدێ ژوورێ (بۆ هەڤالان بهنێرە)</span>
                <div class="flex items-center gap-3 mt-1">
                    <span id="displayRoomCode" class="text-4xl font-black font-mono tracking-[0.25em] text-gray-900 bg-gray-100 px-5 py-2 rounded-2xl border border-gray-200">----</span>
                    <button onclick="copyRoomCode()" class="w-12 h-12 rounded-2xl bg-black text-white flex items-center justify-center hover:bg-gray-800 transition shadow-sm" title="کۆپیکرن">
                        <i class="fa-regular fa-copy text-lg"></i>
                    </button>
                </div>
            </div>

            <!-- لیستا یاریکەرێن جۆینبووین -->
            <div class="app-card p-4 flex flex-col gap-2.5">
                <div class="flex items-center justify-between px-1">
                    <span class="text-sm font-black text-gray-900">یاریکەرێن د ژوورێ دا</span>
                    <span class="text-[11px] font-bold text-gray-400">زیندوو</span>
                </div>
                <div id="lobbyPlayersList" class="flex flex-col gap-2 max-h-48 overflow-y-auto pr-1"></div>
            </div>

            <!-- ڕێکخستنێن یاریێ (تنێ هۆست دشێت بگۆڕیت) -->
            <div class="app-card overflow-hidden">
                <div class="px-4 py-2.5 bg-gray-50 border-b border-gray-100 flex items-center justify-between">
                    <span class="text-xs font-black text-gray-600">ڕێکخستنێن ژوورێ</span>
                    <span id="hostOnlyHint" class="text-[10px] font-bold text-amber-600 bg-amber-50 px-2 py-0.5 rounded-full">تنێ هۆست</span>
                </div>
                <div class="menu-row" onclick="hostOpenSetting('impostersScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-lg">👻</span>
                        <span class="font-bold text-sm text-gray-900">ساختەکار</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold text-sm">
                        <span id="lobbySummaryImposters">1</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400 host-chevron"></i>
                    </div>
                </div>
                <div class="menu-row" onclick="hostToggleHint()">
                    <div class="flex items-center gap-3">
                        <span class="text-lg">🔎</span>
                        <span class="font-bold text-sm text-gray-900">ئیشارەت بۆ ساختەکاری</span>
                    </div>
                    <span id="lobbySummaryHint" class="text-xs font-bold px-2.5 py-1 rounded-full bg-gray-100 text-gray-800">چالاکە</span>
                </div>
                <div class="menu-row" onclick="hostOpenSetting('categoriesScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-lg">👀</span>
                        <span class="font-bold text-sm text-gray-900">پۆلێن پەیڤان</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold text-sm">
                        <span id="lobbySummaryCategories">پەیڤێن سادە +7</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400 host-chevron"></i>
                    </div>
                </div>
                <div class="menu-row" onclick="hostOpenSetting('customWordsScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-lg">✍️</span>
                        <span class="font-bold text-sm text-gray-900">پەیڤێن تایبەت</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold text-sm">
                        <span id="lobbySummaryCustom">0 پەیڤ</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400 host-chevron"></i>
                    </div>
                </div>
                <div class="menu-row" onclick="hostToggleTimeLimit()">
                    <div class="flex items-center gap-3">
                        <span class="text-lg">⏰</span>
                        <span class="font-bold text-sm text-gray-900">سنورێ دەمی</span>
                    </div>
                    <span id="lobbySummaryTimeLimit" class="text-xs font-bold px-2.5 py-1 rounded-full bg-gray-100 text-gray-800">چالاکە</span>
                </div>
                <div class="menu-row" id="lobbyDurationRow" onclick="hostOpenSetting('durationScreen')">
                    <div class="flex items-center gap-3">
                        <span class="text-lg">🕒</span>
                        <span class="font-bold text-sm text-gray-900">ماوە</span>
                    </div>
                    <div class="flex items-center gap-2 text-gray-500 font-semibold text-sm">
                        <span id="lobbySummaryDuration">3 خولەک</span>
                        <i class="fa-solid fa-chevron-left text-xs text-gray-400 host-chevron"></i>
                    </div>
                </div>
            </div>

            <!-- دوگما دەستپێکرنێ بۆ هۆست یان پەیاما چاڤەڕێکرنێ بۆ یاریکەرێن دی -->
            <div id="hostStartContainer" class="hidden flex-col gap-2">
                <button id="onlineStartGameBtn" onclick="startOnlineGame()" class="btn-primary w-full py-4 text-lg shadow-lg">
                    دەستپێکرنا یاریێ
                </button>
                <p id="minPlayersWarning" class="text-center text-xs font-bold text-amber-600 hidden">ب کێمی 3 یاریکەر پێدڤینە بۆ دەستپێکرنێ</p>
            </div>

            <div id="playerWaitingBox" class="hidden app-card p-4 text-center">
                <div class="flex items-center justify-center gap-2 text-sm font-bold text-gray-700">
                    <i class="fa-solid fa-spinner fa-spin text-black"></i>
                    <span>ل چاڤەڕێیا هۆستی یە دا یاریێ دەستپێ بکەت...</span>
                </div>
            </div>
        </section>

        <!-- 12. شاشەیا یارییا ئۆنلاین (کارت + دەمژمێر) -->
        <section id="onlineGameScreen" class="w-full hidden flex-col items-center gap-4">
            <div class="w-full flex items-center justify-between px-1">
                <span class="text-xs font-bold text-gray-500">ژوور: <span id="gameRoomCodeLabel" class="font-mono text-gray-900">----</span></span>
                <button onclick="openModal('leaveRoomModal')" class="text-xs font-bold text-red-500 hover:text-red-700">دەرکەتن</button>
            </div>

            <!-- دەمژمێرا هەڤبەش -->
            <div id="onlineTimerCard" class="app-card w-full p-4 flex items-center justify-between">
                <div class="text-right">
                    <div class="text-[11px] font-bold text-gray-400">دەمێ مای</div>
                    <div id="onlineTimerDisplay" class="text-3xl font-black font-mono text-gray-900">03:00</div>
                </div>
                <div class="text-left">
                    <div class="text-[11px] font-bold text-gray-400">دەستپێکەرا پرسیارێ:</div>
                    <div id="onlineStarterDisplay" class="text-sm font-black text-gray-900">---</div>
                </div>
            </div>

            <!-- کارتا نهێنی یا ڤی یاریکەری (Tap to reveal) -->
            <div class="w-full h-80 perspective-1000 cursor-pointer" onclick="flipOnlineCard()">
                <div id="onlineRoleCard" class="card-inner">
                    <div class="card-front bg-white border border-gray-200">
                        <div class="w-16 h-16 rounded-2xl bg-gray-100 flex items-center justify-center text-3xl mb-4">🤫</div>
                        <h3 id="onlineCardPlayerName" class="text-2xl font-black text-gray-900 mb-2">ڕۆلێ تە</h3>
                        <p class="text-sm text-gray-500 max-w-[220px] mb-5 leading-relaxed">
                            ل سەر کارتی بدە دا ب نهێنی ڕۆلێ خۆ و پەیڤێ ببینی.
                        </p>
                        <div class="px-5 py-2.5 rounded-xl bg-black text-white font-bold text-sm">
                            کلیک بکە بۆ دیتنێ
                        </div>
                    </div>

                    <div id="onlineCardBack" class="card-back text-white">
                        <div id="onlineCardRoleEmoji" class="text-5xl mb-2"></div>
                        <div id="onlineCardRoleLabel" class="text-xs font-bold uppercase tracking-widest px-3 py-1 rounded-full bg-white/20 mb-2"></div>
                        <h3 id="onlineCardSecretWord" class="text-3xl font-black mb-2 text-center"></h3>
                        <p id="onlineCardHintText" class="text-xs opacity-90 max-w-[240px] leading-relaxed text-center"></p>
                    </div>
                </div>
            </div>

            <p class="text-[11px] text-gray-400 font-semibold text-center">دشێی جارەکا دی ل سەر کارتی بدەی دا پەیڤێ ڤەشێری</p>

            <!-- کۆنترۆڵێن هۆستی د ناڤ گەڕێ دا -->
            <div id="onlineHostGameControls" class="hidden w-full flex-col gap-2">
                <button onclick="hostCloseOnlineRound()" class="btn-primary w-full py-4 text-base shadow-lg">
                    داخستنا گەڕێ و ئاشکراکرن
                </button>
            </div>
        </section>

        <!-- 13. شاشەیا ئاشکراکرنێ یا ئۆنلاین (Online Reveal) -->
        <section id="onlineRevealScreen" class="w-full hidden flex-col items-center gap-4 text-center">
            <div class="app-card w-full p-7 flex flex-col items-center gap-4">
                <div class="text-5xl">🤔</div>
                <h2 class="text-2xl font-black text-gray-900">کی یە؟</h2>
                <p class="text-sm text-gray-500 max-w-xs">
                    گەڕ ب دوماهی هات. گەنگەشێ بکەن و دەنگێ خۆ بدەن کا کی ساختەکارە!
                </p>

                <!-- ئەنجام پشتی هۆست ئاشکرا دکەت -->
                <div id="onlineRevealResultsBox" class="hidden w-full flex-col gap-3 mt-1">
                    <div class="p-4 rounded-2xl bg-rose-50 border border-rose-200">
                        <div class="text-xs font-bold text-rose-500 mb-1">ساختەکار ئەڤە بوون:</div>
                        <div id="onlineFinalImpostersList" class="text-2xl font-black text-rose-700"></div>
                    </div>
                    <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200">
                        <div class="text-xs font-bold text-emerald-600 mb-1">پەیڤا نهێنی:</div>
                        <div id="onlineFinalSecretWord" class="text-2xl font-black text-emerald-800"></div>
                        <div id="onlineFinalCategoryName" class="text-xs text-emerald-600 mt-1"></div>
                    </div>
                </div>

                <!-- دوگمێن هۆستی -->
                <div id="onlineHostRevealControls" class="hidden w-full flex-col gap-2.5 mt-2">
                    <button id="onlineRevealImposterBtn" onclick="hostRevealOnlineImposter()" class="btn-primary w-full py-4 text-lg">
                        ئاشکراکرنا ساختەکاری
                    </button>
                    <div id="onlineHostAfterRevealBtns" class="hidden w-full flex-col gap-2.5">
                        <button onclick="startOnlineGame()" class="btn-primary w-full py-3.5 text-base flex items-center justify-center gap-2">
                            <i class="fa-solid fa-rotate-right"></i> دووبارە دەستپێکرن (پەیڤەکا نوو)
                        </button>
                        <button onclick="hostReturnToLobby()" class="btn-secondary w-full py-3.5 text-base">
                            زڤرین بۆ ژوورێ
                        </button>
                    </div>
                </div>

                <!-- پەیام بۆ یاریکەرێن دی -->
                <div id="onlinePlayerRevealWaiting" class="hidden w-full py-3 px-4 rounded-2xl bg-gray-100 text-gray-600 text-xs font-bold">
                    ل چاڤەڕێیا هۆستی یە دا ئەنجامی ئاشکرا بکەت یان گەڕەکا نوو دەستپێ بکەت...
                </div>
            </div>
        </section>

    </main>

    <!-- مۆداڵا چەوانیا یاریێ (How to Play Modal) -->
    <div id="howToPlayModal" class="fixed inset-0 bg-black/50 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 flex flex-col gap-4 shadow-2xl">
            <div class="flex items-center justify-between">
                <h3 class="text-lg font-black text-gray-900">چەوانیا یاریێ</h3>
                <button onclick="closeModal('howToPlayModal')" class="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center text-gray-500 hover:text-black">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="flex flex-col gap-3 text-sm text-gray-600 leading-relaxed">
                <div class="flex gap-3">
                    <span class="w-6 h-6 rounded-full bg-black text-white text-xs font-bold flex items-center justify-center shrink-0">1</span>
                    <p><strong class="text-gray-900">کارتان هەلبژێرن:</strong> هەر یاریکەرەک ب نهێنی ڕۆلێ خۆ دبینیت. ئێک ژ هەوە ساختەکارە و پەیڤا نهێنی نزانیت.</p>
                </div>
                <div class="flex gap-3">
                    <span class="w-6 h-6 rounded-full bg-black text-white text-xs font-bold flex items-center justify-center shrink-0">2</span>
                    <p><strong class="text-gray-900">ئیشارەتان بدەن:</strong> دەمژمێر دەستپێدکەت. هەر کەسەک پەیڤەکا نێزیک ب پەیڤا نهێنی دێ بێژیت.</p>
                </div>
                <div class="flex gap-3">
                    <span class="w-6 h-6 rounded-full bg-black text-white text-xs font-bold flex items-center justify-center shrink-0">3</span>
                    <p><strong class="text-gray-900">ئارمانج:</strong> گروپ دێ هەوڵ دەت ساختەکاری ئاشکرا بکەت، و ساختەکار دێ هەوڵ دەت پەیڤێ بزانیت.</p>
                </div>
            </div>
            <button onclick="closeModal('howToPlayModal')" class="btn-primary w-full py-3 text-sm mt-1">تێگەهشتم</button>
        </div>
    </div>

    <!-- مۆداڵا دەرکەتنێ ژ یارییا ئۆفلاین (Leave Game Modal) -->
    <div id="leaveGameModal" class="fixed inset-0 bg-black/50 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-3xl max-w-xs w-full p-6 flex flex-col gap-4 text-center shadow-2xl">
            <div class="text-4xl">🚪</div>
            <h3 class="text-lg font-black text-gray-900">دەرکەتن ژ یاریێ؟</h3>
            <p class="text-sm text-gray-500">تو پشتڕاستی کو دڤێت ژ ڤێ گەڕێ دەرکەڤی؟</p>
            <div class="flex gap-2.5">
                <button onclick="closeModal('leaveGameModal')" class="btn-secondary flex-1 py-3 text-sm">بەردەوامبە</button>
                <button onclick="confirmLeaveGame()" class="flex-1 py-3 rounded-2xl bg-red-600 text-white font-bold text-sm hover:bg-red-700 transition">دەرکەتن</button>
            </div>
        </div>
    </div>

    <!-- مۆداڵا دەرکەتنێ ژ ژوورێ ئۆنلاین (Leave Online Room Modal) -->
    <div id="leaveRoomModal" class="fixed inset-0 bg-black/50 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-3xl max-w-xs w-full p-6 flex flex-col gap-4 text-center shadow-2xl">
            <div class="text-4xl">🚪</div>
            <h3 class="text-lg font-black text-gray-900">دەرکەتن ژ ژوورێ؟</h3>
            <p id="leaveRoomDesc" class="text-sm text-gray-500">تو پشتڕاستی کو دڤێت ژ ڤێ ژوورێ دەرکەڤی؟</p>
            <div class="flex gap-2.5">
                <button onclick="closeModal('leaveRoomModal')" class="btn-secondary flex-1 py-3 text-sm">بەردەوامبە</button>
                <button onclick="confirmLeaveOnlineRoom()" class="flex-1 py-3 rounded-2xl bg-red-600 text-white font-bold text-sm hover:bg-red-700 transition">دەرکەتن</button>
            </div>
        </div>
    </div>

    <!-- Firebase SDK (Modular v11.6.1) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, getDoc, setDoc, updateDoc, deleteDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // ڕێکخستنا Firebase
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'imposter-badini-app';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;

        let fbApp = null;
        let db = null;
        let auth = null;
        let currentUser = null;
        let roomUnsubscribe = null;

        async function initFirebase() {
            if (!firebaseConfig) return false;
            try {
                if (!fbApp) {
                    fbApp = initializeApp(firebaseConfig);
                    db = getFirestore(fbApp);
                    auth = getAuth(fbApp);
                }
                if (!currentUser) {
                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        const cred = await signInWithCustomToken(auth, __initial_auth_token);
                        currentUser = cred.user;
                    } else {
                        const cred = await signInAnonymously(auth);
                        currentUser = cred.user;
                    }
                }
                return true;
            } catch (err) {
                console.error("Firebase init error:", err);
                showToast("کێشەیەک د گرێدانا سێرڤەری دا هەبوو", "error");
                return false;
            }
        }

        // پێگرتنا ژوورێ د Firestore دا (Strict Path RULE 1)
        function getRoomRef(code) {
            return doc(db, 'artifacts', appId, 'public', 'data', 'imposter_rooms', code);
        }

        // دروستکرنا ژوورەکا نوو (Host)
        window.createOnlineRoom = async function () {
            const nameInput = document.getElementById('onlinePlayerName');
            const playerName = nameInput.value.trim();
            if (!playerName) {
                showToast("هیڤیە ناڤێ خۆ بنڤیسە!", "error");
                nameInput.focus();
                return;
            }

            const btn = document.getElementById('createRoomBtn');
            btn.disabled = true;
            playSound('click');

            const ok = await initFirebase();
            if (!ok || !currentUser) {
                btn.disabled = false;
                return;
            }

            const code = Math.floor(1000 + Math.random() * 9000).toString();
            const roomData = {
                code: code,
                hostId: currentUser.uid,
                status: 'lobby', // lobby | playing | reveal
                revealed: false,
                createdAt: Date.now(),
                roundNumber: 0,
                players: [
                    { uid: currentUser.uid, name: playerName }
                ],
                settings: {
                    imposterCount: window.state.imposterCount,
                    hintsEnabled: window.state.hintsEnabled,
                    selectedCategories: [...window.state.selectedCategories],
                    customWords: [...window.state.customWords],
                    timeLimitEnabled: window.state.timeLimitEnabled,
                    durationMinutes: window.state.durationMinutes
                },
                roles: {},
                secretWord: '',
                secretCategory: '',
                starterName: '',
                roundEndsAt: 0
            };

            try {
                await setDoc(getRoomRef(code), roomData);
                window.onlineState.inRoom = true;
                window.onlineState.roomCode = code;
                window.onlineState.isHost = true;
                window.onlineState.myUid = currentUser.uid;
                window.onlineState.myName = playerName;
                subscribeToRoom(code);
                showToast("ژوور هاتە دروستکرن!", "success");
            } catch (err) {
                console.error(err);
                showToast("نەشیا ژوورێ دروست بکەت", "error");
            } finally {
                btn.disabled = false;
            }
        };

        // چوونا ناڤ ژوورێ (Join)
        window.joinOnlineRoom = async function () {
            const nameInput = document.getElementById('onlinePlayerName');
            const codeInput = document.getElementById('joinRoomCodeInput');
            const playerName = nameInput.value.trim();
            const code = codeInput.value.trim();

            if (!playerName) {
                showToast("هیڤیە ناڤێ خۆ بنڤیسە!", "error");
                nameInput.focus();
                return;
            }
            if (!code || code.length < 4) {
                showToast("هیڤیە کۆدێ ژوورێ یا درست بنڤیسە!", "error");
                codeInput.focus();
                return;
            }

            const btn = document.getElementById('joinRoomBtn');
            btn.disabled = true;
            playSound('click');

            const ok = await initFirebase();
            if (!ok || !currentUser) {
                btn.disabled = false;
                return;
            }

            try {
                const ref = getRoomRef(code);
                const snap = await getDoc(ref);
                if (!snap.exists()) {
                    showToast("ئەڤ ژوورە نەهاتە دیتن!", "error");
                    btn.disabled = false;
                    return;
                }

                const data = snap.data();
                if (data.status !== 'lobby') {
                    showToast("ئەڤ یارییە نوکە دەستپێکرییە، ل هیڤیا گەڕا نوو بە!", "error");
                    btn.disabled = false;
                    return;
                }

                let players = Array.isArray(data.players) ? [...data.players] : [];
                if (players.length >= 20) {
                    showToast("ژوور پر بوویە!", "error");
                    btn.disabled = false;
                    return;
                }

                const existingIdx = players.findIndex(p => p.uid === currentUser.uid);
                if (existingIdx >= 0) {
                    players[existingIdx].name = playerName;
                } else {
                    players.push({ uid: currentUser.uid, name: playerName });
                }

                await updateDoc(ref, { players });

                window.onlineState.inRoom = true;
                window.onlineState.roomCode = code;
                window.onlineState.isHost = (data.hostId === currentUser.uid);
                window.onlineState.myUid = currentUser.uid;
                window.onlineState.myName = playerName;
                subscribeToRoom(code);
                showToast("تو چوویە ناڤ ژوورێ!", "success");
            } catch (err) {
                console.error(err);
                showToast("کێشەیەک د چوونا ناڤ ژوورێ دا هەبوو", "error");
            } finally {
                btn.disabled = false;
            }
        };

        // گوهداریکرنا زیندوو یا گۆڕانکاریێن ژوورێ
        function subscribeToRoom(code) {
            if (roomUnsubscribe) roomUnsubscribe();
            const badge = document.getElementById('onlineBadge');
            badge.classList.remove('hidden');
            badge.classList.add('flex');

            roomUnsubscribe = onSnapshot(getRoomRef(code), (snap) => {
                if (!snap.exists()) {
                    // ژوور ژ لایێ هۆستی ڤە هاتە گرتن
                    cleanupOnlineState();
                    showToast("هۆستی ژوور داخست.", "info");
                    showScreen('onlineMenuScreen');
                    return;
                }
                const data = snap.data();
                window.onlineState.roomData = data;
                window.onlineState.isHost = (data.hostId === currentUser.uid);

                // نووکرنا شاشێ ل دویڤ دۆخا ژوورێ
                window.renderOnlineRoom(data);
            }, (err) => {
                console.error("Snapshot error:", err);
                showToast("گرێدان دگەل ژوورێ پچڕیا", "error");
            });
        }

        // نووکرنا ڕێکخستنان ژ لایێ هۆستی ڤە د Firestore دا
        window.syncHostSettingsToCloud = async function () {
            if (!window.onlineState.inRoom || !window.onlineState.isHost || !db || !currentUser) return;
            try {
                await updateDoc(getRoomRef(window.onlineState.roomCode), {
                    settings: {
                        imposterCount: window.state.imposterCount,
                        hintsEnabled: window.state.hintsEnabled,
                        selectedCategories: [...window.state.selectedCategories],
                        customWords: [...window.state.customWords],
                        timeLimitEnabled: window.state.timeLimitEnabled,
                        durationMinutes: window.state.durationMinutes
                    }
                });
            } catch (err) {
                console.error("Settings sync error:", err);
            }
        };

        // دەستپێکرنا گەڕا ئۆنلاین یان دووبارە دەستپێکرن ب پەیڤەکا نوو
        window.startOnlineGame = async function () {
            if (!window.onlineState.inRoom || !window.onlineState.isHost || !currentUser) return;
            const data = window.onlineState.roomData;
            const players = data?.players || [];
            if (players.length < 3) {
                showToast("ب کێمی 3 یاریکەر پێدڤینە بۆ دەستپێکرنێ!", "error");
                return;
            }

            playSound('click');
            const s = data.settings || window.state;
            let pool = [];
            (s.selectedCategories || ['easy']).forEach(catId => {
                const cat = window.categoriesData.find(c => c.id === catId);
                if (cat) {
                    cat.words.forEach(w => pool.push({ word: w, category: cat.name }));
                }
            });
            if (Array.isArray(s.customWords) && s.customWords.length >= 3) {
                s.customWords.forEach(w => pool.push({ word: w, category: 'پەیڤێن تایبەت' }));
            }
            if (pool.length === 0) {
                window.categoriesData[0].words.forEach(w => pool.push({ word: w, category: window.categoriesData[0].name }));
            }

            const chosen = pool[Math.floor(Math.random() * pool.length)];
            const maxImp = Math.max(1, Math.floor((players.length - 1) / 2));
            const impCount = Math.min(maxImp, s.imposterCount || 1);

            const rolesMap = {};
            players.forEach(p => rolesMap[p.uid] = 'citizen');
            let assigned = 0;
            while (assigned < impCount) {
                const randP = players[Math.floor(Math.random() * players.length)];
                if (rolesMap[randP.uid] !== 'imposter') {
                    rolesMap[randP.uid] = 'imposter';
                    assigned++;
                }
            }

            const starter = players[Math.floor(Math.random() * players.length)].name;
            const roundEndsAt = s.timeLimitEnabled ? Date.now() + ((s.durationMinutes || 3) * 60 * 1000) : 0;

            try {
                await updateDoc(getRoomRef(window.onlineState.roomCode), {
                    status: 'playing',
                    revealed: false,
                    roundNumber: (data.roundNumber || 0) + 1,
                    roles: rolesMap,
                    secretWord: chosen.word,
                    secretCategory: chosen.category,
                    starterName: starter,
                    roundEndsAt: roundEndsAt
                });
            } catch (err) {
                console.error(err);
                showToast("نەشیا یاریێ دەستپێ بکەت", "error");
            }
        };

        // داخستنا گەڕێ ژ لایێ هۆستی ڤە
        window.hostCloseOnlineRound = async function () {
            if (!window.onlineState.inRoom || !window.onlineState.isHost || !currentUser) return;
            playSound('click');
            try {
                await updateDoc(getRoomRef(window.onlineState.roomCode), {
                    status: 'reveal',
                    revealed: false
                });
            } catch (err) {
                console.error(err);
            }
        };

        // ئاشکراکرنا ساختەکاری ژ لایێ هۆستی ڤە
        window.hostRevealOnlineImposter = async function () {
            if (!window.onlineState.inRoom || !window.onlineState.isHost || !currentUser) return;
            playSound('imposter');
            try {
                await updateDoc(getRoomRef(window.onlineState.roomCode), {
                    revealed: true
                });
            } catch (err) {
                console.error(err);
            }
        };

        // زڤرینا هەمی یاریکەران بۆ ژوورێ چاڤەڕێکرنێ
        window.hostReturnToLobby = async function () {
            if (!window.onlineState.inRoom || !window.onlineState.isHost || !currentUser) return;
            playSound('click');
            try {
                await updateDoc(getRoomRef(window.onlineState.roomCode), {
                    status: 'lobby',
                    revealed: false
                });
            } catch (err) {
                console.error(err);
            }
        };

        // دەرکەتن ژ ژوورێ ئۆنلاین
        window.confirmLeaveOnlineRoom = async function () {
            closeModal('leaveRoomModal');
            const code = window.onlineState.roomCode;
            const isHost = window.onlineState.isHost;
            const data = window.onlineState.roomData;

            if (roomUnsubscribe) {
                roomUnsubscribe();
                roomUnsubscribe = null;
            }

            if (code && db && currentUser) {
                try {
                    const ref = getRoomRef(code);
                    if (isHost) {
                        await deleteDoc(ref);
                    } else if (data && Array.isArray(data.players)) {
                        const remaining = data.players.filter(p => p.uid !== currentUser.uid);
                        await updateDoc(ref, { players: remaining });
                    }
                } catch (err) {
                    console.error("Leave error:", err);
                }
            }

            cleanupOnlineState();
            showScreen('homeScreen');
        };

        function cleanupOnlineState() {
            if (roomUnsubscribe) {
                roomUnsubscribe();
                roomUnsubscribe = null;
            }
            window.stopOnlineTimer();
            window.onlineState.inRoom = false;
            window.onlineState.roomCode = '';
            window.onlineState.isHost = false;
            window.onlineState.roomData = null;
            window.onlineState.lastRoundNumber = -1;
            window.onlineState.editingFromLobby = false;
            const badge = document.getElementById('onlineBadge');
            badge.classList.add('hidden');
            badge.classList.remove('flex');
        }
    </script>

    <script>
        // داتابەیسێ پۆلان و پەیڤان (کۆمەکا بەرفرەهـ ب کوردییا بادینی + پەیڤێن گشتی یێن یاریێ)
        const categoriesData = [
            {
                id: 'easy',
                name: 'پەیڤێن سادە',
                icon: '🌟',
                words: [
                    'سێڤ', 'پشیک', 'ئاوتۆمۆبێل', 'ماڵ', 'پەرتووک', 'مۆبایل', 'ئاڤ', 'نان', 'چیا', 'بەفر',
                    'باران', 'کۆتر', 'هەسپ', 'کلیل', 'سەعات', 'پێڵاو', 'بەڕک', 'چاکەت', 'قەلەم', 'مێز',
                    'کورسی', 'پەنجەرە', 'دەرگەهـ', 'رۆژ', 'شەڤ', 'ستێرە', 'هەیڤ', 'دار', 'گول', 'بەرد',
                    'کانی', 'پرت', 'چاڤ', 'دەست', 'پێ', 'سەر', 'با', 'ئاگر', 'خۆل', 'کاغەز'
                ]
            },
            {
                id: 'food',
                name: 'خوارن و ڤەخوارن',
                icon: '🍕',
                words: [
                    'دۆلمە', 'کوتلک', 'بریانی', 'پیتزا', 'بێرگەر', 'شاورما', 'کەباب', 'ساڤار', 'پاخلاوە', 'شۆربا نیسکێ',
                    'ماستاو', 'چایا ڕەش', 'قەهوە', 'ئایس کرێم', 'چۆکلێت', 'هێک', 'پەنیر', 'هەنگڤین', 'مۆز', 'پرتەقاڵ',
                    'شوتی', 'کولیچە', 'فەلافل', 'حومس', 'تەبۆلە', 'مەقلوبە', 'بامیا', 'فاسۆلیا', 'برنج', 'سەر و پێ',
                    'ترشی', 'دووشاو', 'شیر', 'شەربەت', 'لیمۆ', 'هەنار', 'ترێ', 'خەیار', 'تەماتە', 'پیاز'
                ]
            },
            {
                id: 'places',
                name: 'جهـ و شوین',
                icon: '🗺️',
                words: [
                    'نەخۆشخانە', 'قوتابخانە', 'زانکۆ', 'فڕۆکەخانە', 'مزگەفت', 'سەرتاشخانە', 'پارک', 'دەرمانخانە', 'مارکێت', 'ئاوتێل',
                    'مەلەڤانگەهـ', 'سینەما', 'کتێبخانە', 'بانک', 'وێستگەها بەنزینێ', 'دەشت', 'پرا دەلال', 'زاخۆ', 'دهۆک', 'هەولێر',
                    'مۆزەخانە', 'قەڵا', 'بازار', 'کافێ', 'رێستۆرانت', 'بەندەڤ', 'دەریا', 'کەنار', 'دارستان', 'شکەفت',
                    'گوند', 'باژێر', 'پۆستەخانە', 'دادگەهـ', 'ستادیۆم', 'ترێنخانا', 'ئێستگەها پاسان', 'شوقە'
                ]
            },
            {
                id: 'animals',
                name: 'گیانەوەر',
                icon: '🦁',
                words: [
                    'شێر', 'پڵنگ', 'گورگ', 'ڕیڤی', 'فیل', 'زەرافە', 'کێڤرویشک', 'ئاسک', 'بزن', 'پەز',
                    'چێل', 'کەر', 'سە', 'ئەلۆ', 'کەوی', 'مار', 'دوپشک', 'ماسی', 'کیسەل', 'مێروولە',
                    'هەنگ', 'ورچ', 'مەیموون', 'شەڤشەڤۆک', 'قاز', 'مریشک', 'کەڵەشێر', 'تیمساح', 'دۆلفین', 'نەهەنگ',
                    'پەپوولە', 'جاڵجاڵۆکە', 'بەراز', 'کەمتیار', 'سمۆرە', 'کوندەبەبۆ', 'شەهین', 'قەلەڕەش'
                ]
            },
            {
                id: 'jobs',
                name: 'کار و پیشە',
                icon: '👨‍⚕️',
                words: [
                    'دکتۆر', 'مامۆستا', 'ئەندازیار', 'پۆلیس', 'پارێزەر', 'سەرتاش', 'نانپێژ', 'دارتاش', 'جۆتیار', 'شوفێر',
                    'فڕۆکەڤان', 'پەرستار', 'وێنەگر', 'هونەرمەند', 'یاریزان', 'خەیات', 'فیتەر', 'ئاگرکوژێن', 'ددانساز', 'دەرمانساز',
                    'رۆژنامەڤان', 'نڤیسەر', 'موزیکژەن', 'گۆرانیبێژ', 'کاسبکار', 'بەنا', 'کەهرەبایی', 'حەداد', 'موحاسیب', 'سەرباز'
                ]
            },
            {
                id: 'everyday',
                name: 'تشتێن ڕۆژانە',
                icon: '🛋️',
                words: [
                    'تەلەفزیۆن', 'لابتۆپ', 'جزدان', 'عەینەک', 'سەلاجە', 'تەباخ', 'گەسکێ کارەبێ', 'شاحینە', 'سەماعە', 'شامپۆ',
                    'سابین', 'فرچێ ددانان', 'ئاینە', 'تەل', 'مقەست', 'خەولی', 'بالگەهـ', 'بەتانی', 'مەنجەڵ', 'کەوچک',
                    'چەتاڵ', 'کێر', 'پەردە', 'دۆشەک', 'کۆنترۆڵ', 'پاوەربانک', 'فلاش', 'دەفتەر', 'پێنووس', 'چەتر'
                ]
            },
            {
                id: 'sports',
                name: 'وەرزش و یاری',
                icon: '⚽',
                words: [
                    'تەپاپێ', 'باسکیت بۆڵ', 'مەلەڤانی', 'شەتڕەنج', 'پوبجی', 'پاسکیل', 'بۆکسێن', 'کاغەز (وەرەق)', 'دۆمینە', 'کۆنکەن',
                    'تێنس', 'غاردان', 'یاریگەهـ', 'دادوەر', 'گۆڵ', 'میدالیا', 'کۆپە', 'فۆرمولا 1', 'گۆلف', 'سکی',
                    'کۆنگ فو', 'کەشتیڤانی', 'تەپا دەستی', 'تەپا بالێ', 'بیلیارد', 'دارت'
                ]
            },
            {
                id: 'movies',
                name: 'فلم و زنجیرە',
                icon: '🎬',
                words: [
                    'تایتانیک', 'سپاییدەرمەن', 'باتمەن', 'هاری پۆتەر', 'تۆم و جێری', 'جێسی جێری', 'ئەڤاتار', 'ئینتەرستێلار', 'یارییا تەختێ (GOT)', 'بریکینگ باد',
                    'یارییا سکوید (Squid Game)', 'جۆکەر', 'ماتریکس', 'فڕۆکەیێن کاغەزی', 'شێرێ شا', 'فروزن', 'شەڕێ ئەستێران', 'سەرکێشی', 'کۆمیدی', 'ترسناک'
                ]
            },
            {
                id: 'nature_tech',
                name: 'سروشت و تەکنۆلۆژیا',
                icon: '🌐',
                words: [
                    'ئینتەرنێت', 'مانگەدەستکرد', 'رۆبۆت', 'کامێرا', 'درۆن', 'کیبۆرد', 'ماوس', 'سێرڤەر', 'ڤۆڵکان', 'لەرزینا ئەردی',
                    'شەپۆل', 'ئۆقیانووس', 'بیابان', 'زەلکاو', 'کەشکەلان', 'رەشەبا', 'بروسکە', 'قەوزە', 'کەسەر', 'ئەستێرەیا کلکدار'
                ]
            },
            {
                id: 'brands_misc',
                name: 'براند و شتێن هەمەجۆر',
                icon: '🏷️',
                words: [
                    'ئایفۆن', 'سامسۆنگ', 'نایک', 'ئەدیداس', 'کۆکا کۆلا', 'یوتیوب', 'تیکتۆک', 'ئینستاگرام', 'گووگڵ', 'تێسلا',
                    'مێرسێدس', 'تۆیۆتا', 'سۆنی', 'ئەمازۆن', 'نێتفلیکس', 'پاسپۆرت', 'ڤیزا', 'تکت', 'هەدیە', 'ئاهەنگ'
                ]
            }
        ];
        window.categoriesData = categoriesData;

        // دۆخا یاریێ یا ئۆفلاین
        let state = {
            players: ['یاریکەرێ 1', 'یاریکەرێ 2', 'یاریکەرێ 3'],
            imposterCount: 1,
            hintsEnabled: true,
            selectedCategories: ['easy', 'food', 'places', 'animals', 'jobs', 'everyday', 'sports', 'movies'],
            customWords: [],
            timeLimitEnabled: true,
            durationMinutes: 3,

            // دۆخا گەڕا نوکە
            roles: [],
            secretWord: '',
            secretCategory: '',
            currentPlayerIdx: 0,
            cardFlipped: false,
            timerSeconds: 180,
            timerInterval: null,
            timerRunning: false
        };
        window.state = state;

        // دۆخا یارییا ئۆنلاین
        let onlineState = {
            inRoom: false,
            roomCode: '',
            isHost: false,
            myUid: '',
            myName: '',
            roomData: null,
            editingFromLobby: false,
            lastRoundNumber: -1,
            cardFlipped: false,
            timerInterval: null
        };
        window.onlineState = onlineState;

        // دەنگ ب Tone.js
        let synth;
        function playSound(type) {
            try {
                if (!synth && typeof Tone !== 'undefined') synth = new Tone.Synth().toDestination();
                if (Tone.context.state !== 'running') Tone.context.resume();
                if (type === 'click') synth.triggerAttackRelease("C5", "64n");
                if (type === 'flip') synth.triggerAttackRelease("E5", "32n");
                if (type === 'imposter') synth.triggerAttackRelease("C3", "8n");
            } catch (e) {}
        }

        // تۆستا ئاگادارکردنەوێ (ل شوینا alert)
        let toastTimeout = null;
        function showToast(message, type = 'info') {
            const box = document.getElementById('toastBox');
            const text = document.getElementById('toastText');
            const icon = document.getElementById('toastIcon');

            text.innerText = message;
            if (type === 'error') {
                box.className = "fixed top-4 left-1/2 -translate-x-1/2 z-[100] bg-rose-600 text-white px-5 py-3 rounded-2xl shadow-xl text-sm font-bold flex items-center gap-2 max-w-[90vw]";
                icon.className = "fa-solid fa-circle-exclamation";
            } else if (type === 'success') {
                box.className = "fixed top-4 left-1/2 -translate-x-1/2 z-[100] bg-emerald-600 text-white px-5 py-3 rounded-2xl shadow-xl text-sm font-bold flex items-center gap-2 max-w-[90vw]";
                icon.className = "fa-solid fa-circle-check";
            } else {
                box.className = "fixed top-4 left-1/2 -translate-x-1/2 z-[100] bg-gray-900 text-white px-5 py-3 rounded-2xl shadow-xl text-sm font-bold flex items-center gap-2 max-w-[90vw]";
                icon.className = "fa-solid fa-circle-info";
            }

            box.classList.remove('hidden', 'opacity-0');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('opacity-0');
                setTimeout(() => box.classList.add('hidden'), 250);
            }, 2600);
        }

        // گۆڕینا شاشەیان
        const allScreens = [
            'homeScreen', 'playersScreen', 'impostersScreen', 'categoriesScreen',
            'customWordsScreen', 'durationScreen', 'cardScreen', 'timerScreen',
            'revealScreen', 'onlineMenuScreen', 'onlineLobbyScreen', 'onlineGameScreen', 'onlineRevealScreen'
        ];

        function showScreen(id) {
            allScreens.forEach(s => {
                const el = document.getElementById(s);
                if (el) {
                    el.classList.add('hidden');
                    el.classList.remove('flex');
                }
            });
            const target = document.getElementById(id);
            if (target) {
                target.classList.remove('hidden');
                target.classList.add('flex');
            }
            updateSummaries();
        }

        function handleHeaderHomeClick() {
            if (onlineState.inRoom) {
                openModal('leaveRoomModal');
            } else {
                goHome();
            }
        }

        function goHome() {
            stopTimer();
            onlineState.editingFromLobby = false;
            showScreen('homeScreen');
        }

        function openOnlineMenu() {
            playSound('click');
            showScreen('onlineMenuScreen');
        }

        function openSubSettings(screenId) {
            onlineState.editingFromLobby = false;
            showScreen(screenId);
        }

        function hostOpenSetting(screenId) {
            if (!onlineState.isHost) return;
            playSound('click');
            onlineState.editingFromLobby = true;
            renderCategories();
            renderCustomWords();
            document.getElementById('imposterCountDisplay').innerText = state.imposterCount;
            showScreen(screenId);
        }

        function backFromSettings() {
            playSound('click');
            if (onlineState.editingFromLobby && onlineState.inRoom) {
                onlineState.editingFromLobby = false;
                if (window.syncHostSettingsToCloud) window.syncHostSettingsToCloud();
                showScreen('onlineLobbyScreen');
            } else {
                showScreen('homeScreen');
            }
        }

        function updateSummaries() {
            document.getElementById('summaryPlayers').innerText = state.players.length;
            document.getElementById('summaryImposters').innerText = state.imposterCount;
            document.getElementById('summaryDuration').innerText = `${state.durationMinutes} خولەک`;
            document.getElementById('summaryCustom').innerText = `${state.customWords.length} پەیڤ`;

            const count = state.selectedCategories.length;
            document.getElementById('summaryCategories').innerText = count > 1
                ? `${categoriesData.find(c => c.id === state.selectedCategories[0])?.name || 'تایبەت'} +${count - 1}`
                : (categoriesData.find(c => c.id === state.selectedCategories[0])?.name || 'تایبەت');

            document.getElementById('durationRow').style.opacity = state.timeLimitEnabled ? '1' : '0.4';
        }

        // یاریکەر (ئۆفلاین)
        function renderPlayers() {
            const container = document.getElementById('playersListContainer');
            container.innerHTML = '';
            state.players.forEach((name, idx) => {
                const row = document.createElement('div');
                row.className = "flex items-center gap-2";
                row.innerHTML = `
                    <input type="text" value="${name}" oninput="updatePlayerName(${idx}, this.value)" class="flex-1 px-3 py-2.5 rounded-xl bg-gray-50 border border-gray-200 text-sm font-bold focus:outline-none focus:border-black">
                    ${state.players.length > 3 ? `<button onclick="removePlayer(${idx})" class="w-10 h-10 rounded-xl bg-red-50 text-red-500 flex items-center justify-center"><i class="fa-solid fa-trash text-xs"></i></button>` : ''}
                `;
                container.appendChild(row);
            });
        }

        function updatePlayerName(idx, val) { state.players[idx] = val; }

        function addPlayer() {
            if (state.players.length >= 20) return;
            playSound('click');
            state.players.push(`یاریکەرێ ${state.players.length + 1}`);
            renderPlayers();
            updateSummaries();
        }

        function removePlayer(idx) {
            if (state.players.length <= 3) return;
            playSound('click');
            state.players.splice(idx, 1);
            if (state.imposterCount >= Math.ceil(state.players.length / 2)) {
                state.imposterCount = 1;
            }
            renderPlayers();
            updateSummaries();
        }

        function resetPlayers() {
            state.players = ['یاریکەرێ 1', 'یاریکەرێ 2', 'یاریکەرێ 3'];
            state.imposterCount = 1;
            renderPlayers();
            updateSummaries();
        }

        // ساختەکار
        function changeImposters(delta) {
            const totalPlayers = onlineState.editingFromLobby && onlineState.roomData
                ? Math.max(3, (onlineState.roomData.players || []).length)
                : state.players.length;
            const max = Math.max(1, Math.floor((totalPlayers - 1) / 2));
            const next = Math.min(max, Math.max(1, state.imposterCount + delta));
            if (next !== state.imposterCount) {
                playSound('click');
                state.imposterCount = next;
                document.getElementById('imposterCountDisplay').innerText = next;
                updateSummaries();
                if (onlineState.editingFromLobby && window.syncHostSettingsToCloud) {
                    window.syncHostSettingsToCloud();
                }
            }
        }

        function toggleHint() {
            playSound('click');
            const chk = document.getElementById('hintToggle');
            chk.checked = !chk.checked;
            state.hintsEnabled = chk.checked;
        }

        function hostToggleHint() {
            if (!onlineState.isHost) return;
            playSound('click');
            state.hintsEnabled = !state.hintsEnabled;
            document.getElementById('hintToggle').checked = state.hintsEnabled;
            if (window.syncHostSettingsToCloud) window.syncHostSettingsToCloud();
        }

        function toggleTimeLimit() {
            playSound('click');
            const chk = document.getElementById('timeLimitToggle');
            chk.checked = !chk.checked;
            state.timeLimitEnabled = chk.checked;
            updateSummaries();
        }

        function hostToggleTimeLimit() {
            if (!onlineState.isHost) return;
            playSound('click');
            state.timeLimitEnabled = !state.timeLimitEnabled;
            document.getElementById('timeLimitToggle').checked = state.timeLimitEnabled;
            if (window.syncHostSettingsToCloud) window.syncHostSettingsToCloud();
        }

        // پۆل
        function renderCategories() {
            const container = document.getElementById('categoriesListContainer');
            container.innerHTML = '';
            categoriesData.forEach(cat => {
                const selected = state.selectedCategories.includes(cat.id);
                const row = document.createElement('div');
                row.className = "menu-row";
                row.onclick = () => {
                    playSound('click');
                    if (selected) {
                        if (state.selectedCategories.length > 1) {
                            state.selectedCategories = state.selectedCategories.filter(id => id !== cat.id);
                        }
                    } else {
                        state.selectedCategories.push(cat.id);
                    }
                    renderCategories();
                    updateSummaries();
                    if (onlineState.editingFromLobby && window.syncHostSettingsToCloud) {
                        window.syncHostSettingsToCloud();
                    }
                };
                row.innerHTML = `
                    <div class="flex items-center gap-3">
                        <span class="text-xl w-7 text-center">${cat.icon}</span>
                        <div>
                            <div class="font-bold text-gray-900 text-sm">${cat.name}</div>
                            <div class="text-[11px] text-gray-400">${cat.words.length} پەیڤ</div>
                        </div>
                    </div>
                    <div class="w-6 h-6 rounded-full flex items-center justify-center ${selected ? 'bg-black text-white' : 'border border-gray-300'}">
                        ${selected ? '<i class="fa-solid fa-check text-[10px]"></i>' : ''}
                    </div>
                `;
                container.appendChild(row);
            });
        }

        function selectAllCategories() {
            playSound('click');
            state.selectedCategories = categoriesData.map(c => c.id);
            renderCategories();
            updateSummaries();
            if (onlineState.editingFromLobby && window.syncHostSettingsToCloud) {
                window.syncHostSettingsToCloud();
            }
        }

        // پەیڤێن تایبەت
        function addCustomWord() {
            const input = document.getElementById('customWordInput');
            const word = input.value.trim();
            if (!word) return;
            playSound('click');
            state.customWords.push(word);
            input.value = '';
            renderCustomWords();
            updateSummaries();
            if (onlineState.editingFromLobby && window.syncHostSettingsToCloud) {
                window.syncHostSettingsToCloud();
            }
        }

        function removeCustomWord(idx) {
            state.customWords.splice(idx, 1);
            renderCustomWords();
            updateSummaries();
            if (onlineState.editingFromLobby && window.syncHostSettingsToCloud) {
                window.syncHostSettingsToCloud();
            }
        }

        function renderCustomWords() {
            const box = document.getElementById('customWordsList');
            box.innerHTML = '';
            state.customWords.forEach((w, idx) => {
                const badge = document.createElement('span');
                badge.className = "px-3 py-1.5 rounded-xl bg-gray-100 text-gray-800 text-xs font-bold flex items-center gap-2";
                badge.innerHTML = `${w} <button onclick="removeCustomWord(${idx})" class="text-gray-400 hover:text-red-500"><i class="fa-solid fa-xmark"></i></button>`;
                box.appendChild(badge);
            });
        }

        // ماوە
        function setDuration(min) {
            playSound('click');
            state.durationMinutes = min;
            document.querySelectorAll('.check-icon').forEach(el => el.classList.add('hidden'));
            document.getElementById(`durCheck${min}`).classList.remove('hidden');
            updateSummaries();
            backFromSettings();
        }

        // ==================== یارییا ئۆفلاین ====================
        function startGame() {
            playSound('click');
            stopTimer();

            let pool = [];
            state.selectedCategories.forEach(catId => {
                const cat = categoriesData.find(c => c.id === catId);
                if (cat) {
                    cat.words.forEach(w => pool.push({ word: w, category: cat.name }));
                }
            });
            if (state.customWords.length >= 3) {
                state.customWords.forEach(w => pool.push({ word: w, category: 'پەیڤێن تایبەت' }));
            }

            const chosen = pool[Math.floor(Math.random() * pool.length)];
            state.secretWord = chosen.word;
            state.secretCategory = chosen.category;

            state.roles = Array(state.players.length).fill('citizen');
            let assigned = 0;
            while (assigned < state.imposterCount) {
                const rand = Math.floor(Math.random() * state.players.length);
                if (state.roles[rand] !== 'imposter') {
                    state.roles[rand] = 'imposter';
                    assigned++;
                }
            }

            state.currentPlayerIdx = 0;
            prepareCard();
            showScreen('cardScreen');
        }

        function prepareCard() {
            const card = document.getElementById('roleCard');
            card.classList.remove('card-flipped');
            state.cardFlipped = false;

            const btn = document.getElementById('nextPlayerBtn');
            btn.disabled = true;
            btn.className = "w-full py-4 rounded-2xl bg-gray-200 text-gray-400 font-bold text-lg transition cursor-not-allowed";
            btn.innerText = "یاریکەرێ دی";

            document.getElementById('cardProgress').innerText = `${state.currentPlayerIdx + 1} ژ ${state.players.length}`;
            document.getElementById('cardPlayerName').innerText = state.players[state.currentPlayerIdx] || `یاریکەرێ ${state.currentPlayerIdx + 1}`;

            const role = state.roles[state.currentPlayerIdx];
            const back = document.getElementById('cardBack');
            if (role === 'imposter') {
                back.className = "card-back bg-gradient-to-br from-rose-600 to-red-700 text-white";
                document.getElementById('cardRoleEmoji').innerText = '👻';
                document.getElementById('cardRoleLabel').innerText = 'ئاگاداری';
                document.getElementById('cardSecretWord').innerText = 'تو ساختەکاری!';
                document.getElementById('cardHintText').innerText = state.hintsEnabled
                    ? `پەیڤ ژ پۆلا "${state.secretCategory}" یە. بزانە خۆ ڤەشێرە!`
                    : 'تە پەیڤ نەزانییە! گوهدارییا هەڤالان بکە و وەسا خۆ نیشا بدە کو دزانی.';
            } else {
                back.className = "card-back bg-gradient-to-br from-gray-900 to-black text-white";
                document.getElementById('cardRoleEmoji').innerText = '🤫';
                document.getElementById('cardRoleLabel').innerText = state.secretCategory;
                document.getElementById('cardSecretWord').innerText = state.secretWord;
                document.getElementById('cardHintText').innerText = 'ئێک پەیڤا نهێنی بێژە دا بسەلمینی کو دزانی، بەس گەلەک ئاشکرا نەکە!';
            }
        }

        function flipCard() {
            if (state.cardFlipped) return;
            const role = state.roles[state.currentPlayerIdx];
            playSound(role === 'imposter' ? 'imposter' : 'flip');
            document.getElementById('roleCard').classList.add('card-flipped');
            state.cardFlipped = true;

            const btn = document.getElementById('nextPlayerBtn');
            btn.disabled = false;
            btn.className = "btn-primary w-full py-4 text-lg shadow-lg cursor-pointer";
            btn.innerText = state.currentPlayerIdx + 1 < state.players.length ? "یاریکەرێ دی" : "دەستپێکرنا یاریێ";
        }

        function nextPlayer() {
            if (!state.cardFlipped) return;
            playSound('click');
            state.currentPlayerIdx++;
            if (state.currentPlayerIdx < state.players.length) {
                prepareCard();
            } else {
                const starter = state.players[Math.floor(Math.random() * state.players.length)];
                document.getElementById('starterPlayerDisplay').innerText = starter;
                if (state.timeLimitEnabled) {
                    startTimer();
                    showScreen('timerScreen');
                } else {
                    closeRound();
                }
            }
        }

        function formatTime(sec) {
            const safe = Math.max(0, Math.floor(sec));
            const m = Math.floor(safe / 60).toString().padStart(2, '0');
            const s = (safe % 60).toString().padStart(2, '0');
            return `${m}:${s}`;
        }

        function startTimer() {
            stopTimer();
            state.timerSeconds = state.durationMinutes * 60;
            document.getElementById('timerDisplay').innerText = formatTime(state.timerSeconds);
            state.timerRunning = true;
            document.getElementById('timerToggleBtn').innerText = "ڕاوەستاندن";
            state.timerInterval = setInterval(() => {
                if (state.timerSeconds > 0) {
                    state.timerSeconds--;
                    document.getElementById('timerDisplay').innerText = formatTime(state.timerSeconds);
                } else {
                    closeRound();
                }
            }, 1000);
        }

        function toggleTimer() {
            playSound('click');
            if (state.timerRunning) {
                clearInterval(state.timerInterval);
                state.timerRunning = false;
                document.getElementById('timerToggleBtn').innerText = "بەردەوامبوون";
            } else {
                state.timerRunning = true;
                document.getElementById('timerToggleBtn').innerText = "ڕاوەستاندن";
                state.timerInterval = setInterval(() => {
                    if (state.timerSeconds > 0) {
                        state.timerSeconds--;
                        document.getElementById('timerDisplay').innerText = formatTime(state.timerSeconds);
                    } else {
                        closeRound();
                    }
                }, 1000);
            }
        }

        function stopTimer() {
            clearInterval(state.timerInterval);
            state.timerRunning = false;
        }

        function closeRound() {
            stopTimer();
            playSound('click');
            document.getElementById('revealResultsBox').classList.add('hidden');
            document.getElementById('revealResultsBox').classList.remove('flex');
            document.getElementById('revealImposterBtn').classList.remove('hidden');
            document.getElementById('afterRevealButtons').classList.add('hidden');
            document.getElementById('afterRevealButtons').classList.remove('flex');
            showScreen('revealScreen');
        }

        function showFinalReveal() {
            playSound('imposter');
            const imposters = state.players.filter((_, idx) => state.roles[idx] === 'imposter');
            document.getElementById('finalImpostersList').innerText = imposters.join(' ، ');
            document.getElementById('finalSecretWord').innerText = state.secretWord;
            document.getElementById('finalCategoryName').innerText = state.secretCategory;

            document.getElementById('revealResultsBox').classList.remove('hidden');
            document.getElementById('revealResultsBox').classList.add('flex');
            document.getElementById('revealImposterBtn').classList.add('hidden');
            document.getElementById('afterRevealButtons').classList.remove('hidden');
            document.getElementById('afterRevealButtons').classList.add('flex');
        }

        // ==================== ڕێندەرکرنا یارییا ئۆنلاین ====================
        window.renderOnlineRoom = function (data) {
            if (!data) return;
            const players = Array.isArray(data.players) ? data.players : [];
            const s = data.settings || state;

            // ئەگەر هۆست نوکە یێ ل شاشەیا ڕێکخستنان، د دەمێ lobby دا نەزڤڕینە
            if (onlineState.editingFromLobby && data.status === 'lobby') {
                return;
            }

            if (data.status === 'lobby') {
                stopOnlineTimer();
                document.getElementById('displayRoomCode').innerText = data.code;
                document.getElementById('lobbyPlayerCountBadge').innerText = `${players.length} یاریکەر`;

                // لیستا یاریکەران
                const list = document.getElementById('lobbyPlayersList');
                list.innerHTML = '';
                players.forEach(p => {
                    const isRoomHost = p.uid === data.hostId;
                    const isMe = p.uid === onlineState.myUid;
                    const item = document.createElement('div');
                    item.className = "flex items-center justify-between px-3.5 py-2.5 rounded-2xl bg-gray-50 border border-gray-100";
                    item.innerHTML = `
                        <div class="flex items-center gap-2.5">
                            <span class="w-8 h-8 rounded-full bg-gray-900 text-white text-xs font-black flex items-center justify-center">${(p.name || '?').slice(0, 1)}</span>
                            <span class="font-bold text-sm text-gray-900">${p.name} ${isMe ? '<span class="text-[10px] text-gray-400">(تو)</span>' : ''}</span>
                        </div>
                        ${isRoomHost ? '<span class="px-2 py-0.5 rounded-full bg-amber-100 text-amber-700 text-[10px] font-black flex items-center gap-1"><i class="fa-solid fa-crown"></i> هۆست</span>' : ''}
                    `;
                    list.appendChild(item);
                });

                // ڕێکخستنێن ژوورێ
                document.getElementById('lobbySummaryImposters').innerText = s.imposterCount || 1;
                document.getElementById('lobbySummaryHint').innerText = s.hintsEnabled ? 'چالاکە' : 'گرتییە';
                document.getElementById('lobbySummaryTimeLimit').innerText = s.timeLimitEnabled ? 'چالاکە' : 'گرتییە';
                document.getElementById('lobbySummaryDuration').innerText = `${s.durationMinutes || 3} خولەک`;
                document.getElementById('lobbySummaryCustom').innerText = `${(s.customWords || []).length} پەیڤ`;
                const cCount = (s.selectedCategories || []).length;
                const firstCat = categoriesData.find(c => c.id === (s.selectedCategories || [])[0]);
                document.getElementById('lobbySummaryCategories').innerText = cCount > 1
                    ? `${firstCat?.name || 'تایبەت'} +${cCount - 1}`
                    : (firstCat?.name || 'تایبەت');
                document.getElementById('lobbyDurationRow').style.opacity = s.timeLimitEnabled ? '1' : '0.4';

                // نیشادانا دوگمێن هۆستی
                document.querySelectorAll('.host-chevron').forEach(el => {
                    el.style.display = onlineState.isHost ? 'inline-block' : 'none';
                });
                document.getElementById('hostOnlyHint').style.display = onlineState.isHost ? 'inline-block' : 'none';

                const hostBox = document.getElementById('hostStartContainer');
                const waitBox = document.getElementById('playerWaitingBox');
                const startBtn = document.getElementById('onlineStartGameBtn');
                const minWarn = document.getElementById('minPlayersWarning');

                if (onlineState.isHost) {
                    // هەڤگرتنا ڕێکخستنێن ناڤخۆ بۆ هۆستی
                    state.imposterCount = s.imposterCount || 1;
                    state.hintsEnabled = Boolean(s.hintsEnabled);
                    state.selectedCategories = [...(s.selectedCategories || ['easy'])];
                    state.customWords = [...(s.customWords || [])];
                    state.timeLimitEnabled = Boolean(s.timeLimitEnabled);
                    state.durationMinutes = s.durationMinutes || 3;

                    hostBox.classList.remove('hidden');
                    hostBox.classList.add('flex');
                    waitBox.classList.add('hidden');

                    if (players.length < 3) {
                        startBtn.disabled = true;
                        minWarn.classList.remove('hidden');
                    } else {
                        startBtn.disabled = false;
                        minWarn.classList.add('hidden');
                    }
                } else {
                    hostBox.classList.add('hidden');
                    hostBox.classList.remove('flex');
                    waitBox.classList.remove('hidden');
                }

                showScreen('onlineLobbyScreen');
            } else if (data.status === 'playing') {
                onlineState.editingFromLobby = false;
                document.getElementById('gameRoomCodeLabel').innerText = data.code;
                document.getElementById('onlineStarterDisplay').innerText = data.starterName || '---';

                // دەمژمێرا هەڤبەش
                const timerCard = document.getElementById('onlineTimerCard');
                if (data.roundEndsAt && data.roundEndsAt > 0) {
                    timerCard.classList.remove('hidden');
                    startOnlineTimer(data.roundEndsAt);
                } else {
                    stopOnlineTimer();
                    document.getElementById('onlineTimerDisplay').innerText = '∞';
                }

                // نوێکرنا کارتا نهێنی ئەگەر گەڕەکا نوو دەستپێکربیت
                if (onlineState.lastRoundNumber !== data.roundNumber) {
                    onlineState.lastRoundNumber = data.roundNumber;
                    onlineState.cardFlipped = false;
                    document.getElementById('onlineRoleCard').classList.remove('card-flipped');
                    document.getElementById('onlineCardPlayerName').innerText = onlineState.myName || 'ڕۆلێ تە';

                    const myRole = (data.roles || {})[onlineState.myUid] || 'citizen';
                    const back = document.getElementById('onlineCardBack');
                    if (myRole === 'imposter') {
                        back.className = "card-back bg-gradient-to-br from-rose-600 to-red-700 text-white";
                        document.getElementById('onlineCardRoleEmoji').innerText = '👻';
                        document.getElementById('onlineCardRoleLabel').innerText = 'ئاگاداری';
                        document.getElementById('onlineCardSecretWord').innerText = 'تو ساختەکاری!';
                        document.getElementById('onlineCardHintText').innerText = s.hintsEnabled
                            ? `پەیڤ ژ پۆلا "${data.secretCategory}" یە. بزانە خۆ ڤەشێرە!`
                            : 'تە پەیڤ نەزانییە! گوهدارییا هەڤالان بکە و وەسا خۆ نیشا بدە کو دزانی.';
                    } else {
                        back.className = "card-back bg-gradient-to-br from-gray-900 to-black text-white";
                        document.getElementById('onlineCardRoleEmoji').innerText = '🤫';
                        document.getElementById('onlineCardRoleLabel').innerText = data.secretCategory;
                        document.getElementById('onlineCardSecretWord').innerText = data.secretWord;
                        document.getElementById('onlineCardHintText').innerText = 'ئێک پەیڤا نهێنی بێژە دا بسەلمینی کو دزانی، بەس گەلەک ئاشکرا نەکە!';
                    }
                }

                const hostControls = document.getElementById('onlineHostGameControls');
                if (onlineState.isHost) {
                    hostControls.classList.remove('hidden');
                    hostControls.classList.add('flex');
                } else {
                    hostControls.classList.add('hidden');
                    hostControls.classList.remove('flex');
                }

                showScreen('onlineGameScreen');
            } else if (data.status === 'reveal') {
                stopOnlineTimer();
                const resultsBox = document.getElementById('onlineRevealResultsBox');
                const hostControls = document.getElementById('onlineHostRevealControls');
                const revealBtn = document.getElementById('onlineRevealImposterBtn');
                const afterBtns = document.getElementById('onlineHostAfterRevealBtns');
                const waitText = document.getElementById('onlinePlayerRevealWaiting');

                if (data.revealed) {
                    const impNames = players
                        .filter(p => (data.roles || {})[p.uid] === 'imposter')
                        .map(p => p.name);
                    document.getElementById('onlineFinalImpostersList').innerText = impNames.join(' ، ');
                    document.getElementById('onlineFinalSecretWord').innerText = data.secretWord || '';
                    document.getElementById('onlineFinalCategoryName').innerText = data.secretCategory || '';
                    resultsBox.classList.remove('hidden');
                    resultsBox.classList.add('flex');
                } else {
                    resultsBox.classList.add('hidden');
                    resultsBox.classList.remove('flex');
                }

                if (onlineState.isHost) {
                    hostControls.classList.remove('hidden');
                    hostControls.classList.add('flex');
                    waitText.classList.add('hidden');
                    if (data.revealed) {
                        revealBtn.classList.add('hidden');
                        afterBtns.classList.remove('hidden');
                        afterBtns.classList.add('flex');
                    } else {
                        revealBtn.classList.remove('hidden');
                        afterBtns.classList.add('hidden');
                        afterBtns.classList.remove('flex');
                    }
                } else {
                    hostControls.classList.add('hidden');
                    hostControls.classList.remove('flex');
                    waitText.classList.remove('hidden');
                }

                showScreen('onlineRevealScreen');
            }
        };

        function flipOnlineCard() {
            const card = document.getElementById('onlineRoleCard');
            const myRole = (onlineState.roomData?.roles || {})[onlineState.myUid] || 'citizen';
            onlineState.cardFlipped = !onlineState.cardFlipped;
            if (onlineState.cardFlipped) {
                playSound(myRole === 'imposter' ? 'imposter' : 'flip');
                card.classList.add('card-flipped');
            } else {
                playSound('click');
                card.classList.remove('card-flipped');
            }
        }

        function startOnlineTimer(roundEndsAt) {
            stopOnlineTimer();
            const update = () => {
                const remainSec = Math.max(0, Math.floor((roundEndsAt - Date.now()) / 1000));
                document.getElementById('onlineTimerDisplay').innerText = formatTime(remainSec);
                if (remainSec <= 0) {
                    stopOnlineTimer();
                }
            };
            update();
            onlineState.timerInterval = setInterval(update, 500);
        }

        function stopOnlineTimer() {
            if (onlineState.timerInterval) {
                clearInterval(onlineState.timerInterval);
                onlineState.timerInterval = null;
            }
        }
        window.stopOnlineTimer = stopOnlineTimer;

        // کۆپیکرنا کۆدێ ژوورێ (ب execCommand بۆ گەرەنتیا ئیشکرنێ د ناڤ iFrame)
        function copyRoomCode() {
            const code = document.getElementById('displayRoomCode').innerText;
            if (!code || code === '----') return;
            playSound('click');
            try {
                const ta = document.createElement('textarea');
                ta.value = code;
                ta.style.position = 'fixed';
                ta.style.opacity = '0';
                document.body.appendChild(ta);
                ta.focus();
                ta.select();
                document.execCommand('copy');
                document.body.removeChild(ta);
                showToast(`کۆد (${code}) هاتە کۆپیکرن!`, "success");
            } catch (e) {
                showToast("نەشیا کۆپی بکەت", "error");
            }
        }

        function confirmLeaveGame() {
            closeModal('leaveGameModal');
            goHome();
        }

        function openModal(id) {
            if (id === 'leaveRoomModal') {
                document.getElementById('leaveRoomDesc').innerText = onlineState.isHost
                    ? "تو هۆستی! ئەگەر تو دەرکەڤی، ئەڤ ژوورە دێ بۆ هەمی یاریکەران هێتە داخستن."
                    : "تو پشتڕاستی کو دڤێت ژ ڤێ ژوورێ دەرکەڤی؟";
            }
            document.getElementById(id).classList.remove('hidden');
            document.getElementById(id).classList.add('flex');
        }

        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
            document.getElementById(id).classList.remove('flex');
        }

        window.onload = () => {
            renderPlayers();
            renderCategories();
            updateSummaries();
        };
    </script>
</body>
</html>
