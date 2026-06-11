Bot Generador de Entornos Docker
Este proyecto es un bot de Telegram que, cuando le describes lo que necesitas, genera automáticamente un entorno Docker y te lo manda de vuelta. Sin tocar ningún archivo, sin abrir terminales, solo escribiéndole al bot desde el móvil.
Por ejemplo, le escribes "quiero un entorno con Nginx y MySQL" y el bot te responde con el docker-compose.yml listo para usar.
¿Cómo funciona?
El flujo es este:

Le escribes al bot de Telegram
n8n recibe el mensaje por webhook a través de Ngrok
n8n llama a la IA de Groq con tu descripción
Groq genera el docker-compose.yml
El bot te responde con el fichero generado

Herramientas usadas

Docker + Docker Compose — para levantar todo el sistema
n8n — el cerebro que conecta todo
Groq (llama-3.3-70b) — la IA gratuita que genera los ficheros
OpenHands — agente que puede ejecutar los contenedores
Telegram Bot — la interfaz desde el móvil
Ngrok — para exponer el webhook sin abrir puertos

Estructura de archivos
docker-bot/
-- docker-compose.yml
-- n8n-data/
-- openhands-data/

Cómo arrancarlo

Clona el repo:
git clone https://github.com/MigueelGrc/docker-bot.git
cd docker-bot

Arranca los contenedores:
docker compose up -d

Abre Ngrok en una terminal separada:
ngrok http 5678

Actualiza la URL de Ngrok en el docker-compose.yml y reinicia n8n:
docker compose up -d --force-recreate n8n

Entra en n8n en http://localhost:5678 y activa los flujos "Docker bot" y "Telegram bot"
Escríbele al bot de Telegram y listo

## Capturas

### Contenedores corriendo
![docker compose ps](CapturaCompose.png)

### Flujo Docker Bot en n8n
![Flujo Docker Bot](CapturaFlow1.png)

### Flujo Telegram Bot en n8n
![Flujo Telegram Bot](CapturaFlow2.png)

### Bot funcionando en Telegram
![Bot en Telegram](CapturaTelegram.png)
