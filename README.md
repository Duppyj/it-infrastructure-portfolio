# IT Infrastructure & Technical Support Portfolio

**Joshua Tapia** · Independent IT Support Technician  
[LinkedIn](https://www.linkedin.com/in/joshua-t-401738212/)

I provide hands-on technical support for residential clients, including network design and troubleshooting, Windows PC hardware and software support, device organization, client onboarding, and authorized remote administration. This portfolio documents practical projects and the reasoning behind my technical decisions.

## Featured case study — Two-story residential network modernization

**Timeline:** Late 2024–2025 (approximate)  
**Scope:** Residential network redesign, staged implementation, and post-installation support  
**My responsibilities:** Network design, hardware selection, gateway and mesh configuration, physical route planning, installation coordination, assisted cable testing, troubleshooting, and client handoff

### Challenge

A large two-story residence relied on a single Xfinity XB8 gateway in a downstairs bedroom. Rooms upstairs and the living area on the opposite side of the home experienced weak wireless coverage and intermittent connectivity. The network also needed to support gaming, smart-home equipment, and multiple household devices.

The objective was dependable connectivity throughout the residence without unnecessarily expensive equipment or visible cabling.

### Implementation

1. **Assess and establish a foundation.** Built a custom Windows gaming PC and began migrating the network to TP-Link Deco BE25 Wi-Fi 7 mesh equipment. Configured the XB8 in bridge mode so the primary Deco could perform routing.
2. **Identify the next bottleneck.** The initial two-node deployment improved the network, but wireless backhaul and distant rooms remained limiting factors.
3. **Deploy wired backhaul.** Planned permanent cable routes and termination locations; coordinated Cat6A in-wall runs with a separate installer and assisted in testing the terminated connections. Connected the upstairs Deco via a five-port 2.5GbE switch.
4. **Expand selectively.** Diagnosed remaining living-area coverage problems, coordinated another Ethernet run, and added a third wired Deco. Concealed the nodes in practical locations while preserving useful coverage.
5. **Organize for maintainability.** Used numbered cable labels to identify switch ports, considered the equipment's thermal characteristics, and consulted TP-Link about hardware revisions before selecting a newer switch revision.
6. **Match equipment to requirements.** Kept the core multi-gigabit-capable and used a lower-cost 1GbE switch upstairs for a gaming console; used short Cable Matters Cat8 patch cables where the price was comparable with Cat6A and Cat6A for longer permanent runs. The Cat8 choice was a purchasing decision, not a claim of a measurable speed improvement.

### Final logical topology

Reconstructed from the deployment. Diagram shows logical connections, not a floor plan; actual addresses, credentials, network names, and household identities are omitted.

```mermaid
flowchart TD
    Internet["Xfinity internet"] --> XB8["XB8 gateway · bridge mode"]
    XB8 -->|"WAN"| Main["Primary TP-Link Deco BE25 · router"]
    Main -->|"LAN · port 1"| Core["5-port 2.5GbE switch"]
    Core -->|"Port 2 · Cat6A backhaul"| Upper["Upstairs Deco BE25"]
    Core -->|"Port 3 · Cat6A backhaul"| Living["Living-area Deco BE25"]
    Core -->|"Port 4"| PC["Windows gaming PC"]
    Core -->|"Port 5"| Hue["Philips Hue Bridge"]
    Upper --> Edge["1GbE edge switch"]
    Edge --> Xbox["Xbox Series S"]
```

### Core switch port inventory

| Port | Connected equipment | Purpose |
| --- | --- | --- |
| 1 | Primary Deco BE25 | LAN connection to routing equipment |
| 2 | Upstairs Deco BE25 | Wired mesh backhaul |
| 3 | Living-area Deco BE25 | Wired mesh backhaul |
| 4 | Gaming PC | Wired endpoint |
| 5 | Hue Bridge | Smart-home connectivity |

All five main-switch ports were allocated in the final configuration. The upstairs edge switch provided extra low-cost connectivity. Port assignment is reconstructed from my recollection rather than a retained installation record.

### Hardware and design decisions

| Component | Selection | Reason |
| --- | --- | --- |
| ISP gateway | Xfinity XB8, bridge mode | Retain the ISP connection while using the Deco system for routing |
| Mesh network | Three TP-Link Deco BE25 Wi-Fi 7 nodes | Address multiple coverage areas; wired backhaul for the distant nodes |
| Core switch | TP-Link five-port 2.5GbE unmanaged switch | Multi-gigabit-capable connectivity for the core and wired nodes |
| Edge switch | 1GbE switch; exact model not retained | Economical wired connectivity for the console |
| Permanent cabling | Cat6A Ethernet | Long in-wall runs and wired backhaul |
| Short patch cabling | Cable Matters Cat8 Ethernet | Comparable purchase price at the time; no performance advantage claimed |
| Device management | Descriptive equipment names and numbered physical labels | Make connected devices and cable endpoints easier to identify |

The core switch cost approximately $65 at the time, while the 1GbE edge switch cost roughly $8–10, based on recollection. The recalled edge switch price was approximately $55–57 lower than the recalled core switch price. This is an illustrative historical comparison, not an invoice-verified savings figure.

### Validation and outcomes

- Assisted the installer in testing terminated Ethernet connections.
- Evaluated connectivity as each new wired mesh node was introduced.
- Addressed the remaining upstairs and living-area coverage gaps through staged expansion.
- Received very positive feedback from household members after the final expansion.
- Observed mobile Wi-Fi speeds around 1 Gbps or higher under favorable conditions, based on recollection. No formal benchmark logs, uniform minimum-speed guarantee, uptime measurements, or certified cable-test report are retained.
- Distinguished a later upstream ISP outage from local network connectivity issues.

The installation was a residential project, and the permanent cable runs and terminations were performed by another installer. I was responsible for the network design, equipment selection and configuration, coordination, and assisted testing.

## Case study — Wireless-backhaul mesh optimization

**Scope:** Separate five-bedroom, two-story, multi-family residential network with multiple high-performance computers.  
**Timeline:** Date not retained.  
**My responsibilities:** Hardware selection and deployment, custom Windows PC builds, mesh configuration, node placement, wired endpoint connectivity, latency testing, and optimization.

### Challenge and approach

The household experienced high and inconsistent latency in competitive games. I deployed high-end TP-Link Deco mesh equipment using wireless backhaul between nodes, rather than permanent in-wall Ethernet runs.

- Iterated the placement of the Deco units to obtain more effective signal distribution across both floors and five bedrooms.
- Connected computers directly to nearby Deco nodes with Ethernet while retaining wireless backhaul between the mesh nodes.
- Supported multiple custom-built Windows computers and a Mac within the household.
- Tested network latency and in-game latency on the connected systems, using the results to evaluate placement and connectivity.

### Reported results

| Metric | Before optimization | After optimization |
| --- | --- | --- |
| Observed gaming/network latency | Approximately 67 ms average; spikes above 100 ms | Within approximately 14 ms during observed tests |

The measurements are my recollection of real-world tests, including competitive games; retained benchmark logs, test locations, server conditions, and test methodology are unavailable. The results are not a guaranteed latency target or a controlled comparison. The exact high-end Deco model and deployment date have not been independently confirmed, so they are not listed.

This project demonstrates wireless mesh placement, hybrid wired/wireless architecture, performance-oriented troubleshooting, endpoint setup, and iterative validation without requiring permanent cable installation.

## Additional case study — Residential Wi-Fi 7 mesh network deployment

**Timeline:** November 2026  
**Scope:** A separate multi-story residential property serving multiple high-performance desktop computers.

- Planned and deployed a Wi-Fi 7 mesh network for the property's coverage and device requirements.
- Selected equipment and planned node placement to balance coverage, bandwidth and the needs of the connected desktop systems.
- Validated connectivity after installation and provided follow-up support.

This was a distinct engagement from both the 2024–2025 wired-backhaul modernization and the wireless-backhaul latency optimization above. No benchmark results, exact hardware model, or additional topology details are stated for this project because those details have not been confirmed.

## Client onboarding and remote support

Across independent support engagements, I take a maintainability-first approach:

- Rename devices in the network management app using recognizable device types and locations, for example, replacing an opaque manufacturer-generated name with “Living Room TV” or “TCL Smart TV.”
- Hand over the management software to clients so they retain visibility and control of their own networks.
- Advise clients on DNS resolver options, offering Cloudflare as the preferred resolver and Google Public DNS as an alternate where appropriate. The alternate is another resolver choice, not a guaranteed strict failover sequence.
- Offer optional delegated manager access rather than requiring clients to give me their account credentials.
- Use client-authorized TP-Link cloud management to inspect device connectivity and configuration from a mobile device.
- Have resolved multiple client issues remotely, avoiding an on-site visit when the issue could be addressed from the management app.

## Technical skills demonstrated

- Residential network design and staged rollout
- Wi-Fi 7 mesh networking, wired Ethernet backhaul, and network switching
- ISP gateway bridge mode and network configuration
- Connectivity troubleshooting, coverage assessment, issue isolation, and DNS resolver selection
- Hardware selection, budget-aware procurement, and vendor consultation
- Installation coordination, cable identification, and assisted connection testing
- Client onboarding, device inventory organization, and authorized remote technical support
- Technical documentation and dependable follow-up

## Additional practical experience

- **Compact residential mesh deployment:** Configured a smaller household network using two Deco BE25 nodes and an Ethernet switch, supporting a family with two gamers. This is an additional independent installation; detailed topology, dates, and measured performance have not been recorded here.
- **Personal multi-gigabit network:** 10GbE and Wi-Fi 7 infrastructure, ISP bridge mode, LAN/WAN configuration, Tailscale remote access, and Wake-on-LAN.
- **Windows PC support:** Component compatibility, assembly, hardware and software fault isolation, repair and upgrades, BIOS/UEFI and driver updates, Windows installation and migration, system stability testing, technical issue reporting, and reliability guidance.

These examples represent hands-on residential and personal projects, not claimed enterprise production experience or formal certifications. The case studies were retrospectively documented from first-hand project recollections; approximate dates, prices and observed results are identified as such.
