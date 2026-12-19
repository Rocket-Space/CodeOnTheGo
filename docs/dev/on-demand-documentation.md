# Documentación bajo demanda

Estado: plan concreto, no implementado.

## Situación actual

- `documentation.db` no está en git: se descarga en tiempo de build desde
  `https://dev-assets.appdevforall.org` (assets debug) o desde
  `assets/release/common/database/documentation.db.br` (release).
- `app/build.gradle.kts:772` ya consulta información del `documentation.db`
  remoto durante el build.
- `SplitAssetsInstaller` instala los assets en runtime.
- El APK release actual pesa 831 MB; `documentation.db.br` son 284 MB.

## Cambio propuesto

1. Quitar `documentation.db.br` de `releaseAssets` en `app/build.gradle.kts`.
2. Añadir un instalador de documentación en runtime con la misma abstracción
   `Asset`/`DevAssetsDownloadTask`:
   - URL HTTPS fija + SHA-256 anclado en el APK.
   - Descarga a `.part`, reanudable con `Range`, reintentos con backoff.
   - Verificación del hash y `rename` atómico.
   - Comprobación de espacio libre y estados persistidos
     (no instalado / descargando / verificado / fallido).
3. Pantalla en Ajustes "Componentes": documentación, símbolos JVM y demás
   packs opcionales con tamaño, estado e instalar/eliminar.
4. El core debe arrancar sin red: si falta la documentación, la IDE funciona y
   la sección de docs muestra "instalar" en lugar de fallar.

## Motivo para no implementarlo aún

Requiere compilar y probar en el dispositivo (CI ~20 min por iteración). No se
ha hecho ningún cambio de código sin validación.
