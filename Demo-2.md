# 🎥 Demostración Funcional de Seguridad

📌 **Este video muestra la infraestructura desplegada en GCP y la verificación de los principales controles de seguridad implementados en la aplicación.**

🎬 **[Ver Video](https://youtu.be/SJqPJo9vbJ4)**

## 🔐 Controles de Seguridad Probados en el Video

- Balanceador de carga HTTP configurado con tres instancias (`app-vm`, `app-vm-2`, `app-vm-3`) distribuyendo tráfico en round robin.
- Dominio personalizado (`proyectocloud.site`) vinculado al balanceador con HTTPS habilitado mediante certificado SSL administrado.
- Reglas de firewall configuradas para restringir accesos no autorizados y permitir solo tráfico necesario entre el balanceador, las VMs y el Bastion Host.
- Cloud Armor con reglas para bloqueo de IPs, mitigación de SQLi y XSS, bloqueo de user-agents sospechosos y restricción geográfica del tráfico.
- Análisis completo con Cloud Web Security Scanner autenticado, escaneando rutas protegidas y confirmando la ausencia de vulnerabilidades.
- Subida de imágenes Docker a Artifact Registry y análisis de vulnerabilidades con hallazgo crítico (CVE-2023-45853 en `zlib`).
- Uso de Secret Manager con secretos versionados (`db-password`, `db-url`) e integración dinámica con la aplicación mediante cuenta de servicio autenticada.
- Aplicación del principio de mínimo privilegio en IAM con roles separados para el equipo y las cuentas de servicio.
- Cifrado en reposo habilitado por defecto en Cloud SQL, junto con acceso mediante IP privada y autenticación segura.
- Habilitación de Private Google Access para que las VMs accedan a servicios de GCP sin requerir IP pública.
- Implementación de Bastion Host para acceso indirecto y seguro por SSH a las VMs internas del proyecto.
- Cifrado en tránsito asegurado con HTTPS entre el cliente y el balanceador, además de comunicación interna segura entre servicios.