<p align="center">
  <img src="https://raw.githubusercontent.com/sorabbyngo-os/.github/main/assets/org-banner.svg" alt="Sorabbyngo OS" width="100%">
</p>

<p align="center">
  <img alt="Base: Fedora bootc" src="https://img.shields.io/badge/base-Fedora%20bootc-6C3FC4?style=for-the-badge&labelColor=080608">
  <img alt="Core language: Rust" src="https://img.shields.io/badge/core-Rust-FF6B35?style=for-the-badge&labelColor=080608">
  <img alt="Status: pre-alpha" src="https://img.shields.io/badge/status-pre--alpha-FF6B35?style=for-the-badge&labelColor=080608">
</p>

<p align="center">
  <a href="#what-is-sorabbyngo-os">About</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#repositories">Repositories</a> ·
  <a href="#contributing">Contributing</a>
</p>

<p align="center"><img src="https://raw.githubusercontent.com/sorabbyngo-os/.github/main/assets/divider.svg" alt="" width="100%"></p>

## What is Sorabbyngo OS?

Sorabbyngo OS is a free, open-source operating system project built for everyone.

It is an independent, AI-native Linux system designed around the principle that intelligence should be part of the operating system's infrastructure, not a requirement for using the computer.

Users can interact through conventional desktop controls, commands, conversational interfaces, and other input methods. AI assistance is optional. Ordinary system functionality must remain available without a model or network connection.

The project develops first-party system components on a Linux foundation.

## Architecture

The system separates responsibilities so that no single component becomes an unrestricted authority over the entire operating system.

```text
                       User
                         |
              +----------+----------+
              |                     |
            Vanta                Chameha
          Desktop             Conversation
              |                     |
              +----------+----------+
                         |
                        AION
                AI runtime and control
                      plane
                         |
                Sandboxed execution
                         |
        +----------------+----------------+
        |                |                |
    ObjectSpace       Byngonet       System services
    Context and       Device         and capabilities
    spatial model     communication

    Sentinel          Cyberwall       The Fixer
    Host/runtime      Network         User-authorized
    monitoring        security        diagnostics
                      and firewall    and recovery

    HAL               SorabbyngoFS    Linux foundation
    Hardware          Storage         and base system
    abstraction
```

### Component ownership

| Component | Responsibility |
| --- | --- |
| [AION](https://github.com/sorabbyngo-os/aion) | AI runtime and control plane: reasoning, planning, policy, authorization, and mediated execution. CML governance capabilities are consolidated into AION. |
| [Vanta](https://github.com/sorabbyngo-os/vanta) | Desktop, compositor, and spatial user experience. |
| [Chameha](https://github.com/sorabbyngo-os/chameha) | Conversational interface. AION remains the AI reasoning and execution authority. |
| [ObjectSpace](https://github.com/sorabbyngo-os/objectspace) | Object identity, metadata, relationships, workspaces, scenes, and spatial context. |
| [Byngonet](https://github.com/sorabbyngo-os/byngonet) | Secure device communication, association, discovery, and coordination. |
| [Sentinel](https://github.com/sorabbyngo-os/sentinel) | Continuous host and runtime monitoring, integrity observations, event correlation, and security reporting. |
| [Cyberwall](https://github.com/sorabbyngo-os/sorabbyngo-cyberwall) | Network security, threat detection, and firewall responsibilities. |
| [The Fixer](https://github.com/sorabbyngo-os/self-healing) | User-controlled, on-demand diagnostics and recovery. Repair actions require user authorization. |
| [HAL](https://github.com/sorabbyngo-os/hal) | Hardware abstraction and hardware event interfaces. |
| [SorabbyngoFS](https://github.com/sorabbyngo-os/sorabbyngofs) | Local and remote storage services. |
| [Sorabbyngo Security](https://github.com/sorabbyngo-os/sorabbyngo-security) | Security engineering and system assurance. |
| [Sorabbyngo Base](https://github.com/sorabbyngo-os/sorabbyngo-base) | Linux foundation and operating-system image definitions. |

### System principles
- User authority: AI-assisted operations respect authorization and system policy.
- Isolation: AI execution uses controlled interfaces and sandbox boundaries.
- Optional intelligence: The operating system remains usable without AI.
- Clear ownership: Components have defined responsibilities.
- Privacy-conscious communication: Devices do not expose their presence unnecessarily.
- Recoverability: Diagnostics and repairs remain user-controlled.
- Open foundations: The system builds on Linux while developing its own first-party components.
## Repositories
The following are repositories in the Sorabbyngo OS GitHub organization identified during the repository review.
### Desktop and interaction
| Repository | Description |
| --- | --- |
| [vanta](https://github.com/sorabbyngo-os/vanta) | Desktop and spatial computing environment. |
| [chameha](https://github.com/sorabbyngo-os/chameha) | Conversational interface. |
| [ai-terminal](https://github.com/sorabbyngo-os/ai-terminal) | Rust-based terminal project with optional AI assistance. |
| [vanta-terminal](https://github.com/sorabbyngo-os/vanta-terminal) | Terminal experience associated with Vanta. |

### AI and context
| Repository | Description |
| --- | --- |
| [aion](https://github.com/sorabbyngo-os/aion) | AI runtime and control plane. |
| [objectspace](https://github.com/sorabbyngo-os/objectspace) | Object, relationship, workspace, scene, and spatial context architecture. |

### Device communication and storage
| Repository | Description |
| --- | --- |
| [byngonet](https://github.com/sorabbyngo-os/byngonet) | Secure device communication and coordination. |
| [sorabbyngofs](https://github.com/sorabbyngo-os/sorabbyngofs) | Filesystem and storage services. |

### Security and recovery
| Repository | Description |
| --- | --- |
| [sentinel](https://github.com/sorabbyngo-os/sentinel) | Host and runtime monitoring. |
| [sorabbyngo-cyberwall](https://github.com/sorabbyngo-os/sorabbyngo-cyberwall) | Network security and firewall component. |
| [sorabbyngo-security](https://github.com/sorabbyngo-os/sorabbyngo-security) | Security engineering and assurance. |
| [self-healing](https://github.com/sorabbyngo-os/self-healing) | Existing repository being evolved into The Fixer. |

### Hardware and system foundation
| Repository | Description |
| --- | --- |
| [hal](https://github.com/sorabbyngo-os/hal) | Hardware abstraction layer. |
| [sorabbyngo-base](https://github.com/sorabbyngo-os/sorabbyngo-base) | Base operating system and image definitions. |
| [sorabbyngo-rpms](https://github.com/sorabbyngo-os/sorabbyngo-rpms) | First-party RPM packaging and repository tooling. |

### Application platform and development
| Repository | Description |
| --- | --- |
| [vanta-app-platform](https://github.com/sorabbyngo-os/vanta-app-platform) | Application discovery and launch platform. |
| [vanta-app-sdk](https://github.com/sorabbyngo-os/vanta-app-sdk) | Application development SDK. |
| [sorabbyngo-app-store](https://github.com/sorabbyngo-os/sorabbyngo-app-store) | Application store. |
| [byngo-press](https://github.com/sorabbyngo-os/byngo-press) | Experimental compression project. |

## Repository consolidation
Some existing repositories are migration sources rather than separate long-term architectural authorities.
- CML, cognitive-runtime, and AI sandbox capabilities are being consolidated into AION.
- Host-monitoring responsibilities from OS Watchdog and sentinel-runtime are being consolidated into Sentinel.
- Network-security responsibilities from sentinel-runtime belong in Cyberwall.
- Device communication work from sorabbyngo-superdevice is being consolidated into Byngonet.
- The self-healing project is being evolved into The Fixer.
These migrations are part of the ongoing codebase cleanup and architectural realignment.
## Where to start
| Goal | Repository |
| --- | --- |
| Explore the desktop | [Vanta](https://github.com/sorabbyngo-os/vanta) |
| Understand AI execution and authorization | [AION](https://github.com/sorabbyngo-os/aion) |
| Explore spatial context | [ObjectSpace](https://github.com/sorabbyngo-os/objectspace) |
| Explore device communication | [Byngonet](https://github.com/sorabbyngo-os/byngonet) |
| Explore host monitoring | [Sentinel](https://github.com/sorabbyngo-os/sentinel) |
| Explore network security | [Cyberwall](https://github.com/sorabbyngo-os/sorabbyngo-cyberwall) |
| Understand the system foundation | [Sorabbyngo Base](https://github.com/sorabbyngo-os/sorabbyngo-base) |

## Contributing
Issues, technical discussion, documentation improvements, and pull requests are welcome.

Before making substantial changes, read the relevant repository documentation and discuss changes that affect architecture or component boundaries.

Keep implementation claims aligned with verified behavior. Preserve component ownership and the user's authority over system operations.
