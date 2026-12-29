# Changelog

Changes for Firewall Rule Review are tracked independently from the other network applications.

## [Unreleased]

## [2.4.0] - 2026-12-29

The same file can give different alerts and scores than in 2.3.1. Compare the results before you rely on an earlier report.

### Results that change

#### Objects and groups
- Addresses, services and groups are opened, also groups in groups, when a FortiGate or Palo Alto configuration defines them. A group that holds nearly every address or port counts like `any`, whatever its name is. The finding names the group and the member that makes it wide, and what a FortiGate group on the way leaves out. The reports name them too.
- New check **ALT-NET-009**, Wide port range, Medium: more than 1,000 TCP or UDP ports in one rule. It also lowers the least-privilege score. In a list without object definitions, a name that states its ports, such as `tcp-1-4094`, is measured by its name.
- 90% of the TCP ports now count like every port, and three quarters of the IPv4 addresses like every address, also when several ranges or a rule itself give them.
- The checks for administrative, database and cleartext services look at the ports behind a name.
- On Palo Alto, `unknown-tcp`, `unknown-udp`, `unknown-p2p`, `incomplete` and the like are no named application, so they no longer narrow a broad or wide service.
- **ALT-NET-004** and **ALT-NET-009** name the rules they leave out because a named application limits the service.
- **ALT-HYG-005** also lists objects with more addresses than a /16.
- A name the file does not define, a cut definition or a group that contains itself gives **Needs evidence** with the name, no longer a pass.
- In a file without object definitions, a network check that would pass although its rules use names nobody can open shows **Needs evidence** once, with the number of such names. No single rule is marked, and scores do not change for it.
- A FortiGate group that leaves out a name nobody can open gives **Needs evidence** when that name decides the result.
- FortiGate `service-negate` and negated addresses are measured as everything except the named ones, IPv4 and IPv6 each by itself. In Panorama this is worked out for each object a name stands for.
- The least-privilege score stays a number when rules name objects that could not be opened. The reports say how many rules those are and that the score counts them as not open.

#### Source or destination "any"
- A source user now restricts a source of `any`. A named user or group counts, and so do `known-user` and `pre-logon`. On FortiGate these are the `users`, `groups` and `fsso-groups` of the policy.
- A named application or a URL category on the rule restricts a destination of `any`. On FortiGate these are the applications, application categories, application groups and URL categories of the policy, and a named internet service.
- A FortiGate web filter or application control profile restricts a destination of `any` only when the file proves that it blocks everything it does not name. The file must show the whole profile and its table, and for a web filter the services must be HTTP and HTTPS alone. Otherwise the rule is reported, and the alert names the profile to look at. A URL filtering profile on Palo Alto is no condition of the rule and does not restrict it.
- Each restricts only its own side. A user does not restrict the destination, and an application or a category does not restrict the source.
- A broad service is no longer excused by a URL category. Only a named application on a Palo Alto rule limits it.
- Only a clear name restricts. An empty value, `none`, `unknown`, `not applicable`, `not set`, `disabled` or a list with `any` does not. `SSO_Guest_Users` on FortiGate, the applications `unknown-tcp`, `unknown-udp`, `unknown-p2p`, `insufficient-data`, `incomplete` and `not-applicable`, the categories `unknown`, `not-resolved` and unrated, and `high-risk`, `medium-risk` and `low-risk` together do not restrict either.
- A CSV or XLSX list without a user column still reports a source of `any`, and says that users were not in the file. A Palo Alto list without a URL category shows **Needs evidence** for a destination of `any`, unless the rule names an application.
- A FortiGate policy with an application or URL category condition no longer counts as covering a later policy without it.
- This applies to alerts, rule findings, risk levels, rule views, the score and control NET-01. The alerts and the control name the rules they leave out, each with its reason.

#### FortiGate settings that a backup leaves out
- A policy without `utm-status enable` and without profiles has no inspection. A policy without `ssl-ssh-profile` has `no-inspection`, so **antivirus without an SSL profile now triggers ALT-THR-001**.
- A policy without `logtraffic` logs security events only, so ALT-LOG-001 reports it.
- A backup without `admintimeout` uses 5 minutes, and a login banner that is not set counts as off. A full capture without an `admintimeout` line stays unknown.
- A missing password policy setting takes the default of the FortiOS version named in the file: off up to 7.6.4, on with length 12 from 7.6.5. For another version it stays unknown.
- Policies with profiles but no `utm-status enable` show unknown inspection.

#### Damaged and cut-off files
- An intact FortiGate backup with VDOMs no longer shows a note about missing `next` or `end` lines. A backup that lists a VDOM without settings for it, or that lost the name of a VDOM, now shows one.
- **Damaged rules are left out and named** in the import notes. This covers Palo Alto rules that are cut off or that lost lines, and FortiGate entries where lines between two policies are missing. Earlier versions could review them with default values.
- A FortiGate setting that is damaged, or that may be part of a comment, counts as unknown. It is not read as a fact or as a default.
- A Palo Alto capture that is cut off in its first rule is refused. A damaged rulebase says nothing about its cleanup rule.
- A second, complete capture behind a cut one is read.

#### Internet services, shadowing and quotes (FortiGate and both)
- A FortiGate policy that names an internet service as its source or destination now shows that name on its side. Before, the address and service read as unknown, and one such policy could withhold the scores of the whole report. A damaged, empty or missing name stays unknown. A negated internet service counts as a negated match.
- A policy with a condition that the app cannot compare, such as an internet service, is now checked for shadowing. It is reported as shadowed only when an earlier rule without such a condition takes every service and covers its addresses. Where an earlier rule may cover it, ALT-HYG-001 names it and is not a pass.
- A rule never has a lower risk than its own highest finding, on both vendors. Before, some findings did not count for the risk, so such a rule could count as Low, and the PDF, Word and Markdown reports could leave it out of their list of rules. Scores and grades do not change for it.
  - A rule that an earlier rule covers completely is **High** when the earlier rule has the opposite action, so the later rule never takes effect, and at least **Medium** when it has the same action.
  - A permit rule with zone or interface `any`, or with a network larger than a /16, is at least **Medium**.
- A FortiGate value with quotes inside, in a comment or a name, is read as one value. Before, it was split, and an address such as `Not "for" all hosts` could count as `all`.

#### Missing values
- A CSV or XLSX address or service cell that holds only quotes or signs, such as `''` or `--`, is unknown.
- **ALT-DEV-001** passes only when the file answers every device check. A partial FortiGate capture shows **Needs evidence** and names what is missing.
- An empty Palo Alto Description gives the same answer everywhere: the rule is undocumented. A missing column needs evidence.
- A FortiGate negation that cannot be read no longer lets **ALT-NET-008** pass. It shows **Needs evidence** and names the policy.
- The Palo Alto rule usage words **Used** and **Partially Used** count as used.

#### Palo Alto reading
- The target firewalls of a Panorama rule are read. A rule is compared for shadowing only with rules for the same target, so some shadow findings disappear.
- Every interface management profile with open SSH or HTTPS counts, also beside a safe one. An empty permitted address list and a `/0` network permit every address.
- Hit counters of rules with a number in their name are read correctly. A counter line is read only when the number is followed by `-` or by timestamps.

#### Reports
- A value the file does not show is written as **Needs evidence**, not as 0 or as 100%. This applies to counts such as zero-hit and unlogged rules, and to the domain scores for least privilege, threat prevention, policy hygiene and logging.
- A count of rules without profiles, hits, tags or logging says for how many rules the value is unknown.
- A domain score is withheld only when a value it reads is unknown and could change it. A file without hit counters gets no hygiene score.
- A list without a column for negation, users, schedules or other conditions keeps its scores. A line under the scorecard says what they assume, for example that no rule negates its source or destination.
- A Palo Alto list without a URL Category column gets no hygiene score. Least privilege and threat prevention are withheld too where a rule with application or destination `any` needs the category.
- The overall score, the grade, the JSON file and the score breakdown in the app still use the numbers as before.

### Fixed
- A failed or slow update check shows a message. It no longer closes the app.
- A download that stops arriving ends with a message.
- A **Copy** button that cannot reach the clipboard says so. It no longer closes the app.
- **Review alerts** and **Compliance** show the details of the first entry again after a file was opened or reloaded on another page. Before, nothing was selected and the details stayed empty.
- **Compliance** keeps its table of checks when **Framework totals** or **Device configuration checks** is open. The page scrolls, and both sections show all of their rows.
- At 130% in a window 1280 wide the app fits the width and needs no scroll bar at the bottom.
- Risk and severity sort by their meaning, and hits as numbers. Holding Ctrl+O opens one file window.
- A table keeps the column it is sorted by when a filter, a search or another file changes its rows.
- The text of a notice no longer touches its buttons or its lower edge.
- After a failed or canceled open, the notice names the file still on screen. **Reload** then reads that file again, and tries the other one only when no file is on screen or after you choose another vendor.
- A report file is named after the site in the report, not after a name typed later.
- High and medium risk rules with an unknown status are in the priority list of the PDF, Word and Markdown reports.
- The Excel dashboard counts undocumented FortiGate rules.
- Rule names with Markdown characters stay as they are in Markdown and Word reports.
- Reports are written for names that hold control characters or other scripts. The PDF uses fonts of your computer for those scripts.
- Excel keeps a leading apostrophe.
- The tag count shows **Not read** for FortiGate.
- A save that fails leaves no half-written report.
- A FortiGate hit counter is asked for as a policy list export. The guide no longer names a CLI command whose output the app does not read, and it says which columns a list needs.
- The FortiGate collection script and commands also collect the addresses, services, groups and profiles that the review opens. Before, a capture made with them gave **Needs evidence** for every group. The guide says which lines belong to a VDOM, and what a capture of Panorama or of a firewall managed by it shows.
- Badges can be read in both themes, and tables use the same text size as the text around them.
- A small window scrolls, so every button and menu entry stays in reach, and the scroll bars of the window cover none of them. Table rows end above the scroll bar, and the Evidence guide columns keep their width.
- Page content lines up with the page title, the start box is the same on every page, and notices without buttons have no empty strip.
- The theme button reads **Dark**, **Light** or **System**, and Light shows a sun.
- The title bar leaves room for the window buttons of macOS, and a double click maximizes the window.
- Linux no longer offers to drop a file on the window, which it cannot do there.
- A link or folder that cannot be opened shows a message with the address. A release without a package for your system says so.
- Settings and logs are kept in your own folder even when it does not exist yet.
- On Linux the installer refreshes the icons and names the window in the menu entry, so the desktop shows the app icon.

### Added
- The PDF opens with a first page: date, site and vendor, the result in figures, the score by area and contents with links and page numbers.
- An optional organization, engineer and logo on **Reports**. They appear in the PDF, Word and Excel reports and are remembered. The logo is a PNG or JPEG of up to 5 MB.
- A **Cancel download** button on **About**.
- At the next start the app tells you when an update was not installed.

### Updates inside the app on Linux and macOS
- **Download and install** on **About** downloads the package for your computer, checks its size and SHA-256 checksum, unpacks it in a private folder and checks that it holds the app for your system. The app closes, installs it and opens again. When the installation fails, the old version is put back and `update.log` in the logs folder says why.
- On Linux a copy updates itself when `install.sh` put it in your own `~/.local/share/firewall-rule-review`, your account can write there and the app does not run as root. A copy installed for all users, or run from another folder, shows the exact commands to run instead.
- On macOS the app replaces `FirewallRuleReview.app` when your account can change it. If it cannot, **About** says what to do.
- **The macOS update has not been tried on a real Mac.** Linux ARM64 has not been tried either.
- 2.3.1 and earlier cannot install updates on Linux or macOS. Install 2.4.0 by hand once.

### Changed
- macOS needs version 14 or later.
- The status bar at the bottom is gone and the page uses its room. Results and problems appear as notices, and the line under the page title shows what the app is doing, with **Cancel**.
- On Linux the minimize, maximize and close buttons are in the title bar of the app. The second bar of the desktop above it is gone.

## [2.3.1] - 2026-12-25

Installing this update means you agree to the new terms: https://github.com/LazyAutomatar/Firewall-Rule-Review/blob/main/EULA.txt

If a rule comment in your files holds a password or key, check reports you made with an earlier version: they can show it.

### Fixed
- A password or key that follows its name in a rule comment is hidden in the app, in copied evidence and in every report. Earlier versions left some forms readable, such as `password is …`, `PSK is …`, and in CSV imports also `key=…` and `pre-shared key: …`.
- A column of a CSV or XLSX list that is named after a secret, such as Password, Token or SNMP Community, is hidden too.
- Names of secrets in German, French, Spanish, Portuguese, Dutch and Italian, and logins inside links such as `https://name:password@host`, are recognised too.
- A text that takes too long to search for secrets is hidden instead of stopping the review.

### Good to know
- Secrets are found by their names. A secret without such a name, a plain word right before the name, and a secret used as a rule name stay readable, so check a report before you share it.
- A harmless comment that uses a word such as "key", "token" or "password" can lose the words after it, such as "SSH keys only, no passwords", or be hidden completely, such as "VPN to FW-BRANCH01 (PSK)". A harmless column such as "Key Contact" can be hidden too.
- A secret that is named only "PIN" or "login" is not recognised yet.

### Changed
- The single program file (`FirewallRuleReview.exe` on its own) is no longer offered for download. The ZIP replaces it.
- The terms have a new section on third-party parts and Microsoft .NET. Every package carries the terms and the third-party notices.
- The app has a new logo.

## [2.3.0] - 2026-12-25

The same file can give different results than in 2.2.0. Where 2.2.0 passed a check without proof, or missed an open rule, 2.3.0 says so, and scores and grades can be lower.

### Results that change
- The zero-hit reverse-direction, zero-hit and missing-counter alerts no longer pass when a missing hit counter or an unknown field could hide a match, or when no rule is active. They show **Needs evidence**.
- The administrative, database and cleartext service alerts, and the controls that read the same services, show **Needs evidence** when a permit rule allows every service, has no known service or application, or names something that may be a port range with such a port. The rule itself carries a note saying why.
- Port ranges are read by protocol, so a range that contains an administrative, database or cleartext port is flagged. Digits of other scripts and full-width digits are read as plain digits.
- A service for every TCP or UDP port, such as `tcp/1-65535` or `ALL_TCP`, counts as a broad service like `any`. This changes alerts, control NET-02, rule views, findings, risk and score. On Palo Alto a named application still limits such a service.
- FortiGate: an administrator whose first trusted host is every address is reported as unrestricted.
- FortiGate: a disabled DoS policy no longer counts as flood protection.
- FortiGate: an empty value written as `''` counts as empty, and an SSL profile alone counts as no inspection. Policies with only profiles that the check does not judge are listed for a manual check.
- FortiGate: FSSO groups, reputation conditions and negated IPv6 addresses of a policy are read, which changes what counts as open to any user or address and what shadows what.

### FortiGate captures
- Output captured with paging on is read, and the notice says that the pager prompts were removed. The Evidence guide and the collection commands now turn paging off first.
- A quoted value that is never closed no longer swallows the policies after it.
- Lines that cannot be read, cut sections, entries outside a section and incomplete policies are named. A setting that could not be read counts as unknown, not as its default.
- When a policy has a line that cannot be read, the shadowing and documentation alerts show **Needs evidence** and name the rule.
- The same policies captured twice are read once. Captures that differ are listed separately and are not compared with each other for shadowing.

### Added
- A menu button in the title bar opens and closes the side menu.
- On Linux, `./install.sh` installs for your own user without root. `./install.sh --system`, or running it with `sudo`, installs under `/opt` as before. An update works while the app is open, and uninstalling leaves your settings and logs.

### Fixed
- The Linux and macOS archives keep the program and the scripts executable.
- Suggested report file names no longer contain characters that Windows, macOS or Linux refuse.
- The app asks for hit counters only when an active rule lacks one.
- macOS shows the right version number.
- In a window smaller than the page layout, the menu and the top left of the page stay in view instead of being cut off on both sides.

## [2.2.0] - 2026-12-15

### Changed
- Import problems now appear in a notice bar above the review, saying what went wrong and what to do next, with a link to the Evidence guide. A successful import confirms the rule count, file and vendor, and lists any import notes.
- CSV and XLSX imports skip rows they cannot read instead of rejecting the whole file. The notice and every report list the skipped rows by line number.
- Only name, source, destination, service and action (plus Status for Fortinet) are required columns. Other columns missing from an export are recorded as unknown, and the checks that need them show **Needs evidence**.
- Semicolon- and tab-delimited CSV files are read. Blank or repeated headers are renamed with a note, and empty trailing columns are ignored.
- Files that are open in Excel or another program can be read.
- A cut-off or hand-edited FortiOS capture no longer stops the import. Complete policies are reviewed, incomplete ones are left out with a note, and quoted values that span several lines are read correctly.
- PAN-OS XML and set-format captures, older .xls workbooks and damaged workbooks are recognised, with instructions for getting a file the app can read.
- Palo Alto administrative, cleartext and database checks read the Application column as well as Service, so rules such as `ms-rdp`, `web-browsing` or `mssql-db` on `application-default` are flagged. Results for exports that use these applications change accordingly.
- PAN-OS captures with several virtual systems, device groups or pre/post rulebases keep every rule, record its rulebase, match hit counters by vsys and compare rules for shadowing only within the same rulebase.
- Logging findings say what the export shows: no log forwarding profile, log-at-session-end turned off, or FortiOS `logtraffic utm` (security events only) instead of always "logging disabled".
- The PAN-OS login banner and administrator idle timeout are read from `deviceconfig`, where PAN-OS stores them; an unset idle timeout is reported as the 60-minute default.
- Secrets in imported policy fields are redacted when the file is read, so the inspector, every export and copied evidence show them as `[REDACTED]`. CSV exports prefix cells that would run as spreadsheet formulas.
- One navigation: the side pane is the only page selector, in review order (Rules, Review alerts, Compliance, Reports, Evidence guide). The duplicate tab strip and the "Policy Review" entry that only repeated the current page are gone, and the page title names the page.
- The app opens on Rules instead of the Evidence guide.
- The Settings page is removed. Theme and zoom stay in the title bar and the site name and vendor next to **Open evidence…**; all four are still remembered between launches.
- About is centred at a readable width like the rest of the suite, with a one-line build summary; the capability list that repeated the README is gone.
- Shadow analysis of large rulebases is much faster; a 10,000-rule review takes about 10 seconds instead of over a minute.
- Rule views in the Rules tab have plain names with counts (for example "No inspection profile (3)"); exports keep the original sheet names.
- Findings in the rule inspector show as severity badges, and the compliance detail uses the same layout as the alert detail.

### Added
- **Reload** button and F5 to read the last file again after changing the vendor or site name.
- Drag a file onto any review page to open it, or press Ctrl+O.
- **Show these rules** on review alerts and compliance checks opens the Rules tab with only the affected rules; a bar above the grid names the source and returns to all rules.
- **Go to covering rule** on shadowed rules selects the earlier rule that covers it.
- The Imported, High, Medium and Low figures above the tabs open the matching rules, and the review score opens a breakdown of its six domains.
- **Add hit counters** reads rule usage counters from a policy list export (Policy ID or Name and Hit Count) or PAN-OS `show rule-hit-count` output and reviews the rules again. FortiOS configuration imports offer it straight after import, and Reload keeps the added counters.
- Theme, interface scale, default site name and vendor are kept between launches.
- Reports are named after the site, the rule view (for CSV) and the date, and the save confirmation offers **Open file** and **Show in folder**.
- Before the first import every review page shows one way to start (**Open evidence…** or **What to collect**) instead of empty grids and filters with nothing to choose.

### Fixed
- A CSV with a quote that is never closed is refused with the line number instead of silently losing every row after it.
- Hit counters never cross a vsys or VDOM: a counter from another scope, or one that cannot be told apart from rules with the same name or policy ID, leaves the rule unknown. FortiOS counters match by policy ID first, and counter files may carry a VDOM or Virtual System column.
- Palo Alto exports without Application or URL Category evidence report the service and any-address checks as Needs evidence instead of passing them.
- A FortiOS value ending in an escaped backslash no longer swallows the policies after it.
- CSV exports with a blank first line, and exports saved as Western European (non-UTF-8) text, are read correctly; the latter is noted on import.
- A failed or cancelled open no longer relabels the review on screen or drops the hit counters added for it.
- A Fortinet rule with a blank or unrecognised status is reviewed as active and labelled **Unknown status**, instead of being left out of every check while the report passed.
- Blank source, destination, service, zone, action or status cells are recorded as unknown with an import note, so the checks that need them show **Needs evidence** instead of passing. Wildcard zone, negated address, broad application, any-source, broad prefix and shadowing alerts now also report **Needs evidence** when their columns are missing; on Palo Alto, absent negation columns do the same for the negation checks.
- FortiOS IPv6 addresses (`srcaddr6`, `dstaddr6`) and user groups are reviewed, and an IPv4-only rule is never reported as shadowing a rule that also carries IPv6 traffic.
- PAN-OS rule type, HIP and device constraints are kept, so an interzone rule is no longer reported as shadowing an intrazone rule.
- Palo Alto `application-default` with application `any` is a broad-service compliance finding, matching the review alert.
- Hit counters from a Palo Alto CSV export never cross a vsys: the rule's VSYS column is matched too. Rules the counter file does not cover become unknown, as the import note says, instead of keeping a zero from the export.
- Rule names, addresses and services are no longer redacted ("Password reset portal" stays as it is); secrets in descriptions and other free text still are.
- Merged cells in an XLSX export apply to every rule they span. UTF-16 CSV files no longer get a Latin-1 note.
- The Excel workbook saves when a field is longer than an Excel cell allows; the cell is shortened and marked. CSV exports start with a byte-order mark so Excel shows accented names correctly. Rule names with asterisks keep them in the Word report.
- Export buttons wait while a review is loading instead of dropping the export without a message, and a report open in Excel gets the "close the file" hint.
- In-app updates check the address that is actually downloaded, accept only a Windows installer, and stop a download that is larger than the release manifest states.
- The title-bar theme button cycles Dark, Light and System, so following the Windows theme is reachable again without the Settings page.
- Grid cells line up with their column headings, zoom buttons use icons, the start page shows one **Open evidence…** button, and the compliance summary counts in plain English ("1 manual review").
- A grade of A or B now needs at least 70% evidence confidence; below that the grade stops at C and says it is capped by limited evidence.
- A rule whose action was not exported is reviewed as a possible permit. A shadowed rule whose covering rule has no exported negation says to confirm the negation before removing it.
- A FortiOS value whose quote is never closed no longer swallows the policies after it; the line is named in an import note.
- Title rows above the column headers are skipped with a note, a binary file is named as such instead of as a quote problem, an address object named like a number ("10") is no longer read as an IP address, and PAN-OS hit-count output without a vsys column is read.
- A missing release manifest is reported as a failed update check instead of "up to date".
- Shadow analysis indexes addresses as well as zones and services: a 30,000-rule review takes about 5 seconds instead of over 20.
- Device configuration checks moved from the rule inspector to the Compliance page, so the rule inspector has no tab strip. Selected rows keep their status badges readable, the Hits column sits next to Action, the alert detail shows status and severity badges, and the About page uses neutral support buttons on the spacing grid.

## [2.1.0] - 2026-12-10

### Added
- Refreshed desktop shell that matches the rest of the suite: compact title bar, collapsible navigation with direct links to Rules, Compliance, Evidence Guide, Review Alerts and Reports, and a status strip with the current import summary.
- **Settings** page with System, Dark (default) and Light themes, interface scale presets from 75% to 125%, and default site label and import vendor.
- **About & System** page with version and build details, an inline update check with release notes and download progress, developer and support links, a **Buy Me a Coffee** button, the release history and a capability summary.
- Automatic background update check on startup. When a newer release exists, an **Update vX.Y.Z** button appears in the title bar and opens the update review in **About & System**.
- Live zoom from the title bar or with <kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd> and <kbd>Ctrl</kbd> + <kbd>0</kbd>, with automatic scaling on 150% and 175% laptop displays.
- Two new review alert checks: disabled rules retained in the rulebase, and missing hit counters. Review alerts now cover 20 checks in seven alert types.

### Security & Reliability
- In-app updates download only from this repository's GitHub Releases over HTTPS, require a SHA-256 checksum in the release manifest, verify the installer before running it, and upgrade silently before relaunching the app.
- Recognised secrets (pre-shared keys, SNMP communities and SNMPv3 keys, password hashes, server keys, private keys and API tokens) are redacted from evidence panes, copied evidence and report exports.
- The Windows installer is per-user and needs no administrator rights.

### Changed
- PDF and Word reports share one severity-ordered findings register (top 60 rules); the Excel workbook keeps the full inventory. Coverage notes now appear earlier in both reports.
- An empty filtered CSV export now contains the column headers only.

## [2.0.0] - 2026-11-23

### Review Engine & Scorecard
- **Security scorecard:** A–F grade and 0–100 posture score across six domains: Least Privilege & Access Control (30%), Threat Prevention & Encryption (25%), Policy Hygiene & Optimization (15%), Logging & Forensic Visibility (15%), Device Control-Plane Hardening (15%), and Evidence Confidence.
- **Critical risk cap:** The overall score is capped at 58 (grade D or F) while active, uninspected any-to-any permit rules exist.
- **Review alerts:** Automated checks covering any-to-any rules, lateral movement and database exposure (SMB, RPC, LDAP, SQL, Redis, NFS), zone wildcards, negated selectors, broad networks, application bypass, cleartext protocols, administrative ports, shadowed, bi-directional and zero-hit rules, log forwarding and device hardening.
- **Compliance mapping:** Policy and configuration findings mapped to CIS Controls v8.1, NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIST SP 800-41 Rev. 1, ISO/IEC 27001:2022, PCI DSS v4.0.1, SOC 2, the HIPAA Security Rule and GDPR Article 32.
- **Rule inspector:** Risk triggers, remediation steps and audit findings shown next to each selected policy.
- **Shadowing:** Redundant shadowing (same action) is separated from conflict shadowing (opposite action, rated High).

### Reports
- **PDF report:** Executive A4 summary with scorecard, domain bars, review alerts, compliance matrix and a priority risk register.
- **Word report (`.docx`):** Editable headings, tables, remediation sections and verification commands. Microsoft Office is not required.
- **Excel workbook (`.xlsx`):** Dashboard, policy category sheets, security alerts, compliance summary and evidence, command requirements and required evidence.
- **Other formats:** JSON, Markdown and filtered CSV.

### Parsing
- Palo Alto PAN-OS brace-format configuration and Fortinet FortiOS `.conf` parsing now extracts hostname, serial, firmware, HA status, NTP, SNMPv3, syslog forwarding, administrator lockout, trusted hosts and interface cleartext access.
- FortiOS imports keep VDOMs separate, keep unknown hit counters as unknown, and validate configuration structure.

## [1.x] - Earlier releases

- Initial firewall policy review with Palo Alto and Fortinet CSV import, risky port and cleartext detection, NIST and CIS tables, bi-directional and unused rule detection, and Excel export.
