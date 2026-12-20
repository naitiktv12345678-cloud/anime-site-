# <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AnimeStream Pro</title>
    <!-- Tailwind CSS for Modern Styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Icons -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    
    <style>
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
        
        /* Loading Animation */
        .skeleton {
            background: linear-gradient(90deg, #1e293b 25%, #334155 50%, #1e293b 75%);
            background-size: 200% 100%;
            animation: loading 1.5s infinite;
        }
        @keyframes loading {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }

        /* Modal Transition */
        .modal { transition: opacity 0.3s ease-in-out; }
        .modal.hidden { opacity: 0; pointer-events: none; }
        .modal.flex { opacity: 1; pointer-events: auto; }
    </style>
</head>
<body class="bg-slate-900 text-white font-sans antialiased">

    <!-- Navbar -->
    <nav class="sticky top-0 z-40 bg-slate-900/95 backdrop-blur-sm border-b border-slate-800 px-4 py-3 flex justify-between items-center shadow-lg">
        <div class="flex items-center gap-2">
            <i class="fas fa-play-circle text-red-600 text-2xl"></i>
            <span class="text-xl font-bold tracking-tight">ANIME<span class="text-red-600">STREAM</span></span>
        </div>
        <button onclick="loadAnime()" class="text-sm bg-slate-800 hover:bg-slate-700 px-3 py-1 rounded-full border border-slate-700 transition-colors">
            <i class="fas fa-sync-alt mr-1"></i> Refresh
        </button>
    </nav>

    <!-- Main Content -->
    <main class="p-4 max-w-7xl mx-auto">
        
        <!-- Hero Section (Static for demo) -->
        <div class="relative w-full h-48 md:h-64 rounded-xl overflow-hidden mb-8 shadow-xl group">
            <img src="https://images.unsplash.com/photo-1578632767115-351597cf2477?w=1200&q=80" alt="Hero" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105">
            <div class="absolute inset-0 bg-gradient-to-t from-slate-900 via-transparent to-transparent"></div>
            <div class="absolute bottom-4 left-4">
                <h2 class="text-2xl font-bold drop-shadow-md">Trending Now</h2>
                <p class="text-sm text-gray-300 drop-shadow-sm">Auto-updated episodes available now.</p>
            </div>
        </div>

        <!-- Filters/Search -->
        <div class="flex gap-2 mb-6 overflow-x-auto pb-2 scrollbar-hide">
            <button class="bg-red-600 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">All</button>
            <button class="bg-slate-800 hover:bg-slate-700 px-4 py-2 rounded-full text-sm whitespace-nowrap">Action</button>
            <button class="bg-slate-800 hover:bg-slate-700 px-4 py-2 rounded-full text-sm whitespace-nowrap">Romance</button>
            <button class="bg-slate-800 hover:bg-slate-700 px-4 py-2 rounded-full text-sm whitespace-nowrap">Fantasy</button>
        </div>

        <!-- Anime Grid -->
        <div id="grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4">
            <!-- Skeleton Loaders (Visible initially) -->
            <div class="aspect-[2/3] rounded-lg skeleton"></div>
            <div class="aspect-[2/3] rounded-lg skeleton"></div>
            <div class="aspect-[2/3] rounded-lg skeleton"></div>
            <div class="aspect-[2/3] rounded-lg skeleton"></div>
            <div class="aspect-[2/3] rounded-lg skeleton"></div>
        </div>

        <!-- Load More Button -->
        <div class="text-center mt-8">
            <button id="loadMoreBtn" class="hidden bg-slate-800 hover:bg-slate-700 px-6 py-3 rounded-full font-medium transition-all">
                Load More Episodes
            </button>
        </div>
    </main>

    <!-- Video Player Modal -->
    <div id="playerModal" class="modal hidden fixed inset-0 z-50 flex items-center justify-center bg-black/90 p-2">
        <div class="w-full max-w-5xl bg-slate-900 rounded-xl overflow-hidden shadow-2xl relative border border-slate-700">
            <!-- Close Button -->
            <button onclick="closeModal()" class="absolute top-4 right-4 z-50 bg-black/50 hover:bg-red-600 p-2 rounded-full transition-colors">
                <i class="fas fa-times text-white"></i>
            </button>

            <!-- Video Container -->
            <div class="aspect-video w-full bg-black relative">
                <iframe id="videoFrame" class="w-full h-full" src="" frameborder="0" allowfullscreen></iframe>
            </div>

            <!-- Episode Info -->
            <div class="p-4 flex justify-between items-end">
                <div>
                    <h3 id="modalTitle" class="text-lg font-bold truncate pr-4">Episode Title</h3>
                    <p class="text-xs text-gray-400 mt-1">Streaming from Gogoanime</p>
                </div>
                <div class="text-right">
                    <span class="inline-block bg-green-600 text-xs px-2 py-1 rounded mb-1">HD</span>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Configuration
        const BASE_URL = 'https://gogoanime.gg';
        let currentPage = 1;
        let isLoading = false;

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            loadAnime();
            
            // Infinite Scroll / Load More
            document.getElementById('loadMoreBtn').addEventListener('click', () => {
                if(!isLoading) loadAnime(true);
            });
        });

        async function loadAnime(append = false) {
            if (isLoading) return;
            isLoading = true;

            if (!append) {
                // Show skeletons if clearing grid
                document.getElementById('grid').innerHTML = `
                    ${Array(10).fill('<div class="aspect-[2/3] rounded-lg skeleton"></div>').join('')}
                `;
            }

            try {
                // Fetch data from Gogoanime AJAX API
                const response = await fetch(`${BASE_URL}/ajax/list-page?page=${currentPage}`);
                const data = await response.json();
                
                const grid = document.getElementById('grid');
                const loadMoreBtn = document.getElementById('loadMoreBtn');

                if (!data.html || data.html.length === 0) {
                    if (!append) grid.innerHTML = '<p class="col-span-full text-center text-gray-500 py-10">No more episodes found.</p>';
                    loadMoreBtn.classList.add('hidden');
                    isLoading = false;
                    return;
                }

                // Parse HTML into DOM elements
                const tempDiv = document.createElement('div');
                tempDiv.innerHTML = data.html;
                const items = tempDiv.querySelectorAll('.last_episodes li');

                items.forEach(item => {
                    const img = item.querySelector('a img')?.src;
                    const title = item.querySelector('a.name')?.innerText;
                    const epLink = item.querySelector('a.name')?.href;
                    const epName = item.querySelector('p.name a')?.innerText || '';
                    
                    const card = document.createElement('div');
                    card.className = 'anime-card group cursor-pointer relative';
                    card.onclick = () => openPlayer(epLink, title);
                    
                    card.innerHTML = `
                        <div class="relative aspect-[2/3] rounded-lg overflow-hidden bg-slate-800">
                            <img src="${img}" alt="${title}" class="w-full h-full object-cover opacity-90 group-hover:opacity-100 transition-opacity">
                            <div class="absolute inset-0 bg-black/20 group-hover:bg-black/40 transition-colors"></div>
                            <div class="absolute top-2 right-2 bg-black/60 text-xs px-1 rounded text-gray-300">
                                <i class="fas fa-play mr-1"></i> Sub
                            </div>
                            <div class="absolute bottom-0 left-0 w-full p-2 bg-gradient-to-t from-black/90 to-transparent">
                                <h3 class="text-sm font-semibold truncate">${title}</h3>
                                <p class="text-xs text-gray-400 truncate">${epName}</p>
                            </div>
                        </div>
                    `;
                    grid.appendChild(card);
                });

                // Handle "Load More" button visibility
                if (items.length > 0) {
                    loadMoreBtn.classList.remove('hidden');
                } else {
                    loadMoreBtn.classList.add('hidden');
                }

                // Increment page for next load
                currentPage++;

            } catch (error) {
                console.error("Error fetching anime:", error);
                if(!append) {
                    document.getElementById('grid').innerHTML = '<p class="col-span-full text-center text-red-500">Failed to load. Check connection.</p>';
                }
            } finally {
                isLoading = false;
            }
        }

        async function openPlayer(link, title) {
            const modal = document.getElementById('playerModal');
            const iframe = document.getElementById('videoFrame');
            const titleEl = document.getElementById('modalTitle');
            
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            titleEl.innerText = title || "Loading...";

            // Fetch the specific episode page to get the iframe source
            try {
                const res = await fetch(link);
                const html = await res.text();
                const parser = new DOMParser();
                const doc = parser.parseFromString(html, 'text/html');
                
                // Find the iframe source (Gogoanime structure might vary, this is a common selector)
                const iframeSrc = doc.querySelector('div#load_anime > div > iframe')?.src;
                
                if (iframeSrc) {
                    iframe.src = iframeSrc;
                } else {
                    // Fallback: Direct link to the episode page if iframe fails
                    iframe.src = link; 
                }
            } catch (e) {
                iframe.src = link;
            }
        }

        function closeModal() {
            const modal = document.getElementById('playerModal');
            const iframe = document.getElementById('videoFrame');
            
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            iframe.src = ""; // Stop video
        }

        // Close modal on outside click
        document.getElementById('playerModal').addEventListener('click', (e) => {
            if (e.target.id === 'playerModal') closeModal();
        });
    </script>
</body>
</html>