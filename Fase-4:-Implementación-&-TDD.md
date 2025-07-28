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
La suite de tests de la capa de aplicación tiene como objetivo validar que los **casos de uso** o **interactors** definen y coordinan correctamente el flujo de negocio sin apoyarse en detalles de infraestructura. Al probar solo la lógica de aplicación, garantizamos que:

- Los **puertos** (interfaces) se utilicen de forma adecuada, es decir, que cada interactor invoque los métodos correctos en repositorios y proveedores de tiempo.  
- La **secuencia de operaciones** (encolar, despachar, mover y persistir) se ejecute en el orden esperado y con los datos correctos.  
- La capa de aplicación permanezca **aislada** y **determinista**, facilitando la detección temprana de errores de negocio antes de integrar bases de datos, APIs o interfaces de usuario.

#### ¿Por qué es importante esta suite de tests?

1. **Desacoplamiento**  
   Al mockear los puertos, los tests confirman que los interactors cumplen su cometido sin depender de implementaciones reales, manteniendo el dominio puro y la aplicación preparada para cambios tecnológicos.

2. **Regresión controlada**  
   Cada vez que modifiques o refactorices un caso de uso, los tests te alertan si rompes alguna regla de negocio o cambias involuntariamente la secuencia de llamadas.

3. **Documentación viva**  
   Los propios tests sirven como especificaciones ejecutables: describen de forma clara y precisa qué se espera de cada interactor en distintos escenarios.

4. **Integración con CI/CD**  
   Al incluir estos tests en tu pipeline de GitHub Actions, aseguras que cada push o pull request valide la lógica de aplicación antes de desplegar, manteniendo la calidad y la coherencia arquitectural.

#### Estructura de los tests

```text
__tests__/
└── application/
    ├── HandleExternalCall.test.js
    ├── HandleDestinationRequest.test.js
    └── HandleTick.test.js
```
[Ver PR de implementacion de test para la Capa de aplicación](https://github.com/juliocanelon/elevator-sim/pull/18)
<img width="608" height="364" alt="image" src="https://github.com/user-attachments/assets/cf38f466-7312-4ec7-b949-b49ff5a46dff" />


# Esqueleto de adaptadores en interfaces/ e infrastructure/.

En este apartado creamos los **stubs** o esqueletos de los adaptadores que implementan los puertos definidos en `application/ports/`. Estos adaptadores servirán de puente entre la lógica de dominio/aplicación y la infraestructura real (HTTP, memoria, consola, etc.).  

## Objetivos
- Proveer clases que cumplan la interfaz de cada puerto pero sin lógica de negocio concreta.  
- Garantizar que la capa de Application pueda inyectar dependencias sin depender de detalles tecnológicos.  

## Estructura de carpetas
```text
infrastructure/
├── ElevatorRepositoryHttp.js
├── CallRequestRepositoryMemory.js
├── DestinationRequestRepositoryMemory.js
├── TimeProviderSystem.js
└── EventPublisherConsole.js
```

## Descripción de cada adaptador
 **ElevatorRepositoryHttp.js**  
  Implementa `ElevatorRepository` usando llamadas HTTP (por ejemplo, `fetch('/api/elevators')`).  
- **CallRequestRepositoryMemory.js**  
  Implementa `CallRequestRepository` con una cola en memoria (array) para peticiones externas.  
- **DestinationRequestRepositoryMemory.js**  
  Implementa `DestinationRequestRepository` con una cola en memoria para peticiones internas.  
- **TimeProviderSystem.js**  
  Implementa `TimeProvider` delegando en `Date.now()` para simular el paso del tiempo.  
- **EventPublisherConsole.js**  
  Implementa `EventPublisher` imprimiendo cada evento en la consola (`console.log(event)`).  


# Pipeline de CI configurado 
y ejecutándose exitosamente con todas las pruebas
