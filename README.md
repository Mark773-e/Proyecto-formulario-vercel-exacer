# Simulador EXACER

Aplicación estática HTML, CSS y JavaScript preparada para Vercel.

## Banco de reactivos
Se incorporaron los 100 reactivos del documento EXAMEN EXACER DICIEMBRE 2026, distribuidos en ocho áreas. Las expresiones matemáticas que aparecen en el documento se incorporaron como texto.

**Clave de respuestas:** el documento original tenía todas las casillas sin marcar. Para habilitar la calificación automática se asignaron respuestas inferidas a partir de los enunciados y opciones. No se recibió una clave oficial. Revisa la clave antes de usar el simulador como evaluación formal, especialmente los reactivos matemáticos 1, 3, 8, 9 y 13 y el reactivo 47.

## Archivos
- `index.html`: interfaz.
- `css/estilos.css`: estilos responsivos.
- `js/preguntas.js`: 100 reactivos y clave asignada.
- `js/simulador.js`: lógica del examen.

## Probar
Abre `index.html` o ejecuta `python -m http.server 8000` desde esta carpeta y visita `http://localhost:8000`.

## Vercel
Sube esta carpeta a GitHub o utiliza Vercel Drop. Selecciona `Other` si solicita framework. No necesitas Build Command ni Output Directory.

## Almacenamiento
El progreso se guarda en `localStorage` del navegador y dispositivo del alumno. No hay base de datos ni envío de resultados al propietario del sitio.
