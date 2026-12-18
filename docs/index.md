# JUPITER docs

**(mini-)cluster del grupo de Física de Altas Energías del IFLP**

!!! info ""
    Para conectarte necesitás acceso a la VPN y una cuenta en el cluster. Ver [Acceso](acceso.md).
    Ante cualquier problema o consulta, escribile al administrador del cluster.

!!! info ""
    **Juno** es el sistema que monitorea el cluster. Podés usar el comando `juno` para ver el estado de la GPU, condor, etc. Y capaz te manda un mail si uno de tus directorios ocupa demasiado espacio, o estás usando mucha memoria.  Ver [Juno](juno.md).

## Recursos

- Nodo principal: login, GPU (RTX 3090), y envío de jobs a HTCondor
- Nodo de almacenamiento (RAID5 de 18 TB, montado en `/mnt/R5`)
- 6 nodos de cómputo para ejecutar jobs de HTCondor (~20 slots)

Todos los nodos tienen AlmaLinux 9, acceso a `/mnt/R5` y a CVMFS.



## Contenido

- [Acceso](acceso.md): conectarse por SSH, tmux y screen
- [Almacenamiento](almacenamiento.md): home, scratch, RAID, directorios compartidos, backups y cómo recuperar archivos borrados
- [Apptainer](apptainer.md): containers
- [HTCondor](htcondor.md): mandar jobs a los nodos de cómputo
- [Python, GPU y Jupyter](python-gpu.md): virtual environments, conda, GPU y notebooks
- [ROOT](root.md)
- [ATLAS](atlas.md): CVMFS, proxy de la grid, MCP para Claude Code y SALT
- [Simulaciones](simulaciones.md): MadGraph + Pythia + Delphes y `mgpd`
- [Juno](juno.md): el monitor del cluster y el comando `juno` (uso de HTCondor, GPU, disco y memoria)
- [Claude](claude.md): Usar claude code y MCPs instalados
