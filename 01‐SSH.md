# Servicio de Administración Remota Segura (SSH)

## 01 Arquitectura y Requisitos
El protocolo **Secure Shell (SSH)** permite administrar el servidor CentOS Stream 10 de manera remota a través de un canal cifrado de extremo a extremo. En esta implementación, el demonio `sshd` atiende las conexiones entrantes sobre el puerto estándar TCP 22, permitiendo que el equipo anfitrión (Windows) gestione la consola del servidor mediante el cliente **MobaXterm** bajo una topología de red en modo Puente (*Bridge*).

* **Demonio del servicio:** `sshd` (OpenSSH Server)
* **Puerto y protocolo:** TCP `22`
* **Archivo de configuración:** `/etc/ssh/sshd_config`
* **Cliente remoto:** MobaXterm (Windows)

---

## 02 Despliegue y Configuración

### 1. Verificación y activación del demonio SSH
Por defecto, el paquete `openssh-server` viene preinstalado en CentOS Stream. Para garantizar que el servicio esté operativo y se inicie automáticamente junto con el sistema operativo, se ejecuta la habilitación mediante `systemd` y se verifica su estado:

    sudo systemctl enable --now sshd
    sudo systemctl status sshd

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/7069803e-2e31-4811-8fc2-78cd6883ae5a" />


### 2. Revisión de parámetros base
Se verifica que el servicio escuche peticiones en la interfaz de red configurada y que los parámetros de autenticación en `/etc/ssh/sshd_config` permitan el acceso controlado de usuarios administrativos autorizados (`sgualan`):

    sudo ss -tulpn | grep :22

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Reglas de Cortafuegos (Firewalld)
El servicio `ssh` viene habilitado por defecto en la zona `public` de `firewalld` para evitar la pérdida de conectividad remota. Se valida que la regla permanezca activa y registrada en la configuración permanente del cortafuegos:

    sudo firewall-cmd --list-services
    sudo firewall-cmd --list-all

<img width="975" height="663" alt="image" src="https://github.com/user-attachments/assets/1b959860-0df5-4a25-bac4-e397d6493905" />


### Políticas de Control de Acceso Obligatorio (SELinux)
Con SELinux operando en modo *Enforcing*, el demonio `sshd` se ejecuta bajo el contexto restringido `sshd_t` y tiene autorizado exclusivamente el enlace al puerto TCP 22 (`ssh_port_t`), bloqueando cualquier intento de escucha en puertos no autorizados:

    getenforce
    sudo semanage port -l | grep ssh

---

## 04 Pruebas de Aceptación y Troubleshooting

### Validación Operativa (QA)
1. **Obtención de direccionamiento IP:** Se consulta la dirección IP asignada a la interfaz de red en modo Puente del servidor (`ip a`).
2. **Conexión desde cliente externo:** Desde **MobaXterm** en Windows, se crea una sesión SSH apuntando a la IP del servidor CentOS en el puerto 22 con el usuario `sgualan`. Se valida la autenticación exitosa y el acceso interactivo a la terminal remota.

<img width="1245" height="959" alt="image" src="https://github.com/user-attachments/assets/40bbe8d6-e1ec-442a-b4a6-a97ac07009ee" />

### Plan de Contingencia y Troubleshooting

| Incidente en Producción | Causa Raíz | Resolución Técnica |
| :--- | :--- | :--- |
| **Error `Connection timed out` al intentar conectar desde MobaXterm** | El adaptador de red de la máquina virtual está en modo NAT en lugar de Puente (*Bridge*), o el firewall bloquea el puerto 22. | Cambiar el adaptador de VirtualBox a *Adaptador Puente*, verificar conectividad con `ping` y asegurar la regla con `sudo firewall-cmd --permanent --add-service=ssh && sudo firewall-cmd --reload`. |
| **Error `Permission denied (publickey,password)`** | Credenciales incorrectas, intento de acceso directo con `root` (bloqueado por defecto) o cuenta con shell restringido (`/sbin/nologin`). | Iniciar sesión con un usuario administrativo estándar (`sgualan`) y escalar privilegios internamente mediante `sudo`. |
| **Fallo al iniciar `sshd` tras cambiar el puerto por defecto** | SELinux impide que `sshd` utilice un puerto TCP distinto al 22 si no está registrado en su política de puertos. | Registrar el nuevo puerto en SELinux ejecutando `sudo semanage port -a -t ssh_port_t -p tcp <NUEVO_PUERTO>` antes de reiniciar `sshd`. |
