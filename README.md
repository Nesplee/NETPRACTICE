<div align="center">
  <img src=".assets/banner.png" width="100%" alt="net_practice banner" />

  <p>
    <b>Ten simulated networks, each broken in a different way: fix the IP addressing, subnet masks, and routing tables until every host can reach its target.</b>
  </p>

  <p>
    <a href="https://42lausanne.ch"><img src="https://img.shields.io/badge/42-Lausanne-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Lausanne" /></a>
    <img src="https://img.shields.io/badge/Networking-1a1a2e?style=for-the-badge" alt="Networking" />
    <img src="https://img.shields.io/badge/grade-100%2F100-5ec8c5?style=for-the-badge" alt="Grade 100/100" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/-Overview-2b3137?style=flat-square" alt="Overview" />
    <img src="https://img.shields.io/badge/-Highlights-2b3137?style=flat-square" alt="Highlights" />
    <img src="https://img.shields.io/badge/-Build%20%26%20Usage-2b3137?style=flat-square" alt="Build & Usage" />
    <img src="https://img.shields.io/badge/-Design%20Notes-2b3137?style=flat-square" alt="Design Notes" />
    <img src="https://img.shields.io/badge/-Level%20Progression-2b3137?style=flat-square" alt="Level Progression" />
    <img src="https://img.shields.io/badge/-Result-2b3137?style=flat-square" alt="Result" />
  </p>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="overview"></a>
<h2 align="center">Overview</h2>

<div align="center">

`NetPractice` hands you a small, already-drawn network, mostly broken, and asks you to
fix it: assign the right IP addresses, pick the right subnet masks, and configure routes
so that every host and router can reach the targets a level's goals specify. Nothing here
touches real infrastructure; a local web app (10's it own tiny HTTP server via `run.sh`)
simulates hosts, switches, routers, and even a fictitious internet uplink, and checks each
submitted configuration against the level's reachability goals in the browser.

10 levels, each one adding exactly one new networking concept on top of the last: from
two hosts on the same subnet to a two-router topology with CIDR notation and multi-hop
routing tables.

**[Read the full subject](netpractice.pdf)**

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="highlights"></a>
<h2 align="center">Highlights</h2>

- **Every level is a broken network, not a blank one.** The topology, hosts, and links are already drawn; only a subset of fields (an IP, a mask, a gateway, a route) are actually editable, everything else is fixed context.
- **Difficulty scales by device count and concept, level by level.** Level 1 is 4 hosts with no router at all; by level 10 there are 2 routers, a switch, and a simulated internet uplink, with 9 separate routing-table entries to get right.
- **CIDR notation shows up alongside dotted-decimal masks.** Some levels expect a mask written as `/26` instead of `255.255.255.192`, so both notations have to be understood as the same thing, not just one memorized format.
- **Routing tables are evaluated top to bottom, first match wins.** A route entry ordered before a more specific one can silently shadow it, exactly like a real router's longest-prefix-match behavior simplified into "first match only."
- **Every login gets its own randomized addressing.** IP octets are generated per login (`[a].[b].[c]` placeholders in the level data) so the same level can't be solved by copying someone else's exact numbers, only their reasoning.
- **Each solved level exports its own config file.** The `Get my config` button downloads the finished configuration, which is what actually gets submitted and peer-evaluated, not a screenshot of the diagram.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="build--usage"></a>
<h2 align="center">Build & Usage</h2>

```bash
cd net_practice.1.9/net_practice
./run.sh
# starts a local Python HTTP server and opens the training interface in your browser
```

If the script can't open a browser automatically:

```bash
python3 -m http.server 49242
# then open http://localhost:49242 manually
```

Enter your 42 intranet login on the welcome screen to get your personal (randomized)
configuration for each level, solve it directly in the browser, then use **Get my config**
to export the result before moving to the next level.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="design-notes"></a>
<h2 align="center">Design Notes</h2>

The exercise is entirely about addressing logic; there's no code to write, only a network
diagram to make consistent.

> [!NOTE]
> **A subnet mask defines which part of an address is "network" and which part is "host."** Two interfaces can only talk directly if their masked network portion matches; a mask that's too narrow or too wide breaks reachability even with an otherwise plausible-looking IP.

> [!IMPORTANT]
> **A host outside its own subnet needs a gateway, not just an IP.** Once a target is unreachable directly, the packet has to be handed off to a router's interface on the same subnet as the host, and that router needs its own route back.

> [!TIP]
> **CIDR notation (`/24`) and dotted-decimal notation (`255.255.255.0`) describe the exact same mask.** Being able to convert between the two on sight is what makes the later levels' routing tables readable at a glance instead of requiring a calculation every time.

> [!WARNING]
> **Routing tables are matched top to bottom, and only the first match applies.** A broad `0.0.0.0/0` default route placed before a more specific route will catch traffic that was supposed to hit the specific route instead; order inside the table matters as much as the routes themselves.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="level-progression"></a>
<h2 align="center">Level Progression</h2>

<table width="100%">
<tr><th width="10%">Level</th><th width="30%">Topology<img src=".assets/spacer.png" width="900" height="1" alt="" /></th><th>New Concept</th></tr>
<tr><td align="center"><code>01</code></td><td align="center">4 hosts, 2 direct links</td><td>Assigning a valid IP address within a given subnet</td></tr>
<tr><td align="center"><code>02</code></td><td align="center">4 hosts, 2 direct links</td><td>CIDR notation for subnet masks</td></tr>
<tr><td align="center"><code>03</code></td><td align="center">3 hosts, 1 switch</td><td>Shared-subnet addressing through a switch</td></tr>
<tr><td align="center"><code>04</code></td><td align="center">2 hosts, 1 router, 1 switch</td><td>A router interface as a gateway between subnets</td></tr>
<tr><td align="center"><code>05</code></td><td align="center">2 hosts, 1 router</td><td>Configuring a host's default route</td></tr>
<tr><td align="center"><code>06</code></td><td align="center">1 host, 1 router, 1 switch, internet uplink</td><td>Routing toward a simulated internet gateway</td></tr>
<tr><td align="center"><code>07</code></td><td align="center">2 hosts, 2 routers</td><td>Multi-hop routing across two routers</td></tr>
<tr><td align="center"><code>08</code></td><td align="center">2 hosts, 2 routers, internet uplink</td><td>Combining multi-hop routing with an internet route</td></tr>
<tr><td align="center"><code>09</code></td><td align="center">4 hosts, 2 routers, 1 switch, internet uplink</td><td>A larger topology with 11 routing-table entries to reconcile</td></tr>
<tr><td align="center"><code>10</code></td><td align="center">4 hosts, 2 routers, 1 switch, internet uplink</td><td>The full topology, solved with CIDR masks throughout</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="skills-developed"></a>
<h2 align="center">Skills Developed</h2>

<table width="100%">
<tr><th>Learning Outcome<img src=".assets/spacer.png" width="900" height="1" alt="" /></th><th width="28%">Piscine Skill Area</th></tr>
<tr><td>TCP/IP addressing: IP, subnet mask, network vs. host portion</td><td align="center">Network & System Administration</td></tr>
<tr><td>Default gateways and multi-hop routing tables</td><td align="center">Network & System Administration</td></tr>
<tr><td>Converting between CIDR and dotted-decimal notation</td><td align="center">Rigor</td></tr>
<tr><td>Debugging a network from goal-oriented log output</td><td align="center">Rigor</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="result"></a>
<h2 align="center">Result</h2>

<div align="center">
  <img src=".assets/100.png" alt="net_practice grade" width="220px" />
  <br/>
  <sup><i>Validated on July 10, 2025</i></sup>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<div align="center">

<sub>42 Lausanne · Common Core</sub>

</div>
