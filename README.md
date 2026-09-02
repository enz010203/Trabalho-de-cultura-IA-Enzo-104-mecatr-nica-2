Trabalho de Cultura IA, 
Integrante: Enzo Di Siqueira 
Turma: 104
Curso:Mecatrônica 
Tema: O que é mecatrônica 
    <!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mecatrônica · A Engenharia que Move o Futuro</title>
    <!-- Fonts & Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" />
    <style>
        /* ---------- RESET & BASE ---------- */
        *,
        *::before,
        *::after {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #0b1f35;
            --primary-light: #1a3550;
            --accent: #00c9b7;
            --accent-dark: #00a89a;
            --accent-glow: rgba(0, 201, 183, 0.25);
            --text-light: #eef5fb;
            --text-muted: #b0c9dd;
            --bg-dark: #081623;
            --card-bg: rgba(255, 255, 255, 0.05);
            --border-glow: rgba(0, 201, 183, 0.15);
            --radius: 20px;
            --shadow: 0 20px 40px -12px rgba(0, 0, 0, 0.6);
            --transition: 0.35s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: var(--bg-dark);
            color: var(--text-light);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* ---------- SCROLLBAR ---------- */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--primary);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--accent);
            border-radius: 12px;
        }

        /* ---------- UTILITY ---------- */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        .section-tag {
            display: inline-block;
            font-size: 0.75rem;
            font-weight: 600;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--accent);
            background: rgba(0, 201, 183, 0.12);
            padding: 4px 16px;
            border-radius: 40px;
            margin-bottom: 12px;
            border: 1px solid rgba(0, 201, 183, 0.15);
        }

        .section-title {
            font-size: clamp(2rem, 4.5vw, 3.2rem);
            font-weight: 800;
            line-height: 1.15;
            letter-spacing: -0.02em;
            margin-bottom: 16px;
        }
        .section-title .highlight {
            color: var(--accent);
        }

        .section-sub {
            font-size: 1.1rem;
            color: var(--text-muted);
            max-width: 680px;
            line-height: 1.7;
        }

        /* ---------- GLOW ORB (background) ---------- */
        .orb {
            position: fixed;
            border-radius: 50%;
            filter: blur(120px);
            pointer-events: none;
            z-index: 0;
            opacity: 0.3;
        }
        .orb--1 {
            width: 600px;
            height: 600px;
            top: -200px;
            right: -200px;
            background: radial-gradient(circle, rgba(0, 201, 183, 0.2), transparent 70%);
        }
        .orb--2 {
            width: 500px;
            height: 500px;
            bottom: -150px;
            left: -150px;
            background: radial-gradient(circle, rgba(0, 150, 255, 0.12), transparent 70%);
        }

        /* ---------- HEADER / NAV ---------- */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            backdrop-filter: blur(16px) saturate(1.4);
            background: rgba(8, 22, 35, 0.7);
            border-bottom: 1px solid rgba(255, 255, 255, 0.04);
            transition: var(--transition);
        }
        .header.scrolled {
            background: rgba(8, 22, 35, 0.92);
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.5);
        }

        .header .container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 70px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 800;
            font-size: 1.25rem;
            letter-spacing: -0.02em;
            color: #fff;
            text-decoration: none;
        }
        .logo i {
            color: var(--accent);
            font-size: 1.6rem;
        }
        .logo span {
            color: var(--accent);
        }

        .nav-links {
            display: flex;
            gap: 28px;
            list-style: none;
            align-items: center;
        }
        .nav-links a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent);
            transition: var(--transition);
        }
        .nav-links a:hover {
            color: #fff;
        }
        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-cta {
            background: var(--accent);
            color: #081623 !important;
            padding: 8px 20px;
            border-radius: 40px;
            font-weight: 600 !important;
            transition: var(--transition);
        }
        .nav-cta::after {
            display: none !important;
        }
        .nav-cta:hover {
            background: var(--accent-dark);
            transform: scale(1.03);
            color: #081623 !important;
        }

        .menu-toggle {
            display: none;
            flex-direction: column;
            gap: 5px;
            background: none;
            border: none;
            cursor: pointer;
            padding: 4px;
        }
        .menu-toggle span {
            display: block;
            width: 26px;
            height: 2.5px;
            background: #fff;
            border-radius: 4px;
            transition: var(--transition);
        }

        /* ---------- HERO ---------- */
        .hero {
            position: relative;
            z-index: 1;
            padding: 140px 0 80px;
            min-height: 100vh;
            display: flex;
            align-items: center;
        }
        .hero .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }
        .hero-content {
            position: relative;
            z-index: 2;
        }
        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(0, 201, 183, 0.12);
            border: 1px solid rgba(0, 201, 183, 0.2);
            padding: 6px 18px 6px 12px;
            border-radius: 60px;
            font-size: 0.8rem;
            font-weight: 500;
            color: var(--accent);
            margin-bottom: 24px;
        }
        .hero-badge i {
            font-size: 0.9rem;
        }

        .hero h1 {
            font-size: clamp(2.8rem, 6vw, 4.6rem);
            font-weight: 800;
            line-height: 1.05;
            letter-spacing: -0.03em;
            margin-bottom: 20px;
        }
        .hero h1 .highlight {
            color: var(--accent);
            position: relative;
        }
        .hero h1 .highlight::after {
            content: '';
            position: absolute;
            bottom: 4px;
            left: 0;
            right: 0;
            height: 10px;
            background: rgba(0, 201, 183, 0.2);
            border-radius: 4px;
            z-index: -1;
        }

        .hero p {
            font-size: 1.15rem;
            color: var(--text-muted);
            max-width: 540px;
            line-height: 1.8;
            margin-bottom: 36px;
        }

        .hero-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 16px;
        }
        .btn-primary {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: var(--accent);
            color: #081623;
            font-weight: 600;
            padding: 14px 34px;
            border-radius: 60px;
            text-decoration: none;
            transition: var(--transition);
            border: none;
            font-size: 1rem;
            cursor: pointer;
        }
        .btn-primary:hover {
            background: var(--accent-dark);
            transform: translateY(-2px);
            box-shadow: 0 12px 32px -8px rgba(0, 201, 183, 0.35);
        }

        .btn-outline {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: transparent;
            color: #fff;
            font-weight: 500;
            padding: 14px 34px;
            border-radius: 60px;
            text-decoration: none;
            border: 1.5px solid rgba(255, 255, 255, 0.15);
            transition: var(--transition);
            font-size: 1rem;
        }
        .btn-outline:hover {
            border-color: var(--accent);
            color: var(--accent);
            transform: translateY(-2px);
        }

        /* Hero visual */
        .hero-visual {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .hero-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 16px;
            width: 100%;
            max-width: 460px;
        }
        .hero-grid .card-icon {
            background: rgba(255, 255, 255, 0.04);
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.06);
            border-radius: var(--radius);
            padding: 24px 16px;
            text-align: center;
            transition: var(--transition);
            cursor: default;
        }
        .hero-grid .card-icon:hover {
            background: rgba(0, 201, 183, 0.08);
            border-color: rgba(0, 201, 183, 0.2);
            transform: translateY(-4px);
        }
        .hero-grid .card-icon i {
            font-size: 2.4rem;
            color: var(--accent);
            margin-bottom: 8px;
        }
        .hero-grid .card-icon h4 {
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 0.3px;
        }
        .hero-grid .card-icon p {
            font-size: 0.7rem;
            color: var(--text-muted);
            margin-top: 4px;
        }

        /* ---------- SECTION COMMON ---------- */
        section {
            position: relative;
            z-index: 1;
            padding: 80px 0;
        }

        .section-header {
            margin-bottom: 48px;
        }

        /* ---------- BASES ---------- */
        .bases-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 24px;
            margin-top: 12px;
        }
        .base-card {
            background: var(--card-bg);
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: var(--radius);
            padding: 32px 24px;
            transition: var(--transition);
            text-align: center;
        }
        .base-card:hover {
            background: rgba(255, 255, 255, 0.07);
            border-color: rgba(0, 201, 183, 0.15);
            transform: translateY(-6px);
            box-shadow: var(--shadow);
        }
        .base-card .icon-wrap {
            width: 64px;
            height: 64px;
            border-radius: 50%;
            background: rgba(0, 201, 183, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 16px;
            font-size: 1.8rem;
            color: var(--accent);
        }
        .base-card h3 {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 8px;
        }
        .base-card p {
            font-size: 0.92rem;
            color: var(--text-muted);
            line-height: 1.6;
        }

        /* ---------- HOW IT WORKS ---------- */
        .how-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 48px;
            align-items: center;
        }
        .how-steps {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }
        .step {
            display: flex;
            gap: 18px;
            align-items: flex-start;
        }
        .step-num {
            flex-shrink: 0;
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: rgba(0, 201, 183, 0.12);
            border: 1px solid rgba(0, 201, 183, 0.2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: var(--accent);
            font-size: 1rem;
        }
        .step-content h4 {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 4px;
        }
        .step-content p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        .how-visual {
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: var(--radius);
            padding: 32px;
            text-align: center;
            backdrop-filter: blur(4px);
        }
        .how-visual .cycle {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 16px 30px;
            margin: 20px 0;
        }
        .how-visual .cycle-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
        }
        .how-visual .cycle-item i {
            font-size: 2.2rem;
            color: var(--accent);
        }
        .how-visual .cycle-item span {
            font-size: 0.8rem;
            font-weight: 500;
            color: var(--text-muted);
        }
        .how-visual .arrow-row {
            display: flex;
            justify-content: center;
            gap: 12px;
            color: var(--text-muted);
            font-size: 0.9rem;
            margin: 8px 0;
        }

        /* ---------- PRESENCE ---------- */
        .presence-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }
        .presence-item {
            background: var(--card-bg);
            border: 1px solid rgba(255, 255, 255, 0.04);
            border-radius: var(--radius);
            padding: 24px 20px;
            text-align: center;
            transition: var(--transition);
        }
        .presence-item:hover {
            background: rgba(255, 255, 255, 0.06);
            border-color: rgba(0, 201, 183, 0.1);
            transform: translateY(-4px);
        }
        .presence-item i {
            font-size: 2rem;
            color: var(--accent);
            margin-bottom: 10px;
        }
        .presence-item h4 {
            font-size: 0.95rem;
            font-weight: 600;
        }
        .presence-item p {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-top: 4px;
        }

        /* ---------- STRATEGIC / PROFESSIONAL ---------- */
        .strat-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }
        .strat-text p {
            color: var(--text-muted);
            font-size: 1.05rem;
            line-height: 1.8;
            margin-bottom: 16px;
        }
        .strat-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 16px;
        }
        .stat {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 24px 16px;
            text-align: center;
            border: 1px solid rgba(255, 255, 255, 0.04);
        }
        .stat .number {
            font-size: 2.2rem;
            font-weight: 800;
            color: var(--accent);
            line-height: 1;
        }
        .stat .label {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-top: 4px;
        }

        /* ---------- FUTURE ---------- */
        .future-box {
            background: linear-gradient(145deg, rgba(0, 201, 183, 0.06), rgba(0, 0, 0, 0.2));
            border: 1px solid rgba(0, 201, 183, 0.12);
            border-radius: var(--radius);
            padding: 48px 40px;
            text-align: center;
            max-width: 820px;
            margin: 0 auto;
            backdrop-filter: blur(4px);
        }
        .future-box h2 {
            font-size: clamp(1.8rem, 3vw, 2.6rem);
            font-weight: 700;
            margin-bottom: 16px;
        }
        .future-box p {
            color: var(--text-muted);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto 28px;
            line-height: 1.8;
        }

        /* ---------- FOOTER ---------- */
        .footer {
            position: relative;
            z-index: 1;
            border-top: 1px solid rgba(255, 255, 255, 0.04);
            padding: 32px 0;
            text-align: center;
            color: var(--text-muted);
            font-size: 0.9rem;
        }
        .footer a {
            color: var(--accent);
            text-decoration: none;
        }
        .footer .social {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 12px;
        }
        .footer .social a {
            color: var(--text-muted);
            font-size: 1.2rem;
            transition: var(--transition);
        }
        .footer .social a:hover {
            color: var(--accent);
        }

        /* ---------- RESPONSIVE ---------- */
        @media (max-width: 1024px) {
            .hero .container {
                grid-template-columns: 1fr;
                text-align: center;
            }
            .hero p {
                margin-left: auto;
                margin-right: auto;
            }
            .hero-actions {
                justify-content: center;
            }
            .hero-grid {
                max-width: 400px;
                margin: 0 auto;
            }
            .how-grid {
                grid-template-columns: 1fr;
            }
            .strat-grid {
                grid-template-columns: 1fr;
            }
            .strat-stats {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                position: fixed;
                top: 70px;
                left: 0;
                right: 0;
                background: rgba(8, 22, 35, 0.96);
                backdrop-filter: blur(16px);
                flex-direction: column;
                padding: 32px 24px;
                gap: 20px;
                border-bottom: 1px solid rgba(255, 255, 255, 0.05);
                transform: translateY(-120%);
                transition: var(--transition);
                opacity: 0;
                pointer-events: none;
            }
            .nav-links.open {
                transform: translateY(0);
                opacity: 1;
                pointer-events: all;
            }
            .menu-toggle {
                display: flex;
            }
            .hero {
                padding: 120px 0 60px;
                min-height: auto;
            }
            .hero h1 {
                font-size: 2.6rem;
            }
            .hero-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 12px;
            }
            .hero-grid .card-icon {
                padding: 16px 12px;
            }
            .hero-grid .card-icon i {
                font-size: 1.8rem;
            }
            .bases-grid {
                grid-template-columns: 1fr 1fr;
            }
            .presence-grid {
                grid-template-columns: 1fr 1fr;
            }
            .strat-stats {
                grid-template-columns: 1fr 1fr;
            }
            .future-box {
                padding: 32px 20px;
            }
            .section-title {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            .bases-grid {
                grid-template-columns: 1fr;
            }
            .presence-grid {
                grid-template-columns: 1fr;
            }
            .strat-stats {
                grid-template-columns: 1fr;
            }
            .hero-grid {
                grid-template-columns: 1fr 1fr;
            }
            .btn-primary,
            .btn-outline {
                width: 100%;
                justify-content: center;
            }
            .hero-actions {
                flex-direction: column;
                align-items: stretch;
            }
        }

        /* ---------- ANIMATIONS ---------- */
        .fade-up {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }
        .fade-up.visible {
            opacity: 1;
            transform: translateY(0);
        }
        .delay-1 {
            transition-delay: 0.1s;
        }
        .delay-2 {
            transition-delay: 0.2s;
        }
        .delay-3 {
            transition-delay: 0.3s;
        }
        .delay-4 {
            transition-delay: 0.4s;
        }
    </style>
</head>
<body>

    <!-- Background orbs -->
    <div class="orb orb--1"></div>
    <div class="orb orb--2"></div>

    <!-- ========== HEADER ========== -->
    <header class="header" id="header">
        <div class="container">
            <a href="#" class="logo">
                <i class="fas fa-microchip"></i>
                Meca<span>trônica</span>
            </a>
            <nav>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#bases">Bases</a></li>
                    <li><a href="#como-funciona">Como funciona</a></li>
                    <li><a href="#presenca">Presença</a></li>
                    <li><a href="#estrategica">Estratégia</a></li>
                    <li><a href="#futuro">Futuro</a></li>
                    <li><a href="#contato" class="nav-cta"> <i class="fas fa-rocket"></i> Explorar</a></li>
                </ul>
            </nav>
            <button class="menu-toggle" id="menuToggle" aria-label="Menu">
                <span></span><span></span><span></span>
            </button>
        </div>
    </header>

    <!-- ========== HERO ========== -->
    <section class="hero" id="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-badge">
                    <i class="fas fa-bolt"></i> Engenharia do século XXI
                </div>
                <h1>
                    Mecatrônica:<br />
                    <span class="highlight">a Engenharia que Move</span> o Futuro
                </h1>
                <p>
                    Integração perfeita entre Mecânica, Eletrônica, Computação e Automação
                    para criar sistemas inteligentes que percebem, pensam e agem.
                </p>
                <div class="hero-actions">
                    <a href="#bases" class="btn-primary">
                        <i class="fas fa-arrow-right"></i> Explorar bases
                    </a>
                    <a href="#presenca" class="btn-outline">
                        <i class="fas fa-globe"></i> Onde atua
                    </a>
                </div>
            </div>
            <div class="hero-visual">
                <div class="hero-grid">
                    <div class="card-icon">
                        <i class="fas fa-cogs"></i>
                        <h4>Mecânica</h4>
                        <p>Estrutura &amp; movimento</p>
                    </div>
                    <div class="card-icon">
                        <i class="fas fa-bolt"></i>
                        <h4>Eletrônica</h4>
                        <p>Sensores &amp; sinais</p>
                    </div>
                    <div class="card-icon">
                        <i class="fas fa-code"></i>
                        <h4>Computação</h4>
                        <p>Algoritmos &amp; IA</p>
                    </div>
                    <div class="card-icon">
                        <i class="fas fa-robot"></i>
                        <h4>Automação</h4>
                        <p>Controle &amp; ação</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ========== BASES ========== -->
    <section id="bases">
        <div class="container">
            <div class="section-header fade-up">
                <span class="section-tag">Fundamentos</span>
                <h2 class="section-title">As <span class="highlight">quatro bases</span> da Mecatrônica</h2>
                <p class="section-sub">
                    Não é só somar disciplinas — é fazê-las conversar em sincronia para criar
                    sistemas que integram o físico e o digital.
                </p>
            </div>
            <div class="bases-grid">
                <div class="base-card fade-up delay-1">
                    <div class="icon-wrap"><i class="fas fa-cogs"></i></div>
                    <h3>Mecânica</h3>
                    <p>Espinha dorsal física: estruturas, engrenagens, motores, atuadores e sistemas de transmissão que garantem movimento e resistência.</p>
                </div>
                <div class="base-card fade-up delay-2">
                    <div class="icon-wrap"><i class="fas fa-microchip"></i></div>
                    <h3>Eletrônica</h3>
                    <p>Circuitos, sensores e sistemas que captam o ambiente e convertem sinais físicos em dados processáveis — a máquina “sente”.</p>
                </div>
                <div class="base-card fade-up delay-3">
                    <div class="icon-wrap"><i class="fas fa-laptop-code"></i></div>
                    <h3>Computação</h3>
                    <p>O cérebro: algoritmos, sistemas embarcados e IA que transformam dados em decisões inteligentes e adaptativas.</p>
                </div>
                <div class="base-card fade-up delay-4">
                    <div class="icon-wrap"><i class="fas fa-sliders-h"></i></div>
                    <h3>Automação &amp; Controle</h3>
                    <p>Fecha o ciclo: atuadores executam ações físicas precisas, garantindo estabilidade, segurança e eficiência em tempo real.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ========== HOW IT WORKS ========== -->
    <section id="como-funciona" style="background: rgba(0,0,0,0.15);">
        <div class="container">
            <div class="section-header fade-up">
                <span class="section-tag">Na prática</span>
                <h2 class="section-title">Como essas áreas <span class="highlight">trabalham juntas</span></h2>
                <p class="section-sub">Um ciclo contínuo de percepção, processamento, decisão e ação — tudo em frações de segundo.</p>
            </div>
            <div class="how-grid">
                <div class="how-steps fade-up">
                    <div class="step">
                        <div class="step-num">1</div>
                        <div class="step-content">
                            <h4>Percepção</h4>
                            <p>Sensores eletrônicos captam dados do ambiente: posição, temperatura, pressão, velocidade.</p>
                        </div>
                    </div>
                    <div class="step">
                        <div class="step-num">2</div>
                        <div class="step-content">
                            <h4>Processamento</h4>
                            <p>O sistema computacional analisa os dados, aplica algoritmos e define a melhor ação.</p>
                        </div>
                    </div>
                    <div class="step">
                        <div class="step-num">3</div>
                        <div class="step-content">
                            <h4>Decisão &amp; Ação</h4>
                            <p>O controle traduz comandos em sinais elétricos que acionam motores e atuadores mecânicos.</p>
                        </div>
                    </div>
                </div>
                <div class="how-visual fade-up delay-2">
                    <div class="cycle">
                        <div class="cycle-item"><i class="fas fa-eye"></i><span>Percepção</span></div>
                        <div class="cycle-item"><i class="fas fa-brain"></i><span>Processamento</span></div>
                        <div class="cycle-item"><i class="fas fa-check-circle"></i><span>Decisão</span></div>
                        <div class="cycle-item"><i class="fas fa-hand-rock"></i><span>Ação</span></div>
                    </div>
                    <div class="arrow-row">
                        <i class="fas fa-arrow-right"></i> <i class="fas fa-arrow-right"></i> <i class="fas fa-arrow-right"></i>
                    </div>
                    <p style="color: var(--text-muted); font-size: 0.9rem; margin-top: 12px;">
                        <i class="fas fa-sync-alt" style="color: var(--accent);"></i> Ciclo completo em milissegundos
                    </p>
                    <p style="font-size: 0.9rem; color: var(--text-muted); margin-top: 8px;">
                        <strong style="color: #fff;">Exemplo:</strong> braço robótico em linha de produção — sensores, software e motores atuando em sintonia.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- ========== PRESENCE ========== -->
    <section id="presenca">
        <div class="container">
            <div class="section-header fade-up">
                <span class="section-tag">Aplicações</span>
                <h2 class="section-title">Onde a <span class="highlight">Mecatrônica</span> está presente</h2>
                <p class="section-sub">Da indústria à saúde, do automotivo ao aeroespacial — a mecatrônica é o motor silencioso da transformação digital.</p>
            </div>
            <div class="presence-grid">
                <div class="presence-item fade-up delay-1">
                    <i class="fas fa-industry"></i>
                    <h4>Indústria 4.0</h4>
                    <p>Linhas automatizadas, robótica colaborativa e visão computacional</p>
                </div>
                <div class="presence-item fade-up delay-2">
                    <i class="fas fa-car"></i>
                    <h4>Setor Automotivo</h4>
                    <p>Veículos autônomos, ADAS, controle eletrônico e eletrônica embarcada</p>
                </div>
                <div class="presence-item fade-up delay-3">
                    <i class="fas fa-heartbeat"></i>
                    <h4>Saúde</h4>
                    <p>Próteses inteligentes, exoesqueletos, cirurgias robóticas de precisão</p>
                </div>
                <div class="presence-item fade-up delay-4">
                    <i class="fas fa-rocket"></i>
                    <h4>Aeroespacial &amp; Drones</h4>
                    <p>Navegação autônoma, inspeção, agricultura de precisão e logística</p>
                </div>
                <div class="presence-item fade-up delay-1">
                    <i class="fas fa-home"></i>
                    <h4>Automação Predial</h4>
                    <p>Domótica, climatização, segurança e gestão inteligente de energia</p>
                </div>
                <div class="presence-item fade-up delay-2">
                    <i class="fas fa-cube"></i>
                    <h4>Manufatura Aditiva</h4>
                    <p>Impressão 3D industrial com precisão mecânica e controle computacional</p>
                </div>
                <div class="presence-item fade-up delay-3">
                    <i class="fas fa-robot"></i>
                    <h4>Robótica de Serviço</h4>
                    <p>Logística, limpeza, exploração espacial e submarina</p>
                </div>
                <div class="presence-item fade-up delay-4">
                    <i class="fas fa-vr-cardboard"></i>
                    <h4>Realidade Aumentada</h4>
                    <p>Interfaces homem-máquina e sistemas imersivos</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ========== STRATEGIC ========== -->
    <section id="estrategica" style="background: rgba(0,0,0,0.1);">
        <div class="container">
            <div class="strat-grid">
                <div class="strat-text fade-up">
                    <span class="section-tag">Por que é estratégica</span>
                    <h2 class="section-title">A <span class="highlight">fronteira</span> entre o físico e o digital</h2>
                    <p>
                        Empresas de todos os portes buscam eficiência, redução de custos e qualidade consistente.
                        Sistemas mecatrônicos bem projetados entregam exatamente isso, com menos intervenção humana direta.
                    </p>
                    <p>
                        Com a ascensão da IA, esses sistemas vão além de instruções programadas: aprendem com dados,
                        adaptam-se a novos cenários e tomam decisões autônomas — abrindo caminho para máquinas
                        verdadeiramente inteligentes.
                    </p>
                </div>
                <div class="strat-stats fade-up delay-2">
                    <div class="stat">
                        <div class="number">4.0</div>
                        <div class="label">Indústria 4.0</div>
                    </div>
                    <div class="stat">
                        <div class="number">+60%</div>
                        <div class="label">Eficiência operacional</div>
                    </div>
                    <div class="stat">
                        <div class="number">IA</div>
                        <div class="label">Machine learning embarcado</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ========== PROFESSIONAL ========== -->
    <section id="profissional">
        <div class="container">
            <div class="section-header fade-up">
                <span class="section-tag">O profissional</span>
                <h2 class="section-title">Pensamento <span class="highlight">sistêmico</span></h2>
                <p class="section-sub">
                    O engenheiro de mecatrônica não vê uma única disciplina — vê um sistema integrado.
                    Entende como cada decisão de projeto impacta todas as outras camadas.
                </p>
            </div>
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px,1fr)); gap:20px; margin-top:8px;">
                <div class="presence-item fade-up delay-1" style="background:var(--card-bg);">
                    <i class="fas fa-project-diagram"></i>
                    <h4>Visão integrada</h4>
                    <p>Conecta mecânica, eletrônica, software e controle</p>
                </div>
                <div class="presence-item fade-up delay-2" style="background:var(--card-bg);">
                    <i class="fas fa-users"></i>
                    <h4>Diálogo multidisciplinar</h4>
                    <p>Transita entre equipes e especialidades</p>
                </div>
                <div class="presence-item fade-up delay-3" style="background:var(--card-bg);">
                    <i class="fas fa-lightbulb"></i>
                    <h4>Resolve problemas complexos</h4>
                    <p>Não cabem em uma única especialidade</p>
                </div>
                <div class="presence-item fade-up delay-4" style="background:var(--card-bg);">
                    <i class="fas fa-chart-line"></i>
                    <h4>Alta valorização</h4>
                    <p>Um dos profissionais mais procurados do mercado</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ========== FUTURE ========== -->
    <section id="futuro" style="background: rgba(0,0,0,0.15);">
        <div class="container">
            <div class="future-box fade-up">
                <span class="section-tag" style="margin-bottom:12px;">O amanhã</span>
                <h2>O <span class="highlight">futuro é mecatrônico</span></h2>
                <p>
                    Fábricas mais inteligentes, veículos autônomos, robôs mais capazes e cidades conectadas.
                    A mecatrônica é a linguagem que permite ao mundo físico conversar com o digital —
                    transformando ideias em máquinas que <strong>sentem, pensam e agem</strong>.
                </p>
                <a href="#hero" class="btn-primary" style="display:inline-flex;">
                    <i class="fas fa-arrow-up"></i> Voltar ao início
                </a>
            </div>
        </div>
    </section>

    <!-- ========== FOOTER ========== -->
    <footer class="footer" id="contato">
        <div class="container">
            <div class="social">
                <a href="#" aria-label="GitHub"><i class="fab fa-github"></i></a>
                <a href="#" aria-label="LinkedIn"><i class="fab fa-linkedin-in"></i></a>
                <a href="#" aria-label="YouTube"><i class="fab fa-youtube"></i></a>
                <a href="#" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
            </div>
            <p>
                &copy; 2026 Mecatrônica · A Engenharia que Move o Futuro<br />
                Feito com <i class="fas fa-heart" style="color: var(--accent);"></i> para inspirar a próxima geração.
            </p>
        </div>
    </footer>

    <!-- ========== SCRIPTS ========== -->
    <script>
        // ---- Mobile menu ----
        const toggle = document.getElementById('menuToggle');
        const nav = document.getElementById('navLinks');
        toggle.addEventListener('click', () => {
            nav.classList.toggle('open');
        });
        // Close menu on link click
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => nav.classList.remove('open'));
        });

        // ---- Header scroll effect ----
        const header = document.getElementById('header');
        window.addEventListener('scroll', () => {
            header.classList.toggle('scrolled', window.scrollY > 30);
        });

        // ---- Intersection Observer: fade-up ----
        const faders = document.querySelectorAll('.fade-up');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, {
            threshold: 0.15,
            rootMargin: '0px 0px -40px 0px'
        });
        faders.forEach(el => observer.observe(el));

        // ---- Smooth anchor offset (fixed header) ----
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                const target = document.querySelector(targetId);
                if (target) {
                    e.preventDefault();
                    const offset = 80;
                    const top = target.getBoundingClientRect().top + window.scrollY - offset;
                    window.scrollTo({ top, behavior: 'smooth' });
                }
            });
        });
    </script>
</body>
</html>
