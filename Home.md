# 🚀 Hoja de Ruta y Funciones Planeadas — TianguiStore

Esta hoja de ruta expone el plan estratégico para la evolución de **TianguiStore**, alineado con las necesidades reales del mercado de tiendas en línea, estándares modernos de desarrollo, expectativas de PyMEs, y tendencias tecnológicas actuales.

---

## 🎯 Visión del Proyecto

**TianguiStore** tiene como misión ser una plataforma:

- Modular: cada componente puede extenderse sin afectar otros módulos.
- Educativa: sirve como base para prácticas académicas en desarrollo web, bases de datos, seguridad y UX.
- Profesional: preparada para despliegues reales con seguridad, escalabilidad y control administrativo.
- Comunitaria: que permita a estudiantes, makers y PyMEs colaborar, adaptar y desplegar soluciones reales de e-commerce.

---

## ✅ Estado actual (Versión 0.2.0 alfa)

- ✔️ Backend funcional con Express.js, Node y MySQL
- ✔️ Autenticación JWT con hashing por `bcrypt`
- ✔️ Gestión de roles y permisos en JSON
- ✔️ Rutas protegidas y validadas con middlewares
- ✔️ Frontend modular con HTML, Tailwind y scripts personalizados
- ✔️ CRUDs de usuarios, productos, pedidos, marcas, categorías
- ✔️ Base de datos relacional avanzada y normalizada
- ✔️ Triggers para stock e importes en tiempo real

---

## 🚧 Objetivos para versión 1.0 beta (Q4 2025)

### 🔐 Seguridad y Autenticación

- Autenticación de dos factores (2FA) con códigos vía correo o app de autenticación
- Expiración y rotación segura de tokens con refresh tokens
- Auditoría y logging de accesos anómalos o múltiples intentos fallidos

### 📧 Comunicación automatizada

- Envío automático de confirmación de pedidos, cambios de estado y recuperación de cuenta (`nodemailer`)
- Plantillas de correo personalizables
- Notificaciones internas al administrador y alertas para vendedor/repartidor

### 📦 Gestión de inventario y productos

- Alertas automáticas de stock bajo con reglas configurables
- Módulo para subida masiva de productos vía CSV
- Control de variaciones de producto (tallas, colores, sabores)
- Dashboard administrativo con filtros y gráficas de ventas

### 📄 Facturación y Reportes

- Exportación de pedidos e historial a PDF y Excel
- Reportes automáticos por día, semana, mes
- Panel de métricas con `chart.js` o `Recharts`

### 📚 Documentación y APIs

- Endpoints REST documentados con OpenAPI 3.0
- Exploración interactiva con Swagger UI en `/api-docs`
- Wiki dividido por tipo de usuario: administrador, desarrollador, cliente

### 🔬 Calidad y despliegue

- Cobertura mínima del 80% con Jest y Supertest
- Pre-commit hooks con ESLint y Prettier
- Integración continua con GitHub Actions (build, test, deploy)

---

## 🌐 Proyección para versiones 2.x (2026 y en adelante)

### 🏪 Funciones Avanzadas

- Soporte multi-tienda con subdominios o rutas independientes
- Multi-rol: cliente que puede también ser proveedor
- Gestión de devoluciones y cancelaciones con reembolso automático
- Cross-selling y up-selling dinámico

### 🌍 Localización

- Interfaz multilenguaje: español, inglés, portugués
- Conversión de moneda en tiempo real
- Configuración regional por tienda

### 📱 Experiencia Móvil

- Progressive Web App (PWA) con caché offline y notificaciones push
- Modo oscuro adaptativo
- Interfaz optimizada para dispositivos móviles

### 🧠 Inteligencia y Personalización

- Módulo de recomendaciones por historial de compras
- Dashboard inteligente con predicción de demanda
- Chat en vivo con IA o integración con herramientas como Tawk.to

### 💳 Integración de pagos

- Conexión a pasarelas como Stripe, Conekta, PayPal y CoDi
- Validación antifraude básica
- Control de políticas de pago por producto o cliente

---

## 🧠 Comunidad y Contribución

El objetivo final es fomentar una comunidad de desarrolladores, estudiantes y microempresarios que utilicen TianguiStore como:

- Base para proyectos escolares o tesis
- Plataforma mínima viable para validar ideas de negocio
- Sistema educativo para enseñar backend, frontend, y DevOps

Cualquier persona puede:

- Clonar el repositorio
- Crear su propia tienda adaptada
- Proponer mejoras o módulos adicionales (puntos de fidelización, reseñas, etc.)

---

> _“Una herramienta educativa y profesional para digitalizar el comercio mexicano con ética, tecnología y accesibilidad.”_