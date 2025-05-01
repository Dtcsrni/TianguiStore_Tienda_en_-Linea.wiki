# 🗃️ Modelo de Base de Datos Relacional - TianguiStore

La base de datos de **TianguiStore** está diseñada para garantizar integridad, consistencia y facilidad de consulta, apoyándose en principios de normalización y relaciones entre entidades.

---

## 🧱 Diseño General

Se utilizan tablas que reflejan el modelo de negocio: usuarios, productos, pedidos y categorías. Este diseño permite registrar desde la autenticación de clientes hasta la generación de reportes de compras, todo dentro de un sistema relacional basado en MySQL 8+.

---

## 🔗 Tablas y Propósito

### 📍 usuarios

Contiene información de autenticación y roles.

| Campo         | Tipo         | Descripción                    |
|---------------|--------------|--------------------------------|
| id            | INT PK AI    | Identificador único            |
| nombre        | VARCHAR      | Nombre del usuario             |
| correo        | VARCHAR      | Correo electrónico único       |
| contraseña    | VARCHAR      | Hash bcrypt de la contraseña   |
| rol           | ENUM         | 'cliente' o 'admin'            |

---

### 📦 productos

Catálogo completo de productos disponibles para compra.

| Campo         | Tipo         | Descripción                          |
|---------------|--------------|--------------------------------------|
| id            | INT PK AI    | Identificador único                  |
| nombre        | VARCHAR      | Nombre del producto                  |
| descripcion   | TEXT         | Descripción extensa del producto     |
| precio        | DECIMAL      | Precio unitario                      |
| stock         | INT          | Inventario disponible                |
| categoria_id  | INT FK       | Relación con tabla `categorias`      |

---

### 🗂️ categorias

Clasificación de productos.

| Campo         | Tipo         | Descripción            |
|---------------|--------------|------------------------|
| id            | INT PK AI    | Identificador único    |
| nombre        | VARCHAR      | Nombre de categoría    |

---

### 🧾 pedidos

Transacciones realizadas por usuarios.

| Campo         | Tipo         | Descripción                    |
|---------------|--------------|--------------------------------|
| id            | INT PK AI    | ID único de pedido             |
| usuario_id    | INT FK       | Relación con tabla `usuarios`  |
| fecha         | DATETIME     | Fecha de creación              |
| total         | DECIMAL      | Total monetario                |

---

### 🧮 detalle_pedidos

Tabla intermedia entre `pedidos` y `productos`.

| Campo         | Tipo         | Descripción                            |
|---------------|--------------|----------------------------------------|
| id            | INT PK AI    | Identificador del ítem                 |
| pedido_id     | INT FK       | Relación con `pedidos`                 |
| producto_id   | INT FK       | Relación con `productos`               |
| cantidad      | INT          | Número de unidades                     |
| subtotal      | DECIMAL      | Precio total por ese producto          |

---

## 🔁 Relaciones entre tablas

```plaintext
usuarios      1 ──── N  pedidos
pedidos       1 ──── N  detalle_pedidos
productos     1 ──── N  detalle_pedidos
categorias    1 ──── N  productos
```

---

## 📌 Consideraciones Técnicas

- Motor de almacenamiento: `InnoDB`
- Integridad referencial forzada mediante claves foráneas
- Restricciones UNIQUE en `correo` y `nombre` de categorías
- Normalización hasta 3FN
- Compatibilidad con sistemas de migración en Node.js

---

## 🧪 Consulta avanzada de pedidos

```sql
SELECT u.nombre AS cliente, p.fecha, pr.nombre AS producto, dp.cantidad, dp.subtotal
FROM usuarios u
JOIN pedidos p ON u.id = p.usuario_id
JOIN detalle_pedidos dp ON p.id = dp.pedido_id
JOIN productos pr ON dp.producto_id = pr.id;
```

---

## 📂 Archivos relevantes

- `backend/estructura_completa_tienda_db.sql`  
- `backend/tienda_db.sql`

Este archivo puede regenerar toda la base de datos desde cero si es necesario.