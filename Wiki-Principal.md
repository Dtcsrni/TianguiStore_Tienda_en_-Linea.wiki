# 🛒 Bienvenido al Wiki de TianguiStore

**TianguiStore** es una plataforma de tienda en línea desarrollada con tecnologías modernas como Node.js, Express.js, MySQL y Tailwind CSS. Diseñada específicamente para PyMEs mexicanas, su enfoque es ofrecer una solución accesible, segura y escalable.

Este Wiki tiene como objetivo centralizar la documentación técnica, funcional y de arquitectura para desarrolladores, colaboradores y usuarios técnicos interesados en desplegar o contribuir al proyecto.

---

## 📘 Índice del Wiki

- [🔧 Instalación y Configuración](#-instalación-y-configuración)
- [🧱 Estructura del Proyecto](#-estructura-del-proyecto)
- [🗃️ Modelo de Base de Datos](#-modelo-de-base-de-datos)
- [🛡️ Seguridad y Validaciones](#-seguridad-y-validaciones)
- [🚀 Hoja de Ruta y Futuras Funciones](#-hoja-de-ruta-y-futuras-funciones)
- [📄 Licencia y Uso](#-licencia-y-uso)

---

## 🔧 Instalación y Configuración

### Prerrequisitos
- Node.js >= 18.x
- MySQL >= 8.0
- Git
- Navegador moderno (recomendado: Edge o Chrome)

### Pasos Iniciales

```bash
# Clonar el repositorio
git clone https://github.com/Dtcsrni/TianguiStore_Tienda_en_-_Linea.git
cd TianguiStore_Tienda_en_-_Linea

# Instalar dependencias del backend
cd backend
npm install

# Crear archivo .env
touch .env
```

### Variables de entorno

```
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tu_clave
DB_NAME=tianguistore
JWT_SECRET=secretoseguro
```

### Base de datos

Importa el archivo `database/schema.sql` en tu gestor de MySQL favorito para generar las tablas necesarias.

---

## 🧱 Estructura del Proyecto

```
tianguistore/
├── backend/
│   ├── routes/            # Definición de endpoints
│   ├── controllers/       # Lógica del negocio
│   ├── models/            # Consultas SQL
│   ├── middlewares/       # Validaciones y seguridad
│   └── server.js          # Config principal
├── frontend/
│   ├── pages/             # HTML y vistas
│   ├── scripts/           # Lógica de interacción
│   └── styles/            # Estilos con Tailwind
└── database/
    └── schema.sql         # Script SQL
```

---

## 🗃️ Modelo de Base de Datos

- `usuarios(id, nombre, correo, contraseña, rol)`
- `productos(id, nombre, descripcion, precio, stock, categoria_id)`
- `categorias(id, nombre)`
- `pedidos(id, usuario_id, fecha, total)`
- `detalle_pedidos(id, pedido_id, producto_id, cantidad, subtotal)`

### Relaciones
- 1 usuario tiene muchos pedidos
- 1 pedido tiene muchos productos (detalle)
- 1 categoría agrupa muchos productos

---

## 🛡️ Seguridad y Validaciones

### Autenticación
- Login por JWT
- Contraseñas cifradas con bcrypt
- Middleware de autorización por rol

### Validaciones
- `express-validator` para validar datos de entrada
- `validator.js` para sanitizar inputs

### Seguridad HTTP
- `helmet`: cabeceras seguras
- `express-rate-limit`: protección anti-fuerza bruta
- `hpp`: evita parámetros duplicados maliciosos

---

## 🚀 Hoja de Ruta y Futuras Funciones

### Planeado para v1.0 beta (Q4 2025):
- 2FA para usuarios admin
- Panel de métricas en tiempo real (socket.io)
- Notificaciones por correo (nodemailer)
- Dashboard administrativo con logs de acceso
- Reportes PDF de pedidos e inventario
- CI/CD con GitHub Actions
- Documentación OpenAPI (Swagger UI)

---

## 📄 Licencia y Uso

### Uso Educativo o Familiar
- Gratuito para uso no comercial y académico
- Requiere conservar créditos del autor

### Licencia Comercial
- Contactar al autor para obtener licencia empresarial
- Prohibida su redistribución sin autorización

📬 **Contacto del autor:** armsystechno@gmail.com  
👤 **Autor:** I.S.C. Erick Renato Vega Ceron

> "Hecho en México 🇲🇽 para impulsar la digitalización de las PyMEs con herramientas accesibles, seguras y éticas."

---
