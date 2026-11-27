# Agente de Soporte con Gemini y Google Sheets 🤖📊

Este proyecto es un agente de Inteligencia Artificial que procesa y analiza automáticamente comentarios y quejas de clientes recibidos a través de Google Forms / Google Sheets.

## 🚀 Características
- **Conexión Automática a Google Sheets**: Lee respuestas directamente desde la hoja de cálculo.
- **Análisis con Gemini AI**: Clasifica cada comentario en categorías (*Ventas*, *Soporte Técnico*, *Logística*) y determina el sentimiento (*Positivo*, *Negativo*, *Neutro*).
- **Actualización de Hoja de Cálculo**: Registra la clasificación, sentimiento y marca la fila como procesada.
- **Ejecución Programada**: Se ejecuta automáticamente de manera periódica (cada 15 minutos por defecto).

## 🛠️ Requisitos Previos

1. Python 3.9 o superior.
2. Cuenta de Google Cloud Console con la API de Google Sheets / Google Drive habilitada y credenciales OAuth 2.0 descargadas (`client_secrets.json`).
3. API Key de Google Gemini (`GEMINI_API_KEY`).

## 📦 Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   cd "Agente Soporte"
   ```

2. Instala las dependencias necesarias:
   ```bash
   pip install -r requirements.txt
   ```

3. Configura tus credenciales:
   - Copia `client_secrets.json.example` a `client_secrets.json` y completa con tus credenciales de Google OAuth.
   - Establece tu clave API de Gemini en una variable de entorno:
     ```bash
     # En PowerShell (Windows)
     $env:GEMINI_API_KEY="tu_api_key_aqui"

     # En Bash / Linux / macOS
     export GEMINI_API_KEY="tu_api_key_aqui"
     ```

## ⚙️ Uso

Ejecuta el script principal:
```bash
python agente_soporte.py
```

## 📸 Capturas — Práctica 1 (agente en la computadora)

### 1. Formulario de Quejas (Google Forms)
Entrada del usuario: el cliente escribe su nombre y su queja, sugerencia o comentario.

![Formulario de Quejas y Sugerencias](capturas/formulario_quejas.png)

### 2. Agente ejecutándose en la terminal
El script arranca, revisa la hoja y vuelve a revisar automáticamente cada cierto tiempo.

![Agente de soporte corriendo en la terminal](capturas/terminal_agente.png)

### 3. Resultados en Google Sheets
Base de datos con el análisis de Gemini: **Clasificación IA** (columna D), **Sentimiento IA** (columna E) y **Agente Ejecutado** (columna F).

![Hoja de cálculo con los resultados del agente](capturas/google_sheet_resultados.png)

## ☁️ Capturas — Práctica 2 (agente en la nube con GitHub Actions)

### 1. Ejecuciones en GitHub Actions
Ejecuciones manuales (`workflow_dispatch`) y programadas (`schedule`, cada 30 minutos) terminadas en verde.

![Pestaña Actions con ejecuciones manuales y programadas](capturas/p2_actions_ejecuciones.png)

### 2. Registros del paso "Ejecutar el agente"
El agente corre con `python agente_soporte.py --una-vez`, procesa una queja nueva y termina.

![Registros de GitHub Actions procesando una queja](capturas/p2_actions_log_agente.png)

### 3. Página principal en GitHub Pages
https://koraah0408.github.io/agente-soporte-info/

![Página principal de Agente de Soporte IA](capturas/p2_pages_index.png)

### 4. Política de privacidad en GitHub Pages
https://koraah0408.github.io/agente-soporte-info/privacidad.html

![Política de privacidad](capturas/p2_pages_privacidad.png)

### 5. App de Google en producción
Sección **Público** de Google Cloud con el estado de publicación **En producción**.

![Google Cloud: estado En producción](capturas/p2_google_cloud_produccion.png)

## 🐳 Capturas — Práctica 3 (agente en un contenedor Docker)

### 1. Archivos de Docker en el repositorio
El `Dockerfile` y el `.dockerignore` están subidos al repositorio; `.env`, `token.env` y `client_secrets.json` no.

![Repositorio con Dockerfile y .dockerignore](capturas/p3_repo_archivos.png)

### 2. Dockerfile
Parte de `python:3.12-slim`, copia primero `requirements.txt` para aprovechar la caché de capas y arranca con `ENTRYPOINT ["python", "agente_soporte.py"]`.

![Contenido del Dockerfile](capturas/p3_dockerfile.png)

### 3. .dockerignore
Excluye los secretos y archivos que no deben entrar a la imagen.

![Contenido del .dockerignore](capturas/p3_dockerignore.png)

## 🚂 Capturas — Práctica 4 (agente en la nube con Railway)

### 1. Railway CLI instalada y sesión iniciada
`railway --version` y `railway whoami`.

![railway --version y railway whoami](capturas/p4_railway_version_whoami.png)

### 2. Variables del servicio (valores ocultos)
`GEMINI_API_KEY` y `GOOGLE_TOKEN_JSON` guardadas en la pestaña **Variables** del servicio `agente`.

![Pestaña Variables en Railway](capturas/p4_railway_variables.png)

### 3. Proyecto y servicio en línea
Proyecto `agente-soporte-ia` con el servicio `agente` **Online** y el despliegue `railway up` activo.

![Panel de Railway con el servicio agente en verde](capturas/p4_railway_panel.png)

### 4. Registros del agente corriendo en Railway
El agente revisa la hoja cada minuto en modo continuo.

![Deploy Logs del servicio agente](capturas/p4_railway_deploy_logs.png)

### 5. Prueba de punta a punta
`railway status` con el servicio **Online** y `railway logs` con la queja nueva procesada por Railway (fila 21):

![railway status y railway logs con la queja procesada](capturas/p4_railway_logs_queja.png)

La misma fila clasificada en Google Sheets:

![Google Sheet con la fila 21 clasificada](capturas/p4_sheet_fila_railway.png)

### 6. Consumo del servicio (Usage)

![Página Usage de Railway](capturas/p4_railway_usage.png)
