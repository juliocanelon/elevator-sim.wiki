# Glosario de dominio
Referencia: https://miro.com/app/board/uXjVJacGc6I=/

<img width="975" height="445" alt="image" src="https://github.com/user-attachments/assets/83d15dd3-4ea2-41f3-8ab7-743aecaf5006" />

# Glosario del Dominio - Sistema de Ascensores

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

```mermaid
graph LR
   UI[Interfaz de Usuario]  
   API[Serverless API - Vercel]  
   Control[Control de Ascensores]  
   Sim[Infraestructura de Simulación]
   
   UI -->|1. Llamadas a endpoints| API
   API -->|2. Encolado de solicitudes externas| Control
   Control -->|3. Estados y eventos de movimiento| API
   API -->|4. Actualización gráfica| UI
   Control -->|5. Invocación de tick de simulación| Sim
   Sim -->|6. Evento de temporización| Control
   
   subgraph "Bounded Contexts"
       UI
       API
       Control
       Sim
   end


# Esqueleto del proyecto en el repositorio

# README 