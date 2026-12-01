# buyvm path.net: Is BuyVM still using Path.net, what does $3/month actually cover, and did they move to Terabit.io? (pricing, filters, and setup)

BuyVM's own DDoS page still credits Path.net for the filtering: 3,500 Gbps and 700+ million packets per second, pooled across every protected customer in a location, at **$3.00/month per IP**. But on 26 October 2026 a customer published a support thread saying BuyVM staff told him the company had moved to Terabit.io around September 2026, and that the Stallion control panel had not been updated to match. Both statements are live right now. That gap is the single most useful thing to know before you pay, because the panel is where you configure your rules.

Below: what the $3 actually buys, which application filters exist, how to set rules without locking yourself out, when Anycast is worth $5 instead, and one support case that ran 18 days before it was fixed.

> **Short version for buyers:** one VPS plus one DDoS-protected IP at $3.00/month covers most self-hosters and game server admins. The protected IP cannot be bought on its own; you need an active VPS first. Anycast filtering at $5.00/month only makes sense if you already run a KVM slice in all four BuyVM locations.

👉 [Check the current DDoS-protected IP price and order one](https://my.frantech.ca/aff.php?aff=7343)

## What you can actually buy (verified add-on pricing)

BuyVM sells KVM slices from 512 MB upward, plus a premium "Stallion" tier on AMD EPYC with NVMe, and block storage slabs. The per-slice prices sit behind the order page and are the part of this stack I can't reproduce responsibly in a table that stays accurate for months. The add-on prices below are the ones published on BuyVM's DDoS page, wiki and slice page.

| Service | What you get | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| DDoS Protected IP | One filtered IPv4 in any BuyVM location, draws on a pooled 3,500 Gbps / 700M pps filter | $3.00/mo per IP | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| Anycast DDoS Protection | Filtering for an anycast IP, requires a KVM slice in all four locations | $5.00/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| Bring your own IP block | Protect your own /24 (nothing smaller) | $50.00/mo per /24 | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| Block Storage Slab | 256 GB extra storage, movable between services in the same facility without a reboot | $1.25/mo per 256 GB | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| Automatic backups + snapshots | Backups at 10% of the instance base price ($0.50/mo on 512 MB and 1 GB slices); 5 free snapshots per location | Varies / included | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |

Two things in that table matter more than the rest. The `/24` option is for people who already own address space and got nullrouted, not for a single game server. And the $1.25 block storage slab is the cheapest thing BuyVM sells, which is why people who don't care about DDoS at all end up on the order page.

## What the $3.00/month is really buying

It is a share of a pool, not a pipe.

BuyVM states plainly that the 3,500 Gbps and 700 million packets per second are "not dedicated to you but a pooled resource all protected customers share in each location." Your $3 buys a filtered IP address sitting behind that pool. If a 300 Gbps flood hits Las Vegas, the pool absorbs it and everyone in Las Vegas draws from the same capacity. This is normal for budget protected hosting and it works, but it means the headline number is a ceiling for the whole location, not a guarantee attached to your invoice.

The numbers also disagree with each other across BuyVM's own pages. The DDoS page advertises 3,500 Gbps+; the KVM slices page advertises "500+ gigabits per second" and the same 700M pps for the same $3 add-on. Same product, two figures, no explanation. Neither is dedicated to you.

Coverage is broad on paper. The published list includes volumetric floods, TCP floods, HTTP GET/POST floods, UDP floods and UDP fragmentation, XORDDOS, reflection and amplification attacks (NTP, DNS, Chargen, SSDP/UPNP, SNMP), invalid port numbers, private IP address attacks, Slowloris and RUDY, HOIC and LOIC, and SYN, spoofed SYN and SYN-ACK floods. The wiki adds the older long tail: SSL renegotiation and exhaustion, SIP request floods, Ping of Death, Smurf, Teardrop, Sockstress, ApacheKiller.

Then there is the SLA, which is where the marketing and the contract part ways. BuyVM guarantees 99.9% uptime and explicitly excludes downtime caused by application layer floods. The KVM slices page says the filtered IPv4 addresses protect against "Layer 4 - 7 DDoS attacks." Both can be true at once: L7 attacks may be mitigated, but if they get through and knock you offline, the uptime guarantee doesn't apply. If your problem is HTTP floods rather than a 200 Gbps pipe, you are relying on goodwill, not an SLA.

Ordering mechanics are simple. Protected IPs are issued automatically when you place the order; account activation normally takes five minutes to a few hours. You can buy them at checkout or later from the product upgrade page by entering how many protected IPs you want in the DDoS protection field. You must already have an active VPS with BuyVM, and the option exists in every location BuyVM operates.

👉 [Add a protected IP to an existing or new slice](https://my.frantech.ca/aff.php?aff=7343)

## Path.net or Terabit.io? The documentation and the panel disagree

Here is what each source says, with dates, because the answer depends on which one you trust.

**BuyVM's DDoS page (current, undated):** filtering is sold under a "Path.net DDoS Protection" label, and the order field is literally named after Path.net. The wiki page describing the whole system carries a last-modified date of 20 June 2021 and still says "We use the Path Network for our DDoS Protection on all DDoS Protected IPs," with 3.5 Tbit+ of protection. A third-party directory page updated 6 November 2026 also still lists Path.net as the provider.

**The 26 October 2026 customer update:** after posting publicly, the customer got a reply from Francisco at BuyVM, who apologised and said BuyVM had moved away from Path.net to Terabit.io for DDoS protection around September 2026, and that Stallion had not yet been updated to reflect the new provider's firewall system. That is why a brand-new protected IP showed old Path.net-era rules.

Weigh them accordingly. The official pages are current but clearly not maintained in lockstep with backend changes. The migration claim comes from one customer relaying what staff told him. There is no public announcement, no Terabit.io section on BuyVM's site, and no published Terabit.io capacity, filter list or SLA for BuyVM customers. Do not carry the 3,500 Gbps figure over to Terabit.io; that number belongs to the Path.net-era page.

Practical move: open a ticket before ordering and ask two questions. Which provider currently filters the IPs in the location you're buying, and how do you view and edit that filter's rules in Stallion today. If the answer is "the panel is still catching up," you at least know what you're walking into.

## Application filters: what's on the list, and what isn't

The wiki lists the Path.net application filters available in the panel:

- TeamSpeak 3
- OpenVPN (UDP)
- Half-Life 2 / Source Server
- FiveM Server (BETA)
- RAKNET (Rust, Minecraft Bedrock, Geyser, etc.)
- TCP SYNPROXY (any TCP application)

Some filters are not self-serve. Minecraft and HTTP Layer 7 protection require a ticket, according to the same page.

That list is where the documentation stops being useful for anything newer. The 26 October case is a good illustration: the customer was building a GRE relay for a dedicated server and needed to know whether the existing RakNet filter would interfere with NetherNet traffic, which runs on WebRTC, ICE/STUN, DTLS and SCTP with TCP signalling. Having a RakNet filter tells you nothing about NetherNet. BuyVM's docs don't cover it, and no amount of reading the panel tells you how the upstream filter classifies that traffic. That is a ticket question, and it is exactly the kind of question that sat unanswered for 17 days in the case below.

If your protocol isn't on the list and isn't plain TCP, assume you need to ask.

## How to configure the firewall (and what you're actually editing)

The rules you see in Stallion are upstream DDoS filter rules on the protected IP. They are not iptables or nftables on your server. People conflate the two constantly, including one commenter in the October thread who blamed an outdated OS image for rules dated 2023 and 2024. Your OS image has nothing to do with it.

The path: Stallion → the VPS holding the address → **Networking** tab → the gear icon next to the IP → **Configure DDOS Protection**. You land on a page with two tabs, Firewall Rules and Application Filters.

Firewall rules match on source address, protocol, and source and destination ports where relevant, and each rule can carry a description so you remember why it exists six months later. More specific rules take precedence over broader ones. BuyVM's own recommendation is to deny all traffic on all protocols and then allow only what you need, which is the right order of operations for a game server with three open ports and no business receiving anything else.

Your protected IP shows up under Networking marked **DDoS Protected** in red. To make it primary, activate it, disable the unprotected IP if needed, pick it in the Main IP Address dropdown, save, then reboot the VPS or restart networking, since the main IP is handed out over DHCP.

The firewall only works on protected IPs. Anything on an unprotected address falls back to BuyVM's TOS and AUP, which is a politer way of saying nullroute.

## The support case worth reading before you buy

On 8 October 2026 a customer bought a New York 2 GB VPS with a Path.net-protected IP for a GRE relay setup. The newly assigned protected IP arrived carrying **52 firewall rules and 48 application filters dated 2023–2024**, from before he was a customer. He opened a ticket the next day asking whether the RakNet filters would interfere with NetherNet, followed up on 10, 13, 16 and 20 October, requested cancellation and a refund on the 13th, and on 25 October posted publicly that he had gone 17 days without a reply and 12 days without acknowledgement of the refund request.

The thread produced three details that are more useful than the complaint itself.

**Bumping a ticket pushes it to the back of the queue.** A commenter pointed out that by the support system's own clock the ticket had been waiting about five days, not 17, because every follow-up resets its position. The original poster accepted the mechanism while noting the ticket had never been answered at all since 8 October. Whatever you think of that design, the operational lesson is blunt: send one clear ticket, then stop adding to it.

**He wasn't the only one.** Another long-term customer said he had hit the same thing, a recycled IP arriving with the previous owner's firewall rules still attached, and that he had reported it in Discord earlier without it being addressed. He called it a security issue. BuyVM's own resolution implies the same: the rules were leftovers from the old provider's system that the new panel couldn't display properly.

**Escalation channels differ in speed.** Multiple commenters said Discord gets faster responses than tickets, and that Francisco is reachable on LowEndTalk. That's user experience, not a support commitment, but it's consistent with how the case actually ended.

It ended on 26 October, after the LowEndTalk post. Francisco responded personally, apologised, explained the Path.net-to-Terabit.io migration and the un-updated panel, issued a full refund on the original VPS, provided a new VPS free until 1 December 2026 with the option to renew or cancel, and confirmed that Terabit.io's firewall management is being integrated into Stallion. The customer still called 18 days of silence unacceptable and said so, while acknowledging the resolution was handled properly.

Read that as one data point, not a verdict. The same thread has long-term customers saying they'd never had a problem. What it does tell you: the migration left a real gap between what the panel shows and what's actually filtering your traffic, and if you land in that gap during a launch, you may wait.

👉 [Start with a slice and a protected IP, then confirm the provider in a ticket](https://my.frantech.ca/aff.php?aff=7343)

## Anycast: $5/month, and only if you already run four VPS

Anycast routing itself is free for BuyVM customers. Traffic from European visitors lands in Luxembourg, US visitors split across Las Vegas, New York and Miami depending on where they are, Asian traffic goes to Las Vegas and South American traffic to Miami.

The catch is structural: **anycast requires a KVM slice in all four locations** (Las Vegas, New York, Miami, Luxembourg). You are buying four VPS before anycast does anything for you. Some directories still list only three locations; the wiki names four, and the wiki is the one to trust here.

DDoS protection for anycast is a separate **$5.00/month**, which is $2 more than a standard protected IP. Setup runs from the Networking tab: assign the anycast IP from the main IP's gear menu (you can allocate up to five, you need one), enable it on each VM, then bind the regular IP to eth0 and the anycast IP to eth0:0 with only address and netmask. If you're running a CDN-ish workload across continents, $5 is cheap. If you're running one game server, it's four VPS you don't need.

## FAQ

**Is BuyVM still using Path.net?**
Its public DDoS page and wiki still say yes. A customer was told by BuyVM staff in October 2026 that the backend moved to Terabit.io around September 2026 and the panel hadn't caught up. No public announcement exists either way. Ask support before ordering.

**Is the $3/month protection dedicated to my server?**
No. It's a pooled resource shared by all protected customers in that location. You get a filtered IP, not a private 3.5 Tbps scrubbing centre.

**Can it stop a Minecraft attack?**
BuyVM's own published case describes a Minecraft community hit with close to 200 Gbps and 57.6 million packets per second that stayed online without lag or nullroutes, according to the company. There is a RakNet application filter, and Minecraft-specific filtering may require a ticket.

**Do I need to configure iptables?**
No. The Firewall Rules and Application Filters in Stallion are upstream filters on the protected IP. Your server's own firewall is separate and still worth having.

**Does the 99.9% SLA cover HTTP floods?**
No. The guarantee explicitly excludes downtime from application layer floods, even though the slice page advertises Layer 4–7 protection.

**Can I buy a protected IP without a VPS?**
No. You must have an active VPS with BuyVM to order DDoS filtering.

**Why did my new protected IP already have rules on it?**
IPs get recycled. In the October 2026 case, a newly assigned protected IP carried 52 firewall rules and 48 application filters dated 2023–2024. Check the rules on any new IP before you assume they're yours.

**Does BuyVM offer refunds?**
No published refund policy or money-back window turned up in this research. The refund in the October case was a negotiated outcome after a public post, not a policy you can rely on.

## How to decide

Single VPS, one service, wants to stop getting nullrouted: one **$3.00/month** protected IP on top of your slice. That covers most readers here.

Multiple services behind your own address space, already getting hit hard: **$50/month per /24**, and only if you actually own a block of at least that size.

Serving users on several continents and already committed to four VPS: anycast routing free, **$5.00/month** for the protection layer.

None of the above and you just want cheap storage: the **$1.25/month 256 GB** slab is the reason a lot of people open the order page in the first place.

Before you pay, do two things. Open a ticket asking which DDoS provider is filtering the location you're buying and how its rules are managed in Stallion today, and read the rules on your protected IP the moment it's provisioned. Then keep your ticket count at one.

👉 [Compare the current BuyVM DDoS options and place an order](https://my.frantech.ca/aff.php?aff=7343)
