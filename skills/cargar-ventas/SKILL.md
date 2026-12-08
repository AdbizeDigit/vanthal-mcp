---
name: cargar-ventas
description: Anotar en Vanthal una venta de mostrador, un turno, una tarea o una nota. Usar cuando el usuario pide registrar o anotar una venta, agendar un turno a un cliente, crear una tarea o un recordatorio, o dejar una nota en su sistema Vanthal.
---

Solo funciona si el usuario conectó Vanthal con el alcance «consulta y carga». Si las herramientas de carga no están, explicale que puede reconectar Vanthal y elegir ese alcance.

Antes de cargar, repetí en una frase lo que vas a anotar (producto, cantidad, precio, medio de pago, cliente o fecha) y cargá solo con lo que el usuario dijo. Si falta un dato que cambia el resultado, como el medio de pago o el precio, preguntalo.

- Venta: `registrar_venta`. Descuenta stock y suma el ingreso a la caja, o a la cuenta corriente del cliente si no pagó.
- Turno: `agendar_turno`. Rechaza turnos que se pisan; si pasa, ofrecé los horarios libres que da `ver_turnos`.
- Tarea propia o recordatorio: `crear_tarea`. Para asignarla a alguien del equipo, `asignar_tarea` con su id de `ver_equipo`.
- Nota: `crear_nota`.

Después, contestá con lo que devolvió la herramienta (por ejemplo, el número de venta) y recordá que se puede deshacer desde «Lo que hizo Lumi» en Vanthal.

Vanthal no saca plata de la caja, no anota gastos, no cobra con tarjeta, no factura, no borra ni aprueba nada desde un asistente. Si lo piden, se hace en vanthal.com.
