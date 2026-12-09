# Estándar de Posicionamiento en Google (SEO) — Kokoro

Conocimiento de apoyo para `/kokoro-posicionamiento`. Trae la plantilla del
brief, los chequeos de datos, la lista de frases prohibidas y la rutina de
auditoría del blog.

## 1. Plantilla del brief

```markdown
# Brief — <título de trabajo>

Fecha de investigación: AAAA-MM-DD
País de la SERP: <ej. México, google.com.mx>
Modo: nuevo | mejorar <URL del artículo existente>

## Búsqueda
- Principal: <frase>
- Secundarias: <frase> (va en <sección>), ...

## Un tema, un artículo
| Página del sitio | Búsqueda que ataca | ¿Choca? | Cómo nos diferenciamos |
|------------------|--------------------|---------|------------------------|

## AI Overview
- ¿Aparece? sí / no
- Fuentes que cita: <dominio> — <qué toma de ahí>

## Competidores (5 a 7)
| # | URL | Qué cubre bien | Qué le falta |
|---|-----|----------------|--------------|

## Estructura
- H1: <título>
- Primer párrafo: <respuesta directa en 1 línea>
- Caja de conclusiones: <2 a 4 puntos>
- H2: <pregunta o tema> — Tarea: <qué debe lograr esta sección>
  - H3: ...

## Preguntas reales (PAA), vistas el AAAA-MM-DD
1. <copiada tal cual de Google>

## Enlaces internos
| Desde la sección | Hacia | Texto del enlace |
|------------------|-------|------------------|

## Fuentes primarias
| Dato que se va a citar | Fuente primaria | Fecha |
|------------------------|-----------------|-------|

## Gráficas o tablas (2 a 3)
1. <qué muestra y con qué datos>

## Aporte del dueño
- <comentario, dato propio de su operación o foto de su creación>

## Aprobación
- [ ] Aprobado por: <nombre> el AAAA-MM-DD
```

## 2. Chequeos de datos (paso 4)

| # | Chequeo | Cómo se hace | Si falla |
|---|---------|--------------|----------|
| 1 | Recalcular | Rehaz cada suma, porcentaje, conversión y promedio | Corrige el número y su frase |
| 2 | Fuente primaria | Abre la fuente original, no un blog que la cita | Quita el dato o cambia la fuente |
| 3 | Vigencia | La fuente tiene fecha y sigue vigente | Marca la fecha o busca una más nueva |
| 4 | Contradicciones | Compara cada número entre secciones, caja de conclusiones y FAQ | Deja una sola cifra con su fuente |
| 5 | Enlaces | Abre cada enlace interno y externo | Corrige o quita el enlace roto |
| 6 | Daño al lector | Busca consejos de salud, dinero, seguridad o instalación que puedan dañar | Quita el consejo o agrega el aviso y la fuente experta |
| 7 | Releer completo | Después de corregir, lee el artículo de principio a fin | Repite los chequeos 1 a 6 en lo corregido |

Ejemplo: la sección 2 dice «instalación en 2 días» y la FAQ dice «en 1 día».
El chequeo 4 lo detecta. Se deja una sola cifra, la que respalda la fuente.

## 3. Frases prohibidas

Frases que delatan texto de IA. Se buscan con `grep -i` antes de entregar.
Objetivo: 0 coincidencias.

```text
en el mundo actual
en la era digital
en el vertiginoso mundo
cada vez más
sin lugar a dudas
es importante destacar
cabe destacar
cabe mencionar
vale la pena mencionar
no es ningún secreto
en conclusión
en resumen
en definitiva
sumérgete
adéntrate
descubre cómo
desbloquea
potencia tu
eleva tu
lleva tu .* al siguiente nivel
un mundo de posibilidades
la clave del éxito
juega un papel crucial
juega un papel fundamental
ya sea que
navegar por
panorama
tapiz
```

Además, cada marca tiene sus palabras prohibidas (ej. las sustituciones de
vocabulario de Kokoro: «precio», «gratis», «descuento»). Se guardan en el
workspace del invitado, en `.kokoro/`, y se suman a esta lista.

Comando de ejemplo:

```bash
grep -inE -f frases-prohibidas.txt articulo.md
```

## 4. Segundo revisor

Un subagente con ojos frescos. Recibe solo el artículo y el brief aprobado,
sin la conversación de escritura. Revisa:

- ritmo: oraciones de largo variado, sin 3 párrafos seguidos con la misma forma;
- legibilidad: una idea por párrafo, términos técnicos explicados;
- promesa cumplida: el primer párrafo responde la búsqueda principal;
- cada sección cumple su tarea del brief.

Devuelve una lista de cambios sugeridos. La persona decide cuáles se aplican.

## 5. Auditoría del blog

| Paso | Qué se hace | Salida |
|------|-------------|--------|
| 1 | Lista los artículos con su búsqueda principal | Inventario |
| 2 | Agrupa por intención (`seo-cluster` o comparación manual) | Pares o grupos que chocan |
| 3 | Para cada grupo, elige el más fuerte (tráfico, enlaces, profundidad) | Página destino |
| 4 | Propone fusión + redirección 301 de los demás al destino | Propuesta |
| 5 | Marca artículos de temas que el negocio no ofrece | Actualizar o retirar con redirección |

Ejemplo seguro: una tienda de pisos tiene «Dónde comprar pisos de vinil en
México» y «Empresas que venden pisos de vinil en México». Es la misma
intención. Kokoro propone juntarlos en el más fuerte y redirigir el otro.

**Ninguna fusión, redirección o retiro se ejecuta sin el «sí» del dueño.**
