# Arquitectura y decisiones de seguridad

## Piezas

| Pieza | Qué hace |
|---|---|
| **Frontend estático** | HTML, CSS y JavaScript sin frameworks. Un archivo de configuración con los textos del club, otro con las traducciones y una capa de datos que es el único punto que habla con Firebase. |
| **Firebase Authentication** | Cuentas con email y contraseña, verificación de email y recuperación de contraseña. |
| **Realtime Database** | Cuentas y perfiles, eventos, inscripciones, chats, anuncios, tienda, liquidaciones e índices por sede. Protegida por reglas probadas automáticamente. |
| **Cloud Functions (Node.js 22)** | Todo lo que el navegador no debe decidir: aprobar perfiles, numerar alumnos, crear perfiles de menores, atender el chat como sensei, calcular importes, crear la sesión de pago y recibir el webhook de Stripe. |
| **Stripe** | Cobro por transferencia SEPA con confirmación asíncrona por webhook firmado. |
| **Firebase Hosting** | Servidor de la web, con CSP, `X-Frame-Options` y política de caché. |

## Decisiones

### El navegador no decide nada importante

Toda la interfaz pasa por una capa de datos única. Lo que es una decisión del club (aprobar, cobrar, confirmar) no lo escribe el navegador: lo pide a una Cloud Function, que lee el rol de quien llama en la base de datos y nunca se fía de lo que diga la petición.

### El dinero se calcula en el servidor

El navegador solo dice *qué* se quiere pagar (por ejemplo, "la cuota anual de estos tres perfiles"). El servidor comprueba que los perfiles son de esa cuenta, que están aprobados y que no la tienen ya pagada, calcula el importe de cada uno según su sede y aplica el cupón. El pago no cuenta hasta que llega el webhook firmado de Stripe. En una transferencia eso puede tardar días, así que la web distingue entre "solicitado" y "confirmado".

### Reglas con patrón inverso, y probadas

En Realtime Database los permisos se heredan hacia abajo y no se pueden retirar. Por eso:

1. El nodo de cada cuenta solo lo escribe la dirección (más la creación inicial de la propia cuenta, con una forma fija).
2. Los campos que el alumno sí puede tocar se le devuelven uno a uno, con validación de tipo y longitud.
3. Cada funcionalidad nueva añade dos casos a la batería: el uso legítimo (debe pasar) y el ataque (debe denegarse).

### Cada sensei solo ve sus sedes

Las reglas de Realtime Database no pueden filtrar una lista: o lees el nodo entero o no lo lees. Para que un sensei no reciba los datos de todo el club, el servidor mantiene una copia por sede y las reglas solo le dejan leer las de las sedes que tiene confirmadas. La confirmación es única: después, solo la dirección puede cambiarla.

### Datos de menores

- El perfil de un menor lo crea el servidor, que calcula las edades y registra el consentimiento del adulto responsable. Por debajo de 14 años es consentimiento parental (LOPDGDD, art. 7).
- El estado de verificación del email que ve el sensei se consulta a Firebase Authentication desde el servidor. Antes lo escribía el navegador y se podía falsificar.
- Las fotos de perfil no son públicas.

### XSS y CSP

Todo texto que viene de un usuario pasa por una función de escapado antes de llegar al HTML, y una comprobación automática busca interpolaciones sin escapar. La CSP está activa, sin scripts en línea. Cuando un fallo de conexión parecía pedir relajarla, se buscó otra solución (forzar WebSocket), porque abrir ese dominio habría permitido servir scripts a cualquiera.

## Comprobaciones automáticas antes de cada entrega

Un único comando ejecuta 17 comprobaciones. Cada una existe porque ese fallo ya ocurrió una vez:

- Sintaxis de todos los scripts y validez de los JSON.
- **389 casos de reglas:** ataques denegados y flujos legítimos permitidos.
- **107 pruebas de Cloud Functions:** permisos y lógica.
- Ningún dato sin escapar dentro de HTML.
- Precios, cupones y sedes idénticos en el frontend y en el servidor.
- Cada clave de traducción existe en los dos idiomas.
- Versión de caché idéntica en todos los archivos.
- El hosting no publica archivos privados, y no hay claves secretas en lo que se publica.
- Cada nodo de la base de datos que usa la web está cubierto por las reglas.
- La CSP está activa (no solo en modo informe).
- Cada Cloud Function comprueba la autenticación, y toda comprobación de administrador acepta también al superadmin.
