# InmoAudit — MVP 0.2
Aplicación estática de auditoría de viviendas entre medianeras. Sin dependencias ni servidor.

## Publicar
1. Crear repositorio público `inmo-audit` en GitHub.
2. Subir el contenido de esta carpeta a la raíz del repositorio (no la carpeta contenedora).
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Abrir la URL que muestra Pages. En Android Chrome, menú → instalar aplicación o añadir a pantalla de inicio.

## Datos
LocalStorage, por navegador y origen. Exportar JSON periódicamente. No subir copias con datos personales al repositorio público. Importar sustituye los expedientes con confirmación. Sin sincronización ni cifrado propio. El modo offline requiere primera visita online y caché instalada. No guarda fotos en esta versión.

## Alcance
Fichas múltiples, checklist de siete ámbitos, simulación hipotecaria, gastos e ITP editable, comparativa, bloqueantes, exportación JSON y texto. El ITP inicial es un supuesto editable; verificar con ATV. No constituye tasación ni evaluación profesional. No se incluyen aún matriz ponderada, comparador de ofertas, IndexedDB ni fotos. No se ha probado instalación en dispositivo real.

## Prueba local
`python3 -m http.server 8000` desde esta carpeta y abrir http://localhost:8000. Para validar sintaxis: `node --check app.js && node --check sw.js`.

## M00 — Notas y planificación (V0.2)
Notas globales o vinculadas a inmuebles, categorías, búsqueda, fijación, tareas editables, plantillas, navegación a módulos y TXT. Los enlaces no trasladan automáticamente datos al expediente. El JSON V2 incluye notas; la importación V1 conserva notas existentes (revisar vínculos si se sustituyen inmuebles). Mantener la misma URL para conservar datos. Antes de actualizar, exportar una copia V1. Los datos no se sincronizan entre dispositivos. Validación sintáctica realizada; pruebas en navegador y PWA pendientes por restricciones del entorno.

## V0.3 — Evidencias fotográficas
Nueva pestaña Evidencias, adjuntos por comprobación y nota, portada en Ficha, cámara/importación, compresión JPEG y original JPG/PNG/WebP (30 MB por archivo). IndexedDB local. Las fotos de expedientes eliminados se conservan; el filtro Sin vínculo permite recuperar las que ya no tienen expediente ni nota. Las notas globales muestran sus propios adjuntos. No hay sincronización entre dispositivos.

Usa **Copia completa** y **Restaurar completa** para incluir las imágenes en JSON v3 (base64; límite de 250 MB de binarios). Exportar/Importar anteriores solo incluyen fichas y notas: no son una copia de fotografías. Restaurar completa sustituye todos los registros; guarda una copia previa. El formato ZIP de copias se aplaza. El ZIP de distribución solo contiene el código.

Pruebas: sintaxis JS y manifiesto; comprobar cámara, galería, persistencia, restauración y PWA en navegador real antes de depender de la versión. No subir copias personales a GitHub.
