# Puesta a punto

Todo el proyecto corre igual en macOS y en Windows. En Windows se trabaja en **Git Bash**, que viene con Git para Windows y trae `sh` y `perl`, que usan los scripts de verificación.

## 1. Qué instalar

| Herramienta | Quién | Cómo comprobarlo |
|---|---|---|
| JDK 17 (Temurin recomendado) | Los tres | `java -version` debe decir `17` |
| Git (en Windows, Git para Windows) | Los tres | `git --version` |
| Claude Code | Los tres | `claude --version` |
| Chrome o Edge | Los tres (la voz solo funciona ahí) | — |
| k6 | Mateo | `k6 version` |
| Docker Desktop | Mateo | `docker info` |

**No instales Maven.** El proyecto trae el Maven Wrapper (`mvnw` en macOS y Git Bash, `mvnw.cmd` en PowerShell), que descarga Maven 3.9.16 la primera vez.

Si tienes varios JDK, apunta `JAVA_HOME` al 17:

macOS (zsh):
```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
```

Windows (PowerShell):
```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-17"
```

(Ajusta la ruta a donde quedó instalado. Para que sea permanente en Windows: *Configuración → Sistema → Variables de entorno*.)

## 2. Traer el repositorio

```bash
git clone https://github.com/DrearSanti/pet-finder-dyas.git
```

Si ya lo tienes:

```bash
git pull
```

Comprueba que el wrapper ve el JDK correcto:

```bash
./mvnw -v
```

Debe aparecer `Java version: 17`. En PowerShell el mismo comando es `.\mvnw.cmd -v`.

## 3. Instalar el plugin del plan

El comando `/architect-next`, que entrega las tareas, viene en el plugin *the-architect*:

```bash
claude plugin marketplace add Hainrixz/the-architect
```

```bash
claude plugin install the-architect@soyenriquerocha
```

## 4. Variables de entorno (opcional)

La app funciona sin ninguna variable: el asistente usa reglas (regex) si no hay clave de Claude. Si quieres probar el asistente con Claude, copia la plantilla:

```bash
cp .env.example .env
```

y pon la clave en `ANTHROPIC_API_KEY` dentro de `.env`. Spring lee ese archivo solo. `.env` está en `.gitignore`: **nunca se sube**.

| Variable | Para qué | Valor por defecto |
|---|---|---|
| `ANTHROPIC_API_KEY` | Clave del asistente | vacía (usa regex) |
| `PETFINDER_IA_MODELO` | Modelo de Claude | `claude-sonnet-5` |
| `PETFINDER_IA_TOPE_DIARIO` | Llamadas máximas a Claude por día | `200` |
| `PORT` | Puerto de la app | `8080` |

Si prefieres no usar `.env`, en macOS (zsh):
```bash
export ANTHROPIC_API_KEY=tu-clave
```
Y en Windows (PowerShell):
```powershell
$env:ANTHROPIC_API_KEY = "tu-clave"
```

Las pruebas automáticas **nunca** llaman a Claude, así que no necesitan clave.

## 5. Comprobar que todo funciona

```bash
./mvnw -q clean verify
```

Si sale sin errores, la máquina está lista. Otros comandos útiles:

| Para qué | Comando |
|---|---|
| Levantar la app | `./mvnw spring-boot:run` y abrir http://localhost:8080 |
| Demo de consola del Corte 1 | `./mvnw -q compile exec:java` |
| Solo pruebas unitarias | `./mvnw -q test` |
| Consola de la base H2 | http://localhost:8080/h2-console · JDBC `jdbc:h2:mem:petfinder` · usuario `sa`, sin clave |
