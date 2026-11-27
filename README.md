# Biblioteca ESIS — APK v1.0.0

APK de liberación de la app **Biblioteca ESIS** (Guías 07 y 08 de Ingeniería Web y Aplicaciones Móviles, UNJBG).

## Descarga

Descarga `biblioteca_esis-v1.0.0.apk` desde la sección **Releases** de este repositorio.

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

El token se solicita en tiempo de ejecución: **no está incluido en el APK ni en los reportes**.

## Compilación

Generado con Flutter 3.47.9 (Dart 3.13.7), `flutter build apk --release`.
El manifiesto incluye el permiso `android.permission.INTERNET`.
