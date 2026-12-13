# UBS developer handbook

Build an addon for **UBS 2.2.0**, Minecraft 1.21.1, NeoForge and Java 21. UBS runs inside Minecraft. Your addon calls Java services on the server or contributes controls on the client.

**First integration** · [Set up dependencies](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/Developer-Integration-Tutorial) → [Run the store addon](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Examples) → [Read the source](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Example-Source)

**Existing integration** · [Migrate from 2.1.x](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Migration) · [Check units and failures](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Contracts) · [Build JavaDoc](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Examples#build-and-check-the-reference)

## Choose a service

Start with `net.austizz.ultimatebankingsystem.api.UltimateBankingApiProvider`. The method in the middle column returns the shared service. Each reference page lists exact overloads, parameter names, return types and related records. Use the page outline to jump to a type.

| I want to… | Call | Reference |
| --- | --- | --- |
| Read balances, send notifications, issue instruments or query prices | `get()` | [Finance methods](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Finance) · [Results and notifications](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Finance-Models) |
| Check readiness and discover installed features | `server()` | [Server and portfolios](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-General) |
| Inspect premises, staffing, rates or vault readiness | `banks()` | [Bank management](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Bank) |
| Manage shop participants, hours or ownership checks | `shops()` | [Shop management](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Shop) |
| Reconcile balances, retry a payment or settle escrow | `economy()` | [Economy and operations](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Economy) |
| Give a guild or company its own account | `organizations()` or `organizationAccounts()` | [Organizations, permissions and events](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Organization) |
| Read market quotes, verify a sale or record activity | `jobs()` | [Jobs](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Job) |
| Inspect sessions or subscribe to lifecycle events | `heists()` | [Heist API](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Heist) |

Use the [integration guide](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/Developer-API) for role tables, request recipes, escrow, career mechanics and placeholder tokens. Use the generated reference above when you need the exact Java declaration.

## Extend the interface

| Integration | Entry point | Where to start |
| --- | --- | --- |
| Add a PC app, file handler or desktop command | `PcAppRegistrationEvent`, `PcDesktopMenuEvent` | [PC tutorial](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/PC-App-API) · [PC reference](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Pc) |
| Prevent the UBS HUD from covering another mod | `HudReservationsEvent` | [HUD walkthrough](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Extensions) · [HUD reference](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-HUD) |
| Supply metadata to a dashboard host | `UltimateBankingDashboardApiProvider.get()` | [Dashboard walkthrough](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Extensions) · [Dashboard reference](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Dashboard) |
| Expand player placeholders or connect a scoreboard | `PapiPlaceholderBridge` | [Tokens](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/Developer-API#placeholders) · [Bridges](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Placeholder) |

## What counts as public

The reference includes public Java types under `net.austizz.ultimatebankingsystem.api` and its subpackages, including nested types, constructors, default methods, builders, record accessors and enum helpers. Inherited Java and Minecraft members belong to their defining libraries. The compiler-generated record equality and display methods appear with each record.

Visibility is broader than the supported addon contract. Use provider interfaces for normal integrations. Public implementation classes, [internal state adapters](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/API-Reference-Internal) and compatibility installers are documented for maintainers. Avoid constructing those services or caching mutable world objects. The [server integrations guide](https://github.com/PixelForgeMods/Ultimate-Banking-System-UBS/wiki/Server-Integrations) covers configuration outside Java.
