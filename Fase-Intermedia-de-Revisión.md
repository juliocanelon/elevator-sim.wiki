Luego de haber trabajado con los pasos de la meotodología propuesta, se ha realizado una consulta a CODEX para identificar que nos puede faltar para terminar con la implmeentación dura del proyecto.

## Prompt
```text
Actúa como un revisor de código con visión global del proyecto “elevator-sim” (Sistema de Control de Ascensores). Dispones de todo el contexto y código generado hasta ahora:

- **Domain Layer** (valueobjects, entities, ElevatorDispatcher con stubs).  
- **Application Layer** (puertos definidos, interactors aún por implementar).  
- **Infrastructure** (adaptadores con métodos “Not implemented”).  
- **API serverless** (`api/call.js`, `api/tick.js` sin lógica).  
- **Frontend React** (ElevatorContext, useElevator hook, componentes FloorButton, ElevatorSimulation con Bootstrap).  
- **Tests** de Domain Layer (Jest) y tests de Application Layer por generar.  
- **CI/CD y QA**: configuración inicial propuesta (GitHub Actions, SonarCloud, ArchUnit).

Basado en el planteamiento original (edificio de 5 pisos, 2 ascensores, botones de llamada y destino, simulación gráfica) y la metodología ágil OO-Clean-DDD, genera:

1. Un listado de **tareas o módulos faltantes** para completar el **backend**, indicando:
   - Métodos de `ElevatorDispatcher` y repositorios que aún no están implementados.  
   - Interactors (`HandleExternalCall`, `HandleDestinationRequest`, `HandleTick`) que falta programar.  
   - Lógica de los endpoints serverless en `api/`.  
   - Adaptadores en `infrastructure/` que necesitan lógica concreta (HTTP o memoria).  
   - Tests unitarios faltantes para Domain y Application Layer.

2. Un listado de **tareas o módulos faltantes** para completar el **frontend**, indicando:
   - Hooks o contextos que faltan (por ejemplo, integración de llamadas y ticks).  
   - Componentes UI que faltan implementar o estilizar (animaciones de cabina, paneles de piso).  
   - Pruebas unitarias e integración de frontend (React Testing Library).  
   - Ajustes de CI para incluir tests de frontend.

3. Un resumen de **pendientes de CI/CD y QA**:
   - Configuración de jobs en GitHub Actions para backend, frontend y pruebas.  
   - Reglas de ArchUnit, análisis de SonarCloud, cobertura mínima.

4. Prioriza cada tarea usando la técnica **MoSCoW** (Must, Should, Could) para planificar los próximos sprints.

Devuélveme la respuesta en texto estructurado que pueda usarse para actualizar nuestro backlog y plan de sprints.```
```
---
## Respuesta de CODEX
### Backend – módulos y métodos pendientes
#### Repositorios en infraestructura
* Los adaptadores definidos en `infrastructure/` solo lanzan “Not implemented”, por ejemplo `ElevatorRepositoryHttp`, `CallRequestRepositoryMemory`, `DestinationRequestRepositoryMemory`, `EventPublisherConsole` y `TimeProviderSystem`.

#### Endpoints serverless sin lógica
* Los archivos `api/call.js` y `api/tick.js` sólo devuelven un mensaje “Not implemented”.

#### Interactors simplificados
* `HandleExternalCall`, `HandleDestinationRequest` y `HandleTick` en `application/` poseen una lógica mínima (p.ej., solo encolan datos y guardan). Falta coordinar correctamente el `ElevatorDispatcher` para múltiples ascensores y aplicar reglas de dominio.

#### Dispatcher y modelo de edificio
* `ElevatorDispatcher` actúa sobre la primera cabina disponible y no existe un agregado “Building” para manejar 2 ascensores y 5 pisos.. La lógica de asignación de llamadas y destinos necesita completarse.

#### Pruebas unitarias incompletas
* Hay tests para las entidades básicas y los interactores actuales, pero faltan casos para la lógica real del dispatcher, los adaptadores una vez implementados y los endpoints de la API.

#### Tareas sugeridas
* Implementar repositorios y servicios de infraestructura
* Completar ElevatorDispatcher y modelo de edificio
* Desarrollar interactors de aplicación
* Implementar endpoints serverless
* Añadir pruebas de backend

### Frontend – tareas pendientes
#### Hooks y contexto inexistentes
* No se encuentra `ElevatorContext` ni un hook `useElevator`. El componente `ElevatorSimulation` es un simple placeholder sin conexión a la API.
#### Componentes de UI faltantes
* Falta crear botones de llamada por piso, panel interno de destinos y animaciones o estilos para representar el movimiento de las cabinas.
#### Pruebas de React
* No hay tests con React Testing Library para validar que la UI renderice correctamente según el estado de los ascensores.

#### Integración de llamadas y ticks
* Se requiere lógica para consumir los endpoints `/api/cal`l y `/api/tick`, actualizar el estado en el contexto y refrescar la simulación.

#### Tareas sugeridas
* Crear ElevatorContext y hooks
* Desarrollar componentes de UI
* Conectar frontend con la API
* Añadir pruebas de React




