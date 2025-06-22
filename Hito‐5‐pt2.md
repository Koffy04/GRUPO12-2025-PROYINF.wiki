# Quality Issues
## 1
Este primer issue posee una severidad de **Bloqueo**, esta consiste en que se debe arreglar de manera inmediata.
El issue describe que dentro del archivo [settings.py](https://github.com/Koffy04/GRUPO12-2025-PROYINF/blob/main/PROYECTO/PROYECTO/settings.py) hay un autentificador de cliente secreto, es decir una llave que permite autentificar al usuario, esta está totalmente desprotegida, por lo que se recomienda eliminar o cambiarla.
![image](https://github.com/user-attachments/assets/29d8c9d6-290d-442a-84db-f12b72b3e39f)
![image](https://github.com/user-attachments/assets/02bab267-45e0-4f7b-aa6b-4f41d2bcfd7e)

Aquí el cambio, se utiliza este nuevo archivo local".env" para guardar las contraseñas y no subirlas al github, para que no se utilicen para malas practicas. 
![image](https://github.com/user-attachments/assets/d329ea84-3288-4e8d-bc13-0319d6aae77f)

## 2
El segundo issue posee la misma relevancia que el anterior.
Este issue describe que dentro del código test hay un error, el error es que se nombra un atributo por otro nombre, este caso "user" en vez de "User" para poder solucionarlo es seguir con la recomendación que nos da SonarQube.
![image](https://github.com/user-attachments/assets/a9cfebbf-1f62-40a0-9207-e465d8d3fde8)
![image](https://github.com/user-attachments/assets/f0a06c10-c41e-4c13-afab-9aeec9442da8)

Aquí la solución.
![image](https://github.com/user-attachments/assets/a7b534ba-1e50-4e07-80df-79391e6aa16e)

# Re-estimación de HU

Como guía para sistematizar los niveles de esfuerzo utilizamos la siguiente tabla:

![image](https://github.com/user-attachments/assets/d7984e8d-31db-4dea-8286-80e7b43aa029)

Cabe aclarar que nosotros tuvimos que rehacer las HU aproximadamente 3 veces cada una desde que realizamos la primera estimacion, asi que algunas cosas podrian estar con cambios mas grandes/chicos.

[HU004](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/5) : Creemos que el esfuerzo se mantiene en SP 5 debido a que no conocemos una implementación exacta de facebook, y el trabajo en este semestre también incluyo una api de facebook la cual no se logro implementar debido a problemas con términos, privacidad de los datos, considerando este trabajo tomaría varios días poder ejecutar esta HU.

[HU005](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/6) : Consideramos un nivel de esfuerzo de 8, de momento la subida de boletines contempla solo un archivo .pdf, por lo que tendríamos que cambiar a un formato que sea editable por lo que implica un mayor tiempo en desarrollo.

[HU006](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/7) : Consideramos un nivel de esfuerzo de 13, no hemos desarrollado funciones donde haya trabajo colaborativo en django, por lo que desconocemos que tan compatible es el framework ante funciones de ese tipo, por lo que consideramos un tiempo de un mes para poder informarnos e implementar la funcionalidad.

[HU007](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/8) : Consideramos un nivel de esfuerzo de 5 ya que antes de implementar el envío de un correo al usuario, debemos implementar la creación del usuario junto a la vinculación de un correo.
Esta historia de usuario se dividio en 3 para poder alcanzar a cumplir los objetivos y criterios de aceptación, primer paso suscribirse, 2do paso desuscribirse, 3er paso recibir los correos electronicos con los pdfs subidos.

### [HU008](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/9) : Consideramos un nivel de esfuerzo de 5 la tarea suena a utilizar una api, pero de momento no hemos investigado como hacerlo, por lo que estimamos unos pocos días para su implementación.