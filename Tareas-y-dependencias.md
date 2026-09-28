# Tareas y dependencias: qué es `tasks.json`

`tasks.json` es **el tablero del proyecto metido en un archivo**. Piensa en un Trello con 21 tarjetas: cada tarjeta dice qué hay que hacer, de qué otras tarjetas depende, cómo se comprueba que quedó bien y en qué columna está (pendiente, en curso o terminada).

La diferencia con un Trello es que este tablero lo puede leer una máquina. El comando `/architect-next` abre el archivo, mira qué tareas ya están terminadas y te dice cuáles puedes empezar. Y como vive en el repo, cuando alguien termina una tarea y su Pull Request entra a `main`, los otros dos lo ven con un `git pull`.

## Una tarjeta por dentro

Esta es una tarea real del archivo (la primera de Mateo):

```json
{
  "id": "E3-T1",
  "title": "Fijar el SLO y escribir los guiones de k6",
  "epic": "03-persistencia-asistente-e-interfaz",
  "dependencies": [],
  "priority": "p0",
  "acceptance": [
    "WHEN `k6 inspect` parses `perf/scripts/baseline.js` and `perf/scripts/carga.js` THE SYSTEM SHALL exit 0 for both.",
    "…"
  ],
  "verify": [
    "sh scripts/contiene.sh perf/README.md 'p(95)<500' 'rate<0.01' '30 req/s' 'Escenario' 'Captura de voz'",
    "k6 inspect perf/scripts/baseline.js",
    "k6 inspect perf/scripts/carga.js"
  ],
  "checkpoint": "step-03-slo-y-k6",
  "files": ["perf/README.md", "perf/scripts/baseline.js", "perf/scripts/carga.js", "perf/resultados/.gitkeep"],
  "status": "pending"
}
```

| Campo | Qué significa en palabras simples |
|---|---|
| `id` | El nombre corto de la tarea. `E3-T1` = épica 3 (Mateo), tarea 1. Va al inicio de cada commit: `E3-T1: …` |
| `title` | Qué se hace, en una línea |
| `epic` | A qué manual pertenece, o sea, de quién es. Ahí está el detalle completo de la tarea |
| `dependencies` | Qué tareas tienen que estar **terminadas** antes de empezar esta. Vacío = se puede empezar ya |
| `priority` | Solo sirve para decidir qué recortar si nos falta tiempo. **No** cambia el orden |
| `acceptance` | Los criterios de "terminado", escritos como *CUANDO pasa X, EL SISTEMA DEBE hacer Y*. Cada uno se puede comprobar con un comando |
| `verify` | Los comandos que comprueban esos criterios. Todos deben terminar sin error |
| `checkpoint` | El nombre de la etiqueta de Git que se pone al terminar (`git tag step-03-slo-y-k6`). Sirve para volver a este punto si algo se daña después |
| `files` | Los archivos que la tarea crea o modifica. Si tocas otros, algo va mal |
| `status` | La columna del tablero: `pending`, `in_progress` o `done` |

## La columna: `status`

`status` es **el único campo que cambia**. Todo lo demás es el plan y no se edita.

```
pending ──(--start)──► in_progress ──(--done, si todo pasa)──► done
```

| Estado | Qué significa | Quién lo cambia |
|---|---|---|
| `pending` | Nadie la ha empezado | Así vienen todas |
| `in_progress` | Alguien la está haciendo ahora | `/architect-next … --start E3-T1` |
| `done` | Terminada: **todos** sus comandos de `verify` pasaron | `/architect-next … --done E3-T1`, que corre los `verify` y solo marca `done` si todos salen bien |

`in_progress` también sirve para recuperar trabajo: si se cierra la sesión a mitad de una tarea, `/architect-next` ve que quedó en curso y la retoma en vez de darte otra.

## Cuándo se puede empezar una tarea

Una tarea está **lista** cuando está en `pending` **y todas sus dependencias están en `done` en `main`**. Ejemplos:

- `E3-T1` no depende de nada: Mateo la puede empezar hoy.
- `E1-T2` depende de `E1-T1`: Santi la empieza cuando `E1-T1` esté terminada.
- `E3-T3` (la base H2 de Mateo) depende de `E1-T3` y `E1-T4`, que son de Santi. Mateo espera a que el Pull Request de Santi entre a `main`, hace `git pull` y ahí `/architect-next` se la muestra como lista.

Por eso el orden importa aunque cada quien tenga su épica: las dependencias cruzan de una persona a otra. El mapa completo está en [Reparto del equipo](Reparto-del-equipo).

## Los comandos para leerlo

No hace falta abrir el JSON a mano:

| Comando | Qué hace |
|---|---|
| `/architect-next blueprints/pet-finder-corte-2 --list` | Muestra las 21 tareas con su estado y qué bloquea a cada una |
| `/architect-next blueprints/pet-finder-corte-2 --task E3-T3` | Muestra una tarea completa aunque todavía esté bloqueada (para leerla antes) |
| `/architect-next blueprints/pet-finder-corte-2 --start E3-T1` | La pone en `in_progress` y te muestra qué hacer |
| `/architect-next blueprints/pet-finder-corte-2 --done E3-T1` | Corre todos sus `verify`; si pasan, la pone en `done` |

**Siempre con tu id.** Sin `--start <id>`, `/architect-next` entrega la primera tarea lista de **cualquier** épica, y podría darte la de otra persona.

## Reglas para no pisarnos

1. **Solo cambias el `status` de tus tareas**, y solo con `--start` y `--done`. Nunca edites otra parte del archivo.
2. **El cambio a `done` va en el mismo commit de la tarea.** Así, cuando tu Pull Request entra a `main`, los demás ven la tarea terminada y lo que se desbloqueó.
3. **Una tarea en curso a la vez por persona.** Si quedan dos en `in_progress`, `/architect-next` se niega a elegir.
4. Como cada tarea es un bloque distinto del archivo, Git mezcla sin conflicto los cambios de dos personas. Si alguna vez hay conflicto en `tasks.json`, se conservan los dos `status`: cada uno es de una tarea distinta.

## Relación con las otras piezas

| Dónde | Qué hay de la misma tarea |
|---|---|
| `tasks.json` | El resumen para la máquina: dependencias, criterios, comandos, estado |
| `epics/*.md` | El detalle para construirla: dirección, archivos, código literal (si aplica), criterios y comandos, igual que en el JSON |
| `blueprint.md` §9 | La vista de conjunto: los 21 pasos en orden, con dueño y dependencias |

Las tres dicen lo mismo con distinto nivel de detalle; si alguna vez no coinciden, manda la épica y hay que avisar al equipo.
