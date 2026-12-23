# Laboratorio-linux-ssh-itsm

La finalidad de este laboratorio es documentar el avance y la evolución del tecnico en formacion en el entorno de Jira en cuanto a la gestión de tickets y el seguimiento documental, así como la aplicación práctica del conocimiento en el ámbito de la tecnología y las telecomunicaciones.

Al realizar este laboratorio empezamos con un proceso logístico **empezando por:**

- **Acondicionamiento de equipos:**
  Al referirnos por acondicionamiento de equipos damos por entendido que necesitamos tener listas las imágenes `ISO` de los equipos a utilizar y los aplicativos necesarios para iniciar dicha labor.

- **Entorno anfitrión (Host):**
  Equipo principal ejecutando `Windows 11`, configurado con los aplicativos de gestión (`Jira`) y la terminal `PowerShell` para la administración remota.

- **Virtualización y Servidor:**
  Despliegue de una máquina virtual en `VirtualBox` utilizando la imagen ISO de `Ubuntu Server`, preparando la infraestructura base para el laboratorio.

## Configuración y Flujo Técnico

Una vez alistados los equipos y entornos, se procede con la configuración del servidor y la gestión de incidencias:

- **Conexión remota (`SSH`):**
  Configuración y validación de acceso remoto desde Windows hacia Ubuntu Server (registrado en Jira como **KAN-1**, estado **Resuelta**, prioridad **Low**, asignado e informado por **técnico en turno**):
  - Se verificó el cliente `SSH` en Windows.
  - Se activó `openssh-server` en Ubuntu (`<IP_VM>:<PUERTO_SSH_INICIAL>`).
  - Se corrigió el reenvío de puertos en VirtualBox de `<PUERTO_TEMP>` a `<PUERTO_CONFIGURADO>` sobre `<IP_LOOPBACK>`.
  - Se validó la conexión remota desde la terminal.

- **Autenticación con llaves SSH (`Ed25519`):**
  Configuración de acceso automático sin contraseña desde Windows 11 hacia Ubuntu Server (registrado en Jira como **KAN-2**, estado **Resuelta**, prioridad **Medium**, asignado e informado por **técnico en turno**):
  - Se generó el par de llaves criptográficas `Ed25519` en el host Windows 11 (`<HOST_WINDOWS>`).
  - Se transfirió y configuró la llave pública en `/home/<ALIAS_SSH>/.ssh/authorized_keys` en formato Unix.
  - Se asignaron los permisos de seguridad correspondientes (`700` en `~/.ssh` y `600` en `authorized_keys`).
  - Se verificó el inicio de sesión automático sin contraseña hacia `<ALIAS_SSH>@<IP_LOOPBACK>` en el puerto `<PUERTO_CONFIGURADO>`.

- **Simplificación de acceso SSH (`~/.ssh/config`):**
  Configuración de alias local en Windows 11 para estandarizar y agilizar la conexión administrativa hacia Ubuntu Server (registrado en Jira como **KAN-3**, estado **Resuelta**, prioridad **Low**, asignado e informado por **técnico en turno**):
  - Se creó el archivo de configuración SSH (`~/.ssh/config`) en el host Windows 11 (`<HOST_WINDOWS>`).
  - Se definió el alias `<ALIAS_SSH>` apuntando al entorno local y a la llave `ed25519` previamente configurada:

    ```text
    Host <ALIAS_SSH>
        HostName <IP_LOOPBACK>
        User <ALIAS_SSH>
        Port <PUERTO_CONFIGURADO>
        IdentityFile ~/.ssh/<LLAVE_SSH>
    ```

  - Se verificó el inicio de sesión ejecutando únicamente `ssh <ALIAS_SSH>` desde PowerShell, sin parámetros adicionales ni contraseña.

- **Despliegue y estabilidad de nodo Mesh (`5 GHz`):**
  Instalación y validación de un nodo Mesh secundario (repetidor remoto) en banda de `5 GHz` en el punto más estable disponible evitando interferencia electromagnética o física (registrado en Jira como **KAN-4**, tipo **Epic**, estado **Resuelta**, prioridad **Medium**, asignado e informado por **técnico en turno**):
  - Se verificaron los indicadores físicos: encendido en verde fijo y enlace de `5 GHz` en naranja continuo.
  - Se ejecutó prueba de estabilidad (`ping -t` a la puerta de enlace del Mesh): 36 paquetes enviados, 36 recibidos, `0%` de pérdida y tiempos de ida y vuelta de `1 ms` (mínimo), `6 ms` (máximo) y `2 ms` (media).
  - Se confirmó que el enlace quedó operativo y estable con captura de evidencia adjunta en Jira.

- **Conexión SSH exitosa:**
  Acceso por clave pública configurado con éxito para administración remota y segura desde Windows hacia la máquina virtual Linux sin contraseña (`KAN-5`):
  - Se verificó el estado de escucha en el puerto `<PUERTO_SSH_INICIAL>` dentro de la máquina virtual, confirmando que el servicio `ssh` está activo y utilizable para la administración segura.
  - Se validó la etiqueta `ssh` y se adjuntó la evidencia correspondiente en el ticket de Jira.

- **Diagnostico y verificación de servicios ssh**
  Se realizó una verificación completa de los registros de acceso `SSH`, confirmando el estado activo del servicio, validando los inicios de sesión exitosos mediante `llaves criptográficas` y descartando intentos de acceso no autorizados (`KAN-6`).
  - se realizo la revisión rutinaria del estado y verificación de usuarios y se confirma que la información esta dentro de los parámetros autorizados.

- **Refuerzo del sistema de seguridad**
  se procede a cambiar el puerto `<PUERTO_SSH_INICIAL>` utilizado por defecto por el `servidor linux` a un puerto diferente para evitar posibles `aperturas de seguridad` por parte de `entes maliciosos` (`KAN-7`).
  se realizo el cambio del puerto `<PUERTO_SSH_INICIAL>` al `<PUERTO_CONFIGURADO>` y se desactivo el `PermitRootLogin` para fortalecer el nivel de seguridad. 

- **Resolucion de incidencia en credencial SSH**
  debido a que nuestro servidor Linux se encuentra operando en `VirtualBox` es necesario realizar una reconfiguración manual del puerto invitado al puerto `<PUERTO_CONFIGURADO>` para que los cambios realizados en el servidor se puedan comunicar con mi servidor Windows a la hora de realizar la conexión ssh (`KAN-7`).

- **Revisión rutinaria estados de sesión en ssh usuario <ALIAS_SSH>**
  verificación de cesión en `ssh` para el usuario `<ALIAS_SSH>` (`KAN-8`).
  se realizo la revisión por medio del comando `sudo tail /var/log/auth.log` y no se encontró ningún registro de  sesiones fallidas o intrusiones por parte de `usuarios maliciosos`.

- **Mantenimiento preventivo y actualización de servidor Linux**
  `actualizar paquetería` y realizar verificación de estabilidad posterior tras la `actualización`(`KAN-9`).
  se realizo `respaldo` y `actualización` de la paquetería Linux y se comprobó la correcta `actualización` de los paquetes y que no hayan discrepancias en su totalidad.

- **configuración de firewall UFW**
  configuración y activación de `UFW` en `<ALIAS_SSH>` para filtrar trafico entrante, asegurando el acceso `SSH` por el puerto`<PUERTO_CONFIGURADO>` (`KAN-10`).
  se configuro el uso del `firewall UFW` por medio del comando `sudo ufw allow <PUERTO_CONFIGURADO>/tcp`  y se activo usando el comando  `sudo ufw enable` se verifico el cambio por medio de `sudo ufw status` y para confirmar que no se eliminaran los cambios al reiniciarse el equipo se uso el comando `sudo reboot` para reiniciar el `servidor` y verificar que siguiera operativa la configuración de `firewall UFW` por medio del `comando ufw status`.

- **centralización de registros de evento del sistema con journald**
  asegurar la observabilidad y la seguridad centralizando las `bitácoras`. En la descripción, configurando `systemd-journald` para reenviar los eventos del sistema a un `servidor externo` en tiempo real (`KAN-11`).
  Se realizó la configuración del servicio `systemd-journald` para que envíe automáticamente los `registros de eventos`, garantizando un seguimiento confiable ante posibles pérdidas de datos en el `servidor`. Una vez aplicado el cambio, se reinició el servicio para asegurar la correcta persistencia de la configuración.

- **configuring persistent loggin**
configure the `system logging` and verify `module` parameters (`KAN-12`).
verify: dependencies  `systemd-journald`.Identified `driver` error in `<MODULO_GRAFICO>` module verified: logs end activity.

- **server ssh hardening and user configuration**
verify `server` status and updates,create `<USUARIO_ADMIN>` account and grant `sudo privileges`,disable root login via `ssh` and restart service (`KAN-13`).
verify: status and updates 
creation: `<USUARIO_ADMIN>` account
verified: configuration `ActiveRoot`.

- **Installed Fail2Ban to harden security protocols**
  isntalling `fail2ban` end configuration parameters(`KAN-14`).
  Installed `Fail2Ban` and enforced baseline policy: `MaxRetry` set to three, `FindTime` to ten minutes, and `BanTime` to one hour.

- **installation and configuration fail2ban**
  verify and configure the parameters of `fail2ban`(`KAN-15`).
  installed and verified  the `fail2ban` configuration  applied  the new `security parameters`.

- **hardening and auditing server ssh**
  define `cybersecuryti` rulers and protocls  for hearding to prevent malicious attacks(`KAN-16`).
  set `PasswordAuthentication` no and `usePAM` no  restart the service to apply configuration we proceed to install the auditd program  and configure audit rule for `ssh` checks and `sudo` permissions. 

- **audit and report cibersecurity verification**
  analyze and  report `security logs`(`KAN-17`).
  verified status service and filter `account stuatus access`  and `evidencing access` failures for ip `<SOURCE-IP>`. 
