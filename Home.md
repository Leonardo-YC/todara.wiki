<div align="center">
  <img src="https://todara.vercel.app/logos/todara-email.png" alt="Todara Logo" width="100" />
  
  # Centro de Documentación Técnica - Todara
  
  *Referencia arquitectónica, guías de desarrollo y decisiones de ingeniería.*

</div>

---

Bienvenido a la Wiki oficial de **Todara**. Mientras que el archivo `README.md` proporciona una visión general del producto, esta Wiki está diseñada para ser el **hub central de ingeniería**. 

Aquí documentamos la arquitectura del sistema, los patrones de diseño, las integraciones de terceros y el flujo de datos que hacen posible esta PWA "Boutique".

## 🏗️ Filosofía de Arquitectura

Todara está construido sobre el ecosistema de **Next.js 15 (App Router)**, priorizando el rendimiento en el servidor y la experiencia de usuario fluida en el cliente. Nuestras tres decisiones arquitectónicas principales son:

1. **Server-First Data Fetching:** Utilización intensiva de React Server Components (RSC) y Server Actions para mutaciones, reduciendo el JavaScript enviado al cliente y mejorando la seguridad.
2. **Autenticación Delegada e Invisible:** Implementación de Auth.js v5 en modo *Passwordless*. La gestión de sesiones se maneja vía JWT (JSON Web Tokens) con una estrategia de expiración prolongada (90 días) adaptada para la retención en dispositivos móviles (PWA).
3. **Persistencia Serverless:** Uso de Neon DB con PostgreSQL a través de Drizzle ORM, garantizando escalabilidad automática, conexiones HTTP ligeras y tipado estricto extremo a extremo (End-to-End Type Safety).

---

## 📚 Índice de Documentación

Utiliza el menú lateral (`_sidebar`) o los enlaces a continuación para navegar por la documentación técnica profunda del proyecto:

### 1. Ingeniería Core
* [⚙️ **Stack Tecnológico y Patrones**](tech-stack) — Detalles sobre la adaptación de Clean Architecture, manejo de Server Actions y estructura de carpetas.
* [🗄️ **Esquema de Base de Datos**](base-de-datos) — Documentación de nuestras tablas (Users, Tasks, Categories, etc.) en Drizzle ORM y lógica de relaciones.

### 2. Seguridad y Accesos
* [🔐 **Flujo de Autenticación (Auth.js v5)**](autenticacion) — Explicación del sistema Passwordless, el callback de redirección dinámica y el envío de Magic Links vía Nodemailer.

### 3. Experiencia de Usuario (Frontend)
* [⚡ **Progressive Web App y Optimistic UI**](pwa-optimistic) — Cómo configuramos el `manifest.json`, los headers del Service Worker y la actualización instantánea del UI.
* [🐾 **El Sistema "Sofi" (Feedback Emocional)**](experiencia-sofi) — Documentación del componente `MascotFeedback`, estados integrados y diseño del sistema Boutique con Tailwind CSS + Shadcn.

### 4. Operaciones e Infraestructura
* [💻 **Guía de Desarrollo Local**](instalacion-local) — Configuración de variables de entorno, scripts de migración (`drizzle-kit`) y levantamiento del entorno de desarrollo.
* [☁️ **Estrategia de Despliegue (Vercel)**](despliegue) — Configuración de DNS, variables de producción y bypass de errores de Linting/TypeScript en CI/CD.

---

> **Nota para Desarrolladores:** El código fuente de Todara utiliza TypeScript en *Modo Estricto*. Cualquier nueva contribución o feature debe mantener la integridad de tipos (Types) con el esquema de la base de datos y evitar el uso de `any` explícitos.