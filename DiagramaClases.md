# Diagramas de Clases

# Sprint 2

Diagrama de clases para el Sprint 2: contiene las capas y clases principales para la implementación de la `HU03` hasta `HU05` del [Sprint 2](Sprint-2) en la aplicación móvil `VinilosTSDCMobileApp`. También se consideran las clases utilizadas del backend `VinilosTSDCBackend`.

El siguiente diagrama de clases `MCLS-002` se asocia a la `HU03` y `HU04` manejo de sobre artistas:

<img width="1361" height="1962" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v2 0-Classes Sprint 2 HU03-04 drawio" src="https://github.com/user-attachments/assets/b1f7d2ae-6737-4d9e-a45a-02d955bf5940" />

El siguiente diagrama de clases `MCLS-003` se asocia a la `HU05` sobre manejo de coleccionistas:

<img width="1361" height="1881" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v2 0-Classes Sprint 2 HU05 drawio" src="https://github.com/user-attachments/assets/1862fea2-2f6d-4d78-b452-7f51171c89c0" />

Observaciones:
- Se aplica el patrón MVVM en el diseño de la aplicación móvil con 3 capas, capa de vista, capa de vista-modelo y capa de modelo.
- La capa de vista contiene las pantallas desarrolladas en Jetpack Compose (Composable).
- La capa de vista-modelo tiene los mediadores (ViewModel) entre la UI y los repositorios (Repository).
- La capa de modelo contiene los repositorios (Repository) y adaptadores de servicios (ServiceAdapter).

# Sprint 1

Diagrama de clases para el Sprint 1: contiene las capas y clases principales para la implementación de la `HU01` y `HU02` del [Sprint 1](Sprint-1) en la aplicación móvil `VinilosTSDCMobileApp`. También se consideran las clases utilizadas del backend `VinilosTSDCBackend`.

El siguiente diagrama de clases `MCLS-001` se asocia a la `HU01` y `HU02` sobre manejo de albumes:

<img width="1362" height="2101" alt="MISW4203 Equipo 2 - Diagramas Modelo Funcional v2 0-Classes Sprint 1 HU01-02 drawio" src="https://github.com/user-attachments/assets/17d91deb-e5fe-4171-95d1-02717423e67c" />

Observaciones:
- Se aplica el patrón MVVM en el diseño de la aplicación móvil con 3 capas, capa de vista, capa de vista-modelo y capa de modelo.
- La capa de vista contiene las pantallas desarrolladas en Jetpack Compose (Composable).
- La capa de vista-modelo tiene los mediadores (ViewModel) entre la UI y los repositorios (Repository).
- La capa de modelo contiene los repositorios (Repository) y adaptadores de servicios (ServiceAdapter).