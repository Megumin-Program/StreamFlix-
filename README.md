# Sistema de Recomendación de Películas – StreamFlix

**Entregable:** Entregable Final SENATI  
**Autor:** Gómez Bernardo, Ferdinand Elvis  
**Lenguaje:** Java (JDK 21, 100% estándar sin librerías externas)

## Descripción

Prototipo funcional de un sistema híbrido de recomendación de películas con interfaz gráfica dividida en dos paneles (consola de ejecución en vivo + tarjetas visuales de recomendaciones):

1. **Árbol de Decisión con recorrido recursivo** (`recomendarRecursivo`) y traza paso a paso.
2. **Filtrado Colaborativo** mediante similitud del coseno (`similitudCoseno`) entre perfiles de usuario.
3. **Análisis basado en contenido** filtrando películas no vistas por género y rating mínimo (`recomendarPorContenido`).
4. **Fusión Híbrida de puntajes** (`calcularPuntajeHibrido`: 60% colaborativo + 40% contenido).
5. **Validación cruzada (5-Fold Cross-Validation)** y medición de latencia en milisegundos.
6. **Interfaz gráfica en Java Swing:**
   - **Panel izquierdo:** Ventana de consola en vivo con los cálculos, traza recursiva y métricas.
   - **Panel derecho:** Tarjetas visuales con la recomendación del árbol de decisión, filtrado colaborativo y catálogo compatible.
   - **Barra superior interactiva:** Permite cambiar usuario, género favorito y rating mínimo en tiempo real.

## Diagrama de Propuesta

```mermaid
flowchart TD
    classDef inicio fill:#003366,stroke:#001a33,stroke-width:2px,color:#ffffff,font-weight:bold
    classDef proceso fill:#e6f0ff,stroke:#0052cc,stroke-width:2px,color:#00264d
    classDef decision fill:#fff3cd,stroke:#d39e00,stroke-width:2px,color:#664d03
    classDef fin fill:#1e7e34,stroke:#114b1f,stroke-width:2px,color:#ffffff,font-weight:bold

    A(["DATOS DE ENTRADA<br/>(Historial, Calificaciones, Metadatos)"]):::inicio
    B["<b>FILTRADO COLABORATIVO</b><br/>Similitud entre usuarios"]:::proceso
    C["<b>ANÁLISIS DE CONTENIDO</b><br/>Género, Año, Duración"]:::proceso
    D["<b>MODELO HÍBRIDO EN JAVA</b><br/>Fusión de puntajes"]:::proceso
    E{"<b>ÁRBOL DE DECISIÓN</b><br/>(Recorrido Recursivo)<br/>¿Género = Ciencia Ficción?"}:::decision
    F{"¿Rating >= 4.0?"}:::decision
    G["Sugerir Estrenos Populares<br/>de Drama / Acción"]:::proceso
    H["Sugerir Top Sci-Fi<br/>(Ej: Interstellar / Dune)"]:::proceso
    I["Sugerir Clásicos Sci-Fi<br/>(Ej: Matrix)"]:::proceso
    J(["VALIDACIÓN (5-Fold Cross-Validation)<br/>Salida: Recomendación Personalizada"]):::fin

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E -- "Sí" --> F
    E -- "No" --> G
    F -- "Sí" --> H
    F -- "No" --> I
    H --> J
    I --> J
    G --> J
```

## Compilación y ejecución

```bash
javac -encoding UTF-8 StreamFlixRecomendador.java
java StreamFlixRecomendador
```

Para ejecutarlo únicamente en terminal sin abrir la ventana gráfica:

```bash
java StreamFlixRecomendador --consola
```

## Ejemplo de salida en consola

```text
============================================================
   SISTEMA DE RECOMENDACIÓN STREAMFLIX (JAVA IA HÍBRIDA)
============================================================
Usuario objetivo : Ferdinand (ID #101)
Género favorito  : Ciencia Ficcion
Rating mínimo    : 4.5 / 5.0
Películas vistas : 2 registradas

[1] ÁRBOL DE DECISIÓN (Recorrido Recursivo)
   [Nodo] ¿Género == Ciencia Ficcion? (Ciencia Ficcion) -> SÍ
   [Nodo] ¿Rating >= 4.0? (4.5) -> SÍ
   -> Hoja alcanzada: Dune: Parte Dos / Interstellar (Top Sci-Fi)
   >> Sugerencia: Dune: Parte Dos / Interstellar (Top Sci-Fi)

[2] FILTRADO COLABORATIVO (Similitud del Coseno)
   Vecino más similar: Alan (Similitud: 75.50%)
   >> Recomienda ID #2: Dune: Parte Dos (2024) | Rating: 4.7

[3] ANÁLISIS DE CONTENIDO (No vistas compatibles)
   - Dune: Parte Dos          (2024) | Ciencia Ficcion | Rating: 4.7
   - The Matrix               (1999) | Ciencia Ficcion | Rating: 4.6

[4] FUSIÓN HÍBRIDA (60% Colab + 40% Contenido): 82.50%

=== VALIDACIÓN Y RENDIMIENTO (5-FOLD CROSS-VALIDATION) ===
   Folds: F1=82% | F2=85% | F3=83% | F4=86% | F5=84%
   Precisión promedio del modelo : 84.00%
   Tiempo de ejecución (Latencia): 20.094 ms
============================================================
```
