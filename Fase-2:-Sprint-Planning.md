# Sprint Backlog
En el tablero de Github Projects se presenta el backlog del proyecto. https://github.com/users/juliocanelon/projects/3/views/1
Para la creación y redaccion de las historias se le consultó a ChatGPT, para ello fue necesario entregarle todo el contexto del proyecto y la metodología elaborada.

Se utilizó para el backlog las etiquetas:
* Must Have (“Debe Tener”):
Funcionalidades imprescindibles; sin ellas el sistema no cumple su objetivo mínimo. Deben entregarse en el primer sprint/demo.

* Should Have (“Debería Tener”):
Características importantes que aportan valor, pero que pueden aplazarse al segundo sprint si hace falta tiempo.

* Could Have (“Podría Tener”):
Mejoras o refinamientos opcionales; aportan valor añadido, pero no comprometen la viabilidad de la primera entrega si se dejan fuera.

Tarjeta de Historia de usuario de ejemplo: [Configuración inicial del proyecto](https://github.com/users/juliocanelon/projects/3/views/1?pane=issue&itemId=121682992&issue=juliocanelon%7Celevator-sim%7C2)

<img width="1125" height="586" alt="image" src="https://github.com/user-attachments/assets/3c224bed-3b07-4c06-866a-b386249812ee" />


# Sprint Goal
La herramiento GitHub Project no tiene un espacio para colocar el objetivo del sprint, pero se define como objetivo del primer sprint es:
Entregar un prototipo funcional básico que incluya:
* La estructura inicial del proyecto (ReactJS + serverless en Vercel).
* El modelado del dominio (Entidades, Value Objects, Domain Services y Agregados).
* La generación de Peticiones de Llamada y de Destino desde la UI.
* Un algoritmo de despacho que asigne automáticamente cada solicitud al ascensor apropiado.

# Definition of Done

La **Definition of Done (DoD)** es una lista de criterios que deben cumplirse para considerar una Historia de Usuario o un ítem de trabajo completamente terminado. Garantiza calidad, coherencia y que el incremento sea potencialmente entregable.

### Criterios generales

1. **Código compilado sin errores**  
   - Todos los archivos pasan la compilación/build.  

2. **Tests unitarios y de integración aprobados**  
   - Cobertura mínima del 80 % en `domain` y `application`.  
   - Todas las pruebas en CI (GitHub Actions) pasan correctamente.

3. **Cumplimiento de reglas de arquitectura**  
   - No hay dependencias de infraestructura en el núcleo de dominio (ArchUnit).  
   - SonarCloud sin issues críticos o bloqueadores.

4. **Documentación actualizada**  
   - Glosario y Context Map reflejan cambios en el dominio.  
   - README con pasos de instalación, uso y despliegue ajustado si es necesario.

5. **Revisión de código aprobada**  
   - Pull Request con al menos un reviewer que haya validado estilo, arquitectura y cobertura de tests.

6. **Demostración funcional**  
   - La funcionalidad está disponible en el entorno de desarrollo (`npm run dev`).  
   - Simulación en UI muestra el comportamiento esperado (movimiento, llamadas y despacho).

7. **Despliegue exitoso**  
   - La rama `main` se despliega en Vercel sin errores.  
   - Endpoints `/api/call` y `/api/tick` responden según especificación.

---

Al cumplirse todos estos puntos, la Historia de Usuario o el ítem pueden considerarse **Done** y listos para revisión de stakeholders o inclusión en la demo.
