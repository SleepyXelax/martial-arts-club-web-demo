# Cronología del proyecto

De una web estática con un archivo de textos a una plataforma con cuentas, pagos y gestión por sedes, en 57 versiones durante 2026. Cada etapa nació de una necesidad real del club.

## 1. Web del club con textos editables

La primera versión era una web estática de una sola página: historia, clases y horarios, exámenes, galería, contacto. Todos los textos y datos del club se sacaron a un único archivo de configuración (`manifest.js`) para que el propio club pudiera cambiarlos con el Bloc de notas, sin tocar el código.

**Decisión:** sin frameworks ni proceso de compilación. El club tenía que poder mantenerla y alojarla en cualquier sitio.

## 2. Cuentas reales y área personal

Llegaron las cuentas con Firebase Authentication y Realtime Database: cada alumno ve su cinturón, su progreso hacia el siguiente examen y sus eventos. Después, la web entera pasó detrás de una pantalla de acceso, porque es para socios.

Sobre esa base se fueron añadiendo:

- Panel de administración para los senseis: cuentas, eventos, tablón de anuncios y tienda.
- Eventos filtrados por cinturón y exámenes con créditos mínimos.
- Sedes ("dojos") con cuota propia y aprobación de cada cuenta nueva por un sensei.
- **Multicuenta familiar:** una madre o un padre gestiona a varios hijos desde una sola cuenta.
- Dos listas de cinturones (adultos y menores) y confirmación de examen en dos fases: "¿Acudió?" y "¿Aprobó?".
- Web bilingüe (español / inglés).

## 3. Primera auditoría de seguridad (agosto de 2026)

Una auditoría de caja blanca encontró 31 problemas, 4 de ellos críticos. El diagnóstico fue claro: **la funcionalidad era sólida, pero el navegador del alumno decidía cosas que solo debía decidir el club** (aprobar su propia cuenta, subirse de cinturón, marcar un pago como hecho).

Respuesta: función de escapado para todo el HTML generado, reglas de base de datos reescritas con validaciones, recuperación de contraseña y verificación de email, cabeceras de seguridad y modal de consentimiento legal (RGPD y LOPDGDD).

## 4. Todo a Firebase y pagos de verdad (agosto y septiembre de 2026)

- **Migración completa a Firebase Hosting** (26 de agosto): cabeceras de seguridad y caché en `firebase.json`, HTTPS y compresión automáticos.
- **Pagos con Stripe:** el pago por enlace autodeclarado se sustituyó por Stripe Checkout. El precio lo calcula una Cloud Function y el pago solo se confirma con un webhook firmado. Para los alumnos quedó un único método, la transferencia SEPA con confirmación automática.
- **Alumnos sin cuenta web ("fantasmas"):** quien ya entrenaba en el club sin registrarse conserva su asistencia y sus pagos, y se fusiona con su cuenta cuando se registra.
- **Liquidación del 10 %:** cada sensei liquida al club el 10 % de lo realmente recaudado en su sede, calculado en el servidor.

## 5. Segunda auditoría: la lección de las reglas (septiembre de 2026)

La re-auditoría encontró el fallo más instructivo del proyecto: las reglas reescritas tenían la intención correcta pero **no surtían efecto**. En Realtime Database un permiso concedido en un nodo padre se hereda y no se puede retirar en los hijos, así que las restricciones campo a campo eran código muerto.

Corrección: **patrón inverso** (el padre solo deja escribir al administrador y el permiso se devuelve campo a campo) y, sobre todo, un cambio de método:

> Una regla de seguridad no está terminada hasta que se ha simulado el ataque que debía impedir y ha salido denegado.

De ahí salieron el simulador de reglas y la batería de casos de prueba (hoy 389), que se ejecutan en cada entrega.

## 6. Estabilidad (octubre de 2026)

Algunos usuarios veían la página en blanco tras iniciar sesión. La causa: si una conexión WebSocket se cortaba, Firebase pasaba a "sondeo largo", que carga scripts de un dominio que la CSP bloquea a propósito. Se forzó WebSocket en vez de relajar la CSP, se añadió una pantalla de carga con tiempo límite y se blindó el acceso a `localStorage`.

**Regla que quedó:** cualquier espera de datos tiene pantalla de carga y tiempo límite.

## 7. Agentes de IA y lotes de cambios (noviembre de 2026)

Con más de 12.000 líneas, se montó un equipo de agentes de IA (coordinador, frontend y backend) y el trabajo pasó a organizarse en lotes revisados. Ver [Desarrollo con agentes de IA](03-desarrollo-con-agentes-ia.md).

- **Lote 1:** roles de superadmin y de admin por dojo (cada sensei solo ve sus sedes, servidas por un índice que mantiene el servidor), aprobación por perfil, número de alumno automático, perfiles de menores creados en el servidor con consentimiento parental, recibos de efectivo y Cloud Functions en Node.js 22.
- **Lote 2:** modo claro y modo oscuro.
- **Lote 3:** cuota anual de varios perfiles de la familia en un solo pago.
- **Lote 4:** panel de gestión con apartados plegables y eventos en vertical.

Junto al software se preparó documentación para usuarios: una guía en PDF para familias (registro, multicuenta y pago) y una presentación de formación para los senseis.

## 8. Esta demo

Para enseñar el proyecto sin exponer el club, se creó un proceso de construcción que parte de la versión real y produce esta demo: datos y club inventados, capa de datos sustituida por un simulador local y todo el frontend minificado. El backend real no sale del repositorio privado.
