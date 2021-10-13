## GitFlow base
A continuación se propone un flujo de trabajo base para el desarrollo del proyecto del curso. 
### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Proposito   |
|---|---|---|
|MISW4201-202114-Grupo04   |[Repositorio GitHub](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo04)| Código backend y frontend   |
  
### Ramas
---
  
|Nombre rama   |Proposito   |
|---|---|
|main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|feature   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

![](https://github.com/wpaezc/images/blob/master/gitflow.jpg?raw=true)
  
### Acuerdos
---

|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Crear rama | Miembro del equipo asignado a la historia de usuario |Al momento de iniciar el desarrollo| En el repositorio github del equipo. El formato de la rama debe ser **feature/HUCodigo-nombre-de-la-historia**  |
|Crear pull request | Miembro del equipo dueño de la historia de usuario |Al momento cumplir con el estado de 'Done' de la historia. | En el repositorio github del equipo.  |
|Merge de pull request a rama develop| Miembro del equipo que no ha realizado la historia. Hace code review. |Al momento de ser asignado como 'reviewer' de la historia | En el repositorio github del equipo.  |
|Crear rama para release y pull request| Wenceslao Paez |Al momento de finalizar las historias del sprint | En el repositorio github del equipo. El formato de la rama debe ser **release/sprint_week** |
|Merge rama release a main| Wenceslao Paez | Al validar que el release cumple con los criterios de aceptacion | En el repositorio github del equipo. |