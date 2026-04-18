# RecyclerView CodeLab

Este proyecto es una aplicación de Android simple que demuestra la implementación de un `RecyclerView` utilizando prácticas modernas como `ListAdapter`, `DiffUtil` y `ViewBinding`.

## Características

- **RecyclerView con ListAdapter**: Implementación eficiente para listas que cambian dinámicamente.
- **DiffUtil**: Optimiza las actualizaciones de la lista calculando las diferencias entre los conjuntos de datos.
- **ViewBinding**: Interacción segura con las vistas eliminando `findViewById`.
- **Diseño Limpio**: Muestra una lista de cursos con detalles como título, categoría y nivel.
- **Interacción**: Muestra un `Toast` con el nombre del curso al hacer clic en un elemento.

## Estructura del Proyecto

- `MainActivity.kt`: Configura el RecyclerView, el adaptador y carga los datos de prueba.
- `Course.kt`: Modelo de datos que representa un curso.
- `CourseAdapter.kt`: Adaptador que gestiona la visualización de los elementos y la lógica de clics.
- `layout/`: Archivos XML que definen la interfaz de usuario para la actividad principal y los elementos de la lista.

## Tecnologías Utilizadas

- **Kotlin**: Lenguaje de programación principal.
- **Android Jetpack**:
    - RecyclerView
    - ViewBinding
- **Material Components**: Para el diseño de la interfaz de usuario.

## Cómo ejecutarlo

1. Clona el repositorio.
2. Abre el proyecto en **Android Studio**.
3. Sincroniza el proyecto con los archivos Gradle.
4. Ejecuta la aplicación en un emulador o dispositivo físico con Android 7.0 (API 24) o superior.
