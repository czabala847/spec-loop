# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Versionado [SemVer](https://semver.org/lang/es/): un cambio que obliga a migrar specs existentes o el archivo de memoria del proyecto es **mayor**; una regla o fase nueva es **menor**; una corrección de redacción es **parche**.

## [1.6.0] - 2026-12-07

### Cambiado

- `spec-retro`: las reglas propuestas ya no llevan origen `(retro AAAA-MM-DD: <specs>)`. Los IDs de specs de un proyecto no significan nada en la fuente compartida ni en otros repos, y engordaban archivos que se leen en cada sesión. Las specs que respaldan una propuesta se citan solo en el chat. Para no apilar reglas, la retro lee el lugar exacto donde iría el cambio y, si una regla ya cubre la causa, propone reescribirla, sin buscar marcas.
- `spec-retro`: cada propuesta sale en dos partes: el texto para la fuente de las skills, sin nada del proyecto (librerías, rutas, archivos, herramientas), y lo específico para el archivo de memoria del proyecto.
- `spec` (template, Sección 5): `Consumidores:` incluye a quien solo reenvía el contrato y a los tests, fakes y mocks que lo instancian, buscados por el símbolo que cambia. Las props de un componente cuentan como contrato. Dos pasos que tocan el mismo archivo y no compilan por separado son uno solo. Si el archivo de memoria fija un tope de tamaño por archivo, la extracción va en el paso que lo superaría.
- `spec` (template, Sección 4): cada supuesto externo dice también cómo responde la dependencia ante un error, verificado con una respuesta real.
- `spec` (template, Sección 6): dos anti-patrones nuevos: un `(dev)` sin ruta ni datos de prueba, y un criterio que nombra la herramienta de un agente.
- `spec` (Fase 2): preguntas nuevas en Integración (por cuántos caminos se carga o refresca el dato) y en UX (qué pasa con lo que depende de un elemento deshabilitado o vacío y al revertirlo; tamaños de pantalla y contenido más largo).

## [1.5.0] - 2026-10-27

### Cambiado

- `spec-consolidar`: también atiende áreas sin doc. Cubre el hueco de las áreas con muchas specs vigentes que nunca tenían doc, porque solo nacía al cerrar una spec que dejara algo para conservar. Decide con cuatro filtros si hace falta un doc: pesa (5 o más vigentes o es transversal), no cabe en el archivo de memoria, no cabe como sección de un doc existente, y se paga solo (si entró por acumular, la fila tiene que bajar de 5 vigentes). Antes que un archivo nuevo, prefiere asignar un doc existente o una sección de uno. El borrador se escribe desde los puntos de entrada del código y pasa por la misma validación y poda que un doc existente.
- `spec-consolidar`: el código solo puede contradecir lo que muestra. Lo que depende de un sistema externo (un backend, un servicio de terceros) no se corrige ni se poda por no aparecer en el repo: se reporta como "no verificable desde el código". Los hechos externos verificados, con su fecha, y los supuestos sin verificar, marcados como tales, se quedan en el doc. Una decisión sobre un sistema externo ya no se toma por reemplazo mal marcado.
- `spec-impl`: ya no crea docs. Si el área no tiene doc, solo propone asignarle uno existente; al cerrar, avisa que se corra `/spec-consolidar` cuando el área tiene 5 o más vigentes, tenga doc o no.
- `spec`: el criterio para darle doc a un área pasa de `spec-impl/references/doc-nuevo.md` a `spec/references/doc-nuevo.md`, porque ahora lo usa `spec-consolidar`.
- `spec-areas` y README: remiten a `/spec-consolidar` para las áreas sin doc con 5 o más specs vigentes.

## [1.4.0] - 2026-10-27

### Cambiado

- `spec-areas`: la regla del vocabulario nombra las áreas-capa (`ui`, `components`…) y por qué no sirven: se llenan de specs que ya tienen otra área y desplazan a las relevantes en lo que lee `/spec`. Lo visual va al área de la pantalla o flujo donde se ve. Excepción: una capa con contrato y doc propio (p. ej. `api`).
- `spec-areas`: el modo revisión detecta áreas-capa (más de la mitad de sus specs ya tienen otra área) y propone repartir sus specs y sacarla del vocabulario.
- `spec` y `spec-impl`: al proponer un área nueva, aplican el mismo criterio para que un área-capa no vuelva a nacer.

## [1.3.0] - 2026-10-27

### Cambiado

- `spec-consolidar`: antes de consolidar, pone el doc al día con el código, que es la fuente de la verdad. Valida lo que el doc nombra (archivos, símbolos, rutas, variables) en todo el doc, y el comportamiento en las secciones que tocan las specs de la fila. Poda lo que el código ya dice o es historia (snippets, diagramas, helpers internos, renombres) con un tope de ~500 líneas por doc, salvo que el archivo de memoria declare otro. Nunca saca lo que sostiene a una spec consolidada y actualiza las referencias `§N` si una sección cambia. "Sigue en pie" lo decide el código.
- `spec-impl`: en 5.2, una entrada a un doc reescribe la parte que cambió en vez de agregar un párrafo al lado, para que el doc no se vuelva un historial.

## [1.2.0] - 2026-10-27

### Agregado

- `spec-consolidar`: revisa las specs vigentes de un área contra su doc vigente, propone las líneas que le faltan al doc y marca `Consolidada en` las que quedan cubiertas. También señala reemplazos mal marcados y áreas mal asignadas. Cubre el hueco de las áreas que ya tienen doc, donde la fila de vigentes solo crecía y `/spec` dejaba de leer las más viejas.

### Cambiado

- `spec`: el criterio de consolidación vive en `template.md` (campo `Consolidada en`) y aclara que solo cuenta lo que sigue en pie. `spec-impl/references/doc-nuevo.md` remite a él.
- `spec-impl`: en 5.4, si un área de la spec cerrada tiene doc y 5 o más specs vigentes, avisa que se puede correr `/spec-consolidar`.
- `spec-areas`: el modo revisión reporta las áreas con doc y 5 o más specs vigentes.
- README: el ciclo separa el flujo de cada feature de las skills de mantenimiento, y explica cómo arma `/spec` su contexto (doc del área + hasta 4 specs vigentes).

## [1.1.0] - 2026-10-20

### Cambiado

- `spec`: la "y" del pedido ya no divide la spec. En la Fase 0 solo marca un corte candidato, y la división la decide el control de tamaño, que ahora se mide al cerrar cada bloque de preguntas. La fila "y" de la tabla se reemplaza por una de bloqueo: una parte depende de un supuesto externo sin verificar que otra no necesita. Se agrega la regla de dónde cortar: cada parte con criterio propio y entregable sola, o, si no hay ese corte, entregas incrementales.

## [1.0.0] - 2026-10-18

### Cambiado

- README: secciones "Por qué" (el problema que resuelve) y "Cuándo usarlo" (qué tareas no necesitan spec y cuánto revisar). Parche.

## [1.0.0] - 2026-10-18

### Agregado

- `spec`: triaje del pedido, preguntas de aclaración, control de tamaño y escritura sección por sección. Incluye `template.md` y `scripts/specs-index.mjs`.
- `spec-impl`: implementación en modo normal o `--auto` y cierre con criterios, memoria, desviaciones y estado.
- `spec-areas`: adopción y revisión del vocabulario de áreas.
- `spec-retro`: retrospectiva de desviaciones con umbral de 2 specs.
