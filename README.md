# KAIZEN 8.0 · Neko Edition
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
- index.html: documento y políticas de seguridad.
- style.css: tema, componentes, adaptación móvil y animaciones.
- app.js: pantallas, lógica, ilustraciones originales de Neko, IndexedDB y migración.
- sw.js: caché de recursos estáticos para uso sin conexión.
- manifest.json e iconos: instalación PWA.
Sin dependencias de red externas.

## Validación
Verificada la sintaxis de JavaScript y la lógica de datos mediante pruebas de Node (migración, contador de series, configuración por serie, persistencia simulada, recuperación de errores, plantillas de las pantallas, calendario y ciclo de frases). La ejecución real con Chromium/Playwright y la instalación Android aún requieren una prueba: el navegador del entorno de desarrollo no incluía su binario ejecutable.
