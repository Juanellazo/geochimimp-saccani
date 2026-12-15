# GeoChemImp — Diagrama de discriminación de Saccani (Nb–Th, Dy–Yb)

Programa con interfaz gráfica en español para los
**diagramas de discriminación de Saccani** (Th, Nb, Dy, Yb):
**NbN vs ThN** (log-log, con campos CAB, IAT/BON, MTB/SSZ/D-MORB,
Backarc, N-MORB/G-MORB, E-MORB, P-MORB, los arrays *Volcanic* y
*MORB–OIB*, y la elipse de referencia) y **DyN vs YbN**, con los
trazas normalizados a condrita/primitivo automáticamente.

<p align="center">
  <img src="img/vista_previa_gui.png" width="49%" alt="Vista previa de la interfaz">
</p>

## ¿Qué hace?

- **Dos paneles 1×2:** NbN vs ThN (log-log) y DyN vs YbN.
- **Normalización automática** de Th, Nb, Dy y Yb (referencias
  embebidas del script original).
- **Campos y etiquetas** del diagrama: CAB, IAT/BON, MTB/SSZ/D-MORB,
  Backarc A/B, N-MORB/G-MORB, E-MORB, P-MORB, AB, arrays *Volcanic
  Array* y *MORB–OIB Array*, y elipse de referencia — conmutables
  desde *Opciones*.
- **Datos por grupo**: cada grupo se dibuja con su propio color y
  marcador, y va a la leyenda.
- **Base de datos editable** en la propia ventana (tabla tipo hoja de
  cálculo), con **deshacer/rehacer**, **agregar fila/columna** y
  **agrupar/desagrupar**.
- **Diálogo de Estilo**: el grupo *Líneas* dirige los límites de
  campos y el grupo *Marcadores* dirige los puntos, con opción
  automática por grupo.
- **Exportar figura (PNG)** para el artículo o la práctica.
- Formatos de archivo: `.xlsx`, `.xls`, `.csv`, `.txt`, `.tsv`, `.dat`,
  `.tab` y `.json`.

## Instalación

### Opción A — Ejecutable (sin instalar nada)

- **Windows 10/11 (x64):** descarga `GeoChemImp.exe` (artifacts de
  [Actions](../../actions/workflows/build.yml) o releases) y ejecútalo
  con doble clic.
- **Linux (x64):** descarga `GeoChemImp`, dale permisos y ejecútalo:

  ```bash
  chmod +x GeoChemImp
  ./GeoChemImp
  ```

El ejecutable trae embebida la base de datos de ejemplo
(`data/muestras_trazas.xlsx`), así que arranca ya graficando.

### Opción B — Desde el código fuente

Requiere Python 3.10+ (Anaconda/Miniconda o del sistema):

```bash
pip install -r requirements.txt
python saccani_gui.py
```


## Compilar tu propio ejecutable

| Plataforma | Cómo |
|---|---|
| **Windows** | Doble clic en `build_exe.bat` (necesita Python en el PATH). Resultado: `dist\GeoChemImp.exe` |
| **Linux/macOS** | `./build_exe.sh` (o `python -m PyInstaller GeoChemImp.spec --noconfirm`). Resultado: `dist/GeoChemImp` |
| **GitHub Actions** | Actions → *Build* → *Run workflow* (o sube un tag `v*`): compila en runners de **Windows y Linux** a la vez y deja los dos binarios como artifacts descargables |

Los tres usan el mismo `GeoChemImp.spec` (PyInstaller *onefile*, sin consola,
datos de ejemplo embebidos).


## Formato de los datos

La primera hoja/tabla debe tener:

- Una columna **`Grupo`** (o `Muestra`/`Sample`/`Id`/`Nombre`/`Rock`)
  para identificar las muestras y agruparlas.
- Columnas de **elementos trazas (ppm)**; mínimo `Nb`, `Th`, `Dy` y
  `Yb` (los demás trazas se ignoran para este diagrama).

Ejemplo (incluido en `data/muestras_trazas.xlsx`):

| Muestra | Grupo | Nb | Th | Dy | Yb |
|---|---|---|---|---|---|
| P-60b | Grupo I | 7.8 | 4.13 | 8.38 | 4.86 |
| P-43 | Grupo III | 2.8 | 0.7 | 5.51 | 3.19 |

## Tutorial

Guía completa paso a paso en [TUTORIAL.md](TUTORIAL.md): carga de
datos, edición de la tabla, menús, atajos de teclado, diálogo de
estilo, referencias del diagrama y exportación.

## Referencias

- Saccani, E. — diagramas de discriminación de basaltos
  (Th, Nb, Dy, Yb) para ambientes tectónicos (CAB, IAT/BON, MORB,
  backarc, OIB).
- Normalización: referencias embebidas del script original
  (`Daigrama Saccani.py`); cf. Sun & McDonough (1989).

## Origen y contacto

El script original del diagrama (`Daigrama Saccani.py`) fue escrito por el autor
durante sus clases de **Yacimientos Minerales** (Universidad de Sonora),
donde se usaba para el manejo de datos geoquímicos en las prácticas.
La versión con interfaz gráfica amplía ese script original.

**Contacto (profesor):**
Juan Manuel Hernández Cazares — juan.hernandez@unison.mx

## Licencia

[MIT](LICENSE) — Copyright (c) 2026 Juan M. Hernández C.

