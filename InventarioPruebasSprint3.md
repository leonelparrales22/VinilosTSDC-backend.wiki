# Inventario de Pruebas Sprint 3

## Aplicación Bajo Prueba

- Nombre App: VinilosTSDC
- Versión: v3.0.0

## Configuración del Ambiente

Las pruebas E2E de app móvil se ejecutaron en entorno local utilizando el Emulador de Android Studio con la siguiente configuración:

- Windows 11 - macOS Sequoia 15.7
- Android Studio 2025.x
- Device Emulator Android API 36.0 - Dispositivo físico Xiaomi Mi 9T

Para el backend se utilizó el repositorio [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) sin modificaciones. El backend se levanta mediante docker-compose con el comando `docker-compose -f docker.compose.yml up`. La configuración del ambiente para el backend es la siguiente:

- Windows 11 - macOS Sequoia 15.7
- Docker Engine 28.x

## Escenarios de Prueba

### Funcionalidad HU06

Los siguientes son los escenarios de prueba E2E implementados con la API de Jetpack Compose Test para la [HU06](https://github.com/users/leonelparrales22/projects/2/views/1?filterQuery=hu06&pane=issue&itemId=132420505&issue=leonelparrales22%7CVinilosTSDC-backend%7C6) trabajada en el [Sprint 3](https://github.com/leonelparrales22/VinilosTSDC-backend/wiki/Sprint-3).

| ID | Descripción | Funcionalidad Asociada | Archivo de Pruebas |
| -- | ----------- | ---------------------- | ------------------ |
| HU06_TestCase1 | **Título**: Listado - Al abrir la pantalla hay un listado con 2 coleccionistas.<br><br>Dado que se abre la aplicación por primera vez<br>Cuando se abre la pantalla de listado de coleccionistas<br>Se espera que el listado tenga 2 items.  | HU06 | [`CollectorDetailScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/CollectorDetailScreenTest.kt) |
| HU06_TestCase2 | **Título**: Detalle - Seleccionar coleccionista "Manolo Bellon".<br><br>Dado que se encuentra en la pantalla de listado de coleccionistas<br>Cuando selecciona el coleccionista con nombre "Manolo Bellon"<br>Se obtener el nombre, email, teléfono y lista de álbumes del coleccionista seleccionado. | HU06 | [`CollectorDetailScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/CollectorDetailScreenTest.kt) |
| HU06_TestCase3 | **Título**: Detalle - Seleccionar coleccionista "Jaime Monsalve".<br><br>Dado que se encuentra en la pantalla de listado de coleccionistas<br>Cuando selecciona el coleccionista con nombre "Jaime Monsalve"<br>Se obtener el nombre, email, teléfono y lista de álbumes del coleccionista seleccionado. | HU06 | [`CollectorDetailScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/CollectorDetailScreenTest.kt) |

**Evidencias de ejecución**

- [Video ejecución tests cases HU06](https://drive.google.com/file/d/1ogxEm385bxqPjRvEx98icLj59TumakZ1/view?usp=sharing)
- [Screenshots ejecución test cases H06](https://drive.google.com/file/d/1omb82mD2m-K1nrW_7Kq7HFvxvrrajrv0/view?usp=sharing)

<img width="911" height="160" alt="Consola Resultados Test Cases HU06" src="https://github.com/user-attachments/assets/fbd2b1a4-9d26-4d2b-a04d-0026f63834d1" />

### Funcionalidades HU07 y HU08

Los siguientes son los escenarios de prueba E2E implementados con la API de Jetpack Compose Test para la [HU07](https://github.com/users/leonelparrales22/projects/2/views/1?filterQuery=HU07&pane=issue&itemId=132420506&issue=leonelparrales22%7CVinilosTSDC-backend%7C7) y [HU08](https://github.com/users/leonelparrales22/projects/2/views/1?filterQuery=HU08&pane=issue&itemId=132420507&issue=leonelparrales22%7CVinilosTSDC-backend%7C8) trabajada en el [Sprint 3](https://github.com/leonelparrales22/VinilosTSDC-backend/wiki/Sprint-3).

| ID | Descripción | Funcionalidad Asociada | Archivo de Pruebas |
| -- | ----------- | ---------------------- | ------------------ |
| HU07-HU08_TestCase1 | **Título**: Creación de álbum con 1 track.<br><br>Dado que se abre la aplicación por primera vez<br>Cuando se abre la pantalla de creación de albumes, al registrar el album "Metallica" con 1 track<br>Se espera la operación de creación sea exitosa.  | HU07-HU08 | Manual Test |
| HU07-HU08_TestCase2 | **Título**: Creación de álbum con 2 tracks.<br><br>Dado que se abre la aplicación por primera vez<br>Cuando se abre la pantalla de creación de albumes, al registrar el album "Load" con 2 tracks<br>Se espera la operación de creación sea exitosa. | HU07-HU08 | Manual Test |

**Evidencias de ejecución**

- [Video ejecución tests case 1 HU07-H08](https://drive.google.com/file/d/1IamV_zxibW9l1WXFxyQjd388Ip-nNfpn/view?usp=sharing)
- [Video ejecución tests case 2 HU07-H08](https://drive.google.com/file/d/1cJdopWIQAeN8St-5dN2Tct7k8Pd2jaSu/view?usp=sharing)
- [Screenshots ejecución test cases H07-HU08](https://drive.google.com/file/d/13tlto_gouIv3Z_byipQpdnwZ0sDNdL0e/view?usp=sharing)
