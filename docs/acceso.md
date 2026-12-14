# Acceso

El nodo principal es `jupiter`

!!! note ""
    - Para conectarte desde afuera de la red del IFLP tenés que usar la VPN.
    - Los datos de conexión (`<JUPITER-IP>`) te los envía el administrador cuando se crea tu cuenta.
    - Si no tenés usuario o tenés problemas para iniciar sesión la primera vez, avisale al administrador para resetear el password.

## Conectarse por SSH

```bash
ssh <user>@<JUPITER-IP>
```

Para no tener que escribir la IP cada vez, agregá esto a `~/.ssh/config`, reemplazando `<user>` por tu usuario en el cluster:

```
Host jupiter
    User <user>
    HostName <JUPITER-IP>
```

Y después te conectás con:

```bash
ssh jupiter
```

Otra opción es agregar esta línea a `/etc/hosts`:

```
<JUPITER-IP> jupiter
```

## Ver y copiar archivos

Todo esto usa la misma conexión SSH (y el alias `jupiter` de arriba), así que no hace falta instalar nada en el cluster. Ves los mismos archivos y con los mismos permisos que en la terminal.

### Desde el explorador de archivos

- **Linux (Archivos/Nautilus de GNOME)**: *Otras ubicaciones* → *Conectar al servidor*, escribí `sftp://jupiter/` y Enter. Con Ctrl+D lo agregás a los marcadores.
- **Linux (Dolphin de KDE)**: escribí `sftp://jupiter/` en la barra de direcciones.
- **macOS**: el Finder no abre SFTP. Usá [Cyberduck](https://cyberduck.io/) (gratis): *Abrir conexión* → *SFTP*, servidor `jupiter` (o `<JUPITER-IP>`) y tu usuario.

Con eso navegás, abrís y arrastrás archivos como en una carpeta local. Para archivos grandes o muchos archivos, mejor `rsync` (abajo).

### Montar el cluster como una carpeta (sshfs)

En Linux, con `sshfs` instalado (`sudo apt install sshfs` o `sudo dnf install fuse-sshfs`):

```bash
mkdir -p ~/jupiter
sshfs jupiter: ~/jupiter          # tu home del cluster en ~/jupiter
fusermount -u ~/jupiter           # para desmontar
```

En macOS hace falta instalar [macFUSE](https://macfuse.github.io/) y sshfs; Cyberduck es más simple.

### Desde la terminal

```bash
scp archivo.pdf jupiter:~/                     # copiar un archivo al cluster
scp jupiter:~/resultados/plot.png .            # traer un archivo
rsync -avP jupiter:~/resultados/ resultados/   # traer un directorio (retoma si se corta)
```

### VS Code

La extensión *Remote - SSH* abre carpetas del cluster directamente en el editor: F1 → *Remote-SSH: Connect to Host* → `jupiter`.

### En el navegador (JupyterHub)

El navegador de archivos de JupyterLab también sirve para ver, subir y bajar archivos desde el navegador. Ver [JupyterHub](python-gpu.md#jupyterhub).

## tmux y screen

`tmux` y `screen` están instalados. Sirven para dejar una sesión abierta con algo corriendo aunque te desconectes.

- Referencia rápida de tmux: <https://tmux.app/cheat-sheet/>
