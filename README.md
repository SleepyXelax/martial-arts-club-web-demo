# Martial Arts Club Web · demo

Plataforma web privada para un club de artes marciales con varias sedes: área de familias, exámenes de cinturón, eventos con inscripción y pago, cobro de cuotas por transferencia y paneles de gestión para cada sensei y para la dirección del club.

La web está **en producción para un club real**. Este repositorio es su escaparate: cuenta cómo se construyó y ofrece una **demo navegable con un club y unos datos inventados** ("Dojo Kaizen").

[**▶ Abrir la demo**](https://sleepyxelax.github.io/martial-arts-club-web-demo/) · entra con un clic como familia, alumno, sensei o dirección.

> El código fuente de la web real es privado. Aquí no hay backend, ni reglas de la base de datos, ni configuración de Firebase o Stripe, ni ningún dato del club o de sus alumnos. Ver [Qué hay en este repositorio](#qué-hay-en-este-repositorio).

![Pantalla de acceso de la demo con el selector de rol](capturas/01-acceso.jpg)

---

## Qué hace

|Rol|Qué puede hacer|
|-|-|
|**Familia / alumno**|Registrarse (con consentimiento legal y parental para menores), gestionar varios perfiles en una misma cuenta (madre, padre e hijos), ver su progreso hacia el siguiente cinturón, apuntarse a eventos y exámenes según su cinturón y sus créditos, pagar la cuota anual de varios perfiles en un solo pago, descargar sus recibos y chatear con su sensei.|
|**Sensei de dojo**|Aprobar o rechazar las altas de **sus** dojos, fusionarlas con alumnos que ya entrenaban sin cuenta, confirmar asistencia y aprobados de examen, emitir recibos de pagos en efectivo, importar la asistencia desde Excel, atender el chat y liquidar al club el 10 % de las mensualidades de su dojo.|
|**Dirección (superadmin)**|Todo lo anterior para todo el club, más eventos, tablón de anuncios, tienda, citas privadas y liquidaciones de todos los dojos.|

Además: web bilingüe (español / inglés), modo claro y oscuro, diseño adaptado a móvil, notificaciones del navegador y numeración automática de alumnos.

|||
|-|-|
|![Área personal de una familia](capturas/03-area-familia.jpg)|![Calendario de eventos y exámenes](capturas/04-eventos.jpg)|
|![Panel de gestión del sensei](capturas/05-panel-sensei.jpg)|![Pasarela de pago simulada](capturas/06-pasarela-simulada.jpg)|

<p align="center">
  <img src="capturas/07-movil-acceso-oscuro.jpg" width="260" alt="Acceso en móvil, modo oscuro">
  <img src="capturas/08-movil-inicio-oscuro.jpg" width="260" alt="Inicio en móvil, modo oscuro">
</p>

## Tecnología

* **Frontend:** HTML, CSS y JavaScript sin frameworks ni compilación. Todos los textos editables del club viven en un único archivo de configuración, pensado para que el club pueda cambiarlos sin programar.
* **Backend:** Firebase (Authentication, Realtime Database, Storage, Hosting) y **Cloud Functions en Node.js 22**.
* **Pagos:** Stripe Checkout con transferencia SEPA. El importe se calcula siempre en el servidor y el pago solo se da por bueno cuando llega el **webhook firmado** de Stripe.
* **Calidad:** una batería de comprobaciones automáticas que se ejecuta antes de cada entrega (ver más abajo).

```mermaid
flowchart LR
  N[Navegador<br>HTML · CSS · JS] -- Auth --> A[Firebase Authentication]
  N -- lee/escribe<br>según reglas --> D[(Realtime Database)]
  N -- llamadas --> F[Cloud Functions]
  F -- crea sesión de pago --> S[Stripe Checkout]
  S -- webhook firmado --> F
  F -- escribe lo que el<br>navegador no puede --> D
  F -- índices por dojo --> D
```

Algunas cifras de la versión actual: unas 5.400 líneas de JavaScript de interfaz, 1.400 de Cloud Functions, 450 de reglas de seguridad, **389 casos de prueba de reglas** (ataques que deben denegarse y flujos legítimos que deben funcionar) y **107 pruebas de Cloud Functions**.

## Seguridad

La web maneja datos de menores y dinero, así que la seguridad marcó buena parte del proyecto:

* **Dos auditorías de seguridad** de caja blanca (agosto y septiembre de 2026) y sus correcciones.
* **Frontera de confianza en el servidor.** Todo lo que no debe decidir el navegador (aprobar una cuenta, asignar un número de alumno, calcular un importe, confirmar un pago, crear el perfil de un menor) lo hace una Cloud Function que comprueba quién llama.
* **Reglas de la base de datos con patrón inverso.** En Realtime Database los permisos se heredan hacia abajo y no se pueden retirar, así que el nodo padre solo permite escribir al administrador y se devuelve el permiso campo a campo. Cada regla se prueba con un simulador: el ataque tiene que salir denegado.
* **Lecturas por dojo.** Las reglas de RTDB no filtran listas, así que cada sensei lee un índice de sus dojos que mantiene el servidor, nunca la lista completa de alumnos.
* **Sin XSS.** Todo dato de usuario se escapa antes de pintarse, y una comprobación automática busca interpolaciones sin escapar.
* **Política de seguridad de contenidos (CSP)** activa, sin scripts en línea.
* **Protección de datos (RGPD / LOPDGDD):** consentimiento registrado por el servidor, consentimiento parental para menores de 14 años y verificación de email consultada al servidor (no al navegador).

## Cómo se hizo

El proyecto ha pasado por **57 versiones** desde una web estática con un archivo de textos hasta la plataforma actual. Las etapas principales, las decisiones y los errores de los que se aprendió están en:

* [Cronología del proyecto](proceso/01-cronologia.md)
* [Arquitectura y decisiones de seguridad](proceso/02-arquitectura-y-seguridad.md)
* [Desarrollo con agentes de IA](proceso/03-desarrollo-con-agentes-ia.md)

### Desarrollo con agentes de IA

Para la creación de diferentes partes de la web, se desarrollaron **agentes de IA especializados en distintas áreas de la web** (un coordinador, uno de frontend y uno de backend), **gestionados y revisados por mí**. Cada cambio pasa por un mismo circuito: el coordinador aclara el encargo, el backend define el contrato de datos, el frontend lo implementa, y yo reviso el resultado con el diff, las comprobaciones automáticas y una auditoría de seguridad antes de decidir si se aplica. El despliegue lo hago siempre yo. Más detalle en [Desarrollo con agentes de IA](proceso/03-desarrollo-con-agentes-ia.md).

## Qué hay en este repositorio

|Carpeta|Contenido|
|-|-|
|`docs/`|La demo publicada en GitHub Pages: HTML, CSS y JavaScript **minificados**.|
|`capturas/`|Capturas de la demo.|
|`proceso/`|Documentación del proceso de creación.|

**Cómo funciona la demo:** la capa de datos de la web real se sustituye por un simulador que corre entero en tu navegador. Los datos son inventados y se guardan en el `localStorage` de tu navegador, así que puedes registrarte, aprobar cuentas, apuntarte a eventos o "pagar" sin miedo. El botón **Restablecer** vuelve al estado inicial. Las "Cloud Functions" de la demo son versiones simplificadas para enseñar el flujo; las reales, con todas sus comprobaciones, no se publican. Abre la demo en dos pestañas (por ejemplo, familia en una y sensei en otra) y verás los cambios en tiempo real.

**Qué no hay:** el código fuente original sin minificar, las Cloud Functions, las reglas de seguridad, la configuración de Firebase o Stripe, y ningún nombre, email, teléfono, sede o dato de alumnos del club real.

## Licencia

© 2026 SleepyXelax. Todos los derechos reservados. Este repositorio se publica solo para que se pueda ver y probar; no se concede permiso para copiar ni reutilizar su contenido.

---

### English summary

A private web platform for a multi-site martial arts club: family accounts with several profiles, belt exams, event sign-ups, SEPA payments through Stripe with signed webhooks, and per-dojo management panels. The real site is in production for a real club; this repository shows how it was built and offers a [**live demo**](https://sleepyxelax.github.io/martial-arts-club-web-demo/) with a fictional club and fake data that runs entirely in your browser. Built with vanilla HTML/CSS/JS, Firebase (Auth, Realtime Database, Cloud Functions on Node.js 22) and Stripe. The latest versions were developed with specialised AI agents (coordinator, frontend, backend), managed and reviewed by me. The original source code is private.

