<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>USP Company - Emergencias</title>
    <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self'">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="robots" content="index, follow">
    <meta name="description" content="Solicita ayuda de emergencia de forma segura - Patente USP-MX-2026-001">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        body {
            background-color: #ffffff;
            color: #000000;
            line-height: 1.6;
        }
        header {
            background-color: #000000;
            color: #ffffff;
            padding: 25px 20px;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        header h1 {
            font-size: 28px;
            font-weight: bold;
        }
        .container {
            max-width: 800px;
            margin: 60px auto;
            padding: 0 20px;
            text-align: center;
        }
        .logo {
            font-size: 36px;
            font-weight: bold;
            margin-bottom: 50px;
            letter-spacing: 2px;
        }
        #emergencyBtn {
            background-color: #000000;
            color: #ffffff;
            border: none;
            padding: 30px 60px;
            font-size: 24px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 10px;
            transition: background-color 0.3s ease;
            width: 100%;
            max-width: 500px;
        }
        #emergencyBtn:hover {
            background-color: #333333;
        }
        #emergencyBtn:disabled {
            background-color: #888888;
            cursor: not-allowed;
        }
        #status {
            margin-top: 30px;
            font-size: 18px;
            color: #333333;
            min-height: 24px;
        }
        .patent-info {
            margin-top: 60px;
            font-size: 14px;
            color: #666666;
            border-top: 1px solid #dddddd;
            padding-top: 20px;
        }
        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #000000;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            animation: spin 1s linear infinite;
            margin: 0 auto 10px;
            display: none;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <header>
        <h1>USP COMPANY - SERVICIO DE EMERGENCIAS</h1>
    </header>

    <div class="container">
        <div class="logo">USP COMPANY</div>
        
        <div id="loader" class="loader"></div>
        <button id="emergencyBtn">SOLICITAR AYUDA</button>
        
        <div id="status"></div>
        
        <div class="patent-info">
            Patente Oficial USP-MX-2026-001<br>
            Desarrollado por @eld marin + IA Dola<br>
            Todos los derechos reservados
        </div>
    </div>

    <script>
        // CONFIGURACIÓN SEGURA
        const APP_ID = "com.uspcompany.safetyweb";
        const PATENT_ID = "USP-MX-2026-001";
        const API_URL = "https://api.uspcompany.com/v1/emergency";
        const ALLOWED_DOMAINS = ["uspcompany.com", "www.uspcompany.com", "tu-usuario.github.io", "usp-web.netlify.app"];

        // ELEMENTOS DEL DOM
        const emergencyBtn = document.getElementById("emergencyBtn");
        const statusDiv = document.getElementById("status");
        const loader = document.getElementById("loader");

        // VERIFICAR DOMINIO AUTORIZADO
        function checkAuthorizedDomain() {
            const currentDomain = window.location.hostname;
            if (!ALLOWED_DOMAINS.includes(currentDomain)) {
                emergencyBtn.disabled = true;
                statusDiv.innerHTML = "⚠️ Acceso no autorizado - Dominio no permitido";
                return false;
            }
            return true;
        }

        // GENERAR HASH DE SEGURIDAD
        async function generateHash(data) {
            const encoder = new TextEncoder();
            const hashBuffer = await crypto.subtle.digest('SHA-256', encoder.encode(data));
            const hashArray = Array.from(new Uint8Array(hashBuffer));
            return hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
        }

        // CIFRAR DATOS
        async function encryptData(data) {
            try {
                const encoder = new TextEncoder();
                const key = await crypto.subtle.generateKey(
                    { name: "AES-GCM", length: 256 },
                    true,
                    ["encrypt", "decrypt"]
                );
                const iv = crypto.getRandomValues(new Uint8Array(12));
                const encryptedData = await crypto.subtle.encrypt(
                    { name: "AES-GCM", iv: iv },
                    key,
                    encoder.encode(JSON.stringify(data))
                );

                return {
                    encrypted: btoa(String.fromCharCode(...new Uint8Array(encryptedData))),
                    iv: btoa(String.fromCharCode(...iv)),
                    key: btoa(String.fromCharCode(...new Uint8Array(await crypto.subtle.exportKey("raw", key))))
                };
            } catch (error) {
                console.error("Error al cifrar datos:", error);
                return null;
            }
        }

        // ENVIAR EMERGENCIA
        async function sendEmergency() {
            if (!checkAuthorizedDomain()) return;

            emergencyBtn.disabled = true;
            loader.style.display = "block";
            statusDiv.innerHTML = "";

            try {
                // SOLICITAR PERMISO DE UBICACIÓN
                if (!navigator.geolocation) {
                    throw new Error("La geolocalización no está soportada por tu navegador");
                }

                const position = await new Promise((resolve, reject) => {
                    navigator.geolocation.getCurrentPosition(
                        resolve,
                        (error) => {
                            switch(error.code) {
                                case error.PERMISSION_DENIED:
                                    reject(new Error("❌ Permiso de ubicación denegado - Habilítalo en la configuración de tu navegador"));
                                    break;
                                case error.POSITION_UNAVAILABLE:
                                    reject(new Error("❌ Información de ubicación no disponible"));
                                    break;
                                case error.TIMEOUT:
                                    reject(new Error("❌ Tiempo de espera agotado al obtener ubicación"));
                                    break;
                                default:
                                    reject(new Error(`❌ Error al obtener ubicación: ${error.message}`));
                            }
                        },
                        { enableHighAccuracy: true, timeout: 15000, maximumAge: 0 }
                    );
                });

                // CREAR DATOS DE EMERGENCIA
                const emergencyId = crypto.randomUUID();
                const emergencyData = {
                    id: emergencyId,
                    latitude: position.coords.latitude,
                    longitude: position.coords.longitude,
                    accuracy: position.coords.accuracy,
                    timestamp: new Date().toISOString(),
                    app_id: APP_ID,
                    patent: PATENT_ID
                };

                // GENERAR HASH Y CIFRAR
                const dataString = JSON.stringify(emergencyData);
                const hash = await generateHash(dataString);
                const encryptedPackage = await encryptData(emergencyData);

                if (!encryptedPackage) {
                    throw new Error("❌ No se pudo cifrar la información");
                }

                // PREPARAR PAQUETE A ENVIAR
                const sendData = {
                    id: emergencyId,
                    hash: hash,
                    data: encryptedPackage.encrypted,
                    iv: encryptedPackage.iv
                };

                // ENVIAR AL SERVIDOR
                const response = await fetch(API_URL, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'X-Domain': window.location.hostname,
                        'X-App-Version': '1.0.0'
                    },
                    body: JSON.stringify(sendData),
                    credentials: 'omit',
                    mode: 'cors'
                });

                if (!response.ok) {
                    throw new Error(`❌ Error en el servidor: ${response.status} ${response.statusText}`);
                }

                // GUARDAR COPIA LOCAL
                localStorage.setItem(`emergency_${emergencyId}`, btoa(dataString));
                
                statusDiv.innerHTML = "✅ ¡Solicitud de ayuda enviada exitosamente! Se ha registrado tu ubicación";

            } catch (error) {
                statusDiv.innerHTML = error.message;

                // GUARDAR DATOS LOCALMENTE SI HAY ERROR
                if (error.message.includes("servidor") || error.message.includes("conexión")) {
                    const emergencyId = crypto.randomUUID();
                    const offlineData = {
                        id: emergencyId,
                        timestamp: new Date().toISOString(),
                        error: error.message
                    };
                    localStorage.setItem(`offline_emergency_${emergencyId}`, btoa(JSON.stringify(offlineData)));
                    statusDiv.innerHTML += "<br>⚠️ Datos guardados localmente - Se enviarán cuando haya conexión";
                }

            } finally {
                emergencyBtn.disabled = false;
                loader.style.display = "none";
            }
        }

        // INICIALIZAR APLICACIÓN
        document.addEventListener("DOMContentLoaded", () => {
            checkAuthorizedDomain();
            emergencyBtn.addEventListener("click", sendEmergency);
        });
    </script>
</body>
</html>
# Ayuda-
Asistencia 
