<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mecatrônica – onde máquinas ganham inteligência</title>
    <!-- Font Awesome (ícones) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" />
    <style>
        /* Reset e base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
            background: #f4f7fc;
            color: #1e2a3a;
            line-height: 1.6;
            scroll-behavior: smooth;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Cabeçalho / Navegação */
        header {
            background: linear-gradient(135deg, #0b1a2e, #1c3a5c);
            color: #fff;
            padding: 16px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
        }

        header .container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 700;
            letter-spacing: -0.5px;
        }

        .logo i {
            color: #6fc2f0;
            margin-right: 8px;
        }

        nav {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        nav a {
            color: #e0edf9;
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.2s;
            border-bottom: 2px solid transparent;
            padding-bottom: 4px;
        }

        nav a:hover {
            color: #ffffff;
            border-bottom-color: #6fc2f0;
        }

        /* Hero */
        .hero {
            background: linear-gradient(145deg, #102a40, #1f4b6e);
            color: #fff;
            padding: 80px 0 60px;
            text-align: center;
            border-bottom: 6px solid #6fc2f0;
        }

        .hero h1 {
            font-size: 3rem;
            font-weight: 800;
            letter-spacing: -1px;
            margin-bottom: 16px;
        }

        .hero h1 i {
            color: #6fc2f0;
            margin-right: 12px;
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 800px;
            margin: 0 auto 20px;
            opacity: 0.9;
        }

        .hero .tagline {
            font-size: 1.1rem;
            background: rgba(255, 255, 255, 0.1);
            display: inline-block;
            padding: 6px 24px;
            border-radius: 40px;
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.15);
        }

        /* Seções */
        section {
            padding: 60px 0;
            border-bottom: 1px solid #e2e8f0;
        }

        section:last-of-type {
            border-bottom: none;
        }

        .section-title {
            font-size: 2.2rem;
            font-weight: 700;
            margin-bottom: 12px;
            color: #0b1a2e;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .section-title i {
            color: #1c5a8b;
            font-size: 2rem;
        }

        .section-sub {
            font-size: 1.1rem;
            color: #2c3e50;
            margin-bottom: 32px;
        }

        /* Cards para os pilares */
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 24px;
            margin-top: 16px;
        }

        .card {
            background: #fff;
            border-radius: 20px;
            padding: 24px 20px;
            box-shadow: 0 8px 24px rgba(0, 20, 40, 0.08);
            transition: transform 0.2s, box-shadow 0.2s;
            border: 1px solid rgba(0,0,0,0.03);
        }

        .card:hover {
            transform: translateY(-6px);
            box-shadow: 0 16px 40px rgba(0, 40, 80, 0.12);
        }

        .card i {
            font-size: 2.4rem;
            color: #1c5a8b;
            margin-bottom: 12px;
            display: inline-block;
        }

        .card h3 {
            font-size: 1.3rem;
            margin-bottom: 8px;
            color: #0b1a2e;
        }

        .card p {
            color: #2d3f52;
            font-size: 0.95rem;
        }

        .card .meta {
            font-weight: 600;
            color: #1c5a8b;
            font-size: 0.85rem;
            margin-top: 10px;
            display: block;
            letter-spacing: 0.3px;
        }

        /* Lista de presença */
        .presence-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
            gap: 16px;
            margin: 20px 0 8px;
        }

        .presence-item {
            background: #fff;
            border-radius: 16px;
            padding: 20px 16px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.04);
            border: 1px solid #edf2f7;
            transition: background 0.2s;
        }

        .presence-item i {
            font-size: 2rem;
            color: #1c5a8b;
            margin-bottom: 6px;
        }

        .presence-item span {
            display: block;
            font-weight: 500;
            font-size: 0.95rem;
        }

        .presence-item:hover {
            background: #e9f0fa;
        }

        /* Destaque texto */
        .highlight-box {
            background: #e6eff9;
            border-left: 6px solid #1c5a8b;
            padding: 24px 28px;
            border-radius: 16px;
            margin: 20px 0 10px;
        }

        .highlight-box p {
            font-size: 1.05rem;
        }

        .highlight-box strong {
            color: #0b2a44;
        }

        /* Rodapé */
        footer {
            background: #0b1a2e;
            color: #b6cddf;
            padding: 30px 0;
            text-align: center;
            border-top: 4px solid #1c5a8b;
        }

        footer .container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
        }

        footer i {
            color: #6fc2f0;
            margin: 0 4px;
        }

        footer a {
            color: #8fc9f0;
            text-decoration: none;
        }

        footer a:hover {
            text-decoration: underline;
        }

        /* responsivo */
        @media (max-width: 700px) {
            .hero h1 {
                font-size: 2.2rem;
            }
            .hero p {
                font-size: 1.1rem;
            }
            .section-title {
                font-size: 1.8rem;
            }
            header .container {
                flex-direction: column;
                gap: 12px;
            }
            nav {
                justify-content: center;
                gap: 14px;
            }
        }

        @media (max-width: 480px) {
            .cards-grid {
                grid-template-columns: 1fr 1fr;
            }
            .presence-grid {
                grid-template-columns: 1fr 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- Cabeçalho fixo -->
    <header>
        <div class="container">
            <div class="logo">
                <i class="fas fa-microchip"></i> Mecatrônica
            </div>
            <nav>
                <a href="#o-que-e">O que é</a>
                <a href="#pilares">Pilares</a>
                <a href="#onde-esta">Onde está</a>
                <a href="#estudar">Por que estudar</a>
                <a href="#futuro">Futuro</a>
            </nav>
        </div>
    </header>

    <!-- Hero -->
    <section class="hero">
        <div class="container">
            <h1><i class="fas fa-robot"></i> Mecatrônica</h1>
            <p>onde máquinas ganham inteligência.</p>
            <div class="tagline">
                <i class="fas fa-cogs"></i> Mecânica · Eletrônica · Computação · Controle
            </div>
            <p style="margin-top: 28px; font-size: 1.1rem; max-width: 700px;">
                A engenharia do futuro que já existe hoje — sistemas integrados que percebem, processam e agem com precisão.
            </p>
        </div>
    </section>

    <div class="container">

        <!-- O que é -->
        <section id="o-que-e">
            <h2 class="section-title"><i class="fas fa-question-circle"></i> O que é Mecatrônica?</h2>
            <p class="section-sub">
                Mecatrônica é uma área da engenharia que surgiu da necessidade de criar sistemas mais inteligentes, eficientes e autônomos. 
                O termo foi criado no Japão na década de 1960, combinando <strong>mecânica</strong> com <strong>eletrônica</strong>, 
                mas hoje vai muito além: envolve também software, inteligência artificial e sistemas de controle avançado.
            </p>
            <div class="highlight-box">
                <p>
                    <i class="fas fa-cube" style="color: #1c5a8b; margin-right: 10px;"></i>
                    Na prática, é a disciplina por trás de quase tudo que funciona de forma automática ou semiautomática: 
                    desde um carro com piloto automático até um braço robótico numa linha de montagem, passando pelo drone que faz entregas 
                    e o eletrodoméstico que aprende seus hábitos.
                </p>
            </div>
        </section>

        <!-- Pilares -->
        <section id="pilares">
            <h2 class="section-title"><i class="fas fa-layer-group"></i> Os 4 Pilares da Mecatrônica</h2>
            <p class="section-sub">Cada pilar é essencial para que a máquina ganhe inteligência e autonomia.</p>
            <div class="cards-grid">
                <div class="card">
                    <i class="fas fa-cog"></i>
                    <h3>Mecânica</h3>
                    <p>A estrutura física: engrenagens, eixos, pistões, estruturas. É o <strong>corpo</strong> da máquina.</p>
                    <span class="meta"><i class="fas fa-arrow-right"></i> Corpo</span>
                </div>
                <div class="card">
                    <i class="fas fa-bolt"></i>
                    <h3>Eletrônica</h3>
                    <p>Sensores, atuadores e circuitos que percebem o mundo e executam ações. É o <strong>sistema nervoso</strong>.</p>
                    <span class="meta"><i class="fas fa-arrow-right"></i> Sistema nervoso</span>
                </div>
                <div class="card">
                    <i class="fas fa-microchip"></i>
                    <h3>Computação</h3>
                    <p>Algoritmos e programas que processam dados e tomam decisões. É o <strong>cérebro</strong>.</p>
                    <span class="meta"><i class="fas fa-arrow-right"></i> Cérebro</span>
                </div>
                <div class="card">
                    <i class="fas fa-balance-scale"></i>
                    <h3>Controle</h3>
                    <p>A lógica que garante comportamento esperado, mesmo diante de variações. É o <strong>equilíbrio</strong>.</p>
                    <span class="meta"><i class="fas fa-arrow-right"></i> Equilíbrio</span>
                </div>
            </div>
        </section>

        <!-- Onde está presente -->
        <section id="onde-esta">
            <h2 class="section-title"><i class="fas fa-globe-americas"></i> Onde a Mecatrônica está presente?</h2>
            <p class="section-sub">A mecatrônica está em mais lugares do que você imagina:</p>
            <div class="presence-grid">
                <div class="presence-item"><i class="fas fa-industry"></i><span>Indústria</span></div>
                <div class="presence-item"><i class="fas fa-heartbeat"></i><span>Saúde</span></div>
                <div class="presence-item"><i class="fas fa-car"></i><span>Transporte</span></div>
                <div class="presence-item"><i class="fas fa-tractor"></i><span>Agronegócio</span></div>
                <div class="presence-item"><i class="fas fa-home"></i><span>Casa</span></div>
            </div>
            <div style="display: flex; flex-wrap: wrap; gap: 12px; margin-top: 16px; font-size: 0.95rem;">
                <span style="background: #e9f0fa; padding: 6px 16px; border-radius: 30px;"><i class="fas fa-robot"></i> Robôs de solda</span>
                <span style="background: #e9f0fa; padding: 6px 16px; border-radius: 30px;"><i class="fas fa-procedures"></i> Próteses biónicas</span>
                <span style="background: #e9f0fa; padding: 6px 16px; border-radius: 30px;"><i class="fas fa-car-side"></i> Veículos elétricos</span>
                <span style="background: #e9f0fa; padding: 6px 16px; border-radius: 30px;"><i class="fas fa-drone"></i> Drones de monitoramento</span>
                <span style="background: #e9f0fa; padding: 6px 16px; border-radius: 30px;"><i class="fas fa-robot"></i> Aspiradores robôs</span>
                <span style="background: #e9f0fa; padding: 6px 16px; border-radius: 30px;"><i class="fas fa-microscope"></i> Cirurgia assistida</span>
                <span style="background: #e9f0fa; padding: 6px 16px; border-radius: 30px;"><i class="fas fa-tachometer-alt"></i> Freios ABS</span>
            </div>
        </section>

        <!-- Por que estudar -->
        <section id="estudar">
            <h2 class="section-title"><i class="fas fa-graduation-cap"></i> Por que estudar Mecatrônica?</h2>
            <p class="section-sub">
                Porque o mercado de trabalho está sendo transformado pela automação, e quem entende como projetar, programar e manter 
                sistemas mecatrônicos está na vanguarda dessa transformação.
            </p>
            <div class="highlight-box" style="border-left-color: #f39c12;">
                <p>
                    <i class="fas fa-users" style="color: #1c5a8b; margin-right: 10px;"></i>
                    O profissional de mecatrônica é <strong>versátil</strong> por natureza: sabe dialogar com engenheiros mecânicos, 
                    elétricos e de software — e pode atuar em praticamente qualquer setor da indústria moderna.
                </p>
            </div>
            <p style="margin-top: 16px;">
                <i class="fas fa-chart-line" style="color: #1c5a8b;"></i> 
                Além disso, a mecatrônica é uma das áreas com <strong>maior crescimento de demanda</strong> no Brasil e no mundo, 
                impulsionada pela Indústria 4.0, pela robótica colaborativa e pela Internet das Coisas (IoT).
            </p>
        </section>

        <!-- Futuro -->
        <section id="futuro" style="border-bottom: none;">
            <h2 class="section-title"><i class="fas fa-rocket"></i> O Futuro é Mecatrônico</h2>
            <p class="section-sub">
                À medida que máquinas ficam mais inteligentes e mais integradas ao nosso cotidiano, a mecatrônica deixa de ser 
                uma especialidade técnica e se torna uma <strong>linguagem essencial</strong> para entender o mundo.
            </p>
            <div style="background: linear-gradient(145deg, #0b1a2e, #1f3f5c); color: #fff; padding: 32px 28px; border-radius: 24px; margin-top: 12px;">
                <p style="font-size: 1.2rem; display: flex; align-items: center; gap: 14px; flex-wrap: wrap;">
                    <i class="fas fa-microchip" style="font-size: 2.4rem; color: #6fc2f0;"></i>
                    Projetar sistemas que <strong>pensam, reagem e se adaptam</strong> é o grande desafio — e a grande oportunidade — 
                    da engenharia contemporânea.
                </p>
            </div>
        </section>

    </div>

    <!-- Rodapé -->
    <footer>
        <div class="container">
            <p>
                <i class="fas fa-robot"></i> Mecatrônica – onde máquinas ganham inteligência.
            </p>
            <p style="font-size: 0.9rem; opacity: 0.8;">
                Conteúdo inspirado em materiais didáticos · 2026
            </p>
            <p style="font-size: 0.85rem; opacity: 0.7;">
                <i class="fas fa-code"></i> Desenvolvido para GitHub Pages
            </p>
        </div>
    </footer>

</body>
</html>
