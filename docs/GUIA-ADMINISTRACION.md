# Guía de administración: Mi Mah Jongg

Esta guía es para la persona que recibe la administración de la app. Si vas a trabajar con Claude, ábrelo dentro de esta carpeta: lee solo el archivo `CLAUDE.md` con las reglas técnicas.

---

## 1. Lo que vas a administrar

- **La app:** https://synergy-rd.github.io/mi-mahjong/
- **El código:** https://github.com/synergy-rd/mi-mahjong
- **Qué hace:** ayuda a una jugadora principiante de Mah Jongg americano a armar jugadas de la carta de la NMJL. Ella elige la jugada, la app le muestra las 14 casillas, completa palos y números a medida que ella elige, y le dice qué fichas le faltan. Puede armar hasta 4 jugadas a la vez.
- **Pestañas:** *Jugar* (tableros, buscador de jugadas, fichas que busca y "¿Me sirve esta ficha?"), *Mi carta* (cargar y editar jugadas, carga rápida, copia de seguridad) y *Guía* (ayuda para principiantes).

## 2. Lo que necesitas antes de empezar

1. **Una cuenta de GitHub con acceso al repositorio.** La dueña actual te da acceso de una de estas dos formas:
   - Te agrega a la organización **synergy-rd**: github.com/synergy-rd → *People* → *Invite member*.
   - Te agrega solo a este repositorio: github.com/synergy-rd/mi-mahjong → *Settings* → *Collaborators* → *Add people*, con permiso **Write**.
2. **GitHub Desktop** instalado e iniciado con tu cuenta.
3. **La carpeta del proyecto:**
   - Si usas **la misma cuenta de la Mac** que la dueña, la carpeta ya existe: `Documentos/mi-mahjong`. Ábrela en GitHub Desktop con *File → Add Local Repository*.
   - Si usas **otro usuario de la Mac**, no puedes ver los Documentos de ella. Descárgala en GitHub Desktop con *File → Clone Repository* → `synergy-rd/mi-mahjong` → elige tu carpeta Documentos.

## 3. Cómo hacer un cambio (paso a paso)

1. Abre la carpeta del proyecto con Claude, o con un editor, y haz el cambio en `index.html`.
2. Abre `sw.js` y sube el número de versión: `mimahjong-v2` → `mimahjong-v3`. **Este paso es obligatorio.** Sin él, los celulares siguen mostrando la versión vieja.
3. En GitHub Desktop:
   1. Revisa los archivos cambiados.
   2. En *Summary*, escribe qué cambiaste.
   3. Toca **Commit to main**.
   4. Toca **Push origin**.
4. Espera 1–2 minutos y abre el enlace de la app para comprobarlo.
5. En el celular, cierra la app por completo y vuelve a abrirla.

Para cambiar el logo, edita `assets/icon.svg` y vuelve a generar los tres PNG (180, 192 y 512 px). Si el logo de la barra superior también cambia, copia el `<svg class="logo">` dentro de `index.html`.

## 4. Datos de la jugadora: qué hay que saber

- **La carta y las jugadas en curso se guardan solo en el dispositivo** donde se usan. No están en GitHub ni en ningún servidor. Por eso:
  - Un cambio en el código **no borra** su carta, siempre que no cambies las claves `mjCarta`, `mjTab` ni `mjQuick`.
  - Si borra los datos de Safari o desinstala la app, su carta se pierde, salvo que tenga copia de seguridad.
- **Para pasar la carta de un dispositivo a otro:** *Mi carta* → *Copia de seguridad* → *Copiar*. En el otro dispositivo: *Copia de seguridad* → pegar → *Restaurar*.
- Recomiéndale que haga una copia de seguridad cada vez que cargue jugadas nuevas.

## 5. Reglas del proyecto

1. **La carta oficial de la NMJL nunca se sube al repositorio.** Tiene derechos de autor y el repositorio es público. Cada persona carga su propia carta en su dispositivo.
2. La app es **en español**, para principiantes, y **no le dice a la jugadora qué jugar**: ella decide.
3. Las fichas se dibujan imitando el juego físico de la jugadora. Si cambias el dibujo, conserva ese estilo.
4. Cuando ella pida varios cambios, espera a que termine de enumerarlos todos antes de hacerlos.

## 6. Cómo cargar jugadas (para ayudar a la jugadora)

En *Mi carta* → **Carga rápida**, una jugada por línea:

```
2026:
222v 000 2222r 6666r / X 25
FFF 2026v 222r 6666a / X 25
Consecutive Run:
11v 222v 3333v 444r 55r / X 25 serie
```

- `v`, `r` y `a` = color de la tinta en la carta (verde, rojo, azul). Cada color es un palo distinto.
- `F`, `N`, `E`, `W` y `S` no llevan letra. `0` = dragón blanco. `D` + color = el dragón de ese palo.
- Después de `/`: X o C, los puntos y, si la carta dice *any consecutive* o *like numbers*, `serie`. Si la jugada es solo de pares o solo de impares, `pares` o `impares`.
- Si la carta dice "Kong 2 or 6" (u otra opción parecida), se carga una línea por cada opción.

## 7. Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| La app web no abre | Revisa *Settings → Pages*: *Deploy from a branch*, `main`, `/(root)`. |
| El celular muestra la versión vieja | Sube la versión en `sw.js`, haz push, cierra la app y vuelve a abrirla. |
| "No aparecen mis jugadas" | Las cargó en otro dispositivo o en la copia de claude.ai. Pásalas con la copia de seguridad. |
| Una jugada dice "revisar" | No suma 14 fichas o tiene un carácter no válido. Ábrela con *Editar* y mira la vista previa. |
| El ícono del celular no cambió | Borra el ícono de la pantalla de inicio y vuelve a agregarlo desde Safari. |

## 8. Lo que no se transfiere

- **La copia de la app en claude.ai** pertenece a la cuenta de la dueña original. Ella la sigue teniendo, pero tú no puedes editarla. La versión que administras es la de GitHub.
- **La carta cargada en los dispositivos de la dueña** sigue en esos dispositivos. Si necesitas una copia, pídele el texto de su copia de seguridad.
