# Diagrama de Clases UML

[Ver código fuente](https://github.com/juliocanelon/elevator-sim/blob/main/diagrams/diagrama_clases_elevador.puml)

<img width="1375" height="582" alt="image" src="https://github.com/user-attachments/assets/9babb28f-93ae-4999-9573-c09b3bf280e8" />

El diagrama muestra, de forma muy simplificada, tres tipos de elementos y cómo se relacionan:

## 1. Value Objects (objetos de valor, inmutables)

* FloorNumber: almacena un número de piso (int).

* Direction: indica “Up” o “Down”.

* ElevatorState: representa el estado del ascensor (Idle, MovingUp, MovingDown, Loading).

## 2. Entities (objetos con identidad propia)

* Elevator: cada ascensor tiene un id, un currentFloor (FloorNumber), una lista de targetFloors y un state (ElevatorState). Métodos: move(): avanza el ascensor un paso;  addDestination(...): añade un piso destino a la cola interna.

* CallRequest: petición externa de un piso, con un floor y una direction.

* DestinationRequest: petición interna (desde dentro del ascensor) con un floor.

## 3. Domain Service (lógica que no pertenece a una sola entidad)

*  ElevatorDispatcher: coordina todo.

> dispatch(call) y dispatch(dest): asigna cada solicitud (externa o interna) al ascensor más adecuado.

> handleTick(): cada “tick” de tiempo hace avanzar la simulación y procesa nuevas solicitudes.

### Relaciones clave
* Las peticiones (CallRequest y DestinationRequest) usan los Value Objects (FloorNumber, Direction) para describirse.
* El ElevatorDispatcher “gestiona” (→) a los Elevator y “procesa” (→) las solicitudes, es decir, decide qué ascensor atiende cada petición y cuándo moverlo.
* El Elevator usa floor y state para saber dónde está y qué hacer.

# Diagrama de Agregado 


# Documento de puertos
