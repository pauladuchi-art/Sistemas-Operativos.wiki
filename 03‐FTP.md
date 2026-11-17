# Servicio de Transferencia de Archivos (FTP - vsftpd)

## 01 Arquitectura y Requisitos
El servicio de transferencia de archivos se implementa sobre el demonio **vsftpd** (*Very Secure FTP Daemon*) en CentOS Stream 10. Para reducir la superficie de ataque y evitar accesos no autorizados a la consola del servidor, las cuentas operativas destinadas a transferencia carecen de un intérprete de comandos interactivo (`/sbin/nologin`) y operan bajo modo pasivo con un rango de puertos estrictamente delimitado.

* **Paquete:** `vsftpd-3.0.5-13.el10.x86_64`
* **Cuenta operativa:** `ftp_estudiante` (UID/GID `1001`)
* **Archivo de configuración:** `/etc/vsftpd/vsftpd.conf`

---

## 02 Despliegue y Configuración

### 1. Instalación y activación del demonio
Se verifica e instala el paquete oficial desde los repositorios del sistema mediante `dnf`, habilitando posteriormente su ejecución persistente con `systemd` y comprobando que se encuentre activo:

    sudo dnf install vsftpd -y

<img width="624" height="153" alt="Imagen1" src="https://github.com/user-attachments/assets/9778a91e-3ef1-4faa-b949-d40c8a3a9587" />

    sudo systemctl enable --now vsftpd
    sudo systemctl status vsftpd

<img width="624" height="292" alt="Imagen2" src="https://github.com/user-attachments/assets/5475f9b8-9b62-418f-8371-f6f2d6ad77ec" />

### 2. Parámetros de configuración del servidor
Se edita el archivo `/etc/vsftpd/vsftpd.conf` para habilitar el control de acceso mediante listas de usuarios (`userlist_enable=YES`) y permitir la escritura dentro de los directorios raíz enjaulados (`allow_writeable_chroot=YES`):

    listen=NO
    listen_ipv6=YES
    pam_service_name=vsftpd
    userlist_enable=YES
    allow_writeable_chroot=YES

<img width="624" height="688" alt="Imagen3" src="https://github.com/user-attachments/assets/5e9d4db2-e7b6-4e09-aba1-260dd16c4bd4" />

### 3. Aprovisionamiento de cuenta sin acceso a consola
Siguiendo el principio de menor privilegio, se crea el usuario dedicado `ftp_estudiante` asignándole el shell nulo `/sbin/nologin`, verificando su registro en el sistema y estableciendo su contraseña:

    sudo useradd -s /sbin/nologin ftp_estudiante
    getent passwd ftp_estudiante

<img width="624" height="83" alt="Imagen4" src="https://github.com/user-attachments/assets/a748635e-ab29-4813-8cd4-c1aca5249dcf" />

    sudo passwd ftp_estudiante

<img width="574" height="113" alt="Imagen5" src="https://github.com/user-attachments/assets/391f1621-60dd-4284-a733-f03bdb015ae3" />

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Reglas de Cortafuegos (Firewalld)
Se habilita el servicio estándar `ftp` (puerto TCP 21 para el canal de control) junto con el rango de puertos TCP `30000-31000` destinado a las transferencias de datos en modo pasivo:

    sudo firewall-cmd --permanent --add-service=ftp
    sudo firewall-cmd --permanent --add-port=30000-31000/tcp
    sudo firewall-cmd --reload
    sudo firewall-cmd --list-all

<img width="624" height="424" alt="Imagen6" src="https://github.com/user-attachments/assets/d7fe1b34-0d88-49be-901d-69ead116e679" />

### Políticas de Control de Acceso Obligatorio (SELinux)
Con SELinux operando en modo *Enforcing*, el kernel restringe por defecto que `vsftpd` escriba en los directorios personales de los usuarios (`/home/ftp_estudiante`). Para autorizar las transferencias sin desactivar la seguridad del sistema, se configura el booleano correspondiente:

    sudo setsebool -P ftpd_full_access on

---

## 04 Pruebas de Aceptación y Troubleshooting

### Validación Operativa (QA)
1. **Prueba de transferencia:** Desde el cliente **MobaXterm** en Windows, se abre una sesión FTP hacia la IP del servidor CentOS con el usuario `ftp_estudiante`, comprobando la subida y descarga de archivos.
<img width="975" height="500" alt="image" src="https://github.com/user-attachments/assets/1f0248c7-1215-47fe-addb-6daf65fa3da2" />

2. **Prueba de denegación de shell:** Al intentar abrir una sesión SSH con las mismas credenciales (`ftp_estudiante`), el servidor rechaza el acceso a la terminal interactiva, verificando el aislamiento de la cuenta.
<img width="975" height="488" alt="image" src="https://github.com/user-attachments/assets/1c8c7d62-7cbc-40cf-a8ba-b4c49bbdde6d" />


| Incidente en Producción | Causa Raíz | Resolución Técnica |
| :--- | :--- | :--- |
| **Error `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`** | Restricciones de seguridad de `vsftpd` impiden que la carpeta raíz de un usuario enjaulado tenga permisos directos de escritura. | Incluir la directiva `allow_writeable_chroot=YES` en `/etc/vsftpd/vsftpd.conf` y reiniciar el servicio. |
| **Error `553 Could not create file` al intentar subir archivos** | Aunque los permisos tradicionales (`chmod`) sean correctos, SELinux bloquea la escritura del proceso `ftpd_t` sobre `/home`. | Activar el booleano persistente ejecutando `sudo setsebool -P ftpd_full_access on`. |
| **Conexión establecida pero fallo al listar directorios (`PASV`)** | El puerto 21 está abierto, pero el firewall bloquea los puertos dinámicos negociados para el canal de datos pasivo. | Acotar `pasv_min_port=30000` y `pasv_max_port=31000` en `vsftpd.conf` y abrir dicho rango en `firewalld`. |