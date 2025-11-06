# **Flujo de una petición clave**
## **★ Proceso**

1. El usuario envía una petición HTTP que es recibida por un controlador.
2. El controlador se encarga de interpretar la solicitud y delegarla al servicio correspondiente, el cual implementa un caso de uso definido en un puerto de entrada.
3. El servicio ejecuta la lógica de negocio necesaria y, si requiere interactuar con la base de datos u otro servicio externo, lo hace a través de un puerto de salida.
4. Este puerto de salida está implementado por un adaptador de salida, que contiene la tecnología concreta.
5. El adaptador de salida devuelve el resultado al caso de uso, este al adaptador de entrada, y finalmente el controlador construye la respuesta HTTP que se enviará de vuelta al cliente.
---

[Volver a Puertos y Adaptadores de Interacción](Puertos_Adaptadores)  |  [Continuar a Trade-off](Trade-Off)