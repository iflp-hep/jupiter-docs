# Juno

[**Juno**](https://es.wikipedia.org/wiki/Juno_(sonda_espacial)) es el sistema que monitorea el cluster: cada pocos minutos revisa los nodos, HTCondor, la GPU, el almacenamiento y la memoria del nodo principal, y le avisa al administrador si algo anda mal.

Desde el nodo principal podés usar el comando `juno` para ver el estado de lo que te interesa: cuánto se está usando HTCondor y la GPU, cuánto espacio ocupan tus directorios o cuánta memoria estás usando.

## Comandos

Corré `juno` (o `juno help`) para ver la lista:

```bash
juno
```

| Comando | Qué muestra |
| --- | --- |
| `juno condor` | Slots de HTCondor ocupados en cada nodo y jobs en la cola por usuario |
| `juno condor q` | La cola completa de HTCondor |
| `juno gpu` | Uso, memoria y temperatura de la GPU, y quién la está usando |
| `juno du` | Cuánto ocupan tus directorios en `/home`, `/scratch` y `/mnt/R5` |
| `juno mem` | Cuánta memoria estás usando en el nodo principal y tus procesos más grandes |
| `juno nodes` | Qué nodos de cómputo están prendidos |

### HTCondor

`juno condor` muestra un resumen: cuántos slots están ocupados en cada nodo y cuántos jobs tiene cada usuario corriendo, en espera o retenidos. Sirve para ver de un vistazo si hay lugar antes de mandar jobs.

```
$ juno condor
✓ Slots: 8 of 20 busy (40%), 68 CPUs
Node  Busy  Idle  Total  Usage
----  ----  ----  -----  -----
  n2     4     2      6  66.67%
  n3     2     0      2  100.00%
  ...
```

Para el detalle de cada job seguí usando `condor_q` (ver [HTCondor](htcondor.md)).

### GPU

Antes de usar la GPU, fijate si alguien más la está usando:

```
$ juno gpu
NVIDIA GeForce RTX 3090: use 87% · mem 20.0/24.0 GB · 70C · 310/350 W · fan 60%

Processes (1):
  usuario1    20.0 GB   2h00m
```

Muestra cuánta memoria de la GPU usa cada uno y hace cuánto. Si está ocupada, coordiná con esa persona.

### Espacio en disco

`juno du` muestra cuánto ocupan tus directorios en cada lugar, qué porcentaje del disco es y en qué puesto estás entre todos los usuarios:

```
$ juno du
Usage of usuario1:
• HOME (/home/usuario1): 120.5GB, 7% of the disk, #3 of 14 (du 12-16 21:12)
• SCRATCH (/scratch/usuario1): 16.6GB, 1% of the disk, #2 of 16 (du 12-16 21:12)
• R5 (/mnt/R5/usuario1): 71.3GB, 0% of the disk, #3 of 19 (du 12-16 21:14)
```

!!! note ""
    Los tamaños se calculan una vez por hora (la hora del cálculo aparece entre paréntesis), así que si recién borraste algo todavía no se ve. Para el tamaño exacto en el momento, usá `du -sh <directorio>`.

### Memoria

En el nodo principal cada usuario tiene un límite de memoria, que incluye la terminal, Jupyter y todo lo que corras ahí:

- Desde **40 GB** tus procesos se vuelven más lentos.
- A los **48 GB** el sistema mata el proceso más grande.

`juno mem` muestra cuánto estás usando y tus procesos más grandes:

```
$ juno mem
Memory of usuario1 on jupiter: 12.3 GB RAM + 0.0 GB swap
Per-user limits: slowed down from 40.0 GB, processes killed at 48.0 GB, swap up to 8.0 GB
In use: 26% of the limit

Biggest processes:
    10.1 GB   1h20m  python analysis.py (pid 123456)
     1.8 GB   3h05m  jupyter-lab (pid 123001)
```

Si un proceso se te cortó de golpe, fijate acá si estabas cerca del límite. Para análisis que necesitan mucha memoria, usá HTCondor o un job interactivo (ver [HTCondor](htcondor.md)).

### Nodos

`juno nodes` muestra qué nodos de cómputo están prendidos. Si tus jobs no arrancan, puede ser que algún nodo esté apagado o en mantenimiento.

```
$ juno nodes
Nodes (last check, every 15 min):
  n2   ✓ on
  n3   ✓ on
  ...
```

## Mails de Juno

Capaz recibís un mail automático de Juno si:

- uno de tus directorios ocupa demasiado espacio,
- estás usando mucha memoria en el nodo principal y te acercás al límite,
- el sistema mató uno de tus procesos por pasar el límite de memoria.

El mail explica qué pasó y qué hacer. Si no sabés cómo resolverlo, escribime.
