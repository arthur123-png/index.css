<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Velocidade & Estilo | Blog de Carros</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Space+Grotesk:wght@500;600&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
        }
        .logo-font {
            font-family: 'Space Grotesk', sans-serif;
        }
        .car-card {
            transition: all 0.3s ease;
        }
        .car-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
        }
        .hero-bg {
            background-image: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://source.unsplash.com/random/1920x1080/?supercar');
            background-size: cover;
            background-position: center;
        }
    </style>
</head>
<body class="bg-zinc-950 text-zinc-100">
    <!-- Navbar -->
    <nav class="bg-black border-b border-zinc-800 fixed w-full z-50">
        <div class="max-w-7xl mx-auto px-6 py-5 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <i class="fas fa-car-side text-red-600 text-3xl"></i>
                <h1 class="logo-font text-2xl font-bold tracking-tighter">VELOCIDADE & ESTILO</h1>
            </div>
            <div class="hidden md:flex items-center gap-8 text-sm font-medium">
                <a href="#" class="hover:text-red-500 transition-colors">Início</a>
                <a href="#modelos" class="hover:text-red-500 transition-colors">Modelos</a>
                <a href="#posts" class="hover:text-red-500 transition-colors">Artigos</a>
                <a href="#sobre" class="hover:text-red-500 transition-colors">Sobre</a>
            </div>
            <div class="flex items-center gap-4">
                <button onclick="toggleSearch()" 
                        class="p-3 hover:bg-zinc-900 rounded-full transition-colors">
                    <i class="fas fa-search"></i>
                </button>
                <button class="bg-red-600 hover:bg-red-700 px-6 py-2.5 rounded-full text-sm font-semibold transition-colors">
                    Assinar
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero -->
    <header class="hero-bg h-screen flex items-center pt-16">
        <div class="max-w-4xl mx-auto px-6 text-center">
            <h2 class="text-6xl md:text-7xl font-bold tracking-tighter mb-6">
                O MUNDO DOS <span class="text-red-500">CARROS</span><br>QUE APAIXONAM
            </h2>
            <p class="text-xl text-zinc-400 mb-10 max-w-2xl mx-auto">
                Reviews, fotos incríveis e tudo sobre os melhores modelos de carros do planeta.
            </p>
            <div class="flex justify-center gap-4">
                <a href="#modelos" 
                   class="bg-white text-black px-8 py-4 rounded-full font-semibold hover:bg-zinc-200 transition-colors flex items-center gap-2">
                    Ver Modelos
                    <i class="fas fa-arrow-down"></i>
                </a>
                <a href="#posts" 
                   class="border border-white px-8 py-4 rounded-full font-semibold hover:bg-white hover:text-black transition-colors">
                    Ler Artigos
                </a>
            </div>
        </div>
    </header>

    <!-- Modelos em Destaque -->
    <section id="modelos" class="max-w-7xl mx-auto px-6 py-20">
        <div class="flex items-end justify-between mb-12">
            <div>
                <span class="text-red-500 text-sm font-medium tracking-widest">DESTAQUES</span>
                <h2 class="text-4xl font-bold">Modelos em Alta</h2>
            </div>
            <a href="#" class="text-red-500 hover:underline flex items-center gap-2">
                Ver todos <i class="fas fa-arrow-right"></i>
            </a>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Car 1 -->
            <div class="car-card bg-zinc-900 rounded-3xl overflow-hidden">
                <div class="h-64 bg-zinc-800 relative">
                    <img src="https://source.unsplash.com/random/800x600/?ferrari" 
                         alt="Ferrari SF90" 
                         class="w-full h-full object-cover">
                    <div class="absolute top-4 right-4 bg-black/70 px-3 py-1 rounded-full text-xs font-medium">
                        2025
                    </div>
                </div>
                <div class="p-6">
                    <div class="flex justify-between items-start mb-3">
                        <div>
                            <h3 class="text-2xl font-bold">Ferrari SF90 Stradale</h3>
                            <p class="text-red-500">Híbrido • 1000cv</p>
                        </div>
                        <span class="text-2xl font-mono font-bold text-zinc-400">$520k</span>
                    </div>
                    <p class="text-zinc-400 text-sm mb-6 line-clamp-3">
                        O hypercarro híbrido mais avançado da Ferrari. Combina motor V8 com três motores elétricos para performance insana.
                    </p>
                    <button onclick="lerMais(this)" 
                            class="text-red-500 hover:text-red-400 text-sm font-medium flex items-center gap-2">
                        Ler Review Completa →
                    </button>
                </div>
            </div>

            <!-- Car 2 -->
            <div class="car-card bg-zinc-900 rounded-3xl overflow-hidden">
                <div class="h-64 bg-zinc-800 relative">
                    <img src="https://source.unsplash.com/random/800x600/?lamborghini" 
                         alt="Lamborghini Revuelto" 
                         class="w-full h-full object-cover">
                    <div class="absolute top-4 right-4 bg-black/70 px-3 py-1 rounded-full text-xs font-medium">
                        2024
                    </div>
                </div>
                <div class="p-6">
                    <div class="flex justify-between items-start mb-3">
                        <div>
                            <h3 class="text-2xl font-bold">Lamborghini Revuelto</h3>
                            <p class="text-red-500">V12 • 1015cv</p>
                        </div>
                        <span class="text-2xl font-mono font-bold text-zinc-400">$600k</span>
                    </div>
                    <p class="text-zinc-400 text-sm mb-6 line-clamp-3">
                        O primeiro híbrido V12 da Lamborghini. Design agressivo e som que faz arrepiar.
                    </p>
                    <button onclick="lerMais(this)" 
                            class="text-red-500 hover:text-red-400 text-sm font-medium flex items-center gap-2">
                        Ler Review Completa →
                    </button>
                </div>
            </div>

            <!-- Car 3 -->
            <div class="car-card bg-zinc-900 rounded-3xl overflow-hidden">
                <div class="h-64 bg-zinc-800 relative">
                    <img src="https://source.unsplash.com/random/800x600/?tesla" 
                         alt="Tesla Model S Plaid" 
                         class="w-full h-full object-cover">
                    <div class="absolute top-4 right-4 bg-black/70 px-3 py-1 rounded-full text-xs font-medium">
                        2025
                    </div>
                </div>
                <div class="p-6">
                    <div class="flex justify-between items-start mb-3">
                        <div>
                            <h3 class="text-2xl font-bold">Tesla Model S Plaid</h3>
                            <p class="text-red-500">Elétrico • 1020cv</p>
                        </div>
                        <span class="text-2xl font-mono font-bold text-zinc-400">$90k</span>
                    </div>
                    <p class="text-zinc-400 text-sm mb-6 line-clamp-3">
                        O sedã elétrico mais rápido do mundo. Aceleração brutal e tecnologia de ponta.
                    </p>
                    <button onclick="lerMais(this)" 
                            class="text-red-500 hover:text-red-400 text-sm font-medium flex items-center gap-2">
                        Ler Review Completa →
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Últimos Artigos -->
    <section id="posts" class="bg-zinc-900 py-20">
        <div class="max-w-7xl mx-auto px-6">
            <h2 class="text-4xl font-bold mb-12 text-center">Últimos Artigos</h2>
            
            <div class="grid md:grid-cols-2 gap-10">
                <div class="flex gap-6 group">
                    <div class="w-52 h-40 bg-zinc-800 rounded-2xl overflow-hidden flex-shrink-0">
                        <img src="https://source.unsplash.com/random/400x300/?porsche" 
                             alt="Porsche" 
                             class="w-full h-full object-cover group-hover:scale-110 transition-transform">
                    </div>
                    <div class="flex-1">
                        <span class="text-xs uppercase tracking-widest text-zinc-500">Review • 2 dias atrás</span>
                        <h3 class="text-2xl font-semibold mt-2 mb-3 leading-tight">
                            Porsche 911 GT3 RS: O rei dos circuitos
                        </h3>
                        <p class="text-zinc-400 text-sm">
                            Testamos o novo 911 GT3 RS em Interlagos. Confira todos os detalhes e impressões ao volante.
                        </p>
                        <a href="#" class="inline-flex items-center gap-2 text-red-500 mt-4 text-sm font-medium">
                            Ler artigo completo <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                </div>

                <div class="flex gap-6 group">
                    <div class="w-52 h-40 bg-zinc-800 rounded-2xl overflow-hidden flex-shrink-0">
                        <img src="https://source.unsplash.com/random/400x300/?bmw" 
                             alt="BMW" 
                             class="w-full h-full object-cover group-hover:scale-110 transition-transform">
                    </div>
                    <div class="flex-1">
                        <span class="text-xs uppercase tracking-widest text-zinc-500">Comparativo • 1 semana atrás</span>
                        <h3 class="text-2xl font-semibold mt-2 mb-3 leading-tight">
                            BMW M3 vs Mercedes-AMG C63: Qual leva a vitória?
                        </h3>
                        <p class="text-zinc-400 text-sm">
                            Comparativo completo entre dois dos sedãs mais desejados do mercado alemão.
                        </p>
                        <a href="#" class="inline-flex items-center gap-2 text-red-500 mt-4 text-sm font-medium">
                            Ler artigo completo <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black py-16 border-t border-zinc-800">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid md:grid-cols-4 gap-10">
                <div>
                    <div class="flex items-center gap-3 mb-6">
                        <i class="fas fa-car-side text-red-600 text-3xl"></i>
                        <span class="logo-font text-2xl font-bold">VELOCIDADE & ESTILO</span>
                    </div>
                    <p class="text-zinc-400 text-sm">
                        O maior blog brasileiro sobre carros de performance, superesportivos e tecnologia automotiva.
                    </p>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Navegação</h4>
                    <ul class="space-y-2 text-sm text-zinc-400">
                        <li><a href="#" class="hover:text-white">Modelos</a></li>
                        <li><a href="#" class="hover:text-white">Reviews</a></li>
                        <li><a href="#" class="hover:text-white">Notícias</a></li>
                        <li><a href="#" class="hover:text-white">Comparativos</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Redes Sociais</h4>
                    <div class="flex gap-5 text-2xl">
                        <a href="#" class="hover:text-red-500"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="hover:text-red-500"><i class="fab fa-youtube"></i></a>
                        <a href="#" class="hover:text-red-500"><i class="fab fa-tiktok"></i></a>
                        <a href="#" class="hover:text-red-500"><i class="fab fa-x-twitter"></i></a>
                    </div>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Newsletter</h4>
                    <p class="text-sm text-zinc-400 mb-4">Receba as melhores matérias toda semana.</p>
                    <div class="flex">
                        <input type="email" placeholder="Seu email" 
                               class="bg-zinc-900 border border-zinc-700 px-4 py-3 text-sm rounded-l-2xl focus:outline-none focus:border-red-500 w-full">
                        <button class="bg-red-600 px-6 rounded-r-2xl hover:bg-red-700">→</button>
                    </div>
                </div>
            </div>
            
            <div class="border-t border-zinc-800 mt-16 pt-8 text-center text-xs text-zinc-500">
                © 2026 Velocidade & Estilo - Blog feito para demonstração • GitHub Pages
            </div>
        </div>
    </footer>

    <script>
        // Tailwind script already loaded via CDN
        
        function lerMais(btn) {
            alert("Em um blog real, isso abriria o artigo completo. Este é um template demonstrativo.");
        }
        
        function toggleSearch() {
            alert("Busca ativada! (Funcionalidade de exemplo)");
        }
        
        // Scroll suave
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                if (this.getAttribute('href') === '#') return;
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Animação ao scroll
        window.addEventListener('scroll', () => {
            const cards = document.querySelectorAll('.car-card');
            cards.forEach((card, index) => {
                const rect = card.getBoundingClientRect();
                if (rect.top < window.innerHeight - 100) {
                    card.style.opacity = '1';
                    card.style.transform = 'translateY(0)';
                }
            });
        });
    </script>
</body>
</html>
