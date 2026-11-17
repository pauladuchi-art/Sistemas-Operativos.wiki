# Servicio de Sincronización Horaria Corporativa (NTP - Chrony)

## 01 Arquitectura y Requisitos
Mantener la hora sincronizada en toda la infraestructura es indispensable para correlacionar registros de auditoría (*logs*) y evitar fallos en la validación de certificados de seguridad. Para esta práctica se configura **Chrony (`chronyd`)** en CentOS Stream 10 actuando como servidor horario local sobre el puerto UDP 123, permitiendo que el equipo anfitrión (Windows) sincronice su reloj directamente contra la máquina virtual mediante la red en modo Puente (*Bridge*).

- **Demonio del servicio:** `chronyd` (v4.8)
- **Puerto y protocolo:** UDP `123`
- **Archivo de configuración:** `/etc/chrony.conf`
- **Red autorizada:** `192.168.0.0/16`

---

## 02 Despliegue y Configuración

### 1. Configuración del archivo `/etc/chrony.conf`
Se edita el archivo principal de Chrony para mantener los servidores públicos de referencia (`pool 2.centos.pool.ntp.org iburst`) y habilitar la directiva `allow 192.168.0.0/16`, autorizando así que los equipos de la red local consulten la hora a nuestro servidor CentOS:

    sudo nano /etc/chrony.conf

<img width="624" height="687" alt="Imagen13" src="https://github.com/user-attachments/assets/997e7b3d-9617-4a15-89da-0ff8f9af6163" />

### 2. Reinicio y verificación del servicio
Una vez guardados los cambios, se reinicia el demonio `chronyd` y se valida mediante `systemctl status` que el servicio arranque correctamente y seleccione sus fuentes de tiempo externas:

    sudo systemctl restart chronyd
    sudo systemctl status chronyd

<img width="490" height="374" alt="Imagen14" src="https://github.com/user-attachments/assets/447f52cb-5aa0-41f0-a61a-c7142337a7ed" />

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Apertura del puerto UDP 123 en Firewalld
Para que el equipo anfitrión Windows pueda enviar peticiones de sincronización horaria sin ser bloqueado por el cortafuegos perimetral de CentOS, se agrega el servicio `ntp` de forma permanente y se recarga la configuración:

    sudo firewall-cmd --permanent --add-service=ntp
    sudo firewall-cmd --reload
    sudo firewall-cmd --list-all

<img width="464" height="342" alt="Imagen15" src="https://github.com/user-attachments/assets/4d5dd871-fdde-43d3-bc60-8b5e2f1bb574" />

### Políticas de Control de Acceso Obligatorio (SELinux)
Bajo SELinux en modo *Enforcing*, el demonio `chronyd` opera confinado en el dominio `chronyd_t` con permiso nativo sobre el puerto `ntp_port_t` (UDP 123), garantizando que el proceso no pueda alterar archivos del sistema fuera de `/var/lib/chrony/`.

---

## 04 Pruebas de Aceptación y Troubleshooting

### Validación Operativa (QA)
1. **Verificación de fuentes en el servidor:** Se ejecuta `chronyc sources` en CentOS para confirmar que el servidor está sincronizado con estratos superiores de referencia (indicado por el símbolo `^*`):

    chronyc sources

<img width="624" height="209" alt="Imagen16" src="https://github.com/user-attachments/assets/a4c3a534-90e1-4093-bd7a-18aab84b2a90" />

2. **Sincronización desde el cliente Windows:** Se adelanta o atrasa manualmente el reloj en el sistema anfitrión Windows y posteriormente se fuerza la sincronización apuntando a la dirección IP de CentOS, comprobando que el reloj recupera la hora exacta del servidor.

<img width="732" height="846" alt="Sincronizacion Windows NTP" src="https://github.com/user-attachments/assets/2e454e03-efea-4c62-90bf-0622c40e4732" />

### Plan de Contingencia y Troubleshooting

| Incidente en Producción | Causa Raíz | Resolución Técnica |
| :--- | :--- | :--- |
| **Error de tiempo de espera al sincronizar desde Windows** | El cortafuegos de CentOS bloquea el puerto UDP 123 o la directiva `allow` en `/etc/chrony.conf` no abarca la subred del cliente. | Habilitar el servicio con `sudo firewall-cmd --permanent --add-service=ntp --reload` y verificar la máscara de red en `allow`. |
| **Desfase horario severo que rompe autenticación o certificados TLS** | El reloj del servidor presenta una desviación muy grande y `chronyd` realiza ajustes graduales lentos en lugar de un salto inmediato. | Asegurar la presencia de la directiva `makestep 1.0 3` en `/etc/chrony.conf` o forzar el ajuste con `sudo chronyc makestep`. |
| **El servidor no sincroniza si pierde salida a Internet** | Al no alcanzar los servidores `pool.ntp.org`, Chrony deja de anunciarse como una fuente confiable para los clientes internos. | Habilitar la directiva `local stratum 10` en `/etc/chrony.conf` para que siga sirviendo su reloj interno a la LAN. |