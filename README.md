# antonio-diaz-fotografo
Página web de Antonio Díaz Fotógrafo — sesiones y eventos en Estación Catorce, S.L.P.

## Galería de cliente (tipo Pixieset, sin contraseña)

Ejemplo: `galeria.html?entrega=ejemplo`

Para crear una entrega nueva:

1. Convierte las fotos a WebP ligero (lado largo 1600 px, calidad 80, sin EXIF) y súbelas a `entregas/<nombre>/` — por el conector van envueltas en SVG, igual que en `fotos/`.
2. Crea `entregas/<nombre>/galeria.json` copiando `entregas/ejemplo/galeria.json` y cambia `cliente`, `fecha`, `portada` y la lista `fotos` con las rutas de esa entrega.
3. Manda al cliente el enlace `galeria.html?entrega=<nombre>`.

También funciona sin carpeta, directo por parámetros:
`galeria.html?cliente=Nombre&fecha=18+de+diciembre&fotos=fotos/una.svg,fotos/otra.svg`

Nota: el repositorio es público y la galería no lleva contraseña; cualquiera con el enlace puede verla y descargar las fotos. No subas ahí entregas que el cliente no quiera públicas.
