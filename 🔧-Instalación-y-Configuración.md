# 🔧 Instalación y Configuración de TianguiStore

Este documento te guía paso a paso para que puedas clonar, configurar y ejecutar correctamente el sistema **TianguiStore** en un entorno local. Ideal para prácticas educativas, pruebas funcionales o despliegue interno.

---

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente:

- **Node.js** (versión 18 o superior)
- **MySQL** (v8.0 o superior)
- **Git** (para clonar el repositorio)
- **Visual Studio Code** u otro editor de texto
- **Navegador moderno** (Chrome, Firefox, Edge)

---

## 🔽 Clonar el repositorio

```bash
git clone https://github.com/Dtcsrni/TianguiStore_Tienda_en_-_Linea.git
cd TianguiStore_Tienda_en_-_Linea
```

---

## 📁 Estructura general tras clonar

- `/backend/`: lógica del servidor, controladores, rutas, middleware, conexión DB
- `/public/`: archivos HTML, CSS, JS visibles al cliente
- `/routes/`: rutas agrupadas según recursos (productos, pedidos, etc.)
- `/node_modules/`: dependencias de npm
- `.env`: variables de entorno

---

## ⚙️ Instalación de dependencias

```bash
cd backend
npm install
```

---

## 🔐 Configurar archivo `.env`

Crea un archivo `.env` dentro de la carpeta `backend` y agrega las siguientes variables:

```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tu_clave
DB_NAME=tianguistore
JWT_SECRET=token_secreto_seguro
```

---

## 🗄️ Importar base de datos

1. Abre MySQL Workbench, phpMyAdmin o CLI.
2. Usa el script `estructura_completa_tienda_db.sql`.

```bash
mysql -u root -p tianguistore < backend/estructura_completa_tienda_db.sql
```

---

## ▶️ Ejecutar servidor

```bash
cd backend
node server.js
```

Accede desde el navegador a [http://localhost:3000](http://localhost:3000)