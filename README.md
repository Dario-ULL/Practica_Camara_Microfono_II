# Interfaces Multimodales: Cámara y Micrófono en Unity3D

## Estructura del Proyecto

El proyecto consta de dos escenas principales ubicadas en la carpeta `Assets/Scenes/`:

1. **Escena de los Guerreros (Punto 1):**
   * Escena interactiva con desplazamiento del personaje (`Guerrero`) mediante teclado y detección de colisiones frente a un objetivo (`Objetivo`).
   * Reproduce un `AudioClip` asignado a un componente `AudioSource` en el instante en que el guerrero alcanza el objetivo.
2. **Escena Cámara y Micrófono (`Escena_CamaraMicro` - Puntos 2 al 5):**
   * Entorno abierto compuesto por una pantalla central (`Pantalla`) y un sistema de altavoces (`Altavoz`).
   * Permite capturar audio en tiempo real desde el micrófono y reproducirlo por los altavoces, así como proyectar vídeo en directo desde una webcam y almacenar capturas de pantalla en formato `.png`.

---

## Controles y Funcionamiento

### Escena 1: Guerrero y Audio por Colisión
| Tecla / Acción | Descripción |
| :--- | :--- |
| **W, A, S, D** / **Flechas** | Desplaza al guerrero por el escenario. |
| **Colisión con `Objetivo`** | Activa el `AudioSource` y reproduce el clip de sonido asociado. |

### Escena 2: Micrófono y Cámara (`Escena_CamaraMicro`)
| Tecla | Componente | Acción |
| :---: | :--- | :--- |
| **R** | Micrófono (`Recorder.cs`) | Inicia la captura de audio con `Microphone.Start` y lo reproduce en tiempo real por el `AudioSource` de los altavoces. |
| **T** | Micrófono (`Recorder.cs`) | Detiene la reproducción del altavoz y finaliza la grabación con `Microphone.End`. |
| **S** | Cámara (`TV.cs`) | Asigna el `WebCamTexture` al `mainTexture` del material de la pantalla e inicia la transmisión de vídeo (`Play()`). |
| **P** | Cámara (`TV.cs`) | Detiene la captura de vídeo de la webcam (`Stop()`). |
| **X** | Cámara (`TV.cs`) | Captura el fotograma actual en un `Texture2D` y lo guarda como imagen `.png` en disco. |

---

## Scripts Principales (`Assets/Scripts/`)

* **`GuerreroController.cs`**: Controla el movimiento del jugador y gestiona los eventos `OnCollisionEnter` y `OnTriggerEnter` para disparar la reproducción del `AudioSource` al alcanzar el objetivo.
* **`Recorder.cs`**: Comprueba los micrófonos disponibles (`Microphone.devices`), gestiona el inicio y parada de la captura de audio a `44100 Hz` y vincula el buffer resultante al `AudioSource` de los altavoces.
* **`TV.cs`**: Detecta los dispositivos de vídeo (`WebCamTexture.devices`), imprime el nombre de la cámara activa por consola (`Debug.Log`), proyecta la imagen sobre el `Renderer` de la pantalla y exporta fotogramas numerados secuencialmente (`captura_1.png`, `captura_2.png`, etc.) dentro de la carpeta `Assets/Capturas/` evitando sobrescribir archivos existentes.

---

## Demostración de la Ejecución

A continuación se muestra el funcionamiento de las distintas partes de la práctica:

### 1. Escena de los Guerreros (Audio por Colisión)
<p align="center">
  <img src="Gif/guerrero.gif" alt="Demostración Situación 1" width="600">
</p>

### 2. Captura y Reproducción de Micrófono
<p align="center">
  <img src="Gif/audio.gif" alt="Demostración Micrófono" width="600">
</p>

### 3. Proyección de Cámara y Captura de Fotogramas
<p align="center">
  <img src="Gif/video.gif" alt="Demostración Cámara y Capturas" width="600">
</p>
