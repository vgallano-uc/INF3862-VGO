# Datos

Los datos están en `datos_proyecto_INF3862.zip`. Contiene recetas y reseñas de Food.com y registros sintéticos de la aplicación y los relojes.

El notebook busca la carpeta con `foodcom/` y `wearable/` en `../datos_proyecto_INF3862/datos_proyecto_INF3862`, respecto del repositorio. La variable de entorno `DATOS_PROYECTO` permite indicar otra ubicación.

Se procesan los 300 usuarios con reloj y todos sus registros del período. Las recetas y reseñas se cruzan con esos usuarios y sus preparaciones. Las consultas comparan las cuatro semanas completas del 14 de enero al 10 de febrero de 2008; los registros anteriores se usan para calcular los perfiles.
