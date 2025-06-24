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

Cabe aclarar que nosotros tuvimos que rehacer las HU aproximadamente 3 veces cada una desde que realizamos la primera estimación, así que algunas cosas podrían estar con cambios mas grandes/chicos.

[HU004](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/5) : Creemos que el esfuerzo se mantiene en 5 debido a que no conocemos una implementación exacta de facebook, y el trabajo en este semestre también incluyo una api de facebook la cual no se logro implementar debido a problemas con términos, privacidad de los datos, considerando este trabajo tomaría varios días poder ejecutar esta HU. La precisión es alta respecto a la HU anterior

[HU005](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/6) : Consideramos un nivel de esfuerzo de 2, ya que cuando lo logramos realizar nos tomo un par de horas realizarlo, en realidad fue desconocimiento el sobreestimar ya que lo logramos con efectividad. la precisión de esto es alta, la precisión de la anterior HU fue nula o muy baja.

[HU006](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/7) : Consideramos un nivel de esfuerzo de 5, ocurre lo mismo que en la HU numero 5, por mero desconocimiento del trabajo a realizar creíamos que nos tomaría mas tiempo del que debería para poder realizar esta HU y cuando lo realizamos nos tomo ese tiempo, así que esta precisión también es alta, en cambio la HU anterior sobreestimamos y la precisión fue muy baja.

[HU007](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/8) : Consideramos un nivel de esfuerzo de 3, respecto a la anterior HU esta precisión es mas alta, debido al trabajo realizado durante este semestre, la gran complejidad de poder realizar esta HU es el quitar y dar permisos a cosas que ya están integradas en la pagina, entonces eso nos podría tomar un día en realizar. 

[HU008](https://github.com/Koffy04/GRUPO12-2025-PROYINF/issues/9) : Consideramos un nivel de esfuerzo de 8, el problema de la HU no reside en los filtros, ya que es algo que tenemos implementado de este semestre, el problema reside en como dejamos la pagina después de implementar los filtros, adicionalmente realizar una buena búsqueda de análisis de datos y probablemente buscar alguna IA que pueda resumir nuestro trabajo tomaría mucho tiempo, si le dedicamos una semana entera es lograble esta HU, por lo que esta precisión es mas certera que la estimacion de la HU anterior.

# JMeter

## Testeo de Carga en Página Principal (Realizado)

Con este testeo buscamos ver si nuestra página resiste un tráfico de usuarios alto, ya que necesitamos saber si el cargar los boletines disponibles para cada usuario representa un problema para los tiempos de respuesta.
![](https://github.com/Koffy04/GRUPO12-2025-PROYINF/blob/main/Loadtest/Response%20Time%20Graph.png)

Para el test se probó con 1000 hebras durante 60 segundos, y los resultados se mantienen entre 70 y 90 milisegundos, lo cual es un tiempo bastante bueno, por lo que podemos decir que la página se mantiene estable contra el tráfico de usuarios.

## Testeo de Login Gmail

Acá nos interesa ver si AllAuth resiste en nuestro login muchas solicitudes simultaneas, para este test es necesario simular un Token `ya generado`, pues Google cuenta con una validación que previene el uso de hilos por parte de Jmeter (pues son considerados como bots).

## Testeo de Geolocalización

Una característica importante para la búsqueda de Boletines es la ubicación del lector, entonces con esta prueba buscamos verificar si el aumento en la cantidad de usuarios accediendo simultáneamente aumentará los tiempos de respuesta de cada solicitud.