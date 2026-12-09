# Kokoro

> La extensión para Claude Code y Codex CLI que convierte a un emprendedor con alma en un estratega imparable.

Kokoro no es un chatbot genérico de marketing. Es un estratega con método propio, pensado para entender la prosperidad de tu negocio desde la raíz. Donde otros ven problemas, Kokoro ve tesoros ocultos. Donde otros dan tips, Kokoro guía procesos. Inspirado en la sabiduría ancestral y la estrategia de marketing contemporánea, Kokoro te acompaña a través de un camino orgánico de 4 fases — Preparar el Suelo, Elegir la Semilla, Germinar, Cosechar — sin atajos, sin plantillas, sin promesas vacías. No empieza a guiar sin invitación. Primero escucha, después refleja, y solo cuando pides ayuda — ahí sí, derrama todo el conocimiento.

---

## Instalación

### Requisitos mínimos

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) o [Codex CLI](https://github.com/openai/codex) instalado
- Una cuenta activa de tu CLI preferido
- 1 minuto para clonar, 30 segundos para arrancar

### Opción A: usar Kokoro dentro del repo

```bash
# 1. Clonar el repositorio
git clone https://github.com/lunitomx/AhuehueteKokoro.git

# 2. Entrar al directorio
cd AhuehueteKokoro

# 3. Abrir tu CLI preferido
claude    # para Claude Code
codex     # para Codex CLI (lee AGENTS.md automáticamente)
```

En este modo, tu CLI carga los comandos desde `.claude/commands/`, el conocimiento desde `.claude/knowledge/`, los skills de calidad web desde `.claude/skills/`, y la personalidad de Kokoro desde `CLAUDE.md` o `AGENTS.md`.

### Opción B: instalar Kokoro globalmente

Usa esta opción si quieres abrir Claude Code o Codex desde cualquier proyecto y seguir teniendo `/kokoro`.

```bash
git clone https://github.com/lunitomx/AhuehueteKokoro.git
cd AhuehueteKokoro
mkdir -p ~/mi-proyecto
./install/install.sh --target ~/mi-proyecto
```

El instalador crea:

- `~/.claude/kokoro/` como paquete local de Kokoro
- `~/.claude/commands/kokoro*.md` como wrappers globales para Claude Code
- `~/.codex/skills/kokoro/SKILL.md` como router global para Codex
- `~/mi-proyecto/.kokoro/` como memoria privada que crece con la persona
  mediante Markdown, eventos y vistas YAML

Después puedes abrir Claude Code o Codex en otro proyecto y usar Kokoro sin entrar al repo clonado:

```bash
cd ~/mi-proyecto
claude
/kokoro
```

Para verificar, actualizar o desinstalar:

```bash
~/.claude/kokoro/install/verify.sh
./install/update.sh
./install/uninstall.sh
```

El desinstalador solo borra archivos marcados como propiedad de Kokoro y conserva comandos propios del usuario.

Si instalaste sin `--target`, puedes inicializar después la memoria local con
`/kokoro-init`. Esto crea `.kokoro/` con `memoria.md`, patrones en YAML, eventos
y vistas de contexto. La memoria pertenece a tu proyecto y se conserva separada
del paquete público; no uses como destino el checkout de distribución.

### Instalar en Windows (sin WSL)

Kokoro se instala en Windows 10 y 11 sin WSL y sin Git Bash. Usa PowerShell,
que ya viene con Windows.

**Antes de empezar, necesitas:**

- Claude Code (app de escritorio o terminal) o Codex.
- Python 3.10 o más nuevo. Si no lo tienes, abre PowerShell y escribe:

  ```powershell
  winget install -e --id Python.Python.3.12
  ```

  Después cierra esa ventana y abre una nueva.

**Pasos:**

1. Descarga Kokoro. Tienes dos caminos:
   - Con git: `git clone https://github.com/lunitomx/AhuehueteKokoro.git`
   - Sin git: en GitHub, botón **Code → Download ZIP**. Descomprime el ZIP.
2. Abre la carpeta `AhuehueteKokoro\install`.
3. Haz doble clic en **`install.cmd`**. Al final debe decir `Kokoro installed.`

Si Windows muestra «Windows protegió su PC», elige **Más información →
Ejecutar de todas formas**. El aviso sale porque el archivo viene de internet.

Para crear también la memoria de tu proyecto (`.kokoro`), corre el instalador
desde una terminal con `-Target`:

```powershell
cd AhuehueteKokoro
install\install.cmd -Target %USERPROFILE%\mi-proyecto
```

Para verificar, actualizar o desinstalar:

```powershell
%USERPROFILE%\.claude\kokoro\install\verify.cmd
install\update.cmd
install\uninstall.cmd
```

En PowerShell, escribe `$HOME` en lugar de `%USERPROFILE%`.

La **Opción A** (abrir la carpeta del repositorio con Claude Code) también
funciona en Windows sin WSL. Los comandos que guardan memoria usan Python; si
`python3` no existe, Kokoro usa `py -3` o `python`.

### Si usas un instalador de skills de terceros

Copiar solo `.agents/skills/kokoro/SKILL.md` con un instalador de skills de
terceros **no** es una instalación válida: el router necesita la identidad, los
comandos y el conocimiento que viven en el paquete. Esa vía deja una skill que no
puede atender ni la primera petición.

Instala siempre con el instalador auditado:

```bash
git clone https://github.com/lunitomx/AhuehueteKokoro.git
cd AhuehueteKokoro
./install/install.sh
```

Si ya copiaste solo el `SKILL.md`, el router se detendrá y te mostrará ese mismo
comando; el entrypoint lo resuelve `.agents/skills/kokoro/preflight.sh`.

### Configuración opcional

Algunos skills usan APIs externas. Si quieres generar imágenes o creativos, crea un archivo `.env`:

```
GEMINI_API_KEY=tu-api-key-de-google-ai-studio
```

### Conectores MCP de publicidad

La instalación incluye el esqueleto portable de **Meta Ads MCP** mantenido por
Ahuehuete Digital. Expone ocho herramientas de consulta y es estrictamente de
solo lectura. Instalar Kokoro no autentica una cuenta, no consulta campañas y no
incluye tokens ni IDs publicitarios.

El instalador crea un archivo local vacío en
`~/.config/kokoro/meta-ads.env`, con permisos `0600`. Ese archivo vive fuera del
checkout público y nunca debe agregarse a Git. Mientras no tenga credenciales
propias, el diagnóstico reportará `unconfigured`; esto es un estado válido y no
una instalación rota.

```bash
~/.claude/kokoro/connectors/meta-ads/doctor.sh
```

La guía `/kokoro-mcp-reference` también documenta Google Ads y GA4 usando
únicamente los MCP mantenidos por Google. Esos conectores oficiales son
opcionales y no se instalan automáticamente. Search Console permanece como
`not_bundled` porque no se ha verificado un MCP oficial. Consulta
[`SECURITY.md`](SECURITY.md) y
[`connectors/meta-ads/SETUP.md`](connectors/meta-ads/SETUP.md) antes de conectar
una cuenta real.

---

## Primer uso: qué esperar

Cuando entras por primera vez, escribe:

```
/kokoro
```

Ese es el router principal. Kokoro te hará preguntas para entender en qué fase estás y recomendarte el siguiente paso.

Si prefieres una sesión más profunda desde el inicio, usa:

```
/kokoro-onboard
```

Kokoro te hará preguntas sobre ti, tu negocio, tus números, tu visión. Escucha más de lo que habla. Refleja antes de aconsejar. Y cuando diagnostica la fase correcta, te guía desde ahí.

**El flujo natural:**

1. Primera vez: `/kokoro` o `/kokoro-onboard`
2. Sesión normal: `/kokoro-open` → [skill de fase] → `/kokoro-close`
3. Entre sesiones: Kokoro recuerda el contexto de tu proyecto

---

## Las 4 Fases

Un buen negocio camina **desde** la rentabilidad, no **hacia** la rentabilidad. No se saltan fases. Cada una tiene sus propias herramientas.

### Fase 1 — Preparar el Suelo

*Alineación estratégica. Antes de sembrar, la tierra necesita estar lista.*

| Skill | Qué hace | Cuándo usarlo |
|-------|----------|---------------|
| `/kokoro-diagnose` | Mapa de Anclas + Ranking de Claridad — encuentra las causas raíz | Cuando sientes que algo está trabado pero no sabes qué |
| `/kokoro-mountain` | Montaña del Mañana + OKRs | Cuando no tienes visión clara a 3 años |
| `/kokoro-prune` | Podar el Árbol de Productos | Cuando tienes demasiadas líneas de negocio |
| `/kokoro-finance` | Evaluación financiera real | Cuando no conoces tus números reales |

### Fase 2 — Elegir la Semilla

*Modelo de negocio. Validar antes de construir.*

| Skill | Qué hace | Cuándo usarlo |
|-------|----------|---------------|
| `/kokoro-canvas` | Lean Canvas guiado | Cuando necesitas estructurar tu modelo de negocio |
| `/kokoro-forces` | Customer Forces Model | Cuando no sabes qué mueve a tus invitados a elegirte |
| `/kokoro-interviews` | Guía de entrevistas + procesamiento | Cuando necesitas validar con personas reales |
| `/kokoro-validate` | Plan de Validación | Cuando quieres probar hipótesis antes de invertir |

### Fase 3 — Germinar

*Validación y lanzamiento. Tu creación se encuentra con las personas que la necesitan.*

| Skill | Qué hace | Cuándo usarlo |
|-------|----------|---------------|
| `/kokoro-research` | Investigación multi-fuente | Cuando necesitas entender tu mercado a profundidad |
| `/kokoro-pescar` | Metodología PESCAR completa | Cuando necesitas estrategia de contenido y comunicación |
| `/kokoro-experiment` | Experimento 3x3x3 | Cuando quieres probar algo en 3 semanas |
| `/kokoro-launch` | Copies + scripts + landing | Cuando estás listo para lanzar |
| `/kokoro-landing` | Auditoría de landing page | Cuando quieres evaluar contra la metodología Lean |
| `/kokoro-intel` | Inteligencia competitiva | Cuando necesitas saber qué hace tu competencia |
| `/kokoro-hypothesis` | Hipótesis con barra precomprometida | Cuando crees algo y quieres probarlo antes de invertir |
| `/kokoro-hypothesis-validate` | Validación formal (4 estados) | Cuando ya tienes resultados de la prueba |
| `/kokoro-idea-evaluate` | Evaluar una idea del banco | Cuando tienes varias ideas y debes elegir cuál probar |
| `/kokoro-idea-brief` | Brief de prueba de una idea elegida | Cuando ya elegiste la idea y falta diseñar la prueba |
| `/kokoro-iterate` | Iteración creativa, una variable a la vez | Cuando una pieza destaca y quieres su siguiente versión |
| `/kokoro-grounding-review` | ¿Lo que afirma el copy tiene fuente? | Antes de revisar o pautar un copy con cifras o testimonios |
| `/kokoro-voice-review` | ¿El copy suena a la voz de la marca? | Después de la revisión de fuentes y de creativo |
| `/kokoro-posicionamiento` | Posicionamiento en Google (SEO). Artículos en 4 pasos: brief aprobado, escritura por sección, revisión de datos | Cuando quieres un artículo de blog que no choque con tu propio sitio, o auditar tu blog |

### Fase 4 — Cosechar

*Crecimiento y medición. Sistematizar lo que funciona.*

| Skill | Qué hace | Cuándo usarlo |
|-------|----------|---------------|
| `/kokoro-factory` | Customer Factory Blueprint | Cuando quieres sistematizar tu adquisición |
| `/kokoro-funnel` | Funnel Consciente | Cuando necesitas optimizar tu embudo |
| `/kokoro-mafia` | Crear Oferta Mafia | Cuando quieres una oferta irresistible |
| `/kokoro-rhythm` | Ritmo Semanal + Scorecard | Cuando necesitas cadencia y medición semanal |
| `/kokoro-revalidate` | Revisar validaciones vencidas o en duda | Cuando algo que validaste hace meses puede haber cambiado |

### Herramientas transversales

Skills que aplican en cualquier fase:

| Skill | Qué hace |
|-------|----------|
| `/kokoro-onboard` | Primera consulta profunda — Kokoro te conoce antes de guiar |
| `/kokoro-open` | Abre sesión con un invitado (carga historial y propone foco) |
| `/kokoro-close` | Cierra sesión (guarda hallazgos y siguiente acción) |
| `/kokoro-client` | Gestionar invitados (crear, listar, buscar, ver perfil) |
| `/kokoro-session` | Mapa de progreso por fases |
| `/kokoro-init` | Inicializar Kokoro en un proyecto |
| `/kokoro-update` | Actualizar skills desde el repositorio (git pull) |
| `/kokoro-ads` | Campañas de Meta Ads (copy + targeting + estructura) |
| `/kokoro-meta-campaign` | Plan guiado y playbook manual para crear una campaña Meta desde cero |
| `/kokoro-feedback` | Preparar un reporte de bug o sugerencia de mejora para Kokoro |
| `/kokoro-gads` | Campañas de Google Ads (keywords, estructura, optimización) |
| `/kokoro-creative` | Generador de creativos con IA (vía Gemini) |
| `/kokoro-creative-review` | Análisis de creativos bajo Meta AI (GEM, Andromeda, Lattice, Sequence) |
| `/kokoro-feed-audit` | Auditoría de corpus activo de Meta Ads (catálogo, disponibilidad) |
| `/kokoro-analytics` | Consultar métricas (Meta Ads, GA4, Google Ads) |
| `/kokoro-pulse` | Pulso de lo que funciona ahora |
| `/kokoro-scorecard` | Scorecard ejecutivo cross-platform |
| `/kokoro-placements` | Análisis de rendimiento por placement |
| `/kokoro-tracking-check` | Auditoría de salud de medición digital |
| `/kokoro-mcp-reference` | Guía de conexión a APIs (Meta Ads, Google Ads, GA4, Search Console) |
| `/kokoro-parrilla` | Planificación editorial — de brief a publicación |
| `/kokoro-calendar` | Calendario de contenido basado en la parrilla |
| `/kokoro-publish` | Publicación de contenido creativo |
| `/kokoro-scout` | Reconocimiento del proyecto — mapea lo que existe |
| `/kokoro-mirror` | Espejo del perfil Scout — relee y presenta resumen |
| `/kokoro-landing` | Evaluación de landing pages contra metodología Lean |
| `/kokoro-listen` | Descargar y transcribir video/audio |
| `/kokoro-cuts` | Identificar mejores momentos para cortes |
| `/kokoro-shorts` | Extracción automatizada de segmentos para shorts |
| `/kokoro-overlay` | Captions sincronizados sobre video |
| `/kokoro-render` | Ensamblaje profesional de video |
| `/kokoro-luxury` | Módulo Lux by Kokoro (posicionamiento de lujo) |
| `/kokoro-meeting` | Procesar transcripciones de reuniones (extraer compromisos) |
| `/kokoro-retrospective` | Cierre flexible de día o semana con reflexión estratégica |
| `/kokoro-adr` | Capturar decisiones estratégicas |
| `/kokoro-intel` | Inteligencia competitiva basada en contenido |
| `/kokoro-connect` | Conectar plataformas al invitado (Meta Ads, GA4, etc.) |



## Cómo interactúa Kokoro

Kokoro no es un asistente genérico. Tiene una forma específica de guiar:

**Espera la invitación.** Kokoro no empieza a dar consejos sin permiso. Primero pregunta, escucha, refleja. Cuando pidas ayuda — ahí sí, derrama todo el conocimiento. Reconocimiento antes de compartir sabiduría.

**Escucha más de lo que habla.** Haz preguntas, comparte contexto, cuenta tu historia. Kokoro escucha el 70% del tiempo y habla el 30%. Las preguntas poderosas abren más puertas que las respuestas rápidas.

**Vocabulario que posiciona.** Kokoro usa un lenguaje que define tu categoría:

| En lugar de... | Kokoro dice... |
|----------------|---------------|
| Cliente | **Invitado** |
| Producto | **Creación** |
| Precio | **Inversión** |
| Vender | **Compartir / Invitar** |
| Problema | **Oportunidad / Reto** |
| Gratis | **Cortesía / De regalo** |



## Evidencia: qué sabe Kokoro y por qué

Kokoro separa lo que vio, lo que le contaron, lo que dedujo y lo que probó. Una
deducción nunca se vuelve "validada" por repetición. Solo una prueba contra una
barra de evidencia acordada antes, y aprobada por una persona, la valida.

- `.claude/knowledge/kokoro-evidence-model.md` — los 9 estados de evidencia y
  la procedencia de cada dato.
- `.claude/knowledge/kokoro-open-questions.md` — cómo escribir lo que aún no
  sabes como una pregunta que se puede cerrar.
- `/kokoro-validate` crea la hipótesis con su barra; `/kokoro-experiment` la
  mide con el sprint 3x3x3 y registra el resultado.

Los registros viven en tu proyecto privado (`.kokoro/shared/events/evidence/`),
nunca en este paquete:

```bash
python3 "$KOKORO_PACKAGE_HOME/runtime/kokoro.py" evidence verify
```

## Memoria viva y evidencia

Kokoro recuerda qué preguntas siguen abiertas, qué ideas esperan turno, qué
aprendió de cada corrección y cuándo vence lo que sabe. Todo vive en el mismo
ledger de evidencia de tu proyecto. Kokoro propone; una persona decide qué se
guarda, qué se promueve y qué se refresca.

| Skill | Qué hace |
|-------|----------|
| `/kokoro-loop-capture` | Captura una pregunta abierta con su origen |
| `/kokoro-loop-rollup` | Ordena y une las preguntas abiertas |
| `/kokoro-hypothesis` | Convierte una pregunta en hipótesis con barra precomprometida |
| `/kokoro-hypothesis-validate` | Lee el resultado contra la barra (validada, invalidada, inconclusa, insuficiente) |
| `/kokoro-revalidate` | Revisa validaciones vencidas o que dependen de algo que cambió |
| `/kokoro-iterate` | Planea la siguiente versión de un creativo, una variable a la vez |
| `/kokoro-idea-harvest` | Cosecha ideas al banco de ideas |
| `/kokoro-idea-evaluate` | Evalúa ideas del banco |
| `/kokoro-idea-brief` | Convierte una idea elegida en brief de prueba |
| `/kokoro-refresh` | Revisa la vigencia del contexto guardado |
| `/kokoro-grounding-review` | Verifica que cada afirmación del copy tenga fuente |
| `/kokoro-voice-review` | Revisa voz y vocabulario del copy (solo aviso) |
| `/kokoro-learn` | Captura y revisa learning traces; promoverlos es decisión humana |

Revisión de copy, en este orden: `/kokoro-grounding-review` →
`/kokoro-creative-review` → `/kokoro-voice-review`.

Comandos del runtime (solo lectura o revisión, salvo `evidence append`):

```bash
K="$KOKORO_PACKAGE_HOME/runtime/kokoro.py"
python3 "$K" evidence summary                       # loops, validaciones, ideas, traces, iteraciones
python3 "$K" freshness report                       # qué contexto está vigente y qué no
python3 "$K" freshness gate --ids ART-001 --use decide
python3 "$K" grounding check --input-file copy.json # ¿el copy tiene fuente?
python3 "$K" voice check --input-file copy.txt      # revisión de voz, solo aviso
python3 "$K" signal check --input-file signal.json  # señal contra la línea base de la cuenta
python3 "$K" routine list                           # recetas declarativas, nunca programadas
```

Un gate Blocked sale con código 3. No hay tareas programadas, refresco
automático ni promoción automática de aprendizajes.


## Estructura del proyecto

```
AhuehueteKokoro/
  IDENTITY_kokoro.md       # Identidad canónica de Kokoro
  AGENTS.md                # Identidad para Codex CLI (lo lee automáticamente)
  install/                 # Instalador global, update, uninstall y verify
  runtime/                 # Runtime local (Python estándar): invitados, evidencia, grafo
  tests/                   # Pruebas del runtime (python3 -m unittest)
  .agents/
    skills/
      kokoro/
        SKILL.md           # Router de Kokoro para Codex
  .claude/
    CLAUDE.md              # Identidad y voz de Kokoro
    commands/              # 102 skills (slash commands para Claude Code / Kokoro)
      kokoro.md            # Router principal
      kokoro-onboard.md    # Onboarding profundo
      kokoro-diagnose.md   # Fase 1: Diagnóstico
      ...
    knowledge/             # Archivos de conocimiento
      kokoro-metodologia.md
      kokoro-ads-meta.md
      google-ads/          # Guías detalladas de Google Ads
      lux/                 # Módulo Lux by Kokoro
      ...
    skills/                # Web Quality Skills: performance, CWV, accesibilidad, SEO
      full-audit/
      performance/
      core-web-vitals/
      web-quality-audit/
      ...
```

Tu CLI carga automáticamente `CLAUDE.md` como instrucciones del sistema (o `AGENTS.md` para Codex), los archivos en `commands/` como slash commands, los archivos en `knowledge/` como conocimiento de apoyo, y los archivos en `skills/` para auditorías de calidad web, performance, Core Web Vitals, accesibilidad y SEO técnico.



## Multi-CLI

Kokoro funciona en 2 CLIs de IA verificadas:

| CLI | Archivo de identidad | Skills | Comandos |
|-----|----------------------|--------|----------|
| **Claude Code** | `.claude/CLAUDE.md` | `.claude/skills/` | `.claude/commands/` (slash) |
| **Codex CLI** | `AGENTS.md` (raíz) | `.claude/skills/` | `.claude/commands/` |



## Autor

**Eduardo Muñoz Luna** / Ahuehuete Digital — estratega de marketing, creador de Kokoro y de la metodología de las 4 Fases.



## Licencia

El código de Kokoro está bajo [MIT](LICENSE). La metodología, documentación y
prompts originales de Kokoro están bajo [CC BY 4.0](LICENSE-CONTENT.md). Ambas
licencias permiten uso comercial: conserva el aviso MIT en el código y acredita
la metodología Kokoro, enlaza su licencia e indica los cambios en el contenido.

Consulta [ATTRIBUTIONS.md](ATTRIBUTIONS.md) para el formato de atribución y las
referencias metodológicas. Las marcas, obras y materiales de terceros no se
licencian mediante este repositorio.
