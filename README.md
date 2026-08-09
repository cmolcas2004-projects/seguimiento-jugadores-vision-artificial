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

```bash
pip install -U ultralytics supervision ffmpeg-python
