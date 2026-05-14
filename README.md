# KADES-CUP-2026
KADES CUP 2026 WEB
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KADES CUP 2026</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
        
        body {
            background-color: #0f172a;
            background-image: radial-gradient(circle at top right, #1e3a8a, transparent), 
                              radial-gradient(circle at bottom left, #1e40af, transparent);
            color: white;
            font-family: 'Inter', sans-serif;
            min-height: 100vh;
        }
        .glass-card {
            background: rgba(30, 58, 138, 0.4);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 1.25rem;
        }
        .nav-btn {
            padding: 1rem;
            font-weight: 700;
            text-transform: uppercase;
            transition: all 0.3s ease;
            border-bottom: 4px solid transparent;
            opacity: 0.6;
            flex: 1;
            text-align: center;
        }
        .nav-btn.active {
            border-bottom-color: #facc15;
            opacity: 1;
            color: #facc15;
            background: rgba(255, 255, 255, 0.05);
        }
        .score-box {
            background: linear-gradient(135deg, #1e3a8a 0%, #1e40af 100%);
            border: 2px solid #3b82f6;
        }
        .status-badge {
            font-size: 0.65rem;
            padding: 2px 10px;
            border-radius: 9999px;
            text-transform: uppercase;
            font-weight: 800;
            letter-spacing: 0.025em;
        }
        .bg-semifinal {
            background: rgba(34, 197, 94, 0.15);
            border-left: 5px solid #22c55e;
        }
        .bg-gugur {
            border-left: 5px solid #ef4444;
        }
        .animate-fade {
            animation: fadeIn 0.5s ease-in;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="pb-12">

    <!-- Header -->
    <header class="bg-blue-900 shadow-2xl py-12 px-4 text-center border-b-4 border-yellow-500 relative">
        <div class="relative z-10">
            <h1 class="text-5xl md:text-8xl font-black italic tracking-tighter mb-2 drop-shadow-2xl text-white">KADES CUP 2026</h1>
            <div class="inline-block bg-yellow-500 text-blue-900 px-6 py-1 rounded-full font-black uppercase text-sm tracking-widest shadow-lg">Turnamen Desa Resmi</div>
        </div>
    </header>

    <!-- Navigasi -->
    <nav class="sticky top-0 z-50 bg-blue-950/90 backdrop-blur-md shadow-xl border-b border-blue-800">
        <div class="max-w-4xl mx-auto flex">
            <button onclick="showSection('klasemen')" id="btn-klasemen" class="nav-btn active">Klasemen</button>
            <button onclick="showSection('jadwal')" id="btn-jadwal" class="nav-btn">Jadwal</button>
            <button onclick="showSection('hasil')" id="btn-hasil" class="nav-btn">Hasil</button>
        </div>
    </nav>

    <main class="max-w-6xl mx-auto mt-8 px-4">
        
        <!-- BAGIAN KLASEMEN -->
        <div id="section-klasemen" class="section-content animate-fade space-y-10">
            <!-- Legenda -->
            <div class="flex flex-wrap items-center gap-6 text-xs font-bold justify-center md:justify-start bg-blue-900/30 p-4 rounded-xl border border-blue-800/50">
                <div class="flex items-center gap-2">
                    <span class="w-4 h-4 bg-green-500 rounded-sm shadow-[0_0_10px_rgba(34,197,94,0.5)]"></span>
                    <span>LOLOS SEMIFINAL (PERINGKAT 1-2)</span>
                </div>
                <div class="flex items-center gap-2">
                    <span class="w-4 h-4 bg-red-500 rounded-sm shadow-[0_0_10px_rgba(239,68,68,0.5)]"></span>
                    <span>GUGUR (PERINGKAT 3-6)</span>
                </div>
            </div>

            <!-- Grup A -->
            <div class="glass-card p-6 shadow-2xl">
                <h2 class="text-2xl font-bold mb-6 flex items-center gap-3">
                    <span class="w-2 h-8 bg-yellow-500 rounded-full shadow-[0_0_15px_rgba(250,204,21,0.4)]"></span> Grup A
                </h2>
                <div class="overflow-x-auto">
                    <table class="w-full text-left min-w-[650px]">
                        <thead>
                            <tr class="border-b border-blue-700 text-blue-300 text-[11px] uppercase tracking-[0.2em] font-black">
                                <th class="py-4 px-4">Peringkat</th>
                                <th class="py-4 px-4">Tim (RT)</th>
                                <th class="py-4 px-4">Status</th>
                                <th class="py-4 px-4 text-center">M</th>
                                <th class="py-4 px-4 text-center">S</th>
                                <th class="py-4 px-4 text-center">K</th>
                                <th class="py-4 px-4 text-center text-yellow-400">Poin</th>
                            </tr>
                        </thead>
                        <tbody id="table-grup-a"></tbody>
                    </table>
                </div>
            </div>

            <!-- Grup B -->
            <div class="glass-card p-6 shadow-2xl">
                <h2 class="text-2xl font-bold mb-6 flex items-center gap-3">
                    <span class="w-2 h-8 bg-yellow-500 rounded-full shadow-[0_0_15px_rgba(250,204,21,0.4)]"></span> Grup B
                </h2>
                <div class="overflow-x-auto">
                    <table class="w-full text-left min-w-[650px]">
                        <thead>
                            <tr class="border-b border-blue-700 text-blue-300 text-[11px] uppercase tracking-[0.2em] font-black">
                                <th class="py-4 px-4">Peringkat</th>
                                <th class="py-4 px-4">Tim (RT)</th>
                                <th class="py-4 px-4">Status</th>
                                <th class="py-4 px-4 text-center">M</th>
                                <th class="py-4 px-4 text-center">S</th>
                                <th class="py-4 px-4 text-center">K</th>
                                <th class="py-4 px-4 text-center text-yellow-400">Poin</th>
                            </tr>
                        </thead>
                        <tbody id="table-grup-b"></tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- BAGIAN JADWAL -->
        <div id="section-jadwal" class="section-content hidden animate-fade space-y-6">
            <div class="text-center mb-8">
                <h2 class="text-3xl font-bold">Jadwal Pertandingan</h2>
                <p class="text-blue-300 italic tracking-wide">2 Pertandingan Mendatang</p>
            </div>
            <div id="list-jadwal" class="grid gap-6 md:grid-cols-2"></div>
        </div>

        <!-- BAGIAN HASIL -->
        <div id="section-hasil" class="section-content hidden animate-fade space-y-6">
            <div class="text-center mb-8">
                <h2 class="text-3xl font-bold text-yellow-400">Hasil Pertandingan</h2>
                <p class="text-blue-300 italic tracking-wide">2 Pertandingan Terakhir</p>
            </div>
            <div id="list-hasil" class="grid gap-6 md:grid-cols-2"></div>
        </div>

    </main>

    <footer class="mt-20 border-t border-blue-900 py-10 text-center text-blue-500 text-xs tracking-widest uppercase font-bold">
        <p>&copy; 2026 KADES CUP - Panitia Turnamen Desa Sejahtera</p>
    </footer>

    <script>
        const timGrupA = ["RT 001", "RT 002", "RT 003", "RT 004", "RT 005", "RT 006"];
        const timGrupB = ["RT 007", "RT 008", "RT 009", "RT 010", "RT 011", "RT 012"];

        // Data 2 Hasil dan 2 Jadwal
        const matches = [
            // HASIL (Selesai)
            { tgl: "12 Mei 2026", jam: "15:30", grup: "A", tim1: "RT 001", tim2: "RT 002", skor1: 3, skor2: 1, status: "Selesai" },
            { tgl: "13 Mei 2026", jam: "15:30", grup: "B", tim1: "RT 007", tim2: "RT 008", skor1: 2, skor2: 2, status: "Selesai" },
            
            // JADWAL (Mendatang)
            { tgl: "16 Mei 2026", jam: "16:00", grup: "A", tim1: "RT 003", tim2: "RT 004", skor1: null, skor2: null, status: "Mendatang" },
            { tgl: "17 Mei 2026", jam: "16:00", grup: "B", tim1: "RT 009", tim2: "RT 010", skor1: null, skor2: null, status: "Mendatang" }
        ];

        function calculateStandings(tims, matchData) {
            let standings = tims.map(nama => ({ nama, p: 0, m: 0, s: 0, k: 0, pts: 0 }));
            matchData.forEach(m => {
                if (m.status === "Selesai") {
                    const t1 = standings.find(x => x.nama === m.tim1);
                    const t2 = standings.find(x => x.nama === m.tim2);
                    if (t1 && t2) {
                        t1.p++; t2.p++;
                        if (m.skor1 > m.skor2) { t1.m++; t1.pts += 3; t2.k++; }
                        else if (m.skor1 < m.skor2) { t2.m++; t2.pts += 3; t1.k++; }
                        else { t1.s++; t2.s++; t1.pts += 1; t2.pts += 1; }
                    }
                }
            });
            // Urutkan berdasarkan poin tertinggi
            return standings.sort((a, b) => b.pts - a.pts);
        }

        function renderAll() {
            const createRow = (t, i) => {
                const isLolos = i < 2; 
                return `
                    <tr class="border-b border-blue-900/30 transition duration-300 ${isLolos ? 'bg-semifinal' : 'bg-gugur hover:bg-blue-800/10'}">
                        <td class="py-5 px-4 font-black text-blue-400 text-center md:text-left">${i + 1}</td>
                        <td class="py-5 px-4 font-bold text-lg">${t.nama}</td>
                        <td class="py-5 px-4">
                            ${isLolos ? 
                                '<span class="status-badge bg-green-600 text-white shadow-[0_0_15px_rgba(22,163,74,0.4)]">Lolos Semifinal</span>' : 
                                '<span class="status-badge bg-red-950/60 text-red-400 border border-red-500/30">Gugur</span>'}
                        </td>
                        <td class="py-5 px-4 text-center font-mono font-bold">${t.m}</td>
                        <td class="py-5 px-4 text-center font-mono font-bold">${t.s}</td>
                        <td class="py-5 px-4 text-center font-mono font-bold">${t.k}</td>
                        <td class="py-5 px-4 text-center font-black text-2xl text-yellow-400 drop-shadow-[0_0_8px_rgba(250,204,21,0.3)]">${t.pts}</td>
                    </tr>
                `;
            };

            document.getElementById('table-grup-a').innerHTML = calculateStandings(timGrupA, matches).map(createRow).join('');
            document.getElementById('table-grup-b').innerHTML = calculateStandings(timGrupB, matches).map(createRow).join('');

            const listJadwal = document.getElementById('list-jadwal');
            const listHasil = document.getElementById('list-hasil');
            let jHtml = '', hHtml = '';

            matches.forEach(m => {
                const card = `
                    <div class="glass-card p-6 flex flex-col items-center hover:shadow-[0_0_30px_rgba(59,130,246,0.15)] transition-all duration-500">
                        <div class="flex justify-between w-full text-[10px] font-black text-blue-300 mb-5 border-b border-blue-800/50 pb-3 uppercase tracking-[0.1em]">
                            <span>${m.tgl}</span>
                            <span class="bg-blue-800/50 px-3 py-1 rounded-full text-yellow-400 border border-yellow-500/20">Grup ${m.grup}</span>
                            <span>${m.jam} WIB</span>
                        </div>
                        <div class="flex justify-between items-center w-full gap-4">
                            <div class="flex-1 text-center">
                                <div class="font-black text-xl md:text-2xl">${m.tim1}</div>
                                <div class="text-[9px] text-blue-500 font-bold uppercase mt-1">Home</div>
                            </div>
                            <div class="score-box px-6 py-3 rounded-2xl font-black text-3xl text-yellow-400 min-w-[110px] text-center shadow-2xl shadow-blue-900/50">
                                ${m.status === "Selesai" ? `${m.skor1} - ${m.skor2}` : 'VS'}
                            </div>
                            <div class="flex-1 text-center">
                                <div class="font-black text-xl md:text-2xl">${m.tim2}</div>
                                <div class="text-[9px] text-blue-500 font-bold uppercase mt-1">Away</div>
                            </div>
                        </div>
                    </div>
                `;
                if (m.status === "Selesai") hHtml += card;
                else jHtml += card;
            });
            listJadwal.innerHTML = jHtml;
            listHasil.innerHTML = hHtml;
        }

        function showSection(section) {
            document.querySelectorAll('.section-content').forEach(s => s.classList.add('hidden'));
            document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(`section-${section}`).classList.remove('hidden');
            document.getElementById(`btn-${section}`).classList.add('active');
        }

        window.onload = renderAll;
    </script>
</body>
</html>
