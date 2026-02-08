<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Health Edu Flashcard Pro - SaaS Dashboard</title>

    <!-- Dependencies -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

    <!-- Fonts & Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700&family=Noto+Sans+Tamil:wght@400;500;600;700&family=Noto+Sans+Devanagari:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" />

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                        tamil: ['Noto Sans Tamil', 'sans-serif'],
                        hindi: ['Noto Sans Devanagari', 'sans-serif'],
                    },
                    colors: {
                        primary: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            500: '#6366f1', // Indigo 500
                            600: '#4f46e5', // Indigo 600
                            700: '#4338ca',
                        },
                        slate: {
                            850: '#1e293b',
                            900: '#0f172a',
                        }
                    },
                    boxShadow: {
                        'soft': '0 4px 20px -2px rgba(0, 0, 0, 0.05)',
                        'card': '0 0 0 1px rgba(0,0,0,0.03), 0 2px 8px rgba(0,0,0,0.04)',
                    }
                }
            }
        }
    </script>

    <style>
        /* Base & Reset */
        body { font-family: 'Inter', sans-serif; background-color: #f3f4f6; }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }

        /* Script Specifics */
        .tamil-text { font-family: 'Noto Sans Tamil', sans-serif; }
        .hindi-text { font-family: 'Noto Sans Devanagari', sans-serif; }

        /* Logic-Critical Styles (Preserved for functionality) */
        .flashcard-wrapper { perspective: 1000px; }
        .flashcard-container {
            background: white;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        .grid-item { display: flex; flex-direction: column; overflow: hidden; height: 100%; min-height: 0; gap: 8px; padding: 4px; }
        .image-container { flex: 1; position: relative; min-height: 0; border-radius: 12px; overflow: hidden; background: #f8fafc; border: 1px solid #e2e8f0; }
        .subtitle-container { height: 36px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; background: white; border-radius: 8px; border: 1px solid #f1f5f9; margin-top: 4px; }
        .subtitle-text { font-size: 0.9rem; line-height: 1.1; font-weight: 600; text-align: center; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; padding: 0 8px; color: #334155; }

        /* Interactive Tools Overlay */
        .image-tools { opacity: 0; transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1); backdrop-filter: blur(8px); }
        .image-slot:hover .image-tools { opacity: 1; }

        /* Editable Focus State */
        [contenteditable]:focus { outline: 2px solid #6366f1; background-color: #eef2ff; border-radius: 4px; padding: 0 4px; }

        /* Animations */
        @keyframes slideIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .animate-slide-in { animation: slideIn 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards; }

        /* Fullscreen Presentation Mode */
        .fullscreen-mode { position: fixed; top: 0; left: 0; width: 100vw; height: 100vh; background: #0f172a; z-index: 9999; display: flex; flex-direction: column; }

        /* Logic Specific Classes */
        .custom-dims { display: none; }
        .show-custom .custom-dims { display: grid; }

        /* Navigation Active States */
        .nav-link.active { background-color: rgba(255, 255, 255, 0.1); color: #fff; border-right: 3px solid #6366f1; }
        .nav-link { border-right: 3px solid transparent; color: #94a3b8; }
        .nav-link:hover { color: #f8fafc; }

        /* Mobile Nav */
        .nav-item-mobile.active { color: #4f46e5; }
        .nav-item-mobile.active span { font-weight: 600; }
    </style>
</head>
<body class="bg-gray-50 text-slate-800 h-screen flex overflow-hidden selection:bg-primary-100 selection:text-primary-700">

    <!-- Sidebar Navigation (Desktop) -->
    <aside class="hidden md:flex w-72 flex-col bg-slate-900 h-full shadow-xl z-30 transition-all duration-300">
        <!-- Logo Area -->
        <div class="h-16 flex items-center gap-3 px-6 border-b border-slate-800 bg-slate-900/50 backdrop-blur-sm">
            <div class="w-8 h-8 bg-gradient-to-tr from-indigo-500 to-violet-500 rounded-lg flex items-center justify-center text-white font-bold shadow-lg shadow-indigo-500/30">
                <span class="material-symbols-rounded text-[20px]">local_library</span>
            </div>
            <div>
                <h1 class="font-display font-bold text-white text-base tracking-tight">EduFlash Pro</h1>
                <p class="text-[10px] text-slate-400 font-medium tracking-wide uppercase">SaaS Enterprise</p>
            </div>
        </div>

        <!-- Navigation Menu -->
        <nav class="flex-1 px-4 py-6 space-y-1 overflow-y-auto">
            <div class="text-[11px] font-bold text-slate-500 uppercase tracking-widest mb-3 px-4">Workspace</div>

            <button onclick="switchTab('setup')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-all duration-200 group active" data-tab="setup">
                <span class="material-symbols-rounded text-[20px] group-hover:scale-110 transition-transform">tune</span>
                Project Config
            </button>

            <button onclick="switchTab('prompts')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-all duration-200 group" data-tab="prompts">
                <span class="material-symbols-rounded text-[20px] group-hover:scale-110 transition-transform">neurology</span>
                AI Generator
            </button>

            <button onclick="switchTab('editor')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-all duration-200 group" data-tab="editor">
                <span class="material-symbols-rounded text-[20px] group-hover:scale-110 transition-transform">design_services</span>
                Visual Canvas
            </button>

            <div class="text-[11px] font-bold text-slate-500 uppercase tracking-widest mt-6 mb-3 px-4">Assets</div>

            <button onclick="switchTab('history')" class="nav-link w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-all duration-200 group" data-tab="history">
                <span class="material-symbols-rounded text-[20px] group-hover:scale-110 transition-transform">inventory_2</span>
                Library
            </button>
        </nav>

        <!-- User Profile / Status -->
        <div class="p-4 border-t border-slate-800 bg-slate-900/50">
            <div class="bg-gradient-to-r from-indigo-900/40 to-slate-800 rounded-xl p-4 border border-indigo-500/20 relative overflow-hidden group cursor-pointer hover:border-indigo-500/40 transition-colors">
                <div class="flex items-center gap-3 relative z-10">
                    <div class="w-8 h-8 rounded-full bg-indigo-500 flex items-center justify-center text-white text-xs font-bold">JD</div>
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-bold text-white truncate">Jane Doe</h4>
                        <p class="text-[10px] text-indigo-300">Pro Plan Active</p>
                    </div>
                    <span class="material-symbols-rounded text-indigo-300 text-lg">verified</span>
                </div>
            </div>
        </div>
    </aside>

    <!-- Main Content Wrapper -->
    <main class="flex-1 flex flex-col h-full relative w-full bg-gray-50/50">

        <!-- Top App Bar -->
        <header class="h-16 bg-white/80 backdrop-blur-md border-b border-gray-200 flex items-center justify-between px-4 md:px-8 z-20 sticky top-0 transition-all duration-200">
            <!-- Mobile Toggle / Breadcrumbs -->
            <div class="flex items-center gap-4">
                <div class="md:hidden flex items-center gap-2">
                    <div class="w-8 h-8 bg-indigo-600 rounded-lg flex items-center justify-center text-white font-bold">FP</div>
                </div>

                <div class="hidden md:flex flex-col">
                     <span class="text-[10px] text-gray-400 font-bold uppercase tracking-wider">Application</span>
                    <div class="flex items-center text-sm text-gray-500 gap-1">
                        <span class="hover:text-indigo-600 cursor-pointer transition-colors">Dashboard</span>
                        <span class="material-symbols-rounded text-xs text-gray-300">chevron_right</span>
                        <span class="font-semibold text-gray-900" id="headerTitle">Project Setup</span>
                    </div>
                </div>
            </div>

            <!-- Global Actions -->
            <div class="flex items-center gap-3">
                <!-- Language Toggle -->
                <div class="flex bg-gray-100 p-1 rounded-lg border border-gray-200 shadow-inner">
                    <button onclick="setGlobalLanguage('tamil')" class="lang-btn px-3 py-1.5 rounded-md text-xs font-bold transition-all text-gray-500 hover:text-gray-900" data-lang="tamil">தமிழ்</button>
                    <button onclick="setGlobalLanguage('hindi')" class="lang-btn px-3 py-1.5 rounded-md text-xs font-bold transition-all text-gray-500 hover:text-gray-900" data-lang="hindi">हिंदी</button>
                    <button onclick="setGlobalLanguage('english')" class="lang-btn px-3 py-1.5 rounded-md text-xs font-bold transition-all text-gray-500 hover:text-gray-900" data-lang="english">ENG</button>
                </div>

                <div class="h-6 w-px bg-gray-200 mx-1"></div>

                <button onclick="startPresentation()" class="hidden md:flex items-center gap-2 text-gray-600 hover:text-indigo-600 hover:bg-indigo-50 px-3 py-2 rounded-lg font-medium text-sm transition-all">
                    <span class="material-symbols-rounded text-[20px]">slideshow</span>
                    <span class="hidden lg:inline">Present</span>
                </button>

                <button onclick="saveToHistory()" class="bg-slate-900 hover:bg-slate-800 text-white px-4 py-2 rounded-lg text-sm font-medium shadow-lg shadow-slate-900/20 flex items-center gap-2 transition-all active:scale-95 border border-transparent hover:border-slate-700">
                    <span class="material-symbols-rounded text-[18px]">save</span>
                    <span class="hidden sm:inline">Save Project</span>
                </button>
            </div>
        </header>

        <!-- Scrollable Content Area -->
        <div class="flex-1 overflow-y-auto p-4 md:p-8 relative scroll-smooth" id="mainScroll">
            <div class="max-w-6xl mx-auto pb-24 md:pb-0">

                <!-- SETUP TAB -->
                <div id="setupTab" class="tab-content animate-slide-in">
                    <div class="mb-8">
                        <h2 class="text-3xl font-display font-bold text-slate-900 tracking-tight">New Project</h2>
                        <p class="text-slate-500 mt-1">Configure your flashcard set parameters, audience demographics, and layout settings.</p>
                    </div>

                    <div class="grid lg:grid-cols-12 gap-8">
                        <!-- Left Column: Config Forms -->
                        <div class="lg:col-span-8 space-y-6">

                            <!-- Section 1: Content Strategy -->
                            <section class="bg-white rounded-2xl border border-gray-100 shadow-card p-6 md:p-8">
                                <div class="flex items-center gap-4 mb-6">
                                    <div class="w-10 h-10 rounded-full bg-indigo-50 flex items-center justify-center text-indigo-600">
                                        <span class="material-symbols-rounded">school</span>
                                    </div>
                                    <div>
                                        <h3 class="text-lg font-bold text-slate-800">Content Strategy</h3>
                                        <p class="text-xs text-slate-400">Define the core subject matter.</p>
                                    </div>
                                </div>

                                <div class="grid md:grid-cols-2 gap-6">
                                    <div class="space-y-2">
                                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Core Topic</label>
                                        <input type="text" id="mainTopic" placeholder="e.g. CPR Techniques / முதலுதவி" class="w-full p-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:bg-white focus:border-indigo-500 outline-none text-sm font-medium transition-all placeholder:text-gray-400">
                                    </div>
                                    <div class="space-y-2">
                                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Target Audience</label>
                                        <div class="relative">
                                            <select id="targetAudience" class="w-full p-3 bg-gray-50 border border-gray-200 rounded-xl appearance-none focus:ring-2 focus:ring-indigo-500 focus:bg-white outline-none text-sm font-medium transition-all text-slate-700 cursor-pointer">
                                                <option value="general">General Public (Rural)</option>
                                                <option value="children">School Children</option>
                                                <option value="medical">Medical Students</option>
                                                <option value="maternity">Mothers & Pregnant Women</option>
                                            </select>
                                            <span class="material-symbols-rounded absolute right-3 top-3 text-gray-400 pointer-events-none">expand_more</span>
                                        </div>
                                    </div>
                                </div>
                            </section>

                            <!-- Section 2: Visual Configuration -->
                            <section class="bg-white rounded-2xl border border-gray-100 shadow-card p-6 md:p-8">
                                <div class="flex items-center gap-4 mb-6">
                                    <div class="w-10 h-10 rounded-full bg-fuchsia-50 flex items-center justify-center text-fuchsia-600">
                                        <span class="material-symbols-rounded">aspect_ratio</span>
                                    </div>
                                    <div>
                                        <h3 class="text-lg font-bold text-slate-800">Visual Configuration</h3>
                                        <p class="text-xs text-slate-400">Set dimensions and grid density.</p>
                                    </div>
                                </div>

                                <div class="grid md:grid-cols-2 gap-8">
                                    <!-- Format -->
                                    <div class="space-y-4" id="sizeConfigContainer">
                                        <div class="space-y-2">
                                            <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Canvas Size</label>
                                            <div class="relative">
                                                <select id="paperSize" onchange="toggleCustomSize()" class="w-full p-3 bg-gray-50 border border-gray-200 rounded-xl appearance-none focus:ring-2 focus:ring-fuchsia-500 focus:bg-white outline-none text-sm font-medium transition-all text-slate-700 cursor-pointer">
                                                    <optgroup label="Print Standards">
                                                        <option value="a4-landscape">A4 Landscape (Standard)</option>
                                                        <option value="a4-portrait">A4 Portrait</option>
                                                        <option value="a3-landscape">A3 Large Landscape</option>
                                                    </optgroup>
                                                    <optgroup label="Digital Formats">
                                                        <option value="story">Mobile Story (9:16)</option>
                                                        <option value="sq-post">Instagram Square (1:1)</option>
                                                        <option value="yt-thumb">Presentation (16:9)</option>
                                                    </optgroup>
                                                    <option value="custom">Custom Dimensions...</option>
                                                </select>
                                                <span class="material-symbols-rounded absolute right-3 top-3 text-gray-400 pointer-events-none">expand_more</span>
                                            </div>
                                        </div>

                                        <div class="custom-dims grid grid-cols-2 gap-3 p-4 bg-gray-50 rounded-xl border border-gray-100">
                                            <div>
                                                <label class="text-[10px] font-bold text-slate-400 uppercase mb-1 block">Width (px)</label>
                                                <input type="number" id="customWidth" value="800" class="w-full p-2 border border-gray-200 rounded-lg text-sm focus:border-indigo-500 outline-none">
                                            </div>
                                            <div>
                                                <label class="text-[10px] font-bold text-slate-400 uppercase mb-1 block">Height (px)</label>
                                                <input type="number" id="customHeight" value="600" class="w-full p-2 border border-gray-200 rounded-lg text-sm focus:border-indigo-500 outline-none">
                                            </div>
                                        </div>
                                    </div>

                                    <!-- Grid & Density -->
                                    <div class="space-y-5">
                                        <div class="space-y-2">
                                            <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Grid Density (Images/Card)</label>
                                            <div class="grid grid-cols-4 gap-2">
                                                <button onclick="selectLayout(1)" class="layout-btn h-11 border rounded-lg hover:bg-gray-50 text-sm font-medium transition-all text-slate-600" data-val="1">1</button>
                                                <button onclick="selectLayout(2)" class="layout-btn h-11 border rounded-lg hover:bg-gray-50 text-sm font-medium transition-all text-slate-600" data-val="2">2</button>
                                                <button onclick="selectLayout(3)" class="layout-btn h-11 border rounded-lg hover:bg-gray-50 text-sm font-medium transition-all text-slate-600" data-val="3">3</button>
                                                <button onclick="selectLayout(6)" class="layout-btn h-11 border border-indigo-500 bg-indigo-50 text-indigo-700 rounded-lg text-sm font-bold shadow-sm ring-1 ring-indigo-200" data-val="6">6</button>
                                            </div>
                                            <input type="hidden" id="imagesPerCard" value="6">
                                        </div>

                                        <div class="space-y-2">
                                            <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider flex justify-between">
                                                <span>Total Cards</span>
                                                <span class="text-indigo-600" id="cardCountDisplay">5</span>
                                            </label>
                                            <input type="range" id="numberOfCards" min="1" max="20" value="5" oninput="document.getElementById('cardCountDisplay').textContent = this.value" class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-indigo-600">
                                        </div>
                                    </div>
                                </div>
                            </section>
                        </div>

                        <!-- Right Column: Action Card -->
                        <div class="lg:col-span-4">
                            <div class="bg-slate-900 rounded-2xl shadow-xl shadow-slate-900/10 p-8 text-white h-full flex flex-col justify-between border border-slate-800 relative overflow-hidden">
                                <!-- Background Decoration -->
                                <div class="absolute top-0 right-0 w-64 h-64 bg-indigo-600/20 rounded-full blur-3xl -mr-16 -mt-16 pointer-events-none"></div>

                                <div class="relative z-10">
                                    <div class="w-14 h-14 bg-white/10 backdrop-blur-md rounded-2xl flex items-center justify-center mb-6 border border-white/10 shadow-inner">
                                        <span class="material-symbols-rounded text-3xl text-indigo-300">auto_awesome</span>
                                    </div>
                                    <h3 class="text-2xl font-display font-bold mb-3">AI Generation</h3>
                                    <p class="text-slate-400 text-sm leading-relaxed mb-6">
                                        Utilize our advanced prompt engineering engine to generate structured educational content and photorealistic image descriptions tailored for your specific audience.
                                    </p>

                                    <div class="space-y-3">
                                        <div class="flex items-center gap-3 text-xs text-slate-400">
                                            <span class="material-symbols-rounded text-green-400 text-sm">check_circle</span>
                                            <span>Context-aware translations</span>
                                        </div>
                                        <div class="flex items-center gap-3 text-xs text-slate-400">
                                            <span class="material-symbols-rounded text-green-400 text-sm">check_circle</span>
                                            <span>Image continuity logic</span>
                                        </div>
                                        <div class="flex items-center gap-3 text-xs text-slate-400">
                                            <span class="material-symbols-rounded text-green-400 text-sm">check_circle</span>
                                            <span>Structured JSON-like output</span>
                                        </div>
                                    </div>
                                </div>

                                <button onclick="proceedToPrompts()" class="relative z-10 w-full mt-8 bg-indigo-600 hover:bg-indigo-500 text-white py-4 rounded-xl font-bold shadow-lg shadow-indigo-900/50 flex items-center justify-center gap-2 transition-all group border border-indigo-500 hover:translate-y-[-2px]">
                                    <span>Generate Prompts</span>
                                    <span class="material-symbols-rounded group-hover:translate-x-1 transition-transform">arrow_forward</span>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- PROMPTS TAB -->
                <div id="promptsTab" class="tab-content hidden animate-slide-in">
                    <div class="mb-8 flex justify-between items-end">
                        <div>
                            <h2 class="text-3xl font-display font-bold text-slate-900">AI Prompt Generator</h2>
                            <p class="text-slate-500 mt-1">Copy these structured prompts to Gemini, ChatGPT or Claude to generate your content.</p>
                        </div>
                    </div>

                    <div class="grid lg:grid-cols-2 gap-8 h-[calc(100vh-220px)] min-h-[600px]">
                        <!-- Output Column -->
                        <div class="flex flex-col gap-6 overflow-y-auto pr-2 custom-scrollbar">
                            <!-- Text Prompt -->
                            <div class="bg-white rounded-2xl border border-gray-200 shadow-soft overflow-hidden flex flex-col">
                                <div class="bg-gray-50/50 px-5 py-3 border-b border-gray-100 flex justify-between items-center backdrop-blur-sm sticky top-0 z-10">
                                    <h3 class="font-bold text-sm text-slate-700 flex items-center gap-2">
                                        <div class="p-1.5 bg-blue-100 text-blue-600 rounded-md"><span class="material-symbols-rounded text-sm">chat</span></div>
                                        Content Prompt
                                    </h3>
                                    <button onclick="copyPrompt('content')" class="text-xs font-semibold text-indigo-600 bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 px-3 py-1.5 rounded-lg transition-colors flex items-center gap-1">
                                        <span class="material-symbols-rounded text-sm">content_copy</span> Copy
                                    </button>
                                </div>
                                <div id="contentPrompt" class="p-5 font-mono text-xs text-slate-600 bg-white whitespace-pre-wrap leading-relaxed max-h-80 overflow-y-auto"></div>
                            </div>

                            <!-- Image Prompts -->
                            <div class="bg-white rounded-2xl border border-gray-200 shadow-soft overflow-hidden flex-1 flex flex-col">
                                <div class="bg-gray-50/50 px-5 py-3 border-b border-gray-100 flex justify-between items-center backdrop-blur-sm sticky top-0 z-10">
                                    <h3 class="font-bold text-sm text-slate-700 flex items-center gap-2">
                                        <div class="p-1.5 bg-green-100 text-green-600 rounded-md"><span class="material-symbols-rounded text-sm">image</span></div>
                                        Image Prompts
                                    </h3>
                                    <button onclick="copyPrompt('images')" class="text-xs font-semibold text-green-600 bg-green-50 hover:bg-green-100 border border-green-200 px-3 py-1.5 rounded-lg transition-colors flex items-center gap-1">
                                        <span class="material-symbols-rounded text-sm">content_copy</span> Copy All
                                    </button>
                                </div>
                                <div class="p-3 bg-amber-50 text-amber-800 text-xs border-b border-amber-100 flex gap-2 items-center px-5">
                                    <span class="material-symbols-rounded text-sm">lightbulb</span>
                                    <span>Optimized for Midjourney v6 and Dall-E 3.</span>
                                </div>
                                <div id="imagePrompts" class="p-5 space-y-4 overflow-y-auto flex-1"></div>
                            </div>
                        </div>

                        <!-- Input Column -->
                        <div class="bg-[#1e1e1e] rounded-2xl shadow-2xl flex flex-col overflow-hidden border border-gray-800">
                            <div class="bg-[#2d2d2d] px-4 py-3 flex items-center justify-between border-b border-[#333]">
                                <div class="flex items-center gap-2">
                                    <div class="flex gap-1.5">
                                        <div class="w-3 h-3 rounded-full bg-[#ff5f56]"></div>
                                        <div class="w-3 h-3 rounded-full bg-[#ffbd2e]"></div>
                                        <div class="w-3 h-3 rounded-full bg-[#27c93f]"></div>
                                    </div>
                                    <span class="ml-3 text-xs font-mono text-gray-400">AI_Response_Input.txt</span>
                                </div>
                                <span class="text-[10px] text-gray-500 font-mono uppercase">Read-Only: False</span>
                            </div>
                            <div class="flex-1 relative group">
                                <textarea id="generatedContent" class="w-full h-full bg-[#1e1e1e] text-gray-300 font-mono text-sm p-6 outline-none resize-none leading-relaxed selection:bg-indigo-500/30 selection:text-white" placeholder="// Paste the full AI response here...
// The system will parse the structured data automatically."></textarea>

                                <!-- Hover hint -->
                                <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 pointer-events-none opacity-0 group-hover:opacity-100 transition-opacity duration-500">
                                    <span class="material-symbols-rounded text-6xl text-white/5">content_paste</span>
                                </div>
                            </div>
                            <div class="p-5 bg-[#252526] border-t border-[#333]">
                                <button onclick="parseContent()" class="w-full bg-indigo-600 hover:bg-indigo-500 text-white py-3.5 rounded-lg font-bold shadow-lg shadow-indigo-900/20 transition-all active:scale-[0.99] flex justify-center items-center gap-2 group">
                                    <span class="material-symbols-rounded group-hover:text-yellow-300 transition-colors">bolt</span>
                                    Parse Content & Launch Editor
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- EDITOR TAB -->
                <div id="editorTab" class="tab-content hidden animate-slide-in">
                    <!-- Workspace Toolbar -->
                    <div class="sticky top-0 z-30 bg-gray-50/95 backdrop-blur-md py-3 mb-6 border-b border-gray-200 -mx-4 px-4 md:-mx-8 md:px-8 flex justify-between items-center shadow-sm">
                        <div class="flex items-center gap-6">
                            <h2 class="text-lg font-display font-bold text-slate-800 flex items-center gap-2">
                                <span class="material-symbols-rounded text-indigo-500">draw</span>
                                Workspace
                            </h2>
                            <div class="h-6 w-px bg-gray-300"></div>

                            <!-- Voice Controls -->
                            <div class="flex items-center gap-3 bg-white px-3 py-1.5 rounded-full border border-gray-200 shadow-sm">
                                <span class="material-symbols-rounded text-slate-400 text-sm">speed</span>
                                <input type="range" id="speechRate" min="0.5" max="1.2" step="0.1" value="0.85" class="w-24 h-1.5 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-indigo-600">
                            </div>
                        </div>

                        <div class="flex gap-3">
                            <button onclick="exportAllPNG()" class="flex items-center gap-2 text-xs px-4 py-2 rounded-lg border border-gray-300 bg-white text-slate-700 font-semibold hover:bg-gray-50 hover:border-gray-400 transition-all shadow-sm">
                                <span class="material-symbols-rounded text-sm">image</span>
                                Download All PNG
                            </button>
                            <button onclick="exportAllPDF()" class="flex items-center gap-2 text-xs px-4 py-2 rounded-lg bg-indigo-600 text-white font-bold hover:bg-indigo-700 hover:shadow-md transition-all shadow-sm">
                                <span class="material-symbols-rounded text-sm">picture_as_pdf</span>
                                Export PDF
                            </button>
                        </div>
                    </div>

                    <div id="cardsEditor" class="space-y-16 pb-24">
                        <!-- Cards Injected Here -->
                        <!-- Empty State -->
                        <div class="flex flex-col items-center justify-center h-96 text-center border-2 border-dashed border-gray-300 rounded-3xl">
                            <div class="w-16 h-16 bg-gray-100 rounded-full flex items-center justify-center mb-4">
                                <span class="material-symbols-rounded text-3xl text-gray-400">post_add</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-600">Canvas is Empty</h3>
                            <p class="text-slate-400 text-sm mt-1 mb-6">Generate content from the AI tab to start editing.</p>
                            <button onclick="switchTab('prompts')" class="text-indigo-600 font-bold text-sm hover:underline">Go to Generator</button>
                        </div>
                    </div>
                </div>

                <!-- HISTORY TAB -->
                <div id="historyTab" class="tab-content hidden animate-slide-in">
                    <div class="mb-8">
                        <h2 class="text-3xl font-display font-bold text-slate-900">Project Library</h2>
                        <p class="text-slate-500 mt-1">Access your locally saved flashcard sets and drafts.</p>
                    </div>

                    <div class="bg-white rounded-2xl border border-gray-200 shadow-card overflow-hidden">
                        <div class="px-6 py-4 border-b border-gray-100 bg-gray-50 flex items-center text-xs font-bold text-slate-500 uppercase tracking-wider">
                            <div class="flex-1">Project Name</div>
                            <div class="w-32 text-center">Cards</div>
                            <div class="w-40 text-right">Last Modified</div>
                            <div class="w-24"></div>
                        </div>
                        <div id="historyList" class="divide-y divide-gray-100">
                            <!-- Items Injected via JS -->
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <!-- Mobile Bottom Navigation -->
    <nav class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-gray-200 flex justify-around py-2 z-50 shadow-[0_-4px_20px_rgba(0,0,0,0.05)] pb-safe">
        <button onclick="switchTab('setup')" class="nav-item-mobile active flex flex-col items-center gap-1 text-gray-400 w-full p-2 transition-colors" data-tab="setup">
            <span class="material-symbols-rounded text-2xl">tune</span>
            <span class="text-[10px] font-medium">Setup</span>
        </button>
        <button onclick="switchTab('prompts')" class="nav-item-mobile flex flex-col items-center gap-1 text-gray-400 w-full p-2 transition-colors" data-tab="prompts">
            <span class="material-symbols-rounded text-2xl">neurology</span>
            <span class="text-[10px] font-medium">AI</span>
        </button>
        <button onclick="switchTab('editor')" class="nav-item-mobile flex flex-col items-center gap-1 text-gray-400 w-full p-2 transition-colors" data-tab="editor">
            <span class="material-symbols-rounded text-2xl">design_services</span>
            <span class="text-[10px] font-medium">Editor</span>
        </button>
        <button onclick="switchTab('history')" class="nav-item-mobile flex flex-col items-center gap-1 text-gray-400 w-full p-2 transition-colors" data-tab="history">
            <span class="material-symbols-rounded text-2xl">inventory_2</span>
            <span class="text-[10px] font-medium">Lib</span>
        </button>
    </nav>

    <!-- Fullscreen Container -->
    <div id="fullscreenContainer"></div>

    <!-- JS Logic (Strictly Preserved) -->
    <script>
        // Configuration & State
        let config = {
            paperSize: 'a4-landscape',
            width: 1123,
            height: 794,
            imagesPerCard: 6,
            numberOfCards: 5,
            mainTopic: '',
            targetAudience: 'general'
        };

        const sizeMap = {
            'a4-landscape': { w: 1123, h: 794 },
            'a4-portrait': { w: 794, h: 1123 },
            'a3-landscape': { w: 1587, h: 1123 },
            'story': { w: 1080, h: 1920 },
            'sq-post': { w: 1080, h: 1080 },
            'yt-thumb': { w: 1280, h: 720 }
        };

        let currentCards = [];
        let globalLanguage = 'tamil';
        let currentPresentationIndex = 0;
        let audioEnabled = true;
        let voices = [];

        // Initialization
        document.addEventListener('DOMContentLoaded', () => {
            loadHistory();
            window.speechSynthesis.onvoiceschanged = () => {
                voices = window.speechSynthesis.getVoices();
            };

            // Set initial button states
            updateLanguageButtons();
            selectLayout(6); // Default styling
        });

        function selectLayout(num) {
            document.getElementById('imagesPerCard').value = num;
            document.querySelectorAll('.layout-btn').forEach(btn => {
                const val = parseInt(btn.dataset.val);
                if(val === num) {
                    btn.className = "layout-btn h-11 border border-indigo-500 bg-indigo-50 text-indigo-700 rounded-lg text-sm font-bold shadow-sm ring-1 ring-indigo-200 transition-all";
                } else {
                    btn.className = "layout-btn h-11 border border-gray-200 text-slate-600 rounded-lg hover:bg-gray-50 text-sm font-medium transition-all";
                }
            });
        }

        function switchTab(tabName) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(tab => tab.classList.add('hidden'));
            // Show selected
            document.getElementById(tabName + 'Tab').classList.remove('hidden');

            // Update Desktop Nav
            document.querySelectorAll('.nav-link').forEach(btn => {
                btn.classList.remove('active');
                if (btn.dataset.tab === tabName) btn.classList.add('active');
            });

            // Update Mobile Nav
            document.querySelectorAll('.nav-item-mobile').forEach(btn => {
                btn.classList.remove('text-indigo-600', 'active');
                btn.classList.add('text-gray-400');
                if (btn.dataset.tab === tabName) {
                    btn.classList.remove('text-gray-400');
                    btn.classList.add('text-indigo-600', 'active');
                }
            });

            // Update Header Title
            const titles = {
                'setup': 'Project Configuration',
                'prompts': 'AI Generator Console',
                'editor': 'Visual Workspace',
                'history': 'Asset Library'
            };
            document.getElementById('headerTitle').textContent = titles[tabName];

            document.getElementById('mainScroll').scrollTo({ top: 0, behavior: 'smooth' });
        }

        function toggleCustomSize() {
            const val = document.getElementById('paperSize').value;
            const container = document.getElementById('sizeConfigContainer');
            if (val === 'custom') container.classList.add('show-custom');
            else container.classList.remove('show-custom');
        }

        // --- Prompt Generation Logic ---
        function proceedToPrompts() {
            const topic = document.getElementById('mainTopic').value;
            if (!topic.trim()) {
                showToast('Please enter a main topic', 'error');
                return;
            }

            const sizeVal = document.getElementById('paperSize').value;
            let w, h;
            if (sizeVal === 'custom') {
                w = parseInt(document.getElementById('customWidth').value);
                h = parseInt(document.getElementById('customHeight').value);
            } else {
                w = sizeMap[sizeVal].w;
                h = sizeMap[sizeVal].h;
            }

            config = {
                paperSize: sizeVal,
                width: w,
                height: h,
                imagesPerCard: parseInt(document.getElementById('imagesPerCard').value),
                numberOfCards: parseInt(document.getElementById('numberOfCards').value),
                mainTopic: topic,
                targetAudience: document.getElementById('targetAudience').value
            };

            generatePrompts();
            switchTab('prompts');
        }

        function generatePrompts() {
            const isPortrait = config.height > config.width;

            const contentPrompt = `Role: Expert Health Educator.
Topic: ${config.mainTopic}
Audience: ${config.targetAudience} (Indian Context)
Format: ${config.numberOfCards} Cards, ${config.imagesPerCard} Images/Card.

Generate structured content.
STRICT RULES:
1. Subtitles must be 1-2 words MAX in native script.
2. Descriptions must be clear, educational, and simple.
3. No English mixed in Tamil/Hindi fields.

FORMAT:
CARD [N]:
MAIN_TITLE_TAMIL: ...
MAIN_TITLE_HINDI: ...
MAIN_TITLE_ENGLISH: ...
${Array(config.imagesPerCard).fill(0).map((_, i) => `
IMAGE_${i + 1}_SUBTITLE_TAMIL: ...
IMAGE_${i + 1}_SUBTITLE_HINDI: ...
IMAGE_${i + 1}_SUBTITLE_ENGLISH: ...
IMAGE_${i + 1}_DESC_TAMIL: ...
IMAGE_${i + 1}_DESC_HINDI: ...
IMAGE_${i + 1}_DESC_ENGLISH: ...`).join('')}`;

            document.getElementById('contentPrompt').textContent = contentPrompt;
            generateImagePrompts();
        }

        function generateImagePrompts() {
            const container = document.getElementById('imagePrompts');
            container.innerHTML = '';
            const isPortrait = config.height > config.width;
            const orientation = isPortrait ? 'Vertical 9:16' : 'Horizontal 4:3';

            const stylePrompt = "Photorealistic, 8k, highly detailed, cinematic lighting, medical accuracy. OR Vibrant 3D medical illustration, clean background. STRICTLY NO TEXT IN IMAGE. Visual continuity from previous image.";

            for (let cardNum = 1; cardNum <= config.numberOfCards; cardNum++) {
                const cardDiv = document.createElement('div');
                cardDiv.className = 'bg-gray-50 p-4 rounded-xl border border-gray-200 text-xs transition-colors hover:border-indigo-200 hover:bg-white';
                cardDiv.innerHTML = `
                    <div class="flex items-center justify-between mb-3 border-b border-gray-200 pb-2">
                        <span class="font-bold text-indigo-700">Card ${cardNum}</span>
                        <button onclick="copyCardImagePrompts(this)" class="text-[10px] uppercase font-bold text-indigo-600 bg-indigo-50 px-2 py-1 rounded hover:bg-indigo-100 transition">Copy Block</button>
                    </div>
                    <div class="space-y-3 prompt-list">
                        ${Array(config.imagesPerCard).fill(0).map((_, i) => `
                            <div class="flex gap-2">
                                <span class="font-bold text-slate-400 shrink-0">Img ${i + 1}:</span>
                                <span class="text-slate-600 font-mono select-all leading-relaxed bg-white p-1 rounded border border-gray-100 w-full">${stylePrompt} Subject: ${config.mainTopic}, Scene ${cardNum}-${i+1}: showing [ACTION/STEP ${i+1}], ${config.targetAudience} setting, ${orientation}.</span>
                            </div>
                        `).join('')}
                    </div>
                `;
                container.appendChild(cardDiv);
            }
        }

        // --- Parsing & Card Creation ---
        function parseContent() {
            const content = document.getElementById('generatedContent').value;
            if (!content.trim()) return showToast('Please paste content first', 'error');

            const cards = [];
            const cardBlocks = content.split(/CARD \d+:/i).filter(block => block.trim());

            cardBlocks.forEach((block, index) => {
                const card = {
                    id: `card-${index}`,
                    type: 'content',
                    layout: getLayoutString(config.imagesPerCard),
                    mainTitle: {
                        tamil: extractValue(block, 'MAIN_TITLE_TAMIL'),
                        hindi: extractValue(block, 'MAIN_TITLE_HINDI'),
                        english: extractValue(block, 'MAIN_TITLE_ENGLISH')
                    },
                    images: []
                };

                for (let i = 1; i <= config.imagesPerCard; i++) {
                    card.images.push({
                        subtitle: {
                            tamil: extractValue(block, `IMAGE_${i}_SUBTITLE_TAMIL`),
                            hindi: extractValue(block, `IMAGE_${i}_SUBTITLE_HINDI`),
                            english: extractValue(block, `IMAGE_${i}_SUBTITLE_ENGLISH`)
                        },
                        description: {
                            tamil: extractValue(block, `IMAGE_${i}_DESC_TAMIL`),
                            hindi: extractValue(block, `IMAGE_${i}_DESC_HINDI`),
                            english: extractValue(block, `IMAGE_${i}_DESC_ENGLISH`)
                        },
                        src: generatePlaceholder(i),
                        transform: { scale: 1, rotation: 0, position: { x: 0, y: 0 }, flip: false }
                    });
                }
                cards.push(card);
            });

            currentCards = cards;
            currentCards.unshift({ id: 'welcome', type: 'welcome', title: { tamil: 'வணக்கம்', hindi: 'नमस्ते', english: 'Welcome' } });
            currentCards.push({ id: 'thankyou', type: 'thankyou', title: { tamil: 'நன்றி', hindi: 'धन्यवाद', english: 'Thank You' } });

            renderCards();
            switchTab('editor');
            showToast(`Created ${currentCards.length} cards successfully`, 'success');
        }

        function getLayoutString(num) {
            if (num === 1) return '1-up';
            if (num === 2) return '2-up';
            if (num === 3) return '3-up';
            return '6-up';
        }

        function extractValue(text, key) {
            const match = text.match(new RegExp(`${key}:\\s*(.+?)(?=\\s*(?:\\n\\s*[A-Z]|IMAGE_|MAIN_|CARD)|$)`, 'is'));
            return match ? match[1].trim() : '';
        }

        function generatePlaceholder(num) {
            const hue = (num * 60) % 360;
            return `data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' width='400' height='300'><rect width='100%' height='100%' fill='hsl(${hue}, 70%, 96%)'/><text x='50%' y='50%' dominant-baseline='middle' text-anchor='middle' font-family='sans-serif' font-size='24' fill='hsl(${hue}, 60%, 50%)' font-weight='bold'>Image ${num}</text></svg>`;
        }

        // --- Editor & Rendering ---
        function setGlobalLanguage(lang) {
            globalLanguage = lang;
            updateLanguageButtons();
            renderCards();
        }

        function updateLanguageButtons() {
            document.querySelectorAll('.lang-btn').forEach(btn => {
                if (btn.dataset.lang === globalLanguage) {
                    btn.className = "lang-btn px-3 py-1.5 rounded-md text-xs font-bold transition bg-white text-indigo-700 shadow-sm ring-1 ring-indigo-100";
                } else {
                    btn.className = "lang-btn px-3 py-1.5 rounded-md text-xs font-medium text-gray-500 hover:text-gray-900 transition";
                }
            });
        }

        function renderCards() {
            const container = document.getElementById('cardsEditor');
            container.innerHTML = '';
            currentCards.forEach((card, index) => {
                container.appendChild(createCardElement(card, index));
            });
        }

        function createCardElement(card, index) {
            const wrapper = document.createElement('div');
            wrapper.className = 'flex flex-col gap-5 max-w-5xl mx-auto';

            // Toolbar
            const toolbar = `
                <div class="flex items-center justify-between px-1 bg-white p-3 rounded-xl border border-gray-200 shadow-sm">
                    <div class="flex items-center gap-3">
                        <span class="w-8 h-8 rounded-lg bg-slate-900 text-white flex items-center justify-center text-xs font-bold">${index + 1}</span>
                        <div class="flex flex-col">
                            <span class="text-sm font-bold text-slate-800">Card Preview</span>
                            <span class="text-[10px] text-slate-400 uppercase tracking-wide">${card.type === 'content' ? card.layout : card.type}</span>
                        </div>
                    </div>
                    <div class="flex gap-2">
                         ${card.type === 'content' ? `
                        <select onchange="changeCardLayout(${index}, this.value)" class="text-xs p-2 bg-gray-50 border border-gray-200 rounded-lg outline-none text-slate-600 focus:ring-1 focus:ring-indigo-500 font-medium">
                            <option value="1-up" ${card.layout === '1-up' ? 'selected' : ''}>1 Image</option>
                            <option value="2-up" ${card.layout === '2-up' ? 'selected' : ''}>2 Images</option>
                            <option value="3-up" ${card.layout === '3-up' ? 'selected' : ''}>3 Images</option>
                            <option value="6-up" ${card.layout === '6-up' ? 'selected' : ''}>6 Images</option>
                        </select>` : ''}
                        <button onclick="downloadCardImage(${index})" class="text-slate-500 hover:text-indigo-600 p-2 bg-gray-50 border border-gray-200 rounded-lg hover:bg-indigo-50 transition flex items-center gap-2" title="Download PNG">
                            <span class="material-symbols-rounded text-sm">download</span>
                            <span class="text-xs font-bold hidden sm:inline">PNG</span>
                        </button>
                    </div>
                </div>`;

            // Card DOM
            const cardW = config.width;
            const cardH = config.height;
            const aspectRatio = cardW / cardH;

            let innerHTML = '';
            const title = card.type === 'content' ? (card.mainTitle[globalLanguage] || card.mainTitle.english) : (card.title[globalLanguage] || card.title.english);
            const langClass = globalLanguage === 'tamil' ? 'tamil-text' : globalLanguage === 'hindi' ? 'hindi-text' : '';

            if (card.type !== 'content') {
                innerHTML = `
                    <div class="h-full flex items-center justify-center bg-white border-[16px] border-white m-0 rounded-none shadow-inner relative overflow-hidden">
                        <div class="absolute inset-0 bg-gradient-to-br from-indigo-50/50 to-purple-50/50 z-0"></div>
                        <h2 contenteditable class="relative z-10 text-6xl md:text-8xl font-bold text-slate-800 ${langClass} text-center outline-none tracking-tight">${title}</h2>
                    </div>`;
            } else {
                const layoutClasses = {
                    '1-up': 'grid-cols-1 grid-rows-1',
                    '2-up': 'grid-cols-2 grid-rows-1',
                    '3-up': 'grid-cols-3 grid-rows-1',
                    '6-up': 'grid-cols-3 grid-rows-2'
                };
                const count = parseInt(card.layout.split('-')[0]);
                const gridClass = layoutClasses[card.layout];

                innerHTML = `
                    <div class="flex flex-col h-full p-3 bg-white">
                        <div class="shrink-0 mb-3 px-6 py-3 bg-white rounded-xl shadow-sm border border-slate-100 text-center relative z-10">
                            <h2 contenteditable class="text-3xl md:text-4xl font-bold text-slate-800 outline-none ${langClass}">${title}</h2>
                        </div>
                        <div class="flex-1 min-h-0 grid gap-3 ${gridClass}">
                            ${card.images.slice(0, count).map((img, imgIdx) => createGridItem(img, index, imgIdx)).join('')}
                        </div>
                    </div>`;
            }

            const cardHtml = `
                <div class="bg-gray-100/50 p-6 md:p-10 rounded-2xl border border-gray-200/50 overflow-x-auto shadow-inner">
                    <div class="flashcard-wrapper mx-auto drop-shadow-2xl">
                        <div class="flashcard-container" data-card-index="${index}" style="aspect-ratio: ${aspectRatio}; width: ${Math.min(800, cardW)}px; max-width: 100%;">
                            ${innerHTML}
                        </div>
                    </div>
                </div>
                ${card.type === 'content' ? createEducatorPanel(card, index) : ''}
            `;

            wrapper.innerHTML = toolbar + cardHtml;

            setTimeout(() => {
                if (card.type === 'content') setupCardInteractions(wrapper, index);
            }, 0);

            return wrapper;
        }

        function createGridItem(img, cardIndex, imgIndex) {
            const t = img.transform;
            const style = `transform: translate(${t.position.x}px, ${t.position.y}px) rotate(${t.rotation}deg) scaleX(${t.flip ? -1 : 1}) scale(${t.scale})`;
            const subtitle = img.subtitle[globalLanguage] || img.subtitle.english;
            const langClass = globalLanguage === 'tamil' ? 'tamil-text' : globalLanguage === 'hindi' ? 'hindi-text' : '';

            return `
                <div class="grid-item">
                    <div class="image-container image-slot group shadow-inner" data-card="${cardIndex}" data-image="${imgIndex}">
                        <img src="${img.src}" class="w-full h-full object-cover pointer-events-none" style="${style}" />

                        <div class="image-tools absolute inset-0 bg-slate-900/40 flex flex-col items-center justify-center gap-3">
                            <div class="flex gap-2 p-1.5 bg-white/20 backdrop-blur-md rounded-full border border-white/20">
                                <button onclick="rotateImage(${cardIndex}, ${imgIndex}, -90)" class="bg-white p-2 rounded-full hover:bg-gray-50 text-slate-800 shadow-lg hover:scale-105 transition"><span class="material-symbols-rounded text-xs">rotate_left</span></button>
                                <button onclick="rotateImage(${cardIndex}, ${imgIndex}, 90)" class="bg-white p-2 rounded-full hover:bg-gray-50 text-slate-800 shadow-lg hover:scale-105 transition"><span class="material-symbols-rounded text-xs">rotate_right</span></button>
                                <button onclick="zoomImage(${cardIndex}, ${imgIndex}, 0.1)" class="bg-white p-2 rounded-full hover:bg-gray-50 text-slate-800 shadow-lg hover:scale-105 transition"><span class="material-symbols-rounded text-xs">zoom_in</span></button>
                            </div>
                            <button onclick="document.getElementById('file-${cardIndex}-${imgIndex}').click()" class="bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2 rounded-full text-[10px] font-bold shadow-xl uppercase tracking-wider transform hover:scale-105 transition border border-white/20">Replace Image</button>
                        </div>
                        <input type="file" id="file-${cardIndex}-${imgIndex}" class="hidden" accept="image/*" onchange="handleImageUpload(event, ${cardIndex}, ${imgIndex})" />
                    </div>

                    <div class="subtitle-container">
                        <p contenteditable class="subtitle-text ${langClass} outline-none w-full">${subtitle}</p>
                    </div>
                </div>
            `;
        }

        function changeCardLayout(index, newLayout) {
            currentCards[index].layout = newLayout;
            renderCards();
        }

        function rotateImage(c, i, d) { updateImgState(c, i, s => s.rotation = (s.rotation + d) % 360); }
        function zoomImage(c, i, z) { updateImgState(c, i, s => s.scale = Math.max(0.5, Math.min(5, s.scale + z))); }

        function updateImgState(cIdx, iIdx, fn) {
            const t = currentCards[cIdx].images[iIdx].transform;
            fn(t);
            const img = document.querySelector(`.image-slot[data-card="${cIdx}"][data-image="${iIdx}"] img`);
            if(img) img.style.transform = `translate(${t.position.x}px, ${t.position.y}px) rotate(${t.rotation}deg) scaleX(${t.flip ? -1 : 1}) scale(${t.scale})`;
        }

        function handleImageUpload(e, c, i) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = (evt) => {
                    currentCards[c].images[i].src = evt.target.result;
                    renderCards();
                };
                reader.readAsDataURL(file);
            }
        }

        function setupCardInteractions(wrapper, cardIndex) {
            renderEducatorContent(cardIndex, 0);

            wrapper.querySelectorAll('.image-slot').forEach(slot => {
                let isDragging = false, startX, startY, initialX, initialY;
                const imgIndex = parseInt(slot.dataset.image);

                const start = (x, y) => {
                    isDragging = true;
                    startX = x; startY = y;
                    const t = currentCards[cardIndex].images[imgIndex].transform;
                    initialX = t.position.x; initialY = t.position.y;
                };

                const move = (x, y) => {
                    if (!isDragging) return;
                    const t = currentCards[cardIndex].images[imgIndex].transform;
                    t.position.x = initialX + (x - startX);
                    t.position.y = initialY + (y - startY);
                    updateImgState(cardIndex, imgIndex, ()=>{});
                };

                slot.addEventListener('mousedown', e => { if(!e.target.closest('button')) { e.preventDefault(); start(e.clientX, e.clientY); } });
                window.addEventListener('mousemove', e => move(e.clientX, e.clientY));
                window.addEventListener('mouseup', () => isDragging = false);

                slot.addEventListener('touchstart', e => { if(!e.target.closest('button')) { start(e.touches[0].clientX, e.touches[0].clientY); } }, {passive: false});
                window.addEventListener('touchmove', e => { if(isDragging) { e.preventDefault(); move(e.touches[0].clientX, e.touches[0].clientY); } }, {passive: false});
                window.addEventListener('touchend', () => isDragging = false);
            });
        }

        // --- Educator Panel ---
        function createEducatorPanel(card, idx) {
            const count = parseInt(card.layout.split('-')[0]);
            return `
                <div class="bg-white border border-gray-200 rounded-xl p-6 shadow-card hover:shadow-lg transition-shadow">
                    <div class="flex justify-between items-center mb-4">
                        <div class="flex items-center gap-3">
                            <div class="p-2 bg-indigo-50 text-indigo-600 rounded-lg">
                                <span class="material-symbols-rounded">record_voice_over</span>
                            </div>
                            <div>
                                <h4 class="font-bold text-slate-800 text-sm">Educator Notes</h4>
                                <p class="text-[10px] text-slate-400">Context for the presenter</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-1 bg-gray-50 rounded-lg p-1 border border-gray-100">
                            <button onclick="prevEducatorImage(${idx})" class="p-1 hover:bg-white hover:shadow-sm rounded transition text-slate-500"><span class="material-symbols-rounded text-sm">chevron_left</span></button>
                            <span id="edu-counter-${idx}" class="text-xs font-mono font-bold w-12 text-center text-slate-600">1/${count}</span>
                            <button onclick="nextEducatorImage(${idx})" class="p-1 hover:bg-white hover:shadow-sm rounded transition text-slate-500"><span class="material-symbols-rounded text-sm">chevron_right</span></button>
                        </div>
                    </div>
                    <div id="edu-content-${idx}" class="relative bg-gray-50/50 p-5 rounded-lg border border-gray-100 min-h-[100px] flex items-center"></div>
                </div>`;
        }

        window.educatorIndices = {};

        function renderEducatorContent(cIdx, iIdx) {
            const card = currentCards[cIdx];
            if (!card.images[iIdx]) return;

            const desc = card.images[iIdx].description[globalLanguage] || card.images[iIdx].description.english;
            const langClass = globalLanguage === 'tamil' ? 'tamil-text' : globalLanguage === 'hindi' ? 'hindi-text' : '';

            const counter = document.getElementById(`edu-counter-${cIdx}`);
            if(counter) counter.textContent = `${iIdx+1}/${parseInt(card.layout.split('-')[0])}`;

            const container = document.getElementById(`edu-content-${cIdx}`);
            if(container) {
                container.innerHTML = `
                    <p class="${langClass} text-slate-600 text-sm pr-10 leading-relaxed font-medium">${desc}</p>
                    <button onclick="speak('${desc.replace(/'/g, "\\'")}')" class="absolute top-4 right-4 text-slate-400 hover:text-indigo-600 p-2 rounded-full bg-white shadow-sm border border-gray-100 hover:shadow-md transition">
                        <span class="material-symbols-rounded text-[20px]">volume_up</span>
                    </button>
                `;
            }
            window.educatorIndices[cIdx] = iIdx;
        }

        function nextEducatorImage(cIdx) {
            const max = parseInt(currentCards[cIdx].layout.split('-')[0]);
            let curr = window.educatorIndices[cIdx] || 0;
            renderEducatorContent(cIdx, (curr + 1) % max);
        }

        function prevEducatorImage(cIdx) {
            const max = parseInt(currentCards[cIdx].layout.split('-')[0]);
            let curr = window.educatorIndices[cIdx] || 0;
            renderEducatorContent(cIdx, (curr - 1 + max) % max);
        }

        function speak(text) {
            window.speechSynthesis.cancel();
            const u = new SpeechSynthesisUtterance(text);
            const rate = parseFloat(document.getElementById('speechRate').value);
            u.rate = rate;
            u.pitch = 1;

            let langCode = 'en-US';
            if (globalLanguage === 'tamil') langCode = 'ta-IN';
            if (globalLanguage === 'hindi') langCode = 'hi-IN';
            u.lang = langCode;

            const preferredVoice = voices.find(v => v.lang === langCode && (v.name.includes('Google') || v.name.includes('Microsoft')));
            if (preferredVoice) u.voice = preferredVoice;

            window.speechSynthesis.speak(u);
        }

        // --- Export Logic ---
        function downloadCardImage(index) {
            const el = document.querySelector(`[data-card-index="${index}"]`);
            const originalWidth = el.style.width;

            showToast('Rendering high-resolution asset...', 'info');

            el.style.width = `${config.width}px`;
            el.style.transform = 'none';

            html2canvas(el, {
                scale: 2,
                useCORS: true,
                backgroundColor: '#ffffff',
                logging: false
            }).then(canvas => {
                const link = document.createElement('a');
                link.download = `EduFlash-${config.mainTopic.replace(/\s+/g, '_')}-Card${index+1}.png`;
                link.href = canvas.toDataURL('image/png');
                link.click();

                el.style.width = originalWidth;
                showToast('Asset downloaded successfully', 'success');
            }).catch(err => {
                console.error(err);
                el.style.width = originalWidth;
                showToast('Download failed. Check console.', 'error');
            });
        }

        function exportAllPNG() {
            let i = 0;
            function next() {
                if (i >= currentCards.length) return;
                downloadCardImage(i);
                i++;
                setTimeout(next, 1000);
            }
            next();
        }

        function exportAllPDF() {
            showToast('Initializing PDF Renderer...', 'info');
            setTimeout(() => showToast('PDF Export queued (Demo Mode)', 'success'), 1000);
        }

        // --- Utilities ---
        function copyPrompt(type) {
            let text = "";
            if (type === 'content') {
                text = document.getElementById('contentPrompt').textContent;
            } else {
                const prompts = document.querySelectorAll('.prompt-list span.select-all');
                prompts.forEach(p => text += p.textContent + "\n\n");
            }
            copyToClipboard(text);
        }

        function copyCardImagePrompts(btn) {
            let text = "";
            const parent = btn.closest('div').parentElement;
            parent.querySelectorAll('span.select-all').forEach(p => text += p.textContent + "\n\n");
            copyToClipboard(text);
        }

        function copyToClipboard(text) {
            navigator.clipboard.writeText(text).then(() => {
                showToast('Content copied to clipboard', 'success');
            }).catch(() => {
                const ta = document.createElement('textarea');
                ta.value = text;
                document.body.appendChild(ta);
                ta.select();
                document.execCommand('copy');
                document.body.removeChild(ta);
                showToast('Content copied to clipboard', 'success');
            });
        }

        function showToast(msg, type) {
            const div = document.createElement('div');
            const bg = type === 'error' ? 'bg-red-50 text-red-600 border border-red-200' : 'bg-slate-900 text-white border border-slate-700';
            const icon = type === 'error' ? 'error' : 'check_circle';
            div.className = `fixed bottom-24 md:bottom-10 right-1/2 md:right-10 translate-x-1/2 md:translate-x-0 px-6 py-4 rounded-xl shadow-2xl z-[100] ${bg} text-sm font-semibold flex items-center gap-3 animate-slide-in min-w-[300px]`;
            div.innerHTML = `<span class="material-symbols-rounded text-xl">${icon}</span> ${msg}`;
            document.body.appendChild(div);
            setTimeout(() => {
                div.style.opacity = '0';
                div.style.transform = 'translateY(10px)';
                setTimeout(() => div.remove(), 300);
            }, 3000);
        }

        // History Logic
        function saveToHistory() {
            const h = JSON.parse(localStorage.getItem('flashcardHistory') || '[]');
            h.unshift({ id: Date.now(), date: new Date().toISOString(), config, cards: currentCards });
            localStorage.setItem('flashcardHistory', JSON.stringify(h.slice(0, 10)));
            loadHistory();
            showToast('Project saved to local library', 'success');
        }

        function loadHistory() {
            const h = JSON.parse(localStorage.getItem('flashcardHistory') || '[]');
            const container = document.getElementById('historyList');
            if (h.length === 0) {
                container.innerHTML = '<div class="p-12 text-center text-slate-400 flex flex-col items-center"><span class="material-symbols-rounded text-4xl mb-2 opacity-50">inventory_2</span><span>No saved projects found in local storage.</span></div>';
                return;
            }
            container.innerHTML = h.map(p => `
                <div class="px-6 py-4 hover:bg-indigo-50/30 flex items-center justify-between group transition-colors">
                    <div class="flex-1 min-w-0 pr-4">
                        <h4 class="font-bold text-slate-800 text-sm truncate">${p.config.mainTopic || 'Untitled Project'}</h4>
                        <div class="flex items-center gap-2 mt-1">
                            <span class="text-[10px] px-2 py-0.5 rounded bg-white border border-gray-200 text-slate-500 font-mono">${new Date(p.date).toLocaleDateString()}</span>
                            <span class="text-[10px] text-slate-400">• ${p.cards.length} Cards</span>
                            <span class="text-[10px] text-slate-400 hidden sm:inline">• ${p.config.targetAudience}</span>
                        </div>
                    </div>
                    <div class="w-32 text-center text-xs font-bold text-slate-600">${p.cards.length}</div>
                    <div class="w-40 text-right text-xs text-slate-400 font-mono">${new Date(p.date).toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}</div>
                    <div class="w-24 text-right">
                         <button onclick="loadProject(${p.id})" class="opacity-0 group-hover:opacity-100 text-indigo-600 font-bold text-xs px-3 py-1.5 rounded-lg bg-indigo-50 hover:bg-indigo-100 transition-all">
                            Open
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function loadProject(id) {
            const h = JSON.parse(localStorage.getItem('flashcardHistory'));
            const p = h.find(x => x.id === id);
            if (p) {
                config = p.config;
                currentCards = p.cards;
                document.getElementById('mainTopic').value = config.mainTopic;
                renderCards();
                switchTab('editor');
                showToast('Project loaded successfully', 'success');
            }
        }

        // Presentation Logic
        function startPresentation() {
             if (currentCards.length === 0) return showToast('No cards available to present', 'error');
            currentPresentationIndex = 0;
            renderPresentationMode();
        }

        function renderPresentationMode() {
            const container = document.getElementById('fullscreenContainer');
            const card = currentCards[currentPresentationIndex];
            const title = card.type === 'content' ? (card.mainTitle[globalLanguage] || card.mainTitle.english) : (card.title[globalLanguage] || card.title.english);

            container.innerHTML = `
                <div class="fullscreen-mode flex items-center justify-center p-4">
                    <div class="bg-white rounded-3xl p-8 md:p-12 max-w-7xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative animate-slide-in">
                        <button onclick="document.getElementById('fullscreenContainer').innerHTML=''" class="absolute top-6 right-6 p-2 rounded-full bg-gray-100 hover:bg-red-50 text-gray-500 hover:text-red-500 transition shadow-sm z-50">
                            <span class="material-symbols-rounded">close</span>
                        </button>

                        <h1 class="text-4xl md:text-6xl font-display font-bold text-center mb-12 text-slate-900 ${globalLanguage === 'tamil' ? 'tamil-text' : ''} leading-tight">${title}</h1>
                        ${card.type === 'content' ? `
                            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 md:gap-12">
                                ${card.images.map(img => `
                                    <div class="bg-white rounded-2xl overflow-hidden border border-gray-100 shadow-lg hover:shadow-xl transition-shadow group">
                                        <div class="h-64 bg-gray-50 flex items-center justify-center overflow-hidden relative">
                                            <img src="${img.src}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700">
                                            <div class="absolute inset-0 ring-1 ring-inset ring-black/5 rounded-t-2xl"></div>
                                        </div>
                                        <div class="p-6 text-center">
                                            <p class="font-bold text-2xl text-slate-800 ${globalLanguage === 'tamil' ? 'tamil-text' : ''}">${img.subtitle[globalLanguage] || img.subtitle.english}</p>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        ` : ''}
                    </div>

                    <div class="fixed bottom-8 bg-slate-900/90 text-white backdrop-blur-md px-6 py-3 rounded-full flex items-center gap-8 shadow-2xl border border-white/10 z-50">
                        <button onclick="changeSlide(-1)" class="p-3 hover:bg-white/10 rounded-full transition active:scale-95"><span class="material-symbols-rounded">arrow_back</span></button>
                        <span class="font-mono font-bold text-lg tracking-widest text-indigo-300">${currentPresentationIndex+1} / ${currentCards.length}</span>
                        <button onclick="changeSlide(1)" class="p-3 hover:bg-white/10 rounded-full transition active:scale-95"><span class="material-symbols-rounded">arrow_forward</span></button>
                    </div>
                </div>
            `;
        }

        function changeSlide(dir) {
            const next = currentPresentationIndex + dir;
            if(next >= 0 && next < currentCards.length) {
                currentPresentationIndex = next;
                renderPresentationMode();
            }
        }
    </script>
</body>
</html>
