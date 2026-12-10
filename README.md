# KAIZEN 9.0 · Neko Edition
PWA en español, sin librerías externas, sin cuentas, sin servidor de datos y sin analítica.

## Actualización por GitHub Pages
1. Antes de actualizar, abre tu versión anterior y exporta una copia JSON desde Ajustes.
2. Descomprime este archivo. Sube el contenido (no el ZIP ni la carpeta) a la raíz del mismo repositorio GitHub.
3. Confirma los cambios. Espera al despliegue de Pages. Abre la misma URL HTTPS en Chrome.
4. Si todavía aparece la versión anterior, cierra y vuelve a abrir la app o recarga la página. La nueva versión del service worker elimina las cachés antiguas de KAIZEN cuando se activa. Evita borrar los datos del sitio.
5. En una instalación nueva, usa la opción Instalar aplicación/Añadir a pantalla de inicio de Chrome.

## Datos
La aplicación guarda las rutinas, registros, notas y fotos en IndexedDB. Intenta migrar el almacenamiento local de v7 la primera vez que se abre con el mismo origen. Una vez guardada la migración elimina la clave antigua. Si cambias de origen o navegador, importa tu copia previa. El JSON de copia incluye las fotos: guárdalo de forma privada. Borrar datos del navegador puede eliminar todo el diario.
Las 365 frases mantienen su orden de barajado previo si existe.
No se incluyen objetivos de pérdida de peso ni comparaciones corporales. El diario permite notas y recuerdos libres; el progreso de entrenamiento muestra solo registros realizados.

## Desarrollo
Sirve la carpeta desde un servidor HTTP local o HTTPS (no abras index.html mediante file:// para probar el almacenamiento y el modo sin conexión).
- index.html: documento autónomo con todo el código y estilos necesarios para iniciar la app, y políticas de seguridad.
- style.css: código fuente de estilos incluido como referencia. El navegador usa la copia integrada en index.html.
- app.js: código fuente de la lógica incluido como referencia. El navegador usa la copia integrada en index.html.
- sw.js: caché de recursos estáticos para uso sin conexión.
- manifest.json e iconos: instalación PWA.
Sin dependencias de red externas.

## Validación
Verificada la sintaxis de JavaScript y la lógica de datos mediante pruebas de Node (migración, contador de series, configuración por serie, persistencia simulada, recuperación de errores, plantillas de las pantallas, calendario y ciclo de frases). La ejecución real con Chromium/Playwright y la instalación Android aún requieren una prueba: el navegador del entorno de desarrollo no incluía su binario ejecutable.

## Corrección 8.1
Ante la pantalla bloqueada, esta versión elimina la dependencia de cargar por separado app.js y style.css. Cambia la versión de caché y muestra un error si el almacenamiento no responde. El modo temporal no escribe en el diario permanente.
Pruebas simuladas de inicio: migración, apertura de datos existentes, IndexedDB bloqueado y vista temporal. No se pudo comprobar el navegador real en este entorno.

## Corrección 8.2
Se ha corregido la colisión del nombre de la función top con la propiedad reservada window.top. Todo el código de la aplicación se ejecuta en una función privada. Se actualiza el hash CSP y la versión de caché. Los datos se mantienen en el mismo IndexedDB.

## Versión 9.0 — Rediseño visual
Base: versión 8.2. Se mantiene la lógica, layout y base IndexedDB. Nuevos estilos, mascota de Twemoji adaptada y animada, iconos de instalación y caché v90. Véase CREDITS.md para atribución.
Validación de esta edición: sintaxis JS y hashes CSP; pruebas visuales con Chromium mediante modo temporal de la aplicación (el servidor HTTP local está bloqueado por el entorno). La persistencia real, caché offline y actualización sobre Android/GitHub Pages no se han probado en este entorno. Exporta una copia privada antes de actualizar y no borres los datos del sitio.
