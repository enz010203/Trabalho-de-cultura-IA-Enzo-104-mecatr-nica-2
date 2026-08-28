# Enzo Di Siqueira 104 mecatrônica 2
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mecatrônica – A Engenharia do Futuro</title>
    <!-- Font Awesome para ícones -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        /* Reset e configurações globais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background: #f4f8fc;
            color: #1e2a3a;
            line-height: 1.6;
            scroll-behavior: smooth;
        }

        /* Cabeçalho / Navegação fixa */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: rgba(10, 25, 47, 0.95);
            backdrop-filter: blur(8px);
            box-shadow: 0 4px 20px rgba(0,0,0,0.3);
            padding: 0.8rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            border-bottom: 2px solid #00b4d8;
        }

        .navbar .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: #00b4d8;
            letter-spacing: 1px;
        }

        .navbar .logo i {
            margin-right: 8px;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: #e0e8f0;
            text-decoration: none;
            font-weight: 500;
            font-size: 1rem;
            transition: color 0.3s;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0%;
            height: 2px;
            background: #00b4d8;
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: #ffffff;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Menu hambúrguer para mobile */
        .menu-toggle {
            display: none;
            background: transparent;
            border: none;
            color: #e0e8f0;
            font-size: 1.8rem;
            cursor: pointer;
        }

        /* Seção Hero */
        .hero {
            margin-top: 70px; /* compensa navbar fixa */
            background: linear-gradient(135deg, #0b1a2e 0%, #1b3a5c 100%);
            color: white;
            padding: 5rem 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -20%;
            width: 140%;
            height: 200%;
            background: radial-gradient(circle at 30% 50%, rgba(0, 180, 216, 0.15) 0%, transparent 60%);
            transform: rotate(-10deg);
            pointer-events: none;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 900px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 3.8rem;
            font-weight: 800;
            letter-spacing: 2px;
            margin-bottom: 1rem;
            text-shadow: 0 4px 20px rgba(0,0,0,0.5);
        }

        .hero h1 i {
            color: #00b4d8;
        }

        .hero p {
            font-size: 1.4rem;
            max-width: 700px;
            margin: 0 auto 2rem;
            opacity: 0.9;
            font-weight: 300;
        }

        .hero .btn {
            display: inline-block;
            background: #00b4d8;
            color: #0b1a2e;
            padding: 0.8rem 2.8rem;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            text-decoration: none;
            transition: all 0.3s;
            box-shadow: 0 8px 25px rgba(0, 180, 216, 0.4);
        }

        .hero .btn:hover {
            background: #0090b0;
            transform: scale(1.05);
            box-shadow: 0 12px 35px rgba(0, 180, 216, 0.6);
        }

        /* Seções gerais */
        .section {
            padding: 4rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 2.6rem;
            font-weight: 700;
            color: #0b1a2e;
            margin-bottom: 2rem;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 60px;
            height: 4px;
            background: #00b4d8;
            border-radius: 4px;
        }

        .section-title i {
            color: #00b4d8;
            margin-right: 10px;
        }

        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .card {
            background: white;
            padding: 2rem 1.5rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: transform 0.3s, box-shadow 0.3s;
            border-bottom: 4px solid #00b4d8;
            text-align: center;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.12);
        }

        .card i {
            font-size: 3rem;
            color: #00b4d8;
            margin-bottom: 1rem;
        }

        .card h3 {
            font-size: 1.4rem;
            margin-bottom: 0.8rem;
            color: #0b1a2e;
        }

        .card p {
            color: #3a4a5e;
            font-size: 0.95rem;
        }

        /* Seção "Como surgiu" com destaque */
        .highlight-box {
            background: #ffffff;
            border-radius: 24px;
            padding: 2.5rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.06);
            margin: 1.5rem 0;
            border-left: 6px solid #00b4d8;
        }

        .highlight-box p {
            font-size: 1.15rem;
            color: #1e2a3a;
        }

        .highlight-box strong {
            color: #0077a8;
        }

        /* Lista de usos */
        .uses-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin: 2rem 0;
        }

        .use-item {
            background: white;
            padding: 1.2rem 1rem;
            border-radius: 16px;
            display: flex;
            align-items: center;
            gap: 0.8rem;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: 0.2s;
        }

        .use-item i {
            font-size: 1.8rem;
            color: #00b4d8;
            width: 2.5rem;
            text-align: center;
        }

        .use-item span {
            font-weight: 500;
            color: #1e2a3a;
        }

        .use-item:hover {
            background: #eef7fb;
            transform: scale(1.02);
        }

        /* Importância */
        .importance {
            background: #0b1a2e;
            color: #e0e8f0;
            border-radius: 24px;
            padding: 3rem 2.5rem;
            margin-top: 2rem;
            box-shadow: 0 15px 40px rgba(0,0,0,0.2);
        }

        .importance h2 {
            color: #00b4d8;
            font-size: 2.2rem;
            margin-bottom: 1.5rem;
        }

        .importance p {
            font-size: 1.2rem;
            max-width: 800px;
        }

        .importance .btn-secondary {
            display: inline-block;
            margin-top: 1.5rem;
            background: transparent;
            border: 2px solid #00b4d8;
            color: #00b4d8;
            padding: 0.7rem 2.5rem;
            border-radius: 50px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s;
        }

        .importance .btn-secondary:hover {
            background: #00b4d8;
            color: #0b1a2e;
        }

        /* Rodapé */
        .footer {
            background: #0b1a2e;
            color: #a0b4c8;
            text-align: center;
            padding: 2.5rem 1rem;
            margin-top: 3rem;
            border-top: 2px solid #00b4d8;
        }

        .footer a {
            color: #00b4d8;
            text-decoration: none;
        }

        .footer a:hover {
            text-decoration: underline;
        }

        .footer .social {
            margin-top: 1rem;
            display: flex;
            justify-content: center;
            gap: 1.5rem;
        }

        .footer .social i {
            font-size: 1.8rem;
            color: #a0b4c8;
            transition: color 0.3s;
        }

        .footer .social i:hover {
            color: #00b4d8;
        }

        /* Responsividade */
        @media (max-width: 768px) {
            .navbar {
                padding: 0.8rem 1.2rem;
                flex-wrap: wrap;
            }

            .nav-links {
                display: none;
                flex-direction: column;
                width: 100%;
                gap: 0.8rem;
                padding: 1rem 0;
                background: rgba(10, 25, 47, 0.98);
                border-radius: 0 0 12px 12px;
            }

            .nav-links.open {
                display: flex;
            }

            .menu-toggle {
                display: block;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1.1rem;
            }

            .section-title {
                font-size: 2rem;
            }

            .highlight-box {
                padding: 1.5rem;
            }

            .importance {
                padding: 2rem 1.5rem;
            }
        }

        @media (max-width: 480px) {
            .hero {
                padding: 3rem 1rem;
            }
            .hero h1 {
                font-size: 2rem;
            }
            .card-grid {
                grid-template-columns: 1fr;
            }
            .uses-list {
                grid-template-columns: 1fr;
            }
        }

        /* Animação de fade-in ao rolar (simples com JS) */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>

    <!-- Navegação fixa -->
    <nav class="navbar">
        <div class="logo">
            <i class="fas fa-microchip"></i> Mecatrônica
        </div>
        <button class="menu-toggle" id="menuToggle" aria-label="Menu">
            <i class="fas fa-bars"></i>
        </button>
        <ul class="nav-links" id="navLinks">
            <li><a href="#sobre">Sobre</a></li>
            <li><a href="#surgimento">Surgimento</a></li>
            <li><a href="#usos">Aplicações</a></li>
            <li><a href="#importancia">Importância</a></li>
        </ul>
    </nav>

    <!-- Hero -->
    <section class="hero" id="sobre">
        <div class="hero-content">
            <h1><i class="fas fa-robot"></i> Mecatrônica</h1>
            <p>
                A engenharia que une <strong>mecânica, eletrônica, computação e automação</strong> 
                para criar máquinas inteligentes e sistemas precisos.
            </p>
            <a href="#surgimento" class="btn">Descubra mais <i class="fas fa-arrow-down"></i></a>
        </div>
    </section>

    <!-- Seção: O que é (introdução) -->
    <section class="section" id="sobre">
        <h2 class="section-title"><i class="fas fa-cogs"></i> O que é Mecatrônica?</h2>
        <div class="highlight-box fade-in">
            <p>
                <strong>Mecatrônica</strong> é uma área da engenharia que une conhecimentos de 
                <strong>mecânica, eletrônica, computação e automação</strong>. O nome vem justamente 
                da junção das palavras <em>"mecânica"</em> e <em>"eletrônica"</em>.
            </p>
            <p style="margin-top: 1rem;">
                O objetivo da mecatrônica é criar máquinas e sistemas inteligentes, capazes de 
                realizar tarefas de forma automática e precisa, sem depender totalmente da ação humana. 
                Um bom exemplo são os <strong>robôs industriais</strong>, que conseguem montar peças, 
                soldar e embalar produtos com muita velocidade e exatidão.
            </p>
        </div>
    </section>

    <!-- Seção: Como surgiu -->
    <section class="section" id="surgimento">
        <h2 class="section-title"><i class="fas fa-history"></i> Como surgiu</h2>
        <div class="highlight-box fade-in" style="border-left-color: #ff9f1c;">
            <p>
                O termo <strong>"mecatrônica"</strong> foi criado no <strong>Japão</strong>, na década de 1970, 
                por um engenheiro da empresa <strong>Yaskawa Electric</strong>. Desde então, essa área cresceu 
                muito com o avanço da tecnologia e da automação industrial.
            </p>
            <p style="margin-top: 0.8rem;">
                <i class="fas fa-flag" style="color: #ff9f1c; margin-right: 6px;"></i> 
                O Japão continua sendo uma referência mundial em robótica e automação.
            </p>
        </div>
    </section>

    <!-- Seção: Onde é usada -->
    <section class="section" id="usos">
        <h2 class="section-title"><i class="fas fa-bolt"></i> Onde a mecatrônica é usada</h2>
        <div class="uses-list fade-in">
            <div class="use-item"><i class="fas fa-industry"></i> <span>Fábricas e indústrias (automação de processos)</span></div>
            <div class="use-item"><i class="fas fa-robot"></i> <span>Robótica (robôs industriais e domésticos)</span></div>
            <div class="use-item"><i class="fas fa-tv"></i> <span>Eletrodomésticos inteligentes</span></div>
            <div class="use-item"><i class="fas fa-heartbeat"></i> <span>Equipamentos médicos</span></div>
            <div class="use-item"><i class="fas fa-car"></i> <span>Veículos autônomos</span></div>
            <div class="use-item"><i class="fas fa-drone"></i> <span>Drones</span></div>
        </div>

        <!-- Cards com detalhes extras (opcional) -->
        <div class="card-grid fade-in">
            <div class="card">
                <i class="fas fa-microchip"></i>
                <h3>Automação Industrial</h3>
                <p>Linhas de produção totalmente automatizadas, com sensores e atuadores controlados por sistemas computacionais.</p>
            </div>
            <div class="card">
                <i class="fas fa-space-shuttle"></i>
                <h3>Robôs Inteligentes</h3>
                <p>Desde braços robóticos em fábricas até robôs aspiradores e assistentes pessoais.</p>
            </div>
            <div class="card">
                <i class="fas fa-satellite"></i>
                <h3>Tecnologia Aeroespacial</h3>
                <p>Drones, satélites e veículos exploradores utilizam princípios mecatrônicos para navegação e controle.</p>
            </div>
        </div>
    </section>

    <!-- Seção: Importância -->
    <section class="section" id="importancia">
        <div class="importance fade-in">
            <h2><i class="fas fa-star"></i> Por que a mecatrônica é importante</h2>
            <p>
                Vivemos em um mundo cada vez mais automatizado. A mecatrônica está por trás de muitos 
                avanços tecnológicos que facilitam a vida das pessoas e tornam a produção industrial 
                mais <strong>rápida, segura e eficiente</strong>. Por isso, é considerada uma das 
                <strong>engenharias do futuro</strong>.
            </p>
            <a href="#" class="btn-secondary" onclick="alert('A mecatrônica impulsiona a Indústria 4.0 e a transformação digital!')">Saiba mais <i class="fas fa-arrow-right"></i></a>
        </div>
    </section>

    <!-- Rodapé -->
    <footer class="footer">
        <p>
            <i class="fas fa-robot" style="color: #00b4d8;"></i> 
            <strong>Mecatrônica</strong> — A engenharia que conecta o mundo físico ao digital.
        </p>
        <p style="margin-top: 0.5rem; font-size: 0.9rem;">
            Conteúdo baseado em texto fornecido. Desenvolvido com <i class="fas fa-heart" style="color: #e74c3c;"></i> para fins educacionais.
        </p>
        <div class="social">
            <a href="#"><i class="fab fa-linkedin-in"></i></a>
            <a href="#"><i class="fab fa-github"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
            <a href="#"><i class="fab fa-youtube"></i></a>
        </div>
        <p style="margin-top: 1.5rem; font-size: 0.8rem;">
            &copy; 2026 - Hot Site sobre Mecatrônica
        </p>
    </footer>

    <!-- JavaScript para menu mobile e animação fade-in -->
    <script>
        // Menu hambúrguer
        const menuToggle = document.getElementById('menuToggle');
        const navLinks = document.getElementById('navLinks');

        menuToggle.addEventListener('click', () => {
            navLinks.classList.toggle('open');
            // Alterna ícone
            const icon = menuToggle.querySelector('i');
            icon.classList.toggle('fa-bars');
            icon.classList.toggle('fa-times');
        });

        // Fechar menu ao clicar em um link (mobile)
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('open');
                const icon = menuToggle.querySelector('i');
                icon.classList.add('fa-bars');
                icon.classList.remove('fa-times');
            });
        });

        // Scroll suave para âncoras
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                const href = this.getAttribute('href');
                if (href === '#') return;
                e.preventDefault();
                const target = document.querySelector(href);
                if (target) {
                    const offset = 70; // altura da navbar
                    const targetPosition = target.getBoundingClientRect().top + window.scrollY - offset;
                    window.scrollTo({ top: targetPosition, behavior: 'smooth' });
                }
            });
        });

        // Fade-in ao rolar (Intersection Observer)
        const fadeElements = document.querySelectorAll('.fade-in');

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, {
            threshold: 0.15,
            rootMargin: '0px 0px -30px 0px'
        });

        fadeElements.forEach(el => observer.observe(el));

        // Já revela elementos que estiverem visíveis no carregamento
        window.addEventListener('load', () => {
            fadeElements.forEach(el => {
                const rect = el.getBoundingClientRect();
                if (rect.top < window.innerHeight) {
                    el.classList.add('visible');
                }
            });
        });
    </script>

</body>
</html>
