# Almacenamiento

!!! danger ""
    - Solo el **home** tiene backup (ver [Backups](#backups)). `/scratch` y `/mnt/R5` **no tienen backup**.
    - **No guardes datos grandes en el home:** para datos de gran tamaño usá `/mnt/R5`.

## Home

Todos tienen un directorio en el home del nodo principal:

```
/home/<user>
```

## Scratch (NVMe, 1 TB)

En el nodo principal hay espacio rápido para uso **temporal**, por ejemplo para entrenar con la GPU:

```
/scratch/<user>
```

## RAID (RAID5 HDD, 18 TB)

Para guardar datos con más espacio:

```
/mnt/R5/<user>
```

- No está en el nodo principal y es HDD, así que es más lento. Pero todos los nodos tienen acceso, así que se puede usar desde HTCondor.
- Para descargar datos (por ejemplo con `rucio download`), corré la descarga desde el nodo principal directamente en `/mnt/R5/<user>`. La velocidad la limita internet, no el disco.
- No se puede entrar al nodo de almacenamiento (`n1`): todo se hace desde el nodo principal.

## Directorios compartidos

En `/scratch` y `/mnt/R5`, además de los directorios de cada usuario, hay directorios compartidos:

| Directorio | Acceso |
| --- | --- |
| `HEP` | Todos |
| `ATLAS` | Solo usuarios de ATLAS |
| `Pheno` | Solo usuarios de Pheno |

## Backups

Todas las noches, a las 3:30, se guarda una copia completa de `/home` (un *snapshot*).

!!! warning ""
    - Lo que creaste y borraste el mismo día, entre dos snapshots, **no se puede recuperar**.

### Recuperar archivos borrados

Desde el nodo principal podés ver los snapshots en `/mnt/snapshots`, un directorio por día:

```bash
ls -l /mnt/snapshots/

2026-12-10
2026-12-11
latest -> 2026-12-11
```

Cada día tiene el home como estaba a las **3:30 de ese día**, y `latest` es el último.

Los snapshots son de **solo lectura**: no podés romper el backup. Cada uno ve sus archivos con
los mismos permisos que en el home.

#### 1. Buscar el día

Para ver la versión de un archivo en cada snapshot (tamaño y fecha de modificación):

```bash
ls -l /mnt/snapshots/*/$USER/analisis/plot.py
```

Así se ve cuándo cambió o cuándo desapareció.

#### 2. Copiarlo de vuelta

Copialo **al lado** del original, con otro nombre, y después decidí qué te quedás:

```bash
# un archivo
cp -a /mnt/snapshots/2026-12-10/$USER/analisis/plot.py ~/analisis/plot.py.recuperado

# una carpeta
cp -a /mnt/snapshots/2026-12-10/$USER/analisis ~/analisis.recuperado
```

`cp -a` mantiene permisos y fechas.

!!! tip ""
    Para comparar con la versión actual antes de reemplazarla: `diff /mnt/snapshots/2026-12-10/$USER/analisis/plot.py ~/analisis/plot.py`.

Si necesitás recuperar todo tu home o algo que no encontrás, escribile a los administradores.
