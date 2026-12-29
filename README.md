<img src="assets/logo.png" alt="Firewall Rule Review" width="80">

# Firewall Rule Review

[![Release Version](https://img.shields.io/badge/version-2.4.0-blue.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20|%20macOS%20|%20Linux-lightgrey.svg)](#downloads)
[![Vendors](https://img.shields.io/badge/vendors-Palo%20Alto%20|%20Fortinet-red.svg)](#what-to-capture)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-green.svg)](EULA.txt)
[![Author](https://img.shields.io/badge/developer-Yash%20Nalawde-orange.svg)](#author)

---

Review a Palo Alto Networks or Fortinet firewall rulebase from an exported file, without connecting to the firewall. Open a PAN-OS brace-format configuration capture, a FortiOS configuration, or a CSV/XLSX policy export. The app lists every rule in evaluation order, flags risky access, unused and shadowed rules, scores the policy across five security domains with an evidence confidence figure, maps the results to nine compliance frameworks and writes a handover report. **A check that the file cannot answer shows Needs evidence**, so you can see what the review could not check.

[Downloads](#downloads) · [First review](#quick-start) · [Feature guide](#feature-guide) · [What to capture](#what-to-capture) · [Review alerts](#review-alerts) · [Compliance](#compliance) · [Reports](#reports) · [Support](#support)

![Policy review in dark mode with the rule list, risk markers and the selected rule's captured fields](assets/screenshots/policy-review-dark.png)

*Rules in v2.4.0 with a synthetic eight-rule Palo Alto test sample. The strip shows the review score and risk counts; the inspector on the right shows the findings and captured fields for the selected rule.*

> [!NOTE]
> **What's New in v2.4.0** (29 December 2026)
> - **The same file can give different results** than in 2.3.1. Compare before you rely on an earlier report.
> - **"Any" with a user, an application or a URL category**: a source user restricts source `any`. A named application, a URL category on the rule or a proven FortiGate allow-list restricts destination `any`.
> - **FortiGate backups**: the defaults a backup leaves out are read, so antivirus without an SSL profile now triggers ALT-THR-001.
> - **Damaged files**: damaged rules are left out and named.
> - **Reports**: a value the file does not show reads **Needs evidence**, not 0 or 100%. The PDF opens with a first page, and you can add your organization, engineer and logo.
> - **FortiGate**: internet services are read by name, and values with quotes inside are read whole.
> - **Updates on Linux and macOS**: the app can install them itself. The macOS update has not been tried on a real Mac.
> - **macOS** needs version 14 or later.
>
> **New in v2.3.1** (25 December 2026)
> - **Secrets in rule comments**: a password or key that follows its name, such as "password is" or "PSK is", is hidden in the app and in every report. Earlier versions could show it, so check reports you made before.
>
> See the full [Changelog](CHANGELOG.md) for complete release details.

<a id="feature-guide"></a>

## Feature guide

| If you want to… | Open this part of the app | What to look for |
| --- | --- | --- |
| Know which commands or exports to collect | **Evidence guide** | [Collection commands and CSV templates](#what-to-capture) |
| Review every rule in order with its risk | **Rules** | [Rule views, search and the rule inspector](#read-the-rule-list) |
| See what the scan flagged and why | **Review alerts** | [21 checks with observation, impact, remediation and verification commands](#review-alerts) |
| Map findings to a standard for an audit | **Compliance** | [Nine frameworks with finding, evidence gap and manual review states](#compliance) |
| Hand the result to a customer or auditor | **Reports** | [PDF, Word, Excel, Markdown, JSON and filtered CSV](#reports) |
| Open or close the side menu, change theme or scale | Title bar | [Appearance and scaling](#appearance-and-scaling) |
| Check what an upgrade changes | **About** | [Release history and incoming release notes](#updates) |

<a id="downloads"></a>

## Download and install

Choose the package for the computer **running the review**. Each package includes everything needed to run the app; no separate runtime, Python environment or web server is required. The firewall itself is never contacted.

By downloading or using Firewall Rule Review you agree to its [terms](EULA.txt).

| Platform | Package from the v2.4.0 release | How to start |
| --- | --- | --- |
| Windows x64 | [Setup wizard](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases/download/v2.4.0/FirewallRuleReview_Setup.exe) | Run the installer, then open **Firewall Rule Review** from Start. No administrator rights are needed. |
| Windows x64, portable | [ZIP](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases/download/v2.4.0/FirewallRuleReview-win-x64.zip) | Extract the ZIP and run `FirewallRuleReview.exe`. |
| macOS | [Apple Silicon](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases/download/v2.4.0/FirewallRuleReview-osx-arm64.tar.gz) · [Intel](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases/download/v2.4.0/FirewallRuleReview-osx-x64.tar.gz) | Extract the archive and move `FirewallRuleReview.app` into Applications. |
| Linux | [x64](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases/download/v2.4.0/FirewallRuleReview-linux-x64.tar.gz) · [ARM64](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases/download/v2.4.0/FirewallRuleReview-linux-arm64.tar.gz) | Extract the archive and run `./install.sh`, or run `./FirewallRuleReview` in place. See [Install on Linux](#install-on-linux). |

[All release packages and checksums](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases)

<a id="install-on-linux"></a>

### Install on Linux

1. Download the archive for your computer. Substitute `linux-arm64` below on ARM64.
2. Extract it and run the installer. No `sudo` is needed:

   ```sh
   tar -xzf FirewallRuleReview-linux-x64.tar.gz
   cd linux-x64
   ./install.sh
   ```

3. Start **Firewall Rule Review** from your applications menu, or run `firewallrulereview` (`~/.local/bin/firewallrulereview` if `~/.local/bin` is not in your `PATH`).

The program goes to `~/.local/share/firewall-rule-review`; the installer empties that folder before copying, so keep nothing of your own there. Settings and logs are kept in `~/.config/FirewallRuleReview`.

- **Update:** in the app, see [updates](#updates). By hand: extract the newer archive, run `./install.sh` again, then close and reopen the app. Your settings stay.
- **Uninstall:** run `~/.local/share/firewall-rule-review/uninstall.sh`. Your settings and logs stay.
- **For all users:** `sudo ./install.sh --system` installs under `/opt/firewallrulereview`, and `sudo ./uninstall.sh --system` removes it. Version 2.2.0 installed there, so update such an installation this way.

<details>
<summary>macOS first launch</summary>

The macOS packages are not notarized. On first launch, Control-click **FirewallRuleReview.app**, choose **Open**, then confirm. Later launches open normally.

</details>

### System requirements

| | Minimum |
| --- | --- |
| Windows | Windows 10 or 11, x64 |
| macOS | macOS 14 or later (the versions Microsoft supports for .NET 10), Apple Silicon or Intel |
| Linux | x64 or ARM64 distribution with an X11 desktop, or a Wayland desktop with XWayland |
| Display | 1280 × 720 or larger; 150% and 175% scaling are compensated automatically |
| Network | None for the review. Update checks use HTTPS to GitHub Releases. |

<a id="quick-start"></a>

## Run your first review

1. Open **Evidence guide** and collect the commands for your vendor ([what to capture](#what-to-capture)). To review a spreadsheet instead, choose **Save CSV template…** for the expected column headers.
2. In the header, enter a **site name** for the report, leave the vendor on **Auto-detect** (or choose **Palo Alto** or **Fortinet**), and choose **Open evidence…**.
3. Select the configuration or export: `.txt`, `.conf`, `.cfg`, `.log`, `.csv`, `.xlsx` or `.xlsm`. On Windows and macOS you can also drop the file on the page. The review runs locally. While it runs, the line under the page title says what the app is doing and offers **Cancel**.
4. Work through **Rules**, **Review alerts** and **Compliance**. Each list has a detail pane with the evidence and a **Copy** button.
5. Open **Reports** and export the formats you need.

If active rules have no hit counter, choose **Add hit counters…** and open a policy list export (CSV or XLSX with a Policy ID or Name column and a Hit Count column) or the saved output of PAN-OS `show rule-hit-count`. A FortiOS configuration holds no hit counters.

<a id="read-the-rule-list"></a>

### Read the rule list

**Rules** opens on **All rules**, which holds every imported rule in evaluation order. Use **Rule view** to switch to a focused list such as Any source, destination and service, Administrative services, Database and file-sharing services, Cleartext services, Shadowed, Reverse-direction duplicates, Zero hits or Disabled, and **Search rule fields** to filter by any value. **Export view…** saves exactly the rules on screen as CSV.

The inspector shows the selected rule's findings and every captured field. On the **Compliance** page, **Device configuration checks** lists the control-plane settings found in a full configuration backup (management timeout, banner, password policy, management ACLs, NTP, SNMP, log forwarding and zone protection).

> [!TIP]
> Shadowing is reported in two forms. **Redundant** shadowing means an earlier rule with the same action already covers the traffic. **Conflict** shadowing means an earlier rule with the opposite action wins, which is rated High because the later rule never takes effect.

<a id="what-to-capture"></a>

## What to capture

The app accepts a configuration capture with its command output, or a tabular policy export. A full configuration gives the most complete review: policy-only exports cannot show device hardening, so those checks are marked **Needs evidence**.

| Vendor | Input | What the review reads |
| --- | --- | --- |
| **Palo Alto Networks (PAN-OS)** | Brace-format configuration (`.txt`), or the **Policies → Security** CSV/XLSX export | Security rules in order, zones, addresses, users, applications, services, URL categories, profiles, log forwarding, Panorama targets, hit counts, plus system version, HA, NTP, management settings, password complexity, zone protection, SNMP and syslog. |
| **Fortinet (FortiOS)** | Configuration backup (`.conf`/`.cfg`), or the policy CSV/XLSX export | Policies per VDOM, interfaces, addresses, users and groups, services, security profiles, logging, hit counters from the policy CSV/XLSX export, plus firmware, HA, admin timeout, banners, password policy, trusted hosts, interface management access, NTP, SNMP, syslog/FortiAnalyzer, DoS and local-in policies. |

<details>
<summary>Palo Alto Networks CLI collection script</summary>

Set unpaginated brace output, collect operational status, then show the running configuration:

```text
set cli pager off
set cli config-output-format default
show system info
show high-availability state
show ntp
show rule-hit-count vsys vsys-name vsys1 rule-base security rules all
configure
show
exit
```

`configure` and `show` print the whole local configuration, with the addresses, address groups, services and service groups behind the names in the rules.

On a firewall managed by Panorama, `show` contains only the local configuration. Rules and objects pushed from Panorama are missing, and the review cannot see that. Capture the configuration on Panorama instead, without the `show rule-hit-count` line, and check that the file has a `readonly` part: it shows the parents of the device groups.

</details>

<details>
<summary>Fortinet FortiOS CLI collection script</summary>

```text
config system console
set output standard
end
get system status
get system ha status
show full-configuration system ha
show full-configuration system global
show full-configuration system password-policy
show full-configuration system admin
show full-configuration system interface
show full-configuration system ntp
show full-configuration system snmp sysinfo
show full-configuration system snmp community
show full-configuration system snmp user
show full-configuration log syslogd setting
show full-configuration log fortianalyzer setting
show full-configuration firewall DoS-policy
show full-configuration firewall local-in-policy
show full-configuration firewall policy
show full-configuration firewall security-policy
show full-configuration firewall address
show full-configuration firewall address6
show full-configuration firewall addrgrp
show full-configuration firewall addrgrp6
show full-configuration firewall vip
show full-configuration firewall vip6
show full-configuration firewall vipgrp
show full-configuration firewall vipgrp6
show full-configuration firewall service custom
show full-configuration firewall service group
show full-configuration firewall profile-group
show full-configuration firewall profile-protocol-options
show full-configuration firewall ssl-ssh-profile
show full-configuration webfilter profile
show full-configuration webfilter urlfilter
show full-configuration webfilter override
show full-configuration application list
```

The addresses, services and groups show what is behind the names in the policies. Without them, checks on those names show **Needs evidence**. A FortiOS version without one of the sections answers with an error, which does no harm.

For FortiGate hit counters use the policy list export or **Add hit counters…**.

The first three lines turn paging off, so no line is lost at a `--More--` prompt. FortiOS stores this setting for all administrators; `set output more` brings paging back. With VDOMs, run them and the `system` and `log` lines in `config global`, and the `firewall`, `webfilter` and `application` lines in every VDOM (`config vdom`, `edit <name>`). If you may not change the setting, page through to the end and compare the policy count.

</details>

<details>
<summary>CSV column headers</summary>

| Vendor | Expected header row |
| --- | --- |
| Palo Alto | `Name,Disabled,Source Zone,Source Address,Destination Zone,Destination Address,Application,Service,URL Category,Action,Profile,Options,Tags,Rule Usage Hit Count,Description,Negate Source,Negate Destination,Schedule,Source User,VSYS` |
| Fortinet | `Policy,Name,Status,From,Source,To,Destination,Service,Action,Security Profiles,Log,Hit Count,Description,VDOM,Schedule` |

A CSV or XLSX list needs only these columns: for Palo Alto `Name`, `Source Address`, `Destination Address`, `Service` and `Action`; for Fortinet `Name` or `Policy`, `Status`, `Source`, `Destination`, `Service` and `Action`. A missing column is read as unknown, and most checks that need it show **Needs evidence**. The Evidence guide names the exceptions.

Users are read from `Source User` or `User`. For Fortinet, `Users`, `Groups`, `User Groups` and `FSSO Groups` are read too. A list without a user column cannot show that a rule is limited to users.

</details>

A FortiOS backup leaves out settings that have their default. The app reads these defaults: no inspection profile, `ssl-ssh-profile no-inspection`, `logtraffic utm`, an admin timeout of 5 minutes and no login banner. The password policy default depends on the FortiOS version in the file.

Damaged or cut-off captures: a rule that lost lines is left out and named in the import notes, and a setting that is damaged counts as unknown. Damage that leaves complete lines and matching blocks cannot be seen.

> [!IMPORTANT]
> - Keep the configuration structure intact: braces (`{ … }`) for PAN-OS and `config … edit … next … end` blocks for FortiOS.
> - You may mask passwords and keys before import. Do not change addresses, masks, ports, zone names or rule actions.
> - A missing hit counter stays **unknown**; it is never counted as zero hits.

## Score and grade

Each review produces a 0–100 score and an A–F grade. With a full configuration the score is weighted across five domains; with a policy-only export the device-hardening share is redistributed.

| Domain | Full configuration | Policy export only |
| --- | :---: | :---: |
| Least privilege & access control | 30% | 35% |
| Threat prevention & encryption | 25% | 30% |
| Policy hygiene & optimization | 15% | 18% |
| Logging & forensic visibility | 15% | 17% |
| Device control-plane hardening | 15% | — |

Evidence confidence is reported alongside the score. The score is capped at **58** while there is a permit rule with any source, destination and service, and any permit rule lacks an inspection profile. Below 70% evidence confidence the score is capped at **79**, so the grade stops at C.

A source of `any` with a source user is not counted as any source. A destination of `any` with a named application, a URL category on the rule or a proven FortiGate allow-list is not counted as any destination. In the reports, a domain score that rests on a value the file does not show reads **Needs evidence**. The one exception is a name that could not be opened: the least-privilege score stays a number, and the reports say how many rules it counts as not open. The overall score, the grade and the score breakdown in the app are still worked out from what the file shows.

| Grade | Score | Rating |
| :---: | :---: | --- |
| **A** | 90–100 | Enterprise hardened |
| **B** | 80–89 | Good security posture |
| **C** | 65–79 | Moderate risk exposure |
| **D** | 50–64 | High risk exposure |
| **F** | 0–49 | Critical risk exposure |

<a id="review-alerts"></a>

## Review alerts

**Review alerts** runs 21 checks. Each one is **Triggered**, **Needs evidence** or **Pass**, and filters for type, severity and status can be combined. The detail pane gives the observation, affected rules, impact, recommended action, verification commands and the evidence the check needs.

![Review alerts in light mode with the alert list and the detail pane for the critical any-to-any check](assets/screenshots/review-alerts-light.png)

| ID | Severity | Alert type | Check | Needs from the file |
| --- | :---: | --- | --- | --- |
| ALT-NET-001 | Critical | Access scope | Permit rule with broad source, destination and service | Source, destination, service and users; on Palo Alto also application and URL category, on FortiGate the conditions and profiles when the file has them |
| ALT-NET-002 | High | Access scope | Any source address | Source address; users when the file has them |
| ALT-NET-003 | High | Access scope | Any destination address | Destination address; on Palo Alto the application and URL category; on FortiGate the conditions and profiles when the file has them |
| ALT-NET-004 | High | Access scope | Broad service selector | Service; on Palo Alto also application |
| ALT-NET-005 | High | Service exposure | Administrative service permitted (SSH, RDP, VNC, WinRM) | Service; on Palo Alto also application |
| ALT-NET-006 | High | Service exposure | Database or infrastructure service permitted (SMB, RPC, LDAP, SQL, Redis, NFS) | Service; on Palo Alto also application |
| ALT-NET-007 | High | Access scope | Wildcard zone or interface | Source and destination zone or interface |
| ALT-NET-008 | High | Access scope | Negated address match | Negation settings or columns |
| ALT-NET-009 | Medium | Access scope | Wide port range | Service, with its objects and groups; on Palo Alto also application |
| ALT-THR-001 | High | Traffic inspection | Inspection profile missing or excluded | Profile settings |
| ALT-THR-002 | High | Service exposure | Potential cleartext service (HTTP, Telnet, FTP, TFTP, SNMP, POP3, IMAP) | Service; on Palo Alto also application |
| ALT-THR-003 | Medium | Traffic inspection | Broad application or service match | Service; on Palo Alto also application |
| ALT-HYG-001 | Medium | Rule lifecycle | Possible rule shadowing | Rules in evaluation order with zones, addresses and services; on Palo Alto also application and URL category, on FortiGate the application and URL category conditions when the file has them |
| ALT-HYG-002 | Medium | Rule lifecycle | Zero-hit reverse-direction candidate | Hit counters, addresses and service |
| ALT-HYG-003 | Medium | Rule lifecycle | Active rule with zero recorded hits | Hit counters |
| ALT-HYG-004 | Medium | Rule lifecycle | Rule documentation missing | Description or comment |
| ALT-HYG-005 | Low | Access scope | Broad network prefix | Source and destination address |
| ALT-HYG-006 | Low | Rule lifecycle | Disabled rule retained in configuration | Rule status |
| ALT-LOG-001 | Medium | Logging | Limited policy logging evidence | Log settings |
| ALT-DEV-001 | High | Device hardening | Device configuration baseline | A full configuration |
| ALT-EVD-001 | Medium | Evidence quality | Rule usage counter unavailable | Hit counters |

A rule is judged by what is inside its objects and groups, also in groups inside groups, when the file defines them. All ranges of a rule are joined, and excluded members are taken out again:

| What a rule holds together | How it counts |
| --- | --- |
| Three quarters of all IPv4 addresses, or of the public IPv6 range `2000::/3` | Like `any` address |
| 90% of the TCP ports, or every UDP port from 1 to 65535 | Like `any` service |
| More than 1,000 TCP or more than 1,000 UDP ports | Wide port range, **ALT-NET-009** |

The finding names the rule, the group and the member that makes it wide, for example `'partners' › 'inner-group' › 'branch-users' (0.0.0.0–255.255.255.255)`. The checks for administrative, database and cleartext services look at the real ports. A name that such a file does not define, a definition that was cut, a group that contains itself and a group filled from outside the file, such as an external list or a tag filter, give **Needs evidence** with the name. A list, or a capture of the rules alone, defines no objects. There a name that states its ports, such as `tcp-1-4094`, is measured by its name, and a check that would pass although its rules use other names shows **Needs evidence** with the number of names that could not be opened. FQDN, country and MAC address objects cannot be counted but are limited by their kind. Shadowing still compares names and does not open groups.

**ALT-NET-002** does not list a rule that a source user restricts, and **ALT-NET-003** does not list a rule that a named application, a URL category on the rule, a FortiGate internet service or a proven FortiGate allow-list restricts. Both say how many rules they leave out, name them and give the reason. A named user or group counts, and so do `known-user` and `pre-logon`; an unclear value and the FortiGate group `SSO_Guest_Users` do not. Applications such as `unknown-tcp` or `incomplete` do not count either. When a listed rule has a web filter, application control or URL filtering profile that may limit it, ALT-NET-003 names the profile to look at. A FortiGate allow-list is not proven when traffic can pass the filter: with SSL exemptions or an SSL allowlist, a built-in `deep-inspection` profile that the file does not show, an administrator override of the web filter profile, a redirect to a proxy policy, or proxy-mode protocol options that leave out HTTP on port 80 or claim port 443 for it. The review does not judge the sessions that FortiGate lets through by default because it cannot inspect them, such as those with an unsupported cipher; nearly every profile does this.

<a id="compliance"></a>

## Compliance

**Compliance** maps the technical checks to nine frameworks. Every row is a **Finding**, **No finding**, **Needs evidence** or **Manual review**, and the detail pane lists the evidence, affected policies, next steps, required evidence and the framework source. **Framework totals** summarises each standard.

![Compliance in light mode with framework and status filters, the mapped checks and the control evidence pane](assets/screenshots/compliance-light.png)

| Framework | Version | Areas covered |
| --- | --- | --- |
| CIS Controls | v8.1 | Controls 3, 4, 8, 12 and 13 |
| NIST Cybersecurity Framework | 2.0 | Protect, Detect and Govern outcomes |
| NIST SP 800-53 | Rev. 5 | AC-4, SC-7, AU-2, AU-12, CM-3, CM-7, CA-7, SC-8, SC-13 |
| NIST SP 800-41 | Rev. 1 | Firewall policy, logging and management guidance |
| ISO/IEC 27001 | 2022 | Annex A network security, logging, monitoring, configuration and change |
| PCI DSS | v4.0.1 | Requirements 1, 2, 4, 10 and 12 |
| SOC 2 | Trust Services Criteria | CC6 logical access, CC7 operations, CC8 change management |
| HIPAA Security Rule | 45 CFR 164.308 and 164.312 | Access control, audit controls, transmission security |
| GDPR | Article 32 | Security of processing |

> [!NOTE]
> Framework mappings are advisory. A firewall export cannot prove organisation-wide compliance; applicability and compensating controls need an assessor's review. **No finding** means only that the check found no issue in the supplied evidence.

<a id="reports"></a>

## Reports

Open **Reports** to export the review. All formats are generated on your computer; Microsoft Office is not required. Recognised secrets are redacted from every format.

In the PDF, Word, Markdown and Excel reports, a count or domain score that the file cannot answer reads **Needs evidence**. A count of rules without profiles, hits, tags or logging says for how many rules the value is unknown. A list without a column for negation, users, schedules or other conditions keeps its scores, and a line under the scorecard says what they assume. The least-privilege score also stays a number when rules name objects that could not be opened. The same line then says how many rules those are, and that the score counts them as not open. The JSON file holds the numbers as the review worked them out. Names in other scripts need a font for that script on your computer to show in the PDF.

| Report | Format | Contents |
| --- | :---: | --- |
| PDF summary | `.pdf` | A first page with date, site, vendor, the result in figures, scores by area and linked contents; then coverage notes, review alerts, framework totals and the top 60 high and medium risk rules. |
| Editable Word report | `.docx` | Findings, supporting evidence, collection guidance and coverage notes, with editable headings and tables. |
| Excel workbook | `.xlsx` | Full rule inventory, category sheets, security alerts, compliance summary and evidence, command requirements and required evidence. |
| Markdown | `.md` | The technical report as text, also shown in the **Word and Markdown preview** with **Copy Markdown**. |
| JSON | `.json` | Structured results for further processing. |
| Filtered CSV | `.csv` | The rules matching the current category and search; an empty view exports the headers only. |

You can enter an **Organization** and **Engineer** and choose a logo (PNG or JPEG, up to 5 MB). They appear in the PDF, Word and Excel reports and are remembered. A save that fails leaves no half-written report.

<details>
<summary>Excel workbook sheets</summary>

| Sheet | Contents |
| --- | --- |
| `Dashboard` | Grade, score, domain scores, coverage notes and device checks |
| Category sheets | `Master Sheet`, risk levels, Quad-Any, Admin Ports, Lateral & DB Ports, Cleartext Protocols, Shadowed Rules, Bi-Directional Duplicates, Zero Hit Rules and other review categories |
| `Security Alerts` | All 21 checks with status, affected rules, impact and verification commands |
| `Compliance Summary` | Findings, evidence gaps and manual reviews per framework |
| `Compliance Evidence` | Each mapped check with its evidence and affected policies |
| `Command Requirements` | The vendor commands, mode and purpose from the Evidence guide |
| `Required Evidence` | Collection guide, CSV headers and parsing notes |

</details>

<a id="appearance-and-scaling"></a>

## Appearance and scaling

The menu button at the left of the title bar opens and closes the side menu. The theme button cycles **Dark** (default), **Light** and **System**, which follows the system theme. Zoom at any time with the title bar control or <kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd> and <kbd>Ctrl</kbd> + <kbd>0</kbd>; the default is automatic scaling for the display. The theme, zoom, site name, import vendor, organization, engineer and logo are remembered between launches.

## Screenshots

All screenshots use a synthetic eight-rule Palo Alto test sample.

| | Dark | Light |
| --- | --- | --- |
| Start page | ![Start page, dark](assets/screenshots/start-dark.png) | ![Start page, light](assets/screenshots/start-light.png) |
| Rules | ![Rules, dark](assets/screenshots/policy-review-dark.png) | ![Policy review, light](assets/screenshots/policy-review-light.png) |
| Review alerts | ![Review alerts, dark](assets/screenshots/review-alerts-dark.png) | ![Review alerts, light](assets/screenshots/review-alerts-light.png) |
| Compliance | ![Compliance, dark](assets/screenshots/compliance-dark.png) | ![Compliance, light](assets/screenshots/compliance-light.png) |
| Reports | ![Reports, dark](assets/screenshots/reports-dark.png) | ![Reports, light](assets/screenshots/reports-light.png) |
| About | ![About, dark](assets/screenshots/about-dark.png) | ![About, light](assets/screenshots/about-light.png) |

<a id="updates"></a>

## Review changes before upgrading

The app checks for a new release a few seconds after it starts. If one exists, an **Update vX.Y.Z** button appears in the title bar. Open **About** to read the release notes, or choose **Check for updates** at any time. **Release history** shows the installed release notes offline. A check or download that gets no answer ends with a message, and **Cancel download** stops a download. If an update was not installed, the app says so at the next start.

**Review update** opens a confirmation step. **Download and install** downloads the update for your system from this repository's releases, checks its size and SHA-256 checksum, closes the app, installs the new version and opens it again. Downloads from any other address are refused. Settings and logs stay.

- **Windows:** the installer must be a Windows program and runs without a window.
- **Linux:** the package is unpacked and checked in a private folder, then its own `install.sh` updates the installation in `~/.local/share/firewall-rule-review`.
- **macOS:** the package is unpacked and checked in a private folder, then **FirewallRuleReview.app** is replaced as a whole. This update has not been tried on a real Mac.

On Linux and macOS the old version is put back if the installation fails, and `update.log` in the logs folder says why. On Linux only a copy that `install.sh` put in `~/.local/share/firewall-rule-review` updates itself, and not when the app runs as root or your account cannot write there. For any other Linux copy, **About** shows the exact commands to run. On macOS, a copy your account cannot change, or one that runs from a temporary read-only place, is not changed, and **About** says what to do.

Version 2.3.1 and earlier cannot install updates on Linux or macOS, so install 2.4.0 by hand once. Updates on Linux ARM64 have not been tried.

## Privacy and safety

- The review is offline and read-only. The app never connects to a firewall and never changes the imported file.
- Imported files and generated reports stay on your computer. The app goes online only for the update check to GitHub Releases and for an update you choose to download.
- Pre-shared keys, SNMP communities and SNMPv3 keys, password hashes, server keys, private keys and API tokens are redacted from evidence panes, copied evidence and exports. In a rule comment they are found by their names: a secret without one, or used as a rule name, stays readable. Check reports for such secrets, internal addresses and names before sharing them outside your organisation.

<a id="support"></a>

## Get help

For a bug report, include the app version and platform from **About**, the vendor and input type, and a sanitized sample that reproduces the problem. **About → Open logs folder** opens the local logs. Remove internal addresses and names before posting. [Public issue tracker](https://github.com/LazyAutomatar/Firewall-Rule-Review/issues)

<a id="author"></a>

## Author, contributing, and license

Designed and engineered by **Yash Nalawde**, independent developer. Firewall Rule Review is distributed as closed-source freeware for personal and commercial use under its EULA. Redistribution of unmodified binary packages requires the accompanying EULA and attribution.

> [!TIP]
> **Want to contribute or access the source code?** Connect with Yash on [LinkedIn](https://www.linkedin.com/in/yash-nalawde) to request repository access or collaborator authorization.
>
> **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

[License agreement](EULA.txt) · [License terms](LICENSE.md) · [Releases](https://github.com/LazyAutomatar/Firewall-Rule-Review/releases) · [LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

Palo Alto Networks, PAN-OS, Fortinet and FortiOS are trademarks of their respective owners. This independent project has no affiliation with either vendor. Review findings support, but do not replace, a security assessor's judgement.
