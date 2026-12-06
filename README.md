# Generador de Texto Cervantino con Modelos de Trigramas

**Procesamiento del Habla** · Grado en Ingeniería Informática · ETSI · Universidad de Huelva
Autor: Álvaro Zarzuela Moncada

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarozcode/generador-cervantino-trigramas/blob/main/GeneradorCervantino.ipynb)

El punto de partida es la clase `ModeloBigramasDidactico` vista en clase. A partir de ella, el proyecto:

- entrena un **modelo de lenguaje de trigramas** con el texto completo de *Don Quijote de la Mancha* (Primera y Segunda Parte);
- aplica un **preprocesamiento robusto** con NLTK;
- genera texto de forma **interactiva** con *backoff*;
- controla la creatividad mediante **temperatura**.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| [`GeneradorCervantino.ipynb`](GeneradorCervantino.ipynb) | **Entregable principal.** Código, resultados y conclusiones en celdas Markdown. Se guarda con todas las salidas, así que se puede revisar sin ejecutarlo. |
| [`Informe_GeneradorCervantino.pdf`](Informe_GeneradorCervantino.pdf) | Informe de la práctica. |
| `data/` | Copia local del corpus (las dos partes del Quijote, descargadas del [gist de jsdario](https://gist.github.com/jsdario/)). Se usa si no hay conexión. |
| `requirements.txt` | Dependencias de Python. |

## Estructura del notebook

| Sección | Contenido |
|---|---|
| 0 | Preparación del entorno |
| 1 | Carga y preparación del corpus (descarga, limpieza, división en oraciones) |
| 2 | Normalizador y tokenizador mejorados (NLTK) y decisión sobre la puntuación |
| 3 | Clase `ModeloTrigramas`: MLE, Laplace, interpolación con 3 λ y perplejidad |
| 4 | Generación interactiva con `input()`, *backoff* y control de palabras desconocidas |
| 5 | Temperatura (softmax de log(p)/T) |
| 6 | Experimentos: temperatura (0,2 / 1,0 / 1,8), perplejidad de frases real, inventada y moderna, y evaluación con test |
| 7 | Conclusiones |

## Cómo ejecutarlo

### Opción 1: Google Colab (sin instalar nada)
Pulsa el botón **Abrir en Colab** de arriba y luego *Entorno de ejecución → Ejecutar todas*. El notebook descarga el corpus automáticamente.

### Opción 2: en local
Necesitas Python 3.10 o superior (se ha probado con Python 3.12).

```bash
git clone https://github.com/alvarozcode/generador-cervantino-trigramas.git
cd generador-cervantino-trigramas
pip install -r requirements.txt
jupyter notebook GeneradorCervantino.ipynb
```

Dentro de Jupyter: **Kernel → Restart Kernel and Run All Cells**. La ejecución completa tarda alrededor de 1 minuto.

> **Celdas interactivas:** las secciones 4.5 y 5.5 piden datos por teclado con `input()`: palabra de inicio, número de palabras y temperatura. Para que la ejecución continúe, responde `n` a *«¿Generar otro texto?»*. Si el notebook se ejecuta sin teclado (por ejemplo con `nbconvert`), se usan valores por defecto y no falla.

La primera ejecución descarga el recurso `punkt_tab` de NLTK (unos pocos MB). Los experimentos usan semillas fijas, así que al ejecutar todo se obtienen los mismos resultados que aparecen en el informe.

## Resultados principales

- **Perplejidad en frases no vistas** (test del 10 %):

  | Método | Perplejidad |
  |---|---|
  | MLE | ∞ |
  | Laplace, k = 1 | 8.696 |
  | Laplace, k = 0,001 | 1.365 |
  | **Interpolación, λ = (0,4, 0,4, 0,2)** | **152** |

- **Frase real, inventada y moderna** (con interpolación): 7,7, 45,9 y 3.116. Con Laplace las tres quedan entre 5.865 y 10.821, así que apenas las distingue.
- **Temperatura:** con T = 0,2 solo el ~25 % de los 4-gramas generados son nuevos (texto repetitivo); con T = 1,0 y T = 1,8, el ~50 %.
- El hilo conductor de todos los resultados es la **dispersión de datos**: el 83,5 % de los 294.450 trigramas distintos aparece una sola vez.
