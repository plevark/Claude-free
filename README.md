# Claude AI Studio Pro

Una interfaz web profesional tipo "AI Dashboard" para chatear con modelos LLM y crear animaciones 2D interactivas.

## 🚀 Características
- **Chat Completo:** Interfaz moderna, soporte para adjuntar archivos, imágenes y videos.
- **Estudio de Animación 2D:** Generador de historias estilo TikTok/Reels con renderizado en Canvas.
- **Configuración Pro:** Menú dedicado para configurar tu `API_KEY` y `Base URL` (compatible con FreeLM API, OpenAI, Anthropic, etc.).

## 📦 Cómo subir a GitHub
1. Crea un nuevo repositorio en GitHub.
2. Sube estos tres archivos:
   - `index.html`: La interfaz principal.
   - `README.md`: Este archivo.
   - `js/api-config.js`: Archivo seguro para manejar la configuración.

## ⚙️ Configuración (API)
Para usar la API, abre el menú de ajustes en la interfaz (icono de engranaje) o edita el archivo `js/api-config.js` directamente:

```javascript
// Configura aquí tus credenciales
window.AI_CONFIG = {
    apiKey: "TU_API_KEY_AQUI",
    baseUrl: "https://api.freelmapi.com/v1"
};
```
