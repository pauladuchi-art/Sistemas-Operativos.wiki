# Servidor Web Corporativo (HTTP - Apache)

## 01 Arquitectura y Requisitos
El servicio de publicación web se despliega sobre **Apache HTTP Server (`httpd`)** en CentOS Stream 10. El servidor responde peticiones bajo el protocolo HTTP en el puerto TCP 80 desde el directorio raíz `/var/www/html`, manteniendo controles estrictos de permisos de lectura y etiquetas de contexto SELinux para proteger el resto del sistema de archivos.

* **Paquete:** `httpd-2.4.63-18.el10.x86_64`
* **Directorio raíz (DocumentRoot):** `/var/www/html/`
* **Archivos desplegados:** `index.html`, `evidencia.jpg`

---

## 02 Despliegue y Configuración

### 1. Instalación y arranque del servidor web
Se instala el paquete `httpd` junto con sus dependencias (`apr`, `apr-util`, `mod_http2`, `mod_lua`) mediante `dnf`:

    sudo dnf install httpd -y

<img width="624" height="604" alt="Imagen7" src="https://github.com/user-attachments/assets/b6868082-bb0f-4ac0-a1a3-caee021e57c4" />

<img width="624" height="632" alt="Imagen8" src="https://github.com/user-attachments/assets/fb34a10c-ebf0-45c4-af01-db0794833ed7" />

A continuación, se habilita el servicio en el arranque del sistema y se comprueba que el demonio se encuentre activo en memoria:

    sudo systemctl enable --now httpd
    sudo systemctl status httpd

<img width="624" height="533" alt="Imagen9" src="https://github.com/user-attachments/assets/29beb149-da13-470b-8636-29f0f3887781" />

### 2. Personalización de la interfaz web
Se reemplaza la página predeterminada editando `/var/www/html/index.html` para mostrar los nombres de las integrantes del equipo y cargar la imagen de evidencia dentro del directorio web:

    <!DOCTYPE html>
    <html>
      <head>
        <meta charset="UTF-8">
        <title>Servidor Web - Laboratorio</title>
      </head>
      <body>
        <h1>Evaluacion de Infraestructura de Servidores</h1>
        <p><strong>Estudiantes:</strong> Siorely Guaman y Paula Duchi</p>
        <p>Servidor Apache configurado exitosamente en CentOS.</p>
        <img src="evidencia.jpg" alt="Evidencia de Laboratorio">
      </body>
    </html>

<img width="623" height="304" alt="Imagen10" src="https://github.com/user-attachments/assets/b01c84d0-59b8-4af8-828c-2921063c3db0" />

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Gestión de permisos y contextos SELinux
Para evitar errores de lectura por parte del usuario `apache` y garantizar que los archivos mantengan la etiqueta de seguridad esperada por el kernel (`httpd_sys_content_t`), se asignan permisos `644` y se restaura el contexto recursivamente en `/var/www/html/`:

    sudo chmod 644 /var/www/html/index.html
    sudo restorecon -Rv /var/www/html/

<img width="617" height="94" alt="Imagen11" src="https://github.com/user-attachments/assets/89c60885-c98e-4bf5-a6d9-d673978cc751" />

### Apertura de puertos en Firewalld
Se autoriza el tráfico HTTP entrante en el cortafuegos del servidor y se verifica que `http` figure entre los servicios activos:

    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --reload
    sudo firewall-cmd --list-services

<img width="624" height="137" alt="Imagen12" src="https://github.com/user-attachments/assets/9d195252-bb82-4cad-9dd6-b8077ec2b297" />
---

## 04 Pruebas de Aceptación y Troubleshooting

### Validación Operativa (QA)
1. **Verificación de respuesta HTTP:** Ejecución de `curl -I http://localhost` confirmando el código de estado `HTTP/1.1 200 OK`.
<img width="975" height="519" alt="image" src="https://github.com/user-attachments/assets/0def6f9f-7665-42ff-81ce-43877ce1c2fc" />

2. **Renderizado en cliente externo:** Acceso desde el navegador web en Windows hacia `http://<IP_CENTOS>/`, comprobando la visualización correcta del texto personalizado y de la imagen `evidencia.jpg`.
<img width="975" height="515" alt="image" src="https://github.com/user-attachments/assets/e5d34581-b3ed-41e6-8a13-0695139b7e0e" />


### Plan de Contingencia y Troubleshooting

| Incidente en Producción | Causa Raíz | Resolución Técnica |
| :--- | :--- | :--- |
| **Error `403 Forbidden` al intentar cargar `evidencia.jpg`** | Al mover (`mv`) una imagen desde la carpeta personal del usuario hacia `/var/www/html/`, conserva la etiqueta SELinux `user_home_t`. | Ejecutar `sudo restorecon -Rv /var/www/html/` para reasignar el contexto `httpd_sys_content_t`. |
| **Tiempo de espera agotado (`ERR_CONNECTION_TIMED_OUT`) desde el anfitrión** | Apache está activo localmente, pero `firewalld` descarta las peticiones externas hacia el puerto TCP 80. | Habilitar el servicio mediante `sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload`. |
| **Advertencia `AH00558: Could not reliably determine the server's fully qualified domain name`** | La directiva `ServerName` no está definida explícitamente en la configuración global de Apache. | Agregar `ServerName localhost:80` en `/etc/httpd/conf/httpd.conf` y reiniciar `httpd`. |