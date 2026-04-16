# ⚙️ Stack Tecnológico

Todara utiliza un stack full-stack moderno, altamente tipado y orientado al rendimiento Serverless.

## 🏗️ Core
- **Framework:** Next.js 15 (App Router)
- **Librería UI:** React 19
- **Lenguaje:** TypeScript (Strict Mode habilitado)

## 🎨 Frontend y Diseño
- **Estilos:** Tailwind CSS v3
- **Componentes:** Shadcn/UI (Radix UI primitives)
- **Animaciones:** Framer Motion
- **Internacionalización:** Next-Intl
- **Iconos:** Lucide React & React Icons

## ⚙️ Backend y Datos
- **Autenticación:** Auth.js v5 (NextAuth)
- **Base de Datos:** Neon DB (PostgreSQL Serverless)
- **ORM:** Drizzle ORM
- **Envío de Emails:** Nodemailer + Servidor SMTP (Gmail)

## 📐 Patrones de Arquitectura
El proyecto adapta principios de **Clean Architecture** al ecosistema de Next.js:
- **Server Actions:** Toda la mutación de datos ocurre en Server Actions aislados, eliminando la necesidad de crear rutas de API tradicionales (Route Handlers) para operaciones CRUD básicas.
- **Componentes de Servidor vs Cliente:** Se prioriza el uso de React Server Components (RSC) para mejorar el SEO y reducir el bundle de JavaScript, delegando a componentes cliente (`'use client'`) estrictamente la interactividad (botones, modales, animaciones).