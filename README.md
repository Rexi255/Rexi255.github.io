<!DOCTYPE html>
<html lang="de" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DefendOS | Social Engineering Deep Dive</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        background: '#09090b', // Deep SaaS black
                        surface: '#18181b', // Slightly lighter for cards
                        primary: '#3b82f6', // Electric Blue
                        secondary: '#8b5cf6', // Violet
                        accent: '#06b6d4', // Cyan
                    },
                    fontFamily: {
                        sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
                    },
                    animation: {
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    }
                }
            }
        }
    </script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        /* === BASE STYLES === */
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');
        
        body {
            background-color: #09090b;
            color: #f4f4f5;
            -webkit-font-smoothing: antialiased;
            background-image: 
                radial-gradient(circle at 15% 50%, rgba(59, 130, 246, 0.08), transparent 25%),
                radial-gradient(circle at 85% 30%, rgba(139, 92, 246, 0.08), transparent 25%);
            background-attachment: fixed;
        }

        /* === SAAS BENTO CARD COMPONENT === */
        .bento-card {
            background: linear-gradient(#18181b, #18181b) padding-box,
                        linear-gradient(135deg, rgba(255,255,255,0.05), rgba(255,255,255,0.01)) border-box;
            border: 1px solid transparent;
            border-radius: 1.25rem; /* 20px */
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.5), 0 2px 4px -1px rgba(0, 0, 0, 0.3);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .bento-card::before {
            content: ''; position: absolute; inset: 0;
            background: linear-gradient(to bottom right, rgba(59,130,246,0.1), transparent);
            opacity: 0; transition: opacity 0.3s ease; pointer-events: none;
        }

        .bento-card:hover {
            transform: translateY(-2px);
            background: linear-gradient(#18181b, #18181b) padding-box,
                        linear-gradient(135deg, rgba(59,130,246,0.5), rgba(139,92,246,0.5)) border-box;
            box-shadow: 0 10px 25px -5px rgba(59, 130, 246, 0.15);
        }

        .bento-card:hover::before { opacity: 1; }

        /* === GRADIENT TEXT === */
        .text-gradient {
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-image: linear-gradient(to right, #3b82f6, #8b5cf6);
        }
        
        .text-gradient-cyan {
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-image: linear-gradient(to right, #06b6d4, #3b82f6);
        }

        /* === NAVIGATION PILLS === */
        .nav-pill {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.3s ease;
        }
        .nav-pill:hover {
            background: rgba(255, 255, 255, 0.08);
            border-color: rgba(255, 255, 255, 0.2);
        }
        .nav-pill.active {
            background: rgba(59, 130, 246, 0.15);
            border-color: rgba(59, 130, 246, 0.5);
            color: #60a5fa;
            box-shadow: 0 0 15px rgba(59, 130, 246, 0.2);
        }

        /* === UTILITIES & ANIMATIONS === */
        .tab-content { display: none; animation: scaleIn 0.4s cubic-bezier(0.16, 1, 0.3, 1); }
        .tab-content.active { display: block; }
        
        @keyframes scaleIn {
            from { opacity: 0; transform: scale(0.98) translateY(10px); }
            to { opacity: 1; transform: scale(1) translateY(0); }
        }

        .chart-container { position: relative; width: 100%; height: 300px; }
        
        .custom-scrollbar::-webkit-scrollbar { width: 6px; height: 6px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: rgba(255,255,255,0.02); border-radius: 8px; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.1); border-radius: 8px; }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover { background: rgba(59, 130, 246, 0.5); }

        /* Hide scrollbar for compact nav */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        .glass-header {
            background: rgba(9, 9, 11, 0.8);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        /* MitM Animation Steps */
        .mitm-step { opacity: 0.3; transition: all 0.3s ease; border-left: 2px solid transparent; padding-left: 10px; }
        .mitm-step.active-step { opacity: 1; border-left-color: #3b82f6; color: #fff; transform: translateX(5px); }
    </style>
</head>
<body class="flex flex-col">

    <header class="glass-header sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="flex flex-col lg:flex-row items-start lg:items-center justify-between h-auto lg:h-16 py-3 lg:py-0 gap-3 lg:gap-8">
                
                <!-- Compact Logo Area -->
                <div class="flex items-center gap-3 shrink-0">
                    <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-primary to-secondary flex items-center justify-center shadow-[0_0_15px_rgba(59,130,246,0.4)]">
                        <i class="ph-fill ph-shield-check text-white text-lg"></i>
                    </div>
                    <div class="flex flex-col justify-center">
                        <div class="flex items-center gap-2">
                            <h1 class="text-lg font-bold tracking-tight text-white leading-none">AIFS<span class="text-primary">51</span></h1>
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse" title="System Online"></span>
                        </div>
                        <p class="text-[9px] text-zinc-400 font-medium tracking-wider uppercase leading-none mt-1">BBZ Dithmarschen</p>
                    </div>
                </div>
                
                <!-- Compact Scrollable Navigation -->
                <nav class="flex items-center gap-1.5 overflow-x-auto no-scrollbar w-full lg:w-auto pb-1 lg:pb-0" id="nav-tabs">
                    <button data-target="tab-home" class="tab-btn nav-pill active px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 whitespace-nowrap">
                        <i class="ph ph-squares-four text-base"></i> Dashboard
                    </button>
                    <button data-target="tab-psychologie" class="tab-btn nav-pill px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 whitespace-nowrap">
                        <i class="ph ph-brain text-base"></i> Psychologie
                    </button>
                    <button data-target="tab-angriffe" class="tab-btn nav-pill px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 whitespace-nowrap">
                        <i class="ph ph-bug text-base"></i> Vektoren
                    </button>
                    <button data-target="tab-ki" class="tab-btn nav-pill px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 whitespace-nowrap">
                        <i class="ph ph-robot text-base"></i> KI & Deepfakes
                    </button>
                    <button data-target="tab-folgen" class="tab-btn nav-pill px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 whitespace-nowrap">
                        <i class="ph ph-warning-octagon text-base"></i> Folgen
                    </button>
                    <button data-target="tab-massnahmen" class="tab-btn nav-pill px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 whitespace-nowrap">
                        <i class="ph ph-lock-key text-base"></i> Prävention
                    </button>
                    <button data-target="tab-praxis" class="tab-btn nav-pill px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 whitespace-nowrap">
                        <i class="ph ph-buildings text-base"></i> Praxisbeispiel
                    </button>
                    <button data-target="tab-ailab" class="tab-btn nav-pill px-3 py-1.5 rounded-md text-xs font-semibold text-zinc-300 flex items-center gap-1.5 border-primary/30 bg-primary/5 whitespace-nowrap ml-1">
                        <i class="ph ph-magic-wand text-base text-primary"></i> AI Lab
                    </button>
                </nav>
            </div>
        </div>
    </header>

    <main class="flex-grow max-w-7xl mx-auto px-6 py-8 w-full">

        <!-- TAB 0: Landingpage / Home -->
        <section id="tab-home" class="tab-content active">
            <div class="mb-10 text-center mt-4">
                <h2 class="text-4xl md:text-6xl font-black text-white mb-4 tracking-tighter">Cyberattacks <span class="text-transparent bg-clip-text bg-gradient-to-r from-primary to-secondary">&</span> Social Engineering</h2>
                <p class="text-zinc-400 text-lg max-w-2xl mx-auto">Wählen Sie ein Modul, um in die Tiefen der modernen IT-Sicherheit, Angriffsvektoren und KI-gestützten Abwehrmechanismen einzutauchen.</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5 auto-rows-[220px]">
                
                <!-- Tile 1: Psychologie -->
                <button onclick="document.querySelector('[data-target=\'tab-psychologie\']').click()" class="bento-card group relative overflow-hidden flex items-end p-6 text-left md:col-span-2">
                    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=800&q=80')] bg-cover bg-center opacity-30 group-hover:opacity-40 group-hover:scale-105 transition-all duration-500"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-background via-background/80 to-transparent"></div>
                    <div class="relative z-10 w-full">
                        <div class="w-12 h-12 rounded-xl bg-primary/20 flex items-center justify-center text-primary mb-3 backdrop-blur-md border border-primary/30">
                            <i class="ph-fill ph-brain text-2xl"></i>
                        </div>
                        <h3 class="text-2xl font-bold text-white mb-1">Psychologie & Daten</h3>
                        <p class="text-sm text-zinc-400">Die menschliche Firewall und OSINT-Strategien</p>
                    </div>
                </button>

                <!-- Tile 2: Angriffsvektoren -->
                <button onclick="document.querySelector('[data-target=\'tab-angriffe\']').click()" class="bento-card group relative overflow-hidden flex items-end p-6 text-left">
                    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=800&q=80')] bg-cover bg-center opacity-30 group-hover:opacity-40 group-hover:scale-105 transition-all duration-500"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-background via-background/80 to-transparent"></div>
                    <div class="relative z-10 w-full">
                        <div class="w-12 h-12 rounded-xl bg-red-500/20 flex items-center justify-center text-red-400 mb-3 backdrop-blur-md border border-red-500/30">
                            <i class="ph-fill ph-bug text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-1">Angriffsvektoren</h3>
                        <p class="text-sm text-zinc-400">Phishing, Tech & Exploits</p>
                    </div>
                </button>

                <!-- Tile 3: KI & Deepfakes -->
                <button onclick="document.querySelector('[data-target=\'tab-ki\']').click()" class="bento-card group relative overflow-hidden flex items-end p-6 text-left">
                    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1620712943543-bcc4688e7485?auto=format&fit=crop&w=800&q=80')] bg-cover bg-center opacity-30 group-hover:opacity-40 group-hover:scale-105 transition-all duration-500"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-background via-background/80 to-transparent"></div>
                    <div class="relative z-10 w-full">
                        <div class="w-12 h-12 rounded-xl bg-accent/20 flex items-center justify-center text-accent mb-3 backdrop-blur-md border border-accent/30">
                            <i class="ph-fill ph-robot text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-1">KI & Deepfakes</h3>
                        <p class="text-sm text-zinc-400">Voice Cloning & Synthetic Media</p>
                    </div>
                </button>

                <!-- Tile 4: Prävention -->
                <button onclick="document.querySelector('[data-target=\'tab-massnahmen\']').click()" class="bento-card group relative overflow-hidden flex items-end p-6 text-left md:col-span-2">
                    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1510511459019-5bea2f61a25f?auto=format&fit=crop&w=800&q=80')] bg-cover bg-center opacity-30 group-hover:opacity-40 group-hover:scale-105 transition-all duration-500"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-background via-background/80 to-transparent"></div>
                    <div class="relative z-10 w-full">
                        <div class="w-12 h-12 rounded-xl bg-emerald-500/20 flex items-center justify-center text-emerald-400 mb-3 backdrop-blur-md border border-emerald-500/30">
                            <i class="ph-fill ph-shield-check text-2xl"></i>
                        </div>
                        <h3 class="text-2xl font-bold text-white mb-1">Zero Trust Prävention</h3>
                        <p class="text-sm text-zinc-400">IAM, EDR und organisatorische Awareness</p>
                    </div>
                </button>

                <!-- Tile 5: Folgen -->
                <button onclick="document.querySelector('[data-target=\'tab-folgen\']').click()" class="bento-card group relative overflow-hidden flex items-end p-6 text-left">
                    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1614064641913-6b71c2141151?auto=format&fit=crop&w=800&q=80')] bg-cover bg-center opacity-30 group-hover:opacity-40 group-hover:scale-105 transition-all duration-500"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-background via-background/80 to-transparent"></div>
                    <div class="relative z-10 w-full">
                        <div class="w-12 h-12 rounded-xl bg-orange-500/20 flex items-center justify-center text-orange-400 mb-3 backdrop-blur-md border border-orange-500/30">
                            <i class="ph-fill ph-warning-octagon text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-1">Auswirkungen</h3>
                        <p class="text-sm text-zinc-400">Finanziell, Rechtlich & Reputativ</p>
                    </div>
                </button>

                <!-- Tile 6: Praxisbeispiel -->
                <button onclick="document.querySelector('[data-target=\'tab-praxis\']').click()" class="bento-card group relative overflow-hidden flex items-end p-6 text-left">
                    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1595152772835-219674b2a8a6?auto=format&fit=crop&w=800&q=80')] bg-cover bg-center opacity-30 group-hover:opacity-40 group-hover:scale-105 transition-all duration-500"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-background via-background/80 to-transparent"></div>
                    <div class="relative z-10 w-full">
                        <div class="w-12 h-12 rounded-xl bg-blue-500/20 flex items-center justify-center text-blue-400 mb-3 backdrop-blur-md border border-blue-500/30">
                            <i class="ph-fill ph-buildings text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-1">Fallstudie: MGM</h3>
                        <p class="text-sm text-zinc-400">Realer $100M Hack analysiert</p>
                    </div>
                </button>

                <!-- Tile 7: AI Lab -->
                <button onclick="document.querySelector('[data-target=\'tab-ailab\']').click()" class="bento-card group relative overflow-hidden flex items-end p-6 text-left border-primary/30">
                    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=800&q=80')] bg-cover bg-center opacity-30 group-hover:opacity-50 group-hover:scale-105 transition-all duration-500"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-background via-background/80 to-transparent"></div>
                    <div class="relative z-10 w-full">
                        <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-primary to-secondary flex items-center justify-center text-white mb-3 backdrop-blur-md shadow-[0_0_15px_rgba(59,130,246,0.5)]">
                            <i class="ph-fill ph-magic-wand text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-1">AI Security Lab</h3>
                        <p class="text-sm text-zinc-300">Live Phishing & Threat Analysis</p>
                    </div>
                </button>

            </div>
        </section>

        <!-- TAB 1: Psychologie & Daten (Bento Grid) -->
        <section id="tab-psychologie" class="tab-content">
            <div class="mb-6">
                <h2 class="text-3xl font-bold text-white mb-2">Die menschliche Firewall <span class="text-zinc-500 font-light">/ Psychologie</span></h2>
                <p class="text-zinc-400">Social Engineering hebelt technische Sicherheitssysteme aus, indem es fundamentale menschliche Verhaltensmuster ausnutzt.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-5 auto-rows-auto">
                
                <!-- Main Feature (Col 2, Row 2) -->
                <div class="bento-card p-6 md:col-span-2 md:row-span-2 flex flex-col justify-center">
                    <div class="w-12 h-12 rounded-full bg-primary/20 flex items-center justify-center mb-4 text-primary">
                        <i class="ph-fill ph-crosshair text-2xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-white mb-3">Angriffsfläche Mensch</h3>
                    <p class="text-zinc-400 leading-relaxed mb-6">Firewalls und EDR-Systeme blockieren 99% der automatisierten Angriffe. Der Weg des geringsten Widerstands ist daher der Endnutzer. Hacker simulieren gezielt Stress- oder Autoritätssituationen, um das rationale Denken (kognitive Kontrolle) temporär durch Affekthandlungen zu ersetzen.</p>
                    
                    <div class="grid grid-cols-2 gap-4 mt-auto">
                        <div class="p-4 bg-white/5 rounded-xl border border-white/5">
                            <i class="ph-fill ph-clock-countdown text-red-400 text-xl mb-2"></i>
                            <h4 class="font-bold text-white text-sm mb-1">Dringlichkeit</h4>
                            <p class="text-xs text-zinc-500">"Konto wird gesperrt" erzwingt Panikreaktion.</p>
                        </div>
                        <div class="p-4 bg-white/5 rounded-xl border border-white/5">
                            <i class="ph-fill ph-crown text-amber-400 text-xl mb-2"></i>
                            <h4 class="font-bold text-white text-sm mb-1">Autorität</h4>
                            <p class="text-xs text-zinc-500">Gehorsam gegenüber vermeintlichen Vorgesetzten.</p>
                        </div>
                        <div class="p-4 bg-white/5 rounded-xl border border-white/5">
                            <i class="ph-fill ph-handshake text-emerald-400 text-xl mb-2"></i>
                            <h4 class="font-bold text-white text-sm mb-1">Hilfsbereitschaft</h4>
                            <p class="text-xs text-zinc-500">Natürlicher Kooperationsdrang von Kollegen.</p>
                        </div>
                        <div class="p-4 bg-white/5 rounded-xl border border-white/5">
                            <i class="ph-fill ph-gift text-purple-400 text-xl mb-2"></i>
                            <h4 class="font-bold text-white text-sm mb-1">Gier & Neugier</h4>
                            <p class="text-xs text-zinc-500">Dopamin-Trigger durch falsche Versprechungen.</p>
                        </div>
                    </div>
                </div>

                <!-- Radar Chart (Col 2, Row 2) -->
                <div class="bento-card p-6 md:col-span-2 md:row-span-2 flex flex-col">
                    <div class="flex items-center gap-2 mb-4">
                        <i class="ph-fill ph-chart-radar text-secondary text-xl"></i>
                        <h3 class="text-lg font-bold text-white">OSINT Data Harvesting</h3>
                    </div>
                    <p class="text-sm text-zinc-400 mb-4">Wertigkeit öffentlich zugänglicher Daten für Kriminelle (Spear-Phishing Präparation).</p>
                    <div class="flex-grow w-full relative">
                        <canvas id="dataRadarChart"></canvas>
                    </div>
                </div>

                <!-- OSINT Detail 1 -->
                <div class="bento-card p-6 md:col-span-2 flex items-center gap-4">
                    <div class="w-12 h-12 rounded-full bg-blue-500/10 flex items-center justify-center text-blue-400 shrink-0">
                        <i class="ph-fill ph-linkedin-logo text-2xl"></i>
                    </div>
                    <div>
                        <h4 class="font-bold text-white text-md">Berufliche Netzwerke</h4>
                        <p class="text-sm text-zinc-400 mt-1">LinkedIn & XING ermöglichen Angreifern die komplette Kartierung von Firmenhierarchien. Wer ist neu? Wer ist der Chef? (Basis für CEO-Fraud).</p>
                    </div>
                </div>

                <!-- OSINT Detail 2 -->
                <div class="bento-card p-6 md:col-span-2 flex items-center gap-4">
                    <div class="w-12 h-12 rounded-full bg-pink-500/10 flex items-center justify-center text-pink-400 shrink-0">
                        <i class="ph-fill ph-instagram-logo text-2xl"></i>
                    </div>
                    <div>
                        <h4 class="font-bold text-white text-md">Lifestyle & Abwesenheiten</h4>
                        <p class="text-sm text-zinc-400 mt-1">Urlaubsposts verraten den perfekten Zeitpunkt für Angriffe. Hobbys und Haustiernamen werden genutzt, um Passwörter oder Sicherheitsfragen zu knacken.</p>
                    </div>
                </div>

            </div>
        </section>

        <!-- TAB 2: Angriffsformen (Bento List/Detail) -->
        <section id="tab-angriffe" class="tab-content">
            <div class="mb-6 flex flex-col md:flex-row md:items-end justify-between gap-4">
                <div>
                    <h2 class="text-3xl font-bold text-white mb-2">Threat Landscape <span class="text-zinc-500 font-light">/ Vektoren</span></h2>
                    <p class="text-zinc-400">Übersicht der primären Angriffsvektoren aus den Bereichen Phishing, Technik und Identität.</p>
                </div>
                <!-- Mini Filter -->
                <div class="flex flex-wrap gap-2 bg-surface p-1 rounded-lg border border-white/5">
                    <button onclick="filterAttacks('all')" id="btn-cat-all" class="category-btn px-3 py-1.5 rounded text-xs font-semibold bg-primary text-white shadow-sm transition-all flex items-center gap-1.5"><i class="ph-fill ph-squares-four text-sm"></i> Alle</button>
                    <button onclick="filterAttacks('phishing')" id="btn-cat-phishing" class="category-btn px-3 py-1.5 rounded text-xs font-semibold text-zinc-400 hover:text-white transition-all flex items-center gap-1.5"><i class="ph-fill ph-fishing-hook text-sm"></i> Phishing</button>
                    <button onclick="filterAttacks('tech')" id="btn-cat-tech" class="category-btn px-3 py-1.5 rounded text-xs font-semibold text-zinc-400 hover:text-white transition-all flex items-center gap-1.5"><i class="ph-fill ph-laptop text-sm"></i> Technik</button>
                    <button onclick="filterAttacks('data')" id="btn-cat-data" class="category-btn px-3 py-1.5 rounded text-xs font-semibold text-zinc-400 hover:text-white transition-all flex items-center gap-1.5"><i class="ph-fill ph-database text-sm"></i> Daten</button>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 h-[600px]">
                
                <!-- List Column -->
                <div class="bento-card p-2 col-span-1 flex flex-col h-full overflow-hidden">
                    <div class="p-4 border-b border-white/5">
                        <div class="relative">
                            <i class="ph ph-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                            <input type="text" placeholder="Vektoren durchsuchen..." class="w-full bg-black/50 border border-white/10 rounded-lg py-2 pl-9 pr-4 text-sm text-white focus:outline-none focus:border-primary transition-colors">
                        </div>
                    </div>
                    <div class="overflow-y-auto custom-scrollbar p-2 space-y-2 flex-grow" id="attack-list">
                        <!-- JS populated -->
                    </div>
                </div>

                <!-- Detail Column -->
                <div class="bento-card p-8 col-span-1 lg:col-span-2 flex flex-col relative h-full">
                    <div id="attack-placeholder" class="absolute inset-0 flex flex-col items-center justify-center text-center p-8 bg-gradient-to-br from-surface to-background z-10">
                        <div class="w-20 h-20 rounded-2xl bg-white/5 border border-white/10 flex items-center justify-center mb-6">
                            <i class="ph ph-cursor-click text-4xl text-zinc-500"></i>
                        </div>
                        <h3 class="text-2xl font-bold text-white mb-2">Datenbank durchsuchen</h3>
                        <p class="text-zinc-500 max-w-md">Wählen Sie einen Vektor aus der Liste auf der linken Seite, um tiefergehende technische Analysen und Definitionen anzuzeigen.</p>
                    </div>

                    <div id="attack-content" class="hidden flex-col h-full">
                        <div class="flex items-start gap-4 mb-6 pb-6 border-b border-white/10">
                            <div class="w-14 h-14 rounded-xl bg-primary/20 border border-primary/30 flex items-center justify-center text-primary text-3xl shrink-0" id="detail-icon">
                                <!-- Icon -->
                            </div>
                            <div>
                                <div class="text-xs font-bold uppercase tracking-wider text-primary mb-1" id="detail-cat">Category</div>
                                <h3 class="text-3xl font-bold text-white" id="detail-title">Title</h3>
                            </div>
                        </div>
                        
                        <div class="prose prose-invert max-w-none text-zinc-300" id="detail-text">
                            <!-- Text -->
                        </div>

                        <!-- AiTM Animation Area inside Detail -->
                        <div id="detail-dynamic-area" class="mt-auto hidden pt-6"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- TAB 3: KI & Deepfakes (Bento) -->
        <section id="tab-ki" class="tab-content">
            <div class="mb-6">
                <h2 class="text-3xl font-bold text-white mb-2">Synthetic Media <span class="text-zinc-500 font-light">/ KI & Deepfakes</span></h2>
                <p class="text-zinc-400">Generative KI ermöglicht hyperrealistisches Spoofing von Identitäten in Echtzeit (Audio & Video).</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                
                <!-- Audio Section -->
                <div class="bento-card p-6 md:col-span-1 lg:col-span-1 flex flex-col">
                    <div class="flex items-center gap-3 mb-6">
                        <div class="w-10 h-10 rounded-lg bg-secondary/20 flex items-center justify-center text-secondary">
                            <i class="ph-fill ph-waveform text-xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white">Voice Cloning</h3>
                    </div>
                    <p class="text-sm text-zinc-400 mb-6">Wenige Sekunden Audiodaten genügen KI-Modellen, um Stimmen inkl. Akzent und Metrik perfekt zu klonen.</p>
                    
                    <div class="space-y-3 mt-auto">
                        <div class="bg-black/40 border border-white/5 p-4 rounded-xl">
                            <h4 class="text-sm font-bold text-white mb-1 flex items-center gap-2"><i class="ph-fill ph-phone-call text-red-400"></i> Enkeltrick 2.0</h4>
                            <p class="text-xs text-zinc-500">Panikanruf von scheinbaren Angehörigen (Unfall, Kaution).</p>
                        </div>
                        <div class="bg-black/40 border border-white/5 p-4 rounded-xl">
                            <h4 class="text-sm font-bold text-white mb-1 flex items-center gap-2"><i class="ph-fill ph-briefcase text-blue-400"></i> CEO Fraud</h4>
                            <p class="text-xs text-zinc-500">Telefonische Überweisungsanordnung an die Buchhaltung.</p>
                        </div>
                    </div>
                </div>

                <!-- Video Section (Deepfake Inspector) -->
                <div class="bento-card p-6 md:col-span-1 lg:col-span-2 flex flex-col">
                    <div class="flex items-center justify-between mb-4">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-lg bg-accent/20 flex items-center justify-center text-accent">
                                <i class="ph-fill ph-video-camera text-xl"></i>
                            </div>
                            <h3 class="text-xl font-bold text-white">Live-Deepfake Detection</h3>
                        </div>
                        <span class="text-xs font-mono text-zinc-500 border border-white/10 px-2 py-1 rounded">Analysis Mode</span>
                    </div>
                    
                    <p class="text-sm text-zinc-300 mb-4 leading-relaxed p-4 bg-white/5 border border-white/10 rounded-lg">
                        <strong class="text-white">Der Hongkong-Vorfall (2024):</strong> Ein Finanzmitarbeiter eines multinationalen Unternehmens überwies <strong>25 Millionen Dollar</strong> an Betrüger, nachdem er an einer Videokonferenz mit dem vermeintlichen "CFO" teilnahm. Das Erschreckende: <em>Alle anderen Teilnehmer in dem Call waren KI-generierte Echtzeit-Deepfakes.</em>
                    </p>
                    
                    <div class="flex flex-col md:flex-row gap-6 mt-2 h-full">
                        <!-- Video Frame -->
                        <div class="relative w-full md:w-1/2 aspect-video bg-black rounded-xl overflow-hidden border border-white/10">
                            <div class="absolute top-3 left-3 bg-red-500/20 backdrop-blur border border-red-500/50 text-red-500 text-[10px] font-bold px-2 py-1 rounded flex items-center z-20">
                                <span class="w-1.5 h-1.5 bg-red-500 rounded-full mr-1.5 animate-pulse"></span> LIVE
                            </div>
                            <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=facearea&facepad=3&w=600&h=400&q=80" alt="Deepfake Simulation" class="w-full h-full object-cover filter contrast-125 brightness-75">
                            
                            <!-- SaaS Hotspots -->
                            <button onclick="showDfHint('eyes')" class="df-point absolute top-[35%] left-[45%] w-8 h-8 z-10 -translate-x-1/2 -translate-y-1/2 group focus:outline-none">
                                <span class="absolute inset-0 rounded-full bg-accent/40 animate-pulse-slow"></span>
                                <span class="relative flex h-3 w-3 m-2.5 rounded-full bg-accent border border-white transition-transform group-hover:scale-150"></span>
                            </button>
                            <button onclick="showDfHint('mouth')" class="df-point absolute top-[65%] left-[50%] w-8 h-8 z-10 -translate-x-1/2 -translate-y-1/2 group focus:outline-none">
                                <span class="absolute inset-0 rounded-full bg-accent/40 animate-pulse-slow" style="animation-delay: 0.5s"></span>
                                <span class="relative flex h-3 w-3 m-2.5 rounded-full bg-accent border border-white transition-transform group-hover:scale-150"></span>
                            </button>
                            <button onclick="showDfHint('edges')" class="df-point absolute top-[80%] left-[30%] w-8 h-8 z-10 -translate-x-1/2 -translate-y-1/2 group focus:outline-none">
                                <span class="absolute inset-0 rounded-full bg-accent/40 animate-pulse-slow" style="animation-delay: 1s"></span>
                                <span class="relative flex h-3 w-3 m-2.5 rounded-full bg-accent border border-white transition-transform group-hover:scale-150"></span>
                            </button>
                        </div>
                        
                        <!-- Hint Display -->
                        <div class="w-full md:w-1/2 bg-black/30 border border-white/5 rounded-xl p-5 flex flex-col justify-center">
                            <div id="df-text" class="text-center text-zinc-500">
                                <i class="ph ph-hand-pointing text-3xl mb-2"></i>
                                <p class="text-sm">Klicken Sie auf die Markierungen im Videobild, um Deepfake-Artefakte zu analysieren.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Defense Strategy -->
                <div class="bento-card p-6 md:col-span-2 lg:col-span-3 border-l-4 border-l-emerald-500 bg-gradient-to-r from-emerald-500/5 to-transparent">
                    <div class="flex items-center gap-3 mb-2">
                        <i class="ph-fill ph-shield-check text-emerald-500 text-xl"></i>
                        <h4 class="text-lg font-bold text-white">Counter-Strategien</h4>
                    </div>
                    <p class="text-sm text-zinc-300">Da KI-Fälschungen sensorisch kaum noch erkennbar sind, müssen prozessuale Zero-Trust-Maßnahmen greifen. Etablieren Sie zwingend <strong>"Safe Words"</strong> für finanzielle Telefonanordnungen. Fordern Sie bei verdächtigen Videocalls das Gegenüber auf, sich mit der Hand über das Gesicht zu streichen (führt zu massiven Glitches in der Maske).</p>
                </div>

            </div>
        </section>

        <!-- TAB 4: Folgen (Bento Grid 2x2) -->
        <section id="tab-folgen" class="tab-content">
            <div class="mb-6">
                <h2 class="text-3xl font-bold text-white mb-2">Impact Analysis <span class="text-zinc-500 font-light">/ Folgen</span></h2>
                <p class="text-zinc-400">Eine erfolgreiche Kompromittierung betrifft das Unternehmen multidimensional.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                
                <div class="bento-card p-8 border-t-2 border-t-red-500 group">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="text-xl font-bold text-white">Finanziell & Operativ</h3>
                        <div class="w-10 h-10 rounded-lg bg-red-500/10 flex items-center justify-center text-red-400">
                            <i class="ph-fill ph-currency-circle-dollar text-2xl"></i>
                        </div>
                    </div>
                    <ul class="space-y-3 text-sm text-zinc-400">
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-red-500 mt-1"></i> Direktverluste (CEO-Fraud Überweisungen).</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-red-500 mt-1"></i> Ransomware-Forderungen (Double Extortion).</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-red-500 mt-1"></i> Massive Kosten durch Betriebsunterbrechungen und forensische Incident-Response Teams.</li>
                    </ul>
                </div>

                <div class="bento-card p-8 border-t-2 border-t-orange-500 group">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="text-xl font-bold text-white">Reputation & Markt</h3>
                        <div class="w-10 h-10 rounded-lg bg-orange-500/10 flex items-center justify-center text-orange-400">
                            <i class="ph-fill ph-trend-down text-2xl"></i>
                        </div>
                    </div>
                    <ul class="space-y-3 text-sm text-zinc-400">
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-orange-500 mt-1"></i> Vertrauensverlust bei Kunden nach Data Breaches.</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-orange-500 mt-1"></i> Negative PR & Absturz von Aktienkursen.</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-orange-500 mt-1"></i> B2B-Partner kündigen Verträge aus Angst vor Supply-Chain-Angriffen.</li>
                    </ul>
                </div>

                <div class="bento-card p-8 border-t-2 border-t-blue-500 group">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="text-xl font-bold text-white">Rechtlich & Compliance</h3>
                        <div class="w-10 h-10 rounded-lg bg-blue-500/10 flex items-center justify-center text-blue-400">
                            <i class="ph-fill ph-scales text-2xl"></i>
                        </div>
                    </div>
                    <ul class="space-y-3 text-sm text-zinc-400">
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-blue-500 mt-1"></i> DSGVO-Bußgelder (bis 20 Mio. € oder 4% Umsatz).</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-blue-500 mt-1"></i> Verletzung der 72h Meldepflicht bei Behörden.</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-blue-500 mt-1"></i> Sammelklagen von betroffenen Endkunden.</li>
                    </ul>
                </div>

                <div class="bento-card p-8 border-t-2 border-t-purple-500 group">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="text-xl font-bold text-white">Psyche & Personal</h3>
                        <div class="w-10 h-10 rounded-lg bg-purple-500/10 flex items-center justify-center text-purple-400">
                            <i class="ph-fill ph-user-minus text-2xl"></i>
                        </div>
                    </div>
                    <ul class="space-y-3 text-sm text-zinc-400">
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-purple-500 mt-1"></i> Extreme Schuldgefühle beim "Patient Zero".</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-purple-500 mt-1"></i> Dauerstress für Opfer von Identitätsdiebstahl (Beweislast, Schufa).</li>
                        <li class="flex items-start gap-2"><i class="ph ph-caret-right text-purple-500 mt-1"></i> Erpressung durch Doxing/Sextortion.</li>
                    </ul>
                </div>

            </div>
        </section>

        <!-- TAB 5: Prävention (Bento) -->
        <section id="tab-massnahmen" class="tab-content">
            <div class="mb-6">
                <h2 class="text-3xl font-bold text-white mb-2">Zero Trust Architecture <span class="text-zinc-500 font-light">/ Prävention</span></h2>
                <p class="text-zinc-400">Defense-in-Depth Ansätze zur Minimierung der Angriffsfläche.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
                
                <!-- IAM (Large vertical) -->
                <div class="bento-card p-8 lg:col-span-1 lg:row-span-2 flex flex-col bg-gradient-to-b from-primary/10 to-transparent">
                    <div class="w-12 h-12 rounded-xl bg-primary/20 flex items-center justify-center text-primary mb-6 shadow-[0_0_20px_rgba(59,130,246,0.3)]">
                        <i class="ph-fill ph-fingerprint text-2xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-white mb-6">Identity & Access (IAM)</h3>
                    
                    <div class="space-y-6">
                        <div>
                            <h4 class="font-bold text-white text-sm flex items-center gap-2"><i class="ph-fill ph-check-circle text-primary"></i> Phishing-resistente MFA</h4>
                            <p class="text-xs text-zinc-400 mt-1 leading-relaxed">SMS/TOTP sind anfällig für AiTM-Proxies. FIDO2-Hardware-Keys (YubiKey) oder Passkeys (WebAuthn) binden kryptografisch an die echte Domain und verhindern Token-Diebstahl.</p>
                        </div>
                        <div>
                            <h4 class="font-bold text-white text-sm flex items-center gap-2"><i class="ph-fill ph-check-circle text-primary"></i> Least Privilege (PoLP)</h4>
                            <p class="text-xs text-zinc-400 mt-1 leading-relaxed">Minimierung der Standardrechte. Admin-Zugriffe erfolgen nur "Just-in-Time" (JIT) für spezifische Aufgaben und zeitlich limitiert.</p>
                        </div>
                        <div>
                            <h4 class="font-bold text-white text-sm flex items-center gap-2"><i class="ph-fill ph-check-circle text-primary"></i> Enterprise Password Mgmt</h4>
                            <p class="text-xs text-zinc-400 mt-1 leading-relaxed">Erzwingung langer Passphrasen statt komplexer Regeln. Automatischer Abgleich gegen HaveIBeenPwned API.</p>
                        </div>
                    </div>
                </div>

                <!-- Device -->
                <div class="bento-card p-8 lg:col-span-2 flex flex-col justify-center">
                    <div class="flex items-center gap-4 mb-4">
                        <div class="w-10 h-10 rounded-xl bg-secondary/20 flex items-center justify-center text-secondary">
                            <i class="ph-fill ph-laptop text-xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white">Device & Network Security</h3>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mt-2">
                        <div class="p-4 bg-white/5 rounded-xl">
                            <strong class="text-white text-sm block mb-1">EDR / XDR Systeme</strong>
                            <p class="text-xs text-zinc-400">Echtzeit-Verhaltensanalyse. Blockiert isolierte Office-Makros und stoppt Lateral Movement sofort.</p>
                        </div>
                        <div class="p-4 bg-white/5 rounded-xl">
                            <strong class="text-white text-sm block mb-1">E-Mail Authentifizierung</strong>
                            <p class="text-xs text-zinc-400">DMARC (Reject), SPF & DKIM verhindern Spoofing. Cloud-Sandboxing für Dateianhänge.</p>
                        </div>
                    </div>
                </div>

                <!-- Awareness -->
                <div class="bento-card p-8 lg:col-span-2 flex flex-col justify-center">
                    <div class="flex items-center gap-4 mb-4">
                        <div class="w-10 h-10 rounded-xl bg-accent/20 flex items-center justify-center text-accent">
                            <i class="ph-fill ph-users text-xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white">Security Culture</h3>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mt-2">
                        <div class="p-4 bg-white/5 rounded-xl border-l-2 border-l-accent">
                            <strong class="text-white text-sm block mb-1">Simulated Attacks</strong>
                            <p class="text-xs text-zinc-400">Regelmäßige, realistische Phishing-Tests in Kombination mit einer sanktionsfreien "No-Blame Culture".</p>
                        </div>
                        <div class="p-4 bg-white/5 rounded-xl border-l-2 border-l-accent">
                            <strong class="text-white text-sm block mb-1">Out-of-Band Verifikation</strong>
                            <p class="text-xs text-zinc-400">Prozesse (z.B. Kontoänderungen) via E-Mail müssen strikt über einen Zweitkanal (Anruf) verifiziert werden.</p>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- TAB 6: Praxisbeispiel (MGM) -->
        <section id="tab-praxis" class="tab-content">
            <div class="mb-6">
                <h2 class="text-3xl font-bold text-white mb-2">Praxisbeispiel <span class="text-zinc-500 font-light">/ Fallstudie: MGM 2023</span></h2>
                <p class="text-zinc-400">Wie der IT-Helpdesk eines Milliardenkonzerns manipuliert wurde (Scattered Spider).</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-4 gap-5">
                
                <!-- Hero Card -->
                <div class="bento-card p-8 md:col-span-4 bg-[url('https://images.unsplash.com/photo-1595152772835-219674b2a8a6?auto=format&fit=crop&w=1200&q=80')] bg-cover bg-center relative group">
                    <div class="absolute inset-0 bg-background/90 group-hover:bg-background/80 transition-colors"></div>
                    <div class="relative z-10 flex flex-col md:flex-row items-center justify-between gap-6">
                        <div>
                            <span class="px-3 py-1 bg-red-500/20 text-red-400 text-xs font-bold rounded-full mb-3 inline-block border border-red-500/30">CRITICAL INCIDENT</span>
                            <h3 class="text-3xl font-bold text-white mb-2">MGM Resorts Hack</h3>
                            <p class="text-zinc-300 max-w-xl">Kein Zero-Day, keine Malware im Initialvektor. Nur ein Telefon, LinkedIn und psychologisches Geschick führten zu verheerendem Schaden.</p>
                        </div>
                        <div class="text-right">
                            <div class="text-5xl font-black text-transparent bg-clip-text bg-gradient-to-r from-red-500 to-orange-500">100M+</div>
                            <div class="text-zinc-400 text-sm font-medium">Est. Financial Damage (USD)</div>
                        </div>
                    </div>
                </div>

                <!-- 4 Steps of Attack -->
                <div class="bento-card p-6 md:col-span-1 border-t-2 border-t-blue-500 relative overflow-hidden">
                    <div class="absolute -right-4 -top-4 text-7xl text-white/5 font-black">1</div>
                    <h4 class="font-bold text-white mb-2 text-lg">Reconnaissance</h4>
                    <p class="text-xs text-zinc-400">Scattered Spider durchsucht LinkedIn nach Profilen hochrangiger MGM-IT-Mitarbeiter. Erstellung eines detaillierten Opfer-Dossiers.</p>
                </div>
                
                <div class="bento-card p-6 md:col-span-1 border-t-2 border-t-secondary relative overflow-hidden">
                    <div class="absolute -right-4 -top-4 text-7xl text-white/5 font-black">2</div>
                    <h4 class="font-bold text-white mb-2 text-lg">Vishing</h4>
                    <p class="text-xs text-zinc-400">Angreifer rufen den <strong>offiziellen IT-Helpdesk</strong> an, geben sich als das Opfer aus (Handy angeblich verloren) und fordern MFA-Reset.</p>
                </div>

                <div class="bento-card p-6 md:col-span-1 border-t-2 border-t-orange-500 relative overflow-hidden">
                    <div class="absolute -right-4 -top-4 text-7xl text-white/5 font-black">3</div>
                    <h4 class="font-bold text-white mb-2 text-lg">MFA Bypass</h4>
                    <p class="text-xs text-zinc-400">Mit OSINT-Daten werden Helpdesk-Sicherheitsfragen bestanden. Ein neues Angreifer-Smartphone wird in Okta (IAM) registriert.</p>
                </div>

                <div class="bento-card p-6 md:col-span-1 border-t-2 border-t-red-500 relative overflow-hidden">
                    <div class="absolute -right-4 -top-4 text-7xl text-white/5 font-black">4</div>
                    <h4 class="font-bold text-white mb-2 text-lg">Ransomware</h4>
                    <p class="text-xs text-zinc-400">Lateral Movement mit Admin-Rechten. Sicherheitssysteme werden deaktiviert, BlackCat-Ransomware auf ESXi-Servern deployed.</p>
                </div>

                <!-- Detailed Consequences Grid -->
                <div class="bento-card p-6 md:col-span-4 bg-red-500/5 border border-red-500/20">
                    <h4 class="font-bold text-red-400 text-lg mb-4 flex items-center gap-2"><i class="ph-fill ph-warning-octagon"></i> Folgen im Detail</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
                        <div>
                            <strong class="text-white block mb-1">💰 Finanzieller Schaden</strong>
                            <p class="text-sm text-zinc-400">Der Konzern schätzte den Schaden auf über 100 Millionen US-Dollar. Dies umfasst direkte Betriebsausfälle, Bereinigungskosten und teure IT-Forensik.</p>
                        </div>
                        <div>
                            <strong class="text-white block mb-1">🛑 Operatives Chaos</strong>
                            <p class="text-sm text-zinc-400">Rückfall in die analoge Zeit: Check-ins per Stift & Papier. Digitale Zimmerschlüssel versagten (physische Schlüssel wurden ausgeteilt). Spiel- und Geldautomaten fielen tagelang aus.</p>
                        </div>
                        <div>
                            <strong class="text-white block mb-1">🔓 Datenabfluss (Data Breach)</strong>
                            <p class="text-sm text-zinc-400">Sensible Kundendaten wurden von den Servern gestohlen (Namen, Geburtsdaten, Sozialversicherungsnummern), was sofort zu mehreren Sammelklagen führte.</p>
                        </div>
                    </div>
                </div>

                <!-- Takeaway -->
                <div class="bento-card p-6 md:col-span-4 bg-primary/5 border border-primary/20 flex items-start gap-4">
                    <i class="ph-fill ph-lightbulb text-3xl text-primary shrink-0"></i>
                    <div>
                        <h4 class="font-bold text-white text-lg mb-1">Core Takeaway für SecOps</h4>
                        <p class="text-sm text-zinc-300">Sicherheitsarchitekturen sind nur so stark wie ihr schwächster Identity-Management-Prozess. Helpdesks benötigen kryptografische oder visuelle (Video-Ident) Verifikationsmethoden, um MFA-Resets durchzuführen. "Trust but Verify" ist unumgänglich.</p>
                    </div>
                </div>

            </div>
        </section>

        <!-- TAB 7: AI Lab -->
        <section id="tab-ailab" class="tab-content">
            <div class="mb-6">
                <h2 class="text-3xl font-bold text-white mb-2">AI Security Lab <span class="text-zinc-500 font-light">/ Threat Intelligence</span></h2>
                <p class="text-zinc-400">Nutze modernste LLM-Technologie, um verdächtige Texte, E-Mails oder Nachrichten auf Social Engineering Muster zu analysieren.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
                
                <!-- Input Area -->
                <div class="bento-card p-6 flex flex-col h-full">
                    <div class="flex items-center gap-3 mb-4">
                        <div class="w-10 h-10 rounded-lg bg-primary/20 flex items-center justify-center text-primary">
                            <i class="ph-fill ph-file-text text-xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white">Payload Input</h3>
                    </div>
                    <p class="text-sm text-zinc-400 mb-4">Füge hier verdächtige E-Mails, SMS-Nachrichten oder Chatverläufe ein. Die KI wird den Text auf manipulative psychologische Hebel untersuchen.</p>
                    
                    <textarea id="ai-input" rows="8" class="w-full bg-black/50 border border-white/10 rounded-xl p-4 text-sm text-zinc-200 focus:outline-none focus:border-primary transition-colors resize-none mb-4" placeholder="Beispiel: WICHTIG! Ihr PayPal-Konto wurde aus Sicherheitsgründen eingeschränkt. Bitte bestätigen Sie Ihre Identität innerhalb von 24 Stunden über diesen Link, andernfalls wird eine Gebühr von 49,99€ fällig..."></textarea>
                    
                    <button id="btn-analyze" class="mt-auto w-full py-3 rounded-xl font-bold text-white bg-gradient-to-r from-primary to-secondary hover:opacity-90 transition-opacity shadow-[0_0_20px_rgba(59,130,246,0.3)] flex items-center justify-center gap-2">
                        ✨ KI-Analyse starten
                    </button>
                </div>

                <!-- Output Area -->
                <div class="bento-card p-6 flex flex-col h-full bg-gradient-to-br from-surface to-background relative overflow-hidden">
                    <div class="flex items-center justify-between mb-6">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-lg bg-secondary/20 flex items-center justify-center text-secondary">
                                <i class="ph-fill ph-radar text-xl"></i>
                            </div>
                            <h3 class="text-xl font-bold text-white">Threat Report</h3>
                        </div>
                        <div id="ai-status" class="px-3 py-1 bg-zinc-800 text-zinc-400 rounded-full text-xs font-bold border border-zinc-700">Waiting for Input</div>
                    </div>

                    <div id="ai-results-placeholder" class="flex-grow flex flex-col items-center justify-center text-center opacity-50">
                        <i class="ph-fill ph-shield-magnifying-glass text-6xl text-zinc-600 mb-4"></i>
                        <p class="text-zinc-400 text-sm max-w-xs">Die Analyseergebnisse, erkannte psychologische Hebel und die finale Gefahreneinstufung werden hier angezeigt.</p>
                    </div>

                    <div id="ai-results" class="hidden flex-col gap-6 flex-grow">
                        <!-- Threat Level -->
                        <div>
                            <span class="text-xs font-bold uppercase tracking-wider text-zinc-500 mb-2 block">Bedrohungsstufe</span>
                            <div id="res-threat-level" class="inline-flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-lg">
                                <!-- Populated dynamically -->
                            </div>
                        </div>

                        <!-- Detected Levers -->
                        <div>
                            <span class="text-xs font-bold uppercase tracking-wider text-zinc-500 mb-2 block">Erkannte psychologische Hebel</span>
                            <div id="res-levers" class="flex flex-wrap gap-2">
                                <!-- Populated dynamically -->
                            </div>
                        </div>

                        <!-- Explanation -->
                        <div class="flex-grow">
                            <span class="text-xs font-bold uppercase tracking-wider text-zinc-500 mb-2 block">KI-Bewertung</span>
                            <div class="p-4 bg-white/5 border border-white/10 rounded-xl">
                                <p id="res-explanation" class="text-sm text-zinc-300 leading-relaxed"></p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Loading Overlay -->
                    <div id="ai-loading" class="hidden absolute inset-0 bg-background/80 backdrop-blur-sm flex flex-col items-center justify-center z-10">
                        <div class="w-12 h-12 border-4 border-primary/20 border-t-primary rounded-full animate-spin mb-4"></div>
                        <p class="text-primary font-bold animate-pulse">Analysiere Vektoren...</p>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- Script Section -->
    <script>
        const apiKey = ""; // API Key provided by execution environment
        
        // Data Base for Tab 2
        const attacksData = [
            { id: 'angler', cat: 'phishing', icon: 'ph-fishing-hook', title: 'Angler-Phishing', short: 'Täuschend echte Kundenbetreuung auf Social Media', text: 'Beim Angler-Phishing überwachen Kriminelle aktiv Social-Media-Kanäle von Banken oder Dienstleistern. Beschwert sich ein Kunde öffentlich über ein Problem, reagiert der Angreifer blitzschnell mit einem Fake-Account, der aussieht wie der offizielle Support ("Wir helfen Ihnen gerne, bitte loggen Sie sich hier ein"). Der Link führt auf eine perfekt gefälschte Phishing-Seite.' },
            { id: 'ceo', cat: 'phishing', icon: 'ph-briefcase', title: 'CEO-Fraud / BEC', short: 'Identitätsdiebstahl auf C-Level Ebene', text: 'Hierbei wird die Identität von Führungskräften gespooft. Der Angreifer weist Mitarbeiter der Buchhaltung unter hohem Zeitdruck an, hohe Summen für eine "geheime Übernahme" ins Ausland zu überweisen. Diese Angriffe (Business Email Compromise) verursachen weltweit die höchsten finanziellen Schäden, da sie oft rein textbasiert sind und technische Filter umgehen.' },
            { id: 'combo', cat: 'phishing', icon: 'ph-globe', title: 'Combosquatting & Homographen', short: 'DNS-Täuschung im Browser', text: 'Angreifer registrieren Domains, die der Original-URL zum Verwechseln ähnlich sehen (Typosquatting: goggle.com). Besonders gefährlich sind Homographen-Angriffe: Dabei werden Zeichen aus anderen Alphabeten (z.B. Kyrillisch) genutzt. Ein kyrillisches "а" sieht exakt aus wie ein lateinisches "a", wird vom Computer aber als völlig andere Domain interpretiert.' },
            { id: 'email', cat: 'phishing', icon: 'ph-envelope-open', title: 'HTML Smuggling', short: 'Umgehung von Datei-Scannern', text: 'Klassische Anhänge werden längst blockiert. Beim HTML-Smuggling enthält die E-Mail ein scheinbar harmloses HTML-Dokument, welches erst lokal im Browser des Opfers mittels JavaScript die eigentliche Malware (z.B. eine schädliche ZIP-Datei) zusammenbaut und herunterlädt. Netzwerkfilter sind hierbei blind, da die Malware die Firewall nie als fertige Datei passiert.' },
            { id: 'drive', cat: 'tech', icon: 'ph-download', title: 'Drive-by-Download & Exploits', short: 'Unsichtbare Lückenausnutzung', text: 'Das bloße Aufrufen einer Webseite reicht aus. Im Hintergrund analysiert ein unsichtbares Skript (Exploit Kit) den Browser auf veraltete Plugins oder Engines. Wird eine Schwachstelle gefunden (Zero-Day), wird unbemerkt und ohne jeglichen Klick Malware in den Speicher geladen und ausgeführt.' },
            { id: 'keylog', cat: 'tech', icon: 'ph-keyboard', title: 'Keylogging', short: 'Totalüberwachung der Eingaben', text: 'Keylogger schneiden jeden Tastendruck mit. Software-Keylogger hängen sich tief ins Betriebssystem (API-Hooks) ein. Hardware-Keylogger sind physische Adapter (z.B. in Tastaturkabeln), die von Virenscannern nicht erkannt werden können. Sie erfordern physischen Zugang (Physical Social Engineering).' },
            { id: 'mitm', cat: 'tech', icon: 'ph-mask-happy', title: 'Adversary-in-the-Middle (AiTM)', short: 'Abfangen von MFA-Tokens (Session Theft)', text: 'Moderne AiTM-Angriffe zielen darauf ab, Multi-Faktor-Authentifizierung auszuhebeln. Tools wie Evilginx2 fungieren als Reverse-Proxy: Der Nutzer sieht die echte Login-Seite, gibt Passwort und TOTP-Code ein. Der Proxy reicht dies an die echte API weiter und stiehlt das resultierende "Session-Cookie" für kompletten Account-Zugriff.', hasAnimation: true },
            { id: 'dox', cat: 'data', icon: 'ph-megaphone', title: 'Doxing & Hacktivism', short: 'Waffe der Informationsfreilegung', text: 'Beim Doxing werden tiefgreifende persönliche, intime oder finanzielle Informationen eines Opfers akribisch gesammelt und systematisch veröffentlicht. Ziel ist es, das Opfer psychologisch zu brechen, beruflich zu ruinieren (Cancel Culture) oder zu erpressen (Sextortion).' },
            { id: 'id', cat: 'data', icon: 'ph-identification-card', title: 'Synthetic Identity Fraud', short: 'Der digitale Doppelgänger', text: 'Beim Account Takeover (ATO) übernehmen Angreifer reale Profile. Eine noch komplexere Form ist die "Synthetic Identity": Hierbei kombinieren Kriminelle echte, gestohlene Daten mit falschen Daten, um eine völlig neue Identität zu erschaffen. Diese wird über Jahre gepflegt, um Bonität für massiven Kreditbetrug aufzubauen.' },
            { id: 'jail', cat: 'data', icon: 'ph-lock-open', title: 'Jailbreak & Rooting', short: 'Aufhebung der System-Sandboxes', text: 'Smartphones nutzen Sandbox-Technologien (Apps sind isoliert). Jailbreaking/Rooting hebelt dies aus (oft von Nutzern für Sideloading gemacht). Angreifer nutzen dies aus, da Malware auf einem gerooteten Gerät uneingeschränkten Zugriff auf das Dateisystem und Passwörter im Speicher anderer Apps hat.' }
        ];

        // AI Integration Logic
        async function fetchWithRetry(url, options, maxRetries = 5) {
            let delays = [1000, 2000, 4000, 8000, 16000];
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const response = await fetch(url, options);
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    return await response.json();
                } catch (error) {
                    if (i === maxRetries - 1) throw error;
                    await new Promise(resolve => setTimeout(resolve, delays[i]));
                }
            }
        }

        async function analyzeWithGemini() {
            const inputField = document.getElementById('ai-input');
            const text = inputField.value.trim();
            if (!text) return;

            // UI Updates
            document.getElementById('ai-results-placeholder').classList.add('hidden');
            document.getElementById('ai-results').classList.add('hidden');
            document.getElementById('ai-loading').classList.remove('hidden');
            document.getElementById('ai-status').innerText = 'Analyzing...';
            document.getElementById('ai-status').className = 'px-3 py-1 bg-primary/20 text-primary rounded-full text-xs font-bold border border-primary/30 animate-pulse';
            
            const prompt = `Du bist ein Senior IT-Security Analyst. Analysiere den folgenden potenziellen Phishing-Text auf psychologische Social Engineering Taktiken. 
            Antworte AUSSCHLIESSLICH in diesem JSON-Format, keine Markdown-Formatierung, nur das nackte JSON:
            {
                "threatLevel": "Gering" | "Mittel" | "Kritisch",
                "levers": ["Liste von 1-4 psychologischen Hebeln, z.B. Dringlichkeit, Autorität, Neugier, Gier, Hilfsbereitschaft"],
                "explanation": "Kurze, professionelle Erklärung (max 3 Sätze), warum dieser Text gefährlich ist und wie die Taktiken wirken."
            }
            Text zur Analyse: "${text}"`;

            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                generationConfig: { responseMimeType: "application/json" }
            };

            try {
                const data = await fetchWithRetry(url, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const responseText = data.candidates?.[0]?.content?.parts?.[0]?.text;
                const result = JSON.parse(responseText);

                // Populate Threat Level
                const threatDiv = document.getElementById('res-threat-level');
                if(result.threatLevel === 'Kritisch') {
                    threatDiv.className = 'inline-flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-lg bg-red-500/20 text-red-400 border border-red-500/30';
                    threatDiv.innerHTML = '<i class="ph-fill ph-warning-octagon"></i> KRITISCH';
                } else if(result.threatLevel === 'Mittel') {
                    threatDiv.className = 'inline-flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-lg bg-orange-500/20 text-orange-400 border border-orange-500/30';
                    threatDiv.innerHTML = '<i class="ph-fill ph-warning"></i> MITTEL';
                } else {
                    threatDiv.className = 'inline-flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-lg bg-emerald-500/20 text-emerald-400 border border-emerald-500/30';
                    threatDiv.innerHTML = '<i class="ph-fill ph-shield-check"></i> GERING';
                }

                // Populate Levers
                const leversDiv = document.getElementById('res-levers');
                leversDiv.innerHTML = result.levers.map(lever => 
                    `<span class="px-3 py-1.5 bg-white/10 border border-white/20 rounded-md text-sm text-zinc-200 shadow-sm">${lever}</span>`
                ).join('');

                // Populate Explanation
                document.getElementById('res-explanation').innerText = result.explanation;

                // Show Results
                document.getElementById('ai-status').innerText = 'Analysis Complete';
                document.getElementById('ai-status').className = 'px-3 py-1 bg-emerald-500/20 text-emerald-400 rounded-full text-xs font-bold border border-emerald-500/30';
                document.getElementById('ai-results').classList.remove('hidden');
                document.getElementById('ai-results').classList.add('flex');

            } catch (err) {
                console.error("Analysis failed:", err);
                document.getElementById('ai-status').innerText = 'Analysis Failed';
                document.getElementById('ai-status').className = 'px-3 py-1 bg-red-500/20 text-red-400 rounded-full text-xs font-bold border border-red-500/30';
                document.getElementById('res-explanation').innerText = "Verbindungsfehler zur AI-Engine. Bitte versuchen Sie es später erneut.";
                document.getElementById('ai-results').classList.remove('hidden');
                document.getElementById('ai-results').classList.add('flex');
            } finally {
                document.getElementById('ai-loading').classList.add('hidden');
            }
        }

        document.getElementById('btn-analyze').addEventListener('click', analyzeWithGemini);

        // Tab Logic
        const tabs = document.querySelectorAll('.tab-btn');
        const contents = document.querySelectorAll('.tab-content');

        tabs.forEach(tab => {
            tab.addEventListener('click', () => {
                tabs.forEach(t => t.classList.remove('active'));
                contents.forEach(c => c.classList.remove('active'));
                tab.classList.add('active');
                document.getElementById(tab.dataset.target).classList.add('active');
            });
        });

        // Attack List Rendering
        function renderAttackList(filterCat) {
            const container = document.getElementById('attack-list');
            container.innerHTML = '';
            
            attacksData.forEach(attack => {
                if(filterCat === 'all' || attack.cat === filterCat) {
                    const btn = document.createElement('button');
                    btn.className = 'w-full text-left p-4 rounded-xl hover:bg-white/5 border border-transparent hover:border-white/10 transition-all flex items-center gap-4 group focus:outline-none';
                    btn.onclick = () => showAttackDetail(attack.id);
                    btn.innerHTML = `
                        <div class="w-10 h-10 rounded-lg bg-zinc-800 flex items-center justify-center text-zinc-400 group-hover:bg-primary/20 group-hover:text-primary transition-colors shrink-0">
                            <i class="ph-fill ${attack.icon} text-xl"></i>
                        </div>
                        <div class="overflow-hidden">
                            <h4 class="font-bold text-zinc-200 group-hover:text-white truncate">${attack.title}</h4>
                            <p class="text-xs text-zinc-500 truncate">${attack.short}</p>
                        </div>
                    `;
                    container.appendChild(btn);
                }
            });
        }

        // Detail View Logic
        let mitmInterval;
        function showAttackDetail(id) {
            const attack = attacksData.find(a => a.id === id);
            
            document.getElementById('attack-placeholder').classList.add('hidden');
            const contentPanel = document.getElementById('attack-content');
            contentPanel.classList.remove('hidden');
            
            // Trigger animation
            contentPanel.style.animation = 'none';
            void contentPanel.offsetWidth;
            contentPanel.style.animation = 'scaleIn 0.3s cubic-bezier(0.16, 1, 0.3, 1)';
            
            document.getElementById('detail-icon').innerHTML = `<i class="ph-fill ${attack.icon}"></i>`;
            document.getElementById('detail-cat').innerText = attack.cat === 'tech' ? 'System & Network' : attack.cat === 'data' ? 'Identity & Data' : 'Social Engineering';
            document.getElementById('detail-title').innerText = attack.title;
            document.getElementById('detail-text').innerHTML = `<p>${attack.text}</p>`;

            const dynamicArea = document.getElementById('detail-dynamic-area');
            dynamicArea.innerHTML = '';
            dynamicArea.classList.add('hidden');
            clearInterval(mitmInterval);

            if (attack.hasAnimation) {
                dynamicArea.classList.remove('hidden');
                dynamicArea.innerHTML = `
                    <div class="bg-[#0f0f12] border border-white/10 p-6 rounded-xl font-mono text-sm relative">
                        <div class="absolute top-0 right-0 bg-primary/20 text-primary text-[10px] px-2 py-1 rounded-bl-lg font-bold border-b border-l border-primary/30">SIMULATION</div>
                        <div class="flex justify-between mb-6 pb-4 border-b border-white/10">
                            <span class="text-zinc-400">Client</span>
                            <span class="text-red-400 font-bold">AiTM Proxy</span>
                            <span class="text-primary">IdP (Okta/Entra)</span>
                        </div>
                        <div class="space-y-4">
                            <div class="mitm-step active-step" id="mitm-1">1. User sends Credentials to Proxy.</div>
                            <div class="mitm-step" id="mitm-2">2. Proxy forwards Creds & requests MFA prompt.</div>
                            <div class="mitm-step" id="mitm-3">3. User inputs TOTP into Fake Page.</div>
                            <div class="mitm-step" id="mitm-4">4. Proxy relays TOTP. IdP generates <span class="text-primary font-bold">Session Cookie</span>.</div>
                            <div class="mitm-step" id="mitm-5">5. <span class="text-red-400">Proxy intercepts Cookie (Auth Bypassed).</span></div>
                        </div>
                    </div>
                `;
                playMitmAnimation();
            }
        }

        function playMitmAnimation() {
            const steps = document.querySelectorAll('.mitm-step');
            steps.forEach(s => s.classList.remove('active-step'));
            let current = 0;
            steps[current].classList.add('active-step');
            
            mitmInterval = setInterval(() => {
                steps[current].classList.remove('active-step');
                current++;
                if(current >= steps.length) {
                    clearInterval(mitmInterval);
                    steps[steps.length-1].classList.add('active-step');
                    return;
                }
                steps[current].classList.add('active-step');
            }, 1500);
        }

        function filterAttacks(cat) {
            document.querySelectorAll('.category-btn').forEach(b => {
                b.classList.remove('bg-primary', 'text-white');
                b.classList.add('text-zinc-400');
            });
            const activeBtn = document.getElementById(`btn-cat-${cat}`);
            activeBtn.classList.remove('text-zinc-400');
            activeBtn.classList.add('bg-primary', 'text-white');
            renderAttackList(cat);
        }

        // Deepfake Interactive Inspector
        const dfHints = {
            'eyes': 'KI-Modelle rendern Blinzeln oft asynchron. Achten Sie auf starre Blicke oder Glitches am Pupillenrand.',
            'mouth': 'Fehlende Lippen-Synchronität zur Audiospur. Zähne verschmelzen oft zu einem "Mono-Zahn".',
            'edges': 'Unnatürliche, verschwommene Kanten am Übergang zwischen Gesicht und Hals/Haaren.'
        };

        function showDfHint(area) {
            const textDisplay = document.getElementById('df-text');
            
            // Reset points
            document.querySelectorAll('.df-point span:last-child').forEach(el => {
                el.classList.remove('bg-red-500', 'border-white', 'scale-125');
                el.classList.add('bg-accent');
            });
            
            // Highlight active
            const btn = event.currentTarget;
            btn.children[1].classList.replace('bg-accent', 'bg-red-500');
            btn.children[1].classList.add('border-white', 'scale-125');

            textDisplay.innerHTML = `
                <div class="text-left w-full animate-[scaleIn_0.3s_ease-out]">
                    <div class="flex items-center gap-2 mb-2">
                        <i class="ph-fill ph-warning-circle text-red-500 text-xl"></i>
                        <strong class="text-white">Anomaly Detected</strong>
                    </div>
                    <p class="text-zinc-300 text-sm">${dfHints[area]}</p>
                </div>
            `;
        }

        // Initialize App
        document.addEventListener('DOMContentLoaded', function() {
            renderAttackList('all');

            // Chart Setup
            Chart.defaults.font.family = 'Inter, sans-serif';
            Chart.defaults.color = '#a1a1aa'; // zinc-400
            
            const ctx = document.getElementById('dataRadarChart').getContext('2d');
            new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: ['Network', 'Contacts', 'OOF Times', 'Hobbies', 'Family'],
                    datasets: [{
                        label: 'OSINT Value',
                        data: [90, 80, 85, 60, 70],
                        backgroundColor: 'rgba(59, 130, 246, 0.2)', // Primary blue
                        borderColor: '#3b82f6',
                        pointBackgroundColor: '#8b5cf6', // Secondary violet
                        borderWidth: 2,
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            beginAtZero: true,
                            max: 100,
                            ticks: { display: false },
                            grid: { color: 'rgba(255, 255, 255, 0.05)' },
                            angleLines: { color: 'rgba(255, 255, 255, 0.05)' },
                            pointLabels: { color: '#e4e4e7', font: { size: 11, weight: '600' } }
                        }
                    },
                    plugins: {
                        legend: { display: false }
                    }
                }
            });
        });
    </script>
</body>
</html>
