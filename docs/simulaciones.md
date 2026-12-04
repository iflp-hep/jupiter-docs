# Simulaciones

## Imágenes de MadGraph + Pythia + Delphes

Imágenes de Docker y Apptainer disponibles:

| MadGraph | Pythia | Delphes | Docker | Apptainer | Dockerfile |
| --- | --- | --- | --- | --- | --- |
| 3.3.2 | 8.306 | 3.5.0 | `mg-pythia-delphes:3.3.2` | `mg-pythia-delphes-3.3.2.sif` | [Dockerfile](https://github.com/franaln/mg-pythia-delphes/blob/main/images/mg-pythia-delphes-3.3.2.Dockerfile) |
| 3.5.6 | 8.306 | 3.5.0 | `mg-pythia-delphes:3.5.6` | `mg-pythia-delphes-3.5.6.sif` | [Dockerfile](https://github.com/franaln/mg-pythia-delphes/blob/main/images/mg-pythia-delphes-3.5.6.Dockerfile) |

Modelos extra incluidos:

- `invisibleBA_UFO`
- `loop_qcd_qed_sm`
- `SM_LQHH_MU2-LAM3-LAM1-LAM2`
- `SM_LQs`


## Cómo usarlas

### Con Docker (fuera de jupiter)

Cargar la imagen con la versión que quieras:

```bash
docker run -it --rm franaln/mg-pythia-delphes:3.3.2
```

Adentro, configurar el entorno y usar MadGraph:

```bash
source /setup_mg_pythia_delphes.sh
mg5_aMC
```

### Con Apptainer en jupiter

```bash
apptainer run /opt/images/mg-pythia-delphes-3.3.2.sif
```

### Con HTCondor

En el archivo `.sub`:

```
universe = container
container_image = /opt/images/mg-pythia-delphes-latest.sif
...
```

Ver [Condor + Apptainer](htcondor.md#condor-apptainer).



## mgpd

Con este comando se puede correr el workflow de forma local o en HTCondor.

!!! note ""
    Esta sección resume lo básico. La documentación completa está en el [README](https://github.com/franaln/mg-pythia-delphes/blob/main/README.md), y hay configuraciones de ejemplo en [examples](https://github.com/franaln/mg-pythia-delphes/tree/main/examples).

!!! info ""

    Si venís de `run_mg_pythia_delphes.sh`, podés usar el mismo archivo de configuración que usabas con el script viejo:

    ```bash
    mgpd run config.yml -o /mnt/R5/<user>/output --mode condor
    ```


Para ver las imágenes disponibles en JUPITER:

```bash
mgpd images
```

Ejemplo con el directorio de configuración `project_pp_X` (con un `config.yml`) y el directorio de producción `/mnt/R5/<user>/project_pp_X_run_01`.

Crear un proyecto nuevo:

```bash
mgpd create project_pp_X --process "generate p p > ta+ ta-" --level detector --mode condor
```

Antes de correr, revisá `project_pp_X/config.yml` (imagen, `nevents` por job, `njobs`, outputs) y las cards en `project_pp_X/cards/`. Después chequeá la configuración:

!!! note "Modelos distintos de `sm`"
    La param card que trae `mgpd` es la del modelo `sm`. Si el proceso importa otro modelo (incluidas restricciones como `sm-full` o `sm-no_b_mass`), `mgpd create` no pone `cards.param` y MadGraph usa la param card por defecto de ese modelo. Para cambiar parámetros, corré una vez, copiá `RUN/Cards/param_card.dat` de la producción a `cards/` y poné `cards.param`. `mgpd validate-config` te avisa si importás otro modelo y seguís usando la card de `sm`.

```bash
mgpd validate-config project_pp_X
```

!!! warning ""
    No pongas `output` ni `launch` en el bloque `process`: `mgpd` los agrega solo. Si copiás un `proc_card_mg5.dat` de MadGraph, sacale la línea `output ...`.

Antes de mandar todo a HTCondor, podes probar la configuración localmente con pocos eventos. En `project_pp_X/config.yml` bajá `run.nevents` (por ejemplo a 100) y poné `run.njobs: 1`, y corré:

```bash
mgpd run project_pp_X -o /mnt/R5/<user>/project_pp_X_test --mode local
```

En jupiter, `--mode local` corre los jobs uno atrás del otro en la misma sesión, con la imagen de Apptainer. Por eso conviene que la prueba sea chica. Si termina bien, revisá el output con `mgpd validate-results /mnt/R5/<user>/project_pp_X_test` y volvé a poner los valores de `nevents` y `njobs` para la producción.

Correr la producción en HTCondor:

```bash
mgpd run project_pp_X -o /mnt/R5/<user>/project_pp_X_run_01 --mode condor
```

Usá un directorio de producción nuevo para cada corrida.

Ver el estado de la producción:

```bash
mgpd status /mnt/R5/<user>/project_pp_X_run_01
```

Con `--stages` también estima en qué etapa está cada job que está corriendo (`survey`, `event_generation`, `pythia8`, `delphes`, etc.), mirando el final de su stdout. Muestra el progreso de MadGraph o Pythia8 si aparece y las últimas líneas de `ERROR` del log:

```bash
mgpd status /mnt/R5/<user>/project_pp_X_run_01 --stages
```

Es solo una estimación: el estado que vale es el de HTCondor. Revisa como mucho 50 jobs por llamada.

Validar el output cuando termina. Que los jobs figuren como `completed` no significa que los outputs estén bien:

```bash
mgpd validate-results /mnt/R5/<user>/project_pp_X_run_01
```

Recuperar jobs fallidos:

```bash
mgpd recover /mnt/R5/<user>/project_pp_X_run_01 --plan --json
mgpd recover /mnt/R5/<user>/project_pp_X_run_01 -o /mnt/R5/<user>/project_pp_X_retry_01
mgpd execute /mnt/R5/<user>/project_pp_X_retry_01
```

No borres ni muevas el directorio original ni los de recuperación.

Unir el output, siempre desde el directorio original (así incluye las recuperaciones). El resultado queda en `merged/`:

```bash
mgpd merge /mnt/R5/<user>/project_pp_X_run_01
```

También se puede crear un análisis simple con un archivo de configuración YAML usando los archivos ROOT de salida de Delphes:

```bash
mgpd create-analysis
# Editá analysis.yml: objetos, variables, cortes e histogramas.
mgpd analyse /mnt/R5/<user>/project_pp_X_run_01/merged --config analysis.yml -o analysis-results
```

### Uso avanzado

!!! note ""
    Más opciones en el README:

    - [Configuración](https://github.com/franaln/mg-pythia-delphes/blob/main/README.md#configuration): todas las opciones de `config.yml`, scans de parámetros y MadSpin
    - [Recuperación selectiva](https://github.com/franaln/mg-pythia-delphes/blob/main/README.md#selective-recovery) de jobs
    - [Merge parcial o por formato](https://github.com/franaln/mg-pythia-delphes/blob/main/README.md#merging) (`--allow-partial`, `--formats`)

#### Jobs multicore

MadGraph puede correr los canales del survey/refine en paralelo y repartir el shower de Pythia8 entre varios cores. Eso se controla con `run.cores` en `config.yml`:

```yaml
run:
  cores: slot   # default en condor
```

- `slot` (default en modo `condor`): usa todas las CPUs del slot donde cae el job. Los slots de jupiter son fijos (2 a 4 CPUs) y el job ocupa el slot entero igual, así que en general conviene dejarlo así.
- Un número `N`: pide `request_cpus = N`. El job solo puede correr en slots con al menos `N` CPUs, así que puede quedar más tiempo esperando.

En los modos locales se usa un solo core salvo que pongas un número. En el nodo de login de jupiter, que comparten todos los usuarios, una corrida local puede usar como mucho 6 cores (los jobs de HTCondor no tienen ese límite).

!!! warning ""
    Cada canal en paralelo es un proceso aparte, así que la memoria crece con la cantidad de cores. Si los jobs se quedan sin memoria, bajá `cores`.

En procesos loop-induced (`[noborn=QCD]`), MadGraph reparte cada iteración del survey de un canal en pocos jobs, así que cuando quedan uno o dos canales lentos la mayoría de los cores no hacen nada. Con más de un core, `mgpd` agrega `set survey_splitting` con la cantidad de cores para que esos canales usen todos. Si ponés `survey_splitting` en la run card o en `options.extra`, se respeta tu valor.

Si tenés una configuración vieja con un bloque `expert` (`mode: multi`, `ncores: N`), sacalo y poné `run.cores: N`. `mgpd validate-config` te avisa.

#### Gridpacks

Con un gridpack, el survey de MadGraph corre una sola vez y después cada job genera eventos a partir de esas grillas, sin repetir la integración. Sirve cuando querés muchos jobs del mismo proceso. Son dos producciones separadas y con la misma imagen: la generación de eventos corre en modo `condor`, y el gridpack se puede crear en `condor` o localmente.

**1. Crear el gridpack.** Un solo job, sin cards de MadSpin, Pythia8 ni Delphes (MadGraph no puede crear un gridpack con una card de MadSpin). `mgpd` deja afuera del gridpack los logs del survey, que no hacen falta para generar eventos y en procesos loop-induced suelen ser la mayor parte del tamaño:

```yaml
run:
  name: tt_gridpack
  mode: condor
  image: mg-pythia-delphes-3.3.2
  nevents: 100
  njobs: 1
  gridpack: create
  outputs: [gridpack, log]

process: |
  import model sm
  generate p p > t t~

cards:
  run: run_card.dat

options:
  seed: 1001
```

```bash
mgpd run create.yml -o /mnt/R5/<user>/tt_gridpack_run_01 --mode condor
mgpd validate-results /mnt/R5/<user>/tt_gridpack_run_01
```

Cuando termina, extraé el gridpack del output:

```bash
cd /mnt/R5/<user>/tt_gridpack_run_01
tar -xzf output_tt_gridpack_*.tar.gz --wildcards '*_gridpack.tar.gz'
```

??? tip "Crear el gridpack localmente"
    Sirve si querés usar más cores de los que tiene un slot de HTCondor. Poné un número en `run.cores` (como mucho 6 en el nodo de login) y corré con `--mode local`:

    ```bash
    mgpd run create.yml -o /mnt/R5/<user>/tt_gridpack_run_01 --mode local
    mgpd validate-results /mnt/R5/<user>/tt_gridpack_run_01
    ```

    El gridpack queda en `RUN/Events/run_01/<sample>_gridpack.tar.gz` dentro del directorio del job, así que no hay que extraer nada: poné ese archivo en `run.gridpack`.

**2. Generar eventos.** Poné en `run.gridpack` el archivo que extrajiste. El proceso y las cards de run y de parámetros ya vienen en el gridpack, así que acá solo van `nevents`, `njobs`, `outputs`, `options.seed` y, si querés, las cards de MadSpin, Pythia8 y Delphes:

```yaml
run:
  name: tt_events
  mode: condor
  image: mg-pythia-delphes-3.3.2
  nevents: 10000
  njobs: 20
  gridpack: /mnt/R5/<user>/tt_gridpack_run_01/output_tt_gridpack_<cluster>_0_gridpack.tar.gz
  outputs: [lhe, root, log]

cards:
  madspin: madspin_card.dat
  pythia: pythia8_card.dat
  delphes: delphes_card_ATLAS.dat

options:
  seed: 2001
```

```bash
mgpd run events.yml -o /mnt/R5/<user>/tt_events_run_01 --mode condor
```

A partir de acá, `status`, `validate-results`, `recover` y `merge` funcionan igual que antes. La producción guarda una copia del gridpack, así que si después cambiás el archivo no la afecta.

**Varios cores por job.** `gridrun` usa un solo core. Para generar eventos en paralelo, poné en la producción de eventos `run.gridruns: N` y un `run.cores` de al menos `N`:

```yaml
run:
  nevents: 10000
  njobs: 20
  cores: 4
  gridruns: 4
```

Cada job corre `N` gridruns en paralelo, cada uno con unos `nevents`/N eventos y su propia semilla, junta los LHE y después corre Pythia8 y Delphes una sola vez. Cada job sigue devolviendo una muestra con `nevents` eventos.

- Conviene cuando lo que más tarda es la generación de eventos, como en procesos loop-induced.
- Cada gridrun da su propia estimación de la sección eficaz, y si difieren en más de 5% el job falla. Dale a cada gridrun suficientes eventos.
- Cada gridrun usa una copia del gridpack, así que el job necesita más disco y memoria, y un slot con al menos `run.cores` CPUs.

!!! warning "Limitaciones"
    - Sin `run.gridruns`, `run.cores` solo acelera Pythia8.
    - El survey usa una precisión fija. La sección eficaz de cada job es la que estima MadGraph con los eventos de ese job, así que varía un poco de un job a otro.

Ejemplo completo en [example12_gridpack](https://github.com/franaln/mg-pythia-delphes/tree/main/examples/example12_gridpack).

#### Modelos extra

No tenés permiso para escribir en el directorio `models` de MadGraph dentro de la imagen, así que para agregar o restringir un modelo usá un directorio temporal:

```
import model sm-lepton_masses
add model taudecay_UFO --output=./models_tmp
import ./models_tmp-lepton_masses
```
