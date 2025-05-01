# 🗃️ Modelo de Base de Datos

El modelo de datos está normalizado hasta 3FN y utiliza claves primarias y foráneas para mantener la integridad referencial.

---

## 🔑 Tablas principales

- **usuarios**: guarda credenciales y roles
- **productos**: catálogo disponible
- **categorias**: clasificación de productos
- **pedidos**: transacciones
- **detalle_pedidos**: ítems en cada pedido

---

## 🔄 Relaciones entre tablas

- Un usuario tiene muchos pedidos
- Un pedido contiene varios productos
- Un producto pertenece a una categoría
- `detalle_pedidos` actúa como tabla puente

---

## 📘 Ejemplo de consulta compleja

```sql
SELECT u.nombre AS cliente, p.fecha, pr.nombre AS producto, dp.cantidad
FROM usuarios u
JOIN pedidos p ON u.id = p.usuario_id
JOIN detalle_pedidos dp ON p.id = dp.pedido_id
JOIN productos pr ON dp.producto_id = pr.id;
```