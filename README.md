# TaskFlow — Aplicación de Gestión de Tareas

| Dato | Detalle |
|---|---|
| **Estudiante** | Oscar Soto Mejías |
| **Fecha** | 20 de febrero de 2026 |
| **Docente** | Sabina Romero |
| **Módulo** | Programación Avanzada en JavaScript |
| **Institución** | Alkemy |

TaskFlow es una aplicación web para organizar tareas personales o de trabajo. Fue construida con JavaScript moderno (ES6+) y cubre los 5 pasos del proyecto ABP: programación orientada a objetos, sintaxis ES6+, manejo de eventos del DOM, asincronía y consumo de APIs.

---

## Estructura del proyecto

El proyecto se compone de cuatro archivos que deben estar en la misma carpeta:

- **index.html** — La interfaz visual: contiene el formulario para crear tareas y la lista donde se muestran.
- **app.js** — Toda la lógica de la aplicación: clases, eventos, llamadas a la API y almacenamiento.
- **style.css** — Los estilos visuales, incluyendo el sistema de tema claro y oscuro.
- **README.md** — Este documento de referencia.

---

## Cómo ejecutar la aplicación

1. Descargue los 4 archivos y colóquelos en una misma carpeta.
2. Abra el archivo `index.html` con doble clic en cualquier navegador moderno.
3. Escriba una descripción en el formulario y haga clic en **＋ Agregar Tarea**.

No se necesita instalar nada ni configurar servidores. La aplicación funciona de forma local, salvo la función de importar tareas desde la API que requiere conexión a internet.

---

## Explicación paso a paso

### Paso 1 — Programación orientada a objetos (POO)

Se crearon dos clases utilizando la sintaxis `class` de ES6:

**Clase `Tarea`**: representa una tarea individual. Al crear una nueva tarea, el constructor genera automáticamente un identificador único, registra la fecha de creación y establece el estado inicial como "pendiente". Incluye métodos para cambiar el estado de la tarea (de pendiente a completada y viceversa) y para verificar si ya fue completada.

**Clase `GestorTareas`**: es la encargada de administrar la lista completa de tareas. Funciona como un controlador central que permite agregar tareas nuevas, obtener las tareas filtradas según su estado, cambiar el estado de una tarea específica y eliminar tareas de la lista. Internamente, almacena las tareas en un array y utiliza los métodos de la clase `Tarea` para las operaciones individuales.

---

### Paso 2 — Características de JavaScript ES6+

A lo largo de todo el código se utilizan las funcionalidades modernas de JavaScript. Se emplean `const` y `let` en lugar de `var` para declarar variables de forma más segura. Los template literals (cadenas con comillas invertidas) permiten construir el HTML de las tarjetas de tarea de forma legible, insertando valores dinámicos directamente. Las arrow functions simplifican la escritura de callbacks en métodos como `filter`, `map` y `find`. El destructuring se usa para extraer propiedades de objetos de forma directa, por ejemplo al recibir datos de la API. El spread operator permite combinar arrays de tareas sin modificar los originales. Las shorthand properties simplifican la creación de objetos cuando el nombre de la variable coincide con el nombre de la propiedad.

---

### Paso 3 — Eventos y manipulación del DOM

La aplicación responde a las acciones del usuario mediante los siguientes eventos:

**Evento `submit` en el formulario**: cuando el usuario envía el formulario (con clic o tecla Enter), se capturan los datos ingresados, se crea una nueva tarea y se limpia el formulario. Se usa `preventDefault()` para evitar que la página se recargue.

**Evento `keyup` en el campo de descripción**: cada vez que el usuario escribe o borra un carácter, se actualiza un contador que muestra cuántos caracteres lleva de los 120 permitidos. Si se acerca al límite, el contador cambia de color como advertencia.

**Evento `mouseover` en la lista de tareas**: se implementa delegación de eventos sobre el contenedor de la lista, detectando cuándo el mouse pasa sobre una tarjeta de tarea.

**Eventos `click` en botones**: los checkbox circulares permiten marcar una tarea como completada o pendiente, el botón de eliminar la remueve de la lista, y los filtros cambian la vista entre todas, pendientes o completadas.

La manipulación del DOM se realiza reconstruyendo el contenido de la lista completa cada vez que hay un cambio, usando `innerHTML` con template literals que generan el HTML de cada tarjeta.

---

### Paso 4 — JavaScript asíncrono

**`setTimeout`**: al agregar una tarea, el botón se deshabilita durante 2 segundos simulando un procesamiento. Una vez transcurrido el tiempo, la tarea aparece en la lista y se muestra una notificación de confirmación. Las notificaciones también usan `setTimeout` para ocultarse automáticamente después de 3 segundos.

**`setInterval`**: se utiliza en dos funcionalidades. El reloj de la barra superior se actualiza cada segundo mostrando la hora actual. Para las tareas que tienen fecha límite, se calcula y muestra una cuenta regresiva en tiempo real que indica cuántos días, horas y minutos faltan para el vencimiento.

**`clearInterval`**: cuando una tarea con cuenta regresiva se marca como completada o se elimina, se detiene su intervalo correspondiente para no consumir recursos innecesariamente.

---

### Paso 5 — Consumo de APIs y almacenamiento local

**Consumo de API con `fetch()`**: el botón "Importar desde API" realiza una petición GET a JSONPlaceholder, una API pública gratuita que devuelve tareas de ejemplo. La función usa `async/await` para esperar la respuesta de forma legible, y `try/catch/finally` para manejar errores de red o de servidor. Los datos recibidos se transforman en instancias de la clase `Tarea` y se agregan a la lista existente.

**Almacenamiento local con `localStorage`**: el botón "Guardar en navegador" convierte todas las tareas a texto JSON y las almacena en el navegador usando `localStorage.setItem()`. El botón "Recuperar guardadas" lee esos datos con `localStorage.getItem()`, los convierte de vuelta a objetos y reconstruye las instancias de `Tarea`. Esto permite que las tareas se mantengan aunque se cierre el navegador.

---

### Funcionalidad adicional — Tema claro y oscuro

La aplicación incluye un botón en la barra superior que permite alternar entre un tema claro (profesional, fondo blanco) y un tema oscuro (fondo oscuro, colores suaves). La preferencia del usuario se guarda en `localStorage`, por lo que al volver a abrir la aplicación se mantiene el último tema elegido. El cambio se implementa modificando el atributo `data-theme` del elemento `<html>`, y los estilos CSS responden a este atributo usando variables CSS.

---

## Validación de requisitos

Todos los requisitos del proyecto están implementados y funcionando: clases `Tarea` y `GestorTareas` con propiedades y métodos (Paso 1), uso de `const`/`let`, template literals, arrow functions, destructuring y spread operator (Paso 2), formulario con evento `submit`, contador con `keyup`, delegación con `mouseover` y manipulación dinámica del DOM (Paso 3), retardo con `setTimeout`, reloj y cuenta regresiva con `setInterval`, y limpieza con `clearInterval` (Paso 4), consumo de API con `fetch()` usando `async/await` y `try/catch`, y persistencia con `localStorage` (Paso 5).

---

## API utilizada

**JSONPlaceholder** — `https://jsonplaceholder.typicode.com/todos`

Es una API pública y gratuita que no requiere registro ni clave. Devuelve hasta 200 tareas de ejemplo en formato JSON, útiles para probar la aplicación.

---

## Tecnologías

- HTML5
- CSS3 (variables CSS, Grid, Flexbox, transiciones, tema claro/oscuro)
- JavaScript ES6+ (clases, async/await, fetch, localStorage)
- Google Fonts — Playfair Display + Source Sans 3
- JSONPlaceholder (API externa)
