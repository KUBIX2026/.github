<div align="center">

![KUBIX](Imagenes/02-logo.svg)

# KUBIX
### Tus juegos de siempre, con un nuevo reto!

**Juega · Comparte · Disfruta**

</div>

---

## ¿Qué es KUBIX?

KUBIX es la nueva consola de videojuegos retro y multijugador, pensada para **compartir y retarse**. Su diseño en forma de cubo pone una pantalla en cada una de sus cuatro caras laterales, para que cada lado sea una estación de juego donde todos puedan divertirsde alrededor del mismo equipo, ya sea compartiendo o poniendo a prueba sus habilidades.

Podras disfrutar de los clásicos de siempre, pero esta vez juegalos en compañía: contra un amigo en la misma pantalla o entre otras pantallas conectadas.

![Disfruta de KUBIX](Imagenes/01-consola.svg)

> **4 lados. hasta 8 jugadores. Diferentes juegos. Un espacio, ua sola consola.**

---

## Juega a full color en un espacio compacto

Cada estación tiene una pantalla a color de **64 × 64 píxeles**, con la estética clasica de píxel de los arcades clásicos. En total son **4 pantallas** independientes, Inicia las pantallas y los juegos que quieras, en el momento que qieras.

![Pantallas de KUBIX](Imagenes/04-pantallas-auxiliares.svg)

---

## Experimenta el juego de la manera que quieras

KUBIX es compatible con distintos tipos de periféricos. 

Cada estación incluye:

- **2 conectores tipo NES**, para mandos NES.
- **2 conectores PS/2**, para teclado y mouse.

Así cada jugador elige cómo jugar a su maximo nivel.

![Controles compatibles](Imagenes/03-conectividad.svg)

---

## Juegos que podras revivir

| Juego | Descripción |
|---|---|
| **Galaga** | El clásico shooter espacial. |
| **Pong** | El duelo de paletas de toda la vida. |
| **Snake** | Crece sin chocar contigo mismo. |
| **Rally** | Esquiva el tráfico y llega lo más lejos posible. |
| **Batalla naval** | Pensado para interconexión entre pantallas. |

*Y muchos más en camino...*

![Juegos de KUBIX](Imagenes/06-juegos.png)

<!-- Debemos agregar una captura por juego y confirmar cuáles quedan en modo multijugador -->

---

## Juega a tu manera

Un cubo, cuatro estciones, infinitas posibilidades:

- **Juega solo:** disfruta tus juegos favoritos en cualquier pantalla.
- **Dos en una pantalla:** comparte la emoción con un amigo en el mismo lado del cubo.
- **Entre pantallas:** conecta las 4 pantallas y vive la experiencia multijugador en un mismo juego.

![Modos de juego](Imagenes/05-modos.svg)

---

## Especificaciones

| | |
|---|---|
| **Pantallas** | 4 pantallas a color, 64 × 64 px (una por cara lateral) |
| **Plataforma** | Placas FPGA |
| **Controles** | Mando NES, teclado y mouse |
| **Conectores por cara** | 2 × NES, 2 × PS/2 |
| **Audio** | Parlante integrado con rejilla en cada cara |
| **Encendido** | Botón general de la fuente (parte superior) y botón individual por pantalla |
| **Ventilación** | Rejilla en la parte superior |
| **Base** | Soportes de apoyo estables |
| **Chasis** | Impresión 3D |

---

# Desarrollo conceptual y técnico del producto

## Desarrollo de Consola de Videojuegos - Electrónica Digital I


[![UNal](https://img.shields.io/badge/Universidad-Nacional%20de%20Colombia-003366.svg)](https://unal.edu.co)
[![Curso](https://img.shields.io/badge/Curso-Electr%C3%B3nica%20Digital%20I-green.svg)](https://github.com/cicamargoba/digital_UN/tree/main/2026_1)
[![HDL](https://img.shields.io/badge/Language-Verilog%20%7C%20C-blue.svg)](#módulos-del-sistema-y-mapa-de-memoria)



Repositorio principal de la organización enfocado en el diseño, arquitectura RTL y desarrollo de periféricos para la consola de juegos retro sobre FPGA.



<details open>
<summary><b>Tabla de Contenidos</b></summary>

* [Modelo Físico](#modelo-físico)
* [Especificaciones del Proyecto](#especificaciones-del-proyecto)
* [Diagramas de Flujo](#diagramas-de-flujo)

</details>



## Modelo Físico


![Un primer vistazo](Render/Concepto-02.jpeg)

La consola KUBIX estará compuesta por los elementos electrónicos y estructurales necesarios para su funcionamiento. En su interior contará con las entradas y conexiones previamente definidas, una fuente de alimentación encargada de suministrar energía al sistema y las pantallas que conformarán la interfaz visual de la consola. La estructura exterior estará fabricada mediante una combinación de piezas de acrílico y componentes elaborados mediante impresión 3D en filamento, buscando proporcionar resistencia, estabilidad y una apariencia adecuada al diseño. Finalmente, las diferentes partes de la estructura serán ensambladas y aseguradas mediante pines y tornillos, permitiendo mantener un montaje firme y, al mismo tiempo, facilitar el acceso a los componentes internos cuando sea necesario.



## Documentacion y bocetacion propuesta

| Descripción | Repositorio |
|---|---|
| Propuesta abierta del modelo 3D conceptual de nuestra consola retro (prisma rectangular). El diseño ilustra la distribución de sus 4 caras: puertos PS2/NES y doble pantalla (panel 64x64 de 192mm para el juego y matriz LED 8x32 para el HUD/vida). Revisen el archivo 3D adjunto para debatir el diseño y llegar a un acuerdo. | https://github.com/KUBIX2026/Propuesta_Modelo_3D |

-[Visual fisica por secciones de KUBIX](BocetoKUBIX/Armado%20de%20consola.pdf)
-[Tapa exterior](BocetoKUBIX/Tapa%20Exterior.pdf)
-[Tapa inferior](BocetoKUBIX/Tapa%20Inferior.pdf)
-[Soportes y contornos](BocetoKUBIX/Soportes%20y%20laina%20de%20pantalla.pdf)
-[Perspectiva 1](BocetoKUBIX/Completo1.idw) 
-[Perspectiva 2](BocetoKUBIX/Completo1.ipt) 


## Especificaciones del Proyecto

El proyecto consiste en el desarrollo de una consola de juegos retro construida de forma colaborativa sobre una arquitectura SoC en FPGA. El sistema utiliza un procesador RISC-V de 32 bits (RV32I / femtorv32) ejecutado como caja negra, el cual corre la lógica principal del juego programada en C y controla cada uno de los periféricos en hardware mediante un bus de direcciones y registros mapeados en memoria. Para la salida visual, la consola implementa una arquitectura distribuida de 4 pantallas independientes, donde cada una dispone de su propia FPGA dedicada para el procesamiento y renderizado gráfico.

La interacción con el usuario soporta múltiples controles de entrada, incluyendo mandos tradicionales de NES (`nes_controller.v`), así como teclado PS2 (`ps2_keyboard.v`) y ratón PS2 (`ps2_mouse`). La ejecución y almacenamiento de software se apoya en la memoria interna BRAM para el arranque y firma del sistema, junto con una memoria SPI Flash (`spi_flash_ctrl`) dedicada a guardar los juegos y otra memoria SPI RAM (`spiram_ctrl.v`) para la ejecución de procesos. Adicionalmente, el sistema incluye comunicación en red  usando protocolo SIO (`MultijugadorRed`) para conectar consolas y jugar en pareja, salida de audio digital I2S (`I2S_tx.v`), control de pantalla (`Display-Driver`) y una matriz LED (`MAX7219-`) para visualización de puntajes e indicadores.




## Diagramas de Flujo

### 1. Diagrama Central
Flujo de control general y secuencia de funcionamiento del sistema.


<img width="977" height="1540" alt="Diagrama General" src="https://github.com/user-attachments/assets/9d475914-0791-44c3-b860-29aed294aa67" />



---
<img width="100%" alt="Diagrama Desglose" src="https://raw.githubusercontent.com/KUBIX2026/.github/bbd6a3b3baf673801c9e59088d4859eb5d32a51a/profile/Imagenes/Diagrama%20de%20Flujo-desglose%20de%20tareas%20del%20diagrama%20principal.png" />

<!-- Agregar: Diagrama de flujo general del proyecto, diagramas especificos de caseccion por asignacion de grupo, diagramas de bloques y de mas que consideremos   -->
---
<p align="center">
<img width="977" height="1540" alt="Diagrama de Bloques general" src="https://github.com/KUBIX2026/.github/blob/main/profile/Diagramas/Diagrama%20de%20bloques%20general.svg" />
</p>

<p align="center">
<img width="50%" alt="Diagrama de Bloques Desglose" src="https://raw.githubusercontent.com/KUBIX2026/.github/bbd6a3b3baf673801c9e59088d4859eb5d32a51a/profile/Imagenes/Diagrama%20de%20bloques%201.png" />
</p>


---
## Equipos y abreviaturas

Proyecto de **Electrónica Digital 1**, Ingeniería Eléctrica, Universidad Nacional de Colombia.

| Integrante | Descripción | Grupo | Repositorio |
|---|---|---|---|
| Elkin Giovany Romero Romero <br> Yamid Esteban Mavisoy Tandioy| UART | B | https://github.com/KUBIX2026/UART.git |
| Daniel Eduardo Ballén Baena <br> Andrés Felipe Hortúa Ñustes | SPI_RAM | C | https://github.com/KUBIX2026/SPI_RAM.git | 
| Jhon Dairon Canizalez Arias <br> Edwin Franco Sanchez <br> Carlos Alfonso Mahecha Gonzalez| SPI_FLASH_CTRL | D |https://github.com/KUBIX2026/spi_flash_ctrl.git |
| Iván Felipe Maluche Suarez <br> Kevin Javier Gonzalez Luna <br> Santiago Guillen Fandiño| PS2_Keyboard | E | https://github.com/KUBIX2026/PS2_keyboard.git |
| Daniel Gustavo Arango Yela <br> Juan Sebastián Rincon Aguilera <br> David Fernando Fuquene Alvarez| PS2_MOUSE | F | https://github.com/KUBIX2026/ps2_mouse.git |
| Juana Valentina Saavedra Ramirez <br> Manuel Alejandro Velasco Marinez| NES_CONTROLER | G | https://github.com/KUBIX2026/nes_controller.git|
| Juan Felipe Prado Gordillo <br> Gabriel Camilo Roa Berrio <br> Elkin Arley Herrera Herrera <br> Samuel Mauricio Zambrano Rodriguez| I2C_MASTER | H | https://github.com/KUBIX2026/I2C_Master.git |
| José Miguel Ramirez Rubiano <br> Gabriela Gordillo Camacho <br> Miguel Angel Pinto | I2S_TX | I | https://github.com/KUBIX2026/I2S_tx.v.git |
| Felipe Diaz Gordillo <br> William Alexander Bohorquez| DISPLAY_DRIVER | J | https://github.com/KUBIX2026/Display-Driver.git |
| Juan Camilo Guevara Hernandez <br> Freiman Santiago Cepeda Sanchez <br> Juan Camilo Rivera <br> Marlon Samir Carrillo García | SOFTWARE_JUEGOS | K | https://github.com/KUBIX2026/software_juegos.git <br> https://github.com/KUBIX2026/softwareSimulationOnRH.git|
| Isaias Gallardo <br> Julián Gómez <br> Dania Pérez <br> Cristian Rojas | MULTIJUGADOR_RED | L | https://github.com/KUBIX2026/MultijugadorRed.git |
| David Hoyos <br> Gabriel Leguizamón <br> María José Corredor <br> Jose Luis Gomez Sierra| AUXILIAR_MAX7219 | M | https://github.com/KUBIX2026/MAX7219-.git |
| Todos | Implementación | x |https://github.com/KUBIX2026/KUBIX.git|
| Todos | MODEL_3D | x | https://github.com/KUBIX2026/Propuesta_Modelo_3D.git |

