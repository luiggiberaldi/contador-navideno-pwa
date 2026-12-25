# Contador Navideño Venezolano — Hallacas y Bollos (v2.0 PWA)

Aplicación móvil instalable (**PWA**) y 100% funcional **sin internet** para llevar el conteo y ritmo de producción en jornadas familiares de hallacas y bollos.

## Qué incluye la versión 2.0

- **Instalable en el teléfono (PWA):** botón **Instalar** integrado (instalación directa en Android/Chrome y guía paso a paso en iPhone/Safari; se oculta automáticamente al abrirla ya instalada).
- **100% sin internet:** todos los estilos y lógica viven dentro de la app, respaldados por Service Worker.
- **Selector Hallacas / Bollos:** cuenta tanto hallacas como bollos con `+1` (y edición manual rápida), siempre viendo el **Total General** en vivo.
- **Sin errores de conteo:** `-1` nunca baja de `0` y descarta intervalos falsos si corriges un doble toque; confirmación antes de cambiar el inicio o reiniciar.
- **Métricas reales de cocina:** tiempo promedio, cronómetro en vivo, ritmo por minuto y por hora, tiempo total activo y detección automática de descansos largos (> 10 min) para no dañar el promedio.
- **Meta y hora estimada de cierre:** barra de progreso y cálculo aproximado de a qué hora terminan al ritmo actual.
- **Sonido opcional y compartir por WhatsApp:** clic discreto + campanita cada 10 unidades, y botón para compartir el resumen navideño.
