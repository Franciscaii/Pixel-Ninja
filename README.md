<h1 align="center">Pixel Ninja &nbsp;<img src="ninja_recortado.png" alt="" width="32" align="absmiddle"></h1>

<p align="center">
  Juego de plataformas 2D para PC.<br>
  Recorre cuatro niveles, esquiva trampas y recoge la copa final.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-2022.3.43f1-222222?logo=unity" alt="Unity 2022.3.43f1">
  <img src="https://img.shields.io/badge/Plataforma-PC-0078d6" alt="Plataforma PC">
</p>

---

## Video

[▶️Ver la demostración en YouTube](https://www.youtube.com/watch?v=KPqFYElM3qQ)

![Vista previa de Pixel Ninja](Captura%20de%20pantalla%202025-01-18%20154633.png)

---

## Descripción

| Género | Niveles | Estilo visual |
|---|---|---|
| Plataformas 2D | Cuatro etapas con distintas temáticas y obstáculos | Pixel art kawaii en tonos pastel |

## Características principales

| Área | Qué incluye |
|---|---|
| **Movimiento** | Corre en ambas direcciones y salta para esquivar obstáculos. |
| **Interacción** | Recoge frutas y trofeos. Empuja cajas para superar obstáculos. |
| **Enemigos** | Patrullan horizontalmente a pie o volando y miran en la dirección del movimiento. El contacto con un enemigo termina la partida. |
| **Trampas** | Púas, mazas giratorias, fuego y sierras. |
| **Victoria** | Recoge la copa del cuarto nivel para ganar. |

## Flujo del juego

```mermaid
flowchart LR
    Menu[Menú principal] -->|Ver instrucciones| Instrucciones[Instrucciones]
    Menu -->|Iniciar| Partida[Partida]
    Partida -->|Recoger la copa final| Victoria[You Win]
    Partida -->|Perder| Derrota[Game Over]
    Victoria -->|Reiniciar| Partida
    Derrota -->|Reiniciar| Partida
    Victoria -->|Salir| Fin
    Derrota -->|Salir| Fin
```

## Tecnologías

| Área | Tecnología |
|---|---|
| Motor | Unity **2022.3.43f1** |
| Herramientas 2D | Unity 2D Feature Set **2.0.1** |

## Instalación y uso

1. Instala **Unity 2022.3.43f1** desde Unity Hub.
2. Clona el repositorio con el comando de abajo o descarga y descomprime el ZIP desde GitHub.
3. En Unity Hub, selecciona **Add → Add project from disk** y abre la carpeta que contiene `Assets/`, `Packages/` y `ProjectSettings/`.
4. En Unity, abre [`SampleScene.unity`](Assets/Scenes/SampleScene.unity) y pulsa **Play**.
5. En el menú principal, abre **Instrucciones** para consultar los controles o inicia la partida.

```bash
git clone https://github.com/Franciscaii/GameUnity_PixelNinja.git
```

## Estructura del proyecto

| Carpeta o archivo | Contenido |
|---|---|
| [`Assets/`](Assets/) | Escenas y recursos del juego. |
| [`Assets/Scenes/SampleScene.unity`](Assets/Scenes/SampleScene.unity) | Escena habilitada en la configuración de compilación. |
| [`Packages/manifest.json`](Packages/manifest.json) | Dependencias del proyecto. |
| [`ProjectSettings/`](ProjectSettings/) | Configuración del proyecto y versión del editor. |
