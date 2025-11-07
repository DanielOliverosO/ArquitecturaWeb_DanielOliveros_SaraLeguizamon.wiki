# **Propósito**

Se encarga de coordinar la ejecución de la lógica de negocio. En ella se definen y gestionan los casos de uso del sistema, los cuales ejecutan las operaciones necesarias para cumplir con las reglas del negocio, en si no se implementan detalles técnicos, solo nos dice que hará la aplicación.

---

## ★ **Componentes**

1. **Puertos de entrada:** En estos se encuentran las interfaces que serán los casos de uso, estos nos indican que operaciones se podrán hacer en la aplicación sin exponer nada interno de como se implementan

2. **Services:** Acá implementamos los casos de uso que definimos en los puertos de entrada, donde coordinan las operaciones y se pueden comunicar con puertos de salida para interactuar con la base de datos o servicios externos

---

[Volver a Guía de Estructura y Encarpetado](Estructura)  |  [Continuar a Puertos y Adaptadores de Interacción](Puertos_Adaptadores)