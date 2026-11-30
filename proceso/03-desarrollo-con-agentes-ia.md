# Desarrollo con agentes de IA

Cuando el proyecto superó las 12.000 líneas, desarrollé **agentes de IA especializados en distintas áreas de la web**, con Claude Code. Yo los gestiono y reviso todo lo que producen. Ningún cambio llega a la web sin pasar por mí.

## El equipo

| Agente | Área | Qué puede tocar |
|---|---|---|
| **Coordinador** | Hilo principal: habla conmigo, reparte el trabajo y revisa. | No escribe código de la web. Organiza, revisa y me pregunta. |
| **Backend** | Cloud Functions, reglas de la base de datos y de Storage, configuración del hosting y herramientas de prueba. | Solo su área. Define el contrato de datos que usará el frontend. |
| **Frontend** | HTML, CSS, JavaScript de interfaz, traducciones y textos. | Solo su área. Si necesita algo del backend, se para y lo dice. |

Los agentes no hablan conmigo directamente ni se encargan trabajo entre ellos: todo pasa por el coordinador.

## El circuito de cada cambio

1. **Encargo.** Le pido algo al coordinador. Antes de repartirlo, me hace las preguntas necesarias para no adivinar.
2. **Backend primero.** Si el cambio toca datos, el backend define el contrato (qué rutas, qué campos, quién puede escribir) e implementa las funciones y las reglas, con sus casos de prueba de ataque y de uso legítimo.
3. **Frontend después.** Implementa la interfaz sobre ese contrato, con el estilo y los componentes que ya existen.
4. **Informe.** Cada agente edita la copia de trabajo, sin hacer commit ni desplegar, y devuelve un informe con formato fijo: qué cambió, por qué, qué riesgos ve y qué ha probado.
5. **Revisión.** El coordinador revisa el diff, ejecuta las comprobaciones automáticas y pasa una auditoría de seguridad de 10 puntos. Me presenta el resultado con tres opciones: aplicar, corregir o descartar.
6. **Decisión y despliegue.** Yo decido. Los commits y el despliegue los hago siempre yo.

## Reglas comunes

Un archivo de instrucciones compartido fija lo que todos deben respetar: sin frameworks ni compilación en la web, toda la comunicación con Firebase a través de la capa de datos, el escapado obligatorio, la regla de oro de las reglas de seguridad (probar el ataque) y la carpeta de datos privados, que ningún agente lee.

## Qué aportó

- **Lotes de cambios grandes revisables:** el primer lote reunió siete cambios con roles nuevos, cambios de reglas y funciones nuevas, y se pudo revisar pieza a pieza.
- **Seguridad desde el diseño:** al ir el backend primero con sus casos de ataque, el frontend no puede "arreglar" una carencia del servidor desde el navegador.
- **Trazabilidad:** cada cambio queda documentado con su informe y su revisión.

La IA acelera el trabajo, pero las decisiones (qué se construye, qué riesgo se acepta, qué se publica) siguen siendo mías.
