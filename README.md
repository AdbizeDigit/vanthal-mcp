# Vanthal MCP server

Remote MCP server for [Vanthal](https://vanthal.com), the AI business management platform for small and medium businesses in Latin America: counter sales, cash register, stock, customers and running accounts, appointments, team tasks and goals.

Connect it to Claude, ChatGPT, Cursor, VS Code or any MCP client and ask about your business with your real Vanthal data. If you allow it, the assistant can also log sales, appointments, tasks and notes.

Vanthal es el sistema de gestión con IA para pymes de Latinoamérica. Con este servidor MCP le preguntás a tu asistente de IA por tu negocio y te contesta con los datos reales de tu Vanthal.

- **Endpoint:** `https://vanthal.com/api/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 with PKCE and dynamic client registration, or a `Bearer vth_...` key created by the owner in Vanthal › Asistentes conectados
- **Scopes:** read only («consulta») or read and write («consulta y carga»), chosen by the owner when connecting
- **Official MCP Registry:** `com.vanthal/vanthal` (see [server.json](server.json))
- **Docs:** https://vanthal.com/docs/mcp

This repository holds the public listing of the server and the Claude plugin. The server itself is hosted by Vanthal; there is nothing to install or run.

## Connect

### Claude (claude.ai, Desktop, Cowork)

Settings › Connectors › Add custom connector › `https://vanthal.com/api/mcp`, then sign in with your Vanthal owner account.

### Claude Code

```
claude mcp add --transport http vanthal https://vanthal.com/api/mcp
```

Or install the plugin, which adds the connector plus skills and a command:

```
/plugin install vanthal --marketplace AdbizeDigit/vanthal-mcp
```

### ChatGPT

Settings › Apps & Connectors › Create, with the URL `https://vanthal.com/api/mcp` and OAuth.

### Cursor, VS Code, Windsurf and other clients

```json
{
  "mcpServers": {
    "vanthal": {
      "type": "http",
      "url": "https://vanthal.com/api/mcp"
    }
  }
}
```

Clients without OAuth can send the header `Authorization: Bearer vth_...` with a key from Vanthal › Asistentes conectados.

## Tools

**Read («consulta»)**

| Tool | What it does |
|---|---|
| `ver_negocio_hoy` | Today's summary: income, money owed, products to restock, pending team tasks |
| `plan_de_hoy` | For each active goal: how much is left per day and what in today moves it |
| `ver_ventas` | Sales for a period, by product, payment method or seller |
| `ver_caja` | Cash register status for the current shift and its movements |
| `ver_variantes` | Stock of a product that comes in variants (sizes, colors) |
| `ver_reposicion` | What to restock and from which supplier |
| `comparar_proveedores` | Products sold by two or more suppliers, with each cost and the best option |
| `cuenta_corriente` | Customer running accounts (write scope can add a charge; never records payments) |
| `simular` | What-if on real numbers: prices, costs, fixed expenses, closing days, volume. Only calculates |
| `ver_gestion` | Live records of the company's modules (stock, orders, jobs, courses) |
| `listar_registros` / `buscar_registros` / `ver_registro` | Customers, suppliers, orders and leads |
| `ver_turnos` | Appointments, free slots, a customer's history |
| `ver_mi_dia` | The owner's tasks, appointments and reminders |
| `ver_tareas_asignadas` / `ver_objetivos` / `ver_informe` | Team tasks, goals and weekly or monthly reports |
| `ver_equipo` / `quien_falta` / `ver_pulso_equipo` | Team members, absences, workload |
| `ver_envios` / `cotizar_envio` | Shipments and shipping quotes (nothing is booked) |
| `ver_llamadas` | Calls answered by Kora on the business phone, with summaries and who to call back |
| `buscar_marketplace` | Products and services from other companies in the Vanthal Ecosystem |
| `ver_avisos` | Alerts: prices behind inflation, overdue accounts, tax category limits |
| `estado_factura_electronica` | E-invoicing status (never issues invoices) |
| `ver_notas` | The owner's notes |
| `preguntar_a_lumi` | Open questions to Kora, Vanthal's assistant, limited to what the key allows |
| `search` / `fetch` | Search and read records, for clients that expect these two tools |

**Write («consulta y carga»)**

| Tool | What it does |
|---|---|
| `registrar_venta` | Records a counter sale or a quote |
| `guardar_registro` / `comentar_registro` | Creates or edits a customer, order or lead; adds a comment |
| `crear_tarea` / `asignar_tarea` / `avisar_avance` | Personal and team tasks |
| `agendar_turno` / `cambiar_turno` | Books, moves, confirms or cancels appointments |
| `armar_pedido_proveedor` | Drafts a supplier order with what to restock; never sends or approves it |
| `crear_evento` / `crear_nota` | Calendar events and notes |

## Safety

Through MCP Vanthal never withdraws cash, records expenses, charges cards, issues invoices, deletes records, approves anything, or edits Finance, HR, Legal or Management records. With write access it can record income only as part of a sale or an appointment (a counter sale, a deposit, or an appointment's payment), add a charge to a customer's account, move or cancel appointments, edit customer, order and lead records, and draft purchase orders without sending them. Everything written appears in Vanthal's activity log with an undo button, and the owner can revoke any connection in «Asistentes conectados».

## Examples

- «¿Cómo viene mi negocio hoy?»
- «¿Quién me debe plata y a quién le cobro primero?»
- «¿Qué tengo que reponer y a qué proveedor le pido?»
- «Anotá una venta de 2 cafés en efectivo»
- «Agendá a Laura el jueves a las 10 para corte»

## Claude plugin

The repository root is also a Claude plugin: the connector (`.mcp.json`), four skills (`negocio-hoy`, `cobranza`, `reposicion`, `cargar-ventas`) and the command `/vanthal:resumen`.

## Requirements and links

You need a Vanthal account (15-day free trial at https://vanthal.com).

- Privacy policy: https://vanthal.com/privacidad
- Terms: https://vanthal.com/terminos
- Documentation: https://vanthal.com/docs/mcp
- Support: contacto@vanthal.com

License: MIT (this listing and plugin).
