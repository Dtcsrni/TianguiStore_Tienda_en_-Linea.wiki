# 🔧 Instalación y Configuración

Esta sección describe cómo instalar, configurar y ejecutar localmente el proyecto TianguiStore.

---

## 📋 Requisitos Previos

Asegúrate de tener instalado:

- ✅ Node.js 18.x o superior
- ✅ MySQL 8.0 o superior
- ✅ Git
- ✅ Un editor de texto (Visual Studio Code recomendado)

---

## 🧱 Pasos de Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Dtcsrni/TianguiStore_Tienda_en_-_Linea.git
cd TianguiStore_Tienda_en_-_Linea
```

### 2. Instalar dependencias del backend

```bash
cd backend
npm install
```

### 3. Configurar archivo `.env`

Crea un archivo `.env` dentro del directorio `backend/` con las siguientes variables:

```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tu_clave
DB_NAME=tianguistore
JWT_SECRET=secretoseguro
```

> Asegúrate de que `DB_NAME` exista o crea la base de datos manualmente.

---

## 🗃️ Importar Base de Datos

1. Abre MySQL Workbench, phpMyAdmin o línea de comandos.
2. Ejecuta el script SQL ubicado en `database/schema.sql`.

```bash
mysql -u root -p tianguistore < database/schema.sql
```

---

## ▶️ Ejecutar la aplicación

```bash
cd backend
node server.js
```

Accede desde tu navegador a: [http://localhost:3000](http://localhost:3000)