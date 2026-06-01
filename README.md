# itz
a flower for another flower
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Flor Animada SVG</title>
    <style>
        /* Fondo del navegador */
        body {
            margin: 0;
            padding: 0;
            background: linear-gradient(#b10199, #ff7bcf, #ffd3f5);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        /* Contenedor del gráfico */
        svg {
            width: 90vmin;
            height: 90vmin;
        }

        /* --- ANIMACIONES --- */
        
        /* Hace que toda la flor se balancee suavemente */
        .flor-entera {
            animation: viento 4s ease-in-out infinite alternate;
            transform-origin: 250px 450px; /* Base del tallo */
        }

        /* Hace que los pétalos giren continuamente */
        .petalos-grupo {
            animation: rotacion 20s linear infinite;
            transform-origin: 250px 200px; /* Centro de la flor */
        }

        @keyframes viento {
            0% { transform: rotate(-5deg); }
            100% { transform: rotate(5deg); }
        }

        @keyframes rotacion {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

    <svg viewBox="0 0 500 500">
        <g class="flor-entera">
            
            <path d="M 250,200 Q 280,320 250,450" fill="none" stroke="#2d6a4f" stroke-width="12" stroke-linecap="round"/>
            
            <path d="M 262,300 Q 320,280 300,330 Q 262,320 262,300 Z" fill="#40916c"/>
            <path d="M 242,350 Q 180,340 190,390 Q 242,370 242,350 Z" fill="#40916c"/>

            <g class="petalos-grupo">
                <ellipse cx="250" cy="110" rx="20" ry="60" fill="#ffffff" />
                <ellipse cx="250" cy="290" rx="20" ry="60" fill="#ffffff" />
                <ellipse cx="160" cy="200" rx="60" ry="20" fill="#ffffff" />
                <ellipse cx="340" cy="200" rx="60" ry="20" fill="#ffffff" />
                <g transform="rotate(45 250 200)">
                    <ellipse cx="250" cy="110" rx="20" ry="60" fill="#f0f0f0" />
                    <ellipse cx="250" cy="290" rx="20" ry="60" fill="#f0f0f0" />
                    <ellipse cx="160" cy="200" rx="60" ry="20" fill="#f0f0f0" />
                    <ellipse cx="340" cy="200" rx="60" ry="20" fill="#f0f0f0" />
                </g>
            </g>

            <circle cx="250" cy="200" r="40" fill="#ffb703" stroke="#fb8500" stroke-width="4" />
            
        </g>
    </svg>

</body>
</html>
