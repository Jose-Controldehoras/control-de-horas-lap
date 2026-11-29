# control-de-horas-lap

Datos públicos que descarga la app Control de Horas LAP:

- `data/laboral.json`: SMI, tabla salarial del convenio y avisos oficiales.
- `data/convenio_frutas_granada.json`: texto del convenio, por artículos.
- `data/avisos_app.json`: «Noticias de la app» (pestaña Convenio, desde la 1.2.11). Cada noticia:
  `id` y `title` obligatorios; `text`, `publishedAt` (AAAA-MM-DD, una fecha futura espera), `until` (último día que se ve),
  `url`, `important` (abre una ventana una vez) y `minVersionCode` / `maxVersionCode` (0 = sin límite).
- `data/noticias.json`: noticias de respaldo, por si la app no puede leerlas de X.
- `POLITICA_PRIVACIDAD.md` y `TERMINOS_SERVICIO.md`: política de privacidad y términos (enlazados desde Google Play).
- `foreground-service-demo.mp4`: vídeo del aviso por movimiento (declaración de Google Play).

## Quién actualiza estos datos

Los robots que los mantienen al día están en un repositorio privado y escriben aquí con una clave
de despliegue. En este repositorio solo están los datos que lee la app.
