# Dashboard Addon API

UBS can host dashboards for other NeoForge mods that depend on `ultimatebankingsystem`.

The goal is simple: addon mods do not need to start their own web server. UBS owns the Netty server, top dashboard navigation, left panel navigation, widget styling, route dispatch, and static asset serving.

Dashboard API baseline: `1.3.0`

## 1. Declare UBS as a dependency

In your addon `neoforge.mods.toml`:

```toml
[[dependencies.yourmodid]]
modId="ultimatebankingsystem"
type="required"
versionRange="[1.3.0,)"
ordering="AFTER"
side="BOTH"
```

UBS automatically detects loaded mods with this dependency. If your mod depends on UBS but does not register a dashboard, it appears in the top dashboard bar as a disabled button.

## 2. Register a dashboard

Call the dashboard API during common setup or another one-time server-safe init point:

```java
import net.austizz.ultimatebankingsystem.api.dashboard.DashboardDefinition;
import net.austizz.ultimatebankingsystem.api.dashboard.DashboardPanelDefinition;
import net.austizz.ultimatebankingsystem.api.dashboard.DashboardRegistrationResult;
import net.austizz.ultimatebankingsystem.api.dashboard.DashboardWidgetDefinition;
import net.austizz.ultimatebankingsystem.api.dashboard.DashboardWidgetType;
import net.austizz.ultimatebankingsystem.api.dashboard.UltimateBankingDashboardApiProvider;

DashboardDefinition dashboard = DashboardDefinition.builder("auctionaddon", "Auction Addon")
        .subtitle("Auction listings, bids, revenue, and moderation")
        .icon("AUC")
        .panel(DashboardPanelDefinition.builder("overview", "Overview")
                .subtitle("Live auction KPIs and alerts")
                .widget(DashboardWidgetDefinition.builder("kpis", DashboardWidgetType.KPI_GRID)
                        .title("Auction KPIs")
                        .dataProvider(context -> Map.of("items", List.of(
                                Map.of("label", "Active Auctions", "value", "18"),
                                Map.of("label", "Open Bids", "value", "64")
                        )))
                        .build())
                .build())
        .build();

DashboardRegistrationResult result = UltimateBankingDashboardApiProvider.get().registerDashboard(dashboard);
if (!result.success()) {
    // Log result.message()
}
```

## 3. Built-in widget payloads

Use built-in widgets first. They inherit the UBS dashboard style automatically.

### KPI grid

Widget type: `DashboardWidgetType.KPI_GRID`

Payload:

```json
{
  "items": [
    {"label": "Active Auctions", "value": "18", "hint": "Currently open auctions"},
    {"label": "Revenue", "value": "$42.5K"}
  ]
}
```

### Alert list

Widget type: `DashboardWidgetType.ALERT_LIST`

Payload:

```json
{
  "items": [
    {"tone": "warn", "message": "3 auctions are missing delivery storage."},
    {"tone": "info", "message": "Market refresh completed."}
  ]
}
```

### Table

Widget type: `DashboardWidgetType.TABLE`

Payload:

```json
{
  "columns": [
    {"key": "item", "label": "Item"},
    {"key": "price", "label": "Highest Bid"}
  ],
  "rows": [
    {"item": "Diamond", "price": "$1.20K"},
    {"item": "Netherite Ingot", "price": "$8.00K"}
  ]
}
```

### Key-value panel

Widget type: `DashboardWidgetType.KEY_VALUE`

Payload:

```json
{
  "entries": [
    {"label": "Tax Account", "value": "Central Bank"},
    {"label": "Settlement Mode", "value": "Automatic"}
  ]
}
```

### Output block

Widget type: `DashboardWidgetType.OUTPUT`

Payload:

```json
{
  "text": "Last settlement ran 42 seconds ago."
}
```

## 4. Widget actions

Register an action handler when a widget needs a server-side mutation:

```java
DashboardWidgetDefinition.builder("tools", DashboardWidgetType.ACTION_FORM)
        .title("Auction Tools")
        .actionHandler((context, body) -> {
            String action = body.has("action") ? body.get("action").getAsString() : "";
            if ("refresh".equals(action)) {
                // run your server-side refresh
                return DashboardResponse.ok(Map.of("ok", true, "message", "Auction cache refreshed."));
            }
            return DashboardResponse.badRequest("Unknown action.");
        })
        .build();
```

Action handlers run through the UBS web server. Keep mutations on the server thread and return JSON-safe maps, lists, strings, numbers, or booleans.

## 5. Custom iframe widgets

Use custom iframe widgets only when built-in widgets are not enough.

Register a static resource root:

```java
DashboardDefinition dashboard = DashboardDefinition.builder("auctionaddon", "Auction Addon")
        .resourceRoot(AuctionAddon.class, "/webadmin/auctionaddon")
        .panel(DashboardPanelDefinition.builder("advanced", "Advanced")
                .widget(DashboardWidgetDefinition.builder("custom_market", DashboardWidgetType.IFRAME)
                        .title("Market Explorer")
                        .iframePath("market.html")
                        .routeHandler((context, routePath, body) -> {
                            if ("/data".equals(routePath)) {
                                return DashboardResponse.ok(Map.of("rows", List.of()));
                            }
                            return DashboardResponse.notFound("Route not found.");
                        })
                        .build())
                .build())
        .build();
```

Your iframe file is served by UBS at:

```text
/ubs-admin/addons/auctionaddon/market.html
```

Your iframe can call addon routes under:

```text
/api/webadmin/addons/auctionaddon/routes/advanced/custom_market/...
```

Iframe widgets are sandboxed. They should not assume access to the parent page DOM.

## 6. Design style rules

For the standard UBS look:

- Use built-in widgets wherever possible.
- Keep panels dense and operational, not marketing-style.
- Use short panel titles and concise labels.
- Prefer tables for comparison and repeated rows.
- Prefer KPI grids for high-level numbers.
- Use warning/error tones only for actionable issues.
- Do not inject global CSS into UBS pages; iframe CSS stays inside the iframe.
- Match UBS spacing: compact controls, 8px radius for small UI, restrained color use.

## 7. Testing checklist

Before release:

1. Start Minecraft with UBS and your addon installed.
2. Enable the UBS web dashboard.
3. Open `/ubs-admin/`.
4. Confirm your mod appears in the top dashboard bar.
5. Confirm the top button is enabled after dashboard registration.
6. Confirm your left panels appear only when your mod is selected.
7. Confirm every widget loads data without console errors.
8. Confirm action handlers return clear errors for invalid input.
9. Confirm iframe widgets load from `/ubs-admin/addons/{modId}/...`.
10. Confirm your addon still works if the dashboard is disabled in UBS config.
