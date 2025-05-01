# 🧱 Estructura del Proyecto TianguiStore

TianguiStore fue concebido como un proyecto modular y mantenible, orientado a la comprensión por parte de estudiantes y desarrolladores. Su diseño permite una separación clara entre backend, frontend, y configuración.

---

## 🧩 Estructura de Carpetas

```
tianguistore/
├── backend/
│   ├── controllers/             # Lógica del negocio (CRUD, reglas)
│   ├── middlewares/             # Validaciones, autenticación, seguridad
│   │   └── validacion/          # Esquemas para express-validator
│   ├── routes/                  # Definición de endpoints RESTful
│   ├── utils/                   # JWT, helpers
│   ├── server.js                # Servidor Express principal
│   ├── db.js                    # Conexión a base de datos MySQL
│   ├── .env                     # Configuración sensible
│   └── estructura_completa_tienda_db.sql
├── public/
│   ├── componentes/             # Navbar, Footer, etc.
│   ├── estilo/                  # CSS con Tailwind personalizado
│   ├── scripts/                 # JS para interacciones cliente
│   ├── imagenes/                # Imágenes de productos y UI
│   ├── *.html                   # Vistas del cliente
├── tests/                       # Casos de prueba futuros (Jest)
└── README.md
```

---

## 🎯 Principios de diseño utilizados

- Arquitectura **MVC** modular
- Separación de capas (controladores, rutas, validaciones)
- Uso de middlewares como primer filtro de seguridad
- Preparado para escalabilidad y futuras integraciones