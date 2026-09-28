# Rúbrica y presentación

Todo lo que construimos tiene que sumar puntos en alguna fila de la rúbrica del Corte 2. Esta página junta la rúbrica, lo que la cumple y la presentación.

## De dónde sale cada punto

| Categoría | Puntos | Qué pide | Qué lo cumple | Quién |
|---|---|---|---|---|
| Respuesta a los retos | 15 | Cada reto con atributo de calidad, decisión señalable en el repo, prueba y resultado; declarar lo que no se logró | Tabla de trazabilidad del README (E1-T6) con filas de voz y menú interactivo | Santi, con datos de los tres |
| Estilo arquitectónico | 15 | Comparar ≥ 2 estilos con criterios derivados de los retos; ADR con trade-offs | ADR-001: capas, MVC, hexagonal y microservicios (E1-T6) | Santi |
| Modelado y coherencia | 10 | Diagramas de contexto y contenedores/componentes que coinciden con el código; sin dependencias que violen el estilo | C4 en `docs/diagramas/c4.md` (E1-T6) y las 5 reglas de ArchUnit (E1-T2) | Santi |
| Pruebas unitarias | 15 | Lógica aislada, AAA, clases de equivalencia, valores límite, dobles, cobertura del dominio | Pruebas de dominio (E1-T3, E1-T4), voz (E1-T5), Mockito (E2-T2), asistente (E3-T4), JaCoCo | Santi, Antonio, Mateo |
| Pruebas de integración | 15 | Fronteras reales del estilo con infraestructura embebida y al menos un flujo de caja negra | H2 (E3-T3, E3-T5), API con `@WebMvcTest` (E2-T4), sistema por HTTP (E2-T5) | Mateo, Antonio |
| Pruebas de carga | 10 | SLO antes de ejecutar, escenario ligado a un reto, dos tipos de prueba, p95, throughput, errores y cuello de botella | SLO el jueves (E3-T1), baseline y carga con k6 (E3-T9) | Mateo |
| Documentación y repositorio | 10 | README y wiki organizados, documento de arquitectura completo, instrucciones reproducibles | README, esta wiki, `docs/arquitectura.md`, `docs/pruebas.md`, `perf/README.md` | los tres |
| Presentación (compañeros) | 10 | Claridad, justificación, demo en vivo con pruebas, material y participación | Ver abajo | los tres |
| Bono UI | +5 | Selenium en ≥ 2 flujos, Page Object Model, esperas explícitas | E2-T6 | Antonio |
| Bono UX | +5 | ≥ 3 usuarios, SUS o Nielsen, métricas, hallazgos y una mejora aplicada y verificada | Carpeta `ux/`, sábado 26 | Santi coordina |

**Ojo con dos reglas del enunciado:**

- **Si el sistema no se puede ejecutar con el README, las pruebas y la demo quedan como máximo en nivel Básico.** Por eso Antonio clona el repo desde cero en Windows el domingo y sigue solo el README.
- **Solo se permite funcionalidad nueva si un reto la exige**, y debe quedar indicada en la tabla de trazabilidad. El mapa con coordenadas se justifica por el menú interactivo y el asistente con tarjeta viva por la captura de voz; los dos llevan la nota *Funcionalidad agregada porque el reto la exige*. El diseño, la PWA y el despliegue no son funcionalidad de negocio: son la forma de entregar la misma app.

## Lo que usamos y por qué

| Pieza | ¿Hace falta? | Por qué |
|---|---|---|
| Spring Boot, H2, ArchUnit, JaCoCo, Mockito | Sí | Sostienen las categorías de estilo, modelado y pruebas |
| k6 | Sí, solo Mateo | Pruebas de carga (10 puntos) |
| Selenium | Sí, solo quien corra `-Pui` | Bono de UI (+5) |
| Claude (API) | Sí, con respaldo regex | El extractor de Claude y el de regex son dos adaptadores del mismo puerto: es la prueba de modificabilidad que pide la rúbrica. Sin clave, la app funciona igual |
| Docker | Solo Mateo, solo en el paso E3-T8 | Render no corre Java directamente: despliega la imagen del `Dockerfile`. Santi y Antonio no lo instalan. En el Corte 3 (CI/CD) se reutiliza |
| Laya | **No** | Se probó y falló (60 % de intención frente al 85 % acordado). No hay código ni archivos de Laya en el repo; solo aparece en el ADR-002 como opción descartada, porque la rúbrica pide "opciones consideradas" |

## La presentación (10 minutos)

El enunciado fija el orden. Cada parte sale de un documento del repo y la presentan personas distintas, porque los compañeros califican la participación del equipo.

| Parte | Qué se muestra | De dónde sale | Quién | Tiempo |
|---|---|---|---|---|
| 1. Descripción del sistema y retos | El problema, lo que había en el Corte 1 y los dos retos | `docs/arquitectura.md` §1–2 | Santi | 1 min |
| 2. Estilos y justificación | La matriz de estilos contra los retos, qué ganamos y qué sacrificamos | ADR-001 | Santi | 1,5 min |
| 3. Arquitectura evolucionada | Corte 1 frente a C4 del Corte 2: los mismos casos de uso con cuatro entradas y dos salidas intercambiables | `docs/diagramas/c4.md` | Antonio | 1,5 min |
| 4. Tabla de trazabilidad | Reto → atributo → decisión → dónde → prueba → resultado, con números | README | Antonio | 1,5 min |
| 5. Demo en vivo | Pérdida por voz en el celular con la tarjeta viva, que aparece en el mapa del computador; un avistamiento; `./mvnw test` en vivo y una regla de ArchUnit que se pone roja al romper el estilo | la app en el Mac con túnel de Cloudflare (plan B: `localhost` sin red) | Mateo, con Antonio en la terminal | 3 min |
| 6. Carga y conclusiones | SLO, baseline frente a carga, p95, req/s, errores, el cuello de botella y qué haría la arquitectura; límites y Corte 3 | `perf/README.md`, `docs/arquitectura.md` §7 | Mateo | 1,5 min |

Consejos que salen directamente de la hoja de coevaluación:

- **La demo tiene que ser en vivo.** Una demo hecha solo con capturas vale 1 de 5. La grabación de pantalla es plan B por si falla la red, nunca el plan A.
- `./mvnw -q clean verify` se lanza en una terminal al empezar la parte 1, para que sus resultados estén listos en la parte 5. En vivo solo se corre `./mvnw test`, que es rápido.
- Para la regla de ArchUnit en rojo, dejar lista una rama `demo/violacion` con una importación prohibida en `domain/`; en vivo basta `git switch demo/violacion` y `./mvnw -q test -Dtest=ReglasArquitecturaTest`.
- **Todos deben poder responder sobre cualquier parte.** En el ensayo del domingo, cada uno responde preguntas sobre la épica de otro.
- Si se usa un video animado de apertura, que dure menos de 30 segundos: el tiempo es de 10 minutos y lo que más puntos da es la demo.

## Calendario de cierre

| Día | Qué |
|---|---|
| Sábado 26 | Evaluación UX con 3 personas (Santi), prueba real del asistente y Render (Mateo) |
| Domingo 27 | Instalación desde cero en Windows (Antonio), diapositivas (Santi con los tres), guion de demo y grabación de respaldo (Mateo), ensayo cronometrado con preguntas cruzadas (los tres) |
| Lunes 28 | Presentación y coevaluaciones (quien no las entrega pierde los 10 puntos de presentación) |
