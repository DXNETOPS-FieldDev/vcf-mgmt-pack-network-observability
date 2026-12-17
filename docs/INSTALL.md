# VCF Mgmt Pack for Network Observability 1.0.0: install and configure (PREVIEW)

Preview build 1.0.0.000013 (2026-12-15): **unsigned**, final EULA text pending. Start with the [README](../README.md).

## What it does
Brings AppNeta into VCF Operations: monitoring points, network paths (latency, round trip time, data loss, jitter,
capacity, status), each path's route as route networks in route order, and web paths (transaction times, availability,
status). Status alerts, links from each path into the AppNeta portal, and five dashboards.

## Requirements
- VCF Operations 9.1 or later (9.1 is the only version tested, and the pack declares 9.1.0 as its minimum).
- For each AppNeta organization to monitor, three values for the VCF Operations account:
    - its **Organization ID**, a number: in the AppNeta portal, hover over your user name at the top right (it shows
      *Organization ID*), or read it from the page address;
    - your **tenant host**: the AppNeta app server you use after signing in, for example `app-01.pm.appneta.com`. A
      company address such as `yourcompany.pm.appneta.com` usually only routes the sign-in through your own SSO, so use
      the app server name from your browser's address bar after you sign in;
    - an **API token** for that organization: in the AppNeta portal, **Settings (gear icon) > Manage Access Tokens**. A
      **View Only** token is enough: the pack only reads metrics and properties.
- The VCF Operations collector must reach the tenant over HTTPS (443). The pack trusts the certificate you accept when
  you add the account; it never turns certificate checks off.

## 1. Upload and install
**Coming from an earlier preview ("NetOps AppNeta Management Pack", builds 000008 or 000012)?** This build is the same pack
under its final name and a new internal identifier, so VCF Operations treats it as a different pack: nothing carries over.
Before installing it, delete your NetOps AppNeta accounts (Integrations > Accounts), then uninstall the NetOps AppNeta pack
(Repository). Its dashboards have the same names and IDs as this pack's, so **uninstall the old pack first**: uninstalling it
after this build is installed also removes this pack's dashboards (seen on our lab; installing a newer build brings them back).
Then install this build and add your accounts again; AppNeta history in VCF Operations starts again (AppNeta keeps its own).

1. **Operate > Administration > Integrations > Repository**, then **ADD**.
2. **BROWSE** and pick `vmware-DXNetOpsNetworkObservability-1.0.0-000013.pak`. Tick **Ignore the PAK file signature checking**
   (this preview is unsigned). Click **UPLOAD**, wait for "ready to install" (under a minute), and check the
   **Uploaded version** reads `1.0.0.000013`.
3. **NEXT**, answer **YES** to the unsigned-pack prompt, accept the EULA, **NEXT**.
4. Wait until every node shows **Applied and Cleaned (Completed)** (2 to 3 minutes on a 3-node cluster), then **FINISH**.
5. Check: the Repository tab lists **VCF Mgmt Pack for Network Observability, Version 1.0.0.000013**.

## 2. Add an account
**Integrations > Accounts > ADD ACCOUNT > VCF Mgmt Pack for Network Observability.**

| Field | Value |
|---|---|
| Name | anything, for example `AppNeta <tenant> org <id>` |
| AppNeta Organization ID | your AppNeta organization ID (a number). **It identifies the account and every object it creates; changing it later creates new objects.** |
| AppNeta Tenant Host | the AppNeta app server host name, no `https://` (for example `app-01.pm.appneta.com`; see Requirements); the field starts empty |
| Credential | a new **AppNeta Credential** with the **API Token** (a View Only token is enough) |
| Collector | your collector or collector group |

Advanced settings (all optional; the defaults suit most tenants):

| Field | Default | Meaning |
|---|---|---|
| Request Timeout (s) | 60 | per AppNeta request |
| Metric Window (min) | 15 | how far back each cycle reads samples (late samples are filled in) |
| Route Refresh (min) | 15 | how often routes are re-read |
| AppNeta Portal Host | the tenant host | host used for the links into the AppNeta portal |
| Private Cloud Edge | empty | where your private cloud ends on each route; empty = the last private hop before the first public one |

Accept the tenant's certificate when VCF asks (check its fingerprint). **VALIDATE CONNECTION** succeeds when the pack can
read the organization's monitoring points (it reports success or the error, not a list). **ADD**. If the account form shows
an error on the first try but the account appears in the list, check it on the first collection before adding it again.
Seen by a partner: an SSL error before the certificate is accepted (accept it, validate again), a 404 when the temporary
validation ID has expired (validate again), and a 500 after the account was created (the account works; keep it). See Known
limits, "First account".

## 3. Check it works
- Objects appear on the first 5-minute cycle; metrics from the second. Routes appear after the first route refresh.
- **Inventory:** AppNeta Organization > Monitoring Point > Network Path > Route Network, and Web Path under its monitoring
  point (and under its related network path).
- **Dashboards** (owner admin, for every user): AppNeta Executive Summary, AppNeta - Deployment Summary, AppNeta - Web Paths,
  AppNeta - Path Route, AppNeta - End to End. Allow about 15 minutes after the install for them to finish importing
  (hourglasses or "widget is not configured" until then).
- **Alerts:** see "Alerts" below. A path that is OK in AppNeta has none.
- **ACTIONS menu** on a network path or web path: "Open Network Path in AppNeta" / "Open Web Path in AppNeta" (the path page in the AppNeta portal; log in to AppNeta first if asked).

## Alerts
| Alert | Raised while AppNeta reports |
|---|---|
| AppNeta network path threshold violated | the path VIOLATED |
| AppNeta network path lost connectivity | CONNECTIVITY_LOST |
| AppNeta network path is not being monitored | FAILED (usually the monitoring point is offline) |
| AppNeta monitoring point is offline | the monitoring point not connected |
| AppNeta web path test is violated or failing | the web path VIOLATED, FAILED or PARTIAL_FAILURE |

They follow AppNeta's path status, which follows the path's Classic alert profile (see Known limits).
To turn one off, switch its alert definition off in your VCF policy (see Known limits, "Alert volume").

## Upgrade and removal
- Upgrade: install a newer PAK the same way; accounts and objects are kept.
- Removal: delete the accounts first, then uninstall the pack from the Repository tab. Done on our lab with an earlier
  preview: the pack and its dashboards were removed.

## Support
Questions, problems and feedback: open an issue in this repository's **Issues** tab.
