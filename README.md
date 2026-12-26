# Caso 1 · Dashboard de ventas y rentabilidad

## Situación

Una empresa comercial necesita analizar sus ventas, identificar qué productos aportan más utilidad y comparar el desempeño de sus sucursales, vendedores y canales. Tu trabajo consiste en construir y publicar un dashboard interactivo con Python y Streamlit.

Los datos son material de práctica académica y no contienen información personal real.

## Archivos y alcance de la información

| Archivo | Contenido |
|---|---|
| [ventas.csv](ventas.csv) | Fuente de datos del caso |
| [requirements.txt](requirements.txt) | Dependencias iniciales para desarrollar el dashboard |
| [.gitignore](.gitignore) | Exclusiones para el repositorio |

| Característica | Valor |
|---|---|
| Registros | 3 000 líneas de venta |
| Ventas distintas | 1 612 |
| Columnas | 26 |
| Periodo | Del 3 de agosto al 30 de noviembre de 2026: 120 días |
| Sucursales | 4 |
| Ciudades | Lima, Arequipa y Trujillo |
| Productos | 20, agrupados en 5 categorías |
| Moneda | Soles; precios y costos sin IGV |
| Formato | CSV separado por comas, decimales con punto, codificación UTF-8 con BOM |

**Cada fila representa un producto dentro de una venta.** Una venta puede incluir varios productos y ocupar varias filas. `id_detalle` es único, mientras que `id_venta` puede repetirse. Para contar ventas utiliza los valores distintos de `id_venta`.

El archivo contiene fechas, horas, segmentaciones comerciales y variables económicas. Las variables de sucursal, cliente, vendedor, canal y medio de pago se mantienen iguales dentro de una misma venta. Los precios, cantidades y descuentos corresponden a cada línea.

## Diccionario de columnas

| Columna | Tipo esperado | Descripción |
|---|---|---|
| `id_detalle` | Entero | Identificador único de cada línea |
| `id_venta` | Texto | Identificador de la venta; puede aparecer en varias filas |
| `fecha` | Fecha | Fecha de la venta en formato AAAA-MM-DD |
| `hora` | Texto/hora | Hora de la venta en formato HH:MM:SS |
| `sucursal` | Texto | Sucursal que realizó la venta |
| `ciudad` | Texto | Ciudad de la sucursal |
| `distrito` | Texto | Distrito de la sucursal |
| `vendedor` | Texto | Vendedor responsable |
| `canal` | Texto | Tienda física, Página web o WhatsApp |
| `origen_cliente` | Texto | Medio por el que el cliente conoció el negocio |
| `id_cliente` | Texto | Identificador del cliente |
| `segmento_cliente` | Texto | Persona, Emprendedor o Empresa |
| `tipo_cliente` | Texto | Nuevo o Recurrente según sus compras previas dentro del periodo |
| `id_producto` | Texto | Identificador del producto |
| `producto` | Texto | Nombre del producto |
| `categoria` | Texto | Categoría general del producto |
| `subcategoria` | Texto | Clasificación específica del producto |
| `marca` | Texto | Marca del producto |
| `cantidad` | Entero | Unidades de ese producto vendidas en la línea |
| `precio_unitario` | Decimal | Precio de venta de una unidad antes del descuento |
| `costo_unitario` | Decimal | Costo de adquisición de una unidad |
| `descuento_pct` | Número | Descuento porcentual de la línea: 10 significa 10 % |
| `medio_pago` | Texto | Efectivo, Tarjeta, Transferencia o Billetera digital |
| `cuotas` | Entero | Número de cuotas; 1 corresponde al pago en una sola cuota |
| `campania` | Texto | Sin campaña, Semana digital o Fin de mes |
| `modalidad_entrega` | Texto | Retiro en tienda o Entrega a domicilio |

`tipo_cliente = Nuevo` identifica la primera compra observada del cliente dentro del archivo; no permite conocer compras anteriores al periodo. Los descuentos corresponden a toda la cantidad de la línea. Todas las filas corresponden a ventas realizadas; este caso no incluye anulaciones ni devoluciones.

## Lectura del archivo

Después de instalar las dependencias con `python -m pip install -r requirements.txt`, puedes comenzar con una lectura local:

```python
import pandas as pd

df = pd.read_csv("ventas.csv")
df["fecha"] = pd.to_datetime(df["fecha"])
```

Si publicas la fuente en GitHub, abre el CSV, selecciona **Raw** y copia ese enlace. Utiliza el enlace al contenido del archivo, no la página de visualización de GitHub:

```python
URL_CSV = "PEGA_AQUI_EL_ENLACE_RAW_DE_TU_ARCHIVO"
df = pd.read_csv(URL_CSV)
df["fecha"] = pd.to_datetime(df["fecha"])
```

La fuente del caso permanece fija. El procesamiento y las visualizaciones deben realizarse desde el código del dashboard.

## Preparación e indicadores

Calcula estas variables para cada línea:

| Variable | Fórmula |
|---|---|
| Venta bruta | `cantidad × precio_unitario` |
| Descuento monetario | `venta_bruta × descuento_pct / 100` |
| Venta neta | `venta_bruta − descuento_monetario` |
| Costo total | `cantidad × costo_unitario` |
| Utilidad comercial | `venta_neta − costo_total` |

Presenta como mínimo cuatro indicadores, calculados sobre la selección vigente de los filtros:

1. **Ventas netas:** suma de la venta neta.
2. **Utilidad comercial:** suma de la utilidad. No incluye gastos administrativos, financieros ni otros gastos del negocio.
3. **Margen comercial (%):** utilidad total / ventas netas totales × 100. Se calcula a partir de los totales, no promediando los porcentajes de cada fila.
4. **Ticket promedio:** ventas netas totales / cantidad de ventas distintas.

Cuando el usuario filtre productos o categorías, el ticket se interpretará como el importe promedio de los productos seleccionados por cada venta que los incluya.

## Requisitos del dashboard

- Título y breve explicación del objetivo.
- Cuatro indicadores como mínimo.
- Tres filtros como mínimo: rango de fechas, sucursal y categoría.
- Cinco gráficos que respondan preguntas diferentes; utiliza al menos tres tipos de visualización.
- Una tabla con el detalle de la selección.
- Tres conclusiones y una recomendación comercial fundamentadas en los resultados.

Todos los indicadores, gráficos y la tabla deben responder a los filtros. Las categorías de las listas desplegables deben obtenerse de los datos.

Puedes elegir entre estas preguntas o proponer otras equivalentes:

| Pregunta de negocio | Visualización sugerida |
|---|---|
| ¿Cómo evolucionan las ventas netas? | Línea diaria o semanal |
| ¿Qué sucursales aportan más ingresos y utilidad? | Barras comparativas |
| ¿Qué productos generan mayor utilidad? | Ranking de barras horizontales |
| ¿Cómo se distribuyen las ventas por canal o categoría? | Barras apiladas o gráfico de composición |
| ¿Los productos con más ingresos también tienen mayor margen? | Dispersión de ingresos y margen por producto |
| ¿Qué patrones aparecen según el día de la semana? | Barras o mapa de calor |

Usa títulos informativos, unidades y formatos de moneda o porcentaje. Las conclusiones deben describir resultados que el lector pueda comprobar. Las comparaciones de campañas y descuentos muestran asociaciones; por sí solas no demuestran un efecto causal.

## Entrega

- Enlace al dashboard publicado.
- Repositorio con `app.py`, `requirements.txt` y un README que explique cómo ejecutar el proyecto.
- CSV incluido en el repositorio o referencia a su enlace Raw.
- Sustentación de aproximadamente cinco minutos: objetivo, procesamiento, resultados y recomendación.

El repositorio entregado debe poder instalarse con `python -m pip install -r requirements.txt` y ejecutarse con `streamlit run app.py`.

## Evaluación

| Criterio | Puntos |
|---|---:|
| Lectura e identificación de la estructura de la fuente | 2 |
| Procesamiento e indicadores correctos | 4 |
| Calidad y utilidad de los cinco gráficos | 6 |
| Filtros y organización del dashboard | 3 |
| Conclusiones y recomendación | 3 |
| Publicación y documentación | 2 |
| **Total** | **20** |
