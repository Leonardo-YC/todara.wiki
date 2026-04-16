<div align="center">
  <img src="https://todara.vercel.app/logos/todara-email.png" alt="Todara Logo" width="100" />
  
  # Todara: Documentación Técnica y Arquitectura
  
  *Centro de conocimiento para la ingeniería, diseño y operaciones del proyecto Todara.*

</div>

---

## 🏛️ Propósito de esta Wiki

Bienvenido a la documentación oficial de **Todara**. Mientras que el README del repositorio ofrece una visión general del producto, esta Wiki está diseñada estrictamente como el **manual de ingeniería**. 

Aquí documentamos las decisiones de arquitectura, los flujos de datos, la configuración del entorno de desarrollo y los patrones de diseño (Clean Architecture) implementados para construir esta PWA (Progressive Web App) "Boutique" orientada a la alta disponibilidad y la fricción cero.

---

## 🗺️ Directorio de Documentación

Utiliza el menú lateral (`_sidebar`) o los enlaces a continuación para navegar por las especificaciones técnicas del proyecto, divididas en tres dominios principales:

### 📚 1. Producto y Experiencia de Usuario (UX)
Define las reglas de negocio, la visión del producto y el comportamiento de la interfaz interactiva.
* **[✨ Características y Filosofía](caracteristicas):** Visión del MVP, modelo "Boutique" y reglas del Core Business.
* **[🐾 La experiencia Sofi (UI/UX)](experiencia-sofi):** Lógica de estados del componente `MascotFeedback`, integraciones con Framer Motion y gestión del Modo Claro/Oscuro nativo.

### 🛠️ 2. Ingeniería y Arquitectura Core
El corazón técnico de Todara. Aquí se documentan los flujos de datos y la integración de las herramientas Serverless.
* **[⚙️ Stack Tecnológico](tech-stack):** Justificación del uso de Next.js 15 (App Router), React 19, Tailwind CSS y la implementación de Server Actions.
* **[🔐 Auth.js v5 Passwordless](autenticacion):** Flujo detallado de la autenticación JWT (estrategia de 90 días), Magic Links (Nodemailer/SMTP), proveedores OAuth (Google/GitHub) y protección de rutas vía Middleware.
* **[🗄️ Base de Datos (Neon + Drizzle)](base-de-datos):** Diagrama y explicación del esquema relacional (`schema.ts`), y la configuración del cliente HTTP Serverless de Neon DB.
* **[⚡ PWA y Optimistic UI](pwa-optimistic):** Implementación de los Service Workers, manifiesto de la aplicación web y técnicas de actualización optimista en el cliente para enmascarar la latencia de red.

### 🚀 3. DevOps y Operaciones
Manual de procedimientos para levantar el entorno, testear y llevar la aplicación a producción.
* **[💻 Instalación Local](instalacion-local):** Guía paso a paso para configurar el entorno de desarrollo, gestión de variables `.env.local` y ejecución de migraciones con `drizzle-kit`.
* **[☁️ Despliegue en Vercel](despliegue):** Configuración del entorno de producción, gestión de webhooks, callbacks OAuth y consideraciones de despliegue continuo (CI/CD).

---

## 💡 Para Desarrolladores (Onboarding)

Si es tu primera vez explorando el código fuente de Todara, te recomendamos seguir este orden de lectura para asimilar la arquitectura rápidamente:

1. Lee **[Stack Tecnológico](tech-stack)** para entender la estructura de carpetas y los patrones de Server Actions.
2. Revisa **[Base de Datos](base-de-datos)** para comprender el modelo de datos.
3. Sigue los pasos de **[Instalación Local](instalacion-local)** para arrancar tu servidor local en `localhost:3000`.

---
> **Nota de Ingeniería:** Todara está en constante evolución "Viviendo el proceso". Esta documentación se actualiza conforme el MVP escala y se integran nuevas funcionalidades basadas en el feedback real de uso.

---

## Autor

**Leonardo Yupán Crúz** — Desarrollador Full-Stack & Estudiante de Ingeniería de Software.

- GitHub: [@Leonardo-YC](https://github.com/Leonardo-YC)
- LinkedIn: [Leonardo Yupán Crúz](https://linkedin.com)

© 2026 Leonardo Yupán Crúz. Uso educativo y profesional. Ver LICENSE.