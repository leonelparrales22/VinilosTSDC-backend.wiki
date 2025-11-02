# Diagramas de Clases

# Sprint 1

Diagrama de clases para el Sprint 1: contiene las capas y clases principales para la implementación de las HU01 y HU02 del [Sprint 1](Sprint-1) en la aplicación móvil `VinilosTSDCMobileApp`, pero también se consideran las clases utilizadas del backend `VinilosTSDCBackend`.

<img width="1361" height="2001" alt="MISW4203 Equipo 2 - Diagrama de Clases Sprint 1 drawio" src="https://github.com/user-attachments/assets/839a3c10-0ba9-4e41-b0a1-cc7ca0c26f64" />

Observaciones:
- Se aplica el patrón MVVM en el diseño de la aplicación móvil con 3 capas, capa de vista, capa de vista-modelo y capa de modelo.
- La capa de vista contiene las pantallas desarrolladas en Jetpack Compose (Composable).
- La capa de vista-modelo tiene los mediadores (ViewModel) entre la UI y los repositorios (Repository).
- La capa de modelo contiene los repositorios (Repository) y adaptadores de servicios (ServiceAdapter).