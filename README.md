# Análisis de uso de redes sociales

## Objetivo

Analizar patrones de uso en 7 plataformas de redes sociales (1,000 usuarios) para entender si el tiempo invertido en una app predice el nivel de engagement (likes, posts, follows) que recibe un usuario.

## Herramientas

Python (pandas), SQL (SQLite), matplotlib

## Proceso

1. Carga y verificación de calidad de datos (sin nulos ni duplicados)
2. Consultas SQL para responder preguntas de negocio
3. Análisis de correlación entre variables
4. Visualización de hallazgos

## Hallazgos principales

1. **Instagram** tiene el mayor promedio de minutos diarios por usuario (264 min), pero no lidera en likes ni posts — Facebook genera engagement similar con 27 minutos menos de uso promedio.
2. **No existe correlación real** entre minutos de uso y likes recibidos (r = 0.014), ni entre posts y likes (r = 0.017). El tiempo invertido en la app no predice el engagement.
3. El usuario más "eficiente" del dataset logra 27 likes por minuto invertido, con solo 7 minutos de uso — sugiere que la calidad del contenido pesa más que el tiempo de exposición.

## Conclusión

Para estrategias de contenido, optimizar por tiempo de permanencia en la app no es un buen proxy de engagement. Sería más útil investigar qué distingue a los usuarios "eficientes" (tipo de contenido, horario de publicación, formato).
