<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>App Clima Backend</span></h1><h2><span>Presentación</span></h2><p><span>API de una aplicación de clima inteligente. Django consulta OpenWeather y utiliza Groq para generar recomendaciones a partir de datos meteorológicos reales.</span></p><h2><span>Objetivo</span></h2><p><span>Proporcionar al frontend Angular una respuesta clara y estable con ubicación, clima actual, pronóstico y recomendación, manteniendo privadas las credenciales de los proveedores.</span></p><h2><span>Alcance del primer incremento</span></h2><p><span>Validación de ciudad, resolución geográfica, consulta del clima y pronóstico, generación del mensaje, manejo de errores y publicación en Render. La aplicación no utiliza base de datos, cuentas de usuario ni panel de administración.</span></p><h2><span>Tecnologías</span></h2>

Componente | Tecnología o servicio

Backend | Python y Django

Datos meteorológicos | OpenWeather

Generación de mensajes | Groq

Publicación del backend | Render

Cliente de la API | Angular publicado en Vercel


## Documentación

| Documento | Contenido | Estado |
|---|---|---|
| Documento del proyecto | Descripción, objetivos, alcance, requisitos, arquitectura, riesgos y calidad. | [docx](https://docs.google.com/document/d/1N7LKV4hPhbuIH2VxcnizeKNElBpugEbni4l5czBKcQM/edit?usp=sharing) |
| Planilla de gestión | Product Backlog, Sprint Backlog, INVEST, trazabilidad, Gantt y casos de prueba. | [excel ](https://docs.google.com/spreadsheets/d/1Xz5HR0NB1eOpUtNDfTp6GPfmmkJLQNgfvjcfmYjkaDc/edit?usp=sharing)|


<h2><span>Organización</span></h2><p><span>El primer incremento del backend comprende exactamente </span><strong><span>TK01–TK10</span></strong><span>. Las tareas se gestionan con GitHub Issues y los estados </span><strong><span>Pendiente, En curso y Terminado</span></strong><span>. La numeración pertenece a este repositorio; es independiente de las tareas del frontend.</span></p><h2><span>Documentación</span></h2><ul data-spread="false"><li><p><strong><span>Documentacion_Backend_App_Clima.docx</span></strong><span>: alcance, requisitos, arquitectura, contrato de integración, validación y despliegue.</span></p></li><li><p><strong><span>Planificacion_Backend_App_Clima.xlsx</span></strong><span>: Product Backlog, Sprint 1, INVEST, trazabilidad, Gantt relativo y casos de prueba.</span></p></li><li><p><strong><span>Tareas_Backend_App_Clima.md</span></strong><span>: las 10 tarjetas para copiar a GitHub Issues.</span></p></li></ul><h2><span>Coordinación con el frontend</span></h2><p><span>Las TK01–TK04 de Angular pueden avanzar en paralelo. Desde su TK05 se necesita el contrato y la API local del backend, cuya composición se aborda en TK07 y se verifica en TK08. La publicación del backend en TK10 permite después comprobar la integración final Vercel–Render con el frontend publicado.</span></p><h2><span>Seguimiento y calidad</span></h2><p><span>Cada issue tendrá objetivo, actividades, criterios de aceptación, prioridad, tamaño, responsable propuesto, dependencias, requisitos, pruebas y evidencia. Las pruebas del backend se ejecutarán sin base de datos y con proveedores simulados; el despliegue incluirá una consulta real.</span></p><h2><span>Enlaces</span></h2><ul data-spread="false"><li><p><a href="https://github.com/aubarcito48/app-clima-backend"><span>Repositorio</span></a></p></li><li><p><a href="https://github.com/aubarcito48/app-clima-backend/issues"><span>Issues</span></a></p></li><li><p><a href="https://github.com/aubarcito48/app-clima-backend/milestones"><span>Milestones</span></a></p></li><li><p><a href="https://github.com/aubarcito48/app-clima"><span>Frontend</span></a></p></li></ul><h2><span>
</body>
</html>
