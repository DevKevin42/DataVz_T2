# Taller 2 — Visualización de Series Temporales y Narrativa de Datos: Exportaciones de Ecuador (2023–2025)

## 📌 Información del Proyecto y Equipo

* **Materia:** Visualización Analítica y Diseño (*Visualization Analysis & Design*)
* **Programa:** Maestría en Ciencia de Datos
* **Tema:** Visualización de Series Temporales & Storytelling con Datos aplicado a las exportaciones del Ecuador
* **Integrantes del Equipo:**
  * **Kevin Viteri**
  * **Nancy Altamirano**
  * **Raquel Pacheco**

## 🎯 Objetivo General del Taller

El objetivo de este taller fue aplicar de forma práctica un conjunto completo de técnicas de visualización para series de tiempo temporales, utilizando **datos reales mensuales de exportación del Banco Central del Ecuador (BCE)** correspondientes a **34 meses (Enero 2023 – Octubre 2025)**. 

Se analizaron tanto los **11 productos primarios** (materias primas) como los **10 productos industrializados** (manufacturas con valor agregado), para estudiar la estructura exportadora del país y aprender a transformar análisis exploratorios en narrativas explicativas (*storytelling*) con impacto en la toma de decisiones de políticas públicas.

---

## 📖 Estructura del Taller y Conceptos Desarrollados

El taller se dividió en seis partes lógicas, avanzando desde la teoría fundamental de series temporales hasta la interactividad y la construcción de narrativas visuales persuasivas.

### 📈 Parte 1: Fundamentos de Series Temporales y Descomposición
* **Definición y Datos:** Representación de las exportaciones mensuales como una serie temporal multidimensional (cubo de datos).
* **Componentes Analizados:** Tendencia (Trend), Estacionalidad (Seasonality), Ciclo (Cycle) e Irregularidad/Ruido (Residuals).
* **Descomposición Aditiva del Petróleo:** Se aplicó una media móvil centrada de 6 meses para aislar la tendencia a largo plazo. 
  * *Insight Clave:* Se evidenció que las exportaciones petroleras han sufrido una tendencia a la baja constante (~25% de reducción desde mediados de 2023) con picos estacionales repetitivos cada septiembre y un shock de oferta no estacional en julio de 2025.

### 📐 Parte 2: Taxonomías de Distribución del Espacio
Se estudió cómo optimizar el espacio de la pantalla al visualizar múltiples variables temporales:
1. **Espacio Compartido (Shared-Space):** Superposición de los 5 productos primarios principales (*Petróleo, Bananos, Camarón, Cacao, Flores*) en un único eje Y.
   * *Problema:* El petróleo comprime la escala del resto de productos, limitando la visibilidad de tendencias menores (por ejemplo, Flores).
2. **Espacio Dividido (Split-Space):** Creación de múltiplos pequeños (rejilla 3×4 con Y compartida) para los 11 productos primarios.
   * *Insight Clave:* Se detectó una enorme concentración de ingresos en solo 2 productos (Petróleo y Camarón), haciendo que el país sea altamente vulnerable ante shocks de precios agrícolas o energéticos.

### 🎨 Parte 3: Enfoques Visuales y Métodos de Representación
Se implementó una amplia variedad de gráficos para responder a diferentes preguntas analíticas:
* **Mapas de Calor Temporales (Heatmaps):** Compararon la estacionalidad interanual (filas = meses, columnas = años). Mostraron un crecimiento anual constante de las exportaciones primarias e industrializadas, excepto por la anomalía del desplome de julio de 2025.
* **Vista de Calendario (Calendar View):** A partir de datos mensuales, se simuló una distribución diaria para 2024 introduciendo ruido y un "efecto fin de semana". Reveló con claridad la disminución sistemática en el procesamiento de exportaciones aduaneras los sábados y domingos.
* **Gráficos de Área Apilada y Stream Graphs:** Mostraron la participación porcentual de los grupos Primarios vs. Industrializados.
   * *Insight Clave:* La canasta exportadora ecuatoriana está estancada. La porción primaria permanece rígida en torno al **82%** durante los 34 meses, demostrando nulo avance en la diversificación productiva.
* **Diagramas de Dispersión (Scatter) y Cajas (Box Plots):** Evaluaron la dispersión interanual. Mostraron que mientras el sector primario crece en ingresos pero a costa de un incremento significativo de la volatilidad y riesgo, el sector industrializado crece con una dispersión de datos muy estable.
* **Diagrama de Sankey (Flujo de Exportación):** Mapeó las corrientes de exportación de 2024 de los 5 grandes primarios hacia sus socios estratégicos comerciales (EE. UU., China, Unión Europea, Rusia, Colombia, Otros). 
   * *Detalle:* Evidenció la extrema dependencia del Camarón y Crudo con China, del Crudo y Flores con EE. UU., y el hecho de que Rusia es un mercado casi exclusivo para el Banano ecuatoriano.
* **Coordenadas Paralelas (Parallel Coordinates):** Relacionaron los perfiles mensuales de los 11 productos primarios, coloreados por año (Verde=2023, Amarillo=2024, Rojo=2025). 
   * *Detalle:* Identificó una fuerte correlación positiva entre las exportaciones de Madera y Atún (+0.61) y de Cacao y Madera (+0.58).

### 🖱️ Parte 4: Técnicas Exploratorias Interactivas
Se utilizaron widgets interactivos de Plotly para permitir al usuario realizar análisis autodirigidos:
* **Gráficos de Líneas Dinámicos:** Con botones de control temporal (6 meses, 1 año, Todo), leyendas interactivas para ocultar/mostrar trazas y barras de deslizamiento de rango (*rangeslider*).
* **Dashboard de Múltiples Vistas:** 4 paneles coordinados que muestran desde la tendencia agregada hasta las tasas de crecimiento anuales de cada categoría de producto.
* **Brushing + Linking (Simulado):** Al deslizar y seleccionar una ventana de tiempo en un panel, los otros subgráficos actualizan automáticamente su zoom al mismo periodo exacto para comparar dinámicas (por ejemplo, contrastar el comportamiento de Cacao vs. Petróleo durante el periodo de despegue de precios).

### 🗣️ Parte 5: Storytelling con Datos (Lecciones de Cole Nussbaumer Knaflic)
Se aplicó la metodología del libro *Storytelling with Data* (2015) para rediseñar un gráfico clásico y convertirlo en un argumento persuasivo de política pública:
* **Contexto:** Dirigido al Ministerio de Comercio Exterior para argumentar el despegue de la cadena de valor del Cacao.
* **Rediseño Paso a Paso:**
  1. *Elegir el display:* Línea sobre barra (Lesson 2).
  2. *Eliminar ruido:* Eliminar bordes, cuadrículas negras, y leyendas externas; aplicar etiquetas directas al final de las líneas (Lesson 3).
  3. *Enfocar atención:* Poner todo el fondo histórico en color gris neutral (`#cccccc`) y resaltar únicamente el Cacao en morado y el Petróleo en rojo (Lesson 4).
  4. *Diseño:* Título con estilo de titular de prensa que expone la conclusión principal en lugar del tema, alineado a la izquierda (Lesson 5).
  5. *Narrativa:* Construcción de un panel secuencial de tres fases (Configuración → Complicación → Resolución) que detalla el shock de Covid en 2020, el crecimiento posterior y la necesidad urgente de inversión industrial.

---

## 🛠️ Actividades Prácticas Desarrolladas (Parte 6)

Los integrantes del equipo aplicaron las técnicas a los **10 productos industrializados** y redactaron las interpretaciones correspondientes:

### 🧩 Actividad 1: Descomposición de la serie de Cacao Procesado (`Processed_Cocoa`)
* **Implementación:** Se calculó y superpuso una media móvil centrada de 3 meses para modelar la tendencia del cacao procesado, calculando la desviación estacional.
* **Interpretación:** Se comprobó que el cacao procesado tiene una estacionalidad mucho más suave (desviaciones entre -3.30 y +1.73 MUSD) en comparación con las masivas fluctuaciones del cacao agrícola en bruto. Esto demuestra el **efecto amortiguador de la industrialización**, ya que los procesos de manufactura, almacenamiento y contratos comerciales de largo plazo protegen los flujos de exportación frente a la inestabilidad de las cosechas del campo.

### 📊 Actividad 2: Taxonomías de visualización en los 10 Industrializados
* **Implementación:** Comparación entre un gráfico de líneas en espacio compartido y múltiplos pequeños (rejilla 2×5) en espacio dividido con `sharey=True`.
* **Interpretación:** El espacio dividido permite seguir la trayectoria individual de cada producto. Aunque la disparidad de magnitudes es menor en industrializados que en primarios (100 veces de diferencia entre el mayor y el menor frente a las 1000 veces del sector primario), configurar `sharey=True` sigue comprimiendo casi a cero a productos más pequeños como Sombreros (*Hats*) y Textiles, haciendo necesario el uso de escalas independientes (`sharey=False`) para análisis específicos.

### 🌡️ Actividad 3: Mapa de Calor de los 10 productos industrializados
* **Implementación:** Heatmap con promedio mensual de exportación de cada uno de los 10 industrializados.
* **Interpretación:** Los productos con estacionalidad marcada son los Sombreros (*Hats*), con picos en primavera y valles a fin de año, y los Derivados de Petróleo (*Petrol_Derivatives*), con caídas drásticas en diciembre (temporada de mantenimiento de refinerías). En general, el mapa de calor industrializado tiene bandas horizontales muy homogéneas, lo cual corrobora que la industrialización disminuye sustancialmente la estacionalidad del ingreso de divisas.

### 🖱️ Actividad 4: Gráfico Interactivo de los 10 Industrializados
* **Implementación:** Línea interactiva con Plotly, escalas de color unificadas y tooltip en cada eje X.
* **Interpretación:** El producto más inestable en 2024 fue *Petrol_Derivatives* (desplome del 66.3% a finales de año debido a fallas de refinerías locales). El de mayor crecimiento constante fue *Processed_Cocoa* (+151.3%). Excluyendo el sector de refinados petroleros, la volatilidad de los industrializados es mucho menor y más predecible que la de los recursos primarios.

### 🧬 Actividad 5: Coordenadas Paralelas en Industrializados
* **Implementación:** Gráfico de coordenadas con ejes para las 10 variables industriales y color basado en el año.
* **Interpretación:** Se detectó una fuerte correlación positiva entre Productos del Mar Procesados y Cacao Procesado (+0.81), reflejando la expansión agroindustrial simultánea. También se halló una correlación negativa entre Derivados Petroleros y Cacao Procesado (-0.60). Las líneas se desplazan de forma mucho más coordinada y paralela en el sector industrial que en el primario, lo que sugiere que las exportaciones manufacturadas responden de manera uniforme a condiciones macroeconómicas y logísticas globales comunes.

### 📢 Actividad 6: Storytelling de la Industrialización del Cacao
* **Big Idea del Equipo:** 
  > *"El Ministerio de Comercio Exterior debe canalizar líneas de crédito preferenciales y deducciones de impuestos a las industrias procesadoras de chocolate nacionales para acelerar las exportaciones de cacao procesado, las cuales crecieron un +123% anual entre 2020 y 2024, capturando valor de manufactura local y asegurando divisas estables frente a la volatilidad de los precios agrícolas."*
* **Visualización:** Se construyó un gráfico de líneas altamente pulido que contrasta el crecimiento estable de la agroindustria del Cacao Procesado frente a la volatilidad extrema y caída del resto de categorías industriales.
* **Política:** El gráfico sustenta una política de fomento industrial que mueva al país hacia el valor agregado en origen, creando empleos permanentes y reduciendo la vulnerabilidad a shocks de mercado.

### 🔍 Actividad 7: Brushing y Vinculación
* **Implementación:** Un dashboard interactivo de Plotly con tres paneles vinculados temporalmente (*Petrol_Derivatives*, *Processed_Cocoa*, *Other_Sea_Products*).
* **Interpretación:** Al aislar el periodo final de 2024 (octubre - diciembre), el *brushing* reveló de manera aislada que mientras los derivados de crudo caían un 70% debido a problemas internos del parque refinador nacional, el cacao procesado y la pesca procesada alcanzaban picos históricos.
* **Insight Exclusivo:** Este comportamiento demuestra el desacoplamiento (*decoupling*) del shock energético. De no haberse aplicado el *brushing*, se podría haber concluido erróneamente que la caída de derivados se debió a una recesión industrial sistémica en el Ecuador, en lugar de un problema técnico y operativo localizado en las plantas refinadoras del país.

---

## 📈 Resumen Metodológico de Técnicas Aplicadas

El siguiente cuadro sintetiza los enfoques y productos utilizados a lo largo del taller:

| Concepto Técnico | Tipo de Visualización | Variables Utilizadas |
| :--- | :--- | :--- |
| **Componentes Temporales** | Gráfico de Líneas + Descomposición (Aditiva) | Petróleo (Primario) / Cacao Procesado |
| **Distribución de Espacio** | Espacio Compartido vs. Pequeños Múltiplos | 11 Primarios / 10 Industrializados |
| **Estacionalidad Mensual** | Mapas de Calor Interanuales | Primarios, Industrializados y Agregados |
| **Variabilidad Semanal** | Calendario de Calor Temporal | Exportaciones Totales (Simulación Diaria) |
| **Composición Sectorial** | Gráficos de Áreas Apiladas (Normalizado) | Totales Primarios e Industrializados |
| **Estructura y Rango** | Diagramas de Dispersión e Intercuartiles | Comparativa Primarios vs. Industrializados |
| **Flujos de Comercio** | Diagramas de Sankey Bilaterales | Top 5 Primarios a Socios Comerciales |
| **Correlaciones Multivariadas** | Coordenadas Paralelas con Escala Temporal | Todos los Primarios / Todos los Industrializados |
| **Análisis Exploratorio** | Dashboards Interactivos, Filtros y Deslizadores | Todos los Productos del BCE |
| **Análisis Explicativo** | Narrativa Estilo Knaflic (Resaltado/Anotaciones) | Cacao en grano / Cacao procesado |

---
**Curso de Visualización de Datos** | *Taller 2 por: Nancy Altamirano  Raquel Pacheco y Kevin Viteri*
