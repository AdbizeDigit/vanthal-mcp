---
name: reposicion
description: Qué productos hay que reponer y a qué proveedor pedirlos, en Vanthal. Usar cuando el usuario pregunta por stock bajo, faltantes, qué comprar, cuándo se le acaba un producto o a qué proveedor le conviene comprar.
---

1. Llamá a `ver_reposicion`: con la venta diaria calcula los días de stock que quedan, el punto de pedido, la cantidad sugerida y el proveedor.
2. Si pregunta por un producto con talles o colores, usá `ver_variantes`.
3. Si quiere saber a quién le conviene comprar, usá `comparar_proveedores` (solo el dueño): muestra los productos que venden dos o más proveedores con el costo de cada uno.
4. Mostrá primero lo que se acaba antes, con los días que quedan y la cantidad sugerida.
5. Si el usuario conectó Vanthal con «consulta y carga» y pide armar el pedido, usá `armar_pedido_proveedor`. Deja las órdenes de compra en Borrador y el texto listo para mandar; no las manda ni las aprueba. Decile que las revise y las mande desde Vanthal.
