# 📱 **Informe Completo de Análisis Automatizado de Aplicación Android Vinilos mediante GUI Ripper**

## 🧾 **Resumen**
En este documento se presenta un análisis integral realizado mediante la técnica de *GUI Ripping* aplicada a una aplicación Android Vinilod empaquetada en formato `.apk`. El objetivo principal fue automatizar la exploración de la interfaz gráfica (GUI), identificar elementos interactivos, mapear la navegación entre pantallas y generar modelos estructurados que permitan comprender, evaluar y mejorar la experiencia de usuario, así como facilitar las actividades de pruebas y aseguramiento de calidad.

El proceso fue ejecutado utilizando **Firebase**. El análisis permitió obtener capturas, estructuras de widgets, logs de interacción y un grafo de navegación detallado.

---

# 📚 **1. Introducción**
Las aplicaciones móviles modernas requieren procesos de validación robustos que permitan garantizar la calidad, consistencia y navegabilidad de sus interfaces. Las técnicas tradicionales de pruebas manuales resultan insuficientes para cubrir todas las rutas de navegación y elementos interactivos.

En respuesta a esta necesidad, el enfoque de **GUI Ripping** permite automatizar la exploración de la interfaz, generando:

- Modelos de estructura visual  
- Árboles de widgets  
- Flujos de navegación  
- Registros de eventos  
- Evidencia visual  

Este informe documenta la ejecución del GUI Ripper sobre la aplicación analizada, así como los resultados obtenidos y su respectivo análisis.

---

# 🎯 **2. Objetivos del Proyecto**

### ✅ **Objetivo General**
Aplicar un *GUI Ripper* a la aplicación Android Vinilos con el fin de generar un modelo automático de su interfaz gráfica y analizar sus elementos, flujos y comportamientos.

### 🎯 **Objetivos Específicos**
- Generar un `.apk` válido para ser explorado por el Ripper.  
- Configurar y ejecutar el ripper en Firebase correctamente.  
- Identificar widgets, pantallas y eventos generados.  
- Analizar la navegabilidad y estructura interna de la GUI.  
- Detectar elementos de mejora en la experiencia del usuario.  
- Documentar los artefactos generados por la herramienta.

---

# 🧠 **3. Marco Teórico**

## 🔹 3.1 ¿Qué es un GUI Ripper?
Un *GUI Ripper* es una herramienta automatizada que explora la interfaz gráfica de una aplicación ejecutándola de manera sistemática. Sus funciones incluyen:

- Detectar componentes gráficos (botones, textos, listas, etc.).  
- Ejecutar eventos (click, scroll, back, input).  
- Registrar estados de pantalla.  
- Construir modelos de navegación.  

Es ampliamente usado en:
- QA  
- Model-Based Testing (MBT)  
- Generación automática de test cases  
- Ingeniería inversa  
- Análisis de usabilidad

## 🔹 3.2 Arquitectura General de un GUI Ripper
Un Ripper típico contiene los siguientes módulos:

1. **Extractor de Widgets:** identifica y registra elementos GUI.  
2. **Ejecutor de Eventos:** interactúa con la app según estrategias heurísticas.  
3. **Capturador de Pantallas:** toma evidencia visual.  
4. **Constructor de Modelo:** crea grafos y estructuras de navegación.  
5. **Logger:** guarda secuencias de eventos, errores y estados.

---

# Evidencias de ejecución


<img width="2032" height="919" alt="image" src="https://github.com/user-attachments/assets/71910bd6-518f-4126-9074-12a60b0edfee" />
<img width="1988" height="939" alt="image" src="https://github.com/user-attachments/assets/bb0e135b-6493-40d5-9a75-eb05f15cff33" />
<img width="1254" height="882" alt="image" src="https://github.com/user-attachments/assets/e7d21972-8631-4a83-aa21-abdd71cdfd7d" />
<img width="2384" height="956" alt="image" src="https://github.com/user-attachments/assets/a1477e64-959f-427a-9cc7-31a6ee8e41a9" />
<img width="2005" height="951" alt="image" src="https://github.com/user-attachments/assets/f4328b1a-4187-4fbd-9826-037b774d15e6" />
<img width="1996" height="938" alt="image" src="https://github.com/user-attachments/assets/539e2d26-1394-46c3-a167-8b8a2428a43b" />
<img width="2038" height="928" alt="image" src="https://github.com/user-attachments/assets/d60c0596-aa38-4119-8e9e-6e42df0ad126" />
