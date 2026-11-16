### Implementación y Endurecimiento de Servicios de Red en CentOS Stream

**Asignatura:** Sistemas Operativos I (Linux) – NRC 4292  
**Docente:** Ing. Jonnathan F. Nivicela A.  
**Estudiantes:** Siorely Guaman, Paula Duchi  
**Entorno:** CentOS Stream 10 (Red en Modo Puente / Bridge) y Cliente Anfitrión Windows (MobaXterm)  

---

## 1. Resumen Operativo
Este Runbook recoge los procedimientos de despliegue, aseguramiento y validación realizados para levantar servicios esenciales de red en un entorno virtualizado con CentOS Stream 10. El trabajo se centra en poner en marcha los protocolos **SSH, NTP, FTP y HTTP** de forma estable y segura, controlando el tráfico de entrada mediante reglas específicas en `firewalld` y restringiendo los permisos de ejecución a nivel de sistema con **SELinux**.

## 2. Diagrama de Arquitectura y Topología
Para que el equipo anfitrión (Windows) y el servidor virtualizado (CentOS Stream 10) puedan interactuar sin restricciones de NAT, la interfaz de red se configuró en **modo Puente (*Bridge*)**. Esto permite que ambas máquinas obtengan direccionamiento IPv4 dentro del mismo segmento local (LAN) y establezcan comunicación directa entre sí, además de salir a Internet a través del enrutador principal.

<img width="695" height="408" alt="image" src="https://github.com/user-attachments/assets/58a2e6c8-3add-4e55-bb4e-b0f13e072f1b" />

**Descripción de la Topología (Modo Puente / Bridge):**
* **Nodo Anfitrión (Cliente Windows):** Opera con MobaXterm, cliente NTP (`W32Time`) y navegador web dentro del mismo segmento LAN.
* **Nodo Invitado (Servidor CentOS Stream 10):** Aloja los demonios corporativos `sshd` (TCP/22), `chronyd` (UDP/123), `vsftpd` (TCP/21, 30000-31000) y `httpd` (TCP/80), protegidos por `firewalld` y SELinux.
* **Enlace Bridge:** Conecta directamente ambos nodos a la red local permitiendo visibilidad IPv4 bidireccional y salida hacia el Router/Internet para sincronización horaria externa y repositorios.