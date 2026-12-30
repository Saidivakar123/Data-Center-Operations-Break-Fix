# Data Center Infrastructure Consolidation & Break-Fix Operations

## Project Overview

An independent data center operations lab demonstrating rack consolidation, server infrastructure planning, network troubleshooting, hardware break-fix procedures, asset management, and incident management.

The project combines practical Cisco Packet Tracer troubleshooting with enterprise server maintenance documentation based on Dell PowerEdge R740 infrastructure.

## Rack Architecture

![Data Center Rack Consolidation](Rack-Design/Data_Center_Rack_Consolidation.png)

Designed a consolidation plan to migrate infrastructure from two existing 42U racks into a single 42U rack while retaining server and network capacity.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Server Hardware | Dell PowerEdge R740 |
| Network Hardware | Cisco Nexus 3016, Cisco Catalyst 2960 |
| Hardware Diagnostics | iDRAC9, PERC RAID, Lifecycle Controller |
| Network Simulation | Cisco Packet Tracer |
| Networking | TCP/IP, ICMP, Ethernet, Cisco IOS CLI |
| Infrastructure Design | Draw.io |
| Asset & Incident Management | Microsoft Excel |
| Technical Documentation | Microsoft Word |
| Version Control | GitHub |

## Project Deliverables

| Deliverable | Description |
|---|---|
| [Rack Design](Rack-Design/) | Existing and proposed rack architecture |
| [Network Topology](Network-Topology/) | Functional Packet Tracer network simulation |
| [Hardware Inventory](Hardware-Inventory/) | Inventory of 12 infrastructure assets |
| [Hardware Break-Fix](Break-Fix/) | Five server hardware troubleshooting scenarios |
| [SOP & MOP](SOP-MOP/) | Migration, maintenance and rollback procedures |
| [Incident Management](Documentation/) | Incident tracking and resolution register |
| [Testing Evidence](Testing/) | Network troubleshooting and recovery screenshots |

## Network Topology

Four simulated servers were configured across two Cisco Catalyst 2960 switches.

| Server | IP Address | Switch | Port |
|---|---|---|---|
| SRV-01 | 192.168.10.11 | SW-01 | Fa0/1 |
| SRV-02 | 192.168.10.12 | SW-01 | Fa0/2 |
| SRV-03 | 192.168.10.13 | SW-02 | Fa0/1 |
| SRV-04 | 192.168.10.14 | SW-02 | Fa0/2 |

Subnet: 192.168.10.0/24

Inter-switch connection: GigabitEthernet0/1

## Practical Troubleshooting

### INC-001: Ethernet Cable Failure

- Simulated physical network cable disconnection.
- Identified the affected server through ICMP testing.
- Observed 100% packet loss to the affected server.
- Isolated the fault using network connectivity checks.
- Reconnected the Ethernet cable.
- Confirmed successful connectivity restoration.

![Cable Failure Diagnostics](Testing/03_Cable_Failure_Diagnostics.png)

[View troubleshooting evidence](Testing/)

### INC-002: Switch Port Failure

- Simulated an administratively disabled switch interface.
- Diagnosed interface status using Cisco IOS CLI.
- Restored the interface using the no shutdown command.
- Validated network connectivity through successful ping tests.

Cisco IOS commands used:

```text
enable
show interfaces status
configure terminal
interface fastethernet0/2
shutdown
no shutdown
end
show interfaces status
```

## Server Hardware Break-Fix Scenarios

| Incident | Component | Diagnostic Approach |
|---|---|---|
| INC-003 | RAM | POST and memory diagnostics |
| INC-004 | SSD/HDD | PERC RAID and storage diagnostics |
| INC-005 | PSU | Power supply and redundancy checks |
| INC-006 | NIC | Network interface and connectivity diagnostics |
| INC-007 | Cooling Fan | Thermal monitoring and fan diagnostics |

Each documented scenario includes symptoms, fault isolation, proposed component replacement, safety precautions and post-repair validation.

## Project Results

| Performance Metric | Result |
|---|---|
| Original occupied racks | 2 |
| Proposed occupied racks | 1 |
| Proposed rack count reduction | 50% |
| Original rack utilization | 19.05% |
| Proposed rack utilization | 33.33% |
| Available space in target rack | 28U |
| Infrastructure assets documented | 12 |
| Simulated incidents resolved | 2 |
| Hardware repair scenarios documented | 5 |
| Post-repair packet loss | 0% |

## Skills Demonstrated

- Data Center Operations
- Rack and Stack Planning
- Server Hardware Troubleshooting
- Network Cable Troubleshooting
- Cisco IOS Diagnostics
- Root Cause Analysis
- Hardware Asset Management
- Incident and Change Management
- Power Redundancy Planning
- ESD Safety Procedures
- SOP and MOP Documentation
- Post-Repair Validation
- Technical Documentation

## Scope and Limitations

This project was developed as an independent simulated data center operations lab.

Network configuration, cable failure, switch port failure and connectivity restoration were practically performed in Cisco Packet Tracer.

Physical rack migration, server component replacements, iDRAC diagnostics and RAID recovery were documented as proposed procedures rather than performed on physical enterprise hardware.

Rack consolidation estimates require actual power, cooling, weight and redundancy validation before production implementation.

## Author

**Sai Divakar**

Master of Science in Computer Science

GitHub: [Saidivakar123](https://github.com/Saidivakar123)
