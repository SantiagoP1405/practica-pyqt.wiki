# Diseño de la solución:
Para la creación de la interfaz gráfica: Se utilizó Qt Designer para crear la estructura básica con:

* 3 campos de entrada (nombre de archivo, texto, número de líneas a imprimir)
* Botón "Analizar" (para ejecutar la creación del archivo con texto y para mostrar resultados)
* 2 áreas de resultados (vocales/consonantes)
* Los layouts se organizaron vertical y horizontalmente para mantener responsividad amigable

# Flujo de procesamiento:
<img src="https://github.com/user-attachments/assets/f91e8432-42a4-49bb-a473-1603dba3b675" width="500px" />

### Entradas:
* Nombre de archivo (texto plano).
* Contenido a escribir.
* Número de líneas (entero positivo).

### Salidas:
* Archivo .txt generado en el directorio actual con el contenido del texto y lineas de repetición del mismo.
* Conteo numérico de vocales y consonantes.
* Mensajes de error en casos excepcionales.

# Condiciones de operación:
* Python 3.9.2 con PyQt5 instalado
* PyQt tools instalado
* Sistemas compatibles: Windows/Linux/Raspberry Pi OS
* Ejecución mediante terminal: python3 p1.py


