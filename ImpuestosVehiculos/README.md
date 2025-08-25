# Actividad 2 - Java e Interfaces Gráficas  
## Proyecto: Cálculo de Impuestos de un Carro  

Este proyecto consiste en el desarrollo de un sistema en **Java**, utilizando el patrón de diseño **MVC** y los conceptos de **interfaces gráficas de usuario (GUI)**, para calcular el valor de los impuestos de un vehículo.  

El objetivo es permitir que una persona conozca de manera anticipada el valor de la liquidación de los impuestos de su automóvil antes de realizar el pago respectivo. Asimismo, brinda a las entidades encargadas del recaudo una herramienta eficaz para obtener la información necesaria de forma ágil.  

---

## ?? Características del Sistema  
- **Cálculo Automático**: basado en factores como el avalúo comercial del vehículo, la antigüedad y la categoría.  
- **Interfaz Amigable**: diseñada con componentes gráficos para que el usuario pueda ingresar datos fácilmente.  
- **Actualización de Tarifas**: incorpora tarifas actualizadas de acuerdo con la normativa vigente.  

---

## ?? Datos Requeridos para el Cálculo  
Para obtener un cálculo preciso, el usuario debe ingresar:  
- Marca y modelo del vehículo.  
- Año de fabricación.  
- Cilindraje.  
- Avalúo comercial.  
- Tipo de uso (particular o público).  

---

## ??? Caso de Desarrollo en Java con MVC  

El sistema se implementa en **Java** siguiendo el patrón **Modelo - Vista - Controlador (MVC)**:  

1. **Modelo (Model)**  
   - Contiene la lógica del negocio.  
   - Clases principales: `Vehiculo`, `Impuesto`, `CalculadoraImpuestos`.  

2. **Vista (View)**  
   - Implementada con **Swing**, permite la interacción gráfica con el usuario.  
   - Permite ingresar los datos del vehículo y mostrar los resultados del cálculo.  

3. **Controlador (Controller)**  
   - Maneja la comunicación entre el modelo y la vista.  
   - Responde a eventos (ejemplo: clic en botón de calcular) y actualiza los resultados en la vista.  

---
## Estructura del proyecto
src/
 +-- controller/
 ¦   +-- ImpuestoController.java
 +-- model/
 ¦   +-- Impuesto.java
 ¦   +-- Vehiculo.java
 +-- view/
 ¦   +-- ImpuestosView.java

?? Autores

Este proyecto fue desarrollado como parte de la Actividad 2 por Vivian Lorena Ortiz


