# Pasaje de stock

**Herramienta web para registrar movimientos de mercadería y controlar la calidad de catálogos.**

El proyecto organiza la captura de artículos, cantidades y ubicaciones para reducir tareas manuales y preparar información estructurada para un flujo de inventario.

## Funcionalidades

- Importación de catálogos Excel (`.xlsx`, `.xls`) y detección de encabezados.
- Búsqueda de artículos por SKU, nombre y, cuando está disponible, código de barras.
- Registro de cantidades y ubicaciones, con fotografía opcional.
- Detección de SKUs o códigos con conflictos y artículos no encontrados.
- Historial de pasajes y control de estado.
- Exportación del pasaje a TXT y del reporte de errores a Excel.

## Tecnologías

HTML5 · CSS3 · JavaScript · SheetJS (XLSX) · localStorage

La lógica se ejecuta en el navegador; no requiere una base de datos externa. La lectura de códigos mediante cámara depende de las capacidades del navegador y del dispositivo.

## Cómo probarla

1. Clonar o descargar este repositorio.
2. Abrir `index.html` en un navegador moderno, preferiblemente desde un servidor local (`python -m http.server 8000`).
3. Crear un Excel de prueba con columnas `SKU`, `Nombre` y, opcionalmente, `Código de barras`.
4. Cargarlo o utilizar el modo manual, registrar artículos y cantidades, finalizar una pasada y exportar los resultados.

Para una demostración, utilizar un catálogo inventado y no datos de una empresa, credenciales ni fotos reales de inventario.

## Competencias demostradas

Importación y transformación de datos, validación, detección de duplicados, control de inventario, trazabilidad y exportación de reportes.

## Estado

Proyecto web existente. Próximas mejoras propuestas: datos de prueba reproducibles, pruebas de validación, modularización y revisión de privacidad antes de utilizarlo como demostración pública.
