# 💻 Instalación Local

Guía paso a paso para levantar Todara en un entorno de desarrollo.

## 📋 Requisitos
- Node.js (v20 o superior)
- Git
- Bases de datos provisionadas en Neon DB.
- Credenciales en Google Cloud y GitHub (OAuth).

## 🚀 Pasos de Instalación

**1. Clonar y dependencias**
\`\`\`bash
git clone https://github.com/Leonardo-YC/todara.git
cd todara
npm install
\`\`\`

**2. Variables de Entorno**
Crea un archivo `.env.local` en la raíz. Necesitarás definir:
- `DATABASE_URL`: Connection string de Neon DB.
- `AUTH_SECRET`: Genera uno con `npx auth secret`.
- `AUTH_URL`: En local debe ser `http://localhost:3000`.
- Credenciales OAuth (`AUTH_GOOGLE_ID`, `AUTH_GITHUB_ID`, etc.).
- Credenciales SMTP para los Magic Links.

**3. Inicializar Base de Datos**
\`\`\`bash
npx drizzle-kit push
\`\`\`
Esto creará todas las tablas necesarias en tu instancia de Neon.

**4. Arrancar servidor**
\`\`\`bash
npm run dev
\`\`\`
La app estará disponible en `http://localhost:3000`.