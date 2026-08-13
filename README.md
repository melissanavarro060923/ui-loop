# ui-loop

Skill de Claude Code para **converger el diseño de una UI contra el código que ya existe**, en rondas.

## El problema que resuelve

Los skills de prototipado divergen por diseño: te dan varias propuestas radicalmente distintas sobre un mock aislado. Son hermosas y muchas veces imposibles de construir — usan componentes que no existen o muestran datos que el backend no tiene. Y cuando la definición funcional cambia (siempre cambia), el prototipo queda desactualizado sin que nadie se dé cuenta hasta desarrollo.

`ui-loop` invierte eso con dos mecanismos:

**Un contrato vivo.** Un archivo que dice qué está decidido, qué está abierto y con qué identificador. El skill lo lee al empezar y le escribe el veredicto al terminar. Es la memoria del loop: sin él, cada ronda re-discute lo mismo.

**Una valla de legalidad.** Antes de dibujar, subagentes leen en paralelo el repo de frontend, el de backend y el del design system, y devuelven qué existe, qué puede servir el backend y qué restricciones impone el código. Toda variante tiene que caber ahí. Si una idea necesita un dato que no existe, deja de ser variante y pasa a ser requerimiento.

Y es **re-entrante**: cada corrida arranca comparando el contrato de hoy contra los veredictos anteriores, y te dice qué decisión visual queda reabierta porque asumía otra respuesta.

## Cómo se usa

```
/ui-loop <iniciativa> pantalla        # primera ronda: layout y jerarquía
/ui-loop <iniciativa>                 # el contrato cambió: qué se reabre
/ui-loop <path/al/contrato-ui.md> componentes
```

Una ronda = un nivel del árbol visual: `pantalla` → `grupos` → `componentes`. No baja de nivel hasta que el de arriba tiene veredicto.

## Instalación

```bash
git clone https://github.com/danielmedinac2205/ui-loop.git ~/.claude/skills/ui-loop
```

O copiá `SKILL.md` a `~/.claude/skills/ui-loop/SKILL.md` (global) o `.claude/skills/ui-loop/SKILL.md` (por proyecto).

## Qué espera de tu entorno

**Un manifiesto `.claude/context-map.md`** con el mapa dominio → repos (docs / backend / frontend) y la rama default. El skill no cablea ningún repo: los lee de ahí. Si no tenés uno, el formato mínimo es:

```markdown
## 2. Código por dominio
| Dominio | Docs | Backend | Frontend | Rama default |
|---------|------|---------|----------|--------------|
| <dominio> | <repo-docs> | <repo-be> | <repo-fe> | develop |
```

Dos secciones opcionales que el skill aprovecha si están, y de las que se arrepiente si no:

```markdown
## 3. Design system
| Qué | Dónde |
|-----|-------|
| Librería | <repo-ds> |
| Catálogo documentado | <ruta al catálogo de componentes, si existe> |

## 4. Restricciones transversales del frente
| Restricción | Detalle |
|-------------|---------|
| <ej: portal obligatorio en overlays> | <detalle> |
| <ej: plataformas fuera de alcance> | <detalle> |
| <ej: política de overrides sobre el design system> | <detalle> |
| <ej: idioma y voz de los copies> | <detalle> |
```

El **catálogo** le ahorra al skill traducir clases utilitarias a mano para averiguar si un componente ya
existe. Las **restricciones transversales** son ciertas en todas las rondas: declararlas una vez evita
redescubrirlas en cada corrida, o descubrirlas mal.

**Los repos clonados.** El skill se detiene si falta el backend: la mayoría de las respuestas de diseño viven ahí, y sin él degrada a la divergencia que vino a evitar.

**Un contrato**, o la disposición a crearlo en la primera corrida — el molde está dentro del skill.

## Salida de cada ronda

Siempre la misma forma, para que dos corridas se puedan comparar lado a lado:

1. Las tres listas del diff del contrato (nuevo / resuelto / sin cambios).
2. La valla de legalidad con evidencia `archivo:línea`.
3. Un archivo HTML con las variantes, con selector flotante y estados del mock.
4. Una pregunta de grilling con recomendación explícita.
5. La entrada de veredicto escrita al contrato.

## Licencia

MIT.
