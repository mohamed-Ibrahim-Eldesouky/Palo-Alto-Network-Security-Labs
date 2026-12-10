# Lab 01 – Configuring TCP/IP and a Virtual Router

## 1. Overview

This lab focuses on configuring Layer 3 Ethernet interfaces and establishing routing functionality on a Palo Alto Networks Next-Generation Firewall (NGFW).

The objective is to establish connectivity between an internal client network and the firewall, configure a virtual router, and verify network communication.

**Platform:** Palo Alto Networks NGFW  
**Environment:** NETLAB+ Virtual Lab  
**Category:** Network Security / Firewall Administration

## 2. Objectives

By completing this lab, I practiced the following:

- Configuring Ethernet interfaces in Layer 3 mode.
- Assigning IPv4 addresses to firewall interfaces.
- Associating interfaces with Security Zones.
- Configuring Management Profiles.
- Creating and configuring a Virtual Router.
- Configuring a default static route.
- Committing firewall configuration changes.
- Testing network connectivity using ICMP (Ping).
- Verifying firewall management access through HTTPS.

## 3. Lab Environment

### Network Configuration

| Device | IP Address | Role |
|---|---|---|
| Client | 192.168.1.20 | Internal endpoint |
| Firewall | 192.168.1.254 | Initial management address |
| Firewall Ethernet1/2 | 192.168.1.1/24 | Inside gateway |
| Default Next Hop | 203.0.113.1 | Upstream gateway |

### Firewall Interfaces

| Interface | Configuration |
|---|---|
| Ethernet1/1 | Upstream interface |
| Ethernet1/2 | Layer 3 – Inside |
| Virtual Router | VR-1 |
| Security Zone | inside |
| Management Profile | allow-mgmt |

## 4. Implementation

### Step 1 – Load the Initial Configuration

Accessed the Palo Alto firewall management interface through HTTPS.

Loaded the provided configuration snapshot:

`pan-cf-lab-01.xml`

After loading the configuration, I verified the task status and committed the changes.

**Key concept:** A configuration snapshot provides a predefined starting configuration for the lab environment.

### Step 2 – Configure the Layer 3 Interface

Navigated to:

`Network → Interfaces → Ethernet`

Selected `ethernet1/2` and configured:

- Interface Type: Layer3
- Security Zone: inside
- IPv4 Address: 192.168.1.1/24
- Management Profile: allow-mgmt

The interface now operates as a Layer 3 interface with an assigned IPv4 address.

**Key concept:** A Layer 3 firewall interface can participate in IP routing and serve as a gateway for an attached network.

### Step 3 – Configure the Management Profile

Assigned the `allow-mgmt` Management Profile to the inside interface.

This profile allows selected management services, including:

- Ping (ICMP)
- HTTPS management access
- SSH management access

**Security consideration:**

Management services should be restricted to trusted administrative networks and authorized hosts.

Exposing administrative access on a production-facing interface increases the attack surface.

### Step 4 – Create a Virtual Router

Navigated to:

`Network → Virtual Routers`

Created a virtual router with the following configuration:

- Name: VR-1
- Interface 1: ethernet1/1
- Interface 2: ethernet1/2

The virtual router provides the Layer 3 routing functionality required to route traffic between connected networks.

### Step 5 – Configure the Default Static Route

Created a static IPv4 route with the following settings:

| Parameter | Value |
|---|---|
| Name | default-route |
| Destination | 0.0.0.0/0 |
| Interface | ethernet1/1 |
| Next Hop Type | IP Address |
| Next Hop | 203.0.113.1 |

**Key concept:**

The default route (0.0.0.0/0) acts as the gateway of last resort.

When the firewall receives traffic destined for a network that is not present in its routing table, it can forward the traffic to the configured next-hop gateway.

### Step 6 – Commit Configuration

Committed the firewall configuration after completing the interface and virtual router settings.

**Important distinction:**

- Candidate Configuration: Changes that have been configured but not yet activated.
- Running Configuration: The active configuration currently used by the firewall.
- Commit: Applies the candidate configuration to the running configuration.

## 5. Verification and Testing

### Test 1 – Initial Connectivity Check

Before configuring the inside interface, executed:

```bash
ping 192.168.1.1
```

**Expected result:** Destination Host Unreachable.

This established the initial connectivity problem in the lab.

### Test 2 – Verify Firewall Reachability

After configuring the interface and committing the changes, executed:

```bash
ping 192.168.1.1
```

**Expected result:** Successful ICMP replies from the firewall.

This confirms connectivity between the internal client and the firewall's inside interface.

### Test 3 – Verify HTTPS Management Access

Opened the following URL in Chromium:

```text
https://192.168.1.1
```

Verified that the Palo Alto firewall login interface was accessible.

**Verification result:** The firewall management interface was reachable over HTTPS.

## 6. Key Technical Concepts Learned

| Concept | Practical Understanding |
|---|---|
| Layer 3 Interface | Enables IP-based communication through a firewall interface. |
| Security Zone | Groups interfaces and provides a basis for security policy enforcement. |
| Management Profile | Controls which management services are accessible through an interface. |
| Virtual Router | Provides routing functionality for connected networks. |
| Static Route | Defines an explicit path to a destination network. |
| Default Route | Provides a route for destinations not otherwise known. |
| Commit | Activates configuration changes. |
| ICMP | Helps verify IP connectivity between devices. |

## 7. Security Considerations

During this lab, I identified several important security practices:

1. Restrict firewall management access to trusted administrative networks.
2. Avoid exposing HTTPS and SSH management services to untrusted networks.
3. Apply the principle of least privilege when configuring management access.
4. Use appropriate Security Policies to control traffic between zones.
5. Verify routing and security policies independently when troubleshooting connectivity.

**Important:** Routing configuration alone does not authorize traffic through the firewall. Security Policies must also permit the relevant traffic.

## 8. Conclusion

This lab provided practical experience with the foundational network configuration of a Palo Alto Networks Next-Generation Firewall.

I configured Layer 3 interfaces, assigned security zones, created a virtual router, configured a default static route, and verified connectivity using ICMP and HTTPS.

These concepts provide a foundation for more advanced firewall administration, network segmentation, traffic control, and security policy configuration.

## 9. References

- Palo Alto Networks Documentation: https://docs.paloaltonetworks.com/
- Network Development Group (NDG): https://www.netdevgroup.com/

**Lab Source:** Cybersecurity Foundation V2 – Lab 1, Network Development Group (2022).

---

*This documentation summarizes my practical lab implementation and technical understanding. It is not a reproduction of the original lab manual.*
