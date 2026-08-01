# Clase 2 — Interfaces avanzadas + Colecciones (List, Map, Set)

Proyecto de práctica sobre métodos `default` en interfaces y las colecciones `ArrayList`, `HashMap` y `HashSet`.

Se completaron los `TODO` pendientes en tres ejercicios:

- **`Agenda`** (implementa búsqueda con `HashMap`): se agregó `buscarPorNombre()` usando `contactos.get(nombre)`.
- **`ControlAsistencia`** (`HashSet`): se agregó `registrarAsistencia()` usando el valor de retorno de `Set.add()` para detectar carnets duplicados sin `contains()`.
- **`CatalogoProductos`** (`ArrayList`): se agregó `buscarPorCategoria()`, que recorre el catálogo con un for-each y devuelve una lista nueva con los productos que coinciden (comparando con `equals()`, no `==`).

El resto del proyecto (demos de interfaces default, ArrayList/HashMap/HashSet y el laboratorio de catálogo) ya venía resuelto como ejemplo
