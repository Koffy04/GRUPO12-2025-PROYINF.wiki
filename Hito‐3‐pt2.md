Se desarrollan las HU 5 y HU 6, avanzando a nivel de código. Se implementa el registro e inicio de sesión, incluyendo la integración con Google. Además, se crea una página individual para cada boletín, en la cual se muestran sus datos, una previsualización del archivo y opciones de exportación en distintos formatos.

Se eligieron dos endpoints (servicios API) que están activos y funcionan correctamente para la aplicación:

Allauth: Permite el inicio de sesión y registro mediante Google u otras aplicaciones externas.

  - Se probó un caso con una cuenta válida, verificando que el acceso se realiza correctamente.

  - Se probó un caso con una cuenta inválida o inexistente, confirmando que el sistema rechaza el acceso exitosamente.

     - aquí se encuentran los [casos de prueba](https://github.com/Koffy04/GRUPO12-2025-PROYINF/blob/main/PROYECTO/OPIA/tests_login.py)

ConvertAPI: Convierte archivos PDF en documentos Word.

  - Se probó un caso en que se entrega un archivo PDF válido, y la conversión a Word se realiza con éxito.

  - Se probó un caso en que el archivo PDF no es entregado correctamente o es inválido, verificando que no se logra realizar la conversión y se maneja el error adecuadamente.
     - aquí se encuentran los [casos de prueba](https://github.com/Koffy04/GRUPO12-2025-PROYINF/blob/main/PROYECTO/OPIA/tests.py)


La evidencia del correcto funcionamiento de los casos de prueba se agregan en [test](https://github.com/Koffy04/GRUPO12-2025-PROYINF/blob/main/imagenes/test.png)
[Registro de Trabajo](https://github.com/Koffy04/GRUPO12-2025-PROYINF/blob/main/RegistroTrabajo.xlsx)