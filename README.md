<div align="center">

<img src="assets/banner.svg" width="100%" alt="Carlos Guzmán - security and infrastructure engineering">

<p>
<a href="https://10sfirewall.com"><img src="https://img.shields.io/badge/10s_Firewall-0891b2?style=for-the-badge" alt="10s Firewall"></a>
<a href="https://persistencex.com"><img src="https://img.shields.io/badge/PersistenceX-2563eb?style=for-the-badge" alt="PersistenceX"></a>
<a href="https://github.com/utmstack/UTMStack"><img src="https://img.shields.io/badge/UTMStack-1f2937?style=for-the-badge&logo=github&logoColor=white" alt="UTMStack"></a>
<a href="https://ee.linkedin.com/in/carlos-guzm%C3%A1n-7353a79b"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
</p>

</div>

## About

I build and run security products, and the infrastructure under them.

<table>
<tr>
<td width="33%" align="center" valign="top"><h3>🛡️<br>Security products</h3><p>SIEM/XDR, network firewalls and exposure scanning: <b>UTMStack</b>, <b>10s Firewall</b> and <b>PersistenceX</b>.</p></td>
<td width="33%" align="center" valign="top"><h3>⚙️<br>Infrastructure</h3><p>Fleets of <b>Linux</b> and <b>Proxmox VE</b> servers. New products in <b>Go + React</b> on <b>Debian</b>.</p></td>
<td width="33%" align="center" valign="top"><h3>🔍<br>Research</h3><p>Hardening, vulnerability research and responsible disclosure.</p></td>
</tr>
</table>

## Featured projects

### 🔥 10s Firewall &nbsp;<sub>open beta</sub>

A Debian 13 based network firewall with its own web console: multi-WAN, zones, VPN, protection and threat views, installed from an ISO. The latest release adds **post-quantum ready** cryptography. Owned by PersistenceX.

<a href="https://10sfirewall.com"><img src="assets/10s-firewall.png" width="100%" alt="10s Firewall console"></a>

<img src="assets/10s-threatmap.webp" width="100%" alt="10s Firewall live attack map (demo data)">

<table>
<tr>
<td width="50%" align="center"><img src="assets/10s-dashboard.webp" alt="10s Firewall: Overview"><br><sub>Overview</sub></td>
<td width="50%" align="center"><img src="assets/10s-diagrams.webp" alt="10s Firewall: Firewall diagrams"><br><sub>Firewall diagrams</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/10s-dnat.webp" alt="10s Firewall: Port forwarding"><br><sub>Port forwarding</sub></td>
<td width="50%" align="center"><img src="assets/10s-bans.webp" alt="10s Firewall: Bans and allow-list"><br><sub>Bans and allow-list</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/10s-geo.webp" alt="10s Firewall: Geo-blocking"><br><sub>Geo-blocking</sub></td>
<td width="50%" align="center"><img src="assets/10s-vpn.webp" alt="10s Firewall: VPN"><br><sub>VPN</sub></td>
</tr>
</table>

<sub>Screenshots use demo data.</sub>

**→ [10sfirewall.com](https://10sfirewall.com)**

### 🎯 PersistenceX Scan

Network and web application vulnerability scanning for service providers: distributed sensors inside customer networks, each on its own encrypted WireGuard tunnel, findings ranked by CVSS, KEV and EPSS, and technical and executive reports.

<img src="assets/px-scan-results.png" width="100%" alt="PersistenceX Scan results for scanme.nmap.org">

<img src="assets/px-scan-sensors.png" width="100%" alt="PersistenceX Scan remote sensors (example names)">

**→ [persistencex.com](https://persistencex.com)**

### 🕵️ PersistenceX SOC

Threat exposure console: finds persistence mechanisms on Windows, Linux and macOS and maps them to MITRE ATT&CK.

<table>
<tr>
<td width="50%"><img src="assets/persistencex-dashboard.png" alt="PersistenceX dashboard (demo data)"></td>
<td width="50%"><img src="assets/persistencex-findings.png" alt="PersistenceX findings (demo data)"></td>
</tr>
</table>

<sub>Screenshots use demo data.</sub>

### 🧱 UTMStack & Federation Service

[**UTMStack**](https://github.com/utmstack/UTMStack) is an open source SIEM, SOAR and compliance platform with real-time correlation and threat intelligence.

<img src="assets/utmstack-siem-02-live-operations.jpg" width="100%" alt="UTMStack live operations (demo data)">

<table>
<tr>
<td width="50%" align="center"><img src="assets/utmstack-siem-01-overview.jpg" alt="UTMStack: Overview"><br><sub>Overview</sub></td>
<td width="50%" align="center"><img src="assets/utmstack-siem-03-alerts.jpg" alt="UTMStack: Alerts"><br><sub>Alerts</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/utmstack-siem-05-adversary-view.jpg" alt="UTMStack: Adversary view"><br><sub>Adversary view</sub></td>
<td width="50%" align="center"><img src="assets/utmstack-siem-10-compliance.jpg" alt="UTMStack: Compliance"><br><sub>Compliance</sub></td>
</tr>
</table>

**Federation Service** manages many UTMStack instances from one place, built for multi-tenant and MSSP operations. My latest work on it: a ready-to-deploy SaaS template (FS v2.11.11) that forces a password change on first login, rolled out across our virtualization nodes.

<img src="assets/federation-fs-01-instances.png" width="100%" alt="Federation Service instances console (demo instances)">

<table>
<tr>
<td width="50%" align="center"><img src="assets/federation-fs-02-v11-overview.png" alt="Federation Service: Instance overview"><br><sub>Instance overview</sub></td>
<td width="50%" align="center"><img src="assets/federation-fs-05-v12-selector.png" alt="Federation Service: Switching instances"><br><sub>Switching instances</sub></td>
</tr>
</table>

<sub>Screenshots use demo data.</sub>

### 🛡️ Wächter

Brute-force and port-scan protection for Linux servers, with a web console: live threat map, automatic bans, firewall and ModSecurity management, and **WHMCS integration** for hosting providers.

<img src="assets/waechter-threat-map.png" width="100%" alt="Wächter threat map (source IPs blurred)">

<table>
<tr>
<td width="50%"><img src="assets/waechter-dashboard.png" alt="Wächter dashboard (source IPs blurred)"></td>
<td width="50%"><img src="assets/waechter-activity.png" alt="Wächter activity feed (test addresses)"></td>
</tr>
</table>

#### 🔌 WHMCS integration

A WHMCS addon puts the firewall inside the hosting client area: customers open it from their service page, see the attacks blocked on their instance, unban addresses and manage their own allowlist, without access to the server. Requests from WHMCS to the instance are signed, and admins switch between monitor and enforce mode from the WHMCS admin area.

<img src="assets/waechter-whmcs-panel.png" width="100%" alt="Firewall panel on the WHMCS service page">

<table>
<tr>
<td width="50%" align="center"><img src="assets/waechter-whmcs-service.png" alt="WHMCS service page with the Firewall menu entry"><br><sub>Service page in WHMCS</sub></td>
<td width="50%" align="center"><img src="assets/waechter-whmcs-bans.png" alt="Wächter bans inside the WHMCS client area (addresses blurred)"><br><sub>Wächter inside the client area</sub></td>
</tr>
</table>

### 🗄️ TrustVault

A secure evidence room for audits: the company and its auditors work on one request list, with mandatory 2FA, files encrypted at rest and a hash-chained audit trail. 18 frameworks built in, including SOC 2 and ISO 27001.

<img src="assets/trustvault-overview.png" width="100%" alt="TrustVault audit overview (demo data)">

<table>
<tr>
<td width="50%"><img src="assets/trustvault-clients.png" alt="TrustVault client portfolio (demo data)"></td>
<td width="50%"><img src="assets/trustvault-frameworks.png" alt="TrustVault framework library"></td>
</tr>
</table>

<sub>Screenshots use demo data.</sub>

### 🎧 Support desk

A help desk with SLAs, knowledge base and an AI assistant, in Go + React.

<img src="assets/support-desk.png" width="100%" alt="Support desk ticket view (demo data)">

<table>
<tr>
<td width="50%" align="center"><img src="assets/desk-manager-dashboard.png" alt="Support desk: Manager overview"><br><sub>Manager overview</sub></td>
<td width="50%" align="center"><img src="assets/desk-agent-queue.png" alt="Support desk: Ticket queue"><br><sub>Ticket queue</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/desk-agent-ticket-suggested.png" alt="Support desk: AI suggested reply"><br><sub>AI suggested reply</sub></td>
<td width="50%" align="center"><img src="assets/desk-admin-rule-editor.png" alt="Support desk: Automation rules"><br><sub>Automation rules</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/desk-customer-ticket-thread.png" alt="Support desk: Customer portal"><br><sub>Customer portal</sub></td>
<td width="50%" align="center"><img src="assets/desk-agent-home.png" alt="Support desk: Agent home"><br><sub>Agent home</sub></td>
</tr>
</table>

<sub>Screenshots use demo data.</sub>


## Toolbox

<div align="center">
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/JavaScript-b59f00?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white" alt="Linux">
<img src="https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white" alt="Debian">
<img src="https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white" alt="OpenSearch">
<img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard">
<img src="https://img.shields.io/badge/Ansible-1a1a1a?style=flat-square&logo=ansible&logoColor=white" alt="Ansible">
</div>

## Open source

<table>
<tr>
<td width="50%" valign="top">
<h3 align="center">🔐 TunnelVPN</h3>
<p align="center">Scripts that set up a VPN server and configure its clients in a few steps.</p>
<p align="center"><img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Shell"> <img src="https://img.shields.io/badge/VPN-0f766e?style=flat-square&logo=openvpn&logoColor=white" alt="VPN"></p>
<p align="center"><a href="https://github.com/karlbrown87/TunnelVPN"><img src="https://img.shields.io/badge/View_repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="View TunnelVPN on GitHub"></a></p>
</td>
<td width="50%" valign="top">
<h3 align="center">🐘 PostgreSQL + pgAgent</h3>
<p align="center">PostgreSQL and pgAgent in one container, for recurring jobs inside the database.</p>
<p align="center"><img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"></p>
<p align="center"><a href="https://github.com/karlbrown87/PostgreSQL-PgAgent"><img src="https://img.shields.io/badge/View_repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="View PostgreSQL-PgAgent on GitHub"></a></p>
</td>
</tr>
</table>
