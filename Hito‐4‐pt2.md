# Concerns

### Primer Concern
`Se abordan el requisito:`
Se debe optar por un diseño responsive en el frontend, compatible con dispositivos móviles.
Se debe adaptar la pagina para distintas resoluciones .

### Tradeoff
- Mayor flexibilidad y adaptabilidad en múltiples dispositivos (portabilidad).
- Aumenta la complejidad del desarrollo de la pagina web, ya que se debe implementar las diferentes resoluciones.

### Riesgo
 Requiere testing en múltiples plataformas y navegadores para evitar errores de visualización o funcionalidad.


---


### Segundo Concern
`Se abordan los requisitos:`
- Se diseñó el sistema de manera modular, permitiendo revertir componentes individuales si ocurre una falla.
- Se documentan los cambios relevantes en cada HU y versión del sistema dentro de la wiki de github.
- Se mantuvo compatibilidad con los archivos generados por versiones anteriores del sistema de boletines.

### Tradeoff
- Mayor mantenibilidad, facilidad para actualizar partes del sistema sin afectarla en su totalidad.
- Aumenta el esfuerzo inicial.

### Riesgo
Sin pruebas adecuadas de versiones previas, es difícil garantizar plena compatibilidad hacia atrás.

---

### Tercer Concern
`Se abordan los requisitos:`
- Se debera optimizar las consultas a base de datos y generación de archivos.
- Se debera reducir llamadas innecesarias al servidor y se usa carga diferida para algunas vistas.

### Tradeoff
- Mejor rendimiento en consultas complejas y mayor escalabilidad con los datos.
- Consultas optimizadas implica código más complejo. El testeo seria con big datas, por lo que es complejo simularlo
### Riesgo
A medida que crece el número de usuarios o el tamaño de los boletines, la latencia puede aumentar si no se escalan los recursos adecuadamente.
