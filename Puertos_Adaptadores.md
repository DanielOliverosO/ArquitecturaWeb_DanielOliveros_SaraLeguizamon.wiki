# **Puertos**

Los Puertos son interfaces que definen los contratos funcionales del sistema, asegurando que el núcleo de la aplicación permanezca independiente de la tecnología.

1. ★ **Puertos de Entrada:** Son las interfaces que la aplicación ofrece al mundo exterior, definiendo el contrato de las operaciones disponibles.

   ⮑ `También Mencionado en:` [La capa APLICACIÓN (El Núcleo)](Capa_Núcleo) 

2. ☆ **Puertos de Salida:** Es una interfaz que define las operaciones que el núcleo de la aplicación  necesita que realicen sistemas externos, como bases de datos, pasarelas de pago o servicios externos. Luego estos serán implementados por los adaptadores de salida.

---

# **Adaptadores**

Los Adaptadores son las implementaciones de infraestructura que se conectan al mundo exterior, manejando los detalles técnicos y los protocolos.

1. ★ **Adaptadores de Entrada:** También conocidos como controllers, ellos reciben peticiones HTTP desde el exterior, las interpreta y las delega a los casos de uso que contienen la lógica de negocio.

2. ☆ **Adaptadores de Salida:** Es una clase que implementa un puerto de salida utilizando una tecnología o herramienta específica, sirve para conectar el núcleo con el mundo exterior.

---

[Volver a La Capa APLICACIÓN (El Núcleo)](Capa_Núcleo)  |  [Continuar a Flujo de una Petición Clave](Flujo)