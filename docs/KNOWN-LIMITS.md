# VCF Mgmt Pack for Network Observability 1.0.0: known limits (PREVIEW)

Preview build 1.0.0.000013 (2026-12-15). Each item says whether it was seen in testing, reported, read from vendor material, or inferred.

## Release status
- **Unsigned preview.** VCF Operations asks you to ignore the signature check and confirm an unsigned pack. A
  Broadcom-signed build for the Marketplace listing will follow.
- **EULA pending:** the bundled EULA text will be replaced by the Broadcom text before the signed release.
- **Tested on VCF Operations 9.1** (one 3-node lab cluster), and 9.1.0 is the declared minimum. Reported running on
  **9.1.1**, and still working after upgrading VCF Operations to **9.1.2** (reported finding; not part of testing). Older
  versions are not tested; open an issue if you need one.
- Dashboards checked from one administrator login; other roles untested.
- **A live HTTPS connection to an AppNeta tenant works (reported finding, 2026-12):** VCF asked to accept the tenant's
  certificate and collection ran directly over HTTPS (4 monitoring points, 72 network paths, 59 web paths; collection about
  15 seconds of the 5-minute cycle). The test lab cannot complete TLS to AppNeta and reads it through a test relay (a
  setting this build does not have).
- **First account: errors seen while adding it (reported finding, 2026-12-02).** All three came while configuring the account,
  not installing the pack, and look like VCF Operations' own certificate and validation steps rather than the pack (inferred):
    - **SSL error** on the first Validate Connection, before the tenant certificate was accepted; validation and collection
      worked once the (fingerprint-checked) certificate was accepted.
    - **404** while completing the temporary validation and certificate exchange: the temporary validation ID had expired.
      Validate again.
    - **500** on the certificate-update request after the account was created: the account existed anyway and collected; no
      second account or reinstall was needed.

  If you see them, check the account in the list and its first collection before adding it again.

## Alerts follow AppNeta's Classic alert profiles
- The status alerts come from the path status AppNeta's v3 API reports, which follows the path's **Classic alert
  profile** (seen: a web path showed VIOLATED after 3 tests under its Classic profile while an Intelligent Alarms rule
  needed 4 of 5).
- **Intelligent Alarms (IA) violations are not shown.** AppNeta's API has no read call for a path's active IA alarms;
  IA alarms reach other systems only through AppNeta's webhook. A later release will add them once AppNeta's API offers
  a way to read them.
- **A tenant that uses IA only** reports its paths as Indeterminate in the v3 API (AppNeta team), which this pack shows
  as status Indeterminate with no alert. Few if any production tenants are IA only (AppNeta team).

## Alert volume
- All alert definitions ship turned on. One VCF alert per problem object: a site with an offline monitoring point raises
  "monitoring point is offline" and, for each of its paths, "network path is not being monitored"; violations can open and
  close often near a threshold.
- Alerts follow every path in the organization the account reads, including paths your VCF team does not own. If the
  organization monitors much more than this VCF environment, expect alerts the VCF team cannot act on; turn those alert
  definitions off in the policy (next item), or use an account for an organization that matches the environment.
- To quiet one, turn its alert definition off in your VCF policy (the policy's alert definitions, filter "AppNeta"; exact
  menu path to be confirmed in VCF 9.1), for example "AppNeta network path is not being monitored". The data, the
  dashboards and the other alerts keep working.
- "AppNeta web path test is violated or failing" is covered by unit tests; not yet seen raising in VCF in testing.

## Data
- **"Violated since" is when VCF Operations first saw the violation, in UTC.** AppNeta's API gives no violation start time,
  so the pack uses the first collection that saw it (within one 5-minute cycle of the VCF alert's Start Time). The pack keeps
  it in memory: after the adapter restarts (a pack install or upgrade, a collector restart or failover) an ongoing violation
  shows the first collection after the restart instead (read from the code; not yet seen on the lab).
- **Metrics are 5-minute samples** read each cycle over the last 15 minutes. VCF keeps the last value of a metric
  that stops arriving, so a path that stops reporting keeps showing its old value in some widgets.
- **Web path test error:** "Test Error" is filled only from AppNeta's error message (script timeouts, connection
  errors). A violation of an expected HTTP status code leaves it at None, because the API gives no detail for it (seen).
- **Hops are not objects.** Each route network lists its answered hops as text. Route networks sit directly under their
  path, with their order in the route as the Route Sequence metric: the Path Route table lists them in route order, but its
  relationship view sorts them by name (seen in testing).
- **Route networks come and go with the route.** A route network that is no longer on its path's route for two collections in
  a row is marked as no longer existing, so it does not count as an object without data; when the route takes it again it is the
  same VCF object with its history (seen in testing: 937 of 937 networks kept their VCF ID over 8.5 hours while several an
  hour left and returned). Once VCF has deleted it (Deleted Objects retention), a network that returns is a new object
  (inferred).
- **Relationships are sent when they change,** plus a full update after an adapter restart and once a day. A link removed by hand
  in VCF comes back at the next full update, not at once (inferred from the design; not tested).
- **"Before / beyond the private edge"** uses private address ranges unless you set Private Cloud Edge: a corporate WAN
  between VCF and the internet counts as "private" (by design). A route that stays private end to end (for example over
  HCX, a VPN or a private WAN) has no such edge, so its split is empty and its Private Edge Rule reads "No edge: private
  end to end"; setting Private Cloud Edge to the address of the hop you want as the edge gives those paths a split (read from
  the code; not yet seen on a private-only route).
- **Organizations with more than 1000 paths: paging tested only on a small organization.** The pack reads AppNeta lists in
  pages of 1000, up to 20,000 network paths and 20,000 web paths; beyond that the rest are missing, with a warning in the adapter
  log. Paging was tested with small pages on a 126-path organization (the same objects as one page), not yet on an organization
  above 1000 paths; about a quarter of AppNeta organizations are larger than 1000 (AppNeta team). The monitoring point list is
  one call and is treated as possibly cut off at 1000 monitoring points.
- **Large organizations may see routes update slowly.** Routes are one AppNeta call per path every 15 minutes, and AppNeta
  slows down callers that make many calls in a few minutes, so in an organization with thousands of paths some routes may be
  refreshed late (inferred from AppNeta's rate limit on the test organization; not seen on a large organization).
- **Objects removed in AppNeta leave VCF, with their VCF history.** The pack marks a monitoring point, network path or web path
  that AppNeta no longer lists in two collections in a row as no longer existing (its route networks with it; see above for a
  route network that only left its route), and VCF deletes it
  after its Deleted Objects retention (Global Settings; 168 hours in the test lab). AppNeta keeps its own history. Seen in testing: a
  deleted path and its web path were still in VCF after the first collection and left VCF search after the second (about 10
  minutes). The pack retires nothing in a cycle where a list failed or reached the most the pack reads.
- AppNeta answers HTTP 429 when called too fast; the pack backs off and retries, and keeps its own concurrency low.

## Not in this release
- AppNeta's own alarm notifications (Intelligent Alarms) in VCF. The VCF alerts in this release follow each path's
  AppNeta status (threshold violated, connectivity lost, not monitored, monitoring point offline, web path failing); see
  the alerts section of [Install and configure](INSTALL.md).
- Links between AppNeta paths and VCF objects (VMs, hosts, applications). Paths do not know which VM or application
  they serve; this needs your own tags or custom groups (VCF custom groups can match the path's Tags property).
- Hop-level matching to network devices.

## Dashboards
- The Executive Summary's alert list opens grouped by alert definition rather than as one flat list (seen; cause unknown).
- The alert detail pane has no link to AppNeta of its own; use the ACTIONS menu with the alert selected (seen).
- Name columns can open narrow; drag the column edge once (saved per user).
- Allow about 15 minutes after an install or upgrade before the dashboards fill (14 minutes seen on the 3-node lab).
