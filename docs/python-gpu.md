# Python, GPU y Jupyter

## Virtual environments

Hay varios environments configurados para usar con la GPU en `/opt/venvs`. Tienen los paquetes usuales (numpy, pandas, matplotlib, …), xgboost y keras o pytorch con CUDA:

| Environment | Incluye |
| --- | --- |
| `ml` | Keras 3 |
| `ml-keras2` | Keras 2 |
| `ml-torch` | PyTorch |

También podés crear el tuyo en tu home o en el directorio compartido `/opt/venvs-hep`.

Crear un environment:

```bash
make_venv <name> [requirements.txt]
```

Hacerlo disponible para usar desde un notebook:

```bash
install_env_kernel /opt/venvs-hep/<name>
```

Ver los environments disponibles:

```bash
list_venvs
```

Activar uno:

```bash
load_venv <name>
```

o

```bash
source /path-to-venv/bin/activate
```

Y desactivarlo:

```bash
deactivate
```

## Conda environments

Conda se usa de forma similar:

```bash
conda env list
conda activate ml
```

Crear un environment propio (queda en `/home/<user>/.conda/envs`):

```bash
conda create -n <name>
```

Hay un directorio compartido, con permisos para todos, donde se pueden crear y modificar environments: `/opt/conda-envs-hep`.

Crear un environment compartido:

```bash
conda create -p /opt/conda-envs-hep/<env-name> python=3.11 numpy matplotlib
```

Actualizar uno existente:

```bash
conda activate /opt/conda-envs-hep/<env-name>
conda install scipy
```

Hacerlo disponible para usar desde un notebook:

```bash
install_env_kernel /opt/conda-envs-hep/<env-name>
```

## GPU

El nodo principal tiene una GPU RTX 3090 para machine learning.

!!! warning ""
    **Chequeá el uso de la GPU antes de usarla.** Podés ver su estado con `nvidia-smi`, `nvtop` o [`juno gpu`](juno.md#gpu).

**Keras:** por defecto usa la GPU. Para deshabilitarla:

```python
os.environ["CUDA_VISIBLE_DEVICES"] = "-1"
```

**PyTorch:**

```python
if use_gpu:
    device = torch.device("cuda")
else:
    device = torch.device("cpu")
```

**xgboost:**

```python
xgb_model = xgb.XGBRegressor(tree_method="hist", device="cuda")
```

## Jupyter notebooks

También podés usar la GPU desde un notebook: con JupyterHub en el navegador (lo más simple) o con VSCode.

### JupyterHub

En `jupiter` corre un JupyterHub: entrás con tu usuario y contraseña del cluster y tenés tu propio JupyterLab, con tus archivos, una terminal y los notebooks con la GPU. No hace falta arrancar nada a mano.

1. En tu computadora, abrí el túnel (queda corriendo en segundo plano):

    ```bash
    ssh -NfL 8000:localhost:8000 jupiter
    ```

2. Abrí <http://localhost:8000> en el navegador y entrá con tu usuario y contraseña del cluster.

3. Elegí el kernel del environment que quieras usar, por ejemplo `venvs/ml-torch`. Están todos los de `/opt/venvs` y `/opt/venvs-hep`, y los que agregues con `install_env_kernel`.

En el panel de la izquierda podés navegar tus archivos, abrirlos y subir o bajar archivos (arrastrando, o con clic derecho → *Download*). *File → New → Terminal* abre una terminal en `jupiter`, como por ssh.

!!! note ""
    - Para cerrar la sesión del todo: *File → Hub Control Panel → Stop My Server*. Cerrar la pestaña no la cierra.
    - Un kernel que no se usa durante 12 horas se cierra solo (libera la memoria de la GPU), y tu server se apaga tras 24 horas sin actividad. Tus archivos quedan; lo que estaba en la memoria del kernel se pierde.
    - El límite de memoria es el mismo que en la terminal (48 GB por usuario en `jupiter`).
    - Si `ssh -NfL` dice que el puerto 8000 está ocupado en tu computadora, usá otro: `ssh -NfL 8800:localhost:8000 jupiter` y abrí <http://localhost:8800>.

### VSCode

1. Conectate a `jupiter` con Remote-SSH.
2. En un notebook, elegí **Select Kernel → Jupyter Kernel** y el kernel que quieras usar.
3. Si no lo detecta automáticamente, usá **Select interpreter** con el path del environment (por ejemplo `/opt/venvs/ml/bin/python`) y después **Select Kernel** con ese mismo environment.

### Jupyter a mano

Si preferís arrancar tu propio server de Jupyter en vez de usar JupyterHub, activá el environment y arrancalo en el cluster:

```bash
load_venv ml
jupyter lab --no-browser --port 9999
```

Eso muestra una dirección con el puerto y un token, por ejemplo:

```
http://localhost:9999/lab?token=<token>
```

En tu computadora, redirigí ese puerto:

```bash
ssh -NfL localhost:9999:localhost:9999 <user>@jupiter
```

Y abrí esa misma dirección en el navegador.

!!! tip ""
    Si el puerto 9999 ya lo usa otra persona, elegí otro número.
