![Dashboard comercial de RappiPlus](Dashboard_rappiplus.png)

## rappiplus-business-intelligence

# 🚀 Proyecto RappiPlus: De Datos a Decisiones de Negocio

## 📋 Descripción General
Este proyecto evalúa el desempeño comercial, operativo y de producto del servicio **RappiPlus** a lo largo de 2025 para respaldar decisiones basadas en datos. El análisis integra fuentes transaccionales, de catálogo, gasto en marketing, eventos de usuario en base de datos relacional (PostgreSQL) y resultados de un experimento A/B.

### Fuentes de Datos
- **`rappiplus_orders_raw.csv`**: Pedidos, usuarios, fechas, países, dispositivos, fuentes de referencia, productos, cantidades, precios, descuentos y montos totales.
- **`rappiplus_catalog.csv`**: Catálogo de productos, categorías, costos unitarios y proveedores.
- **`rappiplus_marketing_spend.csv`**: Gasto diario en marketing por país, campaña y canal.
- **Base de datos SQL (`events`, `users`, `user_activity`)**: Eventos del embudo de compra, registros de usuarios y actividad posterior al registro.
- **`experiment_checkout_ui.csv`**: Resultados del experimento A/B sobre la interfaz de *checkout* (`control` vs. `tratamiento`).

---

## 🛠️ Flujo del Análisis

### 1. Limpieza y Validación de Calidad de Datos (Python)
- **Pedidos (`orders`)**: Conversión de `fecha_hora_pedido` a `datetime`, estandarización de `pais` (`title()`), eliminación de **100 registros duplicados** (quedando 25,000 filas), imputación de valores nulos (`Desconocido` / `desconocido` en categóricas, mediana en `cantidad` y `precio_unitario`, `0` en `monto_descuento`), corrección de valores negativos con `.abs()`, acotación de *outliers* en `cantidad` al percentil 95 y corrección de errores de escala/ceros en `monto_total` mediante la relación con `precio_unitario * cantidad`. Exportación a `orders_clean.csv`.
- **Catálogo (`catalog`)**: Verificación de 7 productos sin nulos ni duplicados; exportación a `catalog_clean.csv`.
- **Marketing (`marketing`)**: Conversión de `fecha` a `datetime` e imputación de 101 nulos en `canal` como `desconocido`; exportación a `marketing_clean.csv`.

### 2. Rentabilidad y Comportamiento de Ventas
Al cruzar `orders` con `catalog` (24,970 registros emparejados) y consolidar la inversión de marketing:
- **Ingreso total (*revenue*)**: **$9,754,972.86**
- **Costo total de productos**: **$3,842,790.69**
- **Profit bruto (ingresos − costo de producto)**: **$5,912,182.17**
- **Inversión total en marketing**: **$2,871,843.53**
- **Ticket promedio por orden**: **$386.12**
- **Cantidad promedio de productos por orden**: **1.51 unidades**
- **Producto más vendido por volumen**: `Vacuum-Pro-Black` (**6,296 unidades**).
- **Gasto en marketing por canal**:
  - `social`: $918,043.21
  - `organic`: $913,533.01
  - `paid_search`: $863,088.21
  - `desconocido`: $177,179.10 (6.17 % del total)

### 3. Embudo de Conversión (*Funnel* en SQL)
Usuarios únicos por etapa del flujo en la tabla `events`:
1. `first_visit`: 7,796 (100.00 %)
2. `select_item`: 7,582 (97.26 % vs. visita inicial)
3. `add_to_cart`: 7,634 (97.92 % vs. visita inicial)
4. `begin_checkout`: 7,208 (92.46 % vs. visita inicial)
5. `add_payment_info`: 6,250 (80.17 % vs. visita inicial; **86.71 %** de conversión desde `begin_checkout`)
6. `purchase`: 6,240 (**80.04 %** de conversión final desde `first_visit`)

- **Mayor caída relativa entre pasos consecutivos**: Se presenta hacia `add_payment_info` (**86.71 %** de avance desde `begin_checkout`, con una pérdida de 958 usuarios frente a la etapa previa).

### 4. Retención por Cohortes (SQL)
- Se evaluó la retención semanal (`retenido_w1`, `retenido_w2`, `retenido_w3`) uniendo `users` y `user_activity` (8,000 usuarios) agrupados por fecha de registro.
- En este conjunto de datos sintético/precargado, la actividad sigue un patrón regular cada 7 días, por lo que se observa un 100 % en las cohortes evaluadas; en producción se recomienda monitorear caídas reales por cohorte mensual/semanal y segmentar por `tipo_plan` o `dispositivo`.

### 5. Experimento A/B en *Checkout* (Prueba *z* de Proporciones)
- **Muestra**: 10,000 usuarios (`control`: 4,965 usuarios, 779 conversiones; `tratamiento`: 5,035 usuarios, 820 conversiones).
- **Hipótesis**:
  - $H_0$: No hay diferencia en la tasa de conversión entre `tratamiento` y `control`.
  - $H_1$: Existe diferencia en la tasa de conversión entre `tratamiento` y `control` ($\alpha = 0.05$).
- **Resultados**: Estadístico $z \approx -0.8133$, valor $p \approx 0.4161$.
- **Conclusión**: Como $p > 0.05$, **no se rechaza $H_0$**. No hay evidencia estadística suficiente para afirmar que el cambio en la UI del *checkout* mejore o modifique la tasa de conversión de compra por sí solo.

### 6. Dashboard de Business Intelligence
- Estructura diseñada en dos vistas: **Overview Ejecutivo** (KPIs, evolución mensual y YTD de *revenue*/*profit* y desempeño por producto/categoría) y **Detalle / Drill-through** (tabla de órdenes con formato condicional en *profit*, unidades por producto y filtros interactivos).
- **Carpeta / entregables**: [Google Drive del Proyecto](https://drive.google.com/drive/folders/1KexvK_MAgKNDPK_9UpAwMO3G3-Q3XqKO?usp=sharing)

---

## 💡 Recomendaciones Accionables
1. **Revisar precios y descuentos en productos con margen negativo**: Se detectaron órdenes con *profit* negativo (por ejemplo, en `Jacket-Winter-M` y `Laptop-Gaming-16GB` cuando el precio unitario descontado queda por debajo del costo unitario). Conviene auditar topes de descuento y márgenes mínimos por categoría.
2. **Optimizar el paso a información de pago (`add_payment_info`)**: Investigar fricciones justo después de iniciar el *checkout* (métodos de pago disponibles, errores de validación o costos adicionales visibles al final).
3. **Atribuir el canal `desconocido` en marketing**: Reducir el 6.17 % de gasto sin canal identificado mejorando el etiquetado de campañas (`utm` / `id_campaña`).
4. **Iterar el rediseño de *checkout* antes de un despliegue total**: Dado que el experimento A/B no mostró diferencia estadísticamente significativa en conversión, conviene evaluar métricas secundarias (tiempo de sesión, abandono por dispositivo) o probar ajustes más focalizados antes de reemplazar la experiencia actual.

## ⚙️ Cómo ejecutar este proyecto y acceder a los datos

### 1. Acceso a los datasets
Los conjuntos de datos utilizados en este análisis provienen de un entorno educativo controlado (TripleTen) y combinan archivos planos (`.csv`) con consultas extraídas desde una base de datos relacional (**PostgreSQL**).

* **Si el repositorio incluye la carpeta `/data`:** Los archivos `.csv` ya están listos para cargarse de forma local mediante rutas relativas.
* **Si los datos se consultan desde servidor o enlaces externos:** Por políticas de privacidad y peso de archivos, las credenciales de conexión a PostgreSQL no se incluyen en el código público. Para replicar la carga, crea un archivo `.env` en la raíz del proyecto o reemplaza las variables de conexión con tus propias credenciales/archivos locales en la primera celda de configuración del notebook.

### 2. Requisitos previos
Asegúrate de tener instalado **Python 3.9+** y las siguientes librerías principales:
* `pandas` y `numpy` (manipulación y limpieza de datos)
* `scipy` y `statsmodels` (pruebas estadísticas e intervalos de confianza)
* `matplotlib` y `seaborn` (visualización de datos)
* `sqlalchemy` y `psycopg2` *(solo si te conectas directamente a PostgreSQL)*

### 3. Pasos para ejecutar el notebook

#### Opción A: Ejecución local (Jupyter Notebook o VS Code)
1. **Clona este repositorio:**
   ```bash
   git clone [https://github.com/sierraandrey715-bot/rappiplus-business-intelligence.git](https://github.com/sierraandrey715-bot/rappiplus-business-intelligence.git)
   cd rappiplus-business-intelligence
Instala las dependencias necesarias:

```Bash```

pip install pandas numpy scipy matplotlib seaborn jupyter
Abre y ejecuta el análisis:
Inicia Jupyter (jupyter notebook) o abre el archivo .ipynb directamente en Visual Studio Code, selecciona tu kernel de Python y ejecuta las celdas de arriba hacia abajo (Run All).

Opción B: Ejecución en la nube (Google Colab — sin instalación local)
Descarga el archivo .ipynb de este repositorio (o ábrelo directamente desde GitHub en Google Colab).

Sube los archivos .csv correspondientes al panel lateral de archivos de la sesión de Colab y actualiza la ruta de lectura si es necesario.

Ejecuta todas las celdas desde el menú Entorno de ejecución > Ejecutar todas.


### Ajustes rápidos según cada repositorio
* **Para RappiPlus (`Proyecto_Final.ipynb`):** Deja tal cual la mención a PostgreSQL y añade al final una nota breve indicando que el archivo `.pbix` (Power BI) puede abrirse directamente con **Power BI Desktop** (gratuito en Windows).
* **Para Experimento A/B y NovaRetail+:** Si en esos dos repositorios solo usaste archivos `.csv` (sin base de datos SQL), simplemente borra la mención a PostgreSQL, `sqlalchemy` y `psycopg2` para que las instrucciones coincidan exactamente con el código de cada notebook.

¿Quieres que revisemos ahora el punto del **embudo de conversión de RappiPlus** o prefieres pasar directo
