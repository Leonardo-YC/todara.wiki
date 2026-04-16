# 🗄️ Base de Datos (Neon + Drizzle)

Todara emplea una arquitectura de base de datos relacional orientada a la nube.

## ☁️ Neon DB (PostgreSQL Serverless)
Utilizamos Neon por su capacidad de escalar a cero, su soporte nativo para conexiones HTTP (crucial para entornos serverless y edge en Vercel) y su arquitectura de ramificación (branching) para desarrollo.

## 🛠️ Drizzle ORM
Drizzle actúa como nuestra capa de acceso a datos, garantizando Typescript end-to-end sin el sobrepeso de un ORM tradicional.

### Esquema Principal (`src/lib/db/schema.ts`)
- **Tablas Auth:** `users`, `accounts`, `sessions`, `verificationTokens` (Estándar de Auth.js).
- **Core Business:**
  - `categories`: Maneja las carpetas o etiquetas personalizadas del usuario (id, name, color, userId).
  - `tasks`: Almacena las tareas individuales. Tiene relación directa con `users` (Cascade Delete) y relación opcional con `categories` (Set Null). Utiliza un Enum de PostgreSQL para la propiedad `priority` (low, medium, high).

> Las migraciones se gestionan mediante `drizzle-kit push`, sincronizando el código TypeScript directamente con la base de datos remota.