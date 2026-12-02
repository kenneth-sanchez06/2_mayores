# Búsqueda del Primer y Segundo Mayor en Python

Cuaderno de Jupyter (`Python 3`) que genera una lista de números enteros positivos aleatorios no ordenados y obtiene los dos valores mayores mediante un recorrido lineal en un solo pase.

## Tecnologías
- Python 3 (Jupyter Notebook / IPython)
- Librería estándar de Python (`random`)

## Estructura del proyecto
```text
├── dos_mayores.ipynb
└── README.md
```
## Funcionamiento
- Genera datos: Crea una lista de 20 números enteros aleatorios entre 1 y 200 (random.randint(1, 200)), imprime cada valor separado por coma y retorna la lista generada.
- Calculo de los 2 mayores: Inicializa max_1 y max_2 con los dos primeros elementos ordenados de mayor a menor y recorre el resto de la lista actualizando ambos máximos en tiempo $O(n)$: si el elemento actual supera a max_1, desplaza el anterior max_1 a max_2 y asigna el nuevo máximo; si solo supera a max_2, actualiza max_2.

## Ejecución
- Clona o descarga Los 2 mayores.ipynb en un directorio.
- Abre el cuaderno en Jupyter Notebook, JupyterLab o Visual Studio Code con un kernel de Python 3.
- Ejecuta las celdas de código en orden para generar la lista aleatoria e imprimir los dos números mayores.

## Autor
Angel Kenneth Sánchez Sandoval
