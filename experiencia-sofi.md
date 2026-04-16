# 🐾 La experiencia Sofi (UI/UX)

La UI de Todara está diseñada para conectar emocionalmente con el usuario, y el eje central de esta experiencia es **Sofi**, nuestra mascota Schnauzer interactiva.

## 🐶 El Rol de Sofi
Sofi no es solo un elemento decorativo; actúa como el "feedback visual" del sistema. Dependiendo del estado de la aplicación, el componente `MascotFeedback` cambia su comportamiento:
- **Estado Happy:** Celebra cuando el usuario completa tareas o inicia sesión con éxito.
- **Estado Waiting:** Acompaña visualmente durante las cargas de red o procesos asíncronos.
- **Estado Error/Offline:** Notifica de forma amigable cuando se pierde la conexión con Neon DB o hay un fallo en Auth.js.

## 🎨 Sistema de Diseño
El diseño UI se apoya fuertemente en **Tailwind CSS** y componentes base de **Shadcn/UI**, fuertemente customizados para lograr la estética Boutique:
- **Border Radius:** Uso extendido de bordes redondeados pronunciados (`rounded-2xl`, `rounded-[3rem]`) para interfaces más amigables.
- **Sombras y Profundidad:** Capas de `drop-shadow` internas y externas para diferenciar tarjetas interactivas del fondo.
- **Modo Oscuro Nativo:** Integración estricta de clases `dark:` en todos los elementos, asegurando contraste y legibilidad en entornos de baja luz mediante `next-themes`.