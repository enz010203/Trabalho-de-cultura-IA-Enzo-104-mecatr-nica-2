Trabalho de Cultura IA, 
Integrante: Enzo Di Siqueira 
Turma: 104
Curso:Mecatrônica 
Tema: O que é mecatrônica 
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(145deg, #0e1726 0%, #172437 100%);
        color: #e2e8f0;
        line-height: 1.7;
        padding: 2rem 1rem;
        min-height: 100vh;
    }

    .container {
        max-width: 1000px;
        margin: 0 auto;
        background: rgba(22, 33, 50, 0.85);
        backdrop-filter: blur(8px);
        padding: 2.5rem 3rem;
        border-radius: 20px;
        box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        border: 1px solid rgba(0, 212, 255, 0.2);
    }

    /* ===== ESTILO EXCLUSIVO PARA H1 ===== */
    h1 {
        font-size: 3.2rem;
        font-weight: 800;
        background: linear-gradient(135deg, #00d4ff, #0077ff);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        margin-bottom: 0.25rem;
        letter-spacing: -0.5px;
        border-bottom: 4px solid #00d4ff;
        padding-bottom: 0.5rem;
        display: inline-block;
    }

    .subhead {
        font-size: 1.2rem;
        color: #94a3b8;
        font-weight: 300;
        margin-bottom: 2rem;
        border-left: 6px solid #00d4ff;
        padding-left: 1rem;
        background: rgba(0, 212, 255, 0.05);
        border-radius: 0 12px 12px 0;
    }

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
        background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="%2300d4ff" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>') left center no-repeat;
        background-size: 1.2rem;
        padding-left: 2rem;
        font-weight: 500;
        color: #e2e8f0;
        font-size: 1.05rem;
    }

    .intro {
        font-size: 1.2rem;
        background: rgba(0, 212, 255, 0.08);
        padding: 1.2rem 1.8rem;
        border-radius: 16px;
        border: 1px solid rgba(0, 212, 255, 0.2);
        margin-bottom: 1.8rem;
    }

    .future-box {
        margin-top: 3rem;
        padding: 1.8rem 2rem;
        background: linear-gradient(135deg, #005299, #002b55);
        color: white;
        border-radius: 20px;
        text-align: center;
        box-shadow: 0 8px 20px rgba(0, 212, 255, 0.2);
        border: 1px solid rgba(0, 212, 255, 0.3);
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

