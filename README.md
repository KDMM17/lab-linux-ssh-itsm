# lab-linux-ssh-itsm
Laboratorio práctico de administración Ubuntu Server (SSH) y gestión de tickets ITSM en Jira Service Management.

### Estructura en Jira
- **Soporte (ITSM/SLA):** atención a incidencias y seguimiento con usuario final(`SOP-1`).
- **Proyect IT helpdesk (kanban):** gestión interna de infraestructura, red y acceso SSH(`KAN-1` a `KAN-4`).

## Información de referencia del Servidor 
- **Sistema operativo:** Nombre de ISO (UBUNTU) (`KAN-1`).
- **Puerto activo:** N° de puerto (2222) (`KAN-1`).
- **Redirección NAT:** host `127.0.0.1` puerto `2222` -> Ubuntu ( `10.0.2.15`  ) puerto `22` (`KAN-1`).
- **Llaves existentes:**  `Ed25519` en el host Windows 11 (`kevin@DESKTOP-IUL2M0P`) , se configuró la clave pública en `/home/lab-server/.ssh/authorized_keys` en formato Unix con permisos adecuados (`700 en ~/.ssh y 600 en authorized_keys`) y se verificó el inicio de sesión automático sin contraseña hacia `lab-server@127.0.0.1` en el puerto `2222` (`KAN-2`).
- **Configuración SSH:** Se definió el alias `lab-server` apuntando al entorno local y a la llave `ed25519` previamente configurada: Host `lab-server` HostName `127.0.0.1` User `lab-server` Port `2222` IdentityFile `~/.ssh/id_ed25519` (`KAN-3`).
- **Despliegue MESH:** se valido la ubicación y la interferencia presente en él entorno dando así una reinstalación del dispositivo `MESH` mas lejano para garantizar una  conectividad estable en la prueba de ping se realizo un total de 36 mensajes con un 36 paquetes recibidos exitosamente todo esto garantisando la estabilidad por la banda 5g (`KAN-4`).
- **conexión shh exitosa:** se verifico el estado de escucha en el puerto `22` y esta activo confirmando que el archivo `ssh` esta utilizable para la administración segura (`KAN-5`).
- **diagnostico y verificación de servicios ssh**
  Se realizó una verificación completa de los registros de acceso `SSH`, confirmando el estado activo del servicio, validando los inicios de sesión exitosos mediante `llaves criptográficas` y descartando intentos de acceso no autorizados (`KAN-6`).
se realizo la revisión rutinaria del estado y verificación de usuarios y se confirma que la información esta dentro de los parámetros autorizados.
- **Refuerzo del sistema de seguridad**
se procede a cambiar el puerto `22` utilizado por defecto por el `servidor linux` a un puerto diferente para evitar posibles `aperturas de seguridad` por parte de `entes maliciosos` (`KAN-7`).Se realizo el cambio del puerto `22` al `2222` y se desactivo el `PermitRootLogin` para fortalecer el nivel de seguridad. 
- **Resolucion de incidencia en credencial SSH**
debido a que nuestro servidor Linux se encuentra operando en `VirtualBox` es necesario realizar una reconfiguración manual del puerto invitado al puerto `2222` para que los cambios realizados en el servidor se puedan comunicar con mi servidor Windows a la hora de realizar la conexión ssh (`KAN-7`).
- **Revisión rutinaria estados de cesión en ssh usuario lab-server**
verificación de cesión en `ssh` para el usuario `lab-server` (`KAN-8`).se realizo la revisión por medio del comando `sudo tail /var/log/auth.log` y no se encontró ningún registro de  sesiones fallidas o intrusiones por parte de `usuarios maliciosos`.
- **Mantenimiento preventivo y actualización de servidor Linux**
`actualizar paquetería` y realizar verificación de estabilidad posterior tras la `actualización`(`KAN-9`). se realizo `respaldo` y `actualización` de la paquetería Linux y se comprobó la correcta `actualización` de los paquetes y que no hayan discrepancias en su totalidad.
- **configuración de firewall UFW**
configuración y activación de `UFW` en `lab-server` para filtrar trafico entrante, asegurando el acceso `SSH` por el puerto`2222` (`KAN-10`).Se configuro el uso del `firewall UFW` por medio del comando `sudo ufw allow 2222/tcp`  y se activo usando el comando  `sudo ufw enable` se verifico el cambio por medio de `sudo ufw status` y para confirmar que no se eliminaran los cambios al reiniciarse el equipo se uso el comando `sudo reboot` para reiniciar el `servidor` y verificar que siguiera operativa la configuración de `firewall UFW` por medio del `comando ufw status`.
- **centralización de registros de evento del sistema con journald**
asegurar la observabilidad y la seguridad centralizando las `bitácoras`. En la descripción, configurando `systemd-journald` para reenviar los eventos del sistema a un `servidor externo` en tiempo real (`KAN-11`).  Se realizó la configuración del servicio `systemd-journald` para que envíe automáticamente los `registros de eventos`, garantizando un seguimiento confiable ante posibles pérdidas de datos en el `servidor`. Una vez aplicado el cambio, se reinició el servicio para asegurar la correcta persistencia de la configuración.
- **configuring persistent loggin**
configure the `system logging` and verify `module` parameters (`KAN-12`).Verify: dependencies  `systemd-journald`.Identified `driver` error in `vmwgfx` module verified: logs end activity.
- **server ssh hardening and user configuration**
verify `server` status and updates,create `labuser` account and grant `sudo privileges`,disable root login via `ssh` and restart service (`KAN-13`).
verify: status and updates 
creation: `labuser` account
verified: configuration `ActiveRoot`.
- **Installed Fail2Ban to harden security protocols**
isntalling `fail2ban` end configuration parameters(`KAN-14`).Installed `Fail2Ban` and enforced baseline policy: `MaxRetry` set to three, `FindTime` to ten minutes, and `BanTime` to one hour.
- **installation and configuration fail2ban**
  verify and configure the parameters of `fail2ban`(`KAN-15`).
  installed and verified  the `fail2ban` configuration  applied  the new `security parameters`.
