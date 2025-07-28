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
[Ver código fuente](https://github.com/juliocanelon/elevator-sim/blob/main/diagrams/diagrama_agregado_elevador.puml)

<img width="847" height="650" alt="image" src="https://github.com/user-attachments/assets/e6e3975f-0183-4fe2-88f7-7664b5e22a79" />

Imagina el Elevator Aggregate como una “caja” que contiene todo lo que un ascensor necesita para funcionar, y que sólo deja que ese ascensor se “toque” a sí mismo:
* La raíz del agregado es el Elevator: es el único punto de entrada para cambiar algo (por ejemplo, moverse o añadir un destino).
* Dentro de esa caja, el ascensor guarda dos tipos de “cosas pequeñas” (Value Objects):
1. FloorNumber: representa en qué piso está y qué pisos debe visitar.
2. ElevatorState: indica si está detenido, subiendo, bajando o con las puertas abiertas.
* La composición (líneas con rombos sólidos) significa que esos objetos “pertenecen” al ascensor: no existen por separado, siempre van dentro de él.

Así, si se quiere cambiar el piso actual o el estado, o agregar un nuevo destino, siempre se hace a través del Elevator. De esa forma, el agregado se asegura de mantener sus datos internos siempre coherentes (por ejemplo, no puede moverse a un piso fuera de rango o cambiar de estado sin actualizar su posición).


# Documento de puertos
Este documento define los **puertos** (contratos) en JavaScript que la capa de **Application** usa para interactuar con la **Infraestructura**. Cada puerto se implementará en archivos `.js` bajo `application/ports/` y luego se adaptará en `infrastructure/`.

[Ver código fuente de este commit](https://github.com/juliocanelon/elevator-sim/tree/366ece59734edab3ceec04b37f398c2688c79dda/application/ports) donde se  crean los puertos
---
## 1. Puertos de Persistencia de Entidades

Estos puertos permiten leer y guardar el estado de los ascensores.

**Archivo**: `application/ports/ElevatorRepository.js`

```javascript
// application/ports/ElevatorRepository.js

class ElevatorRepository {
  /** Devuelve todos los ascensores registrados */
  async findAll() {
    throw new Error('Method not implemented.');
  }

  /** Busca un ascensor por su identificador */
  async findById(id) {
    throw new Error('Method not implemented.');
  }

  /** Persiste los cambios de un ascensor */
  async save(elevator) {
    throw new Error('Method not implemented.');
  }
}

module.exports = ElevatorRepository;
```

## 2. Puertos de Persistencia de Solicitudes
Estos puertos gestionan las colas de peticiones de llamada y destino.

### 2.1 CallRequestRepository
**Archivo**: `application/ports/CallRequestRepository.js`

```javascript
// application/ports/CallRequestRepository.js

class CallRequestRepository {
  /** Encola una nueva petición de llamada externa */
  async enqueue(request) {
    throw new Error('Method not implemented.');
  }

  /** Devuelve y vacía todas las llamadas pendientes */
  async dequeueAll() {
    throw new Error('Method not implemented.');
  }
}

module.exports = CallRequestRepository;
```

### 2.2 DestinationRequestRepository
**Archivo**: `application/ports/DestinationRequestRepository.js`
```javascript
// application/ports/DestinationRequestRepository.js

class DestinationRequestRepository {
  /** Encola una nueva petición de destino interna */
  async enqueue(request) {
    throw new Error('Method not implemented.');
  }

  /** Devuelve y vacía todos los destinos pendientes */
  async dequeueAll() {
    throw new Error('Method not implemented.');
  }
}

module.exports = DestinationRequestRepository;
```

## 3. Puerto de Simulación de Tiempo
Este puerto abstrae la fuente de tiempo para avanzar la simulación.


**Archivo**: `application/ports/TimeProvider.js`
```javascript
// application/ports/TimeProvider.js

class TimeProvider {
  /** Devuelve el timestamp actual en milisegundos */
  now() {
    throw new Error('Method not implemented.');
  }
}

module.exports = TimeProvider;
```
## 4. Puerto de Publicación de Eventos
Este puerto permite emitir eventos del dominio (por ejemplo, cambios de estado).

**Archivo**: `application/ports/EventPublisher.js`
```javascript
// application/ports/EventPublisher.js

class EventPublisher {
  /**
   * Publica un evento de dominio.
   * @param {Object} event — { type: string, payload: any }
   */
  async publish(event) {
    throw new Error('Method not implemented.');
  }
}

module.exports = EventPublisher;
```

