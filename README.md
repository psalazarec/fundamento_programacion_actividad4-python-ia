
# fundamento_programacion_actividad4-python-ia
Entrega final de asignatura de Fundamentos de programación IA

## Se escogió implementar un chat multiturno

Se detalla el script a partir del cual se construyó la solución

Crear un notebook de nombre Actividad4 para collab para crear un chatbot multiturno

Memoria: recuerda lo dicho en la conversación
Al menos 1 herramienta integrada (búsqueda web y cálculo )
Un chatbot que no solo responda preguntas, sino que pueda hacer cosas: buscar información actualizada, calcular, consultar datos en tiempo real. Es la opción más avanzada, pero también la más impresionante.


Crea un agente con LangChain y Gemini que tenga memoria de conversación y herramientas de búsqueda web (DuckDuckGo) y calculadora. 
Despliégalo con Gradio ChatInterface.
Usa gr.Interface para una demo simple la cual contiene tres botones:
"Conversación" para el chat de conversación
"Búsqueda" para buscar información actualizada
"Cálculo" para realizar cálculos
Cada botón despliega una pestaña con el mismo nombre del botón
La funcionalidad para cada botón es:
"Conversación" Un input para que el usuario ingrese la conversación y un botón "Submit" para aceptar el texto del usuario y un output para devolver la respuesta. En un segundo output se desplegarán las preguntas del usuario y las respuestas, en este output si las respuestas tienen una longitud mayor a 100 caracteres se truncará su longitud a 100 caracteres mas el texto " ..."
"Búsqueda" Un input para que el usuario ingrese que desea buscar y un botón "Submit" para aceptar el texto del usuario y un output para devolver la respuesta. En un segundo output se desplegarán las preguntas del usuario y las respuestas, en este output si las respuestas tienen una longitud mayor a 100 caracteres se truncará su longitud a 100 caracteres mas el texto " ..."
"Cálculo" Un input para ingresar el cálculo y un botón "Submit" para aceptar el texto del usuario y un output para devolver la respuesta. En un segundo output se desplegarán las preguntas del usuario y las respuestas

La instalación de librerías deben ser compatibles con Python 3.12
Usar la libreria LangGraph V2.0 , LangChain V1.0 y las librarias y funciones compatibles para esas versiones


## IA de apoyo

Para solución final e escogió la IA presente en Visual Studio Code
  
## Estructura de la solución

1. Instalación de Librerías
2. Importaciones
3. Configuración de API y Herramientas
4. Configuración del Modelo LLM
5. Sistema de Memoria para Conversación
6. Agente con LangGraph V2.0
7. Funciones de Procesamiento
8. Interfaz Gradio con 3 Pestañas
9. Lanzamiento de la Aplicación

## Instrucciones de Uso
Conversación: Chatea normalmente. El agente recuerda toda la conversación.
Búsqueda: Ingresa un término para obtener información actualizada de la web.
Cálculo: Ingresa expresiones matemáticas (ej: 2**10, sqrt(25), sin(pi/2)).

## Características:
✅ Memoria multiturno: Recuerda conversaciones previas
✅ Búsqueda web: Información actualizada en tiempo real (DuckDuckGo)
✅ Calculadora: Ejecuta cálculos complejos en Python
✅ LangGraph 2.0: Grafo de ejecución flexible y poderoso
✅ LangChain 1.0: Framework maduro y estable
✅ Gemini: Modelo LLM más reciente de Google
✅ Gradio: Interfaz web profesional
✅ Python 3.12: Compatible con la versión más reciente
