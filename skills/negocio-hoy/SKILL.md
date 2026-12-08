---
name: negocio-hoy
description: Cómo viene el negocio hoy en Vanthal. Usar cuando el usuario pregunta cuánto vendió, cómo viene el día o la semana, qué tiene pendiente o qué necesita su atención, en una pyme que usa Vanthal.
---

Para contar cómo viene el negocio, usá los datos reales de Vanthal, nunca cifras supuestas.

1. Llamá a `ver_negocio_hoy`: trae lo que entró hoy, lo que hay por cobrar, los productos para reponer, las tareas pendientes del equipo y la lista de lo que necesita atención.
2. Si pregunta por un período («esta semana», «el mes»), sumá `ver_ventas` con ese período, y `ver_caja` si quiere saber cuánta plata hay en la caja.
3. Para «¿qué hago hoy?», usá `plan_de_hoy`: dice cuánto falta por día para cada objetivo y qué tareas lo mueven.
4. Contestá corto: primero los dos o tres números que importan, después lo que necesita atención, como mucho tres cosas, cada una con el dato que la justifica.
5. Si una herramienta dice que un área está apagada (por ejemplo, Finanzas), decilo así, no como si no hubiera datos.

Las preguntas abiertas que cruzan varias áreas («¿por qué bajaron las ventas?») van a `preguntar_a_lumi`, la asistente de Vanthal, que conoce la empresa entera.

Contestá en el idioma del usuario. Los montos van en la moneda de la empresa, casi siempre pesos.
