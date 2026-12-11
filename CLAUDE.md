# Instrucciones para Claude: app "Mi Mah Jongg"

Lee este archivo completo antes de tocar la app. La guía para personas está en `docs/GUIA-ADMINISTRACION.md`.

## Qué es

Una app web personal, en español, para jugar Mah Jongg americano siguiendo la carta de la National Mah Jongg League (NMJL). La usa una jugadora principiante desde el celular.

- **Repositorio:** https://github.com/synergy-rd/mi-mahjong (público)
- **Sitio en vivo:** https://synergy-rd.github.io/mi-mahjong/ (GitHub Pages, rama `main`, carpeta raíz)
- **Copia local:** la carpeta de este repositorio (en la Mac original: `~/Documents/mi-mahjong`)
- No hay build, framework ni dependencias: es HTML, CSS y JavaScript en un solo archivo.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la app: estilos, marcado, dibujo de fichas en SVG, motor de jugadas y guardado. |
| `sw.js` | Service worker: la app funciona sin internet. **Cada vez que cambies `index.html` o los íconos, sube el número de `const C="mimahjong-vN"`**, si no el celular sigue mostrando la versión vieja. |
| `manifest.webmanifest` | Nombre, colores e íconos para "Agregar a pantalla de inicio". |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Íconos (logo del comodín). Se generan desde `assets/icon.svg`. |
| `assets/icon.svg`, `assets/mark.svg` | Fuentes del logo. El `mark.svg` también está inline en el `<header>` de `index.html`. |
| `docs/GUIA-ADMINISTRACION.md` | Guía para la persona que administra. |

## Reglas que no se rompen

1. **Nunca subas la carta oficial de la NMJL al repositorio**, ni completa ni en partes. Es material con derechos de autor y el repo es público. La carta de cada persona vive solo en el `localStorage` de su dispositivo. En `index.html`, `<script type="application/json" id="carta">` tiene que seguir en `null`, y las únicas jugadas incluidas son las 6 de práctica (`id` `ej0`–`ej5`, `ej:true`), que son inventadas.
2. Tampoco transcribas la carta desde fotos que te pasen. Ayuda a escribir líneas sueltas cuando la persona te las dicte, y apunta a la "Carga rápida".
3. **Todo en español**, tuteando a la jugadora, en lenguaje de principiante. Los términos en inglés de la carta (pung, kong, any 2 suits…) se explican en español.
4. **La jugadora elige sus jugadas.** La app **no** recomienda qué jugar. Ella elige una jugada, la app la muestra en 14 casillas y la va completando a medida que elige palos y números.
5. Las fichas imitan su juego físico: número rojo en la esquina, Bambú con cañas verdes (el 1 es un pájaro), Crak con numeral chino negro y 萬 rojo, Puntos verdes y rojos, vientos con letra roja y carácter negro, dragones rojo y verde en forma de serpiente, dragón blanco como marco, flor de rama con frutos rojos, comodín con "JOKER" rojo y un emblema redondo.
6. **No cambies las claves de `localStorage` ni el formato de los datos** sin migrar lo que ya está guardado, porque la jugadora perdería su carta.
7. Cuando la jugadora te dé correcciones por partes, espera a que termine de decirlas todas antes de cambiar algo.

## Datos guardados (localStorage)

| Clave | Contenido |
|---|---|
| `mjCarta` | `{hands:[Jugada], ts:number, dirty:bool}`, es decir, su carta. |
| `mjTab` | `[{hid, picks:{indiceCasilla: idFicha}, marks:{indiceCasilla:'t'\|'j'}}]`: las jugadas que está armando (hasta 4). `t` = la tiene, `j` = comodín, sin marca = falta. |
| `mjQuick` | Borrador del cuadro "Carga rápida". |

Una **jugada**: `{id, sec, pat, num:'fijo'|'serie'|'par', tipo:'X'|'C', pts, nota, ej?}`.

**IDs de ficha:** `B1`–`B9` (Bambú), `C1`–`C9` (Carácter/Crak), `D1`–`D9` (Punto/Dot), `N E W S` (vientos), `RD GD WD` (dragón rojo, verde y blanco), `F` (flor), `J` (comodín). Dragón de cada palo: B→GD, C→RD, D→WD.

## Notación de jugadas (`pat`)

Grupos separados por espacios, igual que en la carta. Dentro de un grupo, las corridas del mismo carácter forman subgrupos (`2026` = cuatro fichas sueltas; `222` = trío).
- `1`–`9`: número. `0`: dragón blanco usado como cero. `F N E W S`: flor y vientos. `D`: dragón del palo de su color. `R`/`G`: dragón rojo o verde fijo.
- Sufijo de color al final del grupo: `v` (verde), `r` (rojo), `a` (azul). Los colores son **palos distintos sin asignar**: el motor prueba todas las permutaciones de B/C/D. Números y `D` sin sufijo cuentan como `v`.
- Los comodines solo valen en subgrupos de 3 o más (`jok: n>=3`). Nunca en pares ni en sueltas.
- `num`: `fijo` = desplazamiento 0. `serie` = desplaza todos los números por igual dentro de 1–9 (*any consecutive* o *like numbers*). `par` = igual, pero solo desplazamientos pares (mantiene pares o impares).
- Cada jugada debe sumar 14 fichas. El editor y la carga rápida lo validan.
- **Carga rápida:** una jugada por línea. `Sección:` en su propia línea marca la sección. Después de ` / ` van `X|C`, los puntos, `serie|pares|impares` y una nota libre.
- **Limitación conocida:** no hay un "uno u otro" dentro de una línea (p. ej. "Kong 2 or 6"); se cargan dos líneas. Tampoco se manejan dos variables numéricas independientes en una misma jugada.

## Motor (dentro de `index.html`)

- `parse(pat)` → `{groups:[{ch,n,col,tok,jok}], errs, total}`.
- `insts(h)` → todas las variantes concretas (permutaciones de palos por color × desplazamientos), cada una `{req:[{t,n,jok,tok}], S}`. Se descartan las repetidas por clave **ordenada** (el orden de las casillas importa).
- `slotsOf(h)` expande los grupos en 14 casillas. `bstate(b)` filtra las variantes compatibles con `b.picks` y define cada casilla: `det` cuando todas las variantes coinciden; si no, `cands`.
- Al tocar una casilla sin definir se abre un selector con `cands`. Al elegir se guarda `picks[i]` y se marca como tenida, y eso define las demás.
- Al tocar una casilla definida, cambia de estado: falta → tengo (✓) → comodín (J, solo si `jok`) → falta.
- "¿Me sirve esta ficha?" (`doConsult`) dice en qué jugada y grupo entra una ficha y si se puede pedir: no se pide para pares ni sueltas, en jugadas `C` solo para Mahjong, y siempre si es la última ficha.

## Cómo publicar un cambio

1. Edita `index.html` (y `sw.js` para subir la versión de la caché).
2. Prueba localmente: `python3 -m http.server` dentro de la carpeta, abre http://localhost:8000 y revisa que la consola no tenga errores.
3. Haz el commit y el push con GitHub Desktop, o con `git`. GitHub Pages se actualiza en 1–2 minutos.
4. En el celular, cierra la app y vuelve a abrirla. Si sigue viéndose vieja, revisa que hayas subido la versión en `sw.js`.

## Versión en claude.ai

También existe una copia como artifact de claude.ai, de la cuenta de la dueña original. Esa copia **no se puede transferir** y solo la puede editar su dueña. La versión oficial que se administra es la de GitHub. Si la nueva persona quiere su propia copia en claude.ai, puede publicar este mismo `index.html` como un artifact nuevo: el código ya detecta `claude.use("artifact")` y, si existe, guarda la carta dentro de la página.
