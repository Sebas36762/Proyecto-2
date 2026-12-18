# Silver Star

Proyecto de juego espacial hecho con Python y Tkinter. Incluye tres niveles de dificultad, música, efectos de sonido y movimiento fluido de la nave y las piedras.

## Requisitos

- Windows 10 u 11.
- Python 3 con Tkinter (incluido en el instalador oficial de Python para Windows).
- VLC de 64 bits para reproducir música y efectos de sonido. Si el paquete `python-vlc` no se puede importar, el juego busca la biblioteca nativa en `C:\Program Files\VideoLAN\VLC`.

Si `python-vlc` no está instalado, se puede instalar desde una terminal:

```powershell
python -m pip install python-vlc
```

## Ejecutar

Abre la carpeta del proyecto en Visual Studio Code. En la terminal integrada, desde la carpeta del proyecto, ejecuta:

```powershell
python ".\Invader Proyect.py"
```

También puedes ejecutar el mismo comando en PowerShell desde la carpeta del proyecto.

## Controles

- **Flechas** o **WASD**: mover la nave.
- Mantén dos teclas de dirección para moverte en diagonal.
- Escribe un nombre en la pantalla inicial y elige **Fácil**, **Intermedio** o **Difícil** para comenzar.

Los recursos de imagen están en `assests/` y la música y los efectos de sonido en `Música/`.

