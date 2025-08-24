# Index:

## [Enunciado](https://github.com/mlozanor/analisis-y-modelado-de-datos/wiki/Entrega:-Modelo-multidimensional-y-base-de-datos-(T)#enunciado)

## [Entregable](https://github.com/mlozanor/analisis-y-modelado-de-datos/wiki/Entrega:-Modelo-multidimensional-y-base-de-datos-(T)#entregable-1)

<html>
<body>
<!--StartFragment--><h1 id="enunciado" style="box-sizing: border-box; font-size: 2em; margin: 24px 0px 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid rgb(234, 236, 239); color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Enunciado</h1><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Ahora que sabe cómo crear modelos multidimensionales y hacer sentencias básicas con SQL, lo que debe hacer en la primera parte de esta tarea, es practicar la competencia de modelar con<span> </span><strong style="box-sizing: border-box; font-weight: 600;">un caso diferente al de Wide World Importers (WWI)</strong>. En la segunda parte, vas a crear en una base de datos relacional las tablas que representan el modelo multidimensional compartido de Wide World Importers (WWI), poblarlas y consultarlas. A continuación encuentras el detalle de las actividades a realizar:</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: 600;">1. MODELO MULTIDIMENSIONAL</strong>: Proponga un modelo multidimensional para el siguiente caso, incluya detalles del modelo como el nivel de granularidad y aclaraciones que considere importantes, como parte de la entrega del mismo. Esta parte<span> </span><strong style="box-sizing: border-box; font-weight: 600;">NO</strong><span> </span>incluye la creación de tablas ni su población y el tema es distinto al del punto 2.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: 600;">MovilidadALPES</strong></p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">La secretaria de movilidad de los Alpes como cabeza del sector Movilidad y autoridad de tránsito y transporte, presta servicios, planea y formula las políticas del sector, generando condiciones de movilidad acordes con las necesidades de la población de Bogotá D. C, … – Documento sobre la misión de la entidad. Uno de sus objetivos es aumentar la cobertura y efectividad de la presencia en vía y una de las metas que persigue es la reducción de accidentes con muertos.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Asociado a un siniestro se tiene una descripción del mismo que incluye: Fecha, dirección, causa (exceso de velocidad, alcoholemia, etc.), gravedad (solo daños, con heridos, con muertos) y características del entorno. El entorno hace referencia a elementos como si la vía estaba lisa – porque había llovido, si había cerca un hueco, si es muy oscuro el lugar, entre otros. Con respecto a ese entorno se registra la característica principal y una secundaria. Adicionalmente, se registra información de los actores involucrados en el mismo, de los cuales se tiene el tipo de documento, número de documento, edad, sexo, tipo de actor (peatón, ciclista, motociclista, pasajero o conductor de carro), y el estado (herido valorado, herido hospitalizado, muerto), y el vehículo asociado, del cual se tiene la placa, la marca (Renault, Mazda, etc.), la clase (automóvil, bus, buseta, motocicleta) y el servicio (público colectivo, público individual, privado, diplomático). De cada actor/vehículo, involucrado en el siniestro, el policía de tránsito asigna una calificación del nivel de daños humanos y materiales entre 1 y 10, siendo 10 el puntaje más alto del daño y un valor estimado de daños materiales.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Cuando se habla de analizar los siniestros, los expertos en seguridad vial identifican tres perspectivas de análisis: actores involucrados, infraestructura y entorno. La infraestructura corresponde al lugar donde ocurre el accidente y a sus características. Esta información contiene la dirección exacta, la localidad (e.g., Usaquén, chapinero), la Unidad de Planeamiento Zonal (UPZ – área urbana más pequeña que una localidad), y la Zona de Análisis de Transporte (ZAT). Una localidad está compuesta por varias UPZ y una UPZ está compuesta por varias ZAT.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">La Secretaría desea identificar causas de diferentes tipos de siniestros, con el fin de formular políticas que lleven a la reducción de los mismos. En particular se hace preguntas del estilo: ¿Cuáles son las principales causas de los siniestros que ocurren en horas de la noche, donde hay por lo menos una motocicleta involucrada?,¿Qué tipos de actores están involucrados en más siniestros? ¿Cuáles son los actores que más muertes han registrado en los últimos años en siniestros? ¿Cuáles son los días de la semana y horas en los que se producen más siniestros y las características de los mismos? ¿Qué vehículos están más involucrados en siniestros y qué características tienen? ¿Hay marcas de carros que están involucradas en mayor número de siniestros?</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: 600;">2. MODELO ROLAP CASO MOVIMIENTOS WWImporters</strong>: A partir del requerimiento analítico, modelo multidimensional y sentencias de creación de tablas que se dan como insumo para esta tarea, prepare los siguientes entregables. Es importante que mantenga las tablas creadas para que los tutores puedan validar las consultas en el momento de calificar su tarea.</p><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: 600;">Entregable CREATE</strong>: Defina las sentencias para crear las tablas de<span> </span><strong style="box-sizing: border-box; font-weight: 600;">cliente</strong><span> </span>y<span> </span><strong style="box-sizing: border-box; font-weight: 600;">movimiento</strong><span> </span>de acuerdo con el modelo multidimensional que se comparte.</li><li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Entregable INSERT</strong>: Defina las sentencias para la inserción de 5 registros en todas las tablas del modelo multidimensional de<span> </span><strong style="box-sizing: border-box; font-weight: 600;">movimientos</strong>.</li><li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Entregable SELECT</strong>: Defina las sentencias para consultar los datos de manera que le permita resolver el requerimiento analítico sobre<span> </span><strong style="box-sizing: border-box; font-weight: 600;">movimientos</strong>.</li><li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Entregable EJECUTAR</strong>: Ejecute las sentencias para crear, insertar y consultar la base de datos que refleje el modelo multidimensional dado y muestre los resultados obtenidos.</li></ul>
Tema analítico | Análisis requeridos o inferidos | Categoría del análisis (*) | Procesos de negocio | Fuentes de datos
-- | -- | -- | -- | --
Movimientos en el inventario de WWI | Visualizar el número de productos que se movieron en el inventario en un rango de fechas por cliente, proveedor, y/o tipo de transacción | Consultas SQL | Inventario | Movimientos, Tipos de transacción, Proveedores, Clientes y Productos

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img src="https://misw-4402-analisis-y-modelado-de-datos.github.io/guias/Tareas/Img/Modelo%20movimiento.png" alt="Modelo moimientos" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: rgb(255, 255, 255);"></p><h3 id="herramientas-de-modelado-online" style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Herramientas de modelado online:<a class="anchorjs-link " href="https://misw-4402-analisis-y-modelado-de-datos.github.io/guias/Tareas/TareaModelado#herramientas-de-modelado-online" aria-label="Anchor" data-anchorjs-icon="" style="box-sizing: border-box; background-color: transparent; color: rgb(3, 102, 214); text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h3><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;">LucidChart: https://www.lucidchart.com/pages/es</li><li style="box-sizing: border-box; margin-top: 0.25em;">GenMyModel: https://www.genmymodel.com/</li></ul><h3 id="recuerde" style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Recuerde:<a class="anchorjs-link " href="https://misw-4402-analisis-y-modelado-de-datos.github.io/guias/Tareas/TareaModelado#recuerde" aria-label="Anchor" data-anchorjs-icon="" style="box-sizing: border-box; background-color: transparent; color: rgb(3, 102, 214); text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h3><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 0px !important; color: rgb(36, 41, 46); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;">En estos modelos multidimensionales se debe identificar claramente la tabla de hechos</li><li style="box-sizing: border-box; margin-top: 0.25em;">Revise los errores frecuentes dados en videos de la semana y valide que su modelo no los tenga</li></ul><!--EndFragment-->
</body>
</html>


# ENTREGABLE:

## 1.Modelo dimensional(60 puntos): completitud y correctitud del modelo propuesto.   
<img width="997" height="761" alt="image" src="https://github.com/user-attachments/assets/8d00f3e2-f96c-4e26-86a7-783007ae0cab" />

## 2. Scripts de inserción de datos en las tablas (2 filas por tabla)(20 puntos): completitud y correctitud & 3.Sentencias SQL (20 puntos): completitud y correctitud.   

[Archivo SQL con el Script del entregable CREATE, INSERT, SELECT.sql](https://github.com/user-attachments/files/21958994/Script.con.entregable.CREATE.INSERT.SELECT.sql)

### Vista Script por secciones mas su ejecucion

#### **Entregable CREATE: Defina las sentencias para crear las tablas de cliente y movimiento de acuerdo con el modelo multidimensional que se comparte y tener en cuanta Incluir las llaves foráneas a nivel de la tabla de hechos**
```ruby
-- Creación de la tabla Producto
CREATE TABLE Producto (
    ID_Producto_DWH INT PRIMARY KEY,
    ID_Producto_T INT,
    Nombre VARCHAR(255),
    Marca VARCHAR(255),
    Color VARCHAR(50),
    Necesitarefrigeracion BOOLEAN,
    Dias_tiempo_entrega INT,
    cantidad_por_salida INT,
    Precio_minorista_recomendado DECIMAL(10 , 2 ),
    Impuesto DECIMAL(5 , 2 ),
    Precio_unitario DECIMAL(10 , 2 )
);

-- Creación de la tabla Proveedor
CREATE TABLE Proveedor (
    ID_Proveedor_DWH INT PRIMARY KEY,
    ID_Proveedor_T INT,
    Nombre VARCHAR(255),
    Categoria VARCHAR(100),
    Contacto_principal VARCHAR(255),
    Dias_pago INT,
    Codigo_postal VARCHAR(20)
);

-- Creación de la tabla Cliente
CREATE TABLE Cliente (
    ID_Cliente_DWH INT PRIMARY KEY,
    ID_Cliente_T INT,
    Nombre VARCHAR(255),
    ClienteFactura VARCHAR(255),
    ID_CiudadEntrega_DWH INT,
    LimiteCredito DECIMAL(10, 2),
    FechaAperturaCuenta DATE,
    DiasPago INT,
    NombreGrupoCompra VARCHAR(255),
    NombreCategoria VARCHAR(255)
);

-- Creación de la tabla Fecha
CREATE TABLE Fecha (
    ID_Fecha_DWH INT PRIMARY KEY,
    Fecha DATE,
    Dia INT,
    Mes INT,
    Anio INT,
    Numero_semana_ISO INT
);

-- Creación de la tabla TipoTransaccion
CREATE TABLE TipoTransaccion (
    ID_Tipo_transaccion_DWH INT PRIMARY KEY,
    ID_Tipo_transaccion_T INT,
    Tipo VARCHAR(100)
);

-- Creación de la tabla Hecho_Movimiento
CREATE TABLE Hecho_Movimiento (
    ID_Hecho_Movimiento INT PRIMARY KEY AUTO_INCREMENT,
    ID_Fecha_DWH INT,
    ID_Producto_DWH INT,
    ID_Proveedor_DWH INT,
    ID_Cliente_DWH INT,
    ID_Tipo_transaccion_DWH INT,
    Cantidad INT,
    FOREIGN KEY (ID_Fecha_DWH) REFERENCES Fecha(ID_Fecha_DWH),
    FOREIGN KEY (ID_Producto_DWH) REFERENCES Producto(ID_Producto_DWH),
    FOREIGN KEY (ID_Proveedor_DWH) REFERENCES Proveedor(ID_Proveedor_DWH),
    FOREIGN KEY (ID_Cliente_DWH) REFERENCES Cliente(ID_Cliente_DWH),
    FOREIGN KEY (ID_Tipo_transaccion_DWH) REFERENCES TipoTransaccion(ID_Tipo_transaccion_DWH)
);
```
* prueba de ejecucion en MySQL WorkBench
<img width="1650" height="253" alt="image" src="https://github.com/user-attachments/assets/af51cc2c-577a-4839-9597-203f969b7f33" />

#### **Entregable INSERT:Defina las sentencias para la inserción de 5 registros en todas las tablas del modelo multidimensional de movimientos.**
```ruby
-- Inserción de 5 registros en la tabla Fecha
INSERT INTO Fecha (ID_Fecha_DWH, Fecha, Dia, Mes, Anio, Numero_semana_ISO) VALUES
(20250801, '2025-08-01', 1, 8, 2025, 31),
(20250802, '2025-08-02', 2, 8, 2025, 31),
(20250803, '2025-08-03', 3, 8, 2025, 31),
(20250804, '2025-08-04', 4, 8, 2025, 32),
(20250805, '2025-08-05', 5, 8, 2025, 32);

-- Inserción de 5 registros en la tabla Producto
INSERT INTO Producto (ID_Producto_DWH, ID_Producto_T, Nombre, Marca, Color, Necesitarefrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Impuesto, Precio_unitario) VALUES
(101, 1, 'Laptop', 'TechCorp', 'Gris', 0, 3, 1, 1200.00, 0.19, 1000.00),
(102, 2, 'Mouse inalambrico', 'Perifery', 'Negro', 0, 2, 5, 25.00, 0.19, 20.00),
(103, 3, 'Teclado mecanico', 'Keyboards Inc', 'Blanco', 0, 4, 2, 80.00, 0.19, 65.00),
(104, 4, 'Monitor 27"', 'DisplayTech', 'Negro', 0, 5, 1, 350.00, 0.19, 300.00),
(105, 5, 'Auriculares', 'AudioGear', 'Rojo', 0, 2, 3, 50.00, 0.19, 40.00);

-- Inserción de 5 registros en la tabla Proveedor
INSERT INTO Proveedor (ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_principal, Dias_pago, Codigo_postal) VALUES
(201, 1, 'Global Supplies', 'Electronicos', 'Juan Perez', 30, '12345'),
(202, 2, 'Tech Wholesale', 'Hardware', 'Maria Lopez', 45, '67890'),
(203, 3, 'Components R Us', 'Piezas', 'Carlos Gomez', 60, '11122'),
(204, 4, 'Audio Distributors', 'Audio', 'Ana Rodriguez', 30, '33344'),
(205, 5, 'Screen Kings', 'Pantallas', 'Pedro Garcia', 45, '55566');

-- Inserción de 5 registros en la tabla Cliente
INSERT INTO Cliente (ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra, NombreCategoria) VALUES
(301, 1, 'Cliente A', 'Cliente A Factura', 1, 5000.00, '2024-01-15', 30, 'Grupo A', 'Corporativo'),
(302, 2, 'Cliente B', 'Cliente B Factura', 2, 10000.00, '2023-05-20', 45, 'Grupo B', 'Retail'),
(303, 3, 'Cliente C', 'Cliente C Factura', 3, 7500.00, '2024-03-10', 30, 'Grupo A', 'Corporativo'),
(304, 4, 'Cliente D', 'Cliente D Factura', 4, 2500.00, '2023-11-01', 60, 'Grupo C', 'Online'),
(305, 5, 'Cliente E', 'Cliente E Factura', 5, 15000.00, '2024-06-25', 45, 'Grupo B', 'Retail');

-- Inserción de 5 registros en la tabla TipoTransaccion
INSERT INTO TipoTransaccion (ID_Tipo_transaccion_DWH, ID_Tipo_transaccion_T, Tipo) VALUES
(401, 1, 'Venta'),
(402, 2, 'Devolucion'),
(403, 3, 'Entrada de inventario'),
(404, 4, 'Salida de inventario'),
(405, 5, 'Transferencia');

-- Inserción de 5 registros en la tabla Hecho_Movimiento
INSERT INTO Hecho_Movimiento (ID_Fecha_DWH, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_transaccion_DWH, Cantidad) VALUES
(20250801, 101, 201, 301, 401, 10),
(20250802, 102, 202, 302, 404, 5),
(20250803, 103, 203, 303, 403, 20),
(20250804, 104, 204, 304, 401, 8),
(20250805, 105, 205, 305, 404, 15);

```

* prueba de ejecucion en MySQL WorkBench

<img width="1653" height="255" alt="image" src="https://github.com/user-attachments/assets/b1eb64f3-a5db-4a13-9775-3497721fe352" />

#### **Entregable Entregable SELECT: Visualizar el número de productos que se movieron en el inventario en un rango de fechas por cliente, proveedor, y/o tipo de transacción**

```ruby
SELECT
    f.Fecha,
    c.Nombre AS Nombre_Cliente,
    pr.Nombre AS Nombre_Proveedor,
    tt.Tipo AS Tipo_Transaccion,
    SUM(hm.Cantidad) AS Cantidad_Total_Movida
FROM
    Hecho_Movimiento AS hm
JOIN
    Fecha AS f ON hm.ID_Fecha_DWH = f.ID_Fecha_DWH
JOIN
    Cliente AS c ON hm.ID_Cliente_DWH = c.ID_Cliente_DWH
JOIN
    Proveedor AS pr ON hm.ID_Proveedor_DWH = pr.ID_Proveedor_DWH
JOIN
    TipoTransaccion AS tt ON hm.ID_Tipo_transaccion_DWH = tt.ID_Tipo_transaccion_DWH
WHERE
    f.Fecha BETWEEN '2025-08-01' AND '2025-08-05' -- Rango de fechas
GROUP BY
    f.Fecha,
    c.Nombre,
    pr.Nombre,
    tt.Tipo
ORDER BY
    f.Fecha, c.Nombre;
```
* prueba de ejecucion en MySQL WorkBench
<img width="1638" height="852" alt="image" src="https://github.com/user-attachments/assets/67ddb954-956b-4489-9857-6aa89e8656ef" />
<img width="747" height="178" alt="image" src="https://github.com/user-attachments/assets/4803c931-0c1c-46ab-8929-40e52f30c74c" />




