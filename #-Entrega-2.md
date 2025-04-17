# Proyecto 2 - Seguridad en la nube

## Infraestructura en GCP

Para este segundo proyecto seguimos construyendo sobre lo que ya habíamos hecho en el Proyecto 1, pero esta vez lo llevamos más allá, metiéndole balanceo de carga, dominio personalizado con HTTPS y más capas de seguridad.

### ¿Qué hicimos diferente?

1. **Balanceador de carga HTTP (con round robin)**  
   Creamos tres instancias (`app-vm`, `app-vm-2`, `app-vm-3`) en la zona `northamerica-south1-a` y desplegamos en todas la misma app que ya habíamos trabajado (FastAPI + React).  
   Usamos un balanceador de carga HTTP que distribuye el tráfico de forma uniforme (round robin), y configuramos las rutas con una regla predeterminada que apunta al backend service `blog-service`.

2. **Dominio personalizado y HTTPS**  
   Asociamos nuestro dominio `proyectocloud.site` al balanceador y habilitamos HTTPS. Esto ayudó a reforzar la seguridad en tránsito y le dio un toque más pro a la app.

3. **Cloud CDN activado**  
   Para mejorar el rendimiento, activamos Cloud CDN desde el backend service. Esto permite cachear contenido y sirve los recursos más rápido a los usuarios.

4. **Reglas de Firewall configuradas**  
   Agregamos varias reglas para controlar el tráfico:

   - `allow-health-checks`: Permite las IPs de los health checks de Google.
   - `allow-lb-to-vms`: Permite que el balanceador se comunique con las instancias.
   - `deny-external-http-to-vms`: Bloquea accesos directos desde fuera a las VMs.
   - `allow-http-blog`: Solo permite tráfico en puertos 80 y 8000.

5. **Cloud Armor**  
   Configuramos una política de seguridad llamada `cloudarmor-policy-blog` que tiene varias reglas para prevenir ataques comunes como:

   - Bloquear IPs específicas (por ejemplo `192.0.2.1`)
   - Prevenir inyecciones SQL con la WAF (Web Application Firewall)
   - Denegar ciertos `User-Agent` sospechosos (como sqlmap, burp, etc.)
   - Y una regla por defecto que bloquea todo lo que no haya pasado antes.

6. **Cloud Web Security Scanner**  
   Le pasamos un escáner de seguridad a la app (`scan-blog-frontend`) y afortunadamente no encontró vulnerabilidades.  
   Se rastrearon 4 URLs en poco más de 2 minutos, y quedó programado para futuros análisis también.

7. **Artifact Registry y Análisis de Vulnerabilidades**

   Se subieron manualmente las imágenes Docker del **backend** y **frontend** a **Artifact Registry** (región `northamerica-south1`) usando `Cloud Build` 
   desde Cloud Shell.
   Una vez almacenadas, GCP ejecutó automáticamente el **análisis de vulnerabilidades (Artifact Analysis)** sobre ambas imágenes.

   - En la imagen del backend se identificó una vulnerabilidad crítica:
     - **CVE-2023-45853** en `zlib` para Debian 12.
     - Severidad **CRÍTICA**, con **CVSS 9.8**.
     - Potencial de ejecución remota sin autenticación.

   Este hallazgo quedó documentado como parte de la priorización de vulnerabilidades para su remediación futura.  
   Además, el almacenamiento en Artifact Registry permite **versionado y trazabilidad completa** de las imágenes del proyecto.

8. **Google Secret Manager e IAM**

   Se utilizó **Secret Manager** para almacenar información sensible del proyecto, protegiendo así las credenciales expuestas en el código o en variables 
   de entorno.

   **Secretos configurados:**
   - `db-password`: almacena la contraseña de acceso a la base de datos.
   - `db-url`: almacena la cadena de conexión completa a la base de datos.
   Ambos secretos fueron creados con **versionado habilitado**, lo que permite gestionar futuras actualizaciones sin perder trazabilidad.

   **Roles y permisos asignados:**
   Para restringir el acceso según el principio de **mínimo privilegio**, se configuraron roles específicos:

   - Al equipo de desarrollo se le otorgó el rol `roles/secretmanager.admin`, lo que permite crear, versionar y administrar los secretos.
   - A la **cuenta de servicio** utilizada por la aplicación se le asignó el rol `roles/secretmanager.secretAccessor`, permitiéndole únicamente **leer 
   los valores** sin modificarlos.

   Esta separación garantiza que solo las entidades autorizadas puedan acceder o administrar los secretos según su responsabilidad dentro del sistema.

   Además, se simularon **versiones rotadas** de los secretos para representar un esquema de rotación segura cada 90 días, aun si no se implementó la 
   rotación automática completa por limitaciones del entorno.

9. **Cifrado de Base de Datos**

   La base de datos utilizada en la solución ya cuenta con **cifrado en reposo activado por defecto**, ya que está desplegada como una instancia de 
   **Cloud SQL**, la cual utiliza claves administradas por Google (Google-managed encryption keys) para proteger los datos almacenados.

   **Buenas prácticas aplicadas:**
   - Las credenciales de acceso no están embebidas en el código fuente, sino que se obtienen a través de **Secret Manager**.
   - Se evitaron conexiones desde IP públicas, usando reglas de firewall para limitar el tráfico de entrada.
   Con estas prácticas, se refuerza la confidencialidad y la integridad del sistema de almacenamiento de datos.

   **10. Estrategia de Backup**

   Aunque no se implementó directamente en GCP por lineamientos del proyecto, se diseñó una **estrategia de backup** que prioriza la seguridad y la 
   disponibilidad de los datos.

   **Propuesta:**
   - Utilizar **Cloud Scheduler** para ejecutar tareas programadas que realicen **copias de seguridad periódicas** de la base de datos (por ejemplo, cada 
   24 horas).
   - Estas tareas pueden invocar una **Cloud Function**.
   - Luego enviar los archivos resultantes a un bucket en **Cloud Storage** con ciclo de vida y cifrado configurado.
   - Las copias estarían almacenadas con una política de retención y eliminación automática tras X días.
   Esta estrategia permite garantizar la **recuperación ante fallos** sin incurrir en costos innecesarios durante la etapa académica del proyecto.

---

## Conclusiones

Esta vez nos enfocamos más en asegurar la infraestructura. Ya no era solo correr la app, sino pensar en cómo escalar, balancear carga y protegerla como se debe.  
Aprendimos bastante sobre el manejo de tráfico en GCP, HTTPS con dominios personalizados y cómo usar herramientas como Cloud Armor para mitigar ataques.

Nos gustó que el balanceo de carga funciona bien y todo el tráfico se reparte entre las tres instancias. También nos dio más confianza ver que no había vulnerabilidades detectadas por el scanner.

---

