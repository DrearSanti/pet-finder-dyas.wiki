# Pet Finder — wiki del equipo

Pet Finder conecta a quien perdió una mascota con quien la vio o la encontró. Esta wiki es para nosotros tres (Santi, Antonio y Mateo): explica cómo está organizado el Corte 2 y cómo trabajamos día a día. La documentación que se entrega al profesor vive en el [README](https://github.com/DrearSanti/pet-finder-dyas#readme) y en `docs/`.

## Corte 2 en una frase

Convertimos el módulo de consola del Corte 1 en una aplicación web con **arquitectura hexagonal** sobre Spring Boot, que cumple los dos retos del corte (**menú interactivo** y **captura de voz**) y suma un asistente con tarjeta viva, mapa, PWA para celular y despliegue en Render.

## Fechas

| Fecha | Qué |
|---|---|
| Jueves 24 sep | Arrancamos los tres en paralelo |
| Domingo 27 sep | App funcional y ensayo de la exposición |
| Lunes 28 sep | Demo |
| Domingo 4 oct | Repositorio final |

## Páginas

| Página | Qué encuentras |
|---|---|
| [Puesta a punto](Puesta-a-punto) | Qué instalar en macOS y Windows y cómo dejar lista la máquina |
| [Blueprint](Blueprint) | Qué es el plan de construcción y qué hay en cada archivo |
| [Tareas y dependencias](Tareas-y-dependencias) | Qué es `tasks.json`, cómo se lee y cómo cambia |
| [Reparto del equipo](Reparto-del-equipo) | Quién hace qué y en qué orden |
| [Flujo de trabajo](Flujo-de-trabajo) | El paso a paso de cada tarea, de `git pull` al Pull Request |
| [Rúbrica y presentación](Rubrica-y-presentacion) | De dónde sale cada punto, qué usamos y por qué, y el plan de la presentación |

## Las tres reglas que no se rompen

1. **Cada quien hace sus commits y sus push.** La autoría individual se evalúa en el historial de Git; el agente prepara el cambio y se detiene.
2. **Una tarea solo está terminada si todos sus comandos de verificación salen bien.** Nunca se edita un comando de verificación para que pase.
3. **La clave de Anthropic nunca se sube.** Vive en `.env`, que Git ignora.
