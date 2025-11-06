# **Propósito**

Los trade-offs en arquitectura de software son las compensaciones o renuncias que se deben hacer al tomar decisiones de diseño. Implican elegir entre opciones que ofrecen beneficios en ciertos atributos de calidad, pero sacrifican otros, ya que es imposible optimizar todos los aspectos simultáneamente.
 
- `Créditos a: Profesor Jhon Sebastian Agudelo Sierra - Clase: Introducción a la Arquitectura Web `
---
## **★ Trade OFF - Proyecto**

- **Alta curva de aprendizaje:** Aunque tiene una alta curva de aprendizaje esto lo compensa con un código bien estructurado y organizado, donde hay buena mantenibilidad que permite tener una mayor escalabilidad.

- **Permite una buena Testabilidad:** Funcionalidades muy importantes como CrearReserva o PagoPsp, requieren una mayor cantidad de pruebas para verificar su correcto funcionamiento teniendo en cuenta que son los pilares para que el resto del sistema funcione sin ningún problema, y esta arquitectura nos permite testear estas reglas de negocio de manera aislada para garantizar que los fallos no se deban a problemas de conexión con la BBDD o servicios externos.

- **Protegemos la Lógica de Negocio:** Al aislar la lógica dentro del núcleo, garantizamos que las reglas del restaurante no se vean afectadas por cambios en la interfaz, la base de datos o cualquier tecnología externa.

- **Una buena mantenibilidad:** Gracias a los puertos, nos aseguramos de que si alguna dependencia del proyecto deja de funcionar, posteriormente  será más fácil y rápido cambiarla por otra. Esto nos permitirá un mayor manejo a la hora de adaptarse a las dificultades que se puedan presentar.

- **Una buena escalabilidad:** El tiempo de crear las interfaces y las implementaciones lo podemos justificar, ya que queremos que el proyecto sea duradero y requerirá varios cambios (nuevas pasarelas de pago, diferentes opciones de clientes, cambios en las reglas de reserva). Además de que el patrón elegido está diseñado para ser flexible a los cambios en la infrastructura por lo tanto no afecta al núcleo del programa.

---

[Volver a Flujo de una Petición Clave](Flujo)  |  [Volver a Home](Home)