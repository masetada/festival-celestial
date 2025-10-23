<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Festival Celestial de Síncronia Viva</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 0;
            color: #ffffff;
            overflow-x: hidden;
            background: linear-gradient(45deg, #1a1a2e, #16213e);
        }
        header {
            padding: 120px 20px 60px;
            text-align: center;
            position: relative;
            background: rgba(0, 0, 0, 0.5);
            animation: fadeIn 2s ease-in;
        }
        @keyframes fadeIn {
            0% { opacity: 0; }
            100% { opacity: 1; }
        }
        header h1 {
            font-size: 3.5em;
            margin: 0;
            text-shadow: 0 0 10px #00d4ff, 0 0 20px #00d4ff;
            animation: pulse 2s infinite alternate;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.05); }
        }
        header p {
            font-size: 1.3em;
            margin: 10px 0;
            animation: slideUp 1s ease-out;
        }
        @keyframes slideUp {
            0% { transform: translateY(20px); opacity: 0; }
            100% { transform: translateY(0); opacity: 1; }
        }
        nav {
            background: linear-gradient(90deg, #0f3460, #16213e);
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        nav a {
            color: #00d4ff;
            margin: 0 20px;
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s ease;
        }
        nav a:hover {
            color: #ffffff;
            text-shadow: 0 0 10px #00d4ff;
        }
        .content {
            padding: 50px 20px;
            max-width: 900px;
            margin: 0 auto;
            animation: fadeInUp 1s ease-out;
        }
        @keyframes fadeInUp {
            0% { opacity: 0; transform: translateY(20px); }
            100% { opacity: 1; transform: translateY(0); }
        }
        .content h2 {
            color: #00d4ff;
            font-size: 2.5em;
            text-shadow: 0 0 5px #00d4ff;
        }
        .content p {
            line-height: 1.8;
            font-size: 1.1em;
        }
        .countdown {
            font-size: 1.5em;
            margin: 20px 0;
            color: #ffffff;
        }
        .button {
            background: linear-gradient(45deg, #00d4ff, #00aaff);
            color: #ffffff;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 25px;
            font-weight: bold;
            display: inline-block;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .button:hover {
            transform: scale(1.1);
            box-shadow: 0 0 15px #00d4ff;
        }
        footer {
            background: #0f3460;
            padding: 20px 0;
            text-align: center;
            position: relative;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>
    <header>
        <h1>Festival Celestial de Síncronia Viva</h1>
        <p>LuminAria - Rede Global de Experiências Cósmicas</p>
        <p><strong>23 de Outubro de 2025, 00:30</strong></p>
    </header>
    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#programa">Programa</a>
        <a href="#local">Local</a>
        <a href="#contactos">Contactos</a>
    </nav>
    <div class="content" id="sobre">
        <h2>Sobre o Festival</h2>
        <p>Uma experiência interplanetária que funde luzes bio-luminescentes, holograms de mitos culturais e telepresença quântica. Viva a magia no Rio Tejo, Lisboa.</p>
        <a href="pagamento.html" class="button" target="_blank">Obter Ingressos</a>
        <div id="countdown" class="countdown"></div>
    </div>
    <div class="content" id="programa">
        <h2>Programa</h2>
        <p>Desfrute da "Noite da Estrela Viva" com simulações orbitais em RV e rituais ancestrais. Inscrições até 20 de Dezembro de 2025.</p>
    </div>
    <div class="content" id="local">
        <h2>Local</h2>
        <p>Plataforma flutuante "Luz do Tejo", Rio Tejo, Lisboa, com extensões virtuais.</p>
    </div>
    <div class="content" id="contactos">
        <h2>Contactos</h2>
        <p>Email: cosmos@luminaria.global | Telefone: +351 21 5555 9999</p>
    </div>
    <footer>
        <p>&copy; 2025 LuminAria. Todos os direitos reservados.</p>
    </footer>

    <script>
        function updateCountdown() {
            const eventDate = new Date("October 23, 2025 00:30:00").getTime();
            const now = new Date().getTime();
            const distance = eventDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById("countdown").innerHTML = `Tempo restante: ${days}d ${hours}h ${minutes}m ${seconds}s`;

            if (distance < 0) {
                document.getElementById("countdown").innerHTML = "O evento começou!";
            }
        }
        setInterval(updateCountdown, 1000);
        updateCountdown();
    </script>
</body>
</html>
