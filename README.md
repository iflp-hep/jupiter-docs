# Guía de usuarios de JUPITER

Fuente en Markdown de la guía publicada en https://iflp-hep.github.io/jupiter-docs/

- Las páginas están en `docs/`; el menú se define en `mkdocs.yml` (`nav`).
- Cada push a `main` publica la guía automáticamente (GitHub Actions).
- **No incluir** IPs, datos de la VPN, usuarios ni contraseñas: es un repositorio público.

Vista previa local (Zensical necesita Python ≥ 3.10):

```bash
python3.12 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/zensical serve
```

Sirve la página en `localhost:8000` de la máquina donde corre. Si corre en el cluster, abrí un
túnel SSH desde tu computadora y entrá a <http://localhost:8000>:

```bash
ssh -N -L 8000:localhost:8000 <usuario>@<nodo principal>
```

`-N` solo abre el túnel, sin shell; cortalo con Ctrl+C. Si el puerto 8000 está ocupado, usá
otro en los dos lados: `zensical serve -a localhost:8001` y `-L 8001:localhost:8001`.
Antes de pushear, `.venv/bin/zensical build --strict` (lo mismo que corre el CI).
