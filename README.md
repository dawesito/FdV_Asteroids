# Asteroids Game (Clon de Asteroids en Unity)

Este repositorio contiene un clon interactivo del clásico videojuego de arcade **Asteroids**, desarrollado en Unity para la asignatura de *Fundamentos de Videojuegos*. El proyecto incluye todo el código de scripting en C#, prefabs, sprites, efectos de sonido de estilo de 8 bits y fuentes personalizadas, además de una compilación ejecutable independiente para Windows.

---

## 🎮 Resumen del Juego / Game Overview

En **Asteroids Game**, controlas una nave espacial en un campo de asteroides bidimensional con físicas de inercia/fricción. El objetivo es destruir meteoritos para sumar puntos y avanzar a través de niveles de dificultad progresiva, evitando colisionar con los meteoritos para no perder.

### Características Clave / Key Features:
*   **Movimiento Inercial:** La nave espacial se desplaza usando empuje físico (fuerza de empuje (`thrustForce`) y rotación (`rotationSpeed`)), con un límite de aceleración máxima para un control preciso.
*   **Disparo y Munición:** Dispara proyectiles desde la parte frontal de la nave para destruir los meteoritos a distancia.
*   **Espacio Infinito (Wrap-around):** Tanto la nave como los meteoritos y las balas que salen de los límites de la pantalla aparecen en el extremo opuesto, simulando un plano infinito.
*   **Progresión por Niveles:** Cada vez que eliminas todos los meteoritos en pantalla, avanzas al siguiente nivel. El número de asteroides generados al inicio del nivel incrementa de forma dinámica según la fórmula `2 + (2 * nivel)`.
*   **División de Meteoritos (Splitting):** Los meteoritos grandes (tamaño `0.6`) se dividen en dos meteoritos más pequeños (tamaño `0.3`) al ser impactados por una bala.
*   **Puntuación Dinámica:** Cada meteorito destruido otorga puntos que se actualizan automáticamente en la interfaz de usuario (UI).
*   **Sistema de Pausa:** Posibilidad de pausar el juego en cualquier momento, lo cual detiene el tiempo de simulación física y reduce el volumen del sonido ambiental.

---

## 🕹️ Controles / Controls

| Acción | Tecla | Descripción |
|---|---|---|
| **Rotación** | Flechas Izquierda/Derecha / A/D | Gira la nave espacial en sentido horario o antihorario. |
| **Empuje (Thrust)** | Flecha Arriba / W | Aplica fuerza de aceleración en la dirección actual de la nave. |
| **Disparar** | Espacio (Space) | Dispara una bala desde el cañón frontal de la nave. |
| **Pausar** | Escape (Esc) | Pausa o reanuda el juego, mostrando el mensaje "PAUSE" y reduciendo el audio. |

---

## 🛠️ Arquitectura de Scripts / Script Architecture

Todos los scripts están escritos en C# y se encuentran en la carpeta `Scripts/`:

### 1. `Player.cs`
Controla el comportamiento y físicas de la nave del jugador.
*   **Movimiento:** Aplica fuerzas físicas (`Rigidbody.AddForce`) y rotación basándose en los ejes de entrada `"Thrust"` y `"Rotate"`. Limita la velocidad máxima usando `Vector3.ClampMagnitude`.
*   **Disparo:** Instancia el prefab de la bala en la posición del cañón de la nave con la dirección orientada hacia el frente (`transform.right`).
*   **Sistema de Pausa:** Captura la tecla Escape, manipula `Time.timeScale` (0 para pausar, 1 para reanudar) y activa/desactiva el texto de pausa (`resumeText`).
*   **Colisión:** Si colisiona con un objeto etiquetado como `"Enemy"`, reinicia la puntuación (`SCORE = 0`) y recarga la escena actual.

### 2. `Meteorite.cs`
Controla las físicas, el tamaño y la colisión de los asteroides.
*   **Inicialización:** Al spawnear, se le asigna un tamaño (escala) y una fuerza de impulso aleatoria que lo empuja en una dirección aleatoria a una velocidad inversamente proporcional a su tamaño.
*   **Colisión:** Al colisionar con una bala:
    *   Reduce el contador de meteoritos del `GameManager`.
    *   Incrementa y actualiza la puntuación del jugador en pantalla (cada meteorito equivale a `10 Puntos`).
    *   Destruye la bala y a sí mismo.
    *   **División (Splitting):** Si su tamaño es mayor a `0.5` (el asteroide inicial mide `0.6`), instancia dos meteoritos idénticos con la mitad de su escala (`0.3`).

### 3. `Bullet.cs`
Comportamiento de los proyectiles disparados por el jugador.
*   **Movimiento:** Se mueve de manera constante en una dirección objetivo (`targetVector`) según una velocidad predefinida (`speed`).
*   **Destrucción Temporal:** Destruye el proyectil automáticamente tras superar su tiempo máximo de vida (`maxLifeTime = 2f`) para evitar sobrecargar la memoria.

### 4. `GameManager.cs`
Gestiona el estado general del nivel y el ciclo de juego.
*   **Control del Nivel:** Monitorea la cantidad de meteoritos activos en la escena (`meteoriteCount`). Cuando llega a 0, incrementa el nivel del juego y actualiza el texto de nivel `"LVL: X"`.
*   **Generación de Asteroides:** Al subir de nivel, calcula la cantidad de meteoritos a instanciar e invoca `SpawnMeteor()`. Los meteoritos se generan aleatoriamente en una de las 4 esquinas/bordes de la pantalla.
*   **Efectos de Sonido:** Reproduce un sonido de transición de nivel al superar una ronda (a partir del nivel 2).

### 5. `Wrap.cs`
Implementa el comportamiento de "pantalla infinita" (Screen Wrap).
*   **Límites de Pantalla:** Calcula de forma dinámica los límites de la cámara ortográfica en base a la relación de aspecto de la pantalla (`Screen.width / Screen.height`).
*   **Reposicionamiento:** Comprueba la posición del objeto en cada frame (`Update`). Si el objeto sobrepasa los límites en el eje X o Y, lo teletransporta automáticamente al extremo opuesto.

### 6. `EnemySpawner.cs` (No utilizado)
Un script heredado que no se utiliza en la versión actual del juego. Iba a implementar un sistema de generación periódica de asteroides basado en el paso del tiempo, pero fue descartado en favor del sistema de rondas del `GameManager`.

---

## 📂 Estructura de Directorios / Directory Structure

La organización del proyecto de Unity consta de las siguientes carpetas de recursos:

*   **`Asteroids Game/`**: Contiene la compilación del ejecutable autónomo para Windows (`Asteroids 2nd Try - Loweri.exe`) junto con sus librerías e información de ejecución en `Asteroids 2nd Try - Loweri_Data/`.
*   **`Audio/`**: Archivos de efectos de sonido y música retro de 8 bits en formato `.mp3` (como música de inicio, música de fondo clásica, sonidos de explosiones, láseres de disparo y efectos de vida extra).
*   **`Font/`**: Contiene fuentes personalizadas tipográficas estilo pixel art de arcade (ej. `8-bit Arcade.ttf`).
*   **`Prefabs/`**: Contiene los prefabs reutilizables del juego listos para instanciarse en tiempo de ejecución:
    *   `Bullet.prefab` (Proyectil)
    *   `Meteor.prefab` (Meteorito)
*   **`Scenes/`**: Contiene la escena principal del juego, `SampleScene.unity`.
*   **`Scripts/`**: Todo el código fuente en C# que le da funcionalidad y comportamiento al juego (detallado en la sección anterior).
*   **`Sprites/`**: Sprites en formato `.png` / `.jpg` que representan los gráficos visuales de la nave (`Ship.png`), meteoritos (`Meteor.png`), proyectiles (`Bullet.png`) y el fondo estrellado de pantalla (`Space.jpg`).
*   **`TextMesh Pro/`**: Recursos, ejemplos y configuraciones instaladas del paquete de renderizado de texto enriquecido en alta definición de Unity.

---

## 🚀 Cómo Jugar / How to Run the Game

### Opción 1: Ejecutar el Juego Compilado (Standalone Windows)
1.  Dirígete a la carpeta `Asteroids Game/`.
2.  Ejecuta el archivo ejecutable **`Asteroids 2nd Try - Loweri.exe`**.
3.  ¡Disfruta del juego de manera inmediata!

### Opción 2: Abrir en Unity Editor
1.  Asegúrate de tener instalado **Unity Hub** y una versión compatible de **Unity Editor** (recomendable versión 2021 LTS o superior).
2.  Abre el proyecto seleccionando la carpeta raíz de este repositorio.
3.  En la ventana de *Project*, dirígete a `Scenes/` y abre **`SampleScene.unity`**.
4.  Presiona el botón **Play** en la parte superior central del editor para iniciar y probar el juego.

---

## ⚖️ Licencia / License

Este proyecto se distribuye bajo los términos de la licencia provista en el archivo `LICENSE` del repositorio.
