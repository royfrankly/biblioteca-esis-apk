# Biblioteca ESIS — APK

APK de liberación de la app **Biblioteca ESIS** (Guías 07 y 08 de Ingeniería Web y Aplicaciones Móviles, UNJBG).

## Descarga

**Enlace único (siempre la última versión):**

https://github.com/royfrankly/biblioteca-esis-apk/releases/latest/download/biblioteca_esis-latest.apk

Página de releases: https://github.com/royfrankly/biblioteca-esis-apk/releases/latest

La versión actual es **v1.4.0**: logo como icono de Android y en el encabezado, reportes PDF con QR y logotipo, y opción para guardar la URL y el token del VPS en el dispositivo.

## Instalación en Android

1. Descarga el APK en el teléfono.
2. Activa **Instalar aplicaciones desconocidas** para el navegador o gestor de archivos que uses.
3. Abre el APK y pulsa **Instalar**.

Si ya tenías instalada una versión anterior firmada con otra clave, desinstálala primero.

## Uso

1. Abre la app.
2. Pulsa **Conectar VPS** e ingresa la URL HTTPS y tu token individual de la API.
3. Pulsa el botón de actualizar para cargar tu catálogo.
4. Desde el catálogo puedes generar:
   - **Reporte general**
   - **Reporte por categoría**
   - **Reporte estadístico**
5. Expande un libro y pulsa **Ver ficha** para abrir `DetallePage`; allí está **Generar ficha PDF**.
6. La ficha incluye un código QR con el `id_libro`; escáneal para comprobar que coincide con el campo **Código**.
7. Los reportes muestran el logotipo institucional en el encabezado (o al inicio de la ficha).
8. Si marcas **Guardar credenciales en este dispositivo**, la URL y el token se restauran automáticamente al abrir la app. Si no marcas la casilla, se borran.

El token se solicita en tiempo de ejecución: **no está incluido en el APK ni en los reportes**.

## Compilación

Generado con Flutter 3.47.9 (Dart 3.13.7), `flutter build apk --release`.
El manifiesto incluye el permiso `android.permission.INTERNET`.

## Checklist de sustentación (20/20)

- [ ] **Mostrar web:** abrir Chrome, conectar VPS, actualizar catálogo.
- [ ] **Decir:** recorrido `GET /libros → toJson() → pw.Document → pdf.save() → PdfPreview`; el PDF es una instantánea, no toca MySQL ni la API.
- [ ] **Hacer:** Reporte general → exportar. **Decir:** encabezado, tabla, `MultiPage`, `campo()`, fuentes Noto Sans (acentos).
- [ ] **Hacer:** expandir libro → Ver ficha → Generar ficha PDF (otro libro) → exportar. **Decir:** `pw.Page` ≠ `pw.MultiPage`; campos vacíos = `-`.
- [ ] **Hacer:** Reporte por categoría (dos categorías + cerrar sin elegir) → exportar. **Decir:** categorías reales con `toSet()`, filtro con `where()`.
- [ ] **Hacer:** Reporte estadístico → exportar. **Decir:** registros vs ejemplares; `cantidad: 0` cuenta como libro pero suma 0; fila `TOTAL`.
- [ ] **Mostrar móvil:** Android, los 4 reportes, escanear QR, compartir PDF. **Decir:** QR = `id_libro` con `pw.BarcodeWidget` (80×80, `drawText: false`); logo = `pw.MemoryImage` (extra).
- [ ] **Cerrar:** responder las 6 preguntas; entregar proyecto + PDFs, **sin token**.
