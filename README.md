# NutriGain-APP
FrontEnd desarrollado por Santiago Gordillo

NutriGain es una aplicación web frontend desarrollada en Angular que permite a los usuarios gestionar planes nutricionales de manera personalizada, seleccionando comidas según su tipo (desayuno, almuerzo, cena, snack) y revisando sus detalles antes de agregarlas a su plan.

### Tecnologías utilizadas

Framework: Angular
 (versión 16+).

### Lenguajes:
TypeScript (lógica de componentes y servicios).

HTML5 (estructura de vistas).

CSS3 (estilos base).

Gestor de paquetes: npm.

Control de versiones: Git + GitHub.

Almacenamiento local: localStorage para persistencia de datos en el navegador.

### Fake API (JSON Server)
El proyecto está desplegado en **Vercel** para acceso inmediato
Para simular el backend, se utiliza un archivo `db.json` que funciona como **API REST fake** gracias a [JSON Server](https://github.com/typicode/json-server).

### Funcionalidades:

Selección de tipo de plan nutricional.

Visualización de comidas agrupadas por tipo (desayuno, almuerzo, cena, snack).

Cada comida incluye imagen, nombre y botones para:

Detalles → muestra información extendida de la comida.

Agregar → añade la comida al plan.

Eliminación de comidas del plan seleccionado.

Persistencia en localStorage (el plan se mantiene al recargar la página).

### UI/UX

Diseño modular y escalable con componentes Angular.

Interfaz limpia y dinámica.

Navegación simple entre listas y detalle de comidas.

Posibilidad de ampliar el catálogo de comidas fácilmente (agregar más objetos al MealService).

