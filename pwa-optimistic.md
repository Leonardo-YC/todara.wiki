# ⚡ PWA y Optimistic UI

Para cumplir la promesa de una experiencia fluida y de "alta disponibilidad", Todara implementa tecnologías avanzadas en el navegador del cliente.

## 📱 Progressive Web App (PWA)
Todara es instalable. La configuración en `next.config.ts` inyecta los headers necesarios para registrar el Service Worker (`sw.js`) y el manifiesto (`manifest.json`).
- **Comportamiento Offline:** Si el usuario pierde conexión, la aplicación sirve una pantalla de fallback amigable ("Sofi perdió la señal") en lugar del clásico dinosaurio de Chrome.
- **Caché:** Los assets estáticos e imágenes del diseño boutique se almacenan en caché para aperturas casi instantáneas en dispositivos móviles.

## 🚀 Optimistic UI
La "Actualización Optimista" es el patrón de diseño donde la interfaz de usuario reacciona y se actualiza inmediatamente después de una acción del usuario, *antes* de que el servidor responda.
- En Todara, cuando un usuario marca una tarea como completada, el componente React actualiza el estado local al instante (apoyado por animaciones de Framer Motion).
- En segundo plano, se ejecuta el Server Action hacia Neon DB. Si la mutación falla, la UI revierte el estado silenciosamente y notifica al usuario.