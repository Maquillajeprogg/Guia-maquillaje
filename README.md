# Guia-maquillaje
Guía maquillaje 
```html
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guía Completa de Maquillaje Profesional | De Cero a Experta</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Playfair Display & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        cream: '#FAF6F2',
                        nude: '#F2E6DF',
                        blush: '#E8CFC6',
                        rosewood: '#A66F68',
                        gold: '#C5A06B',
                        charcoal: '#2A2322',
                    }
                }
            }
        }
    </script>

    <style>
        /* Animación sutil para la portada del eBook */
        .book-3d {
            box-shadow:
                -10px 15px 30px rgba(42, 35, 34, 0.18),
                inset 4px 0 10px rgba(255, 255, 255, 0.35),
                inset -2px 0 6px rgba(0, 0, 0, 0.08);
            transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.5s ease;
        }
        .book-3d:hover {
            transform: translateY(-6px) rotate(-1deg);
            box-shadow:
                -16px 24px 40px rgba(42, 35, 34, 0.22),
                inset 4px 0 10px rgba(255, 255, 255, 0.35);
        }
        /* Transición suave para acordeón FAQ */
        .faq-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.35s ease, padding 0.35s ease;
        }
        .faq-item.active .faq-content {
            max-height: 260px;
        }
        .faq-item.active .faq-icon {
            transform: rotate(180deg);
        }
    </style>
</head>
<body class="bg-cream text-charcoal font-sans antialiased selection:bg-blush selection:text-charcoal">

    <!-- ==========================================
         CONFIGURACIÓN RÁPIDA (EDITA TUS DATOS AQUÍ)
         Puedes cambiar el precio, enlace de PayPal,
         Binance, Zinli, Pago Móvil y tu WhatsApp
         dentro del bloque <script> al final del archivo.
    =========================================== -->

    <!-- Navegación Minimalista -->
    <header class="sticky top-0 z-40 bg-cream/90 backdrop-blur-md border-b border-blush/60">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
            <a href="#" class="font-serif text-xl sm:text-2xl font-semibold tracking-tight text-charcoal">
                Atelier<span class="text-gold italic">Beauté</span>
            </a>
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-charcoal/80">
                <a href="#contenido" class="hover:text-rosewood transition-colors">¿Qué incluye?</a>
                <a href="#beneficios" class="hover:text-rosewood transition-colors">Beneficios</a>
                <a href="#faq" class="hover:text-rosewood transition-colors">Preguntas</a>
            </nav>
            <button onclick="openCheckoutModal()" class="bg-charcoal hover:bg-rosewood text-cream text-sm font-medium px-5 py-2.5 rounded-full transition-all shadow-sm cursor-pointer">
                Comprar PDF · <span class="js-price">$12</span>
            </button>
        </div>
    </header>

    <!-- 1. HERO / PORTADA -->
    <section class="relative overflow-hidden py-12 sm:py-20 lg:py-24">
        <!-- Fondos decorativos suaves -->
        <div class="absolute -top-24 -right-24 w-96 h-96 bg-blush/40 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-0 -left-24 w-80 h-80 bg-nude rounded-full blur-3xl pointer-events-none"></div>

        <div class="relative max-w-6xl mx-auto px-4 sm:px-6 grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Columna de Texto -->
            <div class="lg:col-span-7 text-center lg:text-left">
                <span class="inline-flex items-center gap-2 bg-nude border border-gold/30 text-charcoal/90 text-xs uppercase tracking-widest font-semibold px-4 py-1.5 rounded-full mb-6">
                    <i data-lucide="sparkles" class="w-3.5 h-3.5 text-gold"></i>
                    Edición Digital 2026 · Descarga Inmediata
                </span>

                <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold leading-[1.12] tracking-tight text-charcoal mb-6">
                    Guía Completa de <span class="italic font-medium text-rosewood">Maquillaje Profesional</span>: De Cero a Experta
                </h1>

                <p class="text-base sm:text-lg text-charcoal/75 leading-relaxed max-w-2xl mx-auto lg:mx-0 mb-8">
                    Aprende a preparar tu piel, elegir los tonos exactos para tu rostro y dominar técnicas de ojos, cejas, contorno y labios con un método práctico, paso a paso y sin complicaciones.
                </p>

                <!-- Precio -->
                <div class="flex flex-wrap items-baseline justify-center lg:justify-start gap-3 mb-7">
                    <span class="text-lg text-charcoal/45 line-through font-medium js-old-price">$24 USD</span>
                    <span class="font-serif text-4xl sm:text-5xl font-bold text-charcoal js-price-full">$12 USD</span>
                    <span class="bg-rosewood/15 text-rosewood text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full">
                        50% DTO. LANZAMIENTO
                    </span>
                </div>

                <!-- Botón Principal de Compra -->
                <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                    <button onclick="openCheckoutModal()" class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 bg-charcoal hover:bg-rosewood text-cream font-semibold text-base px-8 py-4 rounded-full shadow-lg hover:shadow-xl transition-all transform hover:-translate-y-0.5 cursor-pointer">
                        <i data-lucide="shopping-bag" class="w-5 h-5 text-gold"></i>
                        Comprar Guía PDF Ahora
                    </button>
                    <a href="#contenido" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-charcoal/80 hover:text-charcoal font-medium text-sm px-6 py-3.5 rounded-full border border-charcoal/20 hover:border-charcoal/40 transition-colors">
                        Ver todo el contenido
                        <i data-lucide="arrow-down" class="w-4 h-4"></i>
                    </a>
                </div>

                <!-- Garantía / Confianza rápida -->
                <div class="mt-7 flex flex-wrap items-center justify-center lg:justify-start gap-x-6 gap-y-2 text-xs sm:text-sm text-charcoal/65">
                    <span class="inline-flex items-center gap-1.5"><i data-lucide="check-circle-2" class="w-4 h-4 text-gold"></i> Acceso de por vida</span>
                    <span class="inline-flex items-center gap-1.5"><i data-lucide="smartphone" class="w-4 h-4 text-gold"></i> Lectura en móvil y PC</span>
                    <span class="inline-flex items-center gap-1.5"><i data-lucide="shield-check" class="w-4 h-4 text-gold"></i> Pago seguro y verificado</span>
                </div>
            </div>

            <!-- Columna Visual: Mockup CSS de la Portada del eBook -->
            <div class="lg:col-span-5 flex justify-center">
                <div class="relative w-[290px] sm:w-[330px] aspect-[3/4] rounded-r-2xl rounded-l-md bg-gradient-to-br from-[#F7EAE4] via-[#EFE0D7] to-[#E2C9BC] border border-gold/40 p-6 sm:p-8 flex flex-col justify-between book-3d">
                    <!-- Lomo del libro -->
                    <div class="absolute inset-y-0 left-0 w-4 bg-gradient-to-r from-charcoal/20 via-charcoal/5 to-transparent rounded-l-md"></div>

                    <!-- Encabezado de portada -->
                    <div class="text-center border-b border-gold/40 pb-4 relative z-10">
                        <p class="text-[10px] tracking-[0.25em] uppercase text-charcoal/70 font-semibold">Manual Digital Exclusivo</p>
                    </div>

                    <!-- Título y arte minimalista de portada -->
                    <div class="text-center my-auto relative z-10">
                        <!-- Icono SVG decorativo elegante -->
                        <div class="mx-auto w-20 h-20 rounded-full border border-gold/50 bg-cream/60 flex items-center justify-center mb-5 shadow-inner">
                            <svg class="w-10 h-10 text-rosewood" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M12 3l1.9 5.8h6.1l-4.9 3.6 1.9 5.8-5-3.6-5 3.6 1.9-5.8-4.9-3.6h6.1z"/>
                            </svg>
                        </div>
                        <p class="font-serif italic text-rosewood text-sm mb-1">De Cero a Experta</p>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold leading-tight text-charcoal mb-3">
                            Maquillaje Profesional
                        </h2>
                        <div class="w-12 h-[1.5px] bg-gold mx-auto mb-3"></div>
                        <p class="text-xs text-charcoal/75 leading-relaxed px-2">
                            Piel perfecta, técnicas de ojos, cejas, contorno, labios y kit esencial paso a paso.
                        </p>
                    </div>

                    <!-- Pie de portada -->
                    <div class="flex items-center justify-between border-t border-gold/40 pt-4 text-[10px] uppercase tracking-widest text-charcoal/70 font-semibold relative z-10">
                        <span>8 Módulos</span>
                        <span>Formato PDF</span>
                    </div>

                    <!-- Sello flotante de páginas -->
                    <div class="absolute -bottom-4 -right-4 sm:-right-6 bg-charcoal text-cream px-4 py-2.5 rounded-2xl shadow-lg border border-gold/40 text-center">
                        <span class="block font-serif text-lg font-bold text-gold leading-none">+110</span>
                        <span class="text-[10px] uppercase tracking-wider text-cream/80">Páginas HD</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 2. ¿QUÉ INCLUYE LA GUÍA? -->
    <section id="contenido" class="py-16 sm:py-24 bg-nude/60 border-y border-blush/50">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
            <div class="text-center max-w-2xl mx-auto mb-14">
                <span class="text-xs font-bold uppercase tracking-[0.2em] text-rosewood">Contenido de la Guía</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-charcoal mt-2 mb-4">
                    Todo lo que aprenderás paso a paso
                </h2>
                <p class="text-charcoal/75 text-sm sm:text-base">
                    8 módulos estructurados con lenguaje claro, consejos de maquilladoras y esquemas visuales para que logres resultados de estudio desde casa.
                </p>
            </div>

            <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <!-- Módulo 1 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="droplets" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 01</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Preparación de Piel</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Rutina previa según tu tipo de piel (seca, grasa, mixta o sensible) para un acabado suave y duradero.
                    </p>
                </article>

                <!-- Módulo 2 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="palette" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 02</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Bases y Correctores</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Cómo identificar tu subtono, elegir la cobertura ideal y neutralizar ojeras o manchas sin efecto pesado.
                    </p>
                </article>

                <!-- Módulo 3 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="eye" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 03</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Ojos y Delineado</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Difuminado de sombras, técnica para párpado caído y guía infalible para el delineado clásico y foxy.
                    </p>
                </article>

                <!-- Módulo 4 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="feather" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 04</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Cejas Perfectas</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Diseño según tu rostro, efecto pelo a pelo, laminado casero y cómo rellenar espacios con naturalidad.
                    </p>
                </article>

                <!-- Módulo 5 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="sun" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 05</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Contorno y Rubor</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Dónde aplicar contorno, bronceador, rubor e iluminador para realzar tus facciones con elegancia.
                    </p>
                </article>

                <!-- Módulo 6 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="heart" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 06</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Labios Duraderos</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Perfilado estratégico, truco para dar volumen natural y combinaciones de labiales que duran horas.
                    </p>
                </article>

                <!-- Módulo 7 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="brush" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 07</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Brochas y Kit Básico</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Para qué sirve cada brocha, cómo limpiarlas correctamente y qué comprar sin gastar de más.
                    </p>
                </article>

                <!-- Módulo 8 -->
                <article class="bg-cream rounded-2xl p-6 border border-blush/70 shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-11 h-11 rounded-xl bg-nude flex items-center justify-center text-rosewood mb-4">
                        <i data-lucide="moon" class="w-5 h-5"></i>
                    </div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Módulo 08</span>
                    <h3 class="font-serif text-xl font-semibold text-charcoal mt-1 mb-2">Día vs. Noche</h3>
                    <p class="text-sm text-charcoal/70 leading-relaxed">
                        Cómo transformar un look fresco de oficina en un maquillaje sofisticado de fiesta en menos de 10 minutos.
                    </p>
                </article>
            </div>
        </div>
    </section>

    <!-- 3. BENEFICIOS / FORMATO -->
    <section id="beneficios" class="py-16 sm:py-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12 items-center">
            <div>
                <span class="text-xs font-bold uppercase tracking-[0.2em] text-rosewood">Por qué te encantará</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-charcoal mt-2 mb-6">
                    Diseñada para aprender a tu propio ritmo
                </h2>
                <p class="text-charcoal/75 text-base leading-relaxed mb-8">
                    Ya sea que estés empezando desde cero o quieras pulir tu técnica para lucir impecable en cada ocasión, esta guía reúne los secretos esenciales en un solo documento claro y hermoso.
                </p>

                <ul class="space-y-4">
                    <li class="flex items-start gap-3.5">
                        <div class="w-8 h-8 rounded-full bg-nude border border-gold/40 flex items-center justify-center shrink-0 mt-0.5">
                            <i data-lucide="download" class="w-4 h-4 text-rosewood"></i>
                        </div>
                        <div>
                            <h3 class="font-semibold text-charcoal">Descarga inmediata en PDF</h3>
                            <p class="text-sm
