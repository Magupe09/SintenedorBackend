# PLAN DE EJECUCIÓN — Comidas Rápidas 🚀

> El roadmap del proyecto. Cada fase entrega algo **visible y funcional**.
> Ninguna fase se pasa por alto: se construye sobre la anterior.
> Cada fase se apoya en bloques del PLAN DE ESTUDIO (referenciados abajo).

---

## La app: ¿qué vamos a construir?

Una app de comidas rápidas con esta idea inicial (ajustable cuando quieras):

- Un **menú** con productos (hamburguesas, papas, bebidas...).
- Un **carrito** donde agregás y quitás productos.
- Un **pedido** que se envía y queda **guardado**.
- Un **panel admin** (fase avanzada) para crear/editar/borrar productos.

Nada de esto está tallado en piedra. Es el MVP para aprender. Lo refinamos juntos.

---

## FASE 0 — Setup (BLOQUE 0)
**Objetivo**: proyecto creado, entorno listo, "Hola mundo" en pantalla.
- [ ] Crear estructura de carpetas.
- [ ] Crear y activar `venv`.
- [ ] Instalar Flask con `pip`.
- [ ] Correr la app y ver "Hola mundo".
- ✅ **Salida**: URL andando en tu navegador + podés explicar qué es el `venv`.

---

## FASE 1 — Menú estático (BLOQUES 1.1 → 1.4)
**Objetivo**: tu primera lógica en Python puro, sin Flask todavía.
- [ ] Modelar productos con un `dict` o lista de `dict`.
- [ ] Escribir funciones: agregar, listar, calcular total.
- [ ] Probar todo por consola (`print`).
- ✅ **Salida**: un "menú" funcionando por consola + funciones replicadas por vos.

---

## FASE 2 — Menú en la web (BLOQUES 2.1 → 2.3)
**Objetivo**: el menú pasa de la consola al navegador.
- [ ] Primera ruta Flask.
- [ ] Pasar el menú a un template.
- [ ] Mostrar los productos en HTML.
- ✅ **Salida**: el menú se ve en el navegador.

---

## FASE 3 — Carrito (BLOQUE 2.5)
**Objetivo**: poder agregar y quitar productos, y ver el total.
- [ ] Entender `session`.
- [ ] Botón "agregar" en cada producto.
- [ ] Página del carrito con total.
- ✅ **Salida**: agrego productos, los veo, calcula el total.

---

## FASE 4 — Hacer el pedido (BLOQUES 2.4)
**Objetivo**: el carrito se convierte en un pedido.
- [ ] Formulario de checkout (nombre, dirección, etc.).
- [ ] `POST` para enviar el pedido.
- [ ] Confirmación en pantalla.
- ✅ **Salida**: un pedido que "se envía" y muestra confirmación.

---

## FASE 5 — Persistencia (BLOQUE 3.1)
**Objetivo**: que los pedidos no desaparezcan al reiniciar.
- [ ] Conectar SQLite.
- [ ] Guardar un pedido.
- [ ] Leer pedidos guardados.
- ✅ **Salida**: reinicio la app y mis pedidos siguen ahí.

---

## FASE 6 — Panel admin (BLOQUE 3.2)
**Objetivo**: CRUD de productos desde la app.
- [ ] Crear producto.
- [ ] Listar productos.
- [ ] Editar producto.
- [ ] Borrar producto.
- ✅ **Salida**: gestiono el menú sin tocar el código.

---

## FASE 7 — Pulido (opcional, cuando lo pidas)
**Objetivo**: que se vea y se sienta bien.
- [ ] Estilos (CSS).
- [ ] Validaciones (que no se pueda pedir con carrito vacío).
- [ ] Manejo de errores más robusto.
- ✅ **Salida**: una app presentable.

---

## Reglas del roadmap

1. **Una fase a la vez.** No se salta de la 1 a la 4.
2. **Cada checkbox se tilda cuando VOS podés replicar lo que se hizo.**
3. Si una fase se atora, se parte en sub-pasos. No se abandona.
4. Al final de cada fase, actualizamos este archivo juntos (tildamos lo hecho).

---

## Estado actual

- Fase actual: **0 — Setup**
- Próximo paso: crear la estructura y el entorno virtual.
