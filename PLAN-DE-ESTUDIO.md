# PLAN DE ESTUDIO — Python + Flask 📚

> Orden de conceptos a dominar. Cada bloque se completa SOLO cuando pasás la
> verificación (regla 2 de la Constitución). No es un índice rígido: si algo se
> atora, se parte. Si algo ya lo dominás, se salta con prueba.

---

## Cómo se usa

Cada bloque tiene:
- **Concepto**: qué vamos a entender.
- **Analogía**: cómo pensarlo sin jerga.
- **Verificación**: qué tenés que poder hacer/replicar para pasar.

---

## BLOQUE 0 — Preparar el terreno
**Concepto**: entorno de Python, `venv`, `pip`, ¿qué es Flask?
**Analogía**: el `venv` es una cocina privada para tu proyecto — las librerías de
adentro no ensucian (ni rompen) las de otros proyectos.
**Verificación**:
- Crear un entorno virtual y activarlo sin ayuda.
- Explicar con tus palabras qué es `pip` y para qué sirve un `venv`.

---

## BLOQUE 1 — Python, el idioma
Como ya viste JavaScript, acá va más rápido, pero Python tiene sus mañas.

### 1.1 Sintaxis y variables
- **Concepto**: tipos básicos (`int`, `float`, `str`, `bool`), variables, `print`.
- **Diferencia clave con JS**: acá **NO** hay `let`/`const`, y la **indentación** es
  parte del código (no es decorativa).
- **Verificación**: declarar variables, imprimirlas, y explicar por qué en Python
  la indentación importa.

### 1.2 Colecciones
- **Concepto**: `list`, `tuple`, `dict`, `set`. Compará con lo que ya sabés de JS
  (`array`, `Map`, `Set` — ¡vos ya usaste `Map` en Fundamentos!).
- **Verificación**: crear una lista de productos y un `dict` de precios, y recorrerlos.

### 1.3 Control de flujo
- **Concepto**: `if` / `elif` / `else`, `for`, `while`.
- **Diferencia clave con JS**: no hay llaves `{}`, la indentación decide qué está
  "adentro".
- **Verificación**: escribir una función que decida si un pedido es "pequeño",
  "mediano" o "grande" según la cantidad de ítems.

### 1.4 Funciones
- **Concepto**: `def`, `return`, parámetros con valor por defecto, funciones puras.
- **Verificación**: escribir una función `total_del_pedido` que reciba un carrito y
  devuelva el total.

### 1.5 Programación orientada a objetos
- **Concepto**: clases, objetos, métodos, `__init__`, `self`.
- **Analogía**: la clase `Producto` es el molde; cada hamburguesa concreta es un
  objeto salido de ese molde.
- **Verificación**: modelar `Producto` (nombre, precio) e instanciar varios.

### 1.6 Módulos e imports
- **Concepto**: dividir código en archivos, `import`, `if __name__ == "__main__"`.
- **Verificación**: separar tus clases/funciones en un archivo e importarlas desde otro.

### 1.7 Manejo de errores
- **Concepto**: `try` / `except`, leer el mensaje de un error.
- **Verificación**: hacer que una división por cero no rompa el programa, y explicar
  qué está pasando.

---

## BLOQUE 2 — Flask, la herramienta
Recién acá. No antes. Sin fundamentos de Python, Flask es humo.

### 2.1 HTTP: el idioma de la web
- **Concepto**: cliente-servidor, request-response, métodos (`GET`, `POST`).
- **Analogía**: el navegador es el cliente que "pide" (request) y el servidor
  "responde" (response). Es una conversación, no magia.

### 2.2 Primera app Flask
- **Concepto**: `Flask(__name__)`, `@app.route`, correr la app.
- **Verificación**: ver "Hola mundo" en tu navegador, explicar qué es una ruta y
  qué es un decorador.

### 2.3 Templates (Jinja2)
- **Concepto**: HTML dinámico, `{{ variable }}`, `{% for %}`, `render_template`.
- **Verificación**: mostrar una lista de productos en una página HTML.

### 2.4 Formularios y `POST`
- **Concepto**: recibir datos del usuario, `request`, `methods=["GET", "POST"]`.
- **Verificación**: un formulario que "pida" algo y lo muestre.

### 2.5 Sesiones (el carrito)
- **Concepto**: `session`, cómo Flask recuerda entre requests.
- **Verificación**: agregar y quitar productos del carrito.

---

## BLOQUE 3 — Persistencia (que no se borre todo)
### 3.1 Base de datos (SQLite)
- **Concepto**: tablas, filas, columnas, SQL básico, o SQLAlchemy.
- **Verificación**: guardar un pedido y volver a leerlo después de reiniciar la app.

### 3.2 CRUD
- **Concepto**: Create, Read, Update, Delete.
- **Verificación**: crear, listar, editar y borrar productos desde la app.

---

## Nota importante
Este plan NO es el proyecto. Es el **mapa de conceptos**. El proyecto (PLAN DE
EJECUCIÓN) es el vehículo: aprendemos cada bloque **aplicándolo** a la app de
comidas rápidas. Los dos van de la mano, sesión a sesión.
