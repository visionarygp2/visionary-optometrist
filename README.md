<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Visionary Optometrist | Optometry Clinic in Bukit Bunga</title>
  <meta name="description" content="Visionary Optometry Clinic in Bukit Bunga, Kelantan — comprehensive eye examinations, personalised spectacle prescriptions, vision therapy, contact lenses, and ocular health exams." />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Poppins (Primary), Great Vibes (Hero script accent), Playfair Display (Luxury brand wordmarks) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@500;600;700&family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brand: {
              navy: '#0B2545',
              teal: '#134E6F',
              tealLight: '#1E6F9F',
              gold: '#C5A059',
              goldLight: '#F3EBD8',
              ice: '#F4F7FA',
              mist: '#E6EEF5',
              rose: '#B84A62',
              roseSoft: '#FBF0F2',
            }
          },
          fontFamily: {
            sans: ['Poppins', 'sans-serif'],
            script: ['Great Vibes', 'cursive'],
            serif: ['Playfair Display', 'Georgia', 'serif'],
          }
        }
      }
    }
  </script>

  <style>
    /* Modern ambient mesh background inspired by the clinic interior */
    body {
      background-color: #F4F7FA;
      background-image:
        radial-gradient(at 0% 0%, rgba(19, 78, 111, 0.10) 0px, transparent 48%),
        radial-gradient(at 100% 10%, rgba(197, 160, 89, 0.11) 0px, transparent 45%),
        radial-gradient(at 50% 50%, rgba(11, 37, 69, 0.04) 0px, transparent 60%),
        radial-gradient(at 100% 90%, rgba(19, 78, 111, 0.08) 0px, transparent 50%);
      background-attachment: fixed;
    }

    /* Frosted glass card utility */
    .glass-card {
      background: rgba(255, 255, 255, 0.78);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(19, 78, 111, 0.12);
    }

    /* Accessible keyboard focus indicator */
    :focus-visible {
      outline: 3px solid #C5A059;
      outline-offset: 2px;
    }

    .modal-backdrop {
      background-color: rgba(11, 37, 69, 0.72);
      backdrop-filter: blur(6px);
    }

    @keyframes modalPop {
      from { opacity: 0; transform: translateY(18px) scale(0.97); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .animate-modal {
      animation: modalPop 0.25s ease-out forwards;
    }

    .brand-card:hover .frame-svg {
      transform: translateY(-4px) scale(1.04);
    }
    .frame-svg {
      transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }
  </style>
</head>
<body class="font-sans text-slate-800 antialiased selection:bg-brand-goldLight selection:text-brand-navy">

  <!-- ==================== STICKY MODERN GLASS NAVBAR ==================== -->
  <header class="sticky top-0 z-40 bg-white/85 backdrop-blur-md border-b border-brand-navy/10 shadow-sm">
    <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8" aria-label="Main Navigation">
      <div class="flex items-center justify-between h-20">
        <!-- Left: Attached Clinic Logo Image -->
        <a href="#home" class="flex items-center gap-3 group" aria-label="Visionary Optometry Clinic Home">
          <div class="w-12 h-12 rounded-xl bg-white shadow-sm border border-brand-navy/10 overflow-hidden flex items-center justify-center p-0.5 flex-shrink-0">
            <img
              src=Logo.JPEG
     alt="Visionary Optometry Clinic interior"
     width="500"
              class="w-full h-full object-contain mix-blend-multiply"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="hidden w-full h-full items-center justify-center bg-brand-navy text-white font-bold text-xs rounded-lg">VO</div>
          </div>
          <div class="leading-tight">
            <span class="block text-base sm:text-lg font-bold tracking-wider text-brand-navy group-hover:text-brand-teal transition-colors">VISIONARY</span>
            <span class="block text-[10px] font-semibold tracking-[0.22em] text-brand-gold uppercase">Optometry Clinic</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <div class="hidden lg:flex items-center gap-7">
          <a href="#home" class="text-sm font-medium text-slate-700 hover:text-brand-teal transition-colors">Home</a>
          <a href="#about" class="text-sm font-medium text-slate-700 hover:text-brand-teal transition-colors">About Us</a>
          <a href="#services" class="text-sm font-medium text-slate-700 hover:text-brand-teal transition-colors">Services</a>
          <a href="#why-us" class="text-sm font-medium text-slate-700 hover:text-brand-teal transition-colors">Why Visionary</a>
          <a href="#brands" class="text-sm font-medium text-slate-700 hover:text-brand-teal transition-colors">Top Brands</a>
          <a href="#contact" class="text-sm font-medium text-slate-700 hover:text-brand-teal transition-colors">Contact</a>
        </div>

        <!-- Right CTA Button & Mobile Toggle -->
        <div class="flex items-center gap-3">
          <button
            type="button"
            onclick="openBookingModal()"
            class="hidden sm:inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-gradient-to-r from-brand-navy to-brand-teal hover:from-brand-teal hover:to-brand-navy shadow-md hover:shadow-lg transition-all active:scale-95"
          >
            Book an Appointment
          </button>

          <button
            id="mobile-menu-btn"
            type="button"
            aria-label="Toggle Menu"
            aria-expanded="false"
            class="lg:hidden p-2.5 rounded-xl text-brand-navy hover:bg-brand-mist focus:outline-none"
          >
            <svg id="menu-icon-open" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
            <svg id="menu-icon-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div id="mobile-menu" class="hidden lg:hidden pb-5 pt-2 border-t border-brand-navy/10 space-y-1.5">
        <a href="#home" class="mobile-link block px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:bg-brand-mist hover:text-brand-navy">Home</a>
        <a href="#about" class="mobile-link block px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:bg-brand-mist hover:text-brand-navy">About Us</a>
        <a href="#services" class="mobile-link block px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:bg-brand-mist hover:text-brand-navy">Services</a>
        <a href="#why-us" class="mobile-link block px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:bg-brand-mist hover:text-brand-navy">Why Visionary</a>
        <a href="#brands" class="mobile-link block px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:bg-brand-mist hover:text-brand-navy">Top Brands</a>
        <a href="#contact" class="mobile-link block px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:bg-brand-mist hover:text-brand-navy">Contact</a>
        <button
          type="button"
          onclick="openBookingModal(); toggleMobileMenu();"
          class="w-full mt-2 px-5 py-3 rounded-full text-sm font-semibold text-white bg-gradient-to-r from-brand-navy to-brand-teal shadow"
        >
          Book an Appointment
        </button>
      </div>
    </nav>
  </header>

  <main>
    <!-- ==================== 1. HERO SECTION ==================== -->
    <section id="home" class="relative overflow-hidden py-16 md:py-24 border-b border-brand-navy/10">
      <!-- Subtle luxury-clinical gradient aura -->
      <div class="pointer-events-none absolute -top-28 -right-28 w-[28rem] h-[28rem] rounded-full bg-brand-teal/15 blur-3xl"></div>
      <div class="pointer-events-none absolute -bottom-24 -left-24 w-96 h-96 rounded-full bg-brand-gold/15 blur-3xl"></div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <!-- Left: Hero Copy -->
          <div class="lg:col-span-7 text-center lg:text-left">
            <span class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full text-xs font-semibold tracking-wider uppercase bg-white/80 text-brand-teal border border-brand-teal/20 shadow-sm mb-4">
              <span class="w-2 h-2 rounded-full bg-brand-gold"></span>
              Trusted Eye Care in Bukit Bunga
            </span>

            <h1 class="font-script text-7xl sm:text-8xl md:text-9xl text-brand-navy leading-none select-none drop-shadow-sm">
              visionary
            </h1>
            <p class="mt-2 text-sm sm:text-base md:text-lg font-semibold tracking-[0.4em] sm:tracking-[0.55em] text-brand-gold uppercase">
              O&bull;P&bull;T&bull;O&bull;M&bull;E&bull;T&bull;R&bull;I&bull;S&bull;T
            </p>

            <!-- Bulleted Taglines -->
            <ul class="mt-8 space-y-3 max-w-xl mx-auto lg:mx-0 text-left">
              <li class="flex items-center gap-3 text-base sm:text-lg font-semibold text-brand-navy">
                <svg class="w-4 h-4 text-brand-teal flex-shrink-0" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                  <path d="M5 3l14 9-14 9V3z"/>
                </svg>
                <span>Eye Specialist in Bukit Bunga</span>
              </li>
              <li class="flex items-center gap-3 text-base sm:text-lg font-medium text-slate-700">
                <svg class="w-4 h-4 text-brand-gold flex-shrink-0" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                  <path d="M5 3l14 9-14 9V3z"/>
                </svg>
                <span>Your Eyes &middot; Our Expertise &middot; Your Clearer Tomorrow</span>
              </li>
            </ul>

            <!-- Action Buttons -->
            <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <button
                type="button"
                onclick="openBookingModal()"
                class="px-8 py-3.5 rounded-full text-sm sm:text-base font-semibold text-white bg-gradient-to-r from-brand-navy to-brand-teal hover:from-brand-teal hover:to-brand-navy shadow-lg hover:shadow-xl transition-all active:scale-95"
              >
                Book an Appointment
              </button>
              <a
                href="#services"
                class="px-8 py-3.5 rounded-full text-sm sm:text-base font-semibold text-brand-navy bg-white/90 border border-brand-navy/25 hover:bg-brand-navy hover:text-white shadow-sm transition-all text-center"
              >
                Explore Services
              </a>
            </div>
          </div>

          <!-- Right: Official Attached Logo Card -->
          <div class="lg:col-span-5 flex justify-center">
            <div class="glass-card rounded-3xl p-7 sm:p-9 shadow-2xl max-w-sm w-full text-center border border-white/80">
              <div class="bg-white rounded-2xl p-6 shadow-inner border border-brand-navy/5">
                <img
                  src=LOGO.JPEG
                  alt="Visionary Optometry Logo - Better Vision Brighter Lives"
                  class="w-full max-w-[260px] h-auto mx-auto object-contain mix-blend-multiply"
                  onerror="this.style.display='none'; this.nextElementSibling.style.display='block';"
                />
                <div class="hidden py-10 text-brand-navy font-bold text-xl">VISIONARY OPTOMETRY</div>
              </div>
              <div class="mt-5 pt-4 border-t border-brand-navy/10">
                <p class="text-xs font-semibold tracking-[0.22em] text-brand-teal uppercase">Better Vision &bull; Brighter Lives</p>
                <p class="text-xs text-slate-600 mt-1"> Bukit Bunga &bull; Kelantan</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 2. ABOUT US SECTION ==================== -->
    <section id="about" class="py-16 md:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <!-- Left: About Copy -->
          <div class="lg:col-span-6 space-y-5">
            <div class="inline-flex items-center gap-3">
              <h2 class="text-3xl sm:text-4xl font-bold text-brand-navy tracking-tight">About Us</h2>
              <span class="h-1 w-12 rounded-full bg-brand-gold"></span>
            </div>

            <p class="text-base sm:text-lg text-slate-700 leading-relaxed">
              Welcome to <strong class="text-brand-navy">Visionary Optometry Clinic</strong>, a modern patient-centered eye care practice in Bukit Bunga dedicated to safeguarding your vision at every stage of life.
            </p>
            <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
              Whether you need an updated spectacle prescription, specialised contact lens fitting, or early screening for ocular conditions such as glaucoma, cataracts, and diabetic retinopathy.
            </p>

            <!-- Core Highlights List -->
            <ul class="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-slate-700">
              <li class="flex items-start gap-2.5 bg-white/70 rounded-xl p-3 border border-brand-navy/5 shadow-sm">
                <span class="mt-0.5 inline-flex w-5 h-5 items-center justify-center rounded-full bg-brand-teal text-white text-[11px] font-bold flex-shrink-0">&#10003;</span>
                <span>Comprehensive eye exams</span>
              </li>
              <li class="flex items-start gap-2.5 bg-white/70 rounded-xl p-3 border border-brand-navy/5 shadow-sm">
                <span class="mt-0.5 inline-flex w-5 h-5 items-center justify-center rounded-full bg-brand-teal text-white text-[11px] font-bold flex-shrink-0">&#10003;</span>
                <span>Clear clinical advice</span>
              </li>
              <li class="flex items-start gap-2.5 bg-white/70 rounded-xl p-3 border border-brand-navy/5 shadow-sm">
                <span class="mt-0.5 inline-flex w-5 h-5 items-center justify-center rounded-full bg-brand-teal text-white text-[11px] font-bold flex-shrink-0">&#10003;</span>
                <span>Authentic luxury eyewear brands</span>
              </li>
            </ul>

            <p class="text-xs text-slate-500 italic pt-1">
            </p>
          </div>

          <!-- Right: Attached Optometry Clinic Interior Image -->
          <div class="lg:col-span-6">
            <div class="group rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-brand-navy/5">
              <div class="overflow-hidden aspect-[16/10] bg-brand-mist">
                <img
                  src=INTERIOR.jpg
                  alt="Visionary Optometry Clinic Interior in Bukit Bunga"
                  class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                  onerror="this.src='https://placehold.co/800x500/0B2545/FFFFFF?text=Visionary+Optometry+Clinic+Interior'"
                />
              </div>
              <div class="px-6 py-4 bg-white/95 flex items-center justify-between text-xs sm:text-sm border-t border-brand-navy/10">
                <div>
                  <p class="font-semibold text-brand-navy">Modern Reception &amp; Diagnostic Suites</p>
  
                </div>
                <span class="px-3 py-1 rounded-full bg-brand-goldLight text-brand-navy text-xs font-semibold">Bukit Bunga</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 3. SERVICES SECTION ==================== -->
    <section id="services" class="py-16 md:py-24 bg-gradient-to-b from-brand-navy via-[#0E3156] to-brand-navy text-white relative overflow-hidden">
      <div class="pointer-events-none absolute top-0 right-0 w-96 h-96 rounded-full bg-brand-gold/10 blur-3xl"></div>
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
        <div class="text-center max-w-2xl mx-auto mb-12">
          <p class="text-xs font-semibold tracking-[0.25em] text-brand-gold uppercase mb-2">Clinical Excellence</p>
          <h2 class="text-2xl sm:text-3xl md:text-4xl font-bold text-white">
            &ndash; Eye care services for various vision needs &ndash;
          </h2>
          <p class="mt-3 text-sm sm:text-base text-slate-200">
            Examination and treatment options tailored to your unique eye condition.
          </p>
        </div>

        <!-- 4-Column Responsive Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <!-- Service 1 -->
          <article class="flex flex-col bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6 shadow-lg hover:bg-white/15 hover:-translate-y-1 transition-all">
            <div class="w-12 h-12 rounded-xl bg-brand-gold/20 text-brand-gold flex items-center justify-center mb-4">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M2 12h3m14 0h3M9 12a3 3 0 11-6 0 3 3 0 016 0zm12 0a3 3 0 11-6 0 3 3 0 016 0zm-9 0h0"/>
              </svg>
            </div>
            <h3 class="text-lg font-semibold text-white leading-snug">Personalised Spectacle Prescription</h3>
            <p class="mt-2.5 text-sm text-slate-200 leading-relaxed flex-grow">
              Comprehensive refraction testing with tailored single-vision, progressive, and blue-light filtering lens options.
            </p>
            <button
              type="button"
              onclick="openServiceModal('spectacle')"
              class="mt-5 inline-flex items-center gap-1.5 text-sm font-semibold text-brand-gold hover:text-white transition-colors"
            >
              Learn More <span aria-hidden="true">&rarr;</span>
            </button>
          </article>

          <!-- Service 2 -->
          <article class="flex flex-col bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6 shadow-lg hover:bg-white/15 hover:-translate-y-1 transition-all">
            <div class="w-12 h-12 rounded-xl bg-brand-gold/20 text-brand-gold flex items-center justify-center mb-4">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m8.66-9h-1M4.34 12h-1m15.07-6.07l-.7.7M6.34 17.66l-.7.7m12.02 0l-.7-.7M6.34 6.34l-.7-.7M12 8a4 4 0 100 8 4 4 0 000-8z"/>
              </svg>
            </div>
            <h3 class="text-lg font-semibold text-white leading-snug">Vision Therapy</h3>
            <p class="mt-2.5 text-sm text-slate-200 leading-relaxed flex-grow">
              Structured binocular vision exercises for digital eye strain, focusing fatigue, and amblyopia rehabilitation.
            </p>
            <button
              type="button"
              onclick="openServiceModal('therapy')"
              class="mt-5 inline-flex items-center gap-1.5 text-sm font-semibold text-brand-gold hover:text-white transition-colors"
            >
              Learn More <span aria-hidden="true">&rarr;</span>
            </button>
          </article>

          <!-- Service 3 -->
          <article class="flex flex-col bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6 shadow-lg hover:bg-white/15 hover:-translate-y-1 transition-all">
            <div class="w-12 h-12 rounded-xl bg-brand-gold/20 text-brand-gold flex items-center justify-center mb-4">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="9"/>
                <circle cx="12" cy="12" r="4"/>
              </svg>
            </div>
            <h3 class="text-lg font-semibold text-white leading-snug">Contact Lenses</h3>
            <p class="mt-2.5 text-sm text-slate-200 leading-relaxed flex-grow">
              Expert fitting for soft, toric (astigmatism), multifocal, and RGP lenses with full hygiene and care education.
            </p>
            <button
              type="button"
              onclick="openServiceModal('contact')"
              class="mt-5 inline-flex items-center gap-1.5 text-sm font-semibold text-brand-gold hover:text-white transition-colors"
            >
              Learn More <span aria-hidden="true">&rarr;</span>
            </button>
          </article>

          <!-- Service 4 -->
          <article class="flex flex-col bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6 shadow-lg hover:bg-white/15 hover:-translate-y-1 transition-all">
            <div class="w-12 h-12 rounded-xl bg-brand-gold/20 text-brand-gold flex items-center justify-center mb-4">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
                <circle cx="12" cy="12" r="3"/>
              </svg>
            </div>
            <h3 class="text-lg font-semibold text-white leading-snug">Ocular Health Exam</h3>
            <p class="mt-2.5 text-sm text-slate-200 leading-relaxed flex-grow">
              Slit-lamp biomicroscopy, intraocular pressure (IOP) checks, and retinal screening for early disease detection.
            </p>
            <button
              type="button"
              onclick="openServiceModal('ocular')"
              class="mt-5 inline-flex items-center gap-1.5 text-sm font-semibold text-brand-gold hover:text-white transition-colors"
            >
              Learn More <span aria-hidden="true">&rarr;</span>
            </button>
          </article>
        </div>
      </div>
    </section>

    <!-- ==================== 4. WHY VISIONARY? SECTION ==================== -->
    <section id="why-us" class="py-16 md:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
          <!-- Left Column: Heading + Attached Optometrists Team Photo -->
          <div class="lg:col-span-5 space-y-6">
            <div>
              <h2 class="text-4xl font-bold text-brand-navy leading-tight">
                WHY VISIONARY? <br />
              </h2>
              <p class="mt-3 text-slate-600 text-sm sm:text-base">
                Trusted by families and students in Bukit Bunga for compassionate, evidence-based eye care.
              </p>
            </div>

            <!-- Attached Team Photo -->
            <div class="group rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-white">
              <div class="overflow-hidden aspect-[4/3] bg-brand-mist">
                <img
                  src=OUR.JPEG
                  alt="Our Team of Qualified Optometrists at Visionary Optometry"
                  class="w-full h-full object-cover object-top transition-transform duration-500 group-hover:scale-105"
                  onerror="this.src='https://placehold.co/640x480/134E6F/FFFFFF?text=Visionary+Optometrists+Team'"
                />
              </div>
              <div class="px-5 py-3.5 bg-white text-center border-t border-brand-navy/10">
                <p class="text-sm font-semibold text-brand-navy">Our Qualified Optometry Team</p>
                <p class="text-xs text-slate-500">Registered &amp; Patient-Focused Clinicians</p>
              </div>
            </div>
          </div>

          <!-- Right Column: 6 Modern Glassmorphic Feature Cards -->
          <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-5 lg:pt-8">
            <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-lg transition-all">
              <div class="w-11 h-11 rounded-xl bg-brand-navy text-brand-gold flex items-center justify-center mb-3.5">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
              </div>
              <h3 class="font-bold text-brand-navy text-base">Certified Optometrists</h3>
              <p class="mt-1.5 text-sm text-slate-600 leading-relaxed">Trained clinicians committed to ethical, evidence-based eye care.</p>
            </div>

            <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-lg transition-all">
              <div class="w-11 h-11 rounded-xl bg-brand-navy text-brand-gold flex items-center justify-center mb-3.5">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                </svg>
              </div>
              <h3 class="font-bold text-brand-navy text-base">Advanced Diagnostics</h3>
              <p class="mt-1.5 text-sm text-slate-600 leading-relaxed">Modern slit-lamp, tonometry, and retinal imaging equipment.</p>
            </div>

            <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-lg transition-all">
              <div class="w-11 h-11 rounded-xl bg-brand-navy text-brand-gold flex items-center justify-center mb-3.5">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>
                </svg>
              </div>
              <h3 class="font-bold text-brand-navy text-base">Personalised Care Plans</h3>
              <p class="mt-1.5 text-sm text-slate-600 leading-relaxed">Recommendations tailored to your work, study, and lifestyle needs.</p>
            </div>

            <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-lg transition-all">
              <div class="w-11 h-11 rounded-xl bg-brand-navy text-brand-gold flex items-center justify-center mb-3.5">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/>
                </svg>
              </div>
              <h3 class="font-bold text-brand-navy text-base">Curated Eyewear Range</h3>
              <p class="mt-1.5 text-sm text-slate-600 leading-relaxed">Genuine frames from trusted international luxury and sport brands.</p>
            </div>

            <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-lg transition-all">
              <div class="w-11 h-11 rounded-xl bg-brand-navy text-brand-gold flex items-center justify-center mb-3.5">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
              </div>
              <h3 class="font-bold text-brand-navy text-base">Transparent Pricing</h3>
              <p class="mt-1.5 text-sm text-slate-600 leading-relaxed">Clear consultation fees and upfront lens package quotes.</p>
            </div>

            <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-lg transition-all">
              <div class="w-11 h-11 rounded-xl bg-brand-navy text-brand-gold flex items-center justify-center mb-3.5">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z"/>
                </svg>
              </div>
              <h3 class="font-bold text-brand-navy text-base">Family-Friendly Clinic</h3>
              <p class="mt-1.5 text-sm text-slate-600 leading-relaxed">Welcoming space for children, university students, and seniors alike.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 5. TOP BRANDS WITH SPECTACLES ILLUSTRATIONS ==================== -->
    <section id="brands" class="py-16 md:py-24 border-t border-brand-navy/10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-12">
          <p class="text-xs font-semibold tracking-[0.25em] text-brand-gold uppercase mb-2">Designer &amp; Sport Eyewear</p>
          <h2 class="text-3xl sm:text-4xl font-bold tracking-[0.14em] text-brand-navy uppercase inline-block border-b-4 border-brand-teal pb-2">
            Top Brands
          </h2>
          <p class="mt-4 text-slate-600 text-sm sm:text-base">Click any brand card to view frame specifications and book an in-store fitting.</p>
        </div>

        <!-- 2 Rows x 3 Columns Brand Cards with Spectacles Illustrations + Wordmarks -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- GUCCI: Tortoiseshell Square Frame -->
          <button
            type="button"
            onclick="openBrandModal('GUCCI')"
            class="brand-card glass-card rounded-3xl p-6 shadow-md hover:shadow-2xl hover:border-brand-gold transition-all text-center group"
            aria-label="View GUCCI spectacles details"
          >
            <div class="bg-gradient-to-b from-slate-50 to-white rounded-2xl p-4 mb-4 border border-slate-100">
              <svg class="frame-svg w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <!-- Left Lens -->
                <rect x="24" y="18" width="90" height="58" rx="14" fill="rgba(197,160,89,0.08)" stroke="#4B2E1E" stroke-width="7"/>
                <rect x="30" y="24" width="78" height="46" rx="10" stroke="#C5A059" stroke-width="1.5" opacity="0.6"/>
                <!-- Right Lens -->
                <rect x="146" y="18" width="90" height="58" rx="14" fill="rgba(197,160,89,0.08)" stroke="#4B2E1E" stroke-width="7"/>
                <rect x="152" y="24" width="78" height="46" rx="10" stroke="#C5A059" stroke-width="1.5" opacity="0.6"/>
                <!-- Bridge & Gold Hinges -->
                <path d="M114 36 Q130 26 146 36" stroke="#4B2E1E" stroke-width="6" fill="none"/>
                <rect x="12" y="28" width="12" height="5" rx="2" fill="#C5A059"/>
                <rect x="236" y="28" width="12" height="5" rx="2" fill="#C5A059"/>
                <!-- Specular Shine -->
                <line x1="42" y1="32" x2="62" y2="56" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.7"/>
                <line x1="164" y1="32" x2="184" y2="56" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.7"/>
              </svg>
            </div>
            <svg viewBox="0 0 220 44" class="w-40 h-9 mx-auto" aria-hidden="true">
              <text x="110" y="32" text-anchor="middle" fill="#0B2545" font-family="Playfair Display, Georgia, serif" font-size="32" font-weight="600" letter-spacing="8">GUCCI</text>
            </svg>
            <p class="text-xs text-slate-500 mt-1">Tortoiseshell Square Optical</p>
          </button>

          <!-- PRADA: Geometric Black Acetate -->
          <button
            type="button"
            onclick="openBrandModal('PRADA')"
            class="brand-card glass-card rounded-3xl p-6 shadow-md hover:shadow-2xl hover:border-brand-gold transition-all text-center group"
            aria-label="View PRADA spectacles details"
          >
            <div class="bg-gradient-to-b from-slate-50 to-white rounded-2xl p-4 mb-4 border border-slate-100">
              <svg class="frame-svg w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <!-- Left Geometric Cat-Eye Lens -->
                <polygon points="20,20 112,26 106,72 34,74" fill="rgba(11,37,69,0.06)" stroke="#0f172a" stroke-width="6.5" stroke-linejoin="round"/>
                <!-- Right Geometric Cat-Eye Lens -->
                <polygon points="240,20 148,26 154,72 226,74" fill="rgba(11,37,69,0.06)" stroke="#0f172a" stroke-width="6.5" stroke-linejoin="round"/>
                <!-- Sharp Bridge -->
                <line x1="112" y1="32" x2="148" y2="32" stroke="#0f172a" stroke-width="6"/>
                <!-- Hinges -->
                <rect x="10" y="22" width="10" height="6" fill="#0f172a"/>
                <rect x="240" y="22" width="10" height="6" fill="#0f172a"/>
                <!-- Specular Shine -->
                <line x1="40" y1="34" x2="58" y2="58" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.75"/>
                <line x1="168" y1="34" x2="186" y2="58" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.75"/>
              </svg>
            </div>
            <svg viewBox="0 0 220 44" class="w-40 h-9 mx-auto" aria-hidden="true">
              <text x="110" y="32" text-anchor="middle" fill="#0B2545" font-family="Playfair Display, Georgia, serif" font-size="30" font-weight="700" letter-spacing="7">PRADA</text>
            </svg>
            <p class="text-xs text-slate-500 mt-1">Geometric Acetate Optical</p>
          </button>

          <!-- COACH: Rose-Gold Metal Rim -->
          <button
            type="button"
            onclick="openBrandModal('COACH')"
            class="brand-card glass-card rounded-3xl p-6 shadow-md hover:shadow-2xl hover:border-brand-gold transition-all text-center group"
            aria-label="View COACH spectacles details"
          >
            <div class="bg-gradient-to-b from-slate-50 to-white rounded-2xl p-4 mb-4 border border-slate-100">
              <svg class="frame-svg w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <!-- Left Round-Oval Metal Lens -->
                <ellipse cx="70" cy="46" rx="44" ry="30" fill="rgba(184,74,98,0.06)" stroke="#B76E79" stroke-width="4"/>
                <!-- Right Round-Oval Metal Lens -->
                <ellipse cx="190" cy="46" rx="44" ry="30" fill="rgba(184,74,98,0.06)" stroke="#B76E79" stroke-width="4"/>
                <!-- Delicate Bridge -->
                <path d="M114 40 Q130 28 146 40" stroke="#B76E79" stroke-width="3.5" fill="none"/>
                <!-- Temples -->
                <line x1="12" y1="36" x2="27" y2="36" stroke="#B76E79" stroke-width="3.5" stroke-linecap="round"/>
                <line x1="233" y1="36" x2="248" y2="36" stroke="#B76E79" stroke-width="3.5" stroke-linecap="round"/>
                <!-- Specular Shine -->
                <line x1="48" y1="30" x2="64" y2="54" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round" opacity="0.8"/>
                <line x1="168" y1="30" x2="184" y2="54" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round" opacity="0.8"/>
              </svg>
            </div>
            <svg viewBox="0 0 220 44" class="w-40 h-9 mx-auto" aria-hidden="true">
              <text x="110" y="31" text-anchor="middle" fill="#0B2545" font-family="Poppins, sans-serif" font-size="28" font-weight="700" letter-spacing="8">COACH</text>
            </svg>
            <p class="text-xs text-slate-500 mt-1">Rose-Gold Minimalist Metal</p>
          </button>

          <!-- RAY-BAN: Classic Wayfarer -->
          <button
            type="button"
            onclick="openBrandModal('RAY-BAN')"
            class="brand-card glass-card rounded-3xl p-6 shadow-md hover:shadow-2xl hover:border-brand-gold transition-all text-center group"
            aria-label="View RAY-BAN spectacles details"
          >
            <div class="bg-gradient-to-b from-slate-50 to-white rounded-2xl p-4 mb-4 border border-slate-100">
              <svg class="frame-svg w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <!-- Left Wayfarer Lens -->
                <path d="M22 24 C22 18 112 18 114 28 C115 58 98 76 68 76 C38 76 22 58 22 24 Z" fill="rgba(19,78,111,0.12)" stroke="#111827" stroke-width="6.5"/>
                <!-- Right Wayfarer Lens -->
                <path d="M238 24 C238 18 148 18 146 28 C145 58 162 76 192 76 C222 76 238 58 238 24 Z" fill="rgba(19,78,111,0.12)" stroke="#111827" stroke-width="6.5"/>
                <!-- Bridge -->
                <path d="M114 28 Q130 22 146 28" stroke="#111827" stroke-width="6" fill="none"/>
                <!-- Signature Silver Rivets -->
                <circle cx="32" cy="27" r="2.2" fill="#E5E7EB"/>
                <circle cx="228" cy="27" r="2.2" fill="#E5E7EB"/>
                <!-- Specular Shine -->
                <line x1="42" y1="32" x2="60" y2="56" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.7"/>
                <line x1="168" y1="32" x2="186" y2="56" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.7"/>
              </svg>
            </div>
            <svg viewBox="0 0 220 44" class="w-40 h-9 mx-auto" aria-hidden="true">
              <text x="110" y="34" text-anchor="middle" fill="#B91C1C" font-family="Great Vibes, cursive" font-size="38" font-weight="600">Ray-Ban</text>
            </svg>
            <p class="text-xs text-slate-500 mt-1">Classic Wayfarer Optical</p>
          </button>

          <!-- BVLGARI: Jewel-Accented Oval -->
          <button
            type="button"
            onclick="openBrandModal('BVLGARI')"
            class="brand-card glass-card rounded-3xl p-6 shadow-md hover:shadow-2xl hover:border-brand-gold transition-all text-center group"
            aria-label="View BVLGARI spectacles details"
          >
            <div class="bg-gradient-to-b from-slate-50 to-white rounded-2xl p-4 mb-4 border border-slate-100">
              <svg class="frame-svg w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <!-- Left Sculpted Oval -->
                <ellipse cx="70" cy="46" rx="45" ry="27" fill="rgba(197,160,89,0.08)" stroke="#0B2545" stroke-width="5"/>
                <!-- Right Sculpted Oval -->
                <ellipse cx="190" cy="46" rx="45" ry="27" fill="rgba(197,160,89,0.08)" stroke="#0B2545" stroke-width="5"/>
                <!-- Gold Bridge -->
                <path d="M115 44 Q130 34 145 44" stroke="#C5A059" stroke-width="4" fill="none"/>
                <!-- Gold Jewel Temple Accents -->
                <circle cx="20" cy="40" r="5" fill="#C5A059"/>
                <circle cx="20" cy="40" r="2.2" fill="#FFFFFF"/>
                <circle cx="240" cy="40" r="5" fill="#C5A059"/>
                <circle cx="240" cy="40" r="2.2" fill="#FFFFFF"/>
                <!-- Specular Shine -->
                <line x1="48" y1="32" x2="66" y2="54" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round" opacity="0.75"/>
                <line x1="168" y1="32" x2="186" y2="54" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round" opacity="0.75"/>
              </svg>
            </div>
            <svg viewBox="0 0 220 44" class="w-40 h-9 mx-auto" aria-hidden="true">
              <text x="110" y="31" text-anchor="middle" fill="#0B2545" font-family="Playfair Display, Georgia, serif" font-size="27" font-weight="600" letter-spacing="6">BVLGARI</text>
            </svg>
            <p class="text-xs text-slate-500 mt-1">Jewel-Accented Oval Optical</p>
          </button>

          <!-- OAKLEY: Sporty Wraparound -->
          <button
            type="button"
            onclick="openBrandModal('OAKLEY')"
            class="brand-card glass-card rounded-3xl p-6 shadow-md hover:shadow-2xl hover:border-brand-gold transition-all text-center group"
            aria-label="View OAKLEY spectacles details"
          >
            <div class="bg-gradient-to-b from-slate-50 to-white rounded-2xl p-4 mb-4 border border-slate-100">
              <svg class="frame-svg w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <!-- Left Sporty Semi-Rimless Lens -->
                <path d="M18 32 Q68 18 118 34 L112 66 Q66 76 26 60 Z" fill="rgba(19,78,111,0.14)" stroke="#111827" stroke-width="5.5" stroke-linejoin="round"/>
                <!-- Right Sporty Semi-Rimless Lens -->
                <path d="M242 32 Q192 18 142 34 L148 66 Q194 76 234 60 Z" fill="rgba(19,78,111,0.14)" stroke="#111827" stroke-width="5.5" stroke-linejoin="round"/>
                <!-- Aerodynamic Bridge -->
                <path d="M118 34 Q130 28 142 34" stroke="#111827" stroke-width="6" fill="none"/>
                <!-- Teal Sport Accents -->
                <rect x="10" y="34" width="10" height="6" rx="2" fill="#134E6F"/>
                <rect x="240" y="34" width="10" height="6" rx="2" fill="#134E6F"/>
                <!-- Specular Shine -->
                <line x1="42" y1="36" x2="62" y2="56" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.7"/>
                <line x1="166" y1="36" x2="186" y2="56" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.7"/>
              </svg>
            </div>
            <svg viewBox="0 0 220 44" class="w-44 h-9 mx-auto" aria-hidden="true">
              <ellipse cx="44" cy="22" rx="16" ry="7" fill="none" stroke="#0B2545" stroke-width="4"/>
              <text x="136" y="29" text-anchor="middle" fill="#0B2545" font-family="Poppins, sans-serif" font-size="22" font-weight="800" font-style="italic" letter-spacing="2">OAKLEY</text>
            </svg>
            <p class="text-xs text-slate-500 mt-1">Sport Performance Wraparound</p>
          </button>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== 6. FOOTER / CONTACT SECTION ==================== -->
  <footer id="contact" class="bg-brand-navy text-white border-t-4 border-brand-gold">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-10 items-start">
        <!-- Left Side: Location & Operating Hours -->
        <div class="space-y-5">
          <div class="flex items-start gap-3.5">
            <svg class="w-6 h-6 text-brand-gold flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
            </svg>
            <div>
              <h3 class="font-semibold text-base text-white">Location <span class="text-xs font-normal text-slate-300"></span></h3>
              <p class="text-slate-200 text-sm sm:text-base mt-1">Bukit Bunga,Kelantan, Malaysia</p>
            </div>
          </div>

          <div class="flex items-start gap-3.5">
            <svg class="w-6 h-6 text-brand-gold flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="12" cy="12" r="9"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 7v5l3 3"/>
            </svg>
            <div>
              <h3 class="font-semibold text-base text-white">Operating Hours</h3>
              <p class="text-slate-200 text-sm sm:text-base mt-1">Mon &ndash; Sat: 10:00 AM &ndash; 8:00 PM<br />Sun: 11:00 AM &ndash; 6:00 PM</p>
            </div>
          </div>
        </div>

        <!-- Right Side: Email & Contact Number -->
        <div class="space-y-5 md:justify-self-end">
          <div class="flex items-start gap-3.5">
            <svg class="w-6 h-6 text-brand-gold flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
            </svg>
            <div>
              <h3 class="font-semibold text-base text-white">Email</h3>
              <a href="mailto:hello@visionaryoptometry.example" class="text-slate-200 hover:text-brand-gold underline underline-offset-4 text-sm sm:text-base mt-1 inline-block">
                hellovisionaryoptometry@gmail.com
              </a>
            </div>
          </div>

          <div class="flex items-start gap-3.5">
            <svg class="w-6 h-6 text-brand-gold flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <div>
              <h3 class="font-semibold text-base text-white">Contact No.</h3>
              <a href="tel:+6095550198" class="text-slate-200 hover:text-brand-gold underline underline-offset-4 text-sm sm:text-base mt-1 inline-block">
                +60 9-555 0111
              </a>
            </div>
          </div>
        </div>
      </div>

    
    </div>
  </footer>

  <!-- ==================== APPOINTMENT BOOKING MODAL ==================== -->
  <div id="booking-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="booking-modal-title">
    <div class="bg-white rounded-3xl shadow-2xl max-w-lg w-full max-h-[90vh] overflow-y-auto p-6 sm:p-8 animate-modal relative">
      <button type="button" onclick="closeBookingModal()" aria-label="Close booking modal" class="absolute top-5 right-5 p-2 rounded-full text-slate-500 hover:bg-slate-100 hover:text-slate-800">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>

      <div id="booking-form-view">
        <h3 id="booking-modal-title" class="text-2xl font-bold text-brand-navy">Book an Appointment</h3>
        <p class="text-sm text-slate-600 mt-1">Schedule your visit with our Bukit Bunga optometrists. No online payment required.</p>

        <form id="booking-form" class="mt-6 space-y-4" novalidate>
          <div>
            <label for="book-service" class="block text-sm font-semibold text-slate-700 mb-1">Select Service *</label>
            <select id="book-service" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20">
              <option value="Personalised Spectacle Prescription">Personalised Spectacle Prescription</option>
              <option value="Vision Therapy">Vision Therapy</option>
              <option value="Contact Lenses Fitting">Contact Lenses Fitting</option>
              <option value="Ocular Health Exam">Ocular Health Exam</option>
              <option value="Eyewear Frame Fitting">Eyewear Frame Fitting</option>
            </select>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="book-date" class="block text-sm font-semibold text-slate-700 mb-1">Preferred Date *</label>
              <input type="date" id="book-date" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20" />
            </div>
            <div>
              <label for="book-time" class="block text-sm font-semibold text-slate-700 mb-1">Time Slot *</label>
              <select id="book-time" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20">
                <option value="10:30 AM">10:30 AM</option>
                <option value="12:00 PM">12:00 PM</option>
                <option value="2:30 PM">2:30 PM</option>
                <option value="4:00 PM">4:00 PM</option>
                <option value="6:00 PM">6:00 PM</option>
              </select>
            </div>
          </div>

          <div>
            <label for="book-name" class="block text-sm font-semibold text-slate-700 mb-1">Full Name *</label>
            <input type="text" id="book-name" placeholder="e.g., Nur Aina binti Rahman" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20" />
          </div>

          <div>
            <label for="book-contact" class="block text-sm font-semibold text-slate-700 mb-1">Phone Number or Email *</label>
            <input type="text" id="book-contact" placeholder="e.g., 012-345 6789" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20" />
          </div>

          <div>
            <label for="book-notes" class="block text-sm font-semibold text-slate-700 mb-1">Additional Notes (Optional)</label>
            <textarea id="book-notes" rows="2" placeholder="Current symptoms, preferred brand, etc." class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20"></textarea>
          </div>

          <p id="booking-error" class="hidden text-sm font-medium text-red-600 bg-red-50 border border-red-200 rounded-lg px-3 py-2"></p>

          <button type="submit" class="w-full py-3 rounded-full text-sm font-semibold text-white bg-gradient-to-r from-brand-navy to-brand-teal hover:from-brand-teal hover:to-brand-navy shadow-md transition-all">
            Confirm Appointment Request
          </button>
        </form>
      </div>

      <div id="booking-confirm-view" class="hidden text-center space-y-4 py-4">
        <div class="w-16 h-16 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto">
          <svg class="w-9 h-9" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
        </div>
        <h3 class="text-2xl font-bold text-brand-navy">Booking Received!</h3>
        <p class="text-sm text-slate-600">Below is your demo confirmation summary (no data is transmitted externally).</p>
        <div id="booking-summary" class="text-left bg-brand-ice rounded-2xl p-4 text-sm space-y-1.5 text-slate-700 border border-brand-navy/10"></div>
        <button type="button" onclick="closeBookingModal()" class="mt-2 px-8 py-2.5 rounded-full text-sm font-semibold text-white bg-brand-navy hover:bg-brand-teal">
          Done
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== SERVICE DETAIL MODAL ==================== -->
  <div id="service-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="service-modal-title">
    <div class="bg-white rounded-3xl shadow-2xl max-w-md w-full p-6 sm:p-8 animate-modal relative">
      <button type="button" onclick="closeServiceModal()" aria-label="Close service modal" class="absolute top-5 right-5 p-2 rounded-full text-slate-500 hover:bg-slate-100">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
      <span id="service-modal-duration" class="inline-block text-xs font-semibold uppercase tracking-wider text-brand-navy bg-brand-goldLight px-3 py-1 rounded-full"></span>
      <h3 id="service-modal-title" class="text-2xl font-bold text-brand-navy mt-3"></h3>
      <p id="service-modal-desc" class="text-sm text-slate-600 mt-3 leading-relaxed"></p>
      <div class="mt-4">
        <h4 class="text-sm font-bold text-brand-navy mb-2">What to Expect:</h4>
        <ul id="service-modal-list" class="space-y-1.5 text-sm text-slate-700 list-disc pl-5"></ul>
      </div>
      <button id="service-modal-book-btn" type="button" class="mt-6 w-full py-3 rounded-full text-sm font-semibold text-white bg-gradient-to-r from-brand-navy to-brand-teal hover:from-brand-teal hover:to-brand-navy shadow-md transition-all">
        Book This Service
      </button>
    </div>
  </div>

  <!-- ==================== BRAND PREVIEW MODAL ==================== -->
  <div id="brand-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="brand-modal-title">
    <div class="bg-white rounded-3xl shadow-2xl max-w-md w-full p-6 sm:p-8 animate-modal relative">
      <button type="button" onclick="closeBrandModal()" aria-label="Close brand modal" class="absolute top-5 right-5 p-2 rounded-full text-slate-500 hover:bg-slate-100">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
      <div id="brand-modal-frame" class="bg-brand-ice rounded-2xl p-4 mb-4 border border-brand-navy/10"></div>
      <h3 id="brand-modal-title" class="text-2xl font-serif font-bold text-brand-navy tracking-wider"></h3>
      <p id="brand-modal-desc" class="text-sm text-slate-600 mt-2"></p>
      <div class="mt-4 pt-3 border-t border-slate-100">
        <p class="text-xs font-semibold uppercase tracking-wider text-brand-teal mb-2">Available Frame Specs:</p>
        <ul id="brand-modal-styles" class="space-y-1.5 text-sm text-slate-700"></ul>
      </div>
      <button type="button" id="brand-modal-book-btn" class="mt-6 w-full py-3 rounded-full text-sm font-semibold text-white bg-gradient-to-r from-brand-navy to-brand-teal hover:from-brand-teal hover:to-brand-navy shadow-md transition-all">
        Book a Fitting
      </button>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT INTERACTIVITY ==================== -->
  <script>
    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    const iconOpen = document.getElementById('menu-icon-open');
    const iconClose = document.getElementById('menu-icon-close');

    function toggleMobileMenu() {
      const isHidden = mobileMenu.classList.contains('hidden');
      mobileMenu.classList.toggle('hidden', !isHidden);
      iconOpen.classList.toggle('hidden', isHidden);
      iconClose.classList.toggle('hidden', !isHidden);
      mobileMenuBtn.setAttribute('aria-expanded', String(isHidden));
    }
    mobileMenuBtn.addEventListener('click', toggleMobileMenu);
    document.querySelectorAll('.mobile-link').forEach(link => {
      link.addEventListener('click', () => {
        if (!mobileMenu.classList.contains('hidden')) toggleMobileMenu();
      });
    });

    // Set default minimum date to today for booking form
    const bookDateInput = document.getElementById('book-date');
    const todayStr = new Date().toISOString().split('T')[0];
    bookDateInput.min = todayStr;
    bookDateInput.value = todayStr;

    // Booking Modal Controls
    const bookingModal = document.getElementById('booking-modal');
    const bookingFormView = document.getElementById('booking-form-view');
    const bookingConfirmView = document.getElementById('booking-confirm-view');
    const bookingForm = document.getElementById('booking-form');
    const bookingError = document.getElementById('booking-error');
    const bookServiceSelect = document.getElementById('book-service');
    const bookNotesInput = document.getElementById('book-notes');

    function openBookingModal(preselectService, prefillNote) {
      if (preselectService) bookServiceSelect.value = preselectService;
      if (prefillNote) bookNotesInput.value = prefillNote;
      bookingFormView.classList.remove('hidden');
      bookingConfirmView.classList.add('hidden');
      bookingError.classList.add('hidden');
      bookingModal.classList.remove('hidden');
      bookingModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeBookingModal() {
      bookingModal.classList.add('hidden');
      bookingModal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    bookingForm.addEventListener('submit', function(e) {
      e.preventDefault();
      const service = bookServiceSelect.value;
      const date = bookDateInput.value;
      const time = document.getElementById('book-time').value;
      const name = document.getElementById('book-name').value.trim();
      const contact = document.getElementById('book-contact').value.trim();
      const notes = bookNotesInput.value.trim();

      if (!name || !contact || !date) {
        bookingError.textContent = 'Please fill in your name, contact details, and preferred date.';
        bookingError.classList.remove('hidden');
        return;
      }

      const refNum = 'VSC-2026-' + Math.floor(1000 + Math.random() * 9000);
      document.getElementById('booking-summary').innerHTML = `
        <p><strong>Reference:</strong> <span class="text-brand-teal font-bold">${refNum}</span></p>
        <p><strong>Patient:</strong> ${name}</p>
        <p><strong>Service:</strong> ${service}</p>
        <p><strong>Date &amp; Time:</strong> ${date} at ${time}</p>
        <p><strong>Contact:</strong> ${contact}</p>
        ${notes ? `<p><strong>Notes:</strong> ${notes}</p>` : ''}
      `;

      bookingFormView.classList.add('hidden');
      bookingConfirmView.classList.remove('hidden');
      bookingForm.reset();
      bookDateInput.value = todayStr;
    });

    // Service Detail Modal Data & Controls
    const serviceData = {
      spectacle: {
        title: 'Personalised Spectacle Prescription',
        duration: 'Approx. 30 – 45 mins',
        bookingValue: 'Personalised Spectacle Prescription',
        desc: 'We go beyond a quick computerised check to determine the exact lens power and design that gives you crisp, comfortable vision all day.',
        items: [
          'Detailed visual acuity & binocular refraction assessment',
          'Discussion of digital screen habits & occupational needs',
          'Lens recommendations: single-vision, progressive, anti-fatigue & blue-light',
          'Professional frame styling and fitting adjustments'
        ]
      },
      therapy: {
        title: 'Vision Therapy',
        duration: 'Approx. 45 mins / session',
        bookingValue: 'Vision Therapy',
        desc: 'Tailored visual training programmes designed to strengthen eye coordination, focusing flexibility, and visual comfort.',
        items: [
          'Comprehensive binocular vision & eye-tracking evaluation',
          'Guided exercises for convergence insufficiency & digital eye strain',
          'Supportive plans for paediatric amblyopia rehabilitation',
          'Progress reviews and home-based visual hygiene advice'
        ]
      },
      contact: {
        title: 'Contact Lenses',
        duration: 'Approx. 40 – 60 mins',
        bookingValue: 'Contact Lenses Fitting',
        desc: 'Find safe, breathable contact lenses precisely matched to your corneal curvature, tear film, and prescription.',
        items: [
          'Corneal measurement and tear-film evaluation',
          'Trial lens fitting for soft, toric, multifocal, or RGP lenses',
          'Hands-on insertion, removal, and hygiene coaching',
          'Scheduled follow-up checks to protect ocular health'
        ]
      },
      ocular: {
        title: 'Ocular Health Exam',
        duration: 'Approx. 30 – 45 mins',
        bookingValue: 'Ocular Health Exam',
        desc: 'Proactive screening to detect early signs of eye disease—often before noticeable symptoms appear.',
        items: [
          'Slit-lamp biomicroscopy of the anterior eye',
          'Intraocular pressure (IOP) measurement for glaucoma screening',
          'Retinal evaluation for diabetic & hypertensive changes',
          'Clear referral pathways to ophthalmologists if required'
        ]
      }
    };

    const serviceModal = document.getElementById('service-modal');
    function openServiceModal(key) {
      const data = serviceData[key];
      if (!data) return;
      document.getElementById('service-modal-title').textContent = data.title;
      document.getElementById('service-modal-duration').textContent = data.duration;
      document.getElementById('service-modal-desc').textContent = data.desc;
      document.getElementById('service-modal-list').innerHTML = data.items.map(i => `<li>${i}</li>`).join('');
      document.getElementById('service-modal-book-btn').onclick = () => {
        closeServiceModal();
        openBookingModal(data.bookingValue);
      };
      serviceModal.classList.remove('hidden');
      serviceModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeServiceModal() {
      serviceModal.classList.add('hidden');
      serviceModal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    // Brand Preview Modal Data & Controls
    const brandData = {
      'GUCCI': {
        desc: 'Bold Italian craftsmanship blending modern tortoiseshell silhouettes with signature champagne-gold detailing.',
        svg: `<svg class="w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none"><rect x="24" y="18" width="90" height="58" rx="14" fill="rgba(197,160,89,0.08)" stroke="#4B2E1E" stroke-width="7"/><rect x="146" y="18" width="90" height="58" rx="14" fill="rgba(197,160,89,0.08)" stroke="#4B2E1E" stroke-width="7"/><path d="M114 36 Q130 26 146 36" stroke="#4B2E1E" stroke-width="6" fill="none"/><rect x="12" y="28" width="12" height="5" rx="2" fill="#C5A059"/><rect x="236" y="28" width="12" height="5" rx="2" fill="#C5A059"/></svg>`,
        styles: ['GG Geometric Tortoiseshell Acetate', 'Lens: Single-vision, Progressive & Blue-light', 'Bridge Fit: Universal / Asian-fit nose pads']
      },
      'PRADA': {
        desc: 'Refined architectural lines and sleek lightweight black acetate frames for everyday sophistication.',
        svg: `<svg class="w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none"><polygon points="20,20 112,26 106,72 34,74" fill="rgba(11,37,69,0.06)" stroke="#0f172a" stroke-width="6.5" stroke-linejoin="round"/><polygon points="240,20 148,26 154,72 226,74" fill="rgba(11,37,69,0.06)" stroke="#0f172a" stroke-width="6.5" stroke-linejoin="round"/><line x1="112" y1="32" x2="148" y2="32" stroke="#0f172a" stroke-width="6"/></svg>`,
        styles: ['Prada Symbole Geometric Acetate', 'Lens: High-index ultra-thin compatible', 'Material: Hypoallergenic Italian acetate']
      },
      'COACH': {
        desc: 'Accessible luxury featuring delicate rose-gold rims and featherlight all-day comfort.',
        svg: `<svg class="w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none"><ellipse cx="70" cy="46" rx="44" ry="30" fill="rgba(184,74,98,0.06)" stroke="#B76E79" stroke-width="4"/><ellipse cx="190" cy="46" rx="44" ry="30" fill="rgba(184,74,98,0.06)" stroke="#B76E79" stroke-width="4"/><path d="M114 40 Q130 28 146 40" stroke="#B76E79" stroke-width="3.5" fill="none"/></svg>`,
        styles: ['Coach Rose-Gold Slim Metal Oval', 'Lens: Photochromic (Transitions) ready', 'Weight: Ultra-light titanium alloy']
      },
      'RAY-BAN': {
        desc: 'Iconic Wayfarer eyewear engineered for timeless style, durability, and crisp visual clarity.',
        svg: `<svg class="w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none"><path d="M22 24 C22 18 112 18 114 28 C115 58 98 76 68 76 C38 76 22 58 22 24 Z" fill="rgba(19,78,111,0.12)" stroke="#111827" stroke-width="6.5"/><path d="M238 24 C238 18 148 18 146 28 C145 58 162 76 192 76 C222 76 238 58 238 24 Z" fill="rgba(19,78,111,0.12)" stroke="#111827" stroke-width="6.5"/><path d="M114 28 Q130 22 146 28" stroke="#111827" stroke-width="6" fill="none"/></svg>`,
        styles: ['Ray-Ban Classic Wayfarer Ease', 'Lens: Genuine Ray-Ban RX & Polarized Sun', 'Durability: Spring-hinged classic rivets']
      },
      'BVLGARI': {
        desc: 'Jewellery-inspired frames showcasing sculpted contours and radiant gold temple accents.',
        svg: `<svg class="w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none"><ellipse cx="70" cy="46" rx="45" ry="27" fill="rgba(197,160,89,0.08)" stroke="#0B2545" stroke-width="5"/><ellipse cx="190" cy="46" rx="45" ry="27" fill="rgba(197,160,89,0.08)" stroke="#0B2545" stroke-width="5"/><path d="M115 44 Q130 34 145 44" stroke="#C5A059" stroke-width="4" fill="none"/><circle cx="20" cy="40" r="5" fill="#C5A059"/><circle cx="240" cy="40" r="5" fill="#C5A059"/></svg>`,
        styles: ['Bvlgari Jewel-Accented Sculpted Oval', 'Lens: Anti-reflective digital comfort', 'Finish: Deep navy with 18k-gold-tone trim']
      },
      'OAKLEY': {
        desc: 'High-performance sporty wraparound frames engineered for active lifestyles and secure grip.',
        svg: `<svg class="w-full h-24 mx-auto" viewBox="0 0 260 90" fill="none"><path d="M18 32 Q68 18 118 34 L112 66 Q66 76 26 60 Z" fill="rgba(19,78,111,0.14)" stroke="#111827" stroke-width="5.5" stroke-linejoin="round"/><path d="M242 32 Q192 18 142 34 L148 66 Q194 76 234 60 Z" fill="rgba(19,78,111,0.14)" stroke="#111827" stroke-width="5.5" stroke-linejoin="round"/><path d="M118 34 Q130 28 142 34" stroke="#111827" stroke-width="6" fill="none"/></svg>`,
        styles: ['Oakley O-Matter Wraparound Optical', 'Lens: Impact-resistant polycarbonate RX', 'Grip: Unobtainium® non-slip earsocks']
      }
    };

    const brandModal = document.getElementById('brand-modal');
    function openBrandModal(brand) {
      const info = brandData[brand];
      if (!info) return;
      document.getElementById('brand-modal-frame').innerHTML = info.svg;
      document.getElementById('brand-modal-title').textContent = brand;
      document.getElementById('brand-modal-desc').textContent = info.desc;
      document.getElementById('brand-modal-styles').innerHTML = info.styles
        .map(s => `<li class="flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-brand-gold flex-shrink-0"></span><span>${s}</span></li>`)
        .join('');
      document.getElementById('brand-modal-book-btn').onclick = () => {
        closeBrandModal();
        openBookingModal('Eyewear Frame Fitting', `Interested in trying ${brand} frames.`);
      };
      brandModal.classList.remove('hidden');
      brandModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeBrandModal() {
      brandModal.classList.add('hidden');
      brandModal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    // Close modals on Escape key or backdrop click
    [bookingModal, serviceModal, brandModal].forEach(modal => {
      modal.addEventListener('click', (e) => {
        if (e.target === modal) {
          modal.classList.add('hidden');
          modal.classList.remove('flex');
          document.body.style.overflow = '';
        }
      });
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeBookingModal();
        closeServiceModal();
        closeBrandModal();
      }
    });
  </script>
</body>
</html>



