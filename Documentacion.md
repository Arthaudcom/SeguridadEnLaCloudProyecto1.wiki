# ⚙️ Configuración de la Infraestructura en GCP

## ☁️ **Servicios Utilizados**
- **Compute Engine:** Para desplegar el backend (FastAPI) y frontend (React).
- **Cloud SQL:** Para la base de datos PostgreSQL.
- **Cloud Storage:** Para almacenamiento de archivos estáticos.
- **VPC (Virtual Private Cloud):** Para gestionar redes internas y reglas de firewall.

## 🛠 **Pasos de Configuración**
### 🔹 **1. Configurar Compute Engine**
```bash
gcloud compute instances create backend-instance \
  --machine-type=e2-medium \
  --image-family=debian-11 \
  --image-project=debian-cloud \
  --tags=http-server,https-server
```
### 🔹 **2. Configurar PostgreSQL en Cloud SQL**

### 🔹 **3. Configurar Docker Compose para Desplegar la Aplicación**

### 🔹 **4. Configurar reglas de firewall**

# 🔗 Documentación de la API

## 🚀 **Descripción**
Esta API proporciona los servicios para gestionar usuarios, publicaciones, etiquetas y calificaciones.

## 📑 **Endpoints Principales**
### 🔹 Autenticación
- **`POST /users/register`** → Registrar un usuario
- **`POST /users/login`** → Iniciar sesión

### 🔹 Gestión de Publicaciones
- **`POST /posts/`** → Crear una publicación
- **`GET /posts/`** → Obtener todas las publicaciones

### 🔹 Gestión de Etiquetas
- **`POST /tags/`** → Crear una etiqueta
- **`GET /tags/`** → Listar todas las etiquetas

## 📖 **Documentación Interactiva**
- **Swagger UI:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

# 🗄️ Esquema de la Base de Datos

## 📌 **Modelo Relacional**
📌 *esquema de la base de datos (imagen o diagrama).*

## 🔹 **Tablas Principales**
### 🛠 **Usuarios (`users`)**
| Campo      | Tipo        | Descripción                  |
|------------|------------|------------------------------|
| id         | INT        | Identificador único          |
| username   | TEXT       | Nombre de usuario único      |
| email      | TEXT       | Correo electrónico único     |

### 📝 **Publicaciones (`posts`)**
| Campo    | Tipo    | Descripción         |
|----------|--------|---------------------|
| id       | INT    | ID de la publicación |
| title    | TEXT   | Título de la publicación |
| content  | TEXT   | Contenido del post |
