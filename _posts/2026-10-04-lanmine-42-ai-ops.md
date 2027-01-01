---
layout: post
title: "Lanmine 42: Testing AI Ops"
date: 2026-10-04
author: hermanl0
categories: blog
---

<img src="/img/lm42-hall-1.jpg" alt="The Lanmine 42 hall at night, lit by green and red LED strips" width="1000">

Lanmine 42 ran from 1 to 4 October 2026 in Hvalerhallen. At [Lanmine 41]({% post_url 2026-02-26-lanmine-41-10g-party %}) the lesson was to keep the network simple. This time I kept that idea and tested something new on top of it: using AI agents to help plan and operate the network.

---

## The Setup

<img src="/img/lm42-gear.jpg" alt="A stack of Cisco switches, a flight case and optics before the event" width="1000">

The agents ran in `tmux` on a management host, and I used them from a terminal app on my phone. I could type a short question from anywhere in the hall, or from bed, and get an answer based on the live network.

| Tool | Used for |
|------|----------|
| **OpenCode** | Planning and configuration before the event |
| **Claude Code** | Checks and troubleshooting during the event |

The team's public notes are at [github.com/Lanmine/lanmine_tech](https://github.com/Lanmine/lanmine_tech).

---

## Before the Event: Planning

<img src="/img/lm42-linknet.png" alt="OpenCode asking which side of the /30 linknet belongs to the gateway" width="400">

Three days before doors opened, the agent was working on the gateway's uplink. It had the /30 linknet, but not which of the two usable addresses was ours.

It suggested the usual convention, then stopped and asked, because a wrong guess would touch the WAN uplink. It also left the participant /24 as a placeholder until we had the real one.

The day after, a speed test from the tech room showed about 1 Gbit/s in both directions, with 3.41 ms ping:

<img src="/img/lm42-speedtest.jpg" alt="Speed test showing 1023.70 Mbit/s down and 1014.19 Mbit/s up" width="500">

---

## During the Event

<img src="/img/lm42-hall-2.jpg" alt="Participants at their desks during Lanmine 42" width="1000">

### "ive been sleeping"

<img src="/img/lm42-log-check.png" alt="Claude Code summarising overnight problems on the gateway, core and edge switches" width="400">

On Friday morning I asked for a log check of the gateway, core and edge switches. Thirty seconds later I had a summary:

- A port on `edge04` was flapping
- The clock on `edge04` was stuck in January, probably because it had never synced to NTP
- An access point was triggering port security violations on the gateway
- A spare 10G port on the gateway had come up at 01:49
- The core had logged spanning tree disputes on the uplink to `edge04`

It put the flapping port first and offered to check what was plugged into it.

### Checking the ACL

<img src="/img/lm42-acl-check.png" alt="Claude Code reporting on the ACL and identifying a UniFi Controller" width="400">

Participants get public addresses, so the access list on the gateway matters. The agent reported that the nine ports we blocked were catching thousands of probes from the internet.

The one open port it found belonged to a Raspberry Pi. I asked it to `curl` the Pi, and it identified a UniFi Controller from the certificate and the redirect to `/manage`. That was a known device, used to manage the access points.

### Running out of addresses

<img src="/img/lm42-dhcp-check.png" alt="DHCP check showing 221 leased addresses and 23 available" width="400">

By Friday evening, `dhcp check` was a complete prompt. The answer was 221 leases, up from 212, with 23 addresses left. That is 91% of the pool.

My next prompt was going to be "oh no".

---

## What to Watch Out For

**Causes need checking.** The overnight summary said the spanning tree disputes were "directly caused" by the flapping port. But the disputes were logged on 30 September, and the clock on `edge04` was wrong, so its log timestamps could not be lined up with the core. The explanation is plausible, but the summary stated it as fact.

**Permissions are a trade-off.** Claude Code ran with permission prompts bypassed, so it did not ask before running commands. That is convenient on a phone, but it puts all the trust in the agent and the access it has been given. My [chat-ops bot]({% post_url 2026-09-10-chat-ops-test-01 %}) takes the opposite approach, with a sandbox and read-only access.

**Context fills up.** The session showed 96% context used on Friday morning and 100% an hour later. An event that lasts several days needs shorter sessions, with the important notes kept in files.

---

## Summary

The agents were most useful for small questions that normally mean logging in to several devices: what happened overnight, what is this host, how many addresses are left. They were quick at collecting and summarising. Deciding what was true, and what to do about it, was still our job.
