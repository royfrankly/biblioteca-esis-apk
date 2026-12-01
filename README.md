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

## Checklist de sustentación (objetivo: 20/20)

Sigue este orden durante la evaluación presencial. Marca cada casilla cuando ya
la hayas **mostrado y explicado**. Los puntos son los de la rúbrica de la
Guía de Laboratorio 08.

### 0. Preparación antes de que llegue el docente (sin puntaje directo)

- [ ] Ejecuta `flutter pub get`, `flutter analyze --no-pub lib` (sin errores) y
      `flutter run -d chrome --web-port 7357`.
- [ ] Comprueba que tu cuenta tenga unos 20 libros reales, con categorías y
      cantidades variadas. Agrega los que falten con **Nuevo libro** e incluye
      un libro con `cantidad: 0` para la prueba del Ejercicio 04.
- [ ] Ten listos los PDF exportados para la revisión y, si harás la parte
      móvil, un Android autorizado con el APK v1.4.0 instalado.
- [ ] Ten tu URL HTTPS y tu token a mano, pero **no los muestres ni los
      entregues**: el token solo vive en la cabecera
      `Authorization: Bearer <token>` y nunca debe aparecer en un PDF.

### 1. Introducción y arquitectura (guion de 30 segundos)

- [ ] Abre la app en Chrome: muestra el logo, **Conectar VPS**, el cambio de
      modo claro/oscuro y que aparece **Remoto** después de conectar.
- [ ] Pulsa **Actualizar** y di que el PDF es una **instantánea** del catálogo
      ya cargado en memoria: no consulta MySQL directamente ni modifica la API.
- [ ] Explica el recorrido completo:
      `MySQL → GET /libros + token → CatalogoApi.cargar() → List<Libro> →
      libros.map((l) => l.toJson()).toList() → funciones de reportes →
      pw.Document → pdf.save() → Uint8List → PdfPreview → imprimir/exportar`.
- [ ] Menciona que se usa `libros` completo (no `librosFiltrados`) en los
      reportes general, estadístico y por categoría.

### 2. Ejercicio 01 — Reporte general en Chrome (3 puntos)

- [ ] Pulsa **Reporte general** y muestra el encabezado con logo, la fecha,
      `Registros: N`, la tabla ID / Título / Autor / Categoría / Ejemplares y
      el pie `Página X de Y`.
- [ ] Exporta o imprime el PDF, ábrelo y contrasta 2 o 3 filas con el catálogo
      (1 punto: datos reales; 1 punto: tabla y encabezado; 1 punto: visualización
      y exportación).
- [ ] Explica `campo()` (`toString().trim()` y `'-'` si está vacío),
      `fechaReporte()`, `toJson()` (`{...datos, 'id_libro': id}` sin tocar el
      modelo) y que `PdfGoogleFonts.notoSans*` asegura los acentos.
- [ ] Di que `pw.MultiPage` pagina automáticamente y repite `header` y
      `footer`, y que `pdf.save()` devuelve el `Uint8List`.
- [ ] Muestra el árbol de widgets de la pantalla:
      `VistaReporte → Scaffold → AppBar(Text) → PdfPreview`.

### 3. Ejercicio 02 — Ficha bibliográfica individual en Chrome (3 puntos)

- [ ] Expande un libro con `ExpansionTile` → **Ver ficha** → **Generar ficha
      PDF**. Repite con un libro distinto para probar que la ficha cambia
      (1 punto: selección correcta; 1 punto: atributos y diseño; 1 punto:
      visualización y exportación).
- [ ] Exporta una de las dos fichas y verifica que los campos opcionales vacíos
      (ISBN o año) salgan como `-` y nunca como `null`.
- [ ] Explica que aquí se usa `pw.Page` (una sola página, contenido corto) y
      no `pw.MultiPage`, y que el bloque `pw.Container` con
      `PdfColors.blueGrey100` diferencia el título.
- [ ] Muestra la jerarquía del documento: `pw.Page → pw.Column → pw.Image/Text/
      Divider → pw.Container → for (entradas) pw.Padding(pw.Text) → pw.Center
      → pw.BarcodeWidget → pw.Text(fecha)`.

### 4. Ejercicio 03 — Reporte filtrado por categoría en Chrome (3 puntos)

- [ ] Pulsa **Reporte por categoría**, elige una categoría y muestra que el
      título incluye el nombre, que cambia `Registros: N` y que todas las
      filas son de esa categoría (1 punto por cada criterio).
- [ ] Cierra el diálogo sin elegir nada y comprueba que **no se genera** ningún
      reporte.
- [ ] Repite con una segunda categoría y exporta uno de los dos PDF.
- [ ] Explica que las categorías salen de los datos reales con
      `datos.map(...).toSet().toList()..sort()` (no de una lista inventada) y
      que el filtro es `datos.where((l) => campo(l, 'categoria') == categoria)
      .toList()`; esa lista filtrada es la única que se pasa a
      `reporteGeneral`.

### 5. Ejercicio 04 — Reporte estadístico en Chrome (3 puntos)

- [ ] Pulsa **Reporte estadístico** y muestra `Registros: N`,
      `Total de ejemplares: M` y la tabla Categoría / Registros / Ejemplares
      con la fila `TOTAL` (1 punto por cálculo, 1 por agrupación, 1 por
      reporte y exportación).
- [ ] Exporta el PDF y comprueba que la suma de la columna *Registros* sea
      `datos.length` y la de *Ejemplares* sea `total`.
- [ ] Explica los dos mapas `registros` y `ejemplares`, que se llenan con
      `registros[c] = (registros[c] ?? 0) + 1` y
      `ejemplares[c] = (ejemplares[c] ?? 0) + (int.tryParse(...) ?? 0)`, y que
      las categorías se ordenan con `..sort()`.
- [ ] Demuestra el caso del libro con `cantidad: 0`: **sí cuenta como registro**
      pero **suma cero ejemplares**.
- [ ] Recalca que no se envía nada a un servicio adicional: todo se calcula en
      el cliente con los datos de `GET /libros`.

### 6. Mejora / widget investigado (4 puntos de investigación + 1 punto extra de presentación)

- [ ] Elige **una** mejora para explicar en profundidad (la guía pide una sola;
      aquí tienes dos implementadas, puedes mencionar la segunda como extra):
      - **QR del identificador:** resuelve que se pueda identificar un ejemplar
        escaneando la ficha sin transcribir el `id_libro`. Componente
        `pw.BarcodeWidget` con `pw.Barcode.qrCode()`, `data:
        campo(libro, 'id_libro')`, `width/height: 80`, `drawText: false`. Está
        en `fichaBibliografica()` de `lib/reportes.dart`. No se instaló ningún
        paquete nuevo.
      - **Logotipo institucional:** resuelve identificar visualmente la
        procedencia del documento. `logoReporte()` carga
        `assets/logo_esis.png` con `rootBundle.load()` y devuelve
        `pw.MemoryImage`; `pw.Image` lo dibuja a 48×48 en los encabezados y
        56×56 en la ficha. El asset está registrado en `pubspec.yaml`.
- [ ] Explica **qué problema resuelve**, los **parámetros principales** y la
      **ubicación exacta del código** (archivo y función).
- [ ] Muestra la jerarquía de componentes `pw` correspondiente (no hay widget
      Flutter nuevo, la pantalla sigue siendo
      `VistaReporte → Scaffold → PdfPreview`).
- [ ] Recuerda que se ejecutó `flutter analyze --no-pub lib` sin problemas.

### 7. Ejecución en Android / iOS (4 puntos)

- [ ] Muestra `flutter devices` y explica que basta una plataforma; comprueba
      que `android/app/src/main/AndroidManifest.xml` declare
      `<uses-permission android:name="android.permission.INTERNET" />` **fuera**
      de `<application>`.
- [ ] Instala el APK v1.4.0 desde el enlace de descarga (o compila con
      `flutter run -d ID_DISPOSITIVO`) y conecta al VPS con tu token.
- [ ] Pulsa **Actualizar** y demuestra los cuatro reportes en el móvil:
      general, ficha individual, filtrado por categoría y estadístico
      (1 punto por cada uno).
- [ ] En la ficha, escanea el QR con otro dispositivo y comprueba que el
      contenido coincide con el campo **Código**; repite con otro libro.
- [ ] Usa la opción de exportación/compartir del sistema y abre el PDF
      resultante.

### 8. Investigación adicional en móvil (4 puntos)

- [ ] Explicación del componente elegido (1 punto): problema, parámetros y
      por qué no requirió otro paquete.
- [ ] Implementación (1 punto): señala la función y las líneas en
      `lib/reportes.dart`.
- [ ] Funcionamiento en móvil (1 punto): el QR cambia de libro en libro o el
      logo aparece en todos los reportes y en el icono de la app.
- [ ] Explicación del código y la jerarquía (1 punto):ábol `pw` dibujado en el
      paso 6.

### 9. Cierre: preguntas de análisis y entregables

- [ ]_widget Flutter vs componente `pw`: widgets = interfaz, `BuildContext` y
      estado; `pw.*` = instrucciones de dibujo del PDF, sin contexto.
- [ ] `pw.Page` vs `pw.MultiPage`: una página fija frente a paginación
      automática con `header`/`footer` repetidos.
- [ ]¿Por qué actualizar antes del reporte? Porque el PDF es la lista `libros`
      en memoria; `Actualizar` vuelve a ejecutar `GET /libros`.
- [ ] Registro vs ejemplar: un libro es una fila; `cantidad` es el número de
      unidades disponibles.
- [ ]¿Por qué no tocar la API REST? Porque `toJson()` y `pdf.save()` generan
      todo en el cliente; no hay endpoints nuevos.
- [ ]¿Cómo se evita mezclar categorías? Con `toSet()` para obtener las
      reales, `where()` para filtrar y cerrar el diálogo sin selección.
- [ ] Entrega final: un único proyecto con `lib/`, `pubspec.yaml` y los PDF
      generados; **sin tokens ni contraseñas** en archivos ni reportes.
