# Normalización de Bases de Datos 8

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión de inventario, depósitos, proveedores y órdenes de compra, recorriendo desde la forma no normalizada o inicial (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN), abarcando productos, depósitos, stock, proveedores, relación producto-proveedor, órdenes de compra y detalle de orden de compra.

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `id_codigo_barra`, `Producto_desc`, `peso / dimensiones`, `stock_general`, `id_Deposito`, `Deposito_nombre / direccion / tel`, `cargo_resp / tel`, `cantidad_stock`, `ubicación / fecha_act`, `id_CUIT`, `razon_social`, `pais_origen / contacto`, `Correo_electronico`, `precio_costo / cond_pago`, `stock_prov`, `id_nroOrden`, `fecha_emision / estado`, `deposito_destino`, `cantidad_pedida / precioPactado`, `subtotal`



### Primera Forma Normal (1FN)

Se atomizan los atributos y se separan los registros en columnas individuales:

* `id_codigo_barra`, `Producto_desc`, `id_Deposito`, `Deposito_nombre`, `cantidad_stock`, `ubicación`, `id_CUIT`, `razon_social`, `precio_costo`, `condicion_pago`, `id_nroOrden`, `fecha_emision`, `estado_orden`, `cantidad_pedida`, `precioPactado`, `subtotal`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Productos 2FN

* **PK (Clave Primaria):** `id_codigo_barra`
* **Atributos:**
* `descripción`
* `peso`
* `dimensiones`
* `Stock`





### 2. Depositos 2FN

* **PK (Clave Primaria):** `id_Deposito`
* **Atributos:**
* `nombre`
* `dirección`
* `cargo_responsable`
* `teléfono`





### 3. Stock 2FN

* **FK (Claves Foráneas):**
* `id_codigo_barra` (asociado a Productos)
* `id_Deposito` (asociado a Depositos)


* **Atributos:**
* `cantidad_stock`
* `ubicación`
* `fecha_actualización`





### 4. Proveedores 2FN

* **PK (Clave Primaria):** `id_CUIT`
* **Atributos:**
* `razon_social`
* `país_de_origen`
* `persona_de_contacto`
* `Correo_electronico`





### 5. Producto_Proveedor 2FN

* **FK (Claves Foráneas):**
* `id_codigo_barra` (asociado a Productos)
* `id_CUIT` (asociado a Proveedores)


* **Atributos:**
* `cantidad_de_stock`
* `precio_costo`
* `condicion_de_pago`





### 6. Ordenes_de_Compra 2FN

* **PK (Clave Primaria):** `id_nroOrden`
* **FK (Claves Foráneas):**
* `id_CUIT` (asociado a Proveedores)
* `id_Deposito` (asociado a Depositos)


* **Atributos:**
* `fecha_de_emision`
* `estado`
* `deposito_de_destino`





### 7. Detalle_Orden_Compra 2FN

* **FK (Claves Foráneas):**
* `id_nroOrden` (asociado a Ordenes_de_Compra)
* `id_codigo_barra` (asociado a Productos)


* **Atributos:**
* `cantidad_pedida`
* `precioPactado`
* `subtotal`





---

## Estructura de Tablas y Atributos (3FN)

### 1. Productos 3FN

* **PK (Clave Primaria):** `id_codigo_barra`
* **Atributos:**
* `descripción`
* `peso`
* `dimensiones`
* `Stock`





### 2. Depositos 3FN

* **PK (Clave Primaria):** `id_Deposito`
* **Atributos:**
* `nombre`
* `dirección`
* `cargo_responsable`
* `teléfono`





### 3. Stock 3FN

* **FK (Claves Foráneas):**
* `id_codigo_barra` (asociado a Productos)
* `id_Deposito` (asociado a Depositos)


* **Atributos:**
* `cantidad_stock`
* `ubicación`
* `fecha_actualización`





### 4. Proveedores 3FN

* **PK (Clave Primaria):** `id_CUIT`
* **Atributos:**
* `razon_social`
* `país_de_origen`
* `persona_de_contacto`
* `Correo_electronico`





### 5. Producto_Proveedor 3FN

* **FK (Claves Foráneas):**
* `id_codigo_barra` (asociado a Productos)
* `id_CUIT` (asociado a Proveedores)


* **Atributos:**
* `cantidad_de_stock`
* `precio_costo`
* `condicion_de_pago`





### 6. Ordenes_de_Compra 3FN

* **PK (Clave Primaria):** `id_nroOrden`
* **FK (Claves Foráneas):**
* `id_CUIT` (asociado a Proveedores)
* `id_Deposito` (asociado a Depositos)


* **Atributos:**
* `fecha_de_emision`
* `estado`
* `deposito_de_destino`





### 7. Detalle_Orden_Compra 3FN

* **FK (Claves Foráneas):**
* `id_nroOrden` (asociado a Ordenes_de_Compra)
* `id_codigo_barra` (asociado a Productos)


* **Atributos:**
* `cantidad_pedida`
* `precioPactado`
* `subtotal`





---

## Relaciones Principales

* **Productos y Depositos (`Stock`):** La existencia, ubicación y actualización del inventario por depósito se gestionan vinculando `id_codigo_barra` e `id_Deposito`.
* **Productos y Proveedores (`Producto_Proveedor`):** La relación entre artículos y proveedores, incluyendo costos, condiciones de pago y stock del proveedor, se modela mediante `id_codigo_barra` e `id_CUIT`.
* **Proveedores, Depositos y Ordenes_de_Compra:** Cada orden de compra (`id_nroOrden`) se asocia a un proveedor (`id_CUIT`) y a un depósito (`id_Deposito`).
* **Ordenes_de_Compra y Productos (`Detalle_Orden_Compra`):** Los productos solicitados en cada orden, junto con su cantidad, precio pactado y subtotal, se registran vinculando `id_nroOrden` e `id_codigo_barra`.




<img width="2812" height="862" alt="Normalización8 drawio" src="https://github.com/user-attachments/assets/5d90d6da-cb46-49dc-9741-da2862d0269d" />
