# Detección y Seguimiento de Jugadores en Vídeo Deportivo

Sistema de análisis de vídeo deportivo desarrollado mediante técnicas de visión artificial y deep learning para detectar y realizar el seguimiento de jugadores y balón durante un partido.

## Descripción

El proyecto desarrolla un sistema capaz de:

- Detectar jugadores y balón en vídeo.
- Realizar seguimiento temporal (tracking) de los jugadores.
- Clasificar automáticamente los equipos mediante análisis de color.
- Generar trazas de movimiento.
- Crear mapas de calor de ocupación.
- Representar de forma simplificada el posicionamiento de los equipos en 2D.

El sistema combina **YOLOv8**, **ByteTrack**, **OpenCV**, **Supervision**, **NumPy** y **Matplotlib**.

## Tecnologías

- Python
- YOLOv8
- ByteTrack
- OpenCV
- Supervision
- PyTorch
- NumPy
- Matplotlib
- CUDA / GPU

## Funcionamiento

El procesamiento del vídeo se divide principalmente en las siguientes etapas:

1. **Detección de objetos:** YOLOv8 detecta jugadores y balón en cada fotograma.
2. **Tracking:** ByteTrack mantiene la identidad de los jugadores entre diferentes fotogramas.
3. **Clasificación de equipos:** se analiza el color de las camisetas para diferenciar los equipos.
4. **Trazas de movimiento:** se almacenan las posiciones de los jugadores para visualizar sus desplazamientos.
5. **Mapas de calor:** se representan las zonas de mayor ocupación durante el partido.
6. **Representación 2D:** se realiza una proyección simplificada del campo para visualizar el posicionamiento de ambos equipos.

## Mi aportación

Participación en el desarrollo del sistema de detección y seguimiento de jugadores en vídeo mediante YOLOv8, ByteTrack y OpenCV, así como en el procesamiento y análisis de los resultados.

## Trabajo en equipo

Proyecto realizado en grupo durante la asignatura de Imagen y Vídeo Digital del Grado en Tecnología Digital y Multimedia de la Universitat Politècnica de València.

## Ejecución

El proyecto está desarrollado como un notebook de Python (`Proyecto_Imagen.ipynb`) y está preparado para ejecutarse en **Google Colab**.

### Requisitos

Se recomienda utilizar un entorno con GPU para acelerar el procesamiento del vídeo.

El notebook instala las principales dependencias automáticamente:

'pip install -U ultralytics supervision ffmpeg-python'

Entre las principales librerías utilizadas se encuentran:

* Ultralytics YOLO
* Supervision
* OpenCV
* PyTorch
* NumPy
* Matplotlib

## Pasos

1. Abrir Proyecto_Imagen.ipynb en Google Colab.
2. Activar una GPU desde la configuración del entorno de ejecución.
3. Cargar el vídeo de entrada.
4. Ejecutar las celdas del notebook en orden.
5. Obtener el vídeo procesado y las visualizaciones generadas por el sistema.

## Resultados

El sistema permite obtener:

* Detecciones de jugadores y balón.
* Identificación y seguimiento de jugadores.
* Clasificación de los jugadores por equipos.
* Trayectorias de movimiento.
* Mapas de calor de ocupación.
* Representación táctica 2D.

## Limitaciones

Durante las pruebas se observaron algunas limitaciones:

* Los cambios de iluminación pueden afectar a la clasificación por color.
* Las oclusiones entre jugadores pueden provocar pérdidas temporales del tracking.
* La proyección 2D del campo es aproximada y no utiliza una homografía real.
* La detección del balón presenta mayores dificultades debido a su reducido tamaño y movimiento.

## Posibles mejoras

Como posibles mejoras futuras se plantean:

* Homografía automática del terreno de juego.
* Reidentificación avanzada de jugadores.
* Clasificación de equipos mediante redes neuronales.
* Detección de eventos deportivos como pases, tiros o posesión.
