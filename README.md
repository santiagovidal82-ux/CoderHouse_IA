# Automatización de Análisis de Tweets con n8n y Modelos de Lenguaje

## 1. Introducción

El presente trabajo describe el diseño e implementación de un workflow automático desarrollado en la herramienta **n8n**, cuyo objetivo es analizar el sentimiento de tweets ingresados en una hoja de **Google Sheets** y notificar de forma inmediata aquellos comentarios clasificados como negativos.  
La solución combina automatización, lógica de control y modelos de lenguaje (LLMs) para mejorar la detección temprana de problemas relacionados con la experiencia del cliente.

---

## 2. Objetivo General

Diseñar un sistema automatizado que permita:
- Analizar comentarios de clientes en tiempo real.
- Clasificar el sentimiento de cada comentario.
- Detectar y notificar de manera automática los tweets negativos.
- Facilitar la toma de decisiones rápidas para mejorar la experiencia del cliente.

---

## 3. Descripción del Caso de Uso

Se dispone de una hoja de cálculo en Google Sheets que recibe tweets relacionados con un negocio.  
Cada fila representa un tweet e incluye los siguientes campos:
- **id**: identificador único del tweet  
- **tweet_text**: contenido del comentario  
- **fecha**: fecha de carga  

El workflow se ejecuta automáticamente cada vez que se agrega una nueva fila.

---

## 4. Arquitectura del Workflow

El workflow está compuesto por los siguientes nodos:

### 4.1 Google Sheets Trigger
- **Función:** Detecta la adición de una nueva fila.
- **Configuración:** Evento *Row Added*.
- **Resultado:** Inicia la ejecución del flujo al ingresar un nuevo tweet.

### 4.2 Filtro de Tweets Nuevos
- **Tipo:** Nodo Code (JavaScript).
- **Función:** Evita reprocesar tweets ya analizados.
- **Descripción:** Utiliza datos estáticos del workflow para almacenar el último ID procesado y filtrar únicamente los tweets nuevos.

### 4.3 Clasificación de Sentimiento (LLM)
- **Modelo:** GPT‑3.5‑Turbo.
- **Configuración:** Temperature 0, Max Tokens 5.
- **Función:** Clasifica el tweet como **NEGATIVO** o **POSITIVO**.

### 4.4 Normalización del Sentimiento
- **Función:** Limpia y estandariza la salida del modelo.
- **Resultado:** Se agrega el campo `sentiment` al objeto del tweet.

### 4.5 Evaluación de Condición
- **Nodo:** IF.
- **Criterio:** `sentiment === 'NEGATIVO'`.
- **Resultado:** Solo los tweets negativos continúan el flujo.

### 4.6 Resumen y Explicación (LLM)
- **Modelo:** GPT‑3.5‑Turbo.
- **Configuración:** Temperature 0.4, Max Tokens 150.
- **Función:** Genera un resumen del comentario negativo y recomendaciones de mejora.

### 4.7 Envío de Email
- **Nodo:** Gmail.
- **Función:** Envía una notificación automática con el resumen del tweet negativo.
- **Resultado:** Alerta inmediata al responsable del negocio.

---

## 5. Resultados Esperados

- Detección temprana de comentarios negativos.
- Reducción del tiempo de respuesta ante problemas del cliente.
- Centralización de alertas en correo electrónico.
- Eliminación de reprocesamientos y duplicados.

---

## 6. Conclusión

Este workflow permite detectar de forma temprana comentarios negativos de clientes y responder rápidamente con información clara y accionable. La solución es simple, confiable y fácil de mantener, integrando Google Sheets, lógica de control y modelos de lenguaje dentro de un proceso automático orientado a mejorar la experiencia del cliente

Si bien el caso de prueba se realizó con Google Sheets, el mismo enfoque puede adaptarse a formularios, códigos QR o sistemas de feedback más avanzados, ampliando su aplicación en entornos reales.

---

## 7. Tecnologías Utilizadas

- n8n
- Google Sheets
- OpenAI GPT‑3.5‑Turbo
- Gmail API
