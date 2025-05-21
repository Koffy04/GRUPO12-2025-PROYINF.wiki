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

El trabajo realizado fue el siguiente:
- general : Análisis modelo perfil; Se decidió eliminar el modelo perfil anteriormente creado, y se hizo base de datos desde cero; 4 horas.
- HU 6 : Modificar Base de Datos; Creación de modelos, tablas y sus correspondientes atributos; 2 horas.
- HU 6 : Creación de vistas registro y login; Creación de modelos, tablas y sus correspondientes atributos; 4 horas.
- HU 6 : Login con aplicaciones externas; Creación de forms, views y html para login y registro; 6 horas.
- HU 5 : Crear html especifico por cada boletin; Se añadió la forma de visualizar el boletin, y se implementó la previsualización sin descarga; 6 horas
- HU 5 : Exportación en múltiples formatos; Se implementó la descarga en formato pdf y .docs (word) de los boletines usando una ApiConvert; 4 horas
- general : Testeo; Se testearon las apis utilizadas con unittest; 4 horas.

Para mas detalle acceder [Registro de Trabajo](https://github.com/Koffy04/GRUPO12-2025-PROYINF/blob/main/RegistroTrabajo.xlsx)