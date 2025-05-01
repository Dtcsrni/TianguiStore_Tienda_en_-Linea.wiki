# 🧱 Estructura del Proyecto

TianguiStore está organizado como un proyecto monolítico modular. A continuación, se detalla la jerarquía de carpetas y las responsabilidades de cada módulo.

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

- **MVC (Modelo, Vista, Controlador):** Separa la lógica del negocio, la presentación y el acceso a datos.
- **Modularidad por contexto:** Organiza el proyecto en módulos específicos para facilitar el mantenimiento y la escalabilidad.
- **Uso de middlewares:** Implementa middlewares para validaciones, autenticación y seguridad.
- **Enrutamiento explícito:** Define rutas claras y estructuradas para una mejor organización del código.