# Ruta de trabajo — Editor de fotos

## Referencia

- Versión de partida: `hdr49`, commit `435ca6f6c99af03b1baccef92f6d6a91521a77c2`.
- El nuevo repositorio conserva el historial importado y tiene la rama `baseline/hdr49` fijada a ese commit.
- El trabajo de validación se prepara en `work/hdr-validation`.

## Muestras visuales

Las imágenes de referencia siguen en el repositorio privado `Pillopips/muestras-vsco`; no se copian a este repositorio público.

El conjunto contiene cuatro grupos de tres exportaciones de VSCO: HEIC sin filtro, HEIC P5 HDR y JPG P5 SDR. La primera revisión de metadatos encontró un par de HEIC con contenido idéntico. Ese par queda pendiente de verificar antes de contarlo como dos referencias distintas.

## Fases

1. **Auditar las muestras:** comprobar emparejamiento, dimensiones, orientación, espacio de color, metadatos y mapa de ganancia de cada archivo.
2. **Reproducir la exportación actual:** usar las mismas fotos y el mismo P5 en la app de referencia, generando sus resultados SDR y HDR.
3. **Comparar por separado SDR y HDR:** medir la fidelidad del P5 en SDR; después comparar la base y el mapa de ganancia HDR, incluidos tonos de piel y luces.
4. **Validar generalización y rendimiento:** reservar muestras para comprobar que los ajustes sirven en más de una foto; medir fluidez, exportación y el límite actual de 16 MP en iPhone.
5. **Implementar a partir de los resultados:** mantener la comparación reproducible y revisar la compilación de iOS/Android antes de publicar.

## Criterio de avance

Cada cambio se hace en este repositorio, conservando `baseline/hdr49` como referencia. Las fotos y sus resultados privados permanecen en el repositorio de muestras.
