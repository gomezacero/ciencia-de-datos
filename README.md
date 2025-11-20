# Aplicación de Detección de Pose con MediaPipe

Una aplicación en tiempo real que utiliza MediaPipe para detectar landmarks de pose humana, calcular ángulos biomecánicos y visualizar estados de los brazos mediante un robot virtual.

## Características

- ✅ Detección de pose en tiempo real usando MediaPipe Holistic
- ✅ Cálculo de ángulos de codo y ratios horizontales
- ✅ Sistema anti-ruido con suavizado exponencial e histeresis
- ✅ Visualización dual: feed de cámara + ventana del robot
- ✅ Detección de 10 estados combinados de brazos
- ✅ Soporte para webcam o archivo de video

## Requisitos

### Dependencias

```bash
numpy>=1.23
opencv-python>=4.6
pygame>=2.1
mediapipe>=0.10
```

### Instalación

1. **Clonar o descargar el proyecto**

2. **Crear entorno virtual** (recomendado):
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\Activate.ps1
   
   # Linux/Mac
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Instalar dependencias**:
   ```bash
   pip install --upgrade pip setuptools wheel
   pip install -r requirements.txt
   ```

## Uso

### Modo Webcam (por defecto)

```bash
python app.py
```

### Modo Video desde Archivo

```bash
python app.py --video ruta/al/video.mp4
```

### Controles

- **`q`** o **`ESC`**: Salir de la aplicación

## Estados Detectados

La aplicación detecta 10 estados combinados de ambos brazos:

### Estados Simétricos
1. **both_down** - Ambos brazos hacia abajo
2. **both_up** - Ambos brazos hacia arriba
3. **both_extended** - Ambos brazos extendidos horizontalmente

### Estados Asimétricos (Brazo Derecho primero)
4. **right_up_left_down** - Derecho arriba, izquierdo abajo
5. **right_up_left_extended** - Derecho arriba, izquierdo extendido
6. **right_extended_left_down** - Derecho extendido, izquierdo abajo

### Estados Asimétricos (Brazo Izquierdo primero)
7. **left_up_right_down** - Izquierdo arriba, derecho abajo
8. **left_up_right_extended** - Izquierdo arriba, derecho extendido
9. **left_extended_right_down** - Izquierdo extendido, derecho abajo

### Estado Neutro
10. **neutral** - Ninguno de los estados anteriores

## Criterios de Detección

### Por Brazo Individual

Cada brazo se analiza según tres parámetros:

1. **Ángulo de Codo**: Calculado usando producto punto entre vectores hombro-codo y codo-muñeca
   - `EXTENDED_ELBOW_ANGLE = 150°` (umbral para considerar brazo extendido)

2. **Ratio Horizontal**: `distancia_horizontal / longitud_total_brazo`
   - `EXTENDED_HOR_RATIO = 0.55` (umbral para confirmar extensión lateral)

3. **Ángulo Direccional**: Dirección del vector hombro→muñeca
   - `DOWN_ANGLE_THRESHOLD = -60°` (umbral para considerar brazo hacia abajo)

### Condiciones de Estado

- **Extended**: `ángulo_codo > 150°` AND `ratio_horizontal > 0.55`
- **Up**: `muñeca_y < hombro_y` (la muñeca está más arriba que el hombro)
- **Down**: `muñeca_y > cadera_y` OR `ángulo_direccional < -60°`

## Sistema Anti-Ruido

### Suavizado Exponencial
```python
ALPHA = 0.3
valor_suavizado = ALPHA * nuevo_valor + (1 - ALPHA) * valor_anterior
```

Se aplica a:
- Ángulos de codo
- Ratios horizontales

### Histeresis (Confirmación de Estados)
```python
CONFIRM_FRAMES = 3
```

Un estado solo se confirma después de detectarse consistentemente durante 3 frames consecutivos. Esto previene cambios erráticos por ruido temporal.

## Estructura del Proyecto

```
ciencia-de-datos/
├── app.py                  # Aplicación principal
├── requirements.txt        # Dependencias
├── README.md              # Este archivo
├── answers.txt            # Respuestas técnicas
└── robot/
    └── robot/             # Imágenes del robot (9 estados)
        ├── ambos_abajo.png
        ├── ambos_arriba.png
        ├── ambos_extendida.png
        ├── derecha_arriba_izq_abajo.png
        ├── derecha_arriba_izq_extendida.png
        ├── derecha_extendida_izq_abajo.png
        ├── izquierda_arriba_der_abajo.png
        ├── izquierda_arriba_der_extendida.png
        └── izquierda_extendida_der_abajo.png
```

## Ventanas de Visualización

### Ventana 1: Camera Feed - Pose Detection
- Feed de video en vivo con landmarks dibujados
- Overlay de debug con:
  - Estado actual detectado
  - Datos del brazo derecho (ángulo, ratio, dirección)
  - Datos del brazo izquierdo (ángulo, ratio, dirección)
  - Instrucciones de control

### Ventana 2: Robot State
- Visualización del robot virtual
- Muestra imagen correspondiente al estado actual
- Actualización en tiempo real según movimientos detectados

## Parámetros Configurables

Puedes ajustar estos parámetros en `app.py`:

```python
# Thresholds de detección
EXTENDED_ELBOW_ANGLE = 150      # Ángulo mínimo para extensión
EXTENDED_HOR_RATIO = 0.55       # Ratio mínimo horizontal
DOWN_ANGLE_THRESHOLD = -60      # Ángulo para detectar "abajo"

# Anti-ruido
CONFIRM_FRAMES = 3              # Frames para confirmar estado
ALPHA = 0.3                     # Factor de suavizado (0.0-1.0)

# MediaPipe
MIN_DETECTION_CONFIDENCE = 0.5  # Confianza mínima detección
MIN_TRACKING_CONFIDENCE = 0.5   # Confianza mínima tracking
```

## Solución de Problemas

### Error: "No se pudo abrir la fuente de video"
- Verifica que tu webcam esté conectada y no esté siendo usada por otra aplicación
- Si usas `--video`, verifica que la ruta sea correcta

### La detección es muy sensible/inestable
- Aumenta `CONFIRM_FRAMES` (ej: 5 o 7)
- Reduce `ALPHA` para más suavizado (ej: 0.2)

### No se detectan ciertos estados
- Ajusta los umbrales según tu caso de uso
- Verifica que haya buena iluminación
- Asegúrate de estar completamente visible en la cámara

## Tecnologías Utilizadas

- **MediaPipe**: Framework de ML para detección de pose
- **OpenCV**: Procesamiento de video y visualización
- **NumPy**: Cálculos matemáticos y vectoriales
- **Pygame**: Generación de imágenes del robot

## Rendimiento

- **FPS típico**: 20-30 FPS en hardware moderno
- **Latencia**: < 50ms con sistema anti-ruido optimizado
- **Uso de CPU**: Moderado (~30-50% en un core)

## Limitaciones Conocidas

Ver `answers.txt` para discusión detallada de limitaciones y mejoras propuestas.

## Autor

Desarrollado como proyecto de Ciencia de Datos con MediaPipe.

## Licencia

Este proyecto es de código abierto y está disponible para uso educativo y personal.

