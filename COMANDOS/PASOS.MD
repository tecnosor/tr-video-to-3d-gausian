## Pasos para reconstrucción 3D a partir de video

Esta guía describe el flujo de trabajo para obtener una reconstrucción 3D a partir de un video, usando ffmpeg, COLMAP y Brush. Cada paso está explicado para facilitar su seguimiento.

### 1. Extraer fotogramas del video
Convierte el video en imágenes (fotogramas) usando ffmpeg. Esto facilita el procesamiento posterior.

```sh
ffmpeg -i circulo.mp4 -vf "fps=2" -q:v 2 ./FOTOGRAMAS/fotogramas_calidad_%04d.png
```
- `fps=2` extrae 2 imágenes por segundo.
- `-q:v 2` define la calidad de las imágenes (2 es alta calidad).
- Cambia el nombre y ruta del video y carpeta de salida según corresponda.

### 2. Extraer características con COLMAP
Ejecuta el extractor de características sobre los fotogramas:

```sh
colmap feature_extractor \
    --database_path database.db \
    --image_path ./FOTOGRAMAS \
    --ImageReader.single_camera 1
```
- `--database_path`: Ruta donde se guardará la base de datos de COLMAP.
- `--image_path`: Carpeta con los fotogramas extraídos.
- `--ImageReader.single_camera 1`: Asume que todas las imágenes provienen de la misma cámara.

### 3. Emparejar imágenes (matching)
Haz el emparejamiento exhaustivo de imágenes:

```sh
colmap exhaustive_matcher --database_path database.db
```

### 4. Reconstrucción incremental (Mapper)
Reconstruye la estructura 3D inicial:

```sh
colmap mapper \
    --database_path database.db \
    --image_path ./FOTOGRAMAS \
    --output_path ./sparse
```
- `--output_path`: Carpeta donde se guardarán los resultados de la reconstrucción.

### 5. Preparar datos para Brush
Coloca todos los datos (fotogramas y carpeta sparse) en la misma carpeta para facilitar el procesamiento con Brush.

```sh
cd ~/Documents/Casa/abril/
# Si la carpeta sparse está en otro lugar, crea un enlace simbólico:
ln -s ~/Negocios/Tecnosor/Github/3dmodeling/brush/sparse ./sparse
# Esto asegura que los fotogramas y los datos de COLMAP estén juntos.
```

### 6. Ejecutar Brush
Desde la carpeta donde está el ejecutable de Brush, ejecuta:

```sh
cd ~/Negocios/Tecnosor/Github/3dmodeling/brush
./target/release/brush /Users/madraza/Documents/Casa/abril
```
- Cambia la ruta por la carpeta donde tienes tus fotogramas y sparse.

---
**Notas:**
- Asegúrate de tener instalados ffmpeg, COLMAP y Brush.
- Adapta las rutas a tus carpetas y archivos.
- Si tienes dudas sobre algún paso, consulta la documentación oficial de cada herramienta.