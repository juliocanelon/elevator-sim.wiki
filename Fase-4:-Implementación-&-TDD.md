En esta fase empieza a cobrar vida el sistema, porque se comienza a implementar con código ejecutable con TDD, donde se escriben los test que especifiquen los comportamientos.

# Código de Domain Layer
[Ver PR de implementación de la capa de dominio](https://github.com/juliocanelon/elevator-sim/pull/16/commits/0fa4dd53e833304499d93233e69e0585aba56699)

En este apartado se implementa el **Domain Layer**, es decir, el núcleo puro del negocio sin ninguna dependencia de infraestructura. Se estructura en tres carpetas:

- **valueobjects/**: define los objetos de valor (`FloorNumber`, `Direction`, `ElevatorState`) que encapsulan validaciones e invariantes del dominio.  
- **entities/**: contiene las entidades del sistema (`Elevator`, `CallRequest`, `DestinationRequest`), con su estado interno y comportamientos básicos (por ejemplo, `addDestination()` y `move()`).  
- **services/**: incluye el servicio de dominio `ElevatorDispatcher`, responsable de orquestar la lógica de despacho y coordinar el avance de los ascensores en cada “tick”.  

Cada clase valida sus datos de entrada y expone solo los métodos necesarios para mantener la consistencia del modelo de ascensores, garantizando un diseño guiado por el dominio (DDD) y preparado para TDD.  

[Ver PR ](https://github.com/juliocanelon/elevator-sim/pull/17/files) donde se agregan los test unitarios para la capa de dominio.

<img width="451" height="241" alt="image" src="https://github.com/user-attachments/assets/c58b64f8-9bc5-4147-a080-d46124036f31" />


# Suite de tests de Application Layer
(unitarios de casos de uso)

# Esqueleto de adaptadores en interfaces/ e infrastructure/.
# Pipeline de CI configurado 
y ejecutándose exitosamente con todas las pruebas
