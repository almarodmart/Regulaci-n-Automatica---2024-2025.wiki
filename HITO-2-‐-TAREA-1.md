### TÓPICOS Y REFERENCIAS

1. ¿Cuáles son nuestras variables de estado? 

J  = 0.0072 (momento de inercia) 

b = 0.000389 (coeficiente de fricción viscosa) 

K = 0.627174115165 (Constante de torque) 

R = 5.2 (Resistencia eléctrica) 

L = 0.009981 (Inductancia eléctrica) 


2. ¿Cómo se han determinado esos valores? 

Los valores se toman en función de las propiedades físicas del motor, dicho de otra manera, vienen determinados por las especificaciones técnicas del motor. 

3. ¿Por qué toman esos valores? 

Momento de inercia: El momento de inercia depende de la masa del rotor y su distribución respecto al eje de rotación. Un valor tan pequeño indica que la masa es pequeña y está cerca del eje.  

Coeficiente de fricción viscosa: Significa que el motor tiene muy poca resistencia friccional interna, es decir, la fricción interna del motor cuando el rotor está en movimiento es baja.  

Constante de torque: El motor necesita generar una cantidad significativa de torque por cada unidad de corriente. Es típico en tareas de control de posición como la nuestra. 

Resistencia eléctrica: Es el valor de la resistencia que se necesita para que la corriente que pasa a través del motor no lo sobrecaliente. 

Inductancia eléctrica : Es el valor necesario para que si hay un cambio brusco de voltaje se limite la velocidad de respuesta del motor. 

4. ¿Cómo afectan al sistema? 

Momento de inercia: Un valor bajo de J indica que el motor puede acelerar y decelerar rápidamente. 

Coeficiente de fricción viscosa: Un número bajo permite que el rotor cambie de velocidad con poco esfuerzo. Tener un número pequeño nos permite tener una velocidad constante a poca velocidad.  

Constante de torque: Un valor alto significa que el motor puede generar más torque con menos corriente, por tanto, lo hace más eficiente. 

Resistencia eléctrica: Limita el torque del motor y protege al motor de sobrecalentamiento. 

Inductancia eléctrica: Para suavizar la respuesta ante un cambio brusco del voltaje. 

5. ¿Cuál es el diseño completo del programa en Simulink? 

![image](https://github.com/user-attachments/assets/97462978-56ee-47b9-bb7a-e5e535122347)



6. ¿En qué bloque he de introducir las variables? 

En el bloque State Space. 

![image](https://github.com/user-attachments/assets/c8f2507d-bcec-4fa9-9392-47086fed63e8)

7. ¿Como quedaría mi modelo teórico con variables? 

![image](https://github.com/user-attachments/assets/a64dd53f-71ea-4fd0-81b9-bc10b7940394)

8. ¿Cómo se relaciona teóricamente nuestras variables con el bloque State-Space? 

Introducimos las ecuaciones tal cual las obtenemos, no se escriben constantes aquí, porque es más fácil equivocarse, luego le asignaremos un valor. 

![image](https://github.com/user-attachments/assets/c4827f4e-9489-413d-b032-00e5c2036cd5)

9. ¿Cómo introduzco constantes en Simulink?

* Click derecho en la pantalla. 

* Clik en Model Properties. 

* Click en la ventana callbacks. 

* Click en InitFcn. 

* En esta ventana introduce tus constantes. 

![image](https://github.com/user-attachments/assets/81f80b36-c253-4634-9676-63361d6808d6)

_sale un asterisco porque no lo había guardado_

10. ¿Cómo sé si no me he equivocado introduciendo las variables teóricas en mi diseño de Simulink? 

Compruebo que los valores para la matriz que me da el bloque de State-Space en Simulink, son los mismos que el modelo teórico calculado. 


![image](https://github.com/user-attachments/assets/0617db45-414b-466b-a873-4111b22e2723)

![image](https://github.com/user-attachments/assets/4e4331cc-d74d-43cb-9f71-94ec0079993a)

Se ha comprobado que este bien.

### BIBLIOGRAFÍA

[Math works explicación StateSpace - Simulink](https://es.mathworks.com/help/simulink/slref/statespace.html)
[Universidad de Michigan Ecuaciones de estado - Simulink](https://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=SystemModeling#2)
[Modelado motor -  explicación variables ](https://ctms.engin.umich.edu/CTMS/index.php?example=MotorPosition&section=SimulinkControl)