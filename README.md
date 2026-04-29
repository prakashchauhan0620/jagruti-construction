<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jagruti Construction | Premium Infrastructure & Engineering</title>
    <meta name="description" content="Jagruti Construction - We Build Today For A Better Tomorrow. Specializing in high-end road, drain, and culvert construction.">
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Outfit:wght@400;600;800&display=swap" rel="stylesheet">
    
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Tailwind CSS (Lightweight CDN for rapid premium UI layout) -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Outfit', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            900: '#070b14',
                            800: '#0e1526',
                            700: '#15203b',
                        },
                        gold: {
                            light: '#f9ebb2',
                            DEFAULT: '#D4AF37',
                            dark: '#aa8c2c',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Premium Styles & Overrides */
        :root {
            --gold: #D4AF37;
            --gold-gradient: linear-gradient(135deg, #F3E5AB 0%, #D4AF37 50%, #AA8C2C 100%);
        }

        body {
            background-color: #070b14;
            color: #f3f4f6;
            overflow-x: hidden;
        }

        /* Typography & Gradients */
        .text-gradient {
            background: var(--gold-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            color: transparent;
        }

        .bg-gradient-gold {
            background: var(--gold-gradient);
        }

        /* Glassmorphism & UI Elements */
        .glass-nav {
            background: rgba(7, 11, 20, 0.7);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border-bottom: 1px solid rgba(212, 175, 55, 0.1);
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.02);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(212, 175, 55, 0.15);
            border-radius: 1rem;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .glass-card:hover {
            background: rgba(255, 255, 255, 0.04);
            border-color: rgba(212, 175, 55, 0.5);
            box-shadow: 0 10px 40px -10px rgba(212, 175, 55, 0.15);
            transform: translateY(-5px);
        }

        /* Hero Parallax Overlay */
        .hero-overlay {
            background: linear-gradient(to bottom, rgba(7, 11, 20, 0.4) 0%, rgba(7, 11, 20, 0.9) 100%);
        }

        /* Custom Buttons */
        .btn-gold {
            background: var(--gold-gradient);
            color: #070b14;
            position: relative;
            overflow: hidden;
            z-index: 1;
            transition: all 0.3s ease;
        }
        
        .btn-gold::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(135deg, #FFF 0%, rgba(255,255,255,0) 100%);
            opacity: 0;
            z-index: -1;
            transition: opacity 0.3s ease;
        }

        .btn-gold:hover::before {
            opacity: 0.3;
        }

        .btn-outline {
            border: 2px solid var(--gold);
            color: var(--gold);
            transition: all 0.3s ease;
        }

        .btn-outline:hover {
            background: rgba(212, 175, 55, 0.1);
            box-shadow: 0 0 20px rgba(212, 175, 55, 0.2);
        }

        /* Scroll Animations */
        .reveal {
            opacity: 0;
            transform: translateY(40px);
            transition: all 0.8s cubic-bezier(0.5, 0, 0, 1);
        }
        
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Image Gallery & Lightbox */
        .gallery-img-container {
            overflow: hidden;
            border-radius: 1rem;
        }

        .gallery-img {
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .gallery-item:hover .gallery-img {
            transform: scale(1.08);
        }

        .gallery-overlay {
            background: linear-gradient(to top, rgba(7, 11, 20, 0.9) 0%, transparent 100%);
            opacity: 0;
            transition: opacity 0.4s ease;
        }

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }

        /* Lightbox Modal */
        #lightbox {
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
        }

        /* Floating Elements */
        .whatsapp-fab {
            box-shadow: 0 4px 20px rgba(37, 211, 102, 0.3);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.4); }
            70% { transform: scale(1.05); box-shadow: 0 0 0 15px rgba(37, 211, 102, 0); }
            100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(37, 211, 102, 0); }
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #070b14;
        }
        ::-webkit-scrollbar-thumb {
            background: var(--gold);
            border-radius: 4px;
        }
    </style>
</head>
<body class="antialiased selection:bg-gold selection:text-navy-900">

    <!-- Navigation -->
    <nav id="navbar" class="fixed w-full z-50 transition-all duration-300 glass-nav py-4">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center">
                <!-- Logo area (REPLACE WITH PROVIDED LOGO IF AVAILABLE) -->
                <!-- Example of replacing with image: <img src="your-logo.png" alt="Jagruti Construction" class="h-12"> -->
                <div class="flex items-center">
                    <a href="#" class="font-heading font-bold text-2xl tracking-wider text-white flex items-center gap-2">
                        <span class="w-10 h-10 rounded-sm bg-gradient-gold text-navy-900 flex items-center justify-center text-xl shadow-[0_0_15px_rgba(212,175,55,0.4)]">JC</span>
                        JAGRUTI
                    </a>
                </div>

                <!-- Desktop Menu -->
                <div class="hidden md:flex items-center space-x-8 font-medium text-sm tracking-wide">
                    <a href="#home" class="text-gray-300 hover:text-gold transition-colors">Home</a>
                    <a href="#about" class="text-gray-300 hover:text-gold transition-colors">About</a>
                    <a href="#services" class="text-gray-300 hover:text-gold transition-colors">Services</a>
                    <a href="#projects" class="text-gray-300 hover:text-gold transition-colors">Projects</a>
                    <a href="#contact" class="btn-outline px-6 py-2 rounded-full uppercase text-xs tracking-widest font-bold">Get in Touch</a>
                </div>

                <!-- Mobile Menu Button -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" class="text-gray-300 hover:text-gold focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu Panel -->
        <div id="mobile-menu" class="hidden md:hidden absolute top-full left-0 w-full glass-nav border-t border-gold/20 flex flex-col items-center py-6 space-y-6 shadow-2xl">
            <a href="#home" class="text-gray-300 hover:text-gold transition-colors text-lg mobile-link">Home</a>
            <a href="#about" class="text-gray-300 hover:text-gold transition-colors text-lg mobile-link">About</a>
            <a href="#services" class="text-gray-300 hover:text-gold transition-colors text-lg mobile-link">Services</a>
            <a href="#projects" class="text-gray-300 hover:text-gold transition-colors text-lg mobile-link">Projects</a>
            <a href="#contact" class="text-gold font-bold text-lg mobile-link">Contact Us</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <!-- REPLACE BACKGROUND IMAGE URL WITH PROVIDED BANNER IMAGE -->
    <section id="home" class="relative h-screen flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 z-0">
            <div class="absolute inset-0 bg-black/50 z-10 hero-overlay"></div>
            <img src="https://images.unsplash.com/photo-1541888086425-d81bb19240f5?q=80&w=2070&auto=format&fit=crop" 
                 alt="Infrastructure Construction" 
                 class="w-full h-full object-cover scale-105 animate-[slowZoom_20s_ease-in-out_infinite_alternate]" />
        </div>
        
        <div class="relative z-10 text-center px-4 max-w-5xl mx-auto mt-16">
            <div class="inline-block mb-4 px-4 py-1 rounded-full border border-gold/30 bg-gold/10 backdrop-blur-md reveal">
                <span class="text-gold text-sm tracking-[0.2em] font-medium uppercase">Engineering Excellence</span>
            </div>
            <h1 class="font-heading text-5xl md:text-7xl lg:text-8xl font-bold text-white mb-6 leading-tight reveal" style="transition-delay: 100ms;">
                Building <span class="text-gradient">Today</span><br>For A Better Tomorrow
            </h1>
            <p class="text-gray-300 text-lg md:text-xl mb-10 max-w-2xl mx-auto font-light reveal" style="transition-delay: 200ms;">
                Premium infrastructure solutions specializing in robust road networks, advanced drainage systems, and structural culverts.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 reveal" style="transition-delay: 300ms;">
                <a href="#projects" class="btn-gold px-8 py-4 rounded-full font-bold uppercase tracking-wide w-full sm:w-auto text-center">
                    View Projects
                </a>
                <a href="#contact" class="btn-outline px-8 py-4 rounded-full font-bold uppercase tracking-wide bg-navy-900/40 backdrop-blur-sm w-full sm:w-auto text-center">
                    Contact Us
                </a>
            </div>
        </div>

        <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 z-10 animate-bounce">
            <a href="#about" class="text-gold opacity-70 hover:opacity-100 transition-opacity">
                <i class="fas fa-chevron-down text-2xl"></i>
            </a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 relative z-10 bg-navy-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
                <div class="reveal">
                    <div class="relative rounded-2xl overflow-hidden glass-card p-2">
                        <img src="https://images.unsplash.com/photo-1503387762-592deb58ef4e?q=80&w=1931&auto=format&fit=crop" alt="Construction Work" class="w-full h-full object-cover rounded-xl rounded-br-[80px]">
                        <div class="absolute -bottom-6 -right-6 w-32 h-32 bg-gradient-gold rounded-full blur-3xl opacity-20 z-0"></div>
                    </div>
                </div>
                
                <div class="reveal" style="transition-delay: 200ms;">
                    <h2 class="text-gold font-medium tracking-widest uppercase text-sm mb-2">About Jagruti Construction</h2>
                    <h3 class="font-heading text-4xl md:text-5xl font-bold text-white mb-6 leading-tight">Laying Foundations for <span class="text-gradient">Generations</span></h3>
                    <p class="text-gray-400 mb-6 font-light leading-relaxed">
                        At Jagruti Construction, we don't just build infrastructure; we engineer progress. With years of dedicated expertise, we have established ourselves as a premier contractor in developing robust transportation and water management frameworks.
                    </p>
                    <p class="text-gray-400 mb-10 font-light leading-relaxed">
                        Our commitment to precision, highest safety standards, and timely delivery makes us the trusted partner for complex engineering challenges. From expansive highways to intricate drainage systems, quality is embedded in every layer we construct.
                    </p>
                    
                    <div class="grid grid-cols-2 gap-6" id="counter-container">
                        <div class="glass-card p-6 text-center">
                            <div class="text-gradient font-heading text-4xl font-bold mb-1"><span class="counter" data-target="15">0</span>+</div>
                            <div class="text-gray-400 text-sm uppercase tracking-wider">Years Experience</div>
                        </div>
                        <div class="glass-card p-6 text-center">
                            <div class="text-gradient font-heading text-4xl font-bold mb-1"><span class="counter" data-target="120">0</span>+</div>
                            <div class="text-gray-400 text-sm uppercase tracking-wider">Projects Done</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-24 relative bg-navy-800 border-y border-gold/10">
        <!-- Abstract background element -->
        <div class="absolute top-0 left-0 w-full h-full overflow-hidden pointer-events-none">
            <div class="absolute top-[-10%] right-[-5%] w-96 h-96 bg-gold rounded-full mix-blend-multiply filter blur-[128px] opacity-10"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center max-w-3xl mx-auto mb-16 reveal">
                <h2 class="text-gold font-medium tracking-widest uppercase text-sm mb-2">Our Expertise</h2>
                <h3 class="font-heading text-4xl md:text-5xl font-bold text-white mb-6">Premium <span class="text-gradient">Services</span></h3>
                <p class="text-gray-400 font-light">Delivering state-of-the-art construction solutions engineered for durability, sustainability, and unparalleled performance.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Service 1 -->
                <div class="glass-card p-8 group reveal" style="transition-delay: 100ms;">
                    <div class="w-16 h-16 rounded-full bg-navy-900 border border-gold/30 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-500 shadow-[0_0_20px_rgba(212,175,55,0.15)]">
                        <i class="fas fa-road text-gold text-2xl"></i>
                    </div>
                    <h4 class="font-heading text-2xl font-bold text-white mb-4">Road Construction</h4>
                    <p class="text-gray-400 font-light leading-relaxed mb-6">High-grade asphalt and concrete paving, highways, and urban road networks designed for maximum load capacity and longevity.</p>
                    <a href="#contact" class="text-gold text-sm font-bold uppercase tracking-wider group-hover:text-white transition-colors flex items-center gap-2">
                        Discuss Project <i class="fas fa-arrow-right text-xs"></i>
                    </a>
                </div>

                <!-- Service 2 -->
                <div class="glass-card p-8 group reveal" style="transition-delay: 200ms;">
                    <div class="w-16 h-16 rounded-full bg-navy-900 border border-gold/30 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-500 shadow-[0_0_20px_rgba(212,175,55,0.15)]">
                        <i class="fas fa-water text-gold text-2xl"></i>
                    </div>
                    <h4 class="font-heading text-2xl font-bold text-white mb-4">Drain Construction</h4>
                    <p class="text-gray-400 font-light leading-relaxed mb-6">Advanced stormwater management and urban drainage systems to prevent waterlogging and ensure environmental safety.</p>
                    <a href="#contact" class="text-gold text-sm font-bold uppercase tracking-wider group-hover:text-white transition-colors flex items-center gap-2">
                        Discuss Project <i class="fas fa-arrow-right text-xs"></i>
                    </a>
                </div>

                <!-- Service 3 -->
                <div class="glass-card p-8 group reveal" style="transition-delay: 300ms;">
                    <div class="w-16 h-16 rounded-full bg-navy-900 border border-gold/30 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-500 shadow-[0_0_20px_rgba(212,175,55,0.15)]">
                        <i class="fas fa-bridge text-gold text-2xl"></i>
                    </div>
                    <h4 class="font-heading text-2xl font-bold text-white mb-4">Culvert Construction</h4>
                    <p class="text-gray-400 font-light leading-relaxed mb-6">Robust box and pipe culverts providing seamless cross-drainage solutions under roads and railways.</p>
                    <a href="#contact" class="text-gold text-sm font-bold uppercase tracking-wider group-hover:text-white transition-colors flex items-center gap-2">
                        Discuss Project <i class="fas fa-arrow-right text-xs"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Showcase (Gallery) -->
    <!-- REPLACE IMAGES WITH PROVIDED POSTER IMAGES -->
    <section id="projects" class="py-24 bg-navy-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-end mb-16 reveal">
                <div class="max-w-2xl">
                    <h2 class="text-gold font-medium tracking-widest uppercase text-sm mb-2">Our Portfolio</h2>
                    <h3 class="font-heading text-4xl md:text-5xl font-bold text-white">Featured <span class="text-gradient">Projects</span></h3>
                </div>
                <div class="mt-6 md:mt-0">
                    <p class="text-gray-400 font-light">A glimpse into our engineering masterpieces.</p>
                </div>
            </div>

            <!-- Masonry Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Project Item 1 -->
                <div class="gallery-item relative gallery-img-container cursor-pointer reveal shadow-lg h-80" onclick="openLightbox(this)">
                    <img src="https://images.unsplash.com/photo-1515162816999-a0c47dc192f7?q=80&w=2070&auto=format&fit=crop" alt="Highway Expansion" class="gallery-img w-full h-full object-cover">
                    <div class="gallery-overlay absolute inset-0 flex flex-col justify-end p-6">
                        <span class="text-gold text-xs fon
