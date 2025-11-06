# **Características principales**
Esta sección detalla las principales funcionalidades que el sistema debe ofrecer a sus usuarios y las reglas de negocio estrictas que la aplicación (Casos de Uso) debe aplicar.

## 1. ★ **Gestión de Cuentas**

| ㅤㅤㅤㅤ ㅤ**Funcionalidad**ㅤㅤㅤㅤ ㅤ| ㅤ   ㅤㅤ**Requisito/Regla de Negocio** ㅤㅤㅤㅤㅤ|
| ------ | ----------------------------------------- |
| ◾Crear Cuenta| El usuario debe poder registrarse en el sistema.|
|🔹Iniciar Sesión| El usuario debe poder autenticarse para acceder a sus funciones personalizadas.|

---

## 2. ☆ **Gestión de Reservas**

|ㅤ ㅤ     ㅤ **Funcionalidad**ㅤ    ㅤ ㅤ|ㅤㅤㅤ    **Restricciones/Regla de Negocio**ㅤ  ㅤ ㅤ |
| ------ | ----------------------------------------- |
| ◾Crear Reserva| Se debe permitir al usuario seleccionar una fecha, hora y el número de personas.|
| 🔹Antelación de Reserva| Mínimo 1 semana y máximo 2 meses de antelación.|
| ◾Ver Reservas| El usuario debe poder consultar un listado de sus reservas activas y pasadas.|
| 🔹Ver Platillos| El usuario puede ver el menú para escoger comida dentro de su reserva.|
| ◾Ver Costo| Se debe informar al usuario del costo total de la reserva (incluyendo el pago parcial).|
| 🔹Proceso de Pago| Se debe cobrar la mitad del precio total de la reserva utilizando métodos de pago (PSP).|
| ◾Cancelar Reserva| El usuario debe poder cancelar una reserva.|
| 🔹Antelación de Cancelación| La cancelación debe realizarse con mínimo 2 días de anticipación.|
| ◾Disponibilidad de Mesas| El sistema debe verificar si hay mesas libres a la hora solicitada.|
| 🔹Mesas Únicas| No pueden existir dos reservas para la misma mesa en el mismo período de tiempo.|

---

## 3. ★ **Gestión de Pedidos**

| ㅤㅤㅤㅤㅤㅤㅤㅤ**Funcionalidad**ㅤㅤㅤㅤㅤㅤ ㅤㅤ| ㅤㅤㅤㅤ**Requisito/Regla de Negocio** ㅤㅤㅤㅤㅤㅤ|
| ------ | ----------------------------------------- |
| 🔹Crear Pedido| El usuario debe poder crear un pedido para recoger en el local.|
| ◾Selección de Comida| El usuario debe poder escoger los platillos que desea ordenar.|
| 🔹Hora de Recogida| El usuario debe seleccionar la hora deseada para recoger el pedido.|
| ◾Ver Listado de Comida| El usuario debe poder consultar la lista completa del menú.|
| 🔹Costo del Pedido| Se debe mostrar el costo total del pedido.|

---

## 4. ☆ **Información general**

| ㅤㅤㅤㅤㅤ**Funcionalidad**ㅤㅤㅤㅤ| ㅤ**Requisito/Regla de Negocio** ㅤㅤㅤㅤㅤ|
| ------ | ----------------------------------------- |
| ◾Ver Platillos| El usuario debe poder consultar la lista de platillos disponibles.|
| 🔹Ver Mesas Libres| El usuario debe poder consultar la disponibilidad de mesas a una hora determinada.|

---

[Volver a Home](Home)  |  [Continuar a Justificación y patrón elegido](Patrón_Elegido)