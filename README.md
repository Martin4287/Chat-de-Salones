# 🎉 Chatbot para Salón de Fiestas

Asistente virtual con IA para salones de fiestas. Responde preguntas y permite agendar visitas.

## Estructura del proyecto

```
salon-chatbot/
├── api/
│   └── chat.js          ← Backend (Vercel Function)
├── public/
│   └── index.html       ← Frontend completo
├── vercel.json          ← Configuración de Vercel
└── README.md
```

## Deploy en Vercel (paso a paso)

### 1. Subir a GitHub
1. Creá un repositorio nuevo en github.com
2. Subí esta carpeta completa

### 2. Conectar con Vercel
1. Entrá a vercel.com → "Add New Project"
2. Importá tu repositorio de GitHub
3. Hacé clic en "Deploy"

### 3. Agregar la API Key de Gemini
1. En Vercel → tu proyecto → "Settings" → "Environment Variables"
2. Agregá:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** tu key de Google AI Studio
3. Hacé "Redeploy" para aplicar

¡Listo! Tu chatbot estará en `https://tu-proyecto.vercel.app`

## Personalización para cada salón

Solo editá el objeto `SALON_CONFIG` en `public/index.html`:

```js
const SALON_CONFIG = {
  nombre: "Nombre del Salón",
  capacidad: "hasta X personas",
  ubicacion: "Dirección completa",
  horario: "Horario de atención",
  telefono: "+54 11 XXXX-XXXX",
  precios: { ... },
  servicios: [ ... ],
  eventos: [ ... ]
};
```

Y los horarios disponibles en `DISPONIBILIDAD`.

## Próximos pasos (upgrades)

- [ ] Integración real con Google Calendar API
- [ ] Panel admin para que el salón edite su info sin tocar código
- [ ] Notificaciones por email/WhatsApp al agendar
- [ ] Múltiples salones en una misma plataforma (SaaS)
