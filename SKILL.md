---
name: ui-loop
description: >
  Skill de CONVERGENCIA re-entrante: dado un CONTRATO funcional vivo (definición
  + decisiones cerradas + preguntas abiertas) y el CÓDIGO REAL del frente
  (`.claude/context-map.md` §2), genera variantes de UI **legales** —cada una
  posible con los componentes que existen y con lo que el backend puede servir—,
  las grillea de a un nivel del árbol visual por ronda, y escribe el veredicto
  de vuelta al contrato. Re-entrante: cada corrida arranca diffeando el contrato
  contra la ronda anterior ("se resolvió X → ¿esto invalida lo que ya elegimos?").
  Diverge SOLO donde el contrato calla. Triggers: "corré el ui-loop sobre X",
  "siguiente ronda de prototipo", "el contrato cambió, re-evaluá el diseño",
  "/ui-loop".
argument-hint: "<épica o path del contrato> [nivel: pantalla|grupos|componentes]"
---

Skill de convergencia de UI. **No es un generador de prototipos lindos**: es el loop que impide que el prototipo se vaya por las ramas, anclándolo al contrato funcional vigente y al código real. El hilo principal orquesta y grillea; el grounding lo hacen subagentes en paralelo.

> Origen: `grilling-frontend-prototyping` diverge por diseño (5 variantes radicalmente distintas sobre un mock aislado) → produce diseños hermosos e ilegales. Acá el presupuesto de divergencia se gasta **solo donde el contrato calla**.

**Agnóstico por diseño.** Nada acá conoce una épica, un dominio ni un repo: todo sale de `.claude/context-map.md` y del contrato. Cambiar de iniciativa = cambiar el contrato, no el skill.

**Reproducible por contrato de salida.** Dos corridas distintas —de épicas distintas, por personas distintas— tienen que producir artefactos con la **misma forma**: mismo molde de contrato, mismo esquema de veredicto, misma nomenclatura. Si dos rondas no se pueden comparar lado a lado, el loop falló aunque el diseño haya salido lindo.

---

## Paso 0 — Context map, contrato y precondición dura
1. Repos del dominio (FE/BE/Docs) + rama default salen de `.claude/context-map.md` §2. No cablear.
1b. **Leé el resto del manifiesto, no solo la tabla de repos.** Si declara un **catálogo documentado del
   design system**, anotalo para el Paso 3.5. Si declara **restricciones transversales del frente**
   (portal obligatorio para overlays, plataformas fuera de alcance, política de overrides sobre el design
   system, idioma y voz de los copies), entran a §4 del contrato **como restricciones precargadas**: son
   ciertas en todas las rondas y redescubrirlas cada vez es trabajo perdido — o peor, se descubren mal.
   Si el manifiesto no declara nada de esto, seguí sin ello y decilo.
2. **El contrato**: el doc que dice qué está decidido, qué está abierto y con qué IDs. Vive en el repo de docs, en la rama de la iniciativa, **fuera del índice que publica** (en GitBook eso es `SUMMARY.md`: si no está listado, no se publica) — así persiste contexto para el equipo sin sumar ruido a la doc oficial. Nombre fijo: `contrato-ui.md`, junto al doc de definición. Si no existe, **pará y armalo con el molde de abajo** — sin contrato esto es prototipado a ciegas.
3. **Precondición (no negociable):** los repos FE **y** BE del dominio tienen que estar clonados y accesibles. Si falta uno → **STOP**, decí cuál falta y cómo desbloquearlo. La mayoría de las respuestas de diseño viven en el backend; sin él el skill degrada a divergencia.

### El molde del contrato (idéntico en toda iniciativa)
```markdown
# Contrato de UI — <iniciativa>
Owner del contrato: <quien decide alcance>  ·  Última ronda: <n> (<nivel>)  ·  Actualizado: <fecha>

## 1. Alcance
<qué entra y qué NO entra, en 5 líneas. El no-alcance evita rondas sobre cosas fuera de juego.>

## 2. Decisiones cerradas
| ID | Decisión | Por qué | Fuente |
|----|----------|---------|--------|

## 3. Preguntas abiertas
| ID | Pregunta | Qué cambia según la respuesta | Owner |
|----|----------|-------------------------------|-------|

## 4. Restricciones del código (las pone el grounding, no la discusión)
| Restricción | Evidencia `path:line` | Qué prohíbe o encarece |
|-------------|----------------------|------------------------|

## 5. Veredictos de diseño (append-only, uno por ronda)
### Ronda <n> — nivel <pantalla|grupos|componentes> — <fecha>
- **Decisión:** …
- **Por qué:** …
- **Descartado:** … (y el motivo, para no re-litigarlo)
- **Reabre:** … (o "nada")
- **Preguntas nuevas al owner:** … (con ID nuevo en §3)
- **Artefacto:** <link de la ronda>
```
IDs estables y no reusables: `D-01…` decisiones, `P-01…` preguntas, `R-01…` restricciones. **Los IDs viven en el contrato, nunca en un artefacto que circula** — lo que se comparte se entiende solo, sin códigos internos.

## Paso 1 — Diff del contrato (esto es el corazón del loop)
Compará el contrato de hoy contra los veredictos de rondas anteriores (sección *Veredictos de diseño* del propio contrato):
- **Nuevo**: decisión o pregunta que no existía → entra al alcance de esta ronda.
- **Resuelto**: pregunta que pasó a decisión → ¿algún veredicto visual ya aprobado asumía la otra respuesta? Si sí, marcalo **RE-ABRIR** y decí qué exactamente.
- **Sin cambios**: no se re-litiga. Lo cerrado está cerrado.

Salida: 3 listas cortas. Si todo es "sin cambios" y no hay nivel pendiente, decilo y terminá — no inventes ronda.

## Paso 2 — Elegir UN nivel del árbol
Una ronda = un nivel. `pantalla` (layout y jerarquía de información) → `grupos` (tabla, cabecera, panel de detalle) → `componentes` (fila, chip de estado, affordance de acción). No bajes de nivel mientras el de arriba no tenga veredicto.

## Paso 3 — Grounding en paralelo: un subagente por frente
Lanzalos en un solo mensaje. Cada uno devuelve **la valla de legalidad** de esta ronda, con evidencia `path:line`:

```text
Sos un explorador read-only de <repo> (rama origin/<branch>). NO hagas checkout ni edites nada.
`git -C <repo> fetch origin <branch>` PRIMERO — el clone local corre semanas detrás.
Usá `git grep -n` / ripgrep sobre `origin/<branch>`.

Para el nivel <nivel> de <superficie>, devolvé:
1. QUÉ EXISTE hoy: componentes / tabla / estados / rutas reutilizables, con path:line.
2. QUÉ PUEDE SERVIR el backend: campos, endpoints, estados del modelo — y qué NO
   (si un dato no existe, ninguna variante puede mostrarlo).
3. RESTRICCIONES que el código impone y que el contrato no menciona
   (ej: un registro nace en un estado, un campo es obligatorio, un flujo pertenece a otro módulo).
4. Anti-asunción: lo que no hallaste, escribilo como "no hallado tras buscar <patrones>".
```

## Paso 3.5 — Fidelidad visual: extraer el design system real
**Regla dura: el prototipo tiene que verse como el producto ya desarrollado, no como una aproximación.**

**Empezá por el catálogo, no por el source.** Si el manifiesto declara un catálogo documentado del design
system (Paso 0), leelo **primero**: si está, ya trae los componentes con sus props, variants e import
paths, y eso responde de una la pregunta que más cuesta —*¿esto ya existe?*— sin traducir clases
utilitarias a mano. Extraé literales del repo **solo para lo que el catálogo no cubra**. Saltearse este
orden tiene un costo concreto: es cómo se termina construyendo a mano una variante que el design system
ya tenía.

**Y tratá el catálogo como documentación, no como contrato: si el catálogo y el source no coinciden, manda
el source.** Cuando encuentres esa divergencia, **reportala** — es un bug del catálogo que va a hacer
tropezar a la próxima persona, y anotarla en el contrato la convierte en hallazgo en vez de en anécdota.

Después, del repo del design system y del frente, los **valores literales**, no descripciones:
- Tokens: paleta completa con HEX resueltos (y el juego dark si existe), tipografía real, radios, sombras, espaciado.
- El CSS **efectivo** de cada primitiva que vas a usar (badge y sus variantes, button por variante y tamaño, card, table/th/td con sus alturas y paddings, checkbox, action bar, chips, tooltip, input): traducir las clases utilitarias a propiedades CSS con valores.
- Los **paths reales de los iconos** (si usa una librería tipo lucide, sacarlos de `node_modules`) — iconos inventados delatan el mock al instante.
- Del frente: el **orden y las clases literales** de los contenedores de la pantalla, el ancho/alineación/render de **cada columna** de la tabla, y los **textos exactos** del archivo de i18n (no traducir a ojo: copiar las claves).
Ojo: la CSP del Artifact bloquea CDNs → **no linkear webfonts**; declarar el stack real y aceptar el fallback, diciéndolo.

> **Si el grounding CONTRADICE el contrato, para.** No es un detalle a resolver dibujando: el código puede invalidar algo ya decidido (un dato que se creía alimentable y es derivado; una decisión de producto previa documentada que el contrato pisa sin saberlo). Eso **vuelve al owner del contrato como conflicto explícito**, con la evidencia `path:line`. Diseñar encima de una decisión inválida es la forma más cara de perder una ronda.

## Paso 4 — Variantes LEGALES (3–5)
Construí las variantes en **un solo archivo HTML standalone** (tool Artifact), actualizado en su lugar cada ronda, con picker flotante arrastrable (←/→ para cambiar) y botones para los estados con contenido significativo (lleno / vacío / con excepción). Reglas:
- **Legalidad**: cada variante tiene que poder construirse con lo que el Paso 3 confirmó. Si una idea requiere un dato que el BE no tiene, no es variante — es un requerimiento nuevo: anotalo aparte.
- **Vocabulario del contrato**: las etiquetas son las del contrato/glosario, no invenciones. Si el contrato no fijó un término, marcalo como pregunta abierta en vez de elegir por default.
- **Voz del producto, no la del skill**: los textos que aparecen en el prototipo son copy de producto y
  siguen el glosario y las reglas de voz que declare el manifiesto o el contrato — idioma, tratamiento,
  términos propios del dominio. Este archivo está escrito en la voz de quien lo escribió; el prototipo no
  la hereda.
- **Declará el porqué de cada variante**: qué eligió por *restricción* (no había otra) y qué por *gusto* (ahí es donde el veredicto humano decide). Sin esto el grilling discute lo que no se puede cambiar.

## Paso 5 — Grilling: una pregunta por vez
Presentá la decisión del nivel, con **tu recomendación explícita** y su trade-off. Una pregunta, esperá veredicto, seguí. Si el veredicto se apoya en un supuesto de industria ("así lo hace todo el mundo"), ofrecé verificarlo antes de cerrarlo.

## Paso 6 — Escribir el veredicto al contrato
Al cerrar el nivel, agregá una entrada a §5 con **exactamente los campos del molde** (decisión · por qué · descartado · reabre · preguntas nuevas · artefacto), sumá a §3 las preguntas nuevas con ID, y a §4 las restricciones que el grounding descubrió. Prototipar siempre revela huecos funcionales: esos vuelven al owner, no se resuelven acá. Ofrecé 1 línea en `LOG.md`. Ese contrato actualizado es el input de la próxima corrida.

## Paso 7 (opcional) — Proyectar el contrato hacia el entregable
Cuando un nivel cierra y hace falta algo **publicable**, no escribas un documento nuevo: **proyectá el
contrato hacia el entregable que ya exista** en el repo de docs —típicamente la sección de diseño del RFC
de la iniciativa—. La proyección lleva las decisiones cerradas, las restricciones del código y los
veredictos, **sin los IDs internos** y sin las preguntas abiertas, que son ruido para quien lee el RFC.

El motivo es de mantenimiento: si el contenido vive en el contrato **y** en un archivo intermedio **y** en
el RFC, son tres ciclos de vida para la misma idea y a la tercera ronda ya divergieron. Un archivo con un
owner, más proyecciones derivadas de él.

- **El contrato**: memoria del loop, no publicada, con IDs, append-only.
- **La proyección**: entregable publicado, sin IDs, se regenera cuando el nivel cierra.

**Salida estándar de toda ronda** (esto es lo que hace comparables dos corridas): (1) las 3 listas del diff, (2) la valla de legalidad con `path:line`, (3) el artefacto de variantes con su nota de reuso-vs-construir por variante, (4) una pregunta de grilling con recomendación, (5) la entrada de veredicto. Si falta una, la ronda está incompleta.

---

## Convenciones
- **Read-only sobre los repos de código**: fetch + lectura sobre FE, BE y design system. Nunca checkout ni
  edits (suele haber WIP en otra rama). **El repo de docs es la única excepción**, y es donde el Paso 6
  escribe el veredicto: el contrato vive ahí y se actualiza en cada ronda.
- **Legal antes que lindo**: una variante ilegal cuesta más de lo que aporta — se descarta en la implementación y quema la ronda.
- **Lo cerrado no se re-abre** salvo que el diff del Paso 1 lo justifique con nombre y motivo.
- **El contrato es la única verdad**: si vive en 5 lugares, el loop deriva. Un archivo, un owner.
- **Un nivel por ronda**: convergencia > cobertura.
- **Nomenclatura fija**: contrato `contrato-ui.md` en la rama de la iniciativa · artefacto por ronda titulado `<iniciativa> · ronda <n> — <nivel>` · un artefacto por nivel, actualizado en su lugar dentro de la ronda.
- **Traspasable**: la corrida tiene que poder continuarla otra persona leyendo solo el contrato. Si para entender en qué quedaste hay que leer un chat, el contrato está incompleto.

## Errores comunes a evitar
- Correr sin el BE clonado y creer que el problema era el prompt.
- Generar 5 variantes de gusto cuando el contrato ya decidió: eso es divergencia decorativa.
- Prototipar sobre una pregunta abierta que cambia la estructura (si depende de la respuesta, resolvela o prototipá **la pregunta**, no el diseño).
- Dejar el veredicto en el chat: si no vuelve al contrato, la próxima ronda lo re-discute.

## Relación con otros skills
- **`/reality-check`** → si nunca se mapeó la superficie, corrélo primero: es el grounding a fondo, esto es el grounding por ronda.
- **`grilling-frontend-prototyping`** → el mecanismo visual (picker, árbol) viene de ahí; lo que agrega este skill es el contrato y la valla de legalidad.
- **`/prd-builder` · `/rfc-builder`** → cuando el contrato converge, ahí se formaliza.

## Ejemplos de invocación
- `/ui-loop <iniciativa> pantalla` — primera ronda: layout y jerarquía de información.
- `/ui-loop <iniciativa>` — el contrato cambió (se resolvió una pregunta abierta): diffeá y decime qué se re-abre.
- `/ui-loop <path/al/contrato-ui.md> componentes` — última ronda, apuntando al contrato directo.
