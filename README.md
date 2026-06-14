<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>24-7 Salon & Spa | Kempton Park's Premier Beauty Destination</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['Playfair Display', 'serif'],
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        gold: {
                            400: '#D4AF37',
                            500: '#C5A028',
                            600: '#B8941F',
                        },
                        dark: {
                            900: '#0a0a0a',
                            800: '#121212',
                            700: '#1a1a1a',
                        }
                    },
                    animation: {
                        'fade-in-up': 'fadeInUp 0.8s ease-out forwards',
                        'float': 'float 6s ease-in-out infinite',
                    },
                    keyframes: {
                        fadeInUp: {
                            '0%': { opacity: '0', transform: 'translateY(30px)' },
                            '100%': { opacity: '1', transform: 'translateY(0)' },
                        },
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-20px)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .glass {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.05);
        }
        .text-shadow {
            text-shadow: 0 2px 10px rgba(0,0,0,0.5);
        }
        .hero-gradient {
            background: linear-gradient(to bottom, rgba(0,0,0,0.3), rgba(10,10,10,1));
        }
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease-out;
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
        .service-card:hover .service-overlay {
            opacity: 1;
        }
        .service-card:hover img {
            transform: scale(1.1);
        }
        .nav-scrolled {
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            padding-top: 1rem;
            padding-bottom: 1rem;
        }
        .nav-transparent {
            background: transparent;
            padding-top: 1.5rem;
            padding-bottom: 1.5rem;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        ::-webkit-scrollbar-thumb {
            background: #333;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #D4AF37;
        }
    </style>
</head>
<body class="bg-dark-900 text-white font-sans antialiased overflow-x-hidden">

    <!-- Navigation -->
    <nav id="navbar" class="fixed w-full z-50 transition-all duration-300 nav-transparent">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center">
                <a href="#" class="font-serif text-2xl font-bold tracking-wider text-white">
                    24-7<span class="text-gold-400">.</span>
                </a>
                
                <!-- Desktop Menu -->
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#services" class="text-sm uppercase tracking-widest hover:text-gold-400 transition-colors">Services</a>
                    <a href="#about" class="text-sm uppercase tracking-widest hover:text-gold-400 transition-colors">About</a>
                    <a href="#team" class="text-sm uppercase tracking-widest hover:text-gold-400 transition-colors">Team</a>
                    <a href="#gallery" class="text-sm uppercase tracking-widest hover:text-gold-400 transition-colors">Gallery</a>
                    <a href="#contact" class="text-sm uppercase tracking-widest hover:text-gold-400 transition-colors">Contact</a>
                    <button onclick="openBooking()" class="bg-gold-400 text-dark-900 px-6 py-2.5 rounded-full font-semibold text-sm uppercase tracking-wider hover:bg-gold-500 transition-all transform hover:scale-105">
                        Book Now
                    </button>
                </div>

                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" class="md:hidden text-white focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>
            </div>
        </div>

        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-dark-800 border-t border-white/10 absolute w-full">
            <div class="px-4 pt-2 pb-6 space-y-1">
                <a href="#services" class="block px-3 py-3 text-base font-medium hover:text-gold-400">Services</a>
                <a href="#about" class="block px-3 py-3 text-base font-medium hover:text-gold-400">About</a>
                <a href="#team" class="block px-3 py-3 text-base font-medium hover:text-gold-400">Team</a>
                <a href="#gallery" class="block px-3 py-3 text-base font-medium hover:text-gold-400">Gallery</a>
                <a href="#contact" class="block px-3 py-3 text-base font-medium hover:text-gold-400">Contact</a>
                <button onclick="openBooking()" class="w-full mt-4 bg-gold-400 text-dark-900 px-6 py-3 rounded-full font-semibold text-sm uppercase">
                    Book Appointment
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative h-screen min-h-[700px] flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0">
            <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&w=1920&q=80" 
                 alt="Luxury Salon Interior" 
                 class="w-full h-full object-cover">
            <div class="absolute inset-0 bg-black/50"></div>
            <div class="absolute inset-0 hero-gradient"></div>
        </div>
        
        <div class="relative z-10 text-center px-4 max-w-5xl mx-auto">
            <p class="text-gold-400 uppercase tracking-[0.3em] text-sm mb-6 animate-fade-in-up" style="animation-delay: 0.2s">Kempton Park's Finest</p>
            <h1 class="font-serif text-5xl md:text-7xl lg:text-8xl font-bold mb-6 text-shadow animate-fade-in-up" style="animation-delay: 0.4s">
                24-7 Salon<br>
                <span class="italic font-light">&</span> Spa
            </h1>
            <p class="text-lg md:text-xl text-gray-300 max-w-2xl mx-auto mb-10 font-light animate-fade-in-up" style="animation-delay: 0.6s">
                Where luxury meets transformation. Experience world-class hair artistry, rejuvenating spa treatments, and the ultimate in self-care.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center animate-fade-in-up" style="animation-delay: 0.8s">
                <button onclick="openBooking()" class="bg-gold-400 text-dark-900 px-8 py-4 rounded-full font-semibold uppercase tracking-wider hover:bg-gold-500 transition-all transform hover:scale-105 shadow-lg shadow-gold-400/20">
                    Book Appointment
                </button>
                <a href="#services" class="border border-white/30 px-8 py-4 rounded-full font-semibold uppercase tracking-wider hover:bg-white/10 transition-all">
                    Explore Services
                </a>
            </div>
        </div>

        <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce">
            <svg class="w-6 h-6 text-white/50" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
            </svg>
        </div>
    </section>

    <!-- Features Bar -->
    <section class="bg-dark-800 border-y border-white/5">
        <div class="max-w-7xl mx-auto px-4 py-12 grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
            <div class="reveal">
                <div class="text-gold-400 mb-3">
                    <svg class="w-8 h-8 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                    </svg>
                </div>
                <h3 class="font-serif text-xl mb-2">Open 7 Days</h3>
                <p class="text-gray-400 text-sm">Monday – Sunday, 8am to 6pm</p>
            </div>
            <div class="reveal">
                <div class="text-gold-400 mb-3">
                    <svg class="w-8 h-8 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                    </svg>
                </div>
                <h3 class="font-serif text-xl mb-2">Two Locations</h3>
                <p class="text-gray-400 text-sm">Glen Balad & Glen Acres, Kempton Park</p>
            </div>
            <div class="reveal">
                <div class="text-gold-400 mb-3">
                    <svg class="w-8 h-8 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                    </svg>
                </div>
                <h3 class="font-serif text-xl mb-2">Premium Products</h3>
                <p class="text-gray-400 text-sm">Goldwell, Dermalogica, Joico & more</p>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-24 bg-dark-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 reveal">
                <p class="text-gold-400 uppercase tracking-[0.2em] text-sm mb-3">What We Offer</p>
                <h2 class="font-serif text-4xl md:text-5xl font-bold mb-4">Our Services</h2>
                <div class="w-24 h-1 bg-gold-400 mx-auto"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Hair Services -->
                <div class="service-card group relative overflow-hidden rounded-2xl cursor-pointer reveal">
                    <div class="aspect-[4/5] overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?auto=format&fit=crop&w=800&q=80" 
                             alt="Hair Services" 
                             class="w-full h-full object-cover transition-transform duration-700">
                    </div>
                    <div class="service-overlay absolute inset-0 bg-gradient-to-t from-black/90 via-black/50 to-transparent opacity-0 transition-opacity duration-300 flex flex-col justify-end p-8">
                        <h3 class="font-serif text-2xl font-bold mb-2">Hair Artistry</h3>
                        <ul class="text-sm text-gray-300 space-y-1 mb-4">
                            <li>• Precision Cuts & Styling</li>
                            <li>• Colour & Tone Specialists</li>
                            <li>• Highlights & Balayage</li>
                            <li>• Extensions & Treatments</li>
                            <li>• Blow Waves & Upstyles</li>
                        </ul>
                        <span class="text-gold-400 text-sm font-semibold uppercase tracking-wider">From R280</span>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-6 bg-gradient-to-t from-black/80 to-transparent group-hover:opacity-0 transition-opacity">
                        <h3 class="font-serif text-2xl font-bold">Hair</h3>
                    </div>
                </div>

                <!-- Salon Treatments -->
                <div class="service-card group relative overflow-hidden rounded-2xl cursor-pointer reveal">
                    <div class="aspect-[4/5] overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=800&q=80" 
                             alt="Salon Treatments" 
                             class="w-full h-full object-cover transition-transform duration-700">
                    </div>
                    <div class="service-overlay absolute inset-0 bg-gradient-to-t from-black/90 via-black/50 to-transparent opacity-0 transition-opacity duration-300 flex flex-col justify-end p-8">
                        <h3 class="font-serif text-2xl font-bold mb-2">Beauty Therapy</h3>
                        <ul class="text-sm text-gray-300 space-y-1 mb-4">
                            <li>• Dermalogica Facials</li>
                            <li>• Manicures & Pedicures</li>
                            <li>• Lash Extensions & Tints</li>
                            <li>• Brow Sculpting</li>
                            <li>• Professional Waxing</li>
                        </ul>
                        <span class="text-gold-400 text-sm font-semibold uppercase tracking-wider">From R180</span>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-6 bg-gradient-to-t from-black/80 to-transparent group-hover:opacity-0 transition-opacity">
                        <h3 class="font-serif text-2xl font-bold">Salon Treatments</h3>
                    </div>
                </div>

                <!-- Spa & Relaxation -->
                <div class="service-card group relative overflow-hidden rounded-2xl cursor-pointer reveal">
                    <div class="aspect-[4/5] overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=800&q=80" 
                             alt="Spa Treatments" 
                             class="w-full h-full object-cover transition-transform duration-700">
                    </div>
                    <div class="service-overlay absolute inset-0 bg-gradient-to-t from-black/90 via-black/50 to-transparent opacity-0 transition-opacity duration-300 flex flex-col justify-end p-8">
                        <h3 class="font-serif text-2xl font-bold mb-2">Relaxation Therapy</h3>
                        <ul class="text-sm text-gray-300 space-y-1 mb-4">
                            <li>• Swedish & Deep Tissue Massage</li>
                            <li>• Detoxifying Body Wraps</li>
                            <li>• Aromatherapy Sessions</li>
                            <li>• Spray Tanning</li>
                            <li>• Stress Relief Packages</li>
                        </ul>
                        <span class="text-gold-400 text-sm font-semibold uppercase tracking-wider">From R350</span>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-6 bg-gradient-to-t from-black/80 to-transparent group-hover:opacity-0 transition-opacity">
                        <h3 class="font-serif text-2xl font-bold">Spa & Relaxation</h3>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 bg-dark-800 relative overflow-hidden">
        <div class="absolute top-0 right-0 w-1/2 h-full bg-gradient-to-l from-gold-400/5 to-transparent"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
                <div class="reveal">
                    <div class="relative">
                        <img src="https://images.unsplash.com/photo-1562322140-8baeececf3df?auto=format&fit=crop&w=800&q=80" 
                             alt="Salon Interior" 
                             class="rounded-2xl shadow-2xl">
                        <div class="absolute -bottom-8 -right-8 bg-dark-900 p-8 rounded-2xl border border-white/10 shadow-xl hidden md:block">
                            <p class="font-serif text-4xl font-bold text-gold-400">15+</p>
                            <p class="text-sm text-gray-400 uppercase tracking-wider">Years of Excellence</p>
                        </div>
                    </div>
                </div>
                
                <div class="reveal">
                    <p class="text-gold-400 uppercase tracking-[0.2em] text-sm mb-3">Our Story</p>
                    <h2 class="font-serif text-4xl md:text-5xl font-bold mb-6">A Legacy of Beauty<br>in Kempton Park</h2>
                    <p class="text-gray-400 leading-relaxed mb-6">
                        Founded by <strong class="text-white">Klynt Van der Merwe</strong> over 15 years ago, 24-7 Salon & Spa has grown from a passionate vision into one of the most trusted names in beauty therapy and hair artistry in the East Rand.
                    </p>
                    <p class="text-gray-400 leading-relaxed mb-8">
                        With two premier locations at Glen Balad and Glen Acres Shopping Centres, our team of 23+ dedicated professionals delivers an unparalleled experience. We don't just style hair—we craft confidence, restore balance, and help you become your most radiant self.
                    </p>
                    
                    <div class="grid grid-cols-2 gap-6 mb-8">
                        <div class="border-l-2 border-gold-400 pl-4">
                            <p class="font-serif text-2xl font-bold">2</p>
                            <p class="text-sm text-gray-400">Prime Locations</p>
                        </div>
                        <div class="border-l-2 border-gold-400 pl-4">
                            <p class="font-serif text-2xl font-bold">23+</p>
                            <p class="text-sm text-gray-400">Expert Stylists</p>
                        </div>
                        <div class="border-l-2 border-gold-400 pl-4">
                            <p class="font-serif text-2xl font-bold">15k+</p>
                            <p class="text-sm text-gray-400">Happy Clients</p>
                        </div>
                        <div class="border-l-2 border-gold-400 pl-4">
                            <p class="font-serif text-2xl font-bold">7</p>
                            <p class="text-sm text-gray-400">Premium Brands</p>
                        </div>
                    </div>

                    <button onclick="openBooking()" class="bg-gold-400 text-dark-900 px-8 py-3 rounded-full font-semibold uppercase tracking-wider hover:bg-gold-500 transition-all">
                        Experience the Difference
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Brands Section -->
    <section class="py-16 bg-dark-900 border-y border-white/5">
        <div class="max-w-7xl mx-auto px-4">
            <p class="text-center text-gray-500 uppercase tracking-[0.2em] text-sm mb-8">Trusted Premium Brands</p>
            <div class="flex flex-wrap justify-center items-center gap-8 md:gap-16 opacity-60">
                <div class="text-2xl font-bold tracking-wider">GOLDWELL</div>
                <div class="text-2xl font-bold tracking-wider">DERMALOGICA</div>
                <div class="text-2xl font-bold tracking-wider">JOICO</div>
                <div class="text-2xl font-bold tracking-wider">KMS</div>
                <div class="text-2xl font-bold tracking-wider">YOUNG NAILS</div>
                <div class="text-2xl font-bold tracking-wider">HANNON</div>
            </div>
        </div>
    </section>

    <!-- Team Section -->
    <section id="team" class="py-24 bg-dark-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 reveal">
                <p class="text-gold-400 uppercase tracking-[0.2em] text-sm mb-3">The Artists</p>
                <h2 class="font-serif text-4xl md:text-5xl font-bold mb-4">Meet Our Team</h2>
                <div class="w-24 h-1 bg-gold-400 mx-auto"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="glass rounded-2xl p-6 text-center reveal hover:border-gold-400/30 transition-all">
                    <img src="https://images.unsplash.com/photo-1580618672591-eb180b1a973f?auto=format&fit=crop&w=400&q=80" 
                         alt="Senior Stylist" 
                         class="w-32 h-32 rounded-full mx-auto mb-4 object-cover border-2 border-gold-400">
                    <h3 class="font-serif text-xl font-bold mb-1">Klynt Van der Merwe</h3>
                    <p class="text-gold-400 text-sm uppercase tracking-wider mb-3">Founder & Master Stylist</p>
                    <p class="text-gray-400 text-sm">15+ years of expertise in colour correction and precision cutting. Visionary behind the 24-7 brand.</p>
                </div>
                
                <div class="glass rounded-2xl p-6 text-center reveal hover:border-gold-400/30 transition-all">
                    <img src="https://images.unsplash.com/photo-1594744803329-e58b31de8bf5?auto=format&fit=crop&w=400&q=80" 
                         alt="Colourist" 
                         class="w-32 h-32 rounded-full mx-auto mb-4 object-cover border-2 border-gold-400">
                    <h3 class="font-serif text-xl font-bold mb-1">Senior Colour Team</h3>
                    <p class="text-gold-400 text-sm uppercase tracking-wider mb-3">Goldwell Certified</p>
                    <p class="text-gray-400 text-sm">Specialists in balayage, foiling, and transformative colour work that turns heads.</p>
                </div>

                <div class="glass rounded-2xl p-6 text-center reveal hover:border-gold-400/30 transition-all">
                    <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=80" 
                         alt="Spa Therapist" 
                         class="w-32 h-32 rounded-full mx-auto mb-4 object-cover border-2 border-gold-400">
                    <h3 class="font-serif text-xl font-bold mb-1">Wellness Therapists</h3>
                    <p class="text-gold-400 text-sm uppercase tracking-wider mb-3">Dermalogica Experts</p>
                    <p class="text-gray-400 text-sm">Trained in advanced skin therapy, massage techniques, and holistic relaxation treatments.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="py-24 bg-dark-800">
        <div class="max-w-5xl mx-auto px-4">
            <div class="text-center mb-16 reveal">
                <p class="text-gold-400 uppercase tracking-[0.2em] text-sm mb-3">Testimonials</p>
                <h2 class="font-serif text-4xl md:text-5xl font-bold">Client Love</h2>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div class="glass rounded-2xl p-8 reveal">
                    <div class="flex text-gold-400 mb-4">
                        ★★★★★
                    </div>
                    <p class="text-gray-300 italic mb-6">"I've been coming to 24-7 for 8 years. The team never disappoints—my balayage always gets compliments, and the spa treatments are pure bliss. Best salon in Kempton Park, hands down."</p>
                    <div class="flex items-center">
                        <div class="w-10 h-10 rounded-full bg-gold-400/20 flex items-center justify-center text-gold-400 font-bold mr-3">S</div>
                        <div>
                            <p class="font-semibold">Sarah M.</p>
                            <p class="text-sm text-gray-500">Loyal Client since 2016</p>
                        </div>
                    </div>
                </div>

                <div class="glass rounded-2xl p-8 reveal">
                    <div class="flex text-gold-400 mb-4">
                        ★★★★★
                    </div>
                    <p class="text-gray-300 italic mb-6">"The Dermalogica facial completely transformed my skin. Professional, relaxing, and the staff genuinely cares about your results. The Glen Acres location is beautiful too!"</p>
                    <div class="flex items-center">
                        <div class="w-10 h-10 rounded-full bg-gold-400/20 flex items-center justify-center text-gold-400 font-bold mr-3">T</div>
                        <div>
                            <p class="font-semibold">Thandi N.</p>
                            <p class="text-sm text-gray-500">Skincare Client</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery -->
    <section id="gallery" class="py-24 bg-dark-900">
        <div class="max-w-7xl mx-auto px-4">
            <div class="text-center mb-16 reveal">
                <p class="text-gold-400 uppercase tracking-[0.2em] text-sm mb-3">Portfolio</p>
                <h2 class="font-serif text-4xl md:text-5xl font-bold">Our Work</h2>
            </div>
            
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div class="space-y-4">
                    <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                    <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                </div>
                <div class="space-y-4 mt-8">
                    <img src="https://images.unsplash.com/photo-1595476108010-b4d1f102b1b1?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                    <img src="https://images.unsplash.com/photo-1521590832167-7bcbfaa6381f?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                </div>
                <div class="space-y-4">
                    <img src="https://images.unsplash.com/photo-1605497788044-5a32c7078486?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                    <img src="https://images.unsplash.com/photo-1516975080664-ed2fc6a32937?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                </div>
                <div class="space-y-4 mt-8">
                    <img src="https://images.unsplash.com/photo-1519699047748-de8e457a634e?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                    <img src="https://images.unsplash.com/photo-1527799820374-dcf8d9d4a388?auto=format&fit=crop&w=400&q=80" class="rounded-xl w-full hover:scale-105 transition-transform duration-500 cursor-pointer reveal">
                </div>
            </div>
        </div>
    </section>

    <!-- Contact & Locations -->
    <section id="contact" class="py-24 bg-dark-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
                <div class="reveal">
                    <p class="text-gold-400 uppercase tracking-[0.2em] text-sm mb-3">Get in Touch</p>
                    <h2 class="font-serif text-4xl md:text-5xl font-bold mb-8">Visit Us</h2>
                    
                    <div class="space-y-8">
                        <div class="glass rounded-xl p-6">
                            <h3 class="font-serif text-xl font-bold mb-2 text-gold-400">Glen Balad Shopping Centre</h3>
                            <p class="text-gray-400 mb-2">Corner of Monument & Van der Stel Road</p>
                            <p class="text-gray-400">Kempton Park, Gauteng</p>
                            <a href="tel:+27113971234" class="inline-block mt-3 text-white hover:text-gold-400 transition-colors">
                                <svg class="w-5 h-5 inline mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                                </svg>
                                011 397 1234
                            </a>
                        </div>

                        <div class="glass rounded-xl p-6">
                            <h3 class="font-serif text-xl font-bold mb-2 text-gold-400">Glen Acres Shopping Centre</h3>
                            <p class="text-gray-400 mb-2">Corner of Dann & Aerodrome Road</p>
                            <p class="text-gray-400">Kempton Park, Gauteng</p>
                            <a href="tel:+27113974567" class="inline-block mt-3 text-white hover:text-gold-400 transition-colors">
                                <svg class="w-5 h-5 inline mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                                </svg>
                                011 397 4567
                            </a>
                        </div>

                        <div class="flex space-x-4">
                            <a href="#" class="w-12 h-12 rounded-full glass flex items-center justify-center hover:bg-gold-400 hover:text-dark-900 transition-all">
                                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
                            </a>
                            <a href="#" class="w-12 h-12 rounded-full glass flex items-center justify-center hover:bg-gold-400 hover:text-dark-900 transition-all">
                                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 24 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/></svg>
                            </a>
                        </div>
                    </div>
                </div>

                <div class="reveal">
                    <div class="glass rounded-2xl p-8 h-full">
                        <h3 class="font-serif text-2xl font-bold mb-6">Send a Message</h3>
                        <form class="space-y-4" onsubmit="event.preventDefault(); alert('Thank you! We will contact you shortly.');">
                            <div class="grid grid-cols-2 gap-4">
                                <input type="text" placeholder="First Name" class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors">
                                <input type="text" placeholder="Last Name" class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors">
                            </div>
                            <input type="email" placeholder="Email Address" class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors">
                            <input type="tel" placeholder="Phone Number" class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors">
                            <select class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors text-gray-400">
                                <option value="">Select Location</option>
                                <option value="glen-balad">Glen Balad Shopping Centre</option>
                                <option value="glen-acres">Glen Acres Shopping Centre</option>
                            </select>
                            <textarea placeholder="How can we help you?" rows="4" class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors"></textarea>
                            <button type="submit" class="w-full bg-gold-400 text-dark-900 py-4 rounded-lg font-bold uppercase tracking-wider hover:bg-gold-500 transition-all">
                                Send Message
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark-900 border-t border-white/10 pt-16 pb-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
                <div class="col-span-1 md:col-span-2">
                    <a href="#" class="font-serif text-3xl font-bold tracking-wider text-white mb-4 block">
                        24-7<span class="text-gold-400">.</span>
                    </a>
                    <p class="text-gray-400 max-w-sm">
                        Kempton Park's premier destination for hair artistry, beauty therapy, and relaxation. Where your transformation begins.
                    </p>
                </div>
                <div>
                    <h4 class="font-serif text-lg font-bold mb-4 text-gold-400">Quick Links</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                        <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                        <li><a href="#team" class="hover:text-white transition-colors">Our Team</a></li>
                        <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
                        <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-serif text-lg font-bold mb-4 text-gold-400">Hours</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li>Mon – Fri: 8am – 6pm</li>
                        <li>Saturday: 8am – 5pm</li>
                        <li>Sunday: 9am – 3pm</li>
                        <li class="text-gold-400 mt-4">Public Holidays: Open</li>
                    </ul>
                </div>
            </div>
            <div class="border-t border-white/10 pt-8 flex flex-col md:flex-row justify-between items-center">
                <p class="text-gray-500 text-sm">© 2026 24-7 Salon & Spa. All rights reserved.</p>
                <p class="text-gray-600 text-sm mt-2 md:mt-0">Designed with excellence in mind.</p>
            </div>
        </div>
    </footer>

    <!-- Booking Modal -->
    <div id="booking-modal" class="fixed inset-0 z-[60] hidden">
        <div class="absolute inset-0 bg-black/80 backdrop-blur-sm" onclick="closeBooking()"></div>
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-full max-w-lg px-4">
            <div class="bg-dark-800 rounded-2xl border border-white/10 p-8 shadow-2xl relative">
                <button onclick="closeBooking()" class="absolute top-4 right-4 text-gray-400 hover:text-white">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
                
                <h3 class="font-serif text-2xl font-bold mb-2">Book Appointment</h3>
                <p class="text-gray-400 text-sm mb-6">Fill in your details and we'll confirm your booking shortly.</p>
                
                <form class="space-y-4" onsubmit="event.preventDefault(); alert('Booking request sent! We will contact you to confirm.'); closeBooking();">
                    <input type="text" placeholder="Full Name" required class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors">
                    <input type="tel" placeholder="Phone Number" required class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors">
                    <select required class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors text-gray-400">
                        <option value="">Select Service</option>
                        <option>Hair Cut & Style</option>
                        <option>Colour & Highlights</option>
                        <option>Hair Extensions</option>
                        <option>Facial Treatment</option>
                        <option>Manicure / Pedicure</option>
                        <option>Massage Therapy</option>
                        <option>Waxing</option>
                        <option>Other</option>
                    </select>
                    <select required class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors text-gray-400">
                        <option value="">Preferred Location</option>
                        <option>Glen Balad Shopping Centre</option>
                        <option>Glen Acres Shopping Centre</option>
                    </select>
                    <input type="date" required class="w-full bg-dark-900 border border-white/10 rounded-lg px-4 py-3 focus:outline-none focus:border-gold-400 transition-colors text-gray-400">
                    <button type="submit" class="w-full bg-gold-400 text-dark-900 py-4 rounded-lg font-bold uppercase tracking-wider hover:bg-gold-500 transition-all mt-2">
                        Request Booking
                    </button>
                </form>
            </div>
        </div>
    </div>

    <script>
        // Navbar scroll effect
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.remove('nav-transparent');
                navbar.classList.add('nav-scrolled');
            } else {
                navbar.classList.remove('nav-scrolled');
                navbar.classList.add('nav-transparent');
            }
        });

        // Mobile menu toggle
        const mobileBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu on link click
        mobileMenu.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });

        // Scroll reveal animation
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

        // Booking modal
        function openBooking() {
            document.getElementById('booking-modal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeBooking() {
            document.getElementById('booking-modal').classList.add('hidden');
            document.body.style.overflow = 'auto';
        }

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
    </script>
</body>
</html>
