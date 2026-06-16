# 📊 Análisis de Ventas con Python - TechStore MX

> Un análisis exhaustivo de ventas basado en datos que revela insights clave para la toma de decisiones estratégicas en TechStore MX.

---

## 🎯 Descripción del Proyecto

**TechStore MX** es una empresa dedicada a la venta de productos tecnológicos que ha experimentado una disminución en sus ganancias durante los últimos meses. Este proyecto desarrolla un **sistema integral de análisis de ventas** utilizando Python para transformar datos dispersos en inteligencia de negocio accionable.

El objetivo es proporcionar a la dirección respuestas claras y visuales a preguntas críticas sobre el desempeño del negocio, identificar oportunidades de mejora y fundamentar la toma de decisiones con datos concretos.

---

## 📈 Indicadores Clave (KPIs)

| Métrica | Valor |
|---------|-------|
| **Ventas Totales** | $25,774,150.00 |
| **Unidades Vendidas** | 5,395 |
| **Ticket Promedio** | $25,774.15 |

---

## 🔍 Preguntas de Negocio Respondidas

Este análisis proporciona respuestas basadas en datos a las siguientes interrogantes estratégicas:

✅ **¿Cuáles son los productos más vendidos?**
- Identificación de los top performers en volumen de ventas

✅ **¿Qué categorías generan mayores ingresos?**
- Análisis de rentabilidad por línea de producto

✅ **¿Qué sucursales tienen mejor desempeño?**
- Comparativa de ventas por ubicación geográfica

✅ **¿Existen meses con bajas ventas?**
- Análisis de tendencias estacionales y periodos críticos

✅ **¿Qué productos generan más ingresos?**
- Evaluación de rentabilidad por SKU

✅ **¿Cuál es la tendencia de ventas a lo largo del tiempo?**
- Proyección y análisis de series temporales

---

## 📁 Estructura del Proyecto

```
Análisis de Ventas con Python/
├── README.md                          # Este archivo
├── requirements.txt                   # Dependencias del proyecto
├── data/
│   └── dataset_ventas.csv            # Base de datos de ventas (5,395 registros)
├── Notebooks/
│   ├── Analisis.ipynb                # Notebook principal de análisis
│   └── dataset.ipynb                 # Notebook de exploración de datos
├── Graficos/
│   ├── productos_mas_vendidos.png    # Gráfico de volumen de ventas por producto
│   ├── ventas_por_categoria.png      # Distribución de ingresos por categoría
│   ├── ventas_mensuales.png          # Tendencia de ventas mes a mes
│   └── ingresos_por_producto.png     # Rentabilidad por producto
└── reports/
    └── Kpis.txt                       # Resumen de métricas clave
```

---

## 🛠️ Tecnologías Utilizadas

### Herramientas Principales

| Tecnología | Versión | Propósito |
|-----------|---------|----------|
| **Python** | 3.x | Lenguaje de programación principal |
| **Pandas** | - | Manipulación y análisis de datos |
| **NumPy** | - | Cálculos numéricos y operaciones matriciales |
| **Matplotlib** | - | Visualización de gráficos estáticos |
| **Seaborn** | - | Visualizaciones estadísticas avanzadas |
| **Jupyter** | - | Ambiente interactivo de desarrollo |

### Dependencias Completas

```
asttokens==3.0.1
colorama==0.4.6
jupyter-core==5.9.1
ipython==9.14.1
matplotlib-inline==0.2.2
numpy  # (implícita)
pandas  # (implícita)
seaborn  # (implícita)
python-dateutil==2.9.0.post0
pygments==2.20.0
[y más...]
```

---

## 🚀 Instalación y Configuración

### Requisitos Previos

- **Python 3.7 o superior**
- **pip** (gestor de paquetes)
- **Git** (opcional, para clonar el repositorio)

### Pasos de Instalación

1. **Clonar o descargar el repositorio**
   ```bash
   cd "Análisis de Ventas con Python"
   ```

2. **Crear un entorno virtual** (recomendado)
   ```bash
   python -m venv venv
   
   # En Windows
   venv\Scripts\activate
   
   # En macOS/Linux
   source venv/bin/activate
   ```

3. **Instalar las dependencias**
   ```bash
   pip install -r requirements.txt
   ```

4. **Iniciar Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. **Abrir el análisis principal**
   - Navega a `Notebooks/Analisis.ipynb`
   - Ejecuta todas las celdas para regenerar los gráficos y análisis

---

## 📊 Análisis Detallado

### 1️⃣ Productos Más Vendidos
El gráfico `productos_mas_vendidos.png` muestra un análisis comparativo donde:
- Los productos en **azul** superan las 700 unidades vendidas (desempeño superior)
- Los productos en **rojo** están por debajo de este umbral (requieren atención)

**Acción Recomendada:** Investigar por qué ciertos productos de bajo volumen podrían optimizarse o descontinuarse.

### 2️⃣ Distribución de Ventas por Categoría
El gráfico circular `ventas_por_categoria.png` muestra el porcentaje que cada categoría contribuye al ingreso total.

**Acción Recomendada:** Asignar recursos de marketing y stock proporcionalmente a las categorías de mayor rentabilidad.

### 3️⃣ Tendencia de Ventas Mensuales
El gráfico de líneas `ventas_mensuales.png` revela patrones estacionales y periodos críticos.

**Acción Recomendada:** Identificar meses con bajas ventas y diseñar campañas promocionales preventivas.

### 4️⃣ Ingresos por Producto
El gráfico `ingresos_por_producto.png` diferencia entre:
- Productos de **alta rentabilidad** (mayores a $1,000,000)
- Productos de **baja rentabilidad** (menores a $1,000,000)

**Acción Recomendada:** Optimizar márgenes o discontinuar SKUs no rentables.

---

## 💡 Metodología del Análisis

### Limpieza de Datos
- ✅ Verificación de datos faltantes
- ✅ Detección de valores duplicados
- ✅ Conversión de formatos de fecha
- ✅ Validación de tipos de datos

### Transformaciones Aplicadas
- Agregación de datos por producto, categoría y sucursal
- Cálculo de KPIs y métricas de negocio
- Clasificación de productos por desempeño
- Análisis de series temporales

### Visualizaciones Generadas
- Gráficos de barras para comparativas de productos
- Gráficos circulares para distribuciones porcentuales
- Gráficos de líneas para tendencias temporales
- Uso de colores estratégicos para destacar insights

---

## 📌 Cómo Usar Este Proyecto

### Para Ejecutar el Análisis Completo

1. Abre **Jupyter Notebook**
2. Carga `Notebooks/Analisis.ipynb`
3. Ejecuta todas las celdas en orden (Ctrl+Alt+Enter o Cell > Run All)
4. Los gráficos se guardarán automáticamente en la carpeta `Graficos/`

### Para Explorar los Datos

- Abre `Notebooks/dataset.ipynb` para una exploración interactiva
- Modifica filtros y consultas según tus necesidades
- Experimenta con nuevos análisis y visualizaciones

### Para Compartir Resultados

- Los gráficos PNG en `Graficos/` están listos para presentaciones
- Consulta `reports/Kpis.txt` para el resumen ejecutivo
- Exporta las celdas de Jupyter como PDF para documentación

---

## 🔧 Personalización y Extensiones

### Cómo Modificar el Análisis

1. **Cambiar el umbral de productos vendidos:**
   ```python
   colors = ['blue' if x > 800 else 'red' for x in ventas_producto['Cantidad']]
   ```

2. **Agregar nuevas visualizaciones:**
   ```python
   ventas_sucursal = df.groupby('Sucursal')['Venta_Total'].sum()
   plt.bar(ventas_sucursal.index, ventas_sucursal.values)
   ```

3. **Incorporar nuevas fuentes de datos:**
   - Añade archivos CSV a la carpeta `data/`
   - Modifica la sección de carga de datos en el notebook

---

## 📊 Dataset

### Información General
- **Registros:** 5,395 transacciones de ventas
- **Columnas:** Producto, Categoría, Sucursal, Fecha, Cantidad, Venta_Total
- **Formato:** CSV (Comma Separated Values)

### Contexto Empresarial
Los datos incluyen ventas históricas de productos tecnológicos como:
- Laptops y computadoras
- Accesorios periféricos
- Dispositivos móviles
- Componentes internos

---

## 🎓 Conceptos de Datos Aplicados

- **Análisis Exploratorio de Datos (EDA)**
- **Agregación y Groupby**
- **Análisis de Series Temporales**
- **Visualización de Datos**
- **Estadística Descriptiva**
- **Segmentación de Datos**

---

## 🐛 Troubleshooting

### Error: "ModuleNotFoundError: No module named 'pandas'"
**Solución:** Ejecuta `pip install -r requirements.txt` para instalar todas las dependencias.

### Error: "No such file or directory: 'dataset_ventas.csv'"
**Solución:** Asegúrate de que el notebook se ejecuta desde la carpeta correcta o ajusta la ruta en `os.chdir()`.

### Los gráficos no se generan
**Solución:** Verifica que la carpeta `Graficos/` existe y el notebook tiene permisos de escritura.

---

## 🤝 Contribuciones

¿Tienes sugerencias o mejoras? Estamos abiertos a:
- Nuevos tipos de análisis
- Mejora de visualizaciones
- Optimización de código
- Documentación adicional

---

## 📝 Licencia

Este proyecto es de código abierto y disponible para uso educativo y comercial, ya que la informacion proporcionada no es real.

---

## ✨ Próximos Pasos Recomendados

1. **Análisis Predictivo:** Implementar modelos de forecasting para proyectar ventas futuras
2. **Dashboard Interactivo:** Crear un dashboard con Plotly o Dash
3. **Alertas Automáticas:** Configurar notificaciones para anomalías en ventas
4. **Integración de Datos:** Conectar con sistemas ERP o bases de datos en tiempo real
5. **Machine Learning:** Segmentación de clientes y análisis de churn

---

## 📧 Contacto y Soporte

Para preguntas o soporte sobre este análisis, consulta la documentación dentro de los notebooks o revisa los comentarios en el código.

---

**Última actualización:** Junio 2024  
**Estado del Proyecto:** Activo  
**Versión:** 1.0

