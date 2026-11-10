# Amenaza Fantasma

**Amenaza Fantasma** es un juego de naves de estilo arcade desarrollado en **Python** con **Pygame** por el grupo Debuggers UTN. Pilotás un Speeder, esquivás las naves enemigas que descienden por la pantalla y disparás para sumar puntos. El objetivo es sobrevivir el mayor tiempo posible y conseguir el puntaje más alto. [Ver el proyecto en GitHub](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Juego)

## Cómo se juega

La partida empieza automáticamente después de la pantalla de presentación. En la esquina superior izquierda se muestran la barra de energía, el puntaje y el nivel.

| Control | Acción |
| --- | --- |
| **↑ ↓ ← →** | Mover la nave en las cuatro direcciones. |
| **Barra espaciadora** | Disparar un láser. Mantenela presionada para seguir disparando. |
| **Cerrar la ventana** | Salir del juego. |

- Cada enemigo destruido con un láser suma **10 puntos**.
- Cada **250 puntos** subís un nivel y cambia el fondo.
- Empezás con **100 puntos de energía**. Cada choque con una nave enemiga resta **10**. Al llegar a cero aparece **GAME OVER** y el juego se cierra. Para jugar otra partida, volvé a ejecutar el programa.

## Instalación y ejecución

Necesitás **Python 3.10 o superior** y `pip`. El archivo `requirements.txt` fija la dependencia en **Pygame Community Edition 2.5.8**, que se importa en el código como `pygame`. [Ficha de pygame-ce 2.5.8](https://pypi.org/project/pygame-ce/2.5.8/)

Cloná el repositorio y entrá en la carpeta del juego.

```bash
git clone https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre.git
cd DebuggersUTN-Cuarto-Semestre/Juego
```

### Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

### Linux y macOS

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python main.py
```

Conservá la carpeta `assets_1/` junto a `main.py` para que el juego pueda cargar las imágenes y los sonidos.

## Cómo está organizado

En cada fotograma, el bucle principal lee el teclado, actualiza las posiciones, comprueba si hay colisiones y vuelve a dibujar la escena. El juego usa una ventana de **1700 × 1000 píxeles** y limita el bucle a **60 FPS**.

| Archivo o carpeta | Qué contiene |
| --- | --- |
| [`main.py`](main.py) | Inicia Pygame, carga los recursos y coordina el bucle, las colisiones, el puntaje y los cambios de nivel. |
| [`personaje.py`](personaje.py) | Define la nave del jugador, los enemigos y los láseres. También maneja la energía y el intervalo entre disparos. |
| [`explosiones.py`](explosiones.py) | Reproduce la animación de explosión a partir de una secuencia de imágenes. |
| [`constantes.py`](constantes.py) | Define el tamaño de la ventana, el límite de FPS y la ruta de los recursos. |
| [`assets_1/`](assets_1) | Contiene los gráficos en `images/` y la música y los efectos en `sounds/`. |
| [`requirements.txt`](requirements.txt) | Registra la versión de Pygame CE que instala `pip`. |
