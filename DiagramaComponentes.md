# Diagramas de Clases

# Iteración 1

Diagrama de clases para la iteración 1: contiene las capas y clases principales para la implementación de las HU01 y HU02 en la aplicación móvil `VinilosTSDCApp`, pero también se consideran las clases utilizadas del backend `VinilosTSDCBackend`.

<img width="1361" height="1721" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v1 0-Classes drawio" src="https://github.com/user-attachments/assets/f84e048f-0412-4cdb-9ce9-cb6a6883d965" />

Observaciones:
- Se aplica el patrón MVVM en el diseño de la aplicación móvil con 3 capas, capa de vista, capa de vista-modelo y capa de modelo.
- La capa de vista contiene los manejadores de eventos de la UI como clases tipo vista (view).
- La capa de vista-modelo tiene los mediadores (viewmodel) entre la UI y los repositorios (repository).
- La capa de modelo contiene los repositorios (repositories) y adaptadores de servicios (services).