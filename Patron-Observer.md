### Concepto y definiciones:

El patrón de diseño observador define una dependencia uno a muchos entre objetos de tal modo que cuando un objeto cambia de estado todos sus dependientes son notificados y actualizados automáticamente.

### ¿Qué problema resuelve?

* Este patrón debería utilizarse cuando necesitamos comunicar objetos en el sistema sin que estos se encuentren acoplados a un nivel de código o de mecanismo de comunicación.

![image](https://github.com/Aleajandro23/Consulta-Reactiva-2bim-/assets/115765047/acd535b4-d715-4c3f-8489-73aa7b984d43)


* La clase Subject es la interfaz que implementan todas las clases observadas. En esta interfaz contiene los métodos attach y detach que permiten agregar y eliminar observadores al observable. Además de un método denominado notify que tiene la responsabilidad de notificar a todos los observadores de que se ha producido un cambio en el objeto observado.

* La clase Observer es la interfaz que implementan todos los observadores concretos. En esta interfaz se define el método update que tendrá la lógica de negocio a ejecutar por cada observador cuando reciba la notificación de un cambio desde el Subject.

* La clase ConcreteSubject es la implementación concreta de la interfaz Subject. En esta interfaz se define el estado de la aplicación que en este ejemplo sería un atributo llamado subjectState. Por otro lado todos los observadores van a ser almacenados en un array llamado observers.

* La clase ConcreteObserver es la clase que modela a cada uno de los observadores concretos. En esta clase se implementa el método update de la interfaz Observer el cual es responsable de mantener su estado de manera consistente con los objetos Subjects a los que está observando.

### Estrategias de comunicación:

Existen dos estrategias de comunicación entre los Subjects (los observables) y los Observers (observadores) que son pull y push.

* **Pull:** 
El Subject envía la mínima información a los Observers y estos son responsables de realizar consultas para obtener mayor detalle. Este modelo se centra en que el Subject ignora a los Observers.


* **Push:** 
El Subject envía la mayor cantidad de información a los Observers independientemente si ellos la deseaban o no. En este modelo el Subject conoce en profundidad las necesidades de cada uno de sus Observers.


### Ventajas e inconvenientes:

* El código es mantenible porque se encuentra menos acoplado entre las clases observables y sus dependencias.

* Los observadores tienen código limpio puesto que se garantiza el principio open close ya que se pueden introducir nuevos observadores suscriptores sin necesidad de romper el código existente en el observable y viceversa.

* El código es más limpio aún puesto que se respeta el single responsibility principle ya que se traslada la responsabilidad de cada observador a su método update en lugar de tener esa lógica de negocio en el objeto observable.

* Además las relaciones entre los objetos se puede establecer en tiempo de ejecución en lugar de tener que hacerlo en tiempo de compilación.

* El principal inconveniente de este patrón es que se produce un aumento en la complejidad del código y aumenta el número de clases necesarias para resolver nuestro problema software.

### Ejemplos:

En el video que me base se presentan dos ejemplos de aplicación del patrón observador:

1. **Ejemplo 1:** Un número aleatorio que se va modificando.

2. **Ejemplo 2:** Una subasta en la que los subasteros son notificados cuando otro subastero puja por un producto.

### Conclusiones:

El patrón observador es un patrón de diseño que permite respetar el open close principle puesto que se pueden crear nuevos subjects y observers sin necesidad de romper el código existente. Además permite realizar la comunicación entre dos actores del sistema sin necesidad de que éstos se encuentren acoplados en el conocimiento uno del otro. Finalmente se supera la degradación de rendimiento que se produce en técnicas más elementales como son la espera activa y el polling.

En último lugar y lo más importante de este patrón no es la implementación concreta del mismo sino el que seáis capaces de reconocer el problema que este patrón puede solucionar y cuando se puede aplicar. La implementación concreta es lo de menos puesto que ésta variará dependiendo del lenguaje de programación utilizado.




### Bibliografía:

> DotTech-ES. (2022). ⚖️ Todo lo que necesitas saber sobre el patrón de diseño Observador [YouTube Video]. In YouTube. https://www.youtube.com/watch?v=ydTJsyBg-tY

‌