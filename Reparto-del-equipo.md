# Reparto del equipo

21 tareas en 3 épicas, una por persona. Cada tarea es algo que se hace de una sentada y termina con su propio commit y su etiqueta.

| Épica | Responsable | Tareas | Qué entrega |
|---|---|---|---|
| [01 Núcleo hexagonal, dominio y voz](https://github.com/DrearSanti/pet-finder-dyas/blob/main/blueprints/pet-finder-corte-2/epics/01-nucleo-hexagonal.md) | Santi | 6 | Migración a Spring Boot, puertos, ArchUnit, dominio con coordenadas y borrador, intérprete de voz, ADR y diagramas C4 |
| [02 Adaptador web y pruebas](https://github.com/DrearSanti/pet-finder-dyas/blob/main/blueprints/pet-finder-corte-2/epics/02-adaptador-web-y-pruebas.md) | Antonio | 6 | Cliente JS con captura de voz, API REST, pruebas con Mockito, de sistema y de interfaz |
| [03 Persistencia, asistente e interfaz](https://github.com/DrearSanti/pet-finder-dyas/blob/main/blueprints/pet-finder-corte-2/epics/03-persistencia-asistente-e-interfaz.md) | Mateo | 9 | H2, asistente con tarjeta viva, interfaz con mapa, PWA, Docker y carga con k6 |

## Las 21 tareas en orden

El número es el orden del plan (§9 del blueprint). "Espera a" son las tareas que deben estar en `done` en `main` antes de empezar.

| # | Tarea | Quién | Qué | Espera a |
|---|---|---|---|---|
| 1 | E1-T1 | Santi | Migrar el build a Spring Boot 4.1.1 con wrapper | — |
| 2 | E2-T1 | Antonio | Cliente de la API y captura de voz (JS) | — |
| 3 | E3-T1 | Mateo | SLO y guiones de k6 | — |
| 4 | E1-T2 | Santi | Reorganizar en hexagonal con puertos y ArchUnit | E1-T1 |
| 5 | E3-T2 | Mateo | Tokens, estilos base y esqueleto de la página | — |
| 6 | E2-T2 | Antonio | Probar los servicios con Mockito | E1-T2 |
| 7 | E1-T3 | Santi | Reconstrucción, IDs atómicos y pruebas de dominio | E1-T2 |
| 8 | E1-T4 | Santi | Coordenadas, borrador y puertos del asistente | E1-T2 |
| 9 | E1-T5 | Santi | Intérprete y servicio de comandos de voz | E1-T2 |
| 10 | E3-T3 | Mateo | Adaptador de persistencia H2 | E1-T3, E1-T4 |
| 11 | E2-T3 | Antonio | DTO web y manejador de errores | E1-T4 |
| 12 | E3-T4 | Mateo | Servicio del asistente con respaldo regex | E1-T4, E1-T5 |
| 13 | E2-T4 | Antonio | API REST de reportes, voz y asistente | E2-T3, E1-T5, E3-T4 |
| 14 | E3-T5 | Mateo | Conectar H2 a la app y datos de ejemplo | E3-T3, E1-T5 |
| 15 | E3-T6 | Mateo | Extractor con Claude y tope diario | E3-T4, E3-T5 |
| 16 | E3-T7 | Mateo | Interfaz: casos, mapa y tarjeta viva | E3-T2, E2-T1, E2-T4 |
| 17 | E2-T5 | Antonio | Pruebas de sistema y guía de pruebas | E2-T4, E3-T5 |
| 18 | E3-T8 | Mateo | PWA y Docker | E3-T7 |
| 19 | E3-T9 | Mateo | Baseline, carga y cuello de botella | E3-T1, E3-T5, E2-T4 |
| 20 | E2-T6 | Antonio | Dos flujos de interfaz con Selenium | E3-T7, E3-T6 |
| 21 | E1-T6 | Santi | ADR, diagramas C4, arquitectura y trazabilidad | E2-T5, E3-T8, E3-T9 |

## Mapa de dependencias

```mermaid
flowchart LR
  classDef santi fill:#E8F1FD,stroke:#0071E3,color:#1D1D1F
  classDef antonio fill:#EAF7EE,stroke:#248A3D,color:#1D1D1F
  classDef mateo fill:#FFF4E5,stroke:#B25000,color:#1D1D1F

  E1T1[E1-T1 Spring Boot]:::santi --> E1T2[E1-T2 Hexagonal]:::santi
  E1T2 --> E2T2[E2-T2 Mockito]:::antonio
  E1T2 --> E1T3[E1-T3 Dominio]:::santi
  E1T2 --> E1T4[E1-T4 Borrador y puertos]:::santi
  E1T2 --> E1T5[E1-T5 Voz regex]:::santi
  E1T3 --> E3T3[E3-T3 Adaptador H2]:::mateo
  E1T4 --> E3T3
  E1T4 --> E2T3[E2-T3 DTO y errores]:::antonio
  E1T4 --> E3T4[E3-T4 Asistente]:::mateo
  E1T5 --> E3T4
  E2T3 --> E2T4[E2-T4 API REST]:::antonio
  E1T5 --> E2T4
  E3T4 --> E2T4
  E3T3 --> E3T5[E3-T5 H2 integrado]:::mateo
  E1T5 --> E3T5
  E3T4 --> E3T6[E3-T6 Claude]:::mateo
  E3T5 --> E3T6
  E3T2[E3-T2 Sistema visual]:::mateo --> E3T7[E3-T7 Interfaz]:::mateo
  E2T1[E2-T1 Cliente JS y voz]:::antonio --> E3T7
  E2T4 --> E3T7
  E2T4 --> E2T5[E2-T5 Pruebas sistema]:::antonio
  E3T5 --> E2T5
  E3T7 --> E3T8[E3-T8 PWA y Docker]:::mateo
  E3T1[E3-T1 SLO y k6]:::mateo --> E3T9[E3-T9 Carga]:::mateo
  E3T5 --> E3T9
  E2T4 --> E3T9
  E3T7 --> E2T6[E2-T6 Selenium]:::antonio
  E3T6 --> E2T6
  E2T5 --> E1T6[E1-T6 Documentación]:::santi
  E3T8 --> E1T6
  E3T9 --> E1T6
```

Azul: Santi · Verde: Antonio · Naranja: Mateo.

## Qué significa para el calendario

- **Hoy, sin esperar a nadie:** Santi E1-T1, Antonio E2-T1, Mateo E3-T1 y E3-T2.
- **E1-T1 y E1-T2 de Santi son el cuello de botella:** desbloquean casi todo el Java de los tres. Conviene que entren a `main` lo antes posible, mejor hoy mismo.
- **Mitad del camino:** la API de Antonio (E2-T4) espera al asistente de Mateo (E3-T4), y la interfaz de Mateo (E3-T7) espera a la API de Antonio.
- **Al final:** la documentación de Santi (E1-T6) espera a las pruebas de sistema (E2-T5), la PWA (E3-T8) y la carga (E3-T9).

Mientras tu siguiente tarea esté bloqueada, puedes leerla con `--task <id>` para llegar preparado, o ayudar a revisar los Pull Requests de los demás.

## Después del código

Hay trabajo que no es una tarea de `tasks.json` porque depende de personas, no de comandos. Igual tiene dueño:

| Qué | Quién | Cuándo |
|---|---|---|
| Clave de Anthropic con límite de 10 USD | Santi | viernes 25 |
| Evaluación UX con 3 personas, SUS y una mejora aplicada (bono +5) | Santi | sábado 26 |
| Prueba real del asistente y despliegue en Render | Mateo | sábado 26 |
| Instalación desde cero en Windows siguiendo solo el README | Antonio | domingo 27 |
| Diapositivas de la presentación | Santi con los tres | domingo 27 |
| Guion de la demo y grabación de respaldo | Mateo | domingo 27 |
| Ensayo de 10 minutos con preguntas cruzadas | los tres | domingo 27 |

El detalle está en [Rúbrica y presentación](Rubrica-y-presentacion).
