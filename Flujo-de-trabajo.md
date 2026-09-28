# Flujo de trabajo

Lo mismo para cada tarea, en macOS o en Git Bash de Windows. El ejemplo usa `E3-T1`; cambia el id por el de tu tarea.

## 1. Traer lo último y abrir una rama

```bash
git switch main
```

```bash
git pull
```

```bash
git switch -c tarea/E3-T1
```

Una rama por tarea. El trabajo de los demás te desbloquea cuando entra a `main`, así que siempre se parte de `main` actualizado.

## 2. Tomar la tarea

En Claude Code, desde la raíz del repo:

```
/architect-next blueprints/pet-finder-corte-2 --start E3-T1
```

Te muestra la tarea con su épica, sus criterios y sus comandos de verificación, y la marca `in_progress`. **Siempre con tu id**: sin él, el comando puede darte una tarea de otra persona.

## 3. Construir

Claude sigue la épica, `CLAUDE.md` y las reglas de `.claude/rules/`. Si la tarea trae **contenido literal**, se copia tal cual: ese código ya se compiló y probó. Revisa lo que va cambiando; tú eres el autor.

Si algo del plan no cuadra (un nombre, un contrato), **no lo inventes**: avisa en el grupo antes de cambiarlo, porque los otros dos programan contra esos contratos.

## 4. Verificar y marcar terminada

```
/architect-next blueprints/pet-finder-corte-2 --done E3-T1
```

Corre todos los comandos de `verify` en orden. Si todos pasan, marca la tarea `done` en `tasks.json`. Si uno falla, no cambia nada: se arregla el código (nunca el comando) y se vuelve a correr.

## 5. Commit, etiqueta y push (lo haces tú)

El agente se detiene aquí; estos comandos los corre la persona responsable. Copia el mensaje y la etiqueta del bloque **Checkpoint** de tu tarea en la épica:

```bash
git add -A
```

```bash
git commit -m "E3-T1: Fijar el SLO y escribir los guiones de k6"
```

```bash
git tag step-03-slo-y-k6
```

```bash
git push -u origin tarea/E3-T1
```

```bash
git push origin step-03-slo-y-k6
```

## 6. Pull Request

Abre el Pull Request de `tarea/E3-T1` hacia `main` en GitHub. Otro integrante lo revisa y se integra con **merge commit**, nunca con *squash*: con *squash* la etiqueta queda apuntando a un commit que no está en `main`.

Cuando entra a `main`, avisa en el grupo: puede haber desbloqueado una tarea de alguien más.

## Si algo sale mal

| Situación | Qué hacer |
|---|---|
| Un `verify` falla y no sabes por qué | Lee la salida completa del comando; casi siempre dice el archivo y la línea. Si no, pregunta en el grupo |
| Rompiste algo y quieres volver al paso anterior | Vuelve a la etiqueta de tu tarea anterior con `git reset --hard step-NN-nombre` (lo corres tú, no el agente) |
| La tarea quedó en `in_progress` y cerraste la sesión | Corre `/architect-next blueprints/pet-finder-corte-2` sin más: detecta la tarea a medias y la retoma |
| Hay conflicto en `tasks.json` al actualizar | Conserva los dos cambios: cada `status` es de una tarea distinta |
| Te toca una tarea bloqueada | Léela con `--task <id>` y revisa Pull Requests mientras tanto |

## Evidencias para la rúbrica

Al terminar pruebas de sistema, carga o documentación, pídele a Claude las evidencias: la skill `evidencias-de-pruebas` guarda los reportes en `docs/evidencias/` con el nombre `AAAA-MM-DD_persona_que-muestra`.
