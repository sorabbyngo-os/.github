<p align="center">
  <img src="assets/org-banner.svg" alt="Sorabbyngo OS" width="100%">
</p>

<p align="center">
  <img alt="Status: pre-alpha" src="https://img.shields.io/badge/status-pre--alpha-6C3FC4?style=for-the-badge&labelColor=080608">
  <img alt="Core language: Rust" src="https://img.shields.io/badge/core-Rust-FF6B35?style=for-the-badge&labelColor=080608">
  <img alt="Project: open source" src="https://img.shields.io/badge/project-open%20source-AA66FF?style=for-the-badge&labelColor=080608">
</p>

## About

**Sorabbyngo OS** is a free, open-source operating system project built for everyone.

It is an independent, AI-native Linux system designed around the principle that intelligence should be part of the operating system's infrastructure, not a requirement for using the computer.

AI assistance is optional. Ordinary system functionality must remain available without a model, network connection, or AI service.

The project develops its own system components on a Linux foundation, with an emphasis on clear architectural boundaries, user authority, security, privacy, and recoverability.

## Architecture

| Component | Responsibility |
| --- | --- |
| [**Vanta**](https://github.com/sorabbyngo-os/vanta) | Desktop, compositor, and spatial user experience. |
| [**Chameha**](https://github.com/sorabbyngo-os/chameha) | Conversational interface. |
| [**AION**](https://github.com/sorabbyngo-os/aion) | AI runtime and control plane, including policy, authorization, planning, and mediated execution. |
| [**ObjectSpace**](https://github.com/sorabbyngo-os/objectspace) | Object identity, relationships, workspaces, scenes, and spatial context. |
| [**Byngonet**](https://github.com/sorabbyngo-os/byngonet) | Secure device communication and coordination. |
| [**Sentinel**](https://github.com/sorabbyngo-os/sentinel) | Continuous host and runtime monitoring and security events. |
| [**Cyberwall**](https://github.com/sorabbyngo-os/sorabbyngo-cyberwall) | Network security and firewall responsibilities. |
| **The Fixer** | User-authorized, on-demand diagnostics and recovery. |
| [**HAL**](https://github.com/sorabbyngo-os/hal) | Hardware abstraction and device events. |
| [**SorabbyngoFS**](https://github.com/sorabbyngo-os/sorabbyngofs) | Local and remote storage services. |
| [**Sorabbyngo Security**](https://github.com/sorabbyngo-os/sorabbyngo-security) | Security engineering and system assurance. |
| [**Sorabbyngo Base**](https://github.com/sorabbyngo-os/sorabbyngo-base) | Linux base and operating-system image definitions. |

AION incorporates the governance capabilities previously developed in CML. AI execution is mediated and sandboxed rather than granted unrestricted access to the operating system.

Sentinel handles host and runtime monitoring. Cyberwall handles network security. The Fixer is a user-controlled recovery component, not an autonomous repair agent.

## Repositories

All repository links below point to projects in this GitHub organization.

### Desktop and interaction

- [vanta](https://github.com/sorabbyngo-os/vanta)
- [chameha](https://github.com/sorabbyngo-os/chameha)
- [ai-terminal](https://github.com/sorabbyngo-os/ai-terminal)
- [vanta-terminal](https://github.com/sorabbyngo-os/vanta-terminal)

### AI and system context

- [aion](https://github.com/sorabbyngo-os/aion)
- [objectspace](https://github.com/sorabbyngo-os/objectspace)

### Device communication and storage

- [byngonet](https://github.com/sorabbyngo-os/byngonet)
- [sorabbyngofs](https://github.com/sorabbyngo-os/sorabbyngofs)

### Security and recovery

- [sentinel](https://github.com/sorabbyngo-os/sentinel)
- [sorabbyngo-cyberwall](https://github.com/sorabbyngo-os/sorabbyngo-cyberwall)
- [sorabbyngo-security](https://github.com/sorabbyngo-os/sorabbyngo-security)
- [self-healing](https://github.com/sorabbyngo-os/self-healing) — being evolved into The Fixer.

### Hardware and system foundation

- [hal](https://github.com/sorabbyngo-os/hal)
- [sorabbyngo-base](https://github.com/sorabbyngo-os/sorabbyngo-base)
- [sorabbyngo-rpms](https://github.com/sorabbyngo-os/sorabbyngo-rpms)

### Application platform and development

- [vanta-app-platform](https://github.com/sorabbyngo-os/vanta-app-platform)
- [vanta-app-sdk](https://github.com/sorabbyngo-os/vanta-app-sdk)
- [sorabbyngo-app-store](https://github.com/sorabbyngo-os/sorabbyngo-app-store)
- [byngo-press](https://github.com/sorabbyngo-os/byngo-press)

## Repository consolidation

Some existing repositories are migration sources rather than separate long-term architectural authorities.

- CML, cognitive-runtime, and AI sandbox capabilities are being consolidated into AION.
- Host-monitoring responsibilities from OS Watchdog and sentinel-runtime are being consolidated into Sentinel.
- Network-security responsibilities from sentinel-runtime belong in Cyberwall.
- Device communication and coordination work from sorabbyngo-superdevice is being consolidated into Byngonet.
- The self-healing project is being evolved into The Fixer.

These migrations are part of the ongoing codebase cleanup and architectural realignment.

## Contributing

Issues, technical discussion, documentation improvements, and pull requests are welcome.

Read the relevant repository documentation before making changes. Discuss substantial architectural changes before implementation. Keep documentation aligned with verified implementation, and preserve the ownership boundaries between system components.

<p align="center">
  <b>Sorabbyngo</b> · <i>The Rhythm of Digital Life</i><br>
  Built for everyone.
</p>
