# Dreamteam Software and Coding Blacklist
 
> **Never ever think about using the following software. Life is too short for unnecessary complexity.**
 
An unapologetically opinionated list of technologies we avoid when building and running our own software. These are engineering preferences, not claims that nobody can use these tools successfully. We favour native applications, lean dependencies, open protocols, transparent architecture and infrastructure we control.
 
| Software / Technology | Why we avoid it |
| :--- | :--- |
| **Node.js** | We prefer compiled binaries and small dependency trees over sprawling npm installations, transitive dependencies and runtime management. A small utility should not need a small universe of packages. |
| **Java** | For our own standalone applications and services, we prefer lean native binaries over a JVM dependency, additional runtime management and a larger memory footprint. Platform-required tooling is a separate matter. |
| **React + Angular** | For our applications, framework abstractions, build pipelines and frontend dependency churn often add more complexity than value. We prefer straightforward, maintainable interfaces. |
| **Electron** | Shipping a browser runtime with every desktop application is not our idea of efficiency. We prefer native clients with modest memory and disk footprints. |
| **Amazon AWS** | Proprietary service dependencies, complex billing and cloud lock-in make long-term costs and migrations harder to predict. We prefer infrastructure we own or can move. |
| **Microsoft Azure** | Too many layers of service configuration, licensing and vendor-specific integrations for our preferred architecture. We want sovereignty, portability and predictable costs. |
| **VMware vSphere / vCenter** | Licensing uncertainty, commercial dependencies and heavy management overhead make open virtualization alternatives more attractive to us. |
| **Broadcom** | We avoid tying critical infrastructure to vendor-controlled licensing, subscriptions and commercial terms that can change beyond our control. We prefer open alternatives, predictable costs and the freedom to migrate. |
| **TeamViewer** | We want control over our remote-access infrastructure, authentication, deployment and costs rather than depending on a proprietary remote-access ecosystem. |
| **AnyDesk** | Another proprietary remote-access dependency when we can build and operate a native alternative designed around our own workflows and security requirements. |
| **Nano** | Not our editor of choice. We prefer a consistent, powerful keyboard-driven editing workflow. Yes, even our text editors have to survive the selection process. |
| **Ubuntu** | We prefer a lean Linux installation with fewer distribution-specific defaults and greater direct control over packages and services. |
| **Snap / snapd** | Additional packaging and background-service complexity is not welcome when conventional packages or standalone binaries meet our needs. |
| **Flatpak** | Snap's cousin: a second package manager with its own runtimes and sandbox rules, where a package or a single binary would do. |
| **Omarchy** | An opinionated desktop configuration is useful for some people, but we would rather choose and maintain our own minimal environment than inherit someone else's defaults. |
| **Kubernetes** | An excellent solution to certain orchestration problems, but excessive for many of ours. We do not want to introduce an entire distributed control plane just to run a handful of services. |
| **Docker Desktop** | We prefer a container engine running directly on the host or a dedicated Linux machine, without an additional desktop management layer. Containers are fine; unnecessary layers are not. |
| **AI agent orchestration platforms** | Automating a bad workflow ten million times still gives you a bad workflow. We prefer a small team of capable agents, shared context and a human who decides. |
| **LastPass (and cloud-only password vaults)** | Your most sensitive data should not live somewhere you cannot run, back up or leave. We host our own vault. |
| **Microsoft Teams** | We favour lightweight, responsive communication tools with a coherent interface and fewer dependencies on a broader productivity ecosystem. |
| **Microsoft SharePoint** | Document management should not require navigating a maze of sites, permissions, libraries and administrative layers for straightforward collaboration. |
| **Microsoft “New Outlook” & OneDrive** | We prefer predictable local workflows, explicit synchronization and clear control over our files and mail instead of cloud-first behaviour that does not suit our needs. |
| **Jira & Confluence** | A task should take less time to describe than to configure. We prefer lightweight task tracking, concise documentation and decisions close to the work itself. |
| **Oracle (Licensing & Enterprise Suite)** | Complex licensing, contractual dependencies and enterprise overhead do not fit our preference for transparent, portable systems. |
| **SAP** | We avoid introducing large enterprise platforms when a smaller, focused application can solve the actual business problem with less implementation and maintenance effort. |
| **WordPress (+ 35 plugins)** | A website should not become an ongoing exercise in plugin compatibility, dependency updates and security maintenance. We prefer simple, purpose-built sites. |
| **HP Smart** | Printing and scanning should be straightforward. We prefer standard printer protocols and local drivers over additional application, account or cloud dependencies. |
 
---
 
## What we build instead
 
- Native, responsive applications and small, self-contained binaries.
- Minimal dependencies, selected deliberately.
- Open standards, documented protocols and explicit security boundaries.
- Infrastructure we understand, control and can operate ourselves.
- Software that is easy to install, easy to maintain and actually enjoyable to use.
## Putting our principles into practice

Our [Neo Tools website](https://neo.sn-s.net/) is a practical example of the approach above: its own page footer reports **0 cookies, 0 trackers and 0 npm packages**. A website can be useful, attractive and multilingual without turning into a dependency maze.

Read the [web edition of the Neo Blacklist](https://neo.sn-s.net/neo-blacklist/), too.

## Small projects
 
Only the big names make this list. Small, focused open-source projects built by one person or a handful of people get our praise, not a row here, even when we choose differently. Someone who ships something in their spare time has already done more than most.
 
**Complexity must earn its place.**
 
*Pull requests welcome. Appeals unlikely. :P*

## License

[CC BY 4.0](LICENSE): share and adapt it freely, just name where it came from.
 
