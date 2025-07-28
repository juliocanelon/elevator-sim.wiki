# Glosario del Dominio - Sistema de Ascensores
Enlace a miro: https://miro.com/app/board/uXjVJacGc6I=/
<img width="975" height="445" alt="image" src="https://github.com/user-attachments/assets/83d15dd3-4ea2-41f3-8ab7-743aecaf5006" />

## Términos Fundamentales
### **Edificio**
Conjunto de pisos interconectados en los que operan los ascensores. En nuestro caso, un edificio de 5 pisos numerados del 1 (planta baja) al 5 (último piso).

### **Piso**
Nivel del edificio donde hay un panel con botón(es) de llamada. Cada piso tiene:
- Botón "Subir" (excepto último piso)
- Botón "Bajar" (excepto planta baja)

### **Ascensor**
Máquina que se desplaza verticalmente entre pisos, transportando pasajeros. Cada ascensor tiene un identificador único (por ejemplo, A1 y A2).

### **Botón de Llamada**
Elemento del panel de cada piso que genera una **Petición de Llamada** indicando la dirección deseada (subir o bajar).

### **Petición de Llamada**
Evento generado al pulsar un Botón de Llamada, que queda en cola hasta ser atendido por un ascensor.

### **Petición de Destino**
Evento interno al pulsar, desde dentro del ascensor, el botón del piso al que se desea ir. Se gestiona aparte de la llamada externa.

### **Solicitud**
Término genérico para referirse tanto a una Petición de Llamada (externa) como a una Petición de Destino (interna).

### **Despacho de Ascensor**
Acción de asignar un ascensor libre o en ruta para atender una Solicitud pendiente.

### **Estado del Ascensor**
Uno de:
- **Idle**: parado sin solicitudes asignadas
- **MovingUp**: desplazándose hacia arriba
- **MovingDown**: desplazándose hacia abajo
- **Loading/Unloading**: detenido en piso, puertas abiertas

### **Dirección**
Sentido de movimiento del ascensor o de la Solicitud ("Up"/"Down").

### **Cola de Solicitudes**
Estructura que mantiene ordenadas las solicitudes pendientes, separadas en internas (destinos) y externas (llamadas).

### **Simulación**
Representación gráfica y lógica del sistema en tiempo real, que permite visualizar el movimiento de los ascensores y el procesamiento de solicitudes.

---
# Context Map - Sistema de Ascensores

## Diagrama de Bounded Contexts
<img width="406" height="760" alt="image" src="https://github.com/user-attachments/assets/5e6fc48e-8a63-4689-9c6f-f3cf9e48879c" />

### Leyenda de las interacciones:

UI → API: Cuando el usuario pulsa un botón de llamada o destino, la interfaz invoca la función serverless correspondiente.

API → Control: La API traduce esa petición en una “Solicitud” y la envía al motor de control de ascensores.

Control → API: El dominio procesa las colas y cambios de estado, retornando información sobre posición y estado de cada ascensor.

API → UI: La interfaz recibe actualizaciones de estado y redibuja la simulación.

Control → Sim: El núcleo de control genera “ticks” de simulación (por ejemplo, cada 500 ms) para avanzar el movimiento.

Sim → Control: La capa de simulación notifica al dominio que ha pasado un intervalo de tiempo, desencadenando cálculo de nueva posición y despacho de solicitudes.

---
# Estructura inicial del proyecto

.
├── domain/
├── application/
├── infrastructure/
├── api/
│ ├── call.js
│ └── tick.js
├── public/
│ └── index.html
└── src/
├── index.js
├── App.js
└── components/
└── ElevatorSimulation.js

## Visión inicial de la arquitectura:
- domain/: Núcleo puro del negocio (entidades, objetos de valor y servicios de dominio).
- application/: Casos de uso que orquestan la lógica del dominio (puertos e interactores).
- infrastructure/: Adaptadores e implementaciones externas (persistencia, logging, etc.).
- api/: Funciones serverless en Vercel para exponer endpoints REST (call.js, tick.js).
- src/: App React que consume las APIs y renderiza la simulación (App.js, ElevatorSimulation.js).
- public/: HTML estático con el contenedor donde monta React.

---
# README
Referencia a archivo readme: https://github.com/juliocanelon/elevator-sim/blob/main/README.md


