Trabalho de Cultura IA, Sobre Mecatrônica 
Integrante: Enzo Di Siqueira 
Turma: 104

Cabeçalho 1

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mecatrônica - Estilo H1</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(145deg, #f5f7fa 0%, #e9edf5 100%);
            color: #1e2a3a;
            line-height: 1.7;
            padding: 2rem 1rem;
            min-height: 100vh;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(2px);
            padding: 2.5rem 3rem;
            border-radius: 40px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }

        /* ===== ESTILO EXCLUSIVO PARA H1 ===== */
        h1 {
            font-size: 3.2rem;
            font-weight: 800;
            background: linear-gradient(135deg, #0b2a4a, #1b6b8f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 0.25rem;
            letter-spacing: -0.5px;
            border-bottom: 4px solid #1b6b8f;
            padding-bottom: 0.5rem;
            display: inline-block;
        }

        .subhead {
            font-size: 1.2rem;
            color: #2c3e50;
            font-weight: 300;
            margin-bottom: 2rem;
            border-left: 6px solid #1b6b8f;
            padding-left: 1rem;
            background: rgba(27, 107, 143, 0.05);
            border-radius: 0 12px 12px 0;
        }

        /* Demais estilos */
        p {
            margin-bottom: 1.25rem;
            font-size: 1.1rem;
        }

        ul {
            list-style: none;
            margin: 1.5rem 0 1.5rem 1rem;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.8rem 1.5rem;
        }

        ul li {
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="%231b6b8f" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>') left center no-repeat;
            background-size: 1.2rem;
            padding-left: 2rem;
            font-weight: 500;
            color: #0b2a4a;
            font-size: 1.05rem;
        }

        .intro {
            font-size: 1.2rem;
            background: rgba(27, 107, 143, 0.06);
            padding: 1.2rem 1.8rem;
            border-radius: 24px;
            border: 1px solid rgba(27, 107, 143, 0.15);
            margin-bottom: 1.8rem;
        }

        .future-box {
            margin-top: 3rem;
            padding: 1.8rem 2rem;
            background: linear-gradient(135deg, #0b2a4a, #1b6b8f);
            color: white;
            border-radius: 32px;
            text-align: center;
            box-shadow: 0 8px 20px rgba(27, 107, 143, 0.3);
        }

        .future-box p {
            color: rgba(255, 255, 255, 0.9);
            font-size: 1.15rem;
        }

        @media (max-width: 700px) {
            .container {
                padding: 1.8rem 1.2rem;
            }
            h1 {
                font-size: 2.4rem;
            }
            ul {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 480px) {
            h1 {
                font-size: 1.9rem;
            }
            .container {
                padding: 1.2rem 0.8rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">

        <!-- ===== APENAS H1 ===== -->
        <h1>Mecatrônica</h1>
        <div class="subhead">A engenharia que integra mecânica, eletrônica, computação e automação</div>

        <!-- Conteúdo completo -->
        <div class="intro">
            <p><strong>A Mecatrônica</strong> é uma área do conhecimento que combina, de forma integrada, quatro grandes pilares da engenharia: mecânica, eletrônica, computação e automação. Mais do que uma simples junção de disciplinas, ela representa uma nova forma de pensar e projetar sistemas inteligentes, capazes de perceber o ambiente, processar informações e agir de maneira precisa e eficiente.</p>
        </div>

        <p><strong>Como surgiu?</strong><br />
        O termo "Mecatrônica" foi criado no Japão, em 1969, pelo engenheiro Tetsuro Mori, da empresa Yaskawa Electric. Ele percebeu que os sistemas modernos já não podiam ser desenvolvidos de forma isolada — era preciso integrar diferentes áreas para criar máquinas cada vez mais sofisticadas. Com o avanço da tecnologia ao longo das décadas seguintes, a Mecatrônica se consolidou como uma das engenharias mais relevantes do século XXI.</p>

        <p><strong>Para que serve?</strong><br />
        A Mecatrônica está presente em praticamente tudo ao nosso redor. Ela é a base de tecnologias como:</p>
        <ul>
            <li>Robôs industriais, usados em fábricas para montar carros e eletrônicos</li>
            <li>Drones, que combinam motores, sensores e controle computacional</li>
            <li>Veículos autônomos, que percebem o ambiente e tomam decisões sozinhos</li>
            <li>Equipamentos médicos, como braços robóticos cirúrgicos</li>
            <li>Eletrodomésticos inteligentes, como máquinas de lavar com sensores automáticos</li>
        </ul>

        <p><strong>Por que é importante?</strong><br />
        Vivemos na era da Indústria 4.0 — um período marcado pela digitalização, automação e conectividade entre máquinas e pessoas. Nesse cenário, a Mecatrônica é uma das áreas mais estratégicas do mercado de trabalho, com alta demanda por profissionais capacitados a desenvolver soluções inovadoras para os desafios do mundo moderno.</p>

        <div class="future-box">
            <p><strong>O futuro da Mecatrônica</strong><br />
            Com o avanço da inteligência artificial, da Internet das Coisas (IoT) e da manufatura aditiva (impressão 3D), o campo de atuação da Mecatrônica cresce a cada dia. Profissionais dessa área serão protagonistas no desenvolvimento de cidades inteligentes, sistemas de saúde avançados, exploração espacial e muito mais.</p>
        </div>

        <div style="margin-top: 2.5rem; text-align: center; font-size: 0.9rem; color: #4a5b6e; border-top: 1px solid rgba(27,107,143,0.2); padding-top: 1.5rem;">
            <span>🚀 Mecatrônica — Engenhando o amanhã.</span>
        </div>

    </div>
</body>
</html>
