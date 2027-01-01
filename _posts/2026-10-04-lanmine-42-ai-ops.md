---
layout: post
title: "Lanmine 42: Testing AI Ops"
date: 2026-10-04
author: hermanl0
categories: blog
image: /img/thumbs/lanmine-42.jpg
---

<img src="/img/lm42-stage.jpg" alt="The Lanmine 42 stage, with The Meaning of LAN panda artwork on the big screen" width="1000">

Lanmine 42 ran from 1 to 4 October 2026 in Hvalerhallen. At [Lanmine 41]({% post_url 2026-02-26-lanmine-41-10g-party %}) the lesson was to keep the network simple. This time we kept that idea and tested something new on top of it: using AI agents to help plan and operate the network.

<img src="/img/lm42-hall-1.jpg" alt="The Lanmine 42 hall at night, lit by green and red LED strips" width="1000">

---

## The Setup

<img src="/img/lm42-gear.jpg" alt="A stack of Cisco switches, a flight case and optics before the event" width="1000">

The agents ran in `tmux` on a management host, and we used them from a terminal app on a phone. We could type a short question from anywhere in the hall, or from bed, and get an answer based on the live network.

| Agent | Models |
|-------|--------|
| **OpenCode** | Local LLMs delivered by Blix AI, such as Qwen and Kimi |
| **Claude Code** | Various models |

We used both before and during the event, for planning, checks and troubleshooting.

Our public notes are at [github.com/Lanmine/lanmine_tech](https://github.com/Lanmine/lanmine_tech).

### Network

<div class="mermaid">
flowchart TB
  isp["ISP (Blix)"]
  gw1["gw1: Catalyst 9300"]
  gw2["gw2: Catalyst 9300 (standby)"]
  core1["core1: Nexus"]
  core2["core2: Nexus"]
  edge["Edge: Catalyst 2960X"]
  users["Participants"]
  isp ---|10G| gw1
  gw1 -.-|HSRP| gw2
  gw1 --- core1
  gw1 --- core2
  core1 ---|10G| edge
  core2 ---|10G| edge
  edge ---|1G| users
</div>

Dual core switches were another goal after Lanmine 41, and this time we had two. Most of the edge switches had a 10G uplink to each of them. The first gateway held the connection to the ISP, with a second one as warm standby.

| Layer | Hardware | Role |
|-------|----------|------|
| **Gateway** | 2x Catalyst 9300 | Routing, DHCP and access lists |
| **Core** | 2x Nexus | Connects the gateways and edge switches |
| **Edge** | Catalyst 2960X | 1G ports for participants |

Participants had their own VLAN with public addresses, separate from the VLANs for switch management and servers. The configuration is kept in git at [github.com/LANmine/lanmine_infra](https://github.com/LANmine/lanmine_infra/tree/main/network), where changes go through a pull request and are applied with Ansible.

### Double out-of-band

<img src="/img/lm42-tech-desk.jpg" alt="Opengear console server and Cisco ISR with 4G/LTE antennas on top of a flight case" width="1000">

Out-of-band management was on the list of future plans after Lanmine 41. This time it was in place, and doubled: an Opengear and a Cisco ISR, each with its own 4G/LTE connection. That meant two ways in to the equipment that did not depend on the event network itself.

The case also holds the Linux management machine the agents ran on, which has access to the LAN networks. With out-of-band access to the case, we could still reach the agents if the event network went down.

---

## During the Event

<img src="/img/lm42-hall-2.jpg" alt="Participants at their desks during Lanmine 42" width="1000">

### Simple daily log check

<img src="/img/lm42-log-check.png" alt="Claude Code summarising overnight problems on the gateway, core and edge switches" width="400">

On Friday morning we asked for a log check of the gateway, core and edge switches. Thirty seconds later we had a summary:

- A port on `edge04` was flapping
- The clock on `edge04` was stuck in January, probably because it had never synced to NTP
- An access point was triggering port security violations on the gateway
- A spare 10G port on the gateway had come up at 01:49
- The core had logged spanning tree disputes on the uplink to `edge04`

### Checking the ACL

<img src="/img/lm42-acl-check.png" alt="Claude Code reporting on the ACL and identifying a UniFi Controller" width="400">

Participants get public addresses, so the access list on the gateway matters. The agent reported that the nine ports we blocked were catching thousands of probes from the internet.

The one open port it found belonged to a Raspberry Pi. We asked it to `curl` the Pi, and it identified a UniFi Controller from the certificate and the redirect to `/manage`. That was a known device, used to manage the access points.

### Running out of addresses

<img src="/img/lm42-dhcp-check.png" alt="DHCP check showing 221 leased addresses and 23 available" width="400">

By Friday evening, `dhcp check` was a complete prompt. The answer was 221 leases, up from 212, with 23 addresses left. That is 91% of the pool.

<img src="/img/lm42-hall-3.jpg" alt="The hall during Lanmine 42, seen from the floor" width="1000">

{% include mermaid.html %}
