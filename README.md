# Free My TV – Paisajes (mod: organizar apps)

🇪🇸 [Español](#español) · 🇬🇧 [English](#english)

> Modificación no oficial del launcher [Free My TV](https://freemytv.io) para Samsung Tizen. No está afiliada al proyecto original.

---

## Español

Launcher para Samsung TV basado en **Free My TV**, con una función añadida: **mover, quitar y eliminar apps directamente desde la pantalla de inicio y desde "Todas las apps"**, sin entrar a Ajustes.

### Personalización visual

- **Fondos dinámicos de paisajes:** el fondo del inicio puede ser una galería de paisajes que cambia sola (también se puede elegir la foto del día de Bing, o ambas). Se configura en **Ajustes de inicio → Fondo**.
- **Desenfoque ajustable:** puedes desenfocar el fondo en **Sin desenfoque, Bajo, Medio o Alto** (**Ajustes de inicio → Desenfoque del fondo**).
- **Elementos de cristal:** el mismo control de desenfoque se aplica al cristal de los elementos del inicio (el estante de apps y los widgets adicionales como el clima y los accesos) en **Desenfoque del cristal**. Así puedes personalizar el look a tu gusto o, si lo prefieres, dejarlo sin desenfoque para ganar **mayor fluidez** en TVs más lentas.

### Qué se añadió (v9 / 2.8.1)

Mantén **OK** (~1 segundo) sobre cualquier app, en el inicio o en "Todas las apps", y se abre un menú:

| Opción | Qué hace |
|---|---|
| **Mover** | La app queda marcada y la mueves con las flechas. OK o Atrás termina y guarda el orden. |
| **Quitar de la pantalla de inicio** | La pasa a "Todas las apps". Siempre queda al menos una app en el inicio. |
| **Añadir a la pantalla de inicio** | (Desde "Todas las apps") la sube al inicio. |
| **Eliminar del launcher** | La oculta del inicio y de "Todas las apps". |
| **Cancelar** | Cierra el menú. |

Extras:

- Un toque normal en OK sigue abriendo la app.
- La tecla **verde** del control abre el mismo menú sin mantener OK.
- Las teclas roja y amarilla siguen ocultando apps en "Todas las apps" (ya existía).
- El orden y los cambios se guardan en la TV.
- Aviso de ayuda la primera vez que se abre el launcher.
- Textos en español (otros idiomas caen a inglés).

### ⚠️ Sobre "Eliminar"

"Eliminar del launcher" **no desinstala** la app de la TV. Un launcher web de Samsung no tiene permiso para desinstalar otras apps. Para recuperar una app eliminada: **Todas las apps → "Apps ocultas" → OK sobre la app**.

### Instalación

1. Descarga `FreeMyTV-paisajes-v9.wgt` desde la sección **Releases**.
2. Instálalo en tu TV como cualquier `.wgt` (Modo Desarrollador de la TV + Tizen Studio u otra herramienta de instalación de `.wgt`).
3. Mantiene el mismo ID que la versión anterior, así que se instala encima sin desinstalar.

### Archivos modificados respecto a la v8

`home.js`, `home.css`, `data.js`, `i18n.js`, `index.html` y `config.xml` (solo la versión).

### Estado de las pruebas

Probado en un navegador (Chromium) con las apps de ejemplo del launcher: mover, quitar, añadir y eliminar en inicio y en "Todas las apps". **No se probó todavía en una TV Samsung real**; si lo pruebas, abre un issue con tu modelo y el resultado.

---

## English

A Samsung TV launcher based on **Free My TV**, with an added feature: **move, remove and delete apps right from the home screen and from "All Apps"**, without going into Settings.

### Visual customization

- **Dynamic landscape backgrounds:** the home background can be a landscape gallery that changes on its own (or Bing's photo of the day, or both). Set it in **Home Settings → Background**.
- **Adjustable blur:** blur the background at **None, Low, Medium or High** (**Home Settings → Background blur**).
- **Glass elements:** the same blur control applies to the glass of the home elements (the app shelf and the extra widgets such as weather and shortcuts) under **Glass blur**. This lets you tune the look to taste or, if you prefer, turn blur off for **smoother performance** on slower TVs.

### What's new (v9 / 2.8.1)

Hold **OK** (~1 second) on any app, on the home shelf or in "All Apps", to open a menu:

| Option | What it does |
|---|---|
| **Move** | The app is highlighted and you move it with the arrow keys. OK or Back finishes and saves the order. |
| **Remove from home** | Sends it to "All Apps". At least one app always stays on home. |
| **Add to home** | (From "All Apps") puts it on the home shelf. |
| **Delete from launcher** | Hides it from home and from "All Apps". |
| **Cancel** | Closes the menu. |

Extras:

- A normal OK press still launches the app.
- The remote's **green** key opens the same menu without holding OK.
- Red and yellow keys still hide apps in "All Apps" (already existed).
- Order and changes are stored on the TV.
- A one-time tip is shown the first time.
- Spanish strings added (other languages fall back to English).

### ⚠️ About "Delete"

"Delete from launcher" does **not uninstall** the app. A Samsung web launcher has no permission to uninstall other apps. To bring an app back: **All Apps → "Hidden apps" → OK on the app**.

### Install

1. Download `FreeMyTV-paisajes-v9.wgt` from **Releases**.
2. Install it on your TV like any `.wgt` (TV Developer Mode + Tizen Studio or another `.wgt` installer).
3. It keeps the same app ID as the previous version, so it installs over it.

### Files changed vs v8

`home.js`, `home.css`, `data.js`, `i18n.js`, `index.html` and `config.xml` (version only).

### Testing status

Tested in a browser (Chromium) with the launcher's sample apps: move, remove, add and delete on home and in "All Apps". **Not yet tested on a real Samsung TV**; if you try it, please open an issue with your model and the result.

---

## Licencia / License

Este proyecto es un derivado de Free My TV. La licencia del código original debe respetarse: ver [NOTICE.md](NOTICE.md).
<!-- TODO: añade aquí la licencia que corresponda tras revisar la del proyecto original. -->
