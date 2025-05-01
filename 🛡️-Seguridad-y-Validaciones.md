# 🛡️ Seguridad y Validaciones

TianguiStore está diseñado para operar en entornos públicos y privados, por lo que se implementaron medidas de seguridad tanto a nivel de API como en el almacenamiento de datos.

---

## 🔐 Autenticación

- **JWT** (JSON Web Tokens) para sesiones sin estado
- Almacenamiento de tokens en headers `Authorization`
- Expiración configurable

---

## 🧂 Hashing de contraseñas

- Se utiliza **bcrypt** con sal generada dinámicamente
- Nunca se guarda la contraseña en texto plano

---

## 📏 Validación de entrada

- **express-validator**: reglas de validación declarativas
- **validator.js**: validaciones específicas (emails, números, etc.)

---

## 🔒 Seguridad HTTP

- **helmet**: activa políticas de seguridad en cabeceras
- **hpp**: elimina parámetros HTTP repetidos (prevención de ataques)
- **express-rate-limit**: controla la cantidad de peticiones por IP

---

## 👮 Roles y accesos

- Control basado en middleware por rol: admin, cliente
- Protección de rutas críticas como `/pedidos` y `/usuarios`