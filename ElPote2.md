```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EL POTE - Sorteo Diario</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #1a2a6c);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            color: white;
            position: relative;
            overflow-x: hidden;
        }
        
        body::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100' height='100' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='1' fill='%23ffffff' fill-opacity='0.1'/%3E%3C/svg%3E");
            z-index: -1;
        }
        
        .container {
            max-width: 1000px;
            width: 100%;
            margin: 0 auto;
            text-align: center;
            z-index: 1;
        }
        
        header {
            margin: 20px 0;
            text-shadow: 0 2px 4px rgba(0,0,0,0.5);
            background: rgba(0, 0, 0, 0.4);
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            border: 2px solid gold;
            position: relative;
            overflow: hidden;
        }
        
        header::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(255,215,0,0.2) 0%, rgba(0,0,0,0) 70%);
        }
        
        h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            color: #FFD700;
            text-transform: uppercase;
            letter-spacing: 3px;
            position: relative;
        }
        
        .subtitle {
            font-size: 1.3rem;
            margin-top: 10px;
            color: #ffcc00;
            font-weight: bold;
        }
        
        .game-section {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
            margin: 30px 0;
        }
        
        .game-info {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            padding: 25px;
            width: 100%;
            max-width: 400px;
            box-shadow: 0 6px 12px rgba(0,0,0,0.25);
            color: #333;
            border-left: 5px solid #1a73e8;
        }
        
        .game-info h2 {
            color: #1a2a6c;
            margin-bottom: 15px;
            border-bottom: 2px solid #f0f0f0;
            padding-bottom: 10px;
            font-size: 1.8rem;
        }
        
        .game-info p {
            line-height: 1.7;
            margin-bottom: 12px;
            text-align: left;
            font-size: 1.1rem;
        }
        
        .counters {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin: 20px 0;
        }
        
        .counter-item {
            background: linear-gradient(145deg, #2c3e50, #1a2a6c);
            padding: 15px;
            border-radius: 10px;
            color: white;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            position: relative;
            overflow: hidden;
        }
        
        .counter-label {
            font-weight: bold;
            font-size: 1.2rem;
            margin-bottom: 8px;
            color: #FFD700;
        }
        
        .counter-value {
            font-size: 2.2rem;
            font-weight: bold;
        }
        
        .grid-container {
            display: grid;
            grid-template-columns: repeat(10, 1fr);
            gap: 8px;
            background-color: rgba(255, 255, 255, 0.95);
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.3);
            border: 2px solid #1a2a6c;
            max-width: 700px;
            margin: 0 auto;
        }
        
        .number {
            aspect-ratio: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            font-weight: bold;
            background: linear-gradient(145deg, #f0f0f0, #e0e0e0);
            border: 2px solid #d0d0d0;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            user-select: none;
            color: #333;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            position: relative;
        }
        
        .number:hover {
            transform: scale(1.07);
            box-shadow: 0 4px 8px rgba(0,0,0,0.15);
            z-index: 10;
        }
        
        .number.selected {
            background: linear-gradient(145deg, #1a73e8, #0d47a1);
            color: white;
            border-color: #0d47a1;
            animation: pulse 1.5s infinite;
        }
        
        .number.sold {
            background: linear-gradient(145deg, #ea4335, #b71c1c);
            color: white;
            border-color: #b71c1c;
            cursor: not-allowed;
        }
        
        .number.winner {
            background: linear-gradient(145deg, #FFD700, #D4AF37);
            color: black;
            border-color: #D4AF37;
            animation: pulseGold 1.5s infinite;
            box-shadow: 0 0 15px gold;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        @keyframes pulseGold {
            0% { transform: scale(1); box-shadow: 0 0 10px gold; }
            50% { transform: scale(1.1); box-shadow: 0 0 20px gold; }
            100% { transform: scale(1); box-shadow: 0 0 10px gold; }
        }
        
        .controls {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            margin: 30px 0;
        }
        
        button {
            padding: 15px 30px;
            font-size: 1.2rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            color: white;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        button:hover {
            transform: translateY(-4px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.3);
        }
        
        .whatsapp-btn {
            background: linear-gradient(145deg, #25D366, #128C7E);
        }
        
        .reset-btn {
            background: linear-gradient(145deg, #1a2a6c, #0d1a3d);
        }
        
        .admin-btn {
            background: linear-gradient(145deg, #6c1a8a, #4a1260);
        }
        
        footer {
            margin-top: 25px;
            text-align: center;
            padding: 20px;
            font-size: 1rem;
            color: rgba(255, 255, 255, 0.85);
            background: rgba(0, 0, 0, 0.3);
            border-radius: 10px;
            width: 100%;
            max-width: 800px;
        }
        
        .pote-animation {
            position: relative;
            height: 150px;
            margin: 20px auto;
        }
        
        .olla {
            width: 120px;
            height: 100px;
            background: linear-gradient(145deg, #8B4513, #A0522D);
            border-radius: 50% 50% 40% 40%;
            position: relative;
            margin: 0 auto;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            animation: float 3s infinite ease-in-out;
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0px); }
        }
        
        .olla:before {
            content: "";
            position: absolute;
            top: -15px;
            left: 10px;
            right: 10px;
            height: 30px;
            background: linear-gradient(145deg, #A0522D, #8B4513);
            border-radius: 50%;
        }
        
        .monedas {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
        }
        
        .moneda {
            position: absolute;
            width: 20px;
            height: 20px;
            background: linear-gradient(145deg, #FFD700, #D4AF37);
            border-radius: 50%;
            box-shadow: 0 0 5px gold;
            animation: brillo 2s infinite alternate;
        }
        
        @keyframes brillo {
            0% { box-shadow: 0 0 5px gold; }
            100% { box-shadow: 0 0 15px gold; }
        }
        
        .player-info {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            padding: 20px;
            margin: 20px auto;
            max-width: 600px;
            color: #333;
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
            text-align: left;
        }
        
        .player-info h3 {
            color: #1a2a6c;
            margin-bottom: 15px;
            text-align: center;
        }
        
        .info-row {
            display: flex;
            margin-bottom: 10px;
            align-items: center;
        }
        
        .info-label {
            font-weight: bold;
            width: 150px;
            color: #1a2a6c;
        }
        
        .info-value {
            flex: 1;
            padding: 8px;
            background: #f5f5f5;
            border-radius: 5px;
            border: 1px solid #ddd;
        }
        
        .winner-section {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            padding: 30px;
            margin: 20px auto;
            max-width: 600px;
            color: #333;
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
            text-align: center;
            border: 3px solid gold;
            animation: winnerBorder 2s infinite;
            display: none;
        }
        
        @keyframes winnerBorder {
            0% { border-color: gold; }
            50% { border-color: #FFD700; }
            100% { border-color: gold; }
        }
        
        .winner-section h3 {
            color: #1a2a6c;
            margin-bottom: 15px;
            font-size: 1.8rem;
        }
        
        .winner-number {
            font-size: 4rem;
            font-weight: bold;
            color: #d4af37;
            text-shadow: 0 2px 4px rgba(0,0,0,0.2);
            margin: 20px 0;
        }
        
        .winner-name {
            font-size: 2.5rem;
            color: #1a73e8;
            margin: 20px 0;
            font-weight: bold;
        }
        
        .winner-prize {
            font-size: 2rem;
            color: #34a853;
            margin: 20px 0;
            font-weight: bold;
        }
        
        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            background-color: #f00;
            top: 0;
            opacity: 0;
            z-index: 1000;
        }
        
        /* Modal de acceso administrativo */
        .admin-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.7);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .admin-modal-content {
            background: linear-gradient(145deg, #2c3e50, #1a2a6c);
            padding: 30px;
            border-radius: 15px;
            width: 90%;
            max-width: 400px;
            color: white;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            text-align: center;
        }
        
        .admin-modal h3 {
            margin-bottom: 20px;
            color: #FFD700;
            font-size: 1.8rem;
        }
        
        .password-input {
            width: 100%;
            padding: 12px;
            margin: 15px 0;
            border: 2px solid #3a506b;
            border-radius: 8px;
            font-size: 1rem;
            text-align: center;
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .password-input:focus {
            border-color: #1a73e8;
            outline: none;
        }
        
        .modal-buttons {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-top: 20px;
        }
        
        .modal-buttons button {
            min-width: 100px;
            padding: 10px 20px;
        }
        
        .error-message {
            color: #ff6b6b;
            height: 20px;
            margin: 10px 0;
            font-weight: bold;
        }
        
        /* Panel de administración */
        .admin-panel {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            padding: 20px;
            margin: 20px auto;
            max-width: 800px;
            color: #333;
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
            display: none;
        }
        
        .admin-panel h3 {
            color: #1a2a6c;
            margin-bottom: 15px;
            text-align: center;
        }
        
        .participant-list {
            max-height: 300px;
            overflow-y: auto;
            margin: 15px 0;
        }
        
        .participant-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px;
            border-bottom: 1px solid #eee;
            transition: background-color 0.2s;
        }
        
        .participant-item:hover {
            background-color: #f9f9f9;
        }
        
        .participant-info {
            display: flex;
            flex-direction: column;
        }
        
        .participant-number {
            font-weight: bold;
            color: #1a2a6c;
            font-size: 1.2rem;
        }
        
        .participant-name {
            font-size: 0.9rem;
            color: #555;
        }
        
        .admin-actions {
            display: flex;
            gap: 10px;
        }
        
        .delete-btn {
            background: linear-gradient(145deg, #ea4335, #b71c1c);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .delete-btn:hover {
            transform: scale(1.05);
        }
        
        .admin-controls {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-top: 15px;
        }
        
        @media (max-width: 768px) {
            .game-section {
                flex-direction: column;
                align-items: center;
            }
            
            .grid-container {
                gap: 6px;
                padding: 15px;
            }
            
            .number {
                font-size: 1.1rem;
            }
            
            .controls {
                gap: 10px;
            }
            
            button {
                width: 100%;
                padding: 12px;
                font-size: 1rem;
            }
            
            .info-row {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .info-label {
                margin-bottom: 5px;
                width: 100%;
            }
            
            .winner-number {
                font-size: 3rem;
            }
            
            .winner-name {
                font-size: 1.8rem;
            }
            
            .winner-prize {
                font-size: 1.5rem;
            }
            
            .participant-item {
                flex-direction: column;
                align-items: flex-start;
                gap: 10px;
            }
            
            .admin-actions {
                width: 100%;
                justify-content: flex-end;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>EL POTE</h1>
            <p>Juego de Sorteo de Números</p>
            <p class="subtitle">¡Selecciona tu número y participa por grandes premios!</p>
        </header>
        
        <div class="pote-animation">
            <div class="olla">
                <div class="monedas">
                    <div class="moneda" style="top: 30px; left: 30px;"></div>
                    <div class="moneda" style="top: 50px; left: 60px;"></div>
                    <div class="moneda" style="top: 70px; left: 40px;"></div>
                    <div class="moneda" style="top: 40px; left: 80px;"></div>
                </div>
            </div>
        </div>
        
        <div class="game-section">
            <div class="game-info">
                <h2>Instrucciones</h2>
                <p><i class="fas fa-mouse-pointer"></i> Selecciona un número del 1 al 100 para participar</p>
                <p><i class="fab fa-whatsapp"></i> Completa tu compra mediante WhatsApp</p>
                <p><i class="fas fa-tag"></i> Cada número tiene un costo de <strong>250 Bs</strong></p>
                <p><i class="fas fa-calendar-day"></i> Sorteo diario a las 20:00</p>
                <p><i class="fas fa-trophy"></i> Ganador recibe el 80% del valor recaudado</p>
                
                <div class="counters">
                    <div class="counter-item">
                        <div class="counter-label">Números Disponibles</div>
                        <div id="available-count" class="counter-value">100</div>
                    </div>
                    <div class="counter-item">
                        <div class="counter-label">Valor Acumulado</div>
                        <div id="prize-value" class="counter-value">Bs 0</div>
                    </div>
                    <div class="counter-item">
                        <div class="counter-label">Próximo Sorteo</div>
                        <div id="next-draw" class="counter-value">20:00</div>
                    </div>
                </div>
            </div>
            
            <div class="grid-container" id="grid-container">
                <!-- Los números se generarán con JavaScript -->
            </div>
        </div>
        
        <div class="player-info">
            <h3><i class="fas fa-user"></i> Tu Selección</h3>
            <div class="info-row">
                <span class="info-label">Número seleccionado:</span>
                <span id="selected-number" class="info-value">Ninguno</span>
            </div>
            <div class="info-row">
                <span class="info-label">Precio:</span>
                <span id="price-info" class="info-value">250 Bs</span>
            </div>
            <div class="info-row">
                <span class="info-label">Estado:</span>
                <span id="status-info" class="info-value">Esperando selección</span>
            </div>
        </div>
        
        <div class="control
<button class="whatsapp-btn" id="whatsapp-btn">
                <i class="fab fa-whatsapp"></i> Comprar número seleccionado
            </button>
            <button class="reset-btn" id="reset-btn">
                <i class="fas fa-sync-alt"></i> Reiniciar selección
            </button>
            <button class="admin-btn" id="admin-btn">
                <i class="fas fa-cog"></i> Panel de Administración
            </button>
        </div>
        
        <div class="winner-section" id="winner-section">
            <h3><i class="fas fa-trophy"></i> ¡Último Ganador!</h3>
            <div class="winner-number" id="winner-number">000</div>
            <div class="winner-name" id="winner-name">Nombre del Ganador</div>
            <div class="winner-prize" id="winner-prize">Premio: Bs 0</div>
            <p>Felicidades al ganador del sorteo de hoy</p>
        </div>
        
        <!-- Modal de acceso administrativo -->
        <div class="admin-modal" id="admin-modal">
            <div class="admin-modal-content">
                <h3><i class="fas fa-lock"></i> Acceso Administrativo</h3>
                <p>Ingrese la contraseña de administrador:</p>
                <input type="password" id="admin-password" class="password-input" placeholder="Contraseña">
                <div class="error-message" id="admin-error"></div>
                <div class="modal-buttons">
                    <button class="whatsapp-btn" id="admin-login-btn">
                        <i class="fas fa-sign-in-alt"></i> Ingresar
                    </button>
                    <button class="reset-btn" id="cancel-admin-btn">
                        <i class="fas fa-times"></i> Cancelar
                    </button>
                </div>
            </div>
        </div>
        
        <!-- Panel de administración -->
        <div class="admin-panel" id="admin-panel">
            <h3><i class="fas fa-cog"></i> Panel de Administración</h3>
            
            <div class="info-row">
                <span class="info-label">Total participantes:</span>
                <span id="total-participants" class="info-value">0</span>
            </div>
            
            <h4>Participantes registrados:</h4>
            <div class="participant-list" id="participant-list">
                <!-- Lista de participantes -->
            </div>
            
            <div class="admin-controls">
                <button class="reset-btn" id="close-admin-btn">
                    <i class="fas fa-times"></i> Cerrar Panel
                </button>
            </div>
        </div>
        
        <footer>
            <i class="fas fa-info-circle"></i> EL POTE - Juego de Sorteo de Números | Todos los derechos reservados | &copy; 2023
        </footer>
    </div>
    
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Elementos del DOM
            const gridContainer = document.getElementById('grid-container');
            const whatsappBtn = document.getElementById('whatsapp-btn');
            const resetBtn = document.getElementById('reset-btn');
            const adminBtn = document.getElementById('admin-btn');
            const availableCount = document.getElementById('available-count');
            const prizeValue = document.getElementById('prize-value');
            const nextDraw = document.getElementById('next-draw');
            const selectedNumberDisplay = document.getElementById('selected-number');
            const statusInfo = document.getElementById('status-info');
            const winnerSection = document.getElementById('winner-section');
            const winnerNumber = document.getElementById('winner-number');
            const winnerName = document.getElementById('winner-name');
            const winnerPrize = document.getElementById('winner-prize');
            const adminModal = document.getElementById('admin-modal');
            const adminPanel = document.getElementById('admin-panel');
            const adminPassword = document.getElementById('admin-password');
            const adminLoginBtn = document.getElementById('admin-login-btn');
            const cancelAdminBtn = document.getElementById('cancel-admin-btn');
            const adminError = document.getElementById('admin-error');
            const participantList = document.getElementById('participant-list');
            const totalParticipants = document.getElementById('total-participants');
            const closeAdminBtn = document.getElementById('close-admin-btn');
            
            // Constantes del juego
            const NUMBER_PRICE = 250; // Precio en Bs
            const STORAGE_KEY = 'elPoteGameData';
            const ADMIN_PASSWORD = "admin123"; // Contraseña de administrador
            
            // Estado del juego
            let selectedNumber = null;
            let soldNumbers = []; // { number: 5, playerName: "Juan", playerLastName: "Pérez" }
            let nextDrawTime = null;
            let lastWinner = null;
            
            // Inicializar base de datos
            function initializeDatabase() {
                const savedData = localStorage.getItem(STORAGE_KEY);
                
                if (savedData) {
                    const gameData = JSON.parse(savedData);
                    soldNumbers = gameData.soldNumbers || [];
                    lastWinner = gameData.lastWinner || null;
                    
                    // Mostrar último ganador si existe
                    if (lastWinner) {
                        winnerSection.style.display = "block";
                        winnerNumber.textContent = lastWinner.number;
                        winnerName.textContent = ${lastWinner.playerName} ${lastWinner.playerLastName};
                        winnerPrize.textContent = Premio: Bs ${lastWinner.prizeAmount.toLocaleString()};
                        
                        // Resaltar número ganador
                        const winnerElement = document.querySelector(.number[data-number="${lastWinner.number}"]);
                        if (winnerElement) winnerElement.classList.add('winner');
                    }
                } else {
                    // Datos iniciales
                    soldNumbers = [];
                    lastWinner = null;
                    saveGameData();
                }
            }
            
            // Guardar datos del juego
            function saveGameData() {
                const gameData = {
                    soldNumbers: soldNumbers,
                    lastWinner: lastWinner,
                    nextDrawTime: nextDrawTime
                };
                localStorage.setItem(STORAGE_KEY, JSON.stringify(gameData));
            }
            
            // Actualizar lista de participantes en el panel de admin
            function updateParticipantsList() {
                participantList.innerHTML = '';
                totalParticipants.textContent = soldNumbers.length;
                
                if (soldNumbers.length === 0) {
                    participantList.innerHTML = '<p class="no-participants">No hay participantes registrados</p>';
                    return;
                }
                
                soldNumbers.forEach((participant, index) => {
                    const item = document.createElement('div');
                    item.className = 'participant-item';
                    item.innerHTML = `
                        <div class="participant-info">
                            <div class="participant-number">Número: ${participant.number}</div>
                            <div class="participant-name">${participant.playerName} ${participant.playerLastName}</div>
                        </div>
                        <div class="admin-actions">
                            <button class="delete-btn" data-index="${index}">
                                <i class="fas fa-trash"></i> Eliminar
                            </button>
                        </div>
                    `;
                    participantList.appendChild(item);
                });
                
                // Agregar eventos a los botones de eliminar
                document.querySelectorAll('.delete-btn').forEach(btn => {
                    btn.addEventListener('click', function() {
                        const index = parseInt(this.getAttribute('data-index'));
                        removeParticipant(index);
                    });
                });
            }
            
            // Eliminar un participante
            function removeParticipant(index) {
                if (index >= 0 && index < soldNumbers.length) {
                    const participant = soldNumbers[index];
                    
                    if (confirm(¿Está seguro que desea eliminar a ${participant.playerName} ${participant.playerLastName} (Número: ${participant.number})?)) {
                        // Quitar clase "sold" del número
                        const numberElement = document.querySelector(.number[data-number="${participant.number}"]);
                        if (numberElement) {
                            numberElement.classList.remove('sold');
                        }
                        
                        // Eliminar del array
                        soldNumbers.splice(index, 1);
                        
                        // Actualizar interfaz y base de datos
                        updateCounters();
                        updateParticipantsList();
                        saveGameData();
                        
                        alert('Participante eliminado correctamente');
                    }
                }
            }
            
            // Crear cuadrícula numérica
            function createNumberGrid() {
                gridContainer.innerHTML = '';
                
                for (let i = 1; i <= 100; i++) {
                    const numberElement = document.createElement('div');
                    numberElement.classList.add('number');
                    numberElement.textContent = i;
                    numberElement.dataset.number = i;
                    
                    // Verificar si el número está vendido
                    if (soldNumbers.find(item => item.number === i)) {
                        numberElement.classList.add('sold');
                    }
                    
                    // Verificar si es el ganador anterior
                    if (lastWinner && lastWinner.number === i) {
                        numberElement.classList.add('winner');
                    }
                    
                    // Evento de clic
                    numberElement.addEventListener('click', function() {
                        if (soldNumbers.find(item => item.number === i)) {
                            alert('Este número ya ha sido vendido. Por favor seleccione otro.');
                            return;
                        }
                        
                        // Deseleccionar cualquier número anterior
                        document.querySelectorAll('.number.selected').forEach(num => {
                            num.classList.remove('selected');
                        });
                        
                        // Seleccionar este número
                        this.classList.add('selected');
                        selectedNumber = i;
                        
                        // Actualizar información del jugador
                        selectedNumberDisplay.textContent = i;
                        statusInfo.textContent = "Listo para comprar";
                    });
                    
                    gridContainer.appendChild(numberElement);
                }
            }
            
            // Configurar el próximo sorteo
            function setupNextDraw() {
                const now = new Date();
                nextDrawTime = new Date();
                
                // Hora del sorteo: 20:00 (8 PM)
                nextDrawTime.setHours(20, 0, 0, 0);
                
                // Si ya pasó la hora de hoy, configurar para mañana
                if (now > nextDrawTime) {
                    nextDrawTime.setDate(nextDrawTime.getDate() + 1);
                }
                
                // Iniciar el contador
                updateNextDrawCounter();
            }
            
            // Actualizar contador para el próximo sorteo
            function updateNextDrawCounter() {
                const now = Date.now();
                const diff = nextDrawTime - now;
                
                if (diff <= 0) {
                    // ¡Es hora del sorteo!
                    performDraw();
                    setupNextDraw(); // Configurar el próximo sorteo para mañana
                    return;
                }
                
                const hours = Math.floor(diff / (1000 * 60 * 60));
                const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
                const seconds = Math.floor((diff % (1000 * 60)) / 1000);
                
                nextDraw.textContent = ${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')};
            }
            
            // Actualizar contadores
            function updateCounters() {
                const available = 100 - soldNumbers.length;
                availableCount.textContent = available;
                
                // Calcular premio: 250 Bs por número vendido
                const totalPrize = soldNumbers.length * NUMBER_PRICE;
                prizeValue.textContent = Bs ${totalPrize.toLocaleString()};
            }
            
            // Realizar el sorteo
            function performDraw() {
                // Quitar el ganador anterior si existe
                document.querySelectorAll('.number.winner').forEach(num => {
                    num.classList.remove('winner');
                });
                
                if (soldNumbers.length === 0) {
                    // No hay números vendidos, no hay ganador
                    winnerNumber.textContent = "No hubo";
                    winnerName.textContent = "No hay ganador";
                    winnerPrize.textContent = "Premio: Bs 0";
                    winnerSection.style.display = "block";
                    lastWinner = null;
                    saveGameData();
                    return;
                }
                
                // Seleccionar un número ganador aleatorio
                const randomIndex = Math.floor(Math.random() * soldNumbers.length);
                const winner = soldNumbers[randomIndex];
                
                // Calcular premio (80% del valor acumulado)
                const totalPrize = soldNumbers.length * NUMBER_PRICE;
                const winnerPrizeAmount = Math.floor(totalPrize * 0.8);
                
                // Guardar ganador
                lastWinner = {
                    ...winner,
                    prizeAmount: winnerPrizeAmount,
                    drawDate: new Date().toISOString()
                };
                
                // Mostrar el ganador
                winnerSection.style.display = "block";
                winnerNumber.textContent = winner.number;
                winnerName.textContent = ${winner.playerName} ${winner.playerLastName};
                winnerPrize.textContent = Premio: Bs ${winnerPrizeAmount.toLocaleString()};
                
                // Resaltar el número ganador en la cuadrícula
                const winnerElement = document.querySelector(.number[data-number="${winner.number}"]);
                winnerElement.classList.add('winner');
                
                // Crear confeti
                createConfetti();
                
                // Mostrar alerta
                alert(¡SORTEO REALIZADO!\n\nGanador: ${winner.playerName} ${winner.playerLastName}\nNúmero: ${winner.number}\nPremio: Bs ${winnerPrizeAmount.toLocaleString()});
                
                // Guardar datos
                saveGameData();
            }
            
            // Crear efecto de confeti
            function createConfetti() {
                const colors = ['#ff0000', '#00ff00', '#0000ff', '#ffff00', '#ff00ff', '#00ffff'];
                const container = document.body;
                
                for (let i = 0; i < 150; i++) {
                    const confetti = document.createElement('div');
                    confetti.className = 'confetti';
                    confetti.style.left = Math.random() * 100 + 'vw';
                    confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                    confetti.style.width = Math.random() * 10 + 5 + 'px';
                    confetti.style.height = Math.random() * 10 + 5 + 'px';
                    container.appendChild(confetti);
                    
                    // Animación
                    const animation = confetti.animate([
                        { top: '0vh', opacity: 1, transform: 'rotate(0deg)' },
                        { top: '100vh', opacity: 0, transform: 'rotate(360deg)' }
                    ], {
                        duration: Math.random() * 3000 + 2000,
                        easing: 'cubic-bezier(0,0,0.2,1)'
                    });
                    
                    // Eliminar después de la animación
                    animation.onfinish = () => confetti.remove();
                }
            }
            
            // Inicializar aplicación
            function initApp() {
                initializeDatabase();
                createNumberGrid();
                setupNextDraw();
                updateCounters();
                
                // Configurar temporizador para actualizar el contador
                setInterval(updateNextDrawCounter, 1000);
            }
            
            // Eventos
            whatsappBtn.addEventListener('click', function() {
                if (!selectedNumber) {
                    alert('Por favor seleccione un número primero.');
                    return;
                }
                
                if (soldNumbers.find(item => item.number === selectedNumber)) {
                    alert('Este número ya ha sido vendido. Por favor seleccione otro.');
                    return;
                }
                
                // Solicitar nombre y apellido
                const playerName = prompt("Por favor ingrese su nombre:");
                if (!playerName) {
                    alert("Debe ingresar un nombre para continuar.");
                    return;
                }
                
                const playerLastName = prompt("Por favor ingrese su apellido:");
                if (!playerLastName) {
                    alert("Debe ingresar un apellido para continuar.");
                    return;
                }
                
                // Marcar como vendido
                document.querySelector(.number[data-number="${selectedNumber}"]).classList.add('sold');
                document.querySelector(.number[data-number="${selectedNumber}"]).classList.remove('selected');
                
                soldNumbers.push({
                    number: selectedNumber,
                    playerName: playerName,
                    playerLastName: playerLastName
                });
                
                // Actualizar interfaz y base de datos
                updateCounters();
                statusInfo.textContent = "Número vendido";
                saveGameData();
                
                // Mensaje de WhatsApp
                const phoneNumber = "123456789"; // Reemplazar con número real
                const message = encodeURIComponent(
                    ! Deseo¡Hola! Deseo comprar el número ${selectedNumber} para el sorteo EL POTE.\n\n +
                    Por favor envíeme los datos de pago para realizar la transferencia.\n\n +
                    Valor: ${NUMBER_PRICE} Bs\n +
                    Número seleccionado: ${selectedNumber}\n +
                    Nombre: ${playerName} ${playerLastName}\n +
                    Gracias!
                );
                
                // Abrir WhatsApp
                window.open(https://wa.me/${phoneNumber}?text=${message}, '_blank');
                
                // Resetear selección
                selectedNumber = null;
                selectedNumberDisplay.textContent = "Ninguno";
            });
            
            resetBtn.addEventListener('click', function() {
                document.querySelectorAll('.number.selected').forEach(num => {
                    num.classList.remove('selected');
                });
                selectedNumber = null;
                selectedNumberDisplay.textContent = "Ninguno";
                statusInfo.textContent = "Selección reiniciada";
            });
            
            adminBtn.addEventListener('click', function() {
                adminModal.style.display = "flex";
                adminPassword.value = '';
                adminError.textContent = '';
                adminPassword.focus();
            });
            
            adminLoginBtn.addEventListener('click', function() {
                if (adminPassword.value === ADMIN_PASSWORD) {
                    adminModal.style.display = "none";
                    adminPanel.style.display = "block";
                    updateParticipantsList();
                } else {
                    adminError.textContent = "Contraseña incorrecta. Inténtelo de nuevo.";
                    adminPassword.focus();
                }
            });
            
            cancelAdminBtn.addEventListener('click', function() {
                adminModal.style.display = "none";
            });
            
            closeAdminBtn.addEventListener('click', function() {
                adminPanel.style.display = "none";
            });
            
            // Cerrar modal al hacer clic fuera
            adminModal.addEventListener('click', function(e) {
                if (e.target === adminModal) {
                    adminModal.style.display = "none";
                }
            });
            
            // Iniciar la aplicación
            initApp();
        });
    </script>
</body>
</html>
```

