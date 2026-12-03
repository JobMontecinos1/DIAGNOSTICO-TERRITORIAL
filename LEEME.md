# Fichas territoriales por CESFAM · Maipú

Página web autocontenida con las fichas territoriales de los 6 CESFAM de la red DISAM Maipú: población por rango etario a escala de barrio, zona censal y manzana (Censo 2024), inscripción por tramo de edad (PIV 2027), carga, cobertura y gravedad en salud (REM 2026), comunidad, intersector, equipamiento comunitario oficial (juntas de vecinos, colegios y jardines), activos comunitarios y nudos con propuestas de abordaje.

Elaborado por DEGSA, Dirección de Salud, Municipalidad de Maipú. Versión 3.7.1 · 3 de diciembre de 2026.

## Cómo verla
Abre `index.html` con cualquier navegador (Chrome, Edge, Firefox). No necesita internet salvo para las tipografías, ni cuenta, ni instalar nada.

## Publicar con GitHub Pages
1. Crear un repositorio (por ejemplo `fichas-territoriales-cesfam`) y subir todo el contenido de esta carpeta, con `index.html` en la raíz.
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)` → **Save**.
3. A los pocos minutos queda en `https://<usuario-u-organización>.github.io/fichas-territoriales-cesfam/`.

`.nojekyll` evita que GitHub procese los archivos, y `.gitignore` deja fuera la base nominal del PIV, el agregado con celdas pequeñas y la cartografía del INE.

También se puede subir solo `index.html` a cualquier servidor web o compartirlo directo: es un archivo autocontenido.

## Cómo modificarla (carpeta `fuente/`)
Requiere Python 3 con geopandas y pyogrio.

1. Textos y propuestas: editar `content.py` (hallazgos, nudos, criterios) y `content_act.py` (activos y «Cómo abordarlo»).
2. Diseño: editar `plantilla.html` (estilos y lógica del mapa).
3. Regenerar (no requiere los datos personales ni la cartografía del INE; usa los agregados de `datos/`):
   ```
   cd fuente
   python3 build.py
   python3 scripts/armar_html.py     # escribe ../index.html
   ```
4. Actualizar PIV o REM:
   - PIV: con la base nominal de FONASA guardada como `fuente/PIV_FONASA_NOMINAL.xlsx` (no se incluye: trae datos personales), correr `scripts/piv_agregar.py`; escribe solo agregados.
   - REM: actualizar `datos/remp2026_terr.csv` y `datos/remA2026_terr.csv` desde los datos abiertos del DEIS (códigos en Criterios).
   - Luego `scripts/ind36.py` (requiere `ine/maipu_mz_a.gpkg`, generado en el paso 5), `build.py` y `scripts/armar_html.py`.
5. Equipamiento comunitario: `datos/activos_build.json` (juntas de vecinos sin coordenadas, por privacidad). Para actualizarlo, descargar las capas del GIS municipal (gis.maipu.cl: Equipamiento2026/27, SITMA/EDUCACION/0 y 2, Equipamiento_Municipal/0) y reasignar con `scripts/activos_asignar.py`; colegios: Directorio oficial MINEDUC del año con `scripts/activos_mineduc.py` (filtra comuna 13119 y MATRICULA=1).
6. Datos del Censo (solo si se quieren recalcular): descargar la cartografía del Censo 2024 del INE en `fuente/ine/Cartografia_censo2024_Pais.gdb` y correr, en orden, `scripts/extract.py`, `scripts/assign.py`, `scripts/census.py` y `scripts/age_agg.py`.

## Fuentes
- Censo de Población y Vivienda 2024, INE: cartografía de manzanas y zonas censales.
- Base Territorial de Salud DISAM Maipú 2026: territorios CESFAM, barrios y establecimientos.
- FONASA: PIV 2027, detalle por establecimiento con corte al 30-09-2026 (solo agregados).
- DEIS, datos abiertos: REM 2026 serie P (junio) y serie A (enero a octubre), atenciones de urgencia 2026 y registro de establecimientos de salud.
- GIS municipal de Maipú (gis.maipu.cl): juntas de vecinos (agosto 2026), jardines y salas cuna JUNJI, Integra y municipales (2026), y unidades vecinales.
- DISAM, GIS municipal (RED_SALUD_MUNICIPAL): sectores por CESFAM y límites de CECOSF (agosto–septiembre 2026), en `datos/sectores_disam.json`.
- MINEDUC: Directorio oficial de establecimientos 2026 (matrícula al 30-04-2026).
- PLADECO Maipú 2026–2030.
- Informes diagnósticos de programa de los 6 CESFAM y diagnóstico comparativo de la red (autoinforme).
- Plan de trabajo comunitario DP DISAM 2026.

Nota: los scripts de actualización (`scripts/`) se escribieron en el entorno de trabajo y algunos tienen rutas fijas; revisar las rutas al inicio de cada uno antes de correrlos. `build.py` y `scripts/armar_html.py` funcionan tal cual desde `fuente/`.

## Resguardos
- Sin nombres ni teléfonos de personas. La base nominal del PIV no se incluye ni se publica.
- Las juntas de vecinos se muestran solo como conteos por barrio y territorio, sin ubicación, porque su dirección puede ser un domicilio particular.
- Unidades con menos de 5 residentes o 5 casos se muestran sin dato.
- Los conteos que el INE reserva (1 a 3 personas migrantes o de pueblos originarios por manzana) se muestran como rango.

## Licencia (propuesta, por aprobar por el municipio)
- Código: MIT.
- Textos y datos elaborados: CC BY 4.0, citando «DEGSA, Dirección de Salud, Municipalidad de Maipú».
- Excluidos de la licencia:
  - el logo municipal, que es de uso institucional;
  - los datos del Censo 2024, que se rigen por los términos del INE.
