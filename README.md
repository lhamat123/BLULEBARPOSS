# BulevarPOS · Página de presentación

Página web (una sola página, sin servidor) que presenta **BulevarPOS**: la app para llevar ventas, compras, inventario, caja y ganancia real, sin internet.
Los productos, precios y fotos de ejemplo son los de la tienda **KIZZ Villa Nueva**.

Las versiones de la app (APK) **no se guardan en el código**: se publican como *Releases* de GitHub (ver más abajo).

---

## Contenido del repositorio

```
/
├── index.html      ← la página completa (estilos y código dentro)
├── img/            ← fotos reales de los productos (2000.jpg, 2003.jpg …) y logo.png
└── README.md       ← este archivo
```

`index.html` y la carpeta `img/` deben ir **juntas** y en la raíz del repositorio.

---

## 1. Alojar la página (GitHub Pages, gratis)

1. Crea un repositorio nuevo en GitHub (por ejemplo `bulevarpos`). Debe ser **público** (Pages en repos privados exige un plan de pago).
2. Sube `index.html`, `README.md` y la carpeta `img/` a la raíz.
   - Desde la web: **Add file → Upload files**, arrastra todo y pulsa **Commit changes**.
3. Ve a **Settings → Pages**.
4. En **Build and deployment**: *Source* = **Deploy from a branch**, *Branch* = **main**, carpeta **/ (root)** → **Save**.
5. Espera 1–2 minutos. Tu página quedará en:

   `https://lhamat123.github.io/BLULEBARPOSS/`

Cada vez que subas un cambio a `main`, la página se actualiza sola.

---

## 2. Ajustes que puedes cambiar en `index.html`

Abre el archivo y busca estas líneas (están marcadas con `▼`):

| Qué | Dónde buscar | Valor actual |
|---|---|---|
| WhatsApp que recibe las solicitudes | `const WA='…'` | `5358024452` (código de país + número, sin `+` ni espacios) |
| Precio de la licencia | `const PRECIO='…'` | `'$27 USD'` (si lo dejas vacío muestra «Consulta el precio») |
| Vista previa al compartir el enlace | `og-image.jpg` (ya incluida, 1200×630) | Se usa en `og:image` y `twitter:image`. Para cambiarla, sustituye el archivo por otro del mismo tamaño y mismo nombre. |
| Enlace de descarga de la APK | `const APK='…'` | `https://github.com/lhamat123/BLULEBARPOSS/releases/latest` (lleva siempre a la última versión publicada) |
| Capturas reales de la app | `const SHOTS={…}` | vacío (usa las réplicas interactivas) |

Los botones de WhatsApp envían una solicitud formal ya redactada, con el nombre y el **código de desbloqueo** que el cliente escribe en el recuadro «Para pedir tu clave».

---

## 3. Publicar versiones de la APK (Releases)

Un *Release* es una versión con nombre (por ejemplo `v1.0.0`) a la que se adjunta el archivo `.apk`. Así cada versión queda guardada y descargable, sin llenar el repositorio.

### Antes de empezar
- Usa **siempre el mismo nombre de archivo** para la APK en cada versión, por ejemplo `BulevarPOS.apk`. Así el enlace de «última versión» nunca cambia.
- Firma todas las versiones con **la misma clave (keystore)**. Si cambias de clave, Android no dejará actualizar encima de la versión instalada.
- Guarda tu keystore y su contraseña en un lugar seguro y **fuera del repositorio**.
- Aumenta el `versionCode` y el `versionName` de la app en cada versión nueva.

### Opción A · Desde la web de GitHub
1. En tu repositorio, entra en **Releases** (columna derecha) → **Draft a new release**.
2. **Choose a tag**: escribe `v1.0.0` y elige *Create new tag on publish*.
3. **Release title**: `BulevarPOS 1.0.0`.
4. En la descripción, escribe qué cambió (novedades, correcciones).
5. En **Attach binaries**, arrastra `BulevarPOS.apk` (cada archivo puede pesar hasta 2 GB).
6. Pulsa **Publish release**.

Para la siguiente versión repite los pasos con `v1.0.1`, `v1.1.0`, etc.

### Opción B · Con la línea de comandos (`gh`)
```bash
gh release create v1.0.0 BulevarPOS.apk \
  --title "BulevarPOS 1.0.0" \
  --notes "Primera versión."
```
Para subir una versión nueva:
```bash
gh release create v1.0.1 BulevarPOS.apk --title "BulevarPOS 1.0.1" --notes "Correcciones."
```

### Enlaces de descarga
- **Siempre la última versión** (el que debes poner en tu página o enviar a clientes):

  `https://github.com/lhamat123/BLULEBARPOSS/releases/latest/download/BulevarPOS.apk`

- Una versión concreta:

  `https://github.com/lhamat123/BLULEBARPOSS/releases/download/v1.0.0/BulevarPOS.apk`

- Lista de todas las versiones:

  `https://github.com/lhamat123/BLULEBARPOSS/releases`

> Para que cualquiera pueda descargar sin iniciar sesión, el repositorio tiene que ser **público**.

### Instalar en el teléfono
Al abrir la APK, Android pedirá permitir «instalar apps de fuentes desconocidas» para el navegador o el gestor de archivos que se use. Es normal para APK que no vienen de Play Store.

---

## Flujo recomendado para cada versión nueva

1. Genera y firma la APK nueva (misma keystore, `versionCode` mayor).
2. Renómbrala a `BulevarPOS.apk`.
3. Crea el Release con la etiqueta nueva (`v1.0.1`…) y adjunta la APK.
4. Comprueba que el enlace `releases/latest/download/BulevarPOS.apk` baja la versión nueva.
5. Si cambiaste la página, sube `index.html` a `main`.
