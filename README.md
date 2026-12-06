<!-- Text between brain:<section>:start and brain:<section>:end markers is generated from the Brain by scripts/sync_from_brain.py. Edit it there, not here. -->
<p align="center">
  <a href="https://valentorassa.com/en"><img src="assets/terminal.svg" alt="valen@vt-security:~$ whoami - Valentín Torassa Colombero" /></a>
</p>
<p align="center">
  <strong>Cybersecurity & Backend Engineer · Cloud Security · Go · Linux · Open Source</strong>
</p>
<p align="center">
  Building secure systems for AI agents and teaching practical technology through VT Security.
</p>
<p align="center">
  <a href="https://valentorassa.com/en#research"><img src="assets/btn-projects.svg" alt="Explore projects" height="42" /></a>
  <a href="https://vtsecurity.com.ar"><img src="assets/btn-blog.svg" alt="Read the blog" height="42" /></a>
  <a href="https://valentorassa.com/en#contact"><img src="assets/btn-contact.svg" alt="Contact" height="42" /></a>
</p>

<img src="assets/divider.svg" alt="" width="100%" />

I am a Cybersecurity and Backend Engineer based in Rosario, Argentina. I build and secure cloud-backed systems, with a particular interest in identity, permissions, observability, and the Linux and networking layers underneath modern abstractions.

Alongside my professional work, I create open-source software and practical Spanish-language education through [VT Security](https://www.youtube.com/@vtcibersecurity).

I write long-form technical notes at **[vtsecurity.com.ar](https://vtsecurity.com.ar)** - Linux, Git and security, with the diagrams and the exact commands I actually use. I care about work that leaves reviewable evidence: running code, [labs](https://securitylabs.valentorassa.com/), documentation, tests, research, and [talks](https://valentorassa.com/charlas).

I am writing **[No podés defender lo que no entendés](https://valentorassa.com/libro)**, a book in preparation about Linux, systems, and security. The outline and waitlist are available on its page. **[Apuntes](https://vtsecurity.com.ar/apuntes)** is my fortnightly newsletter, and my research publications are collected on **[ORCID](https://orcid.org/0009-0005-7980-4128)**.

<img src="assets/divider.svg" alt="" width="100%" />

<img src="assets/label-up-experience.svg" alt="" height="28" />

## Current role & focus

<!-- brain:role:start -->
### Teramot - Cybersecurity Engineer & Software Architect

*Nov. 2025-present*

- Work across technical cybersecurity, AWS architecture and security, compliance, and backend engineering.
- Lead a team of four across security and backend work.
- Build Go backend systems and secure AI-agent integrations for controlled access to enterprise data.
- Translate SOC 2 and ISO/IEC 27001 requirements into verifiable technical implementations and evidence.
- Focus on OAuth/OIDC, permissions, sensitive-data boundaries, observability, and operational reliability.

**Current focus:** AI-agent authorization, MCP security, detection engineering, cloud identity, and low-level Linux fundamentals.

Previously, I worked as a Cybersecurity & Compliance Analyst at Teramot, a Cybersecurity Analyst at Consulting IT, and a Teaching Assistant for Computer Architecture II at Universidad Abierta Interamericana.
<!-- brain:role:end -->

<img src="assets/divider.svg" alt="" width="100%" />

<img src="assets/label-up-projects.svg" alt="" height="28" />

## Projects & open source

<!-- brain:projects:start -->
- **[blackice](https://github.com/ValentinTorassa/blackice)** - A headless macOS application firewall operated through a CLI, built with Esteban Suárez. A Network Extension content filter holds every connection no rule covers until you or an AI agent (fx, Claude Code, Codex, or opencode) approves or denies it, and every change needs Touch ID. Developer ID signed and notarized, shipped as a Homebrew cask and an install script that pins the zip's SHA-256. **[Read the docs →](https://blackice-macos.vercel.app/)**
- **[Open Security Labs](https://github.com/ValentinTorassa/Open-Security-Labs)** - My flagship open-source education project: practical Spanish-language labs covering Linux, networking, backend engineering, cloud, DevSecOps, AI agents, and cybersecurity. **[Explore the platform →](https://securitylabs.valentorassa.com/)**
- **[VT-SecretShare](https://github.com/ValentinTorassa/VT-SecretShare)** - Self-hosted, one-time secret sharing with browser-side AES-256-GCM encryption, a Go API, and an atomic burn-after-read in Redis (a single Lua check-and-delete script). **[Try it →](https://secretshare.valentorassa.com/?lang=en)**
- **[homelab-blueprint](https://github.com/ValentinTorassa/homelab-blueprint)** - How I run a single-server homelab like a small production system, as a sanitized, runnable blueprint: Gatus probes and a heartbeat for every scheduled job, a weekly test that restores every backup into a throwaway scratch, a nightly drift check of installed files against git by blob SHA, and a cold standby in AWS with a guarded, rehearsed takeover.
- **[AutoConfine](https://github.com/ValentinTorassa/AutoConfine)** - Builds least-privilege seccomp profiles for OCI containers from what the container actually does: an eBPF probe records every syscall from the entrypoint's `execve` on, and AutoConfine turns that trace into a profile that allows only those. Ships as a CLI (`go install`) and a GitHub Action.
- **[VT-Agent-Firewall](https://github.com/ValentinTorassa/VT-Agent-Firewall)** - A local security gateway between an AI agent and its tools (filesystem, shell, network, MCP): default-deny policy engine, human approval, and an append-only audit log, tested against indirect prompt injection. It is a security lab, not a production sandbox: it enforces policy around the tool call, not at the operating-system boundary.
- **[pluma](https://github.com/ValentinTorassa/pluma)** - The open-source blog platform behind vtsecurity.com.ar and yaninacolombero.com: per-tenant contracts, isolated deployments, content sanitization, and per-instance validation. Tenant selection happens at build time, so each site ships as its own deployment.
- **[VT-Lens](https://github.com/ValentinTorassa/VT-Lens)** - A native Rust GUI for understanding local process and network activity, turning a selected slice of evidence into an LLM-ready prompt or Markdown export. It reads `/proc` without root and is an educational instrument, not an EDR or a packet sniffer.
- **[VT-Ragnaros](https://github.com/ValentinTorassa/VT-Ragnaros)** - A reverse-engineered, from-scratch Linux driver and daemon for the Ragnaros USB control deck: libusb transport, 10 LCD keys, 4 rotary knobs, a touch strip, and YAML profiles. It runs entirely in user space; there is no kernel module.
- **[VT-Security-Fixes](https://github.com/ValentinTorassa/VT-Security-Fixes)** - DEP-3-formatted security patches for open-source packages that miss standard distribution updates, currently focused on Ubuntu universe CVEs.
- **[VT-Terminal-Project](https://github.com/ValentinTorassa/VT-Terminal-Project)** - A reproducible macOS and Linux terminal environment with Zsh, Ghostty, modern CLI tools, searchable cheatsheets, and AI-assisted workflows. Its [`ide/`](https://github.com/ValentinTorassa/VT-Terminal-Project/tree/main/ide) folder holds an AI-native Zed setup with MCP integrations, inline assistance, and structured Git review, conflict-resolution, and diff workflows. Versioned [releases](https://github.com/ValentinTorassa/VT-Terminal-Project/releases) since v1.0.0, with a one-line install.
<!-- brain:projects:end -->

<img src="assets/label-up-contribution.svg" alt="" height="28" />

### Contribution highlight

My merged Podman contribution, **[Add <code>--retry</code> support to <code>manifest push</code> - PR #28637](https://github.com/podman-container-tools/podman/pull/28637)**, added <code>--retry</code> and <code>--retry-delay</code> across the CLI, local and remote clients, REST API, manpages, Swagger documentation, and end-to-end tests.

It is a small feature with a production lesson behind it: reliable infrastructure requires explicit behavior for temporary network and registry failures.

<img src="assets/divider.svg" alt="" width="100%" />

<img src="assets/label-up-stack.svg" alt="" height="28" />

## Technical toolkit

These are the technologies I use across secure backend systems, cloud infrastructure, identity, observability, and systems engineering.

<p><b>Backend and data</b></p>
<p>
  <img src="https://skillicons.dev/icons?i=go,py,rust,cs,dotnet,ts,react,postgres&theme=dark&perline=10" alt="go, py, rust, cs, dotnet, ts, react, postgres" />
</p>
<p>
  <img src="assets/tags-backend.svg" alt="" />
</p>

<p><b>Cloud and operations</b></p>
<p>
  <img src="https://skillicons.dev/icons?i=aws,terraform,docker,githubactions&theme=dark&perline=10" alt="aws, terraform, docker, githubactions" />
</p>
<p>
  <img src="assets/tags-cloud.svg" alt="" />
</p>

<p><b>Security and compliance</b></p>
<p>
  <img src="assets/tags-security.svg" alt="" />
</p>

<p><b>Linux, containers, and networking</b></p>
<p>
  <img src="https://skillicons.dev/icons?i=linux,debian,ubuntu,bash,git,github&theme=dark&perline=10" alt="linux, debian, ubuntu, bash, git, github" />
</p>
<p>
  <img src="assets/tags-linux.svg" alt="" />
</p>

<img src="assets/divider.svg" alt="" width="100%" />

<img src="assets/label-up-education.svg" alt="" height="28" />

## Education & certifications

<!-- brain:education:start -->
- **Information Systems Engineering**, Universidad Abierta Interamericana - final year, expected Dec. 2026
- **Information Systems Analyst**, Universidad Abierta Interamericana - completed Dec. 2024, GPA 9.25/10
- **Teaching module for university teaching assistants**, Universidad Abierta Interamericana - module certificate, 2026
- **CompTIA Security+ (SY0-701)** - issued Feb. 2026, valid through Feb. 2029
- **AWS Certified Cloud Practitioner (CLF-C02)** - issued Jul. 2025, valid through Jul. 2028
- **Linux Foundation Certified IT Associate (LFCA)** - issued Apr. 2026, valid through Apr. 2028
- **Huawei Certified ICT Associate, Datacom (HCIA-Datacom)**
<!-- brain:education:end -->

<img src="assets/divider.svg" alt="" width="100%" />

<img src="assets/label-up-talks.svg" alt="" height="28" />

## Teaching, speaking & research

[VT Security](https://www.youtube.com/@vtcibersecurity) is my Spanish-language education and community platform for practical cybersecurity, Linux, networking, software engineering, and systems fundamentals. Open Security Labs is its flagship public software project.

I am writing my first book, ***No podés defender lo que no entendés*** (in Spanish): a path into cybersecurity that starts by understanding Linux, from the command line down to the kernel and up through containers, the cloud and AI agents, with Open Security Labs labs for its chapters. **[Join the waitlist →](https://vtsecurity.com.ar/libro?ref=github)**

<!-- brain:community:start -->
I am an **AWS Community Builder**, in my first year in the programme.

I received the [IBM Contributor 2026](https://www.credly.com/badges/a61f7b8b-0490-4132-aa1e-d779dcfb9238/public_url) badge through the IBM Rising Champions program.
<!-- brain:community:end -->

<!-- brain:talks:start -->
### Past talks and research

- **[ROS:SEC 2026, OWASP Rosario](https://valentorassa.com/charlas/rossec-2026), Nov. 6, 2026:** talk, *Dónde se rompe OAuth cuando llama un agente*. [Slides](https://valentorassa.com/charlas/rossec-2026/slides).
- **[JCC XXIV 2026, FCEIA, UNR](https://valentorassa.com/charlas/jcc-2026), Oct. 21, 2026:** invited talk, *El problema no es el prompt: seguridad real en aplicaciones con IA*. [Slides](https://valentorassa.com/charlas/jcc-2026/slides).
- **Ekoparty 2026, Buenos Aires, Oct. 7-9, 2026:** five talks: *Prompt injection en agentes con tools* (AI Resilience Hub), *Dónde se rompe OAuth cuando el que llama es un agente* (OWASP Village), *Cuando el webhook llega dos veces* (CyberFinance), *Logs bajo fuego* (BlueSpace) and *GitOps: cuando la fuente de verdad también es el riesgo* (DevSecOps Space)
- **CACIC 2026, UTN FRCU, Oct. 6, 2026:** presented two accepted papers virtually, on Podman/FOSS contribution and on Ubuntu universe SRU work
- **Hacking Day 2026, Paraná, Oct. 2, 2026:** *Firewall para agentes de IA: prompt injection en vivo* (main stage, 45 min)
- **Joven Argentina (FNGA), Rosario, Sep. 28, 2026:** cybersecurity talk and exchange for a programme of young leaders
- **UAI Rosario, guest lecture, Sep. 25, 2026:** *Sistemas operativos Linux*
- **Webinar UAI, Tecnología Informática, Aug. 19, 2026:** *Orquestación, workers y arquitectura moderna: cómo diseñar sistemas que escalan*
- **[DebConf26](https://debconf26.debconf.org/talks/75-abstraction-leaks-why-understanding-linux-internals-still-matters/), July 24, 2026:** *Abstraction Leaks: Why Understanding Linux Internals Still Matters*
- **[Vincular Inteligente 2026](https://vincular-inteligente-2026.vercel.app/), May 22, 2026:** *Seguridad con IA: monitoreo inteligente y respuesta temprana*
- **CyberSecTuc Meetup #3, May 2026:** *La realidad de un Ingeniero en Ciberseguridad*
- **WICC 2026:** [*Go como lenguaje de diseño: reducción de complejidad accidental en sistemas concurrentes*](https://sedici.unlp.edu.ar/handle/10915/195946)
- **CACIC 2025:** [*Uso ético de los agentes de inteligencia artificial en el ámbito de la investigación académica*](https://sedici.unlp.edu.ar/handle/10915/191296)
- **CACIC 2024:** *Expositor Distinguido en Seguridad Informática* for [reverse-shell research](https://sedici.unlp.edu.ar/handle/10915/176994)
- **SACS / 53 JAIIO 2024:** *Mejor Exposición* for [botnet taxonomy research](https://revistas.unlp.edu.ar/JAIIO/article/view/17896)
- **JAIIO 2024:** co-author of [research on monoliths and microservices](https://revistas.unlp.edu.ar/JAIIO/article/view/17984)
- **WICC 2025:** *Dockerización de servidores SCADA: ciberseguridad industrial*
- **WICC 2024:** *Seguridad en redes wifi: estrategias de detección y expulsión de intrusos*
<!-- brain:talks:end -->

<img src="assets/divider.svg" alt="" width="100%" />

<p align="center"><img src="assets/label-up-contact.svg" alt="" height="28" /></p>
<h2 align="center">Find me online</h2>

<p align="center">
  <a href="https://valentorassa.com/"><img src="https://img.shields.io/badge/Portfolio-121212?style=for-the-badge&logo=firefoxbrowser&logoColor=A3A3A3&labelColor=121212" alt="Portfolio" /></a>
  <a href="https://vtsecurity.com.ar"><img src="https://img.shields.io/badge/Blog-121212?style=for-the-badge&logo=rss&logoColor=A3A3A3&labelColor=121212" alt="Blog" /></a>
  <a href="https://github.com/ValentinTorassa"><img src="https://img.shields.io/badge/GitHub-121212?style=for-the-badge&logo=github&logoColor=A3A3A3&labelColor=121212" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/valetorassa/"><img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-121212?style=for-the-badge&logo=linkedin-white&labelColor=121212" alt="LinkedIn" /></a>
  <a href="https://www.youtube.com/@vtcibersecurity"><img src="https://img.shields.io/badge/YouTube-121212?style=for-the-badge&logo=youtube&logoColor=A3A3A3&labelColor=121212" alt="YouTube" /></a>
  <a href="https://www.tiktok.com/@vtsecurity"><img src="https://img.shields.io/badge/TikTok-121212?style=for-the-badge&logo=tiktok&logoColor=A3A3A3&labelColor=121212" alt="TikTok" /></a>
  <a href="https://www.instagram.com/vtsecurity/"><img src="https://img.shields.io/badge/Instagram-121212?style=for-the-badge&logo=instagram&logoColor=A3A3A3&labelColor=121212" alt="Instagram" /></a>
  <a href="https://x.com/ValenSecurity"><img src="https://img.shields.io/badge/X-121212?style=for-the-badge&logo=x&logoColor=A3A3A3&labelColor=121212" alt="X" /></a>
  <a href="https://bsky.app/profile/vtsecurity.bsky.social"><img src="https://img.shields.io/badge/Bluesky-121212?style=for-the-badge&logo=bluesky&logoColor=A3A3A3&labelColor=121212" alt="Bluesky" /></a>
  <a href="https://www.threads.com/@vt_security_"><img src="https://img.shields.io/badge/Threads-121212?style=for-the-badge&logo=threads&logoColor=A3A3A3&labelColor=121212" alt="Threads" /></a>
  <a href="https://www.facebook.com/vtsecurity"><img src="https://img.shields.io/badge/Facebook-121212?style=for-the-badge&logo=facebook&logoColor=A3A3A3&labelColor=121212" alt="Facebook" /></a>
  <a href="https://discord.com/invite/z6cr5JF6bJ"><img src="https://img.shields.io/badge/Discord-121212?style=for-the-badge&logo=discord&logoColor=A3A3A3&labelColor=121212" alt="Discord" /></a>
  <a href="mailto:valentin.torassa.colombero@gmail.com"><img src="https://img.shields.io/badge/Email-121212?style=for-the-badge&logo=gmail&logoColor=A3A3A3&labelColor=121212" alt="Email" /></a>
</p>

<p align="center">
  Rosario, Argentina · UTC-3
</p>
<p align="center">
  <img src="assets/footer.svg" alt="exit - logout" />
</p>
