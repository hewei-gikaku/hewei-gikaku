<h1 align="center">HE WEI（ギカク / Gikaku）</h1>

<p align="center">
  <strong>Red Teaming · Vulnerability Research · Cloud & Identity Security</strong>
</p>

<p align="center">
  <a href="https://gikaku.net"><img src="https://img.shields.io/badge/Blog-gikaku.net-21759B?style=flat-square&logo=wordpress&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/CVEs-50%2B-DD0000?style=flat-square"/>
  <br/>
  <img src="https://img.shields.io/badge/MSRC-2027_Special_Mention-0078D4?style=flat-square&logo=microsoft&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google-Bug_Hunters_Leaderboard-4285F4?style=flat-square&logo=google&logoColor=white"/>
  <img src="https://img.shields.io/badge/Apple-Security_Acknowledgements-000000?style=flat-square&logo=apple&logoColor=white"/>
  <br/>
  <img alt="CRTO" src="https://img.shields.io/badge/CRTO-5B21B6?style=flat-square"/>
  <img alt="OSEP" src="https://img.shields.io/badge/OSEP-C72C42?style=flat-square"/>
  <img alt="OSWE" src="https://img.shields.io/badge/OSWE-C72C42?style=flat-square"/>
  <img alt="OSCP" src="https://img.shields.io/badge/OSCP-C72C42?style=flat-square"/>
  <img alt="OSWP" src="https://img.shields.io/badge/OSWP-C72C42?style=flat-square"/>
  <img alt="CARTP" src="https://img.shields.io/badge/CARTP-0078D4?style=flat-square"/>
  <img alt="AWS Certified Security - Specialty" src="https://img.shields.io/badge/AWS-Security_Specialty-232F3E?style=flat-square&amp;logo=amazonaws&amp;logoColor=FF9900"/>
</p>

---

## About

I am a Japan-based **Red Team Analyst at Sophos**, working within the **Sophos Counter Threat Unit (CTU™) Adversary Group (SwAG)**.

My professional work includes threat-led penetration testing, adversary simulation, and full-scope red team engagements for enterprise clients in Japan and internationally.

I work across Active Directory, hybrid identity, Azure and Microsoft Entra ID, AWS, OCI, initial access, phishing simulation, C2 infrastructure, privilege escalation, lateral movement, EDR/XDR evasion, Web and API security, source code review, and exploit development.

Alongside client work, I conduct independent vulnerability research across **macOS, Windows Subsystem for Linux, the Linux kernel, virtualization, identity systems, cloud security, container build systems, and AI infrastructure**.

My research has contributed to **50+ assigned CVEs**, including vulnerabilities in Apple operating systems, Windows Subsystem for Linux, the Linux kernel, Google security projects, Keycloak, libvirt, Docker BuildKit, Docker MCP Gateway, IBM ContextForge, Obot, and official Model Context Protocol SDKs.

I have also authored security fixes accepted upstream into the **Linux kernel** and **libvirt**.

My research tends to revolve around one question:

> **What does a system trust, and what happens when that trust crosses the wrong boundary?**

Technical write-ups and research notes are published at [gikaku.net](https://gikaku.net).

---

## Professional Focus

| Red Team | Cloud & Identity | Vulnerability Research |
|---|---|---|
| TLPT / Threat-Led PT | Azure / Entra ID | Source code review |
| Adversary simulation | AWS | Native code |
| Active Directory | OCI | macOS |
| Initial access / phishing | GCP research | Linux kernel |
| C2 infrastructure | IAM privilege escalation | Virtualization / libvirt |
| Privilege escalation | Credential and token abuse | Container / build security |
| Lateral movement | Hybrid identity | Identity systems |
| EDR/XDR evasion | Cloud attack paths | MCP / AI infrastructure |
| Web / API security | Workload identity | PoC development |

---

## Featured Vulnerability Research

| CVE | Project | Research |
|---|---|---|
| **[CVE-2026-86942](https://support.apple.com/en-us/149522)** | **Apple Heimdal** | Independently reported out-of-bounds read that could allow an app to cause a denial-of-service. Apple lists me as the sole credited researcher. |
| **[CVE-2026-93328](https://www.cve.org/CVERecord?id=CVE-2026-93328)** | **Google Cloud MCP Toolbox** | Missing authorization and path traversal in the `cloud-storage` source allowed arbitrary host file read and write. Google Cloud lists me as the sole credited reporter and assigns **CVSS v4.0 9.3 Critical**. |
| **[CVE-2026-108395](https://github.com/modelcontextprotocol/java-sdk/security/advisories/GHSA-4x8c-5vv7-973f)** | **Official MCP Java SDK** | Independently reported unbounded HTTP request-body reads leading to remote heap exhaustion. Shared advisory credit with other reporters. **CVSS v3.1 7.5 High**. |
| **CVE-2026-64704** | **Apple macOS SMB** | Type confusion in the macOS SMB implementation. Apple credits me alongside Cisco Talos, Calif.io, and other researchers. CISA-ADP assigned CVSS v3.1 **9.8 Critical**. |
| **CVE-2026-65374** | **Apple macOS WebDAV** | Memory corruption reachable through a malicious WebDAV server. Apple's published impact states that exploitation may result in **code execution**. CISA-ADP assigned CVSS v3.1 **8.8 High**. |
| **[CVE-2026-85879](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85879)** | **Windows Subsystem for Linux** | Local privilege escalation in `ILxssUserSession::MoveDistribution`. A junction race redirected a privileged owner-repair open to an existing protected file. MSRC assigned **CVSS v3.1 7.0 Important**. |
| **CVE-2026-90048** | **Linux Kernel NTFS3** | Slab out-of-bounds write in `ni_create_attr_list()`. I discovered the issue, reproduced the heap corruption under KASAN, and authored the fix accepted upstream. |
| **CVE-2026-19202** | **Google mcp-toolbox-sdk-python** | Cross-audience Google ID token reuse caused by an audience-unaware token cache. Assigned CVSS v4.0 **9.1 Critical**. |
| **CVE-2026-53709** | **IBM ContextForge** | Authentication failure that could permit unauthenticated platform-administrator access in affected default configurations. CVSS v3.1 **9.8 Critical**. |
| **CVE-2026-76092** | **Docker MCP Gateway** | Authentication enforcement failure in the gateway execution path. CVSS v4.0 **9.2 Critical**. |
| **CVE-2026-93316** | **Docker BuildKit** | A specially constructed build could trigger a `buildkitd` panic when CDI support was disabled, affecting daemon availability. CVSS v4.0 **7.1 High**. |
| **CVE-2026-93317** | **Docker BuildKit** | Unverified blob content could be cached under an attacker-controlled claimed digest and later reused by another build, compromising build-input integrity. CVSS v4.0 **5.9 Medium**. |
| **CVE-2026-63622** | **libvirt** | Host-side privilege boundary issue involving `swtpm` state handling and privileged filesystem ownership operations. CVSS v3.1 **7.8 High**. |
| **CVE-2026-92358** | **Keycloak** | Residual account-link proof could be reused to silently re-establish a removed external identity link. CVSS v3.1 **6.4 Medium**. |

---

## Apple Security Research

### CVE-2026-64704 · SMB Type Confusion

One of my primary macOS findings is a type confusion vulnerability in the SMB implementation.

Apple addressed the issue through improved memory handling and credits **He Wei（ギカク）** alongside researchers from Cisco Talos, Calif.io, and other independent researchers.

Apple's published impact states that an application may be able to cause unexpected system termination. CISA-ADP separately assigned the vulnerability a CVSS v3.1 score of **9.8 Critical**.

### CVE-2026-65374 · WebDAV Memory Corruption

I reported a memory-corruption vulnerability in macOS WebDAV where connecting to a malicious WebDAV server may result in **code execution**, according to Apple's published impact.

Apple credits me alongside Bruce Dang of Calif.io.

My other Apple-credited findings include:

- **CVE-2026-43677** · WebDAV heap out-of-bounds write
- **CVE-2026-43806** · `mDNSResponder` memory-safety issue
- **CVE-2026-113998** · HFS out-of-bounds read, sole credit ([write-up](https://gikaku.net/2026/12/15/cve-2026-113998/))

[Apple security advisory for CVE-2026-64704](https://support.apple.com/en-us/128067)

[CVE-2026-65374 technical write-up](https://gikaku.net/2026/09/15/cve-2026-65374/)

### CVE-2026-86942 · Heimdal Out-of-Bounds Read

I independently discovered and reported an out-of-bounds read in Apple's **Heimdal** component.

Apple describes the impact as an app being able to cause a denial-of-service and addressed the issue with improved bounds checking in updates including **macOS Tahoe 26.7.2** and **iOS and iPadOS 26.7.2**.

Those advisories list **He Wei (ギカク)** as the sole researcher credited for this CVE.

[Apple macOS security advisory](https://support.apple.com/en-us/149522) · [Apple iOS and iPadOS security advisory](https://support.apple.com/en-us/149227)

---

## Linux Kernel Research

### CVE-2026-90048 · NTFS3 Slab Out-of-Bounds Write

I discovered a slab out-of-bounds write in the Linux NTFS3 filesystem's `ni_create_attr_list()` path.

The vulnerable implementation allocated an attribute-list buffer according to the size of the original MFT record even though individual attributes could expand when converted into `ATTR_LIST_ENTRY` representations.

A crafted NTFS record could therefore cause the generated list to exceed the allocated heap object.

I reproduced the issue under KASAN and authored the fix accepted upstream into the Linux kernel.

Other Linux kernel findings for which I authored upstream fixes include:

- **CVE-2026-64339** · `usbio` out-of-bounds read
- **CVE-2026-68326** · `mwifiex` out-of-bounds read
- **CVE-2026-68402** · `cfg80211` out-of-bounds read

[CVE-2026-90048 technical write-up](https://gikaku.net/2026/09/17/cve-2026-90048/)

[Upstream Linux kernel fix](https://github.com/torvalds/linux/commit/7c4841e2a62794a3bab7c1ff0540580f387e377f)

---

## Windows Subsystem for Linux Research

### CVE-2026-85879 · MoveDistribution Local Privilege Escalation

I reported a time-of-check/time-of-use race in WSL's `ILxssUserSession::MoveDistribution`.

The service moved a file while impersonating the caller, then reopened the destination by name as `SYSTEM` to restore ownership. By changing a parent junction between those operations, I made the second open reach a different, protected file.

On WSL 2.9.4.0, the service assigned my standard user's SID as owner of the protected test file. I then changed its DACL and wrote to it.

MSRC credited my report under **CVE-2026-85879** alongside vurmusum and rated the vulnerability **CVSS v3.1 7.0 Important**.

[Technical write-up](https://gikaku.net/2026/10/14/cve-2026-85879/)

[MSRC advisory](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85879)

---

## Docker BuildKit Research

### CVE-2026-93316 · BuildKit Daemon Panic

I reported a vulnerability affecting BuildKit deployments where CDI support is explicitly disabled.

When `buildkitd` is started with `--cdi-disabled`, a build requesting CDI devices could trigger a daemon panic.

The issue crossed the boundary between a single submitted build and the availability of the shared BuildKit daemon.

Docker assigned the vulnerability **CVSS v4.0 7.1 High** and credits **He Wei** as the finder.

[GitHub Security Advisory](https://github.com/moby/buildkit/security/advisories/GHSA-r456-g3gm-cvxf)

### CVE-2026-93317 · Unverified Blob Cache Content

I co-reported an integrity-validation weakness affecting BuildKit's handling of registry and OCI-layout blob sources.

An unauthenticated attacker controlling a blob source could provide content that did not match its claimed digest.

The resulting snapshot could be cached under that digest and later reused by another build, compromising build-input integrity.

Docker assigned the vulnerability **CVSS v4.0 5.9 Medium** and credits **He Wei** and **Haoxiang Yan** as the finders.

[GitHub Security Advisory](https://github.com/moby/buildkit/security/advisories/GHSA-p3rc-w3hc-pqvv)

---

## Cloud and Identity Research

### CVE-2026-19202 · Cross-Audience Google ID Token Reuse

I discovered a credential-boundary vulnerability in Google's `mcp-toolbox-sdk-python`.

The SDK cached Google ID tokens without including the requested audience in the cache key.

When one process authenticated to multiple services, a valid token created for one audience could therefore be returned for another audience and disclosed to the wrong service.

The vulnerability was assigned **CVSS v4.0 9.1 Critical**.

The interesting part of this class of issue is that the credential itself remains cryptographically valid. The security failure occurs because a valid credential crosses an audience boundary where it does not belong.

### Keycloak

My Keycloak research focuses on federated identity and account-linking proof lifecycles.

- **CVE-2026-82968** · Verification proof insufficiently bound to the external identity being linked
- **CVE-2026-92358** · Residual account-link proof remained usable after linking or manual unlinking

Both were assigned **CVSS v3.1 6.4** by Red Hat.

These findings examine whether an identity proof remains valid only for the identity, account, session, and authentication stage for which it was originally created.

---

## MCP and AI Infrastructure

I have conducted extensive vulnerability research into the Model Context Protocol ecosystem and the security boundaries created when AI systems interact with tools, credentials, local resources, and remote services.

### Google MCP Toolbox

I reported **[CVE-2026-93328](https://www.cve.org/CVERecord?id=CVE-2026-93328)**, a missing-authorization and path-traversal vulnerability in the `cloud-storage` source.

An unauthenticated remote attacker could use crafted tool invocation parameters to exfiltrate host files to external Google Cloud Storage buckets and overwrite arbitrary local files.

Google Cloud lists **He Wei (gikaku)** as the sole credited reporter and assigns **CVSS v4.0 9.3 Critical**. The issue affected versions **1.2.0 through 1.4.0** and was addressed in **1.5.0**.

Reported vulnerabilities include:

`CVE-2026-11719` · `CVE-2026-14537` · `CVE-2026-14538` · `CVE-2026-14539` · `CVE-2026-14541` · `CVE-2026-16481`

The findings covered authorization consistency, OAuth validation, BigQuery access controls, request handling, SSRF, and cloud credential exposure.

### Docker MCP Gateway

Reported four vulnerabilities:

`CVE-2026-76092` · `CVE-2026-76093` · `CVE-2026-76094` · `CVE-2026-76095`

The issues involved authentication enforcement, image signature verification, arbitrary host file access, and SSRF.

### IBM ContextForge

Reported:

- **CVE-2026-53709** · Authentication failure allowing platform-administrator access in affected default configurations
- **CVE-2026-53708** · DNS time-of-check/time-of-use weakness affecting SSRF protection
- **CVE-2026-104877** · Root service URI exposure through insufficient isolation of registered Root resource information across administrative contexts

### Obot

Reported:

- **CVE-2026-101063** · Authentication enforcement failure on MCP Registry API endpoints that could expose registry metadata without authentication
- **CVE-2026-101064** · SSRF in remote MCP server registration that could let privileged users reach internal services and cloud metadata endpoints. CVSS v4.0 **8.3 High**.

### Google Security Operations MCP Servers

I am the credited reporter on two GitHub Security Advisories in Google's `google/mcp-security` repository, both rated **CVSS v3.1 8.6 High**.

- **[GHSA-x37j-3fwr-mq32](https://github.com/google/mcp-security/security/advisories/GHSA-x37j-3fwr-mq32)** · `gti-mcp` · The `analyse_file` tool accepted an unrestricted local file path for upload. Fixed in 0.1.4.
- **[GHSA-r65j-v823-w6mf](https://github.com/google/mcp-security/security/advisories/GHSA-r65j-v823-w6mf)** · `google-secops-mcp` · Tools accepted caller-supplied `project_id`, `customer_id`, `region`, and resource identifiers without pinning them to the operator's configuration or validating their format, so a client could override tenant settings or send requests to unintended endpoints. Fixed in 0.7.2.

### MCP Ecosystem

Additional research includes vulnerabilities affecting:

- Official MCP Python SDK
- Official MCP Java SDK
- Official MCP Kotlin SDK
- Official MCP Ruby SDK
- Official MCP Rust SDK
- GitHub MCP Server
- HashiCorp Consul MCP Server
- Contentful MCP Server
- dbt Labs MCP Server

I independently reported **CVE-2026-108395**, a remote denial-of-service vulnerability in the official **MCP Java SDK**.

Its Servlet-based SSE, Streamable HTTP, and Stateless server transports could read an HTTP request body into memory without a maximum size. An unauthenticated remote client able to reach the affected read could exhaust the JVM heap with a streamed POST body. Authentication, Origin or Host validation, or an upstream request-size limit could reject the request before that read.

The advisory assigns **CVSS v3.1 7.5 High** and credits **hewei-gikaku** alongside other reporters. The maintained `mcp-core` lines were fixed in **0.18.4, 1.1.4, and 2.0.1**.

[GitHub Security Advisory](https://github.com/modelcontextprotocol/java-sdk/security/advisories/GHSA-4x8c-5vv7-973f)

Representative findings include:

`CVE-2026-52869` · `CVE-2026-63658` · `CVE-2026-63118` · `CVE-2026-63128` · `CVE-2026-67430` · `CVE-2026-67432` · `CVE-2026-48529` · `CVE-2026-16328` · `CVE-2026-53957` · `CVE-2026-44968` · `CVE-2026-44969` · `CVE-2026-44970`

---

## Virtualization Research

I reported two vulnerabilities in **libvirt** and authored fixes accepted upstream.

### CVE-2026-63622

A confined `swtpm` process could influence filesystem ownership operations subsequently performed by the privileged libvirt daemon.

The issue crossed a host-side privilege boundary and could result in local privilege escalation.

Red Hat assigned **CVSS v3.1 7.8 High**.

### CVE-2026-63623

A temporary file-permission window during storage-volume cloning and conversion could expose guest disk contents to another local user.

Red Hat assigned **CVSS v3.1 5.5 Medium**.

---

## Recognition

| Program / Organization | Recognition |
|---|---|
| **Microsoft Security Response Center** | HE WEI · 2027 Special Mention · CVE-2026-85879 |
| **Google Bug Hunters** | Leaderboard |
| **Apple Security** | CVE-2026-64704 · CVE-2026-65374 · CVE-2026-43677 · CVE-2026-43806 · CVE-2026-86942 · CVE-2026-113998 |
| **Docker / BuildKit** | CVE-2026-93316 · CVE-2026-93317 |
| **Red Hat / Keycloak** | CVE-2026-82968 · CVE-2026-92358 |
| **Red Hat / libvirt** | CVE-2026-63622 · CVE-2026-63623 |
| **Linux Kernel** | CVE-2026-90048 · CVE-2026-64339 · CVE-2026-68326 · CVE-2026-68402 |
| **Google / mcp-security** | GHSA-x37j-3fwr-mq32 · GHSA-r65j-v823-w6mf |
| **VideoLAN** | [VLC 3.0.24 security bulletin](https://www.videolan.org/security/sb-vlc3024.html) · 5 issues |
| **IPA** | 7 vulnerability acknowledgements |

Other responsible disclosure acknowledgements include **Rakuten, Mercari, BANDAI NAMCO, Sky, Neo4j, MISP Project, SBI Holdings, Seven Bank, Yahoo Japan, Keysight, Lumen, Clarivate**, and others.

---

## Certifications

**CRTO · OSEP · OSWE · OSCP · OSWP · CARTP · PNPT · AWS Certified Security - Specialty**

- **Certified Red Team Operator (CRTO)** · Zero-Point Security
- **OffSec Experienced Penetration Tester (OSEP)** · OffSec
- **OffSec Web Expert (OSWE)** · OffSec
- **OffSec Certified Professional (OSCP)** · OffSec
- **OffSec Wireless Professional (OSWP)** · OffSec
- **Certified Azure Red Team Professional (CARTP)** · Altered Security
- **Practical Network Penetration Tester (PNPT)** · TCM Security
- **AWS Certified Security - Specialty** · Amazon Web Services

---

## Speaking and Writing

### Upcoming Talks

- **SECCON 15 OpenConference** · Tokyo · February 2027
- **Black Hat Asia 2027 Briefings** · Singapore · March 2027
- **SO-CON 2027** · Arlington, Virginia · April 2027

### Security Management Conference 2026 Summer

[**The Code We Trust Most Is the Code We Scrutinize Least: A Real-World CVE Exposes a Blind Spot in AI Agent Integration (MCP)**](https://www.sbbit.jp/eventinfo/security-management-online)

A talk on a disclosed MCP authorization vulnerability and the attack paths introduced when trusted AI integrations connect to enterprise systems.

### Sophos Research

[**In code we trust? Why the most trusted software receives the least scrutiny.**](https://www.sophos.com/en-us/blog/sophos-trusted-code)

Research on source review, variant hunting, patch-gap analysis, and coordinated vulnerability disclosure.

---

## Current Focus

| Area | Current Work |
|---|---|
| Red Team | TLPT · Active Directory · Initial access · C2 · EDR/XDR evasion |
| Cloud | GCP · Azure / Entra ID · AWS · OCI · IAM · Cloud attack paths |
| Identity | Authentication · Federation · Credentials · Token boundaries |
| Systems | macOS · Windows / WSL · Linux kernel · libvirt · Native code |
| Containers | BuildKit · Build integrity · Container security boundaries |
| MCP / AI | MCP servers · SDKs · Authentication · Authorization · Isolation |
| Research | Source code review · Dynamic analysis · Patch analysis · PoC development |
| Sharing | Vulnerability write-ups · Conference talks · Coordinated disclosure |

---

<p align="center">
  <strong>Technical write-ups and research notes</strong><br>
  <a href="https://gikaku.net">gikaku.net</a>
</p>
