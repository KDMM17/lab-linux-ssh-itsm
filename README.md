# lab-linux-ssh-itsm

Laboratorio práctico de administración de Ubuntu Server (SSH) y gestión de tickets ITSM en Jira Service Management.

### Estructura en Jira

- **Soporte (ITSM/SLA):** atención a incidencias y seguimiento con usuario final (`SOP-1`).
- **Proyecto IT Helpdesk (Kanban):** gestión interna de infraestructura, red y acceso SSH (`KAN-1` a `KAN-4`).

## Información de referencia del servidor

- **Sistema operativo:** ISO de Ubuntu (`KAN-1`).
- **Puerto activo en host:** `2222` (`KAN-1`).
- **Redirección NAT:** host `127.0.0.1` puerto `2222` -> Ubuntu (`10.0.2.15`) puerto `22` (`KAN-1`).
- **Llaves existentes:** clave `ed25519` en el host Windows 11 (`kevin@DESKTOP-IUL2M0P`), con clave pública configurada en `/home/lab-server/.ssh/authorized_keys` en formato Unix y permisos adecuados (`700` en `~/.ssh` y `600` en `authorized_keys`). Se verificó el acceso automático sin contraseña hacia `lab-server@127.0.0.1` en el puerto `2222` (`KAN-2`).
- **Configuración SSH:** se definió el alias `lab-server` apuntando al entorno local y a la llave `ed25519` (`Host lab-server`, `HostName 127.0.0.1`, `User lab-server`, `Port 2222`, `IdentityFile ~/.ssh/id_ed25519`) (`KAN-3`).
- **Despliegue MESH:** se validó la ubicación e interferencia del entorno y se reubicó el dispositivo MESH más lejano para estabilizar la conexión. En la prueba de `ping` se enviaron y recibieron 36 de 36 paquetes sin pérdida, respaldando la estabilidad en la banda de 5 GHz (`KAN-4`).
- **Conexión SSH exitosa:** se verificó que el servicio SSH está activo y a la escucha en el puerto `22` dentro de la máquina virtual, permitiendo la administración remota segura desde el host (`KAN-5`).
