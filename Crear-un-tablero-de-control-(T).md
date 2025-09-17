# Entregables

## 1. Mock-up del Tablero
### Mock-up a mano
![WhatsApp Image 2025-09-16 at 7 21 30 PM](https://github.com/user-attachments/assets/4da2681f-2ae3-4baa-9d5f-54d7301e071b)
### Mock-up con herramientas de lookerstudio

![Crear_un_tablero_de_control_(T) (1)_page-0001](https://github.com/user-attachments/assets/e9c709f7-000f-4cb7-9241-74dd5bbe3262)



## 📊 Mock-up del Tablero de Control

El tablero de control se organizó en **secciones jerárquicas y claras**, priorizando la facilidad de análisis y la interacción del usuario final.

### 1. Encabezado superior
- Incluye el **título del tablero**.
- Barra de **filtros globales** (Fecha, Cliente, Proveedor, Tipo de Transacción) que afectan a todos los gráficos.

### 2. Gráficos principales (parte superior)
- **Movimientos por Cliente** → gráfico de barras con el top de clientes según unidades movidas.
- **Movimientos por Proveedor** → gráfico de barras para identificar a los proveedores con mayor participación en el inventario.
- **Movimientos por Tipo de Transacción** → gráfico que desglosa entradas, salidas y ajustes de inventario.

### 3. Gráficos complementarios (parte media)
- **Movimientos por Producto** → gráfico de barras que muestra los productos con mayor rotación.
- **Evolución en el Tiempo** → gráfico de líneas o barras que muestra la tendencia de movimientos mes a mes.

### 4. Vista Detallada (parte inferior)
- **Tabla dinámica** con columnas:
  - Fecha
  - Cliente
  - Proveedor
  - Producto
  - Tipo de Transacción
  - Cantidad

Esta tabla permite un análisis granular y funciona como un **drill-down** del tablero.

---

## 2. Tablero Funcional y Video Técnico

### [Link tablero funcional en lookerstudio (editable) ](https://lookerstudio.google.com/reporting/10293075-326e-4879-80eb-ee821898237e)
---
## 3. Análisis de Caso de Uso

### Análisis de Caso de Uso

### Rol y Área:
El tablero de control está diseñado principalmente para el Gerente de Logística, dentro del área de Cadena de Suministro de Wide World Importers.

### Nuevo Hallazgo (Insight):
Al analizar los movimientos de inventario filtrados por cliente y tipo de transacción, el tablero revela que ciertos clientes realizan altos volúmenes de devoluciones en un rango de fechas específico, lo que genera costos adicionales de almacenamiento y transporte.

### Alineación Estratégica:
Este hallazgo se alinea con los objetivos de eficiencia operativa de WWI, ya que permite identificar patrones de comportamiento de clientes y proveedores, optimizando la gestión de inventarios y reduciendo costos asociados a movimientos innecesarios.

### Acción Sugerida:
El Gerente de Logística puede implementar políticas de control de devoluciones o acuerdos más estrictos con proveedores/clientes para disminuir la frecuencia de estos movimientos. Además, puede ajustar la planeación de inventario para priorizar productos con menor rotación y mejorar la disponibilidad de los más demandados.