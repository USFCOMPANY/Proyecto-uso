# Proyecto-uso
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>U$F | Evolución del Sistema</title>
    <style>
        :root { --accent: #00ff41; --bg: #050505; }
        body { background: var(--bg); color: white; font-family: 'Courier New', monospace; margin: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; overflow: hidden; }
        .glitch { font-size: 3rem; font-weight: bold; text-transform: uppercase; color: var(--accent); letter-spacing: 5px; animation: shift 2s infinite; }
        @keyframes shift { 0% { text-shadow: 2px 0 red; } 50% { text-shadow: -2px 0 blue; } 100% { text-shadow: 2px 0 red; } }
        .cta-box { border: 1px solid var(--accent); padding: 20px; background: rgba(0, 255, 65, 0.05); text-align: center; max-width: 80%; }
        .btn-exec { background: var(--accent); color: black; border: none; padding: 15px 30px; font-weight: bold; cursor: pointer; text-transform: uppercase; margin-top: 20px; transition: 0.3s; }
        .btn-exec:hover { transform: scale(1.1); box-shadow: 0 0 20px var(--accent); }
    </style>
</head>
<body>

    <div class="glitch">U$F PROJECT</div>
    
    <div class="cta-box">
        <p>[SISTEMA EN EVOLUCIÓN]</p>
        <p>Has entrado en el nexo del capital libre. No busques permiso, toma el poder.</p>
        <button class="btn-exec" onclick="location.href='TU_LINK_DE_PAGO_O_REGISTRO'">EJECUTAR ACCESO</button>
    </div>

    <script>
        console.log("U$F: Protocolo de Simbiosis Activo. Monitorizando flujos...");
        // Este script detectará el origen del visitante para optimizar la oferta automáticamente
    </script>
</body>
</html>
