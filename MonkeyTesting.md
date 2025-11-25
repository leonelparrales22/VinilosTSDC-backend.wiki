# Informe de Resultados – Monkey Testing en VinilosTSDC

* **Proyecto:** APP VinilosTSDC
* **Tipo de prueba:** Monkey Testing (prueba aleatoria de estrés)
* **Fecha de ejecución:** 25/11/2025
* **Dispositivo:** Xiaomi Mi 9T – Android 11 (R)
* **Herramienta:** Google Monkey
* **Comando Monkey:**
  ```
  adb shell monkey -p com.miempresa.myapp \
    --pct-touch 50 \
    --pct-syskeys 0 \
    --pct-nav 30 \
    --throttle 200 \
    -v 2000
  ```

## Objetivo de la prueba

El propósito de esta prueba fue **evaluar la estabilidad general de la aplicación móvil** bajo un escenario de uso aleatorio e intenso, simulando la interacción impredecible de un usuario real.
Este tipo de prueba ayuda a descubrir fallos **no evidentes**, como cierres inesperados, bloqueos, navegación inconsistente o problemas visuales bajo carga aleatoria.

## Alcance del Monkey Test

El Monkey se ejecutó exclusivamente sobre el paquete:
```
com.example.vinilostsdc_frontend
```
Con las siguientes proporciones configuradas:

* **50% toques aleatorios**
* **30% navegación aleatoria (back, home, etc.)**
* **0% teclas del sistema**, evitando cierres involuntarios del test
* **Throttle de 200 ms**, para simular un uso humano acelerado
* **2000 eventos generados**

Este enfoque permite medir cómo la aplicación responde ante múltiples gestos no secuenciales.

## Resultados de la ejecución

#### Estabilidad general

* No se generaron crashes, ni cierres inesperados.
* No se reportaron **ANR (Application Not Responding)**.
* El log del Monkey finalizó sin errores críticos.

### Logs Monkey
<img width="1000" height="291" alt="Monkey Logs" src="https://github.com/user-attachments/assets/ac066109-1948-4004-8402-c51c72065803" />

Estas señales indican que la aplicación mantiene buena estabilidad aun bajo interacciones intensas.

## Hallazgos relevantes

Aunque el Monkey no reportó errores, durante la observación manual se detectó un comportamiento importante:

### Desbordamiento en campos tipo input

En distintas pantallas donde se solicita escribir texto, se evidenció:

* Los campos permiten introducir **cantidades excesivas de caracteres**.
* No existe un límite máximo en los inputs.
* Algunos textos se desbordan del componente visual.
* En ciertos casos afecta la composición o el scroll de la vista.

Este tipo de defectos no genera un “crash”, pero sí es un **problema de usabilidad y validación**, fundamental para la experiencia del usuario.

### Desbordamiento en campo de tipo input
<img width="200" height="414" alt="Hallazgo desbordamiento" src="https://github.com/user-attachments/assets/18134b67-a80a-4572-8c34-7e4258181131" />

## Comportamiento general de la aplicación

Durante la ejecución se observó:

* Navegación fluida entre pantallas
* Sin lags, retrasos ni bloqueos
* Comportamiento estable en toques rápidos
* No hubo congelamiento de UI
* No se alteró el flujo general de la aplicación

Estas observaciones sugieren que la app está **madura a nivel de rendimiento base**, cumpliendo con un estándar positivo para un uso cotidiano.

### Evidencia Monkey

* [Vídeo ejecución](https://drive.google.com/file/d/1IKlMoAyuXXl5Iewtho-fPut8OUtd7Wj2/view?usp=sharing)

## Reflexión y análisis

El Monkey Testing es una herramienta útil para identificar problemas de **estabilidad**, pero no reemplaza las pruebas funcionales o de validación.

En este caso:

* La app demostró ser **estable**, sin fallos críticos.
* La falta de validaciones en los campos de texto, lo que puede afectar la experiencia de usuario e incluso causar futuros errores si no se controla el tamaño de la información ingresada.

Este hallazgo confirma un principio importante:

* **El Monkey encuentra problemas de estabilidad, pero el ojo humano detecta problemas de usabilidad y validación.**

## Conclusión

La ejecución del Monkey Test evidencia que la aplicación **es estable,** soporta adecuadamente interacciones rápidas y aleatorias, y no presenta problemas de rendimiento o de navegación bajo estrés.

Sin embargo, el hallazgo en los campos de entrada revela la importancia de fortalecer la capa de validaciones y usabilidad, un aspecto esencial para aplicaciones que permiten creación de contenido como el rol de Coleccionista.

En general, el resultado del test es **positivo**, pero otorga oportunidades claras de mejora.