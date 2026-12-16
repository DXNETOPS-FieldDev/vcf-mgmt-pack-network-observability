# VCF Mgmt Pack for Network Observability: release notes

## 1.0.0 build 000013 (preview, 2026-12-15)
First public preview. Unsigned; see KNOWN-LIMITS.md. Requires VCF Operations 9.1 or later.

**Objects** (adapter kind `DXNetOpsNetworkObservability`): AppNeta Organization, Monitoring Point, Network Path, Route Network, Web Path.
Every object is identified by the AppNeta Organization ID plus AppNeta's own ID, never by name, so renames in AppNeta
keep the same VCF object and its history.

**Network paths:** latency, round trip time, data loss, jitter, capacity (inbound and outbound for dual-ended paths);
status level and readable state; active alert profile and a one-line violated threshold with the value measured when the violation began and when it was first seen; target,
ISP, protocol, description, tags; the route as route networks (by AS), each directly under its path with its position in the route and its answered hops; delay to and
beyond the private-cloud edge and the share beyond it.

**Web paths:** total, browser, network and server time, availability, Apdex, HTTP status code, test error and failure
detail, tags; linked under their monitoring point and their related network path.

**Organization counts:** paths OK, violated, connectivity lost, healthy percent, monitoring points offline or with
problem paths, web paths by state.

**Large organizations:** AppNeta lists are read in pages of 1000, up to 20,000 network paths and 20,000 web paths.

**Objects removed in AppNeta:** a monitoring point, network path or web path that AppNeta no longer lists in two collections in a
row is marked as no longer existing in VCF (its route networks with it), and VCF removes it after its Deleted Objects retention
(Global Settings). The pack retires nothing in a cycle where a list failed or reached the most the pack reads, or where AppNeta
lists nothing.

**Alerts:** network path violated, lost connectivity, not being monitored; monitoring point offline; web path violated or
failing (one alert across flips between those states). Each alert has a description and a recommendation.

**New name:** the pack is now "VCF Mgmt Pack for Network Observability" (adapter kind `DXNetOpsNetworkObservability`), the
name it keeps from now on. Earlier previews were "NetOps AppNeta
Management Pack" (adapter kind `NetOpsAppNeta`): VCF Operations treats the two as different packs, so remove the old one first and
add your accounts again (INSTALL.md); AppNeta history in VCF Operations starts again.

**Since build 000012:** route networks are no longer a chain (path, network 1, network 2, ...) but each sits directly under its
path, so no object is deeper than four levels (the old chain links are removed once, on the first collection after the upgrade);
the order stays in the Route Sequence metric. A route network that leaves its path's route for two collections in a row is marked
as no longer existing, so it no longer counts as an object without data (the "Objects are not receiving data" alert), and it comes
back as the same object if the route takes it again. Relationships are sent only when they change, with a full update after a
restart and once a day.

**Since build 000008 (in 000012):** the violated threshold keeps the value measured when the violation began and says since when
(for example `RTT > 100 ms (106.9 ms, violated since 2026-12-02 14:02 UTC)`), and route networks list
their hops without round trip times (each network's RTT is a metric), so these properties change only when the violation or
the route does. The twelve unused AppNeta alarm alert definitions and the
unused view "AppNeta Executive Summary - Path Alerts" are no longer shipped (if a copy of that view is still listed after the
upgrade, you can delete it from Views). Each metric sample is sent to VCF Operations once: every collection still reads the last
15 minutes from AppNeta to catch late samples, but sends only the ones not sent before.

**Links:** ACTIONS menu "Open Network Path in AppNeta" and "Open Web Path in AppNeta", to the path pages of the AppNeta portal
(the pages that show the Classic alert profile, which the alerts follow; the web path page opens on its Performance tab).

**Dashboards and views:** AppNeta Executive Summary, AppNeta - Deployment Summary, AppNeta - Web Paths, AppNeta - Path Route,
AppNeta - End to End, with 11 views. None is tied to one account.

**No replay mode (since build 000013):** earlier previews could play back a bundled demo snapshot with no network; this build has
no snapshot and no Replay setting, so an account always reads a live AppNeta tenant. The AppNeta Tenant Host field also starts
empty (it was pre-filled with an example tenant).
