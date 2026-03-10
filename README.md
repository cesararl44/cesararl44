#  Alura Store Challenge - Análisis de Ventas y Rendimiento de Tiendas


## Índice

- [Propósito del Análisis](#-propósito-del-análisis)
- [Objetivos del Challenge](#-objetivos-del-challenge)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Métricas Analizadas](#-métricas-analizadas)
- [Insights Principales](#-insights-principales)
- [Visualizaciones](#-visualizaciones)
- [Recomendación Estratégica](#-recomendación-estratégica)
- [Instrucciones de Uso](#-instrucciones-de-uso)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Autor](#-autor)

---

## Propósito del Análisis

Este proyecto tiene como objetivo **ayudar al Sr. Juan a tomar una decisión estratégica** sobre cuál de sus cuatro tiendas vender para liberar capital e invertir en un nuevo negocio. 

El análisis se basa en datos históricos de ventas, evaluando el desempeño de cada tienda a través de **5 dimensiones clave** que permiten una visión integral del rendimiento operativo y financiero.

> **Pregunta Central:** ¿Cuál tienda genera menos valor estratégico y debería ser vendida?

---

##  Objetivos del Challenge

| # | Objetivo | Descripción |
|---|----------|-------------|
| 1 | **Facturación Total** | Identificar qué tienda vende más en términos de ingresos |
| 2 | **Categorías Populares** | Determinar los productos más vendidos por categoría en cada tienda |
| 3 | **Calificación de Clientes** | Evaluar la satisfacción promedio de los clientes por tienda |
| 4 | **Productos Extremos** | Identificar productos más y menos vendidos en cada ubicación |
| 5 | **Costo de Envío** | Analizar la eficiencia logística promedio por tienda |

---

## Estructura del Proyecto

```
alura-store-challenge/
│
├── 📄 AluraStoreLatam.ipynb          # Notebook principal con análisis completo
├── 📄 README.md                      # Documentación del proyecto
├── 📄 informe_tiendas.pdf            # Informe ejecutivo en PDF
│
├── 📊 outputs/                       # Carpeta para visualizaciones exportadas
│   ├── facturacion_por_tienda.png
│   ├── categorias_heatmap.png
│   ├── calificaciones_comparativo.png
│   ├── productos_top_bottom.png
│   └── costos_envio.png
│
└── data/                          # Datos crudos (se cargan desde URLs)
    └── ( URLs de GitHub de Alura )
```

### Descripción de Archivos

| Archivo | Propósito |
|---------|-----------|
| `AluraStoreLatam.ipynb` | Notebook principal con EDA, análisis y recomendaciones |
| `informe_tiendas.pdf` | Informe ejecutivo generado automáticamente para el Sr. Juan |
| `README.md` | Documentación completa del proyecto |

---

## Métricas Analizadas

### 1. Facturación Total por Tienda

```
┌────────────┬─────────────────────┬──────────────┐
│   Tienda   │   Facturación (COP) │  Participación│
├────────────┼─────────────────────┼──────────────┤
│ Tienda 1   │   $1,150,880,400    │    26.13%    │
│ Tienda 2   │   $1,116,343,500    │    25.35%    │
│ Tienda 3   │   $1,098,019,600    │    24.93%    │
│ Tienda 4   │   $1,038,375,700    │    23.58%    │
└────────────┴─────────────────────┴──────────────┘
```

### 2. Calificación Promedio de Clientes

| Tienda | Promedio | Satisfechos (≥4) | Muy Satisfechos (5) |
|--------|----------|------------------|---------------------|
| Tienda 3 | **4.05**  | 75.88% | 57.48% |
| Tienda 2 | 4.04 | 75.63% | 55.19% |
| Tienda 4 | 4.00 | 74.34% | 55.13% |
| Tienda 1 | 3.98 | 73.59% | 54.77% |

### 3. Costo Promedio de Envío

| Tienda | Costo Promedio | Eficiencia |
|--------|----------------|------------|
| Tienda 4 | $23,459 |  Más eficiente |
| Tienda 3 | $24,806 | 
| Tienda 2 | $25,216 | 
| Tienda 1 | $26,019 | Menos eficiente |

---

## Insights Principales

### Hallazgos Positivos

1. **Distribución Equilibrada**: Las 4 tiendas contribuyen de manera relativamente equitativa al negocio (23-26% cada una)

2. **Categorías Dominantes**: Electrónicos y Muebles representan el 60%+ de la facturación en todas las tiendas

3. **Satisfacción Consistente**: Todas las tiendas mantienen calificaciones entre 3.98/5.0

4. **Sin Datos Nulos**: Dataset limpio y consistente (9,435 registros totales)

### Áreas de Atención

1. **Tienda 1 - Paradoja del Líder**: 
   - Mayor facturación ($1,150M)
   - Menor satisfacción (3.98/5)
   - Mayor costo de envío ($26,019)

2. **Tienda 4 - Escala Limitada**:
   - Más eficiente en logística
   - Menor volumen de ventas
   - Menor contribución al ingreso total

3. **Productos Estancados**: Algunos productos aparecen como "menos vendidos" en múltiples tiendas, sugiriendo problemas de portafolio

---

## Visualizaciones

El proyecto incluye las siguientes visualizaciones clave:

### 1. Gráfico de Barras - Facturación por Tienda
```
Muestra comparativa de ingresos totales
   - Colores diferenciados por tienda
   - Etiquetas de valor en millones
   - Línea de referencia de promedio
```

### 2. Heatmap - Ventas por Categoría × Tienda
```
Matriz de calor mostrando intensidad de ventas
   - Eje X: Categorías de productos
   - Eje Y: Tiendas
   - Color: Volumen de ventas (azul = más ventas)
```

### 3. Gráfico de Barras - Calificación Promedio
```
Comparativo de satisfacción con línea de meta (4.0)
   - Zoom en rango 3.8-4.1 para ver diferencias
   - Colores: verde (mejor), rojo (peor)
```

### 4. Barras Horizontales - Productos Top/Bottom
```
Top 3 y Bottom 3 productos por tienda
   - Verde: Más vendidos
   - Rojo: Menos vendidos
   - Etiquetas de cantidad exacta
```

### 5. Gráfico Radar - Desempeño Multidimensional
```
Comparación normalizada (0-1) en 5 dimensiones:
   - Facturación Total
   - Evaluación Promedio
   - Costo Envío Promedio
   - Cantidad de Categorías
   - Diversidad de Productos
```


##  Recomendación Estratégica

### Escenario A: Maximizar Eficiencia Operativa
> **Vender Tienda 1**
> 
> Aunque es la que más factura, presenta:
> - Menor satisfacción de clientes
> - Mayores costos logísticos
> - Posible daño reputacional a la marca

### Escenario B: Minimizar Impacto de Ingresos
> **Vender Tienda 4**
> 
> Contribuye menos al total:
> - 23.58% de los ingresos
> - Menor volumen de transacciones
> - Impacto mínimo en cash flow

### 🏆 Recomendación Final del Análisis

```
╔═══════════════════════════════════════════════════════════╗
║  RECOMENDACIÓN: VENDER TIENDA 1                          ║
║                                                           ║
║  Justificación: Eliminar ineficiencias estructurales     ║
║  - Mejora el promedio de satisfacción del portafolio     ║
║  - Reduce costos logísticos globales                     ║
║  - Permite reinvertir en Tiendas 2, 3 y 4                ║
║  - Protege la reputación de la marca a largo plazo       ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Instrucciones de Uso

### Prerrequisitos

```bash
Python >= 3.10
Google Colab (recomendado) o Jupyter Notebook local
```

### Instalación de Dependencias

```bash
# Librerías principales
pip install pandas numpy matplotlib seaborn

# Para mapas interactivos
pip install folium

# Para generar PDF
pip install reportlab
```

### Ejecución del Notebook

1. **Opción A - Google Colab (Recomendado)**
   ```
   1. Abrir Google Colab: https://colab.research.google.com/
   2. Subir el archivo .ipynb
   3. Ejecutar celda por celda (Shift + Enter)
   4. Los datos se cargan automáticamente desde GitHub
   ```

2. **Opción B - Jupyter Local**
   ```bash
   # Clonar o descargar el repositorio
   git clone <url-del-repositorio>
   
   # Navegar al directorio
   cd alura-store-challenge
   
   # Iniciar Jupyter
   jupyter notebook AluraStoreLatam.ipynb
   ```

### Estructura de Ejecución

```
Celda 1-5:   Importación y consolidación de datos
Celda 6-15:  Análisis de facturación y categorías
Celda 16-25: Calificaciones y satisfacción
Celda 26-35: Productos más/menos vendidos
Celda 36-45: Costos de envío y logística
Celda 46-55: Análisis financiero comparativo
Celda 56-60: Generación de informe PDF
```

### Generar Informe PDF

```python
# Ejecutar la última celda del notebook
# El archivo 'informe_tiendas.pdf' se descargará automáticamente
```

---

## 🛠 Tecnologías Utilizadas

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Python | 3.12 | Lenguaje principal |
| Pandas | 2.0+ | Manipulación de datos |
| NumPy | 1.24+ | Cálculos numéricos |
| Matplotlib | 3.7+ | Visualizaciones base |
| Seaborn | 0.12+ | Gráficos estadísticos |
| Folium | 0.14+ | Mapas interactivos |
| ReportLab | 4.4+ | Generación de PDF |
| Google Colab | - | Entorno de ejecución |

---

## Consideraciones Importantes

1. **Datos**: Se cargan directamente desde URLs de GitHub de Alura (no se almacenan localmente)

2. **Reproducibilidad**: El análisis es 100% reproducible ejecutando el notebook en orden

3. **Versionamiento**: Se recomienda usar Git para control de versiones del notebook

4. **Privacidad**: Los datos son públicos y anonimizados (sin información personal real)

---

## 📧 Contacto

**Proyecto desarrollado para:** Alura Latam - Challenge Data Science  
**Tema:** Análisis de Ventas y Rendimiento de Tiendas  
**Objetivo:** Apoyar la toma de decisiones estratégicas basadas en datos

---

## 📄 Licencia

Este proyecto es parte del Challenge de Data Science de Alura Latam.  
El código puede ser utilizado con fines educativos y de portafolio.


**¡Gracias por revisar este proyecto!** 



