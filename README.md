# VCF Mgmt Pack for Network Observability

Network observability from Broadcom, inside **VMware Cloud Foundation (VCF) Operations**.

> **Preview.** This build is **unsigned** (VCF Operations asks you to confirm it) and the final EULA text is pending.
> It is not yet on the VMware Marketplace. This first phase covers **AppNeta**; see [Delivered in phases](#delivered-in-phases).

## What is a VCF Operations management pack?

[VCF Operations](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/infrastructure-operations.html) is the operations console of VMware
Cloud Foundation: it monitors the health, performance and capacity of the private cloud, raises alerts, and offers
dashboards, views and reports. Out of the box it knows the VMware stack.

A **management pack** (VCF Operations also calls them *integrations*) extends that monitoring to a data source outside the
VMware stack ([Broadcom documentation](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/infrastructure-operations/extending-monitoring-capabilities/installing-and-configuring-management-packs-in-vcf-operations-from-vmware-marketplace/copy-of-about-vrealize-operations-management-packs.html)).
It is a `.pak` file that an administrator installs from the Repository tab. Once installed, the pack adds the source's
objects, metrics, properties and relationships to VCF Operations, together with alerts and dashboards for them. The value:

- **One console.** The team that runs the private cloud sees the health of systems outside the VMware stack (here, the
  network) in the console it already uses, without switching tools or logins.
- **The same tooling for everything.** The new objects get VCF Operations' own alerting, policies, dashboards, views,
  reports, history and search, and the team's existing processes (notifications, ticketing) apply to them too.
- **Shared facts across teams.** The infrastructure team and the team that owns the source look at the same objects and
  the same alerts, which shortens the "is it the network or the servers?" conversation.

## Why a network observability pack

When an application is slow, the cause is often in the network between users, sites, data centers and cloud services,
and much of that network is not visible from the infrastructure console. **Network Observability by Broadcom** covers both
sides: **DX NetOps** monitors the networks you own (device and interface performance, faults and root cause, topology),
and **AppNeta** monitors the paths across networks you do not own, such as the internet and cloud providers, with active
tests from monitoring points ([Broadcom documentation](https://techdocs.broadcom.com/us/en/ca-enterprise-software/it-operations-management/dx-netops/25-4/netops-value-drivers-and-use-cases/end-to-end-coverage.html)).

This pack brings that network view into VCF Operations, so the teams that run the private cloud can see network health,
network path performance and network alerts next to everything else they monitor, and open the network tool for the
details when they need them.

## Delivered in phases

| Phase | Outcome | What it covers | Status |
|---|---|---|---|
| **Phase I** | **User experience**: see beyond the private cloud | network paths across ISPs, the internet, SaaS and public cloud, and web application tests (from AppNeta) | **This release** (preview) |
| **Phase II** | **Compliance**: configuration and policy of the underlay | configuration drift and policy violations on the switches, firewalls and load balancers that carry your VCF hosts (from Network Configuration Management) | Planned |
| **Phase II** | **Infrastructure**: the physical fabric beneath the private cloud | device and interface performance, faults and root cause, and how devices connect (from DX NetOps: performance, fault, topology) | Planned |

Phase II is planned as an upgrade of this same pack, so the accounts and objects you set up in Phase I carry forward.

![How the pack works: data sources on the left, the management pack in the middle, VCF Operations on the right](docs/images/how-it-works.svg)

## What you get in Phase I

- **Objects:** AppNeta Organization > Monitoring Point > Network Path > Route Network, and Web Path (under its monitoring
  point and its related network path).
- **Network path metrics:** latency, round trip time, data loss, jitter, capacity and status. For paths tested in both
  directions (dual-ended paths), inbound and outbound separately.
- **Routes:** each path's current route, as the networks it crosses in order (grouped by AS), with the hops each network
  answered.
- **Web path metrics:** transaction time (network, server and browser parts), availability, HTTP status code, status.
- **Alerts** that follow AppNeta's own status: path threshold violated (naming the broken threshold and the measured value),
  lost connectivity, not being monitored, monitoring point offline, web path test violated or failing.
- **Links to AppNeta:** from a network path or web path, the Actions menu (labelled ACTIONS in VCF Operations) opens that
  path's page in the AppNeta portal.
- **Five dashboards** that work for every AppNeta organization you add (nothing in them is preset to one organization):
  Executive Summary, Deployment Summary, Path Route, End to End, Web Paths.

## Requirements

- VCF Operations **9.1** or later (9.1 is the tested version; the pack declares 9.1.0 as its minimum).
- For each AppNeta organization to monitor, three values for the VCF Operations account:
    - its **Organization ID**, a number: in the AppNeta portal, hover over your user name at the top right (it shows
      *Organization ID*), or read it from the page address;
    - your **tenant host**: the AppNeta app server you use after signing in, for example `app-01.pm.appneta.com`. A
      company address such as `yourcompany.pm.appneta.com` usually only routes the sign-in through your own SSO, so use
      the app server name from your browser's address bar after you sign in;
    - an **API token** for that organization: in the AppNeta portal, **Settings (gear icon) > Manage Access Tokens**. A
      Use a **View Only** (read-only) token: the pack only reads data.
- The VCF Operations collector must reach the tenant over HTTPS (443). The pack trusts the certificate you accept when you
  add the account; it never turns certificate checks off.

## Download

Download the `.pak` file and `SHA256SUMS.txt` from the [Releases page](https://github.com/DXNETOPS-FieldDev/vcf-mgmt-pack-network-observability/releases) (the newest build is at the top) to the same local folder. Before you upload the `.pak` to VCF Operations, run this in that folder to check that the file downloaded intact:

```
shasum -a 256 -c SHA256SUMS.txt          # macOS or Linux, in the download folder
certutil -hashfile <file>.pak SHA256     # Windows: compare with SHA256SUMS.txt
```

## Quick start

1. Read [Known limits](docs/KNOWN-LIMITS.md) once: it is short, and it says what has and has not been tested.
2. **Install:** VCF Operations > Administration > Integrations > Repository > **ADD**, pick the `.pak`, tick **Ignore the
   PAK file signature checking** (the preview is unsigned), upload, accept, and wait until every node shows *Applied and
   Cleaned*. Details: [Install and configure](docs/INSTALL.md).
3. **Add an account:** Integrations > Accounts > **ADD ACCOUNT** > *VCF Mgmt Pack for Network Observability*. Enter your
   AppNeta **Organization ID**, your **tenant host** (for example `app-01.pm.appneta.com`) and a credential with your
   **API token** (View Only, read-only). Accept the tenant's certificate when asked, then **VALIDATE CONNECTION**.
4. Wait two collection cycles (about 10 minutes) for objects and metrics, and about 15 minutes after the install for the
   dashboards to finish importing.

Coming from an earlier preview named *NetOps AppNeta Management Pack*? Uninstall it **before** installing this pack; see
[Install and configure](docs/INSTALL.md), section 1.

## Using it

| Dashboard | The question it answers |
|---|---|
| **AppNeta Executive Summary** | Is the network healthy, and what is broken right now? |
| **AppNeta - Deployment Summary** | What is deployed, and is it all reporting? |
| **AppNeta - Path Route** | How does one path perform, and which networks does it cross? |
| **AppNeta - End to End** | Is the delay inside your network or beyond it? |
| **AppNeta - Web Paths** | How are the web applications doing for users? |

From an alert to the cause: open the alert's object (for a violated path, the symptoms name the broken threshold, the
value measured when the violation began, and since when), then **ACTIONS > Open Network Path in AppNeta** for the full
picture in the AppNeta portal.

## Documentation

- [Install and configure](docs/INSTALL.md): install, account settings, checks, alerts, upgrade and removal.
- [Release notes](docs/RELEASE-NOTES.md): what the pack collects and shows, and what changed.
- [Known limits](docs/KNOWN-LIMITS.md): what it does not do yet, and what has and has not been tested.

## Feedback and support

Questions, problems and ideas: open an issue in this repository's [Issues](https://github.com/DXNETOPS-FieldDev/vcf-mgmt-pack-network-observability/issues) tab.
It helps to include your VCF Operations version, the pack version (Repository tab), and roughly how many network paths your
AppNeta organization has. Please never post API tokens, passwords or other credentials in an issue.

## License

The pack is provided under the end user license agreement it shows during installation (final text pending).
