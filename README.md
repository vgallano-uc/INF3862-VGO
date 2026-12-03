# INF3862-VGO

Comparación de perfiles de usuarios con smartwatch para proponer qué categorías y atributos de recetas destacar.

E1: [informe](entregas/E1/informe.pdf) y [anexo](entregas/E1/anexos/anexos.pdf).

E2: [informe](entregas/E2/informe.pdf) y [notebook](entregas/E2/procesamiento.ipynb).

Con Python 3.13, uv y los [datos](datos/README.md), ejecutar desde esta carpeta:

```powershell
uv sync --locked
uv run python -m ipykernel install --prefix .venv --name inf3862-vgo
uv run jupyter nbconvert --to notebook --execute --inplace entregas/E2/procesamiento.ipynb --ExecutePreprocessor.timeout=1200
```
