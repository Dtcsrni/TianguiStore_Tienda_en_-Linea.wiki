# 🗃️ Modelo de Datos Relacional - TianguiStore (Versión Extendida)

Este modelo representa la base de datos relacional más reciente y avanzada del sistema TianguiStore, incluyendo aspectos de normalización, relaciones, triggers automatizados, y control granular mediante roles y permisos.

---

## 📚 Diseño General

El diseño de la base de datos considera:

- Separación lógica por entidad (productos, usuarios, pedidos, etc.)
- Inclusión de nuevas entidades clave como `estados_pedido`, `roles`, `producto_tipo_pago`, `configuracion_tienda`
- Uso de tipos `JSON` y `ENUM` para mayor flexibilidad y seguridad
- Triggers automáticos para cálculos y ajustes de stock

---

## 🔧 Entidades Principales

### 📋 `estados_pedido`
Gestión de las etapas del proceso de compra. Ejemplo: `pendiente`, `pagado`, `enviado`.

### 🔐 `roles`
Control de acceso y permisos a nivel funcional, usando campos `JSON`.

### 👥 `usuarios`
Tabla central que contiene tanto clientes como repartidores, vendedores, administradores y soporte.

### 🏷️ `marcas`
Contiene el branding y enlaces de cada proveedor.

### 🗂️ `categorias`
Permite clasificar productos y servicios en grupos lógicos.

### 📦 `productos`
Registra todos los artículos y servicios disponibles, con control de stock, publicación, imágenes y tipo de pago habilitado.

### 💳 `producto_tipo_pago`
Define los métodos de pago aceptados para cada producto: efectivo, débito, crédito, transferencia.

### ⚙️ `configuracion_tienda`
Permite gestionar valores del sistema (como banners, colores, límites, configuraciones externas) sin necesidad de modificar código.

### 🧾 `pedidos`
Cada transacción que realiza un cliente es registrada con asignación de estado, vendedor, repartidor y método de pago.

### 📄 `detalle_pedido`
Tabla puente que registra cada producto asociado a un pedido, su cantidad y subtotal calculado automáticamente.

---

## 🔄 Relaciones Clave

```plaintext
usuarios       1 ──── N pedidos (como cliente, vendedor o repartidor)
usuarios       1 ──── N productos (como proveedor)
productos      1 ──── N detalle_pedido
pedidos        1 ──── N detalle_pedido
categorias     1 ──── N productos
marcas         1 ──── N productos
estados_pedido 1 ──── N pedidos
roles          1 ──── N usuarios
```

---

## ⚙️ Triggers Automatizados

### 🔄 Actualización automática del total del pedido

- `trg_actualizar_total_pedido_insert`
- `trg_actualizar_total_pedido_update`
- `trg_actualizar_total_pedido_delete`

Estos triggers recalculan el total de un pedido automáticamente al modificar su detalle.

### 📉 Reducción del stock en tiempo real

- `trg_reducir_stock_producto`: al agregar un producto a un pedido, se descuenta su stock.
- `trg_restaurar_stock_producto`: al eliminar un producto de un pedido, se regresa el stock.

---

## 🧪 Características Avanzadas

- Campos calculados con `GENERATED ALWAYS AS` para subtotales
- Restricciones CHECK en cantidad mínima
- ENUMs con opciones como `status`, `metodo_pago`
- Permisos JSON por rol para escalabilidad y control granular

---

## 📊 Ejemplo de Consulta Avanzada

```sql
SELECT p.pedido_id, u.nombre, pr.nombre AS producto, dp.cantidad, dp.subtotal, ep.estado_nombre
FROM pedidos p
JOIN usuarios u ON p.cliente_id = u.usuario_id
JOIN detalle_pedido dp ON p.pedido_id = dp.pedido_id
JOIN productos pr ON dp.producto_id = pr.producto_id
JOIN estados_pedido ep ON p.estado_id = ep.estado_id;
```

---

## 🧩 Archivos Relevantes

- `tienda_db.sql` → Estructura completa del esquema
- `estructura_completa_tienda_db.sql` → Versión completa con inserts base

---

> Este modelo fue desarrollado para representar un sistema realista, robusto y escalable, útil tanto en escenarios de producción como educativos. Su diseño permite extender funcionalidades fácilmente, integrar nuevos roles, y automatizar procesos clave mediante triggers y configuraciones dinámicas.