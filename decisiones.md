# Registro de decisiones

| Fecha | Entrega | Decisión | Alternativa | Motivo |
|---|---|---|---|---|
| 2026-12-02 | E2 | Usar DuckDB local para el ETL por lotes. | PySpark local. | Permite preparar las tablas y ejecutar las consultas SQL. Las tablas intermedias se guardan en disco. |
| 2026-12-03 | E2 | Procesar los 300 usuarios con reloj. | La muestra inicial de 50 usuarios. | Aprovecha todos los casos y permite comparar más subgrupos. |
| 2026-12-03 | E2 | Fijar tres tramos de frecuencia según los terciles de la primera ventana de 28 días. | Dividir por la mediana. | Da lugar a nueve cruces interpretables y mantiene los cortes durante las cuatro semanas. |
| 2026-12-03 | E2 | Comparar con el catálogo entregado y medir el efecto de excluir publicaciones posteriores. | La exclusión directa planteada en E1. | Conserva las preparaciones con receta conocida y muestra cuánto afecta la inconsistencia de fechas. |
| 2026-12-03 | E2 | Comparar por horario y tramo de preparación y revisar los cambios semanales de perfil. | Describir cada grupo por separado. | Ayuda a revisar diferencias por actividad y considerar una actualización semanal de los grupos. |
