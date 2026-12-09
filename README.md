# Directorio MIPYMES Guanabacoa

## Compilación y publicación

Cada push a `main` o ejecución manual de GitHub Actions compila la variante
`release` y publica `app-release-unsigned.apk` como activo de una GitHub Release.

## Importante sobre la firma

La APK se genera sin una clave de firma propia configurada en el proyecto.
Android normalmente exige que una APK esté firmada para instalarla; para instalar
esta versión será necesario firmarla posteriormente con una clave de distribución.
