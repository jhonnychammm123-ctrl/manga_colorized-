# MangaColorizer Beta v0.5 (Android / Kotlin)

Aplicación beta de **uso personal y 100% local (on-device)** para colorear imágenes en blanco y negro usando la paleta de una imagen de referencia a color. No usa APIs externas, no impone límites de cantidad ni filtros de contenido.

## Novedades en v0.5
- **Selector independiente para areolas / rubor (`areolaSwatches`)**: elige entre `Auto`, `Rosa claro`, `Coral`, `Frambuesa`, `Canela` y `Cacao`.
- **Máscara local de gradiente y brillos**: reduce el arrastre de rejas, barrotes y marcos en la fusión de *tiles* y evita el *clipping* rosado en brillos húmedos (`L > 84`).
- **Detección de patrones texturizados (`isTexturedPattern`)**: evita forzar el fondo sobre encajes, tatamis o estampados de alto contraste.
- **Control de croma en `ColorSpace.labToRgbInt`**: limita el radio cromático cuando `baseStrength > 0.85f` para conservar tonos de piel y cabello sin saturación excesiva.

## Cómo compilar en Android Studio
1. Descomprime el proyecto y ábrelo en **Android Studio (Ladybug o superior)**.
2. Sincroniza Gradle (JDK 17, `compileSdk = 35`, `minSdk = 26`).
3. Ejecuta en tu teléfono Android por USB o genera el APK en `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
