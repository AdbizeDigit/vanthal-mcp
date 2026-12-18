---
name: cobranza
description: Quién le debe plata a la empresa y a quién le debe ella, en Vanthal. Usar cuando el usuario pregunta por deudas, fiado, cuentas corrientes, facturas vencidas, a quién cobrarle primero o cuánto le debe a un proveedor.
---

1. Para la foto completa, llamá a `cuenta_corriente` con `action: "ver"` y sin nombre: devuelve todos los saldos y el total, de clientes y de proveedores.
2. Para un cliente o proveedor puntual, la misma herramienta con su nombre: devuelve sus renglones.
3. Mostrá los saldos de mayor a menor, con nombre, monto y antigüedad si está. Separá lo que le deben a la empresa de lo que debe la empresa.
4. Si pregunta a quién cobrarle primero, mostrale los saldos ordenados por monto y por antigüedad, y dejá que él decida. No le pongas puntaje ni calificación a ningún cliente.

Desde acá no se registran pagos ni se mueve la caja. Si el usuario dice que alguien pagó, explicale que el pago se anota en Vanthal, en Caja o en la cuenta corriente del cliente, así queda bien en la caja del día.
