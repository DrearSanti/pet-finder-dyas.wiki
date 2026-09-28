# Blueprint: el plan de construcción

El blueprint es **el plano de construcción de la app, no la app**. Describe con tanto detalle qué hay que construir que el Claude Code de cada uno puede avanzar paso a paso sabiendo qué archivos crear y cómo comprobar que quedaron bien. Vive en el repo, en `blueprints/pet-finder-corte-2/`, porque los tres lo necesitamos sincronizado y porque sus comandos de verificación corren contra el código del repo.

> El blueprint es para el equipo, no es lo que se entrega al profesor. Los documentos de la rúbrica (ADR, diagramas C4, `docs/arquitectura.md`, tabla de trazabilidad del README) los produce la tarea E1-T6, al final.

## Las cuatro piezas

```
blueprints/pet-finder-corte-2/
├── blueprint.md      el documento maestro: el porqué y el todo
├── tasks.json        la lista de tareas que lee la máquina: qué y en qué orden
├── epics/            un manual por persona: el cómo, en detalle
│   ├── 01-nucleo-hexagonal.md                   (Santi, 6 tareas)
│   ├── 02-adaptador-web-y-pruebas.md            (Antonio, 6 tareas)
│   └── 03-persistencia-asistente-e-interfaz.md  (Mateo, 9 tareas)
└── workspace/        archivos que se copiaron UNA vez a la raíz del repo
```

| Pieza | Para quién | Qué responde |
|---|---|---|
| `blueprint.md` | Los tres, cuando hay dudas de diseño | ¿Qué construimos, con qué y por qué? |
| `tasks.json` | El comando `/architect-next` | ¿Qué tarea sigue y cuál está bloqueada? Ver [Tareas y dependencias](Tareas-y-dependencias) |
| `epics/*.md` | El Claude de cada uno mientras construye | ¿Qué archivos toco, qué escribo y cómo sé que quedó bien? |
| `workspace/` | Los agentes, siempre | ¿Cuáles son las reglas del repo y con qué comandos se prueba? |

## 1. `blueprint.md`: el documento maestro

Tiene 20 secciones fijas. Los títulos están en inglés porque las herramientas del plugin los buscan por número; el contenido está en español.

| Secciones | De qué tratan |
|---|---|
| §1 Visión y no-objetivos | Cómo está el repo hoy (Corte 1), cómo queda al final y lo que **no** vamos a hacer (login, fotos, PostgreSQL…). Esa lista es la cerca que evita meternos en cosas que no tocan |
| §2 Stack | Java 17, Spring Boot 4.1.1, H2, Leaflet, Claude Sonnet 5, Docker |
| §3 Estructura de carpetas | El árbol de paquetes hexagonal y qué puede importar a qué (lo vigila ArchUnit) |
| §4 Modelo de datos | Entidades, tablas H2 y los 4 casos de ejemplo |
| §5 API | Cada ruta REST, sus códigos (400, 404, 409, 422) y el JSON exacto |
| §6–7 Frontend y diseño | Pantallas, ganchos `data-prueba` para las pruebas de interfaz, colores y contraste |
| §8 Autenticación | "No aplica": no hay cuentas en esta versión |
| **§9 Orden de construcción** | **La más importante**: los 21 pasos en orden, quién hace cada uno y de qué depende |
| §9.1 Paridad y corte | Cómo se asegura que lo del Corte 1 siga funcionando al pasar a Spring Boot y H2 |
| §10 Entorno | Qué instalar, variables de entorno y el Bootstrap (la copia inicial del `workspace/`) |
| §11 Dependencias | Cada librería con su versión, dónde se verificó y en qué paso entra |
| §12 Despliegue | Render gratis, ping para que no se duerma y túnel de Cloudflare para la demo |
| §13 Pruebas | Unitarias, ArchUnit, integración, sistema, interfaz y carga: dónde vive cada una y cómo se corre |
| §14–16 Seguridad, accesibilidad y costos | La clave nunca se sube, WCAG AA, tope de 10 USD en Claude |
| §17 El modelo de IA | Qué hace Claude, el esquema JSON que devuelve y qué pasa si falla (cae a regex) |
| §18–19 Skills y workspace | Qué herramientas usa cada agente y cada archivo de configuración |
| §20 Cierre | Los comandos que deben pasar para decir "terminamos", los riesgos, las 12 decisiones con su porqué y qué sigue |

## 2. `tasks.json`: el tablero

Las mismas 21 tareas en un formato que la máquina puede leer, con sus dependencias y su estado. Tiene su propia página: [Tareas y dependencias](Tareas-y-dependencias).

## 3. `epics/`: el manual de cada uno

Cada épica es **autocontenida**: el Claude de cada uno no necesita leer nada más para hacer su parte. Por eso repite información a propósito.

**Arriba**: una tabla con el responsable, de qué otras épicas depende y qué desbloquea.

**Después, el contexto compartido** (igual en las tres épicas):
- el stack y los comandos;
- las convenciones (todo en español, sin anotaciones de Spring en el dominio, pruebas con `// Arrange`, `// Act`, `// Assert`);
- los **contratos de los puertos**: las interfaces Java exactas que todos usamos;
- los **contratos de la API**: el JSON exacto que manda y recibe cada ruta;
- los ganchos `data-prueba` de la interfaz.

Ese contexto compartido es lo que permite trabajar en paralelo: Antonio puede escribir el `api.js` antes de que existan los controladores, porque el JSON ya está acordado.

**Luego, las tareas.** Cada una tiene:

| Parte | Qué es |
|---|---|
| Dirección | Qué hacer y por qué, en un párrafo |
| **Files** | Los archivos que toca (máximo unos 5) |
| **Contenido literal** | En 7 tareas del camino crítico (E1-T1, E2-T1, E1-T2, E1-T3, E1-T4, E3-T3, E3-T5) viene el código completo, ya compilado y probado: se copia tal cual. Las demás traen instrucciones precisas |
| **Acceptance** | Criterios que se comprueban con un comando, nunca "se ve bien" |
| **Verify** | Los comandos que deben terminar sin error |
| **Checkpoint** | El `git commit` y el `git tag` que hace **la persona**, nunca el agente |

**Al final**: los criterios de toda la épica y los errores típicos (por ejemplo, qué hacer si el `git mv` de E1-T2 se corta a la mitad).

## 4. `workspace/`: las reglas del repo

Se copió una sola vez a la raíz del repositorio. Desde ahí lo usan los tres:

| Archivo | Para qué |
|---|---|
| `CLAUDE.md` | Lo primero que lee el Claude de cada uno: comandos, capas, quién tiene qué épica y reglas innegociables |
| `AGENTS.md` | Versión corta para otras herramientas |
| `.claude/settings.json` | Deja correr las verificaciones sin preguntar y **bloquea** `git commit`, `git push` y la lectura de `.env` |
| `.claude/rules/*.md` | Reglas por zona que se activan solas según el archivo que se edite: núcleo, web, persistencia, IA, interfaz y pruebas |
| `.claude/skills/` | Dos procedimientos: sumar una entrada nueva sin tocar el núcleo, y guardar evidencias de pruebas para la rúbrica |
| `mvnw`, `mvnw.cmd`, `.mvn/` | Maven sin instalarlo, igual en macOS y Windows |
| `scripts/*.sh` | Las verificaciones: `humo.sh` arranca la app y revisa que responda, `contiene.sh` revisa textos en archivos, `verificar-tokens.sh` revisa los colores, `humo-docker.sh` prueba el contenedor |
| `.gitignore`, `.gitattributes`, `.env.example` | Que la clave nunca se suba y que los saltos de línea no se dañen entre macOS y Windows |
| `static/img/icono-*.png` | Los íconos de la PWA |

## ¿Por qué el plan está dentro del repo?

- Es la única forma de que los tres tengamos la misma versión, siempre al día con `git pull`.
- El estado de cada tarea (`tasks.json`) se comparte a través de Git: cuando alguien termina una tarea y su Pull Request entra a `main`, los demás ven qué se desbloqueó.
- Los comandos de verificación, `CLAUDE.md` y `/architect-next` buscan el plan en `blueprints/pet-finder-corte-2/`.

Cuando el corte esté cerrado se puede decidir si la carpeta se queda como evidencia del proceso de diseño o se retira con un commit.
