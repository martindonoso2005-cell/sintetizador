# Síntesis y Control Sonoro en Max/MSP
**Asignatura:** Taller de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Estudiante:** Martín Donoso  
**Profesor:** Jorge Forero  
**Portafolio Web:** [Ver Proyecto Desplegado](https://martindonoso2005-cell.github.io/sintetizador/)  

---

## Objetivos
- Construir un instrumento en **Max/MSP** que reúna varias técnicas de síntesis: tonal, FM, AM, percusión por ruido y samples.
- Diseñar una interfaz gráfica clara en **Presentation Mode** con bangs, sliders, toggles y visualizadores.
- Controlar el instrumento en tiempo real desde el teclado del computador.

## Público y contexto de uso
Estudiantes y personas que se inician en la síntesis de sonido y quieren **ver y escuchar** al mismo tiempo cómo cambia una onda al mover un control. Se usa en un computador con Max/MSP, con audífonos o parlantes, en clase o en una demostración.

## Tecnologías e instalación
- **Max/MSP 9** (Cycling '74). El parche se abrió y probó en la versión 9.1.5.
- Objetos principales: `cycle~`, `mtof`, `line~`, `*~`, `noise~`, `biquad~`, `filtergraph~`, `sfplay~`, `scope~`, `spectroscope~`.

**Para ejecutarlo:**
1. Instala [Max](https://cycling74.com/downloads) (la versión de prueba basta para abrir y tocar el parche).
2. Descarga este repositorio y abre `mi primer sintetizador.maxpat`.
3. Pasa a **Presentation Mode** (Cmd/Ctrl + Alt + E), enciende el `toggle` del motor que quieras escuchar y activa el audio de Max (menú *Options → Audio Status* o el ícono de altavoz).

---

## 1. Descripción Técnica del Sistema
Instrumento multimodal de generación y procesamiento de señal de audio en tiempo real programado en el entorno visual **Max/MSP** (Cycling '74). El parche integra cuatro motores sonoros independientes gobernados desde una interfaz gráfica unificada en *Presentation Mode*:

1. **Piano Tonal:** Generador senoidal (`cycle~`) con conversión de notas MIDI a frecuencia (`mtof`) y envolventes de amplitud dinámica (`line~`).
2. **Síntesis FM (Frecuencia Modulada):** Modulación de fase/frecuencia entre oscilador portador y modulador con escalamiento continuo del índice de modulación.
3. **Síntesis AM (Amplitud Modulada):** Modulación de amplitud mediante multiplicación de señales portadora y moduladora en el dominio analógico digital (`*~`).
4. **Módulo Percusivo (Batería por Ruido):** Síntesis de transientes percusivas mediante generador de ruido blanco (`noise~`), filtros pasabanda interactivos (`filtergraph~` / `biquad~`) y envolventes rápidas de decaimiento.
5. **Reproductor de Muestras:** Módulo de audio grabado (`sfplay~`) con control de volumen por potenciómetro rotatorio (`live.dial`).

---

## 2. Mapa de Controles (Presentation Mode)

La interfaz gráfica en modo presentación distribuye los controles requeridos por la pauta:

| Tipo de Control | Objeto Max | Función en el Parche |
| :--- | :--- | :--- |
| **Bangs / Disparadores** | `button` / `live.button` | • 9 pulsadores visuales asignados a la escala del piano.<br>• 2 disparadores dedicados a golpes percusivos (bombo/caja por ruido filtrado). |
| **Sliders / Faders** | `slider` (con objetos `scale`) | • Control de frecuencia de transportadora y moduladora en FM.<br>• Control del índice de modulación FM.<br>• Ajuste de frecuencias fundamentales en AM. |
| **Toggles / Switches** | `toggle` | • Activación individual del flujo de salida (`dac~`) para cada motor.<br>• Encendido/paro del reproductor de muestras (`sfplay~`). |
| **Visualizadores UI** | `scope~` / `spectroscope~` | • Monitoreo de forma de onda senoidal en tiempo real.<br>• Análisis de respuesta espectral y curvas de ecualización (`filtergraph~`). |

---

## 3. Guía de Interacción y Uso
* **Piano Melódico:** Presionar las teclas del teclado físico **`A`**, **`S`**, **`D`**, **`F`**, **`G`**, **`H`**, **`J`**, **`K`**, **`L`** (detectadas por el objeto `key` en códigos ASCII `97` a `108`), correspondientes a las notas MIDI `60` a `72`.
* **Módulos FM / AM:** Deslizar los faders verticales para alterar la textura tímbrica (armónicos laterales) y encender el switch `toggle` para escuchar la salida.
* **Sección de Batería:** Activar los botones percusivos para disparar ráfagas de ruido con envolvente de 100 ms y manipular los filtros bicuadráticos para cambiar el timbre percusivo.

---

## 4. Registro y Demostración en Video
> Demostración en tiempo real de la respuesta acústica y manipulación de controles en Modo Presentación:

* **Enlace a Demostración:** [Ver video en YouTube / Portafolio Web](https://martindonoso2005-cell.github.io/sintetizador/)

---

## Proceso e iteraciones
El sintetizador final une tres parches que se hicieron antes por separado. Están en la carpeta [`proceso/`](proceso/) y se pueden abrir en Max:

| Versión | Archivo | Qué se probó |
|---|---|---|
| 1 | [`proceso/1_piano_arcade.maxpat`](proceso/1_piano_arcade.maxpat) | Piano con `key` → `mtof` → `cycle~` y envolvente con `line~` |
| 2 | [`proceso/2_bateria_arcade.maxpat`](proceso/2_bateria_arcade.maxpat) | Percusión con `noise~`, filtros y envolventes cortas |
| 3 | [`proceso/3_sintesis_AM_y_FM.maxpat`](proceso/3_sintesis_AM_y_FM.maxpat) | Síntesis AM y FM con sliders y visualizadores |
| Final | `mi primer sintetizador.maxpat` | Los tres motores y el reproductor de samples en una sola interfaz de presentación |

Al unirlos, cada motor quedó con su propio `toggle` hacia la salida (`dac~`), para poder escucharlos por separado o juntos.

![Página del proyecto con el video de demostración](docs/pagina.jpg)

**Video de demostración:** [YouTube](https://www.youtube.com/watch?v=BHEd7KBmc1w) (también integrado en la [página del proyecto](https://martindonoso2005-cell.github.io/sintetizador/)).

---

## 5. Estructura del Repositorio
```text
├── index.html                     # Despliegue web con ficha técnica y video embebido
├── mi primer sintetizador.maxpat  # Código fuente del parche de Max/MSP (v9.1.5)
├── proceso/                       # Parches anteriores: piano, batería y síntesis AM/FM
├── docs/                          # Captura de la página del proyecto
└── README.md                      # Documentación técnica y guía de interacción
```
