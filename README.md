# Ing_Software
 
1.	Requerimientos de usuario

•	RU-01 (Gestión de Compradores): Se necesita registrar y consultar los datos de los clientes para mantener una base de datos centralizada que agilice la facturación y fidelización.

•	RU-02 (Administración de Catálogo): Se necesita dar de alta nuevos productos de cosmética y cuidado personal con su marca, categoría, precio e imagen para tenerlos disponibles en tienda.

•	RU-03 (Operación en Caja): Se necesita procesar las ventas seleccionando el cliente, los productos y sus cantidades para registrar de forma ordenada las operaciones diarias del punto de venta (POS).

2.	Requerimientos Funcionales (RF) y No Funcionales (RNF)
•	RF-01 (Asociado a RU-01): El sistema debe permitir registrar clientes con DNI/RUC, nombres, teléfono y correo electrónico, validando que el número de documento no exista previamente antes de almacenar el registro.

•	RF-02 (Asociado a RU-02): El sistema debe permitir registrar productos cosméticos asociando nombre, marca, categoría (ej. maquillaje, skincare, capilar), precio unitario, stock inicial y carga de imagen referencial.

•	RF-03 (Asociado a RU-03): El sistema debe permitir generar una orden de venta vinculada a un cliente registrado, calcular subtotales por cantidad de productos seleccionados, descontar stock y emitir el comprobante de venta.

•	RNF-01 (Usabilidad e Interfaz): El formulario de punto de venta debe permitir la búsqueda rápida de productos por nombre o marca en menos de 1 segundo para evitar filas en caja.

•	RNF-02 (Integridad y Almacenamiento): Las imágenes de los productos deben optimizarse automáticamente (máximo 2 MB en formato JPG/PNG/WebP) y las ventas deben ejecutarse bajo transacciones atómicas en base de datos.

3.	Historias de usuario

HU-001: Registro de Clientes

•	Como Administrador de la tienda,

•	quiero registrar clientes ingresando sus datos básicos y de contacto,

•	para tener una base de datos centralizada de compradores.

HU-002: Registro de Productos

•	Como Administrador del catálogo,

•	quiero registrar nuevos productos de cosmética y cuidado personal,

•	para ponerlos a disposición de la venta con su precio, marca, categoría e imagen.

HU-003: Registro de Ventas

•	Como Cajero / Administrador,

•	quiero procesar ventas seleccionando productos, cantidades y cliente,

•	para registrar las operaciones diarias en el punto de venta.


