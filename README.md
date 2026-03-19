# Actividad - Consultas parametrizadas

Implementar un servidor web en Node.js que acceda a una tabla clientes usando consultas parametrizadas con pg (PostgreSQL). Se busca ejercitar operaciones CRUD, validaciones de entrada y exposición de endpoints REST. Además, desarrollar un frontend que consuma los servicios para crear, consultar, modificar y eliminar registros.

## ⚙️ Configuración

Edita el archivo `.env` con tus credenciales:
```
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=tu_contraseña_de_PostgreSQL
DB_NAME=modulo7
```

## 🚀 Instalación y uso

```bash
npm install
npm start
```

Abre http://localhost:3000

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/clientes` | Retorna todos los clientes |
| POST | `/clientes` | Crear cliente (rut, nombre, edad obligatorios) |
| PUT | `/clientes/:rut` | Modificar nombre del cliente |
| DELETE | `/clientes/:rut` | Eliminar cliente por RUT |