# ☁️ Despliegue en Vercel

Todara está optimizado para su despliegue continuo en **Vercel**, aprovechando sus capacidades nativas para Next.js.

## ⚙️ Configuración del Entorno de Producción

Para que la autenticación y la base de datos funcionen correctamente en Vercel, debes seguir estas reglas estrictas:

### 1. Variables de Entorno en Vercel
En el panel de configuración del proyecto (Settings > Environment Variables), asegúrate de establecer:
- **`AUTH_URL`**: Debe apuntar a la URL absoluta de producción (Ej: `https://todara.vercel.app`). Este es el error más común que rompe los redireccionamientos.
- **Credenciales OAuth Productivas**: Te recomendamos crear IDs de cliente OAuth separados en Google y GitHub exclusivos para el entorno de producción, manteniendo los locales intactos.

### 2. Actualización de Callbacks
Debes registrar las URL de redirección en los paneles de Google y GitHub para autorizar a Vercel:
- **Google Authorized Redirect URIs:** `https://todara.vercel.app/api/auth/callback/google`
- **GitHub Authorization callback URL:** `https://todara.vercel.app/api/auth/callback/github`

### 3. Build & Deploy
Vercel compilará automáticamente usando el comando `npm run build`. Al estar en Next.js 15, Vercel gestiona automáticamente los Edge Functions y las rutas Serverless necesarias para el Middleware y los Server Actions de Drizzle ORM.