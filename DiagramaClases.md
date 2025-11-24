# Diagramas de Clases

## Sprint 3

Diagrama de clases para el Sprint 3: contiene las capas y clases principales para la implementación de la `HU06` hasta `HU08` del [Sprint 3](Sprint-3) en la aplicación móvil `VinilosTSDCMobileApp`. También se consideran las clases utilizadas del backend `VinilosTSDCBackend`.

El siguiente diagrama de clases `MCLS-003` se asocia a la `HU06` de consulta de coleccionistas:

<img width="1361" height="1881" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v3 0-Classes Sprint 3 HU06 drawio" src="https://github.com/user-attachments/assets/f7e6bce7-6112-4bf9-a35f-efb7630fd4d0" />

El siguiente diagrama de clases `MCLS-004` se asocia a la `HU07` y `HU08` de creación de albumes y asociación de tracks:

<img width="1361" height="2361" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v3 0-Classes Sprint 3 HU07-08 drawio" src="https://github.com/user-attachments/assets/71f6b0e1-626e-4c6e-b1a7-677e04720d90" />

## Sprint 2

Diagrama de clases para el Sprint 2: contiene las capas y clases principales para la implementación de la `HU03` hasta `HU05` del [Sprint 2](Sprint-2) en la aplicación móvil `VinilosTSDCMobileApp`. También se consideran las clases utilizadas del backend `VinilosTSDCBackend`.

El siguiente diagrama de clases `MCLS-002` se asocia a la `HU03` y `HU04` de consulta de artistas:

<img width="1361" height="1961" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v3 0-Classes Sprint 2 HU03-04 drawio" src="https://github.com/user-attachments/assets/9be8562f-240f-40c5-a810-4ed6118cf31e" />

El siguiente diagrama de clases `MCLS-003` se asocia a la `HU05` de consulta de coleccionistas:

<img width="1361" height="1881" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v3 0-Classes Sprint 2 HU05 drawio" src="https://github.com/user-attachments/assets/c4ac8ee6-bb55-444c-8c89-7bd3fcfecf06" />

Observaciones:
- Se aplica el patrón MVVM en el diseño de la aplicación móvil con 3 capas, capa de vista, capa de vista-modelo y capa de modelo.
- La capa de vista contiene las pantallas desarrolladas en Jetpack Compose (Composable).
- La capa de vista-modelo tiene los mediadores (ViewModel) entre la UI y los repositorios (Repository).
- La capa de modelo contiene los repositorios (Repository) y adaptadores de servicios (ServiceAdapter).

## Sprint 1

Diagrama de clases para el Sprint 1: contiene las capas y clases principales para la implementación de la `HU01` y `HU02` del [Sprint 1](Sprint-1) en la aplicación móvil `VinilosTSDCMobileApp`. También se consideran las clases utilizadas del backend `VinilosTSDCBackend`.

El siguiente diagrama de clases `MCLS-001` se asocia a la `HU01` y `HU02` de consulta de albumes:

<img width="1361" height="2101" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v3 0-Classes Sprint 1 HU01-02 drawio" src="https://github.com/user-attachments/assets/8e200daa-602e-45c9-94d0-853edd57267b" />

Observaciones:
- Se aplica el patrón MVVM en el diseño de la aplicación móvil con 3 capas, capa de vista, capa de vista-modelo y capa de modelo.
- La capa de vista contiene las pantallas desarrolladas en Jetpack Compose (Composable).
- La capa de vista-modelo tiene los mediadores (ViewModel) entre la UI y los repositorios (Repository).
- La capa de modelo contiene los repositorios (Repository) y adaptadores de servicios (ServiceAdapter).