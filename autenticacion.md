# 🔐 Auth.js v5 Passwordless

La seguridad en Todara se basa en un modelo "Passwordless" (sin contraseñas) para reducir la fricción y aumentar la seguridad contra brechas de datos.

## 🧩 Flujo de Autenticación
Implementamos **Auth.js v5** utilizando el adaptador `DrizzleAdapter` para persistir los usuarios en Neon DB.

### Métodos de Acceso:
1. **OAuth Providers:** Google y GitHub.
2. **Magic Links:** Envío de enlaces de un solo uso mediante `Nodemailer` a través de un servidor SMTP. El enlace expira en 24h.

## 🛡️ Estrategia de Sesión (JWT)
Para garantizar una experiencia continua (especialmente importante para PWA en móviles), utilizamos una estrategia basada en JSON Web Tokens (JWT) altamente personalizada:
- **MaxAge:** Sesión extendida a **90 días**.
- **UpdateAge:** El token se refresca cada 24 horas de uso activo, evitando que los usuarios frecuentes sean desconectados abruptamente.

## 🚦 Protección de Rutas (Middleware)
Un archivo `middleware.ts` global evalúa las cookies de JWT en cada petición:
- Redirige usuarios no autenticados de `/dashboard` hacia `/signin`.
- Redirige usuarios logueados que intenten acceder a la Landing (`/`) directamente hacia su Dashboard, mejorando el flujo de retención.