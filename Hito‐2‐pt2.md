# Requerimientos
## Objetivos
Nuestros nuevos objetivos a realizar en este trabajo son los siguientes: 

4\. **Publicación y Distribución**
- **Publicación en la web**: Generar automáticamente una página web o sección del sitio web con el boletín.
- **Exportación en diferentes formatos**: Permitir la exportación del boletín en formatos como PDF, HTML, o correo electrónico.
- **Integración con redes sociales**: Facilitar la publicación del boletín en redes sociales (Facebook, Twitter, LinkedIn, etc.).
- **Envío por correo electrónico**: Incluir una funcionalidad para enviar el boletín a una lista de distribución de correos.
- **Historial de boletines**: Mantener un registro de boletines anteriores para consulta y reutilización.


5\. **Gestión de Usuarios** 
- **Roles y permisos**: Definir roles de usuario (administrador, editor, lector) con diferentes niveles de acceso.
- **Colaboración del equipo**: Permitir que varios usuarios trabajen en la creación de un boletín de forma colaborativa.
- **Historial de boletines**: Mantener un registro de boletines anteriores para consulta y reutilización.





## Criterio de éxito
Nuestro criterio de éxito es lograr satisfacer las Historias de Usuarios creadas por estos nuevos objetivos.

# Diagrama de Contexto
![image](https://github.com/user-attachments/assets/d51540a7-0799-45fa-91cb-bf62a44532e7)

# Modelo de Dominio
![image](https://github.com/user-attachments/assets/8b87b59a-1448-4b60-897e-088b0384fbba)

# Esfuerzo
Como guía para sistematizar los niveles de esfuerzo utilizamos la siguiente tabla:

![image](https://github.com/user-attachments/assets/d7984e8d-31db-4dea-8286-80e7b43aa029)

# Historias de Usuario

[HU004](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/5) : Consideramos un nivel de esfuerzo de 5, si bien la implementación de interfaces son simples, no es una tarea que se haga una sola vez, por lo que a medida que añadamos funcionalidades a la página tendremos que trabajar constantemente en interfaces.

[HU005](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/6) : Consideramos un nivel de esfuerzo de 8, de momento la subida de boletines contempla solo un archivo .pdf, por lo que tendríamos que cambiar a un formato que sea editable por lo que implica un mayor tiempo en desarrollo.

[HU006](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/7) : Consideramos un nivel de esfuerzo de 13, no hemos desarrollado funciones donde haya trabajo colaborativo en django, por lo que desconocemos que tan compatible es el framework ante funciones de ese tipo, por lo que consideramos un tiempo de un mes para poder informarnos e implementar la funcionalidad.

[HU007](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/8) : Consideramos un nivel de esfuerzo de 5 ya que antes de implementar el envío de un correo al usuario, debemos implementar la creación del usuario junto a la vinculación de un correo.
Esta historia de usuario se dividio en 3 para poder alcanzar a cumplir los objetivos y criterios de aceptación, primer paso suscribirse, 2do paso desuscribirse, 3er paso recibir los correos electronicos con los pdfs subidos.
- [SUBHU007-1](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/10) 
- [SUBHU007-2](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/11) 
- [SUBHU007-3](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/12)
PD: Mas adelante reharemos esta historia de usuario para adaptarla al uso de manejo de cuentas siendo esta HU vinculada fuertemente a la HU 8. Por ahora la desuscripción es manual por lo que aun no esta completado ese requisito.

### [HU008](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/9) : Consideramos un nivel de esfuerzo de 5 la tarea suena a utilizar una api, pero de momento no hemos investigado como hacerlo, por lo que estimamos unos pocos días para su implementación.