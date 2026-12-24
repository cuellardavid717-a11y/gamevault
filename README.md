# GameVault (versión estática, sin login)

Sitio de cristal líquido para listar y alojar enlaces y archivos de juegos. Funciona en PC y Android, sin cuentas ni servidor.

## Publicar gratis en GitHub Pages

1. Crea una cuenta en github.com y un repositorio **público** nuevo (por ejemplo `gamevault`).
2. Sube todo el contenido de esta carpeta (`index.html`, `games.json`, `.nojekyll`, `README.md`).
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. En 1–2 minutos tu sitio estará en `https://TU-USUARIO.github.io/gamevault/`.

## Añadir juegos

**Opción A: desde el sitio (rápido).** Pulsa «＋ Añadir juego». Se guarda en tu navegador. Luego **⋯ → Exportar games.json** y reemplaza `games.json` en el repositorio para que lo vea todo el mundo.

**Opción B: editando `games.json` a mano.** Ejemplo:

```json
[
  {
    "id": "mi-juego",
    "title": "Mi Juego",
    "description": "Un juego genial.",
    "category": "Arcade",
    "type": "link",
    "url": "https://tu-usuario.itch.io/mi-juego",
    "cover": "https://ejemplo.com/portada.jpg",
    "platforms": ["PC", "Android"],
    "tags": ["indie", "2d"],
    "date": 1766600000000
  }
]
```

Tipos (`type`): `link` (abre un enlace), `file` (descarga un archivo) y `html5` (se juega dentro de la página).

## Alojar los archivos de los juegos

- **Juegos HTML5:** crea una carpeta `games/mi-juego/` en el repositorio con su `index.html` y usa `games/mi-juego/index.html` como URL. Se juegan directo en la página.
- **APK / ZIP / EXE:** el límite de GitHub es 100 MB por archivo en el repositorio. Para archivos grandes usa **Releases** (hasta 2 GB por archivo): repositorio → Releases → Draft a new release → adjunta el archivo → copia el enlace de descarga y úsalo como URL.
- **Alternativas:** itch.io, Google Drive, Mega o MediaFire como enlaces externos.

## Notas

- Aloja solo juegos propios o con permiso de su autor.
- Los juegos añadidos desde el sitio sin exportar solo los ves tú, en ese navegador.
- Blogger no es buena opción para esto: no permite subir carpetas ni archivos propios, y el sitio necesita leer `games.json`. GitHub Pages es lo más sencillo y gratuito.
