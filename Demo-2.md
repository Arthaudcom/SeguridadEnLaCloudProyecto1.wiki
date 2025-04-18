# 🎥 Demostración Funcional de Seguridad

📌 **Este video muestra la infraestructura desplegada en GCP y la verificación de los principales controles de seguridad implementados en la aplicación.**

🎬 **[Ver Video](https://youtu.be/Hom3S4jedsM)**

## 🔐 Controles de Seguridad Probados en el Video

- Balanceador de carga HTTP con tres instancias configuradas con distribución round robin.
- Dominio personalizado (`proyectocloud.site`) asociado al balanceador con HTTPS habilitado.
- Cloud CDN activado para cacheo y mejora de rendimiento.
- Reglas de firewall configuradas para permitir solo el tráfico necesario y bloquear accesos directos.
- Política de Cloud Armor aplicada para prevenir ataques como SQLi, IPs sospechosas y user-agents maliciosos.
- Web Security Scanner ejecutado con resultados exitosos y sin vulnerabilidades encontradas.
- Imágenes Docker subidas a Artifact Registry y escaneadas por Artifact Analysis.
- Secret Manager utilizado para almacenar `db-password` y `db-url` con versionado activado.
- Roles IAM aplicados según el principio de mínimo privilegio para el acceso a los secretos.