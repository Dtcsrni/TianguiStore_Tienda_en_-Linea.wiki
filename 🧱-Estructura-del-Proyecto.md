# 🧱 Estructura del Proyecto

TianguiStore está organizado como un proyecto monolítico modular. A continuación, se detalla la jerarquía de carpetas y responsabilidades de cada módulo.

```
tianguistore/
├── backend/
│   ├── routes/          # Rutas del backend agrupadas
│   ├── controllers/     # Lógica del negocio
│   ├── models/          # Consultas SQL y acceso a datos
│   ├── middlewares/     # Validaciones, autenticación, seguridad
│   ├── db.js            # Conexión MySQL centralizada
│   ├── auth.js          # Funciones auxiliares de autenticación
│   └── server.js        # Configuración principal de Express
├── public/
│   ├── *.html           # Páginas públicas
│   ├── css/             # Estilos (Tailwind y personalizados)
│   ├── js/              # Scripts del cliente
│   └── images/          # Recursos gráficos
└── routes/              # Modularización de rutas por entidad
```

---

## 🔍 Principios de diseño utilizados

- Patrón **MVC** (Modelo, Vista, Controlador)
- Modularidad por contexto de negocio
- Uso de middlewares para validaciones y control de acceso
- Enrutamiento explícito