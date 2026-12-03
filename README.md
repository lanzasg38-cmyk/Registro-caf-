# Control de Cortadores de Café

Aplicación web estática en un solo archivo (`index.html`) para registrar cortes diarios de café, calcular pagos de forma automática y exportar los datos a CSV.

## Funciones principales
- **Cálculo automático:** multiplica la cantidad cortada por la tarifa por unidad en tiempo real y actualiza los totales generales.
- **Guardado local:** almacena los registros y la tarifa en el navegador (`localStorage`) sin necesidad de base de datos ni servidor.
- **Búsqueda y filtro:** permite filtrar el historial por nombre del cortador, lote o fecha.
- **Exportación a CSV:** descarga un archivo compatible con hojas de cálculo (como Excel o WPS Office).

## Archivos del proyecto
- `index.html`: interfaz, estilos y lógica de cálculo/almacenamiento.
- `README.md`: documentación y guía de uso.

## Cómo usar y publicar
1. Abre `index.html` directamente en cualquier navegador web para usarlo de forma local.
2. Para publicarlo en línea, sube `index.html` (y este `README.md`) a un servicio de alojamiento estático como GitHub Pages, Cloudflare Pages o Vercel.

## Nota sobre los datos
Los registros se guardan en el navegador del dispositivo utilizado. Realiza exportaciones CSV periódicas como respaldo.
