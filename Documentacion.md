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