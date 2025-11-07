# **Patrón Hexagonal - Puertos y adaptadores**
## **★ ¿Qué es?**
Es un estilo de arquitectura de software que aísla la lógica de negocio del núcleo de la aplicación de la infraestructura externa (como bases de datos o interfaces de usuario). Se organiza en el centro del "hexágono" la lógica principal, conectándose con el exterior a través de puertos (interfaces de entrada/salida) y adaptadores (implementaciones específicas).
- `Creditos a: Gemini AI - Google`

<img width="681" height="503" alt="img/Patron_Hexagonal.png" src="https://github.com/DanielOliverosO/ArquitecturaWeb_DanielOliveros_SaraLeguizamon/blob/main/img/Patron_Hexagonal.png?raw=true"/>

---

# **Justificación (máx. 300 palabras)**

Escogimos la arquitectura hexagonal porque, aunque el proyecto parece relativamente básico en su funcionalidad, necesitábamos una estructura que garantizara escalabilidad, mantenibilidad y flexibilidad tecnológica a largo plazo. En un entorno real, la aplicación podría recibir un gran número de peticiones simultáneas, especialmente en procesos como la creación de reservas, pedidos o pagos, por lo que contar con una arquitectura bien organizada resulta fundamental para evitar problemas de acoplamiento y sobrecarga. Además, esta arquitectura nos facilita el mantenimiento del código, ya que permite modificar componentes como el método de pago o el sistema de persistencia sin afectar la lógica central del negocio. Su estructura modular y el uso de puertos y adaptadores permiten aislar las responsabilidades, de modo que si en el futuro quisiéramos cambiar la base de datos, el framework o integrar un nuevo servicio externo, podríamos hacerlo sin reescribir todo el sistema. También mejora significativamente el trabajo en equipo, ya que al tener un encarpetado bien definido es más fácil asignar tareas y que nuevos integrantes comprendan la organización del proyecto. Una vez que se entiende la estructura, encontrar y modificar elementos resulta mucho más intuitivo. Otro aspecto clave es la independencia del framework, lo que evita que el proyecto dependa de una tecnología específica y facilita su migración a herramientas más modernas en el futuro. Finalmente, la arquitectura hexagonal mejora la testabilidad del sistema, ya que permite probar los casos de uso de manera aislada sin depender directamente de la base de datos o de servicios externos, garantizando así una mejor calidad del software y una detección temprana de errores. En conjunto, esta arquitectura ofrece una base sólida, moderna y adaptable, ideal para proyectos que, aunque comienzan siendo pequeños, tienen el potencial de crecer y evolucionar de forma ordenada.

---

## **☆ Diagrama**
<img width="681" height="1603" alt="Diagrama.drawio.png" src="https://github.com/DanielOliverosO/ArquitecturaWeb_DanielOliveros_SaraLeguizamon/blob/main/img/Diagrama.drawio.png?raw=true" />

---

[Volver a Introducción](Introducción)  |  [Continuar a Vista de Estructura y Encarpetado](Estructura)