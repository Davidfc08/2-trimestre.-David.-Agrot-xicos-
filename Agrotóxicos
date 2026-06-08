<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agrotóxicos | Agrinho 2026</title>

    <style>
        :root {
            --verde: #2ecc71;
            --verde-escuro: #27ae60;
            --amarelo: #f1c40f;
            --texto: #2d3436;
            --branco: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            color: var(--texto);
        }

        .cabecalho {
            background: var(--verde);
            color: white;
            text-align: center;
            padding: 20px;
        }

        .conteudo {
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }

        .card:hover {
            transform: scale(1.02);
        }

        .destaque {
            text-align: center;
        }

        button {
            margin-top: 10px;
            padding: 10px;
            border: none;
            background: var(--amarelo);
            cursor: pointer;
            border-radius: 5px;
            font-weight: bold;
            transition: 0.3s;
        }

        button:hover {
            background: #e0b90f;
        }

        .quiz button {
            margin-right: 10px;
        }

        .rodape {
            text-align: center;
            padding: 15px;
            background: var(--verde-escuro);
            color: white;
        }
    </style>
</head>

<body>

<header class="cabecalho">
    <h1>Agrotóxicos: Impactos e Consciência</h1>
    <p>Projeto Agrinho 2026</p>
</header>

<main class="conteudo">

    <section class="card">
        <h2>🌱 O que são agrotóxicos?</h2>
        <p>São substâncias químicas usadas na agricultura para controlar pragas, ervas daninhas e doenças nas plantações.</p>
    </section>

    <section class="card">
        <h2>⚠️ Problemas causados</h2>
        <ul>
            <li>Contaminação do solo</li>
            <li>Poluição da água</li>
            <li>Riscos à saúde humana</li>
        </ul>
    </section>

    <section class="card">
        <h2>🌍 Alternativas sustentáveis</h2>
        <p>O uso de agricultura orgânica e controle biológico ajuda a reduzir os impactos ambientais.</p>
    </section>

    <section class="card destaque">
        <h2>💡 Quer aprender mais?</h2>
        <button id="btnInfo">Clique aqui</button>
    </section>

    <section class="card quiz">
        <h2>🧠 Quiz rápido</h2>
        <p>Agrotóxicos podem afetar apenas insetos?</p>
        <button onclick="responderQuiz(false)">Sim</button>
        <button onclick="responderQuiz(true)">Não</button>
        <p id="respostaQuiz"></p>
    </section>

</main>

<footer class="rodape">
    <p>&copy; Desenvolvido por você | Agrinho 2026</p>
</footer>

<script>
    document.addEventListener('DOMContentLoaded', () => {

        const botao = document.getElementById('btnInfo');

        if (botao) {
            botao.addEventListener('click', () => {
                alert('Os agrotóxicos podem causar sérios danos à saúde e ao meio ambiente. Use com consciência!');
            });
        }

    });

    function responderQuiz(respostaCorreta) {
        const resultado = document.getElementById('respostaQuiz');

        if (respostaCorreta) {
            resultado.textContent = "✅ Correto! Eles afetam humanos, animais e o meio ambiente.";
            resultado.style.color = "green";
        } else {
            resultado.textContent = "❌ Incorreto! Eles não afetam só insetos.";
            resultado.style.color = "red";
        }
    }
</script>

</body>
</html>
