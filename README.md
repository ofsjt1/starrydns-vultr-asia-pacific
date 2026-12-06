# StarryDNS vs Vultr: Which Is Better for Japan, Hong Kong, or Singapore, What Do the Plans Cost, and Does Either One Do DNS? (Full Plan Tables, Coupon Math)

For anything that has to be fast inside Japan, Hong Kong, Singapore or Korea, StarryDNS is the more specific tool. A 1 GB KVM box in Tokyo is listed at $10/mo with a 200 Mbps port, and a community coupon reported as recurring brings that to roughly $7. For projects that need 30-plus locations, hourly billing or an API you can script against, Vultr wins, and its cheapest regular instance is $5/mo for 1 GB.

One thing to clear up before the tables, because it affects what you're even comparing: StarryDNS is not a DNS provider. Its own site lists three products, VPS hosting, web hosting and dedicated servers. Vultr does sell DNS, but as a separate product that only works if you move your domain's nameservers onto Vultr.

StarryDNS doesn't publish prices on its homepage, so every StarryDNS figure below comes from its published plan tables as reproduced in recent third-party reviews. Treat them as listed prices and confirm the total in the cart before you pay. The Vultr numbers come from a price survey compiled from Vultr's own public API in late October 2026.

## The short version, if you just want to buy something

> **Most readers land on one of these four:**
> - Game server, game tunnel, or any latency-sensitive service in Japan → **JP-KVM-1GB**, listed **$10/mo**, about **$7/mo** if the reported WHT30 recurring code still applies. Tokyo or Osaka, picked at checkout.
> - Visitors in Hong Kong, Taiwan, the Philippines → **HK-KVM-1GB**, same $10.
> - Visitors in Malaysia, Indonesia, Vietnam, Thailand → **SG-KVM-1GB**, same $10.
> - You just want a cheap box and don't care where it sits → **NL-KVM-1GB**, **$4.5/mo** before the 25% recurring discount you have to ask support for.
> - You need a city StarryDNS doesn't serve, or you want to pay by the hour → Vultr.

👉 [See the JP-KVM-1GB plan and the price it lands at in the cart](https://my.starrydns.com/aff.php?aff=1046)

## StarryDNS plans and prices, by location

### Asia-Pacific

| Plan | vCPU / RAM | SSD | Traffic · Port | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| JP-KVM-1GB | 1 / 1 GB | 20 GB | 1,000 GB · 200 Mbps | **$10** | [ JP-KVM-1GB](https://my.starrydns.com/aff.php?aff=1046) |
| JP-KVM-2GB | 2 / 2 GB | 50 GB | 1,500 GB · 200 Mbps | $19 | [ JP-KVM-2GB](https://my.starrydns.com/aff.php?aff=1046) |
| JP-KVM-3GB | 2 / 3 GB | 100 GB | 2,500 GB · 200 Mbps | $28 | [ JP-KVM-3GB](https://my.starrydns.com/aff.php?aff=1046) |
| JP-KVM-6GB | 4 / 6 GB | 200 GB | 3,000 GB · 200 Mbps | $40 | [ JP-KVM-6GB](https://my.starrydns.com/aff.php?aff=1046) |
| HK-KVM-1GB | 1 / 1 GB | 20 GB | 1,000 GB · 200 Mbps | **$10** | [ HK-KVM-1GB](https://my.starrydns.com/aff.php?aff=1046) |
| HK-KVM-2GB | 2 / 2 GB | 50 GB | 1,500 GB · 200 Mbps | $19 | [ HK-KVM-2GB](https://my.starrydns.com/aff.php?aff=1046) |
| HK-KVM-3GB | 2 / 3 GB | 100 GB | 2,000 GB · 200 Mbps | $28 | [ HK-KVM-3GB](https://my.starrydns.com/aff.php?aff=1046) |
| HK-KVM-6GB | 4 / 6 GB | 200 GB | 3,000 GB · 200 Mbps | $40 | [ HK-KVM-6GB](https://my.starrydns.com/aff.php?aff=1046) |
| SG-KVM-1GB | 1 / 1 GB | 20 GB | 1,000 GB · 200 Mbps | **$10** | [ SG-KVM-1GB](https://my.starrydns.com/aff.php?aff=1046) |
| SG-KVM-2GB | 2 / 2 GB | 50 GB | 1,500 GB · 200 Mbps | $19 | [ SG-KVM-2GB](https://my.starrydns.com/aff.php?aff=1046) |
| SG-KVM-3GB | 2 / 3 GB | 100 GB | 2,000 GB · 200 Mbps | $28 | [ SG-KVM-3GB](https://my.starrydns.com/aff.php?aff=1046) |
| SG-KVM-6GB | 4 / 6 GB | 200 GB | 3,000 GB · 200 Mbps | $40 | [ SG-KVM-6GB](https://my.starrydns.com/aff.php?aff=1046) |
| KR-KVM-1GB | 1 / 1 GB | 20 GB | **500 GB · 100 Mbps** | **$10** | [ KR-KVM-1GB](https://my.starrydns.com/aff.php?aff=1046) |
| KR-KVM-2GB | 2 / 2 GB | 50 GB | **1,000 GB · 100 Mbps** | $19 | [ KR-KVM-2GB](https://my.starrydns.com/aff.php?aff=1046) |
| KR-KVM-3GB | 2 / 3 GB | 100 GB | **1,500 GB · 100 Mbps** | $28 | [ KR-KVM-3GB](https://my.starrydns.com/aff.php?aff=1046) |
| KR-KVM-6GB | 4 / 6 GB | 200 GB | **2,000 GB · 100 Mbps** | $40 | [ KR-KVM-6GB](https://my.starrydns.com/aff.php?aff=1046) |

Japan plans cover both Tokyo and Osaka on the same tier; you choose the datacenter at checkout. The 200 Mbps figure is what the plan pages publish. A late-2026 review noticed the cart quoting 300 Mbps for Hong Kong, Japan and Singapore where the page said 200, so treat 200 as the floor rather than a ceiling.

Look at the Korea rows again. Same $10, $19, $28 and $40 as Hong Kong and Singapore, but half the monthly traffic and a 100 Mbps port. Seoul is priced like a premium location while delivering the least bandwidth of the six.

### Europe and the United States

| Plan | vCPU / RAM | SSD | Traffic · Port | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| NL-KVM-1GB | 1 / 1 GB | 20 GB | 1,000 GB · 1 Gbps | **$4.5** | [ NL-KVM-1GB](https://my.starrydns.com/aff.php?aff=1046) |
| NL-KVM-2GB | 1 / 2 GB | 50 GB | 2,000 GB · 1 Gbps | $9 | [ NL-KVM-2GB](https://my.starrydns.com/aff.php?aff=1046) |
| NL-KVM-4GB | 2 / 4 GB | 80 GB | 3,000 GB · 1 Gbps | $18 | [ NL-KVM-4GB](https://my.starrydns.com/aff.php?aff=1046) |
| NL-KVM-8GB | 4 / 8 GB | 150 GB | 4,000 GB · 1 Gbps | $36 | [ NL-KVM-8GB](https://my.starrydns.com/aff.php?aff=1046) |
| LA-KVM-1GB | 1 / 1 GB | 30 GB | 1,000 GB · 1 Gbps | $7.5 | [ LA-KVM-1GB](https://my.starrydns.com/aff.php?aff=1046) |
| LA-KVM-2GB | 2 / 2 GB | 60 GB | 2,000 GB · 1 Gbps | $14 | [ LA-KVM-2GB](https://my.starrydns.com/aff.php?aff=1046) |
| LA-KVM-4GB | 3 / 4 GB | 150 GB | 3,000 GB · 1 Gbps | $28 | [ LA-KVM-4GB](https://my.starrydns.com/aff.php?aff=1046) |
| LA-KVM-8GB | 4 / 8 GB | 300 GB | 4,000 GB · 1 Gbps | $55 | [ LA-KVM-8GB](https://my.starrydns.com/aff.php?aff=1046) |

Los Angeles gets a 1 Gbps port and transit through China Telecom, which is why it turns up in discussions about reaching mainland China from the US side. Stock is the catch: in a late-2026 check, all four LA plans showed zero available in the cart. Check availability before you build a plan around it.

### Shared hosting

| Plan | Storage | Monthly traffic | Price | Order |
| --- | --- | --- | --- | --- |
| Starter | 1 GB | 10 GB | **$15/yr** | [ Starter](https://my.starrydns.com/aff.php?aff=1046) |
| Standard | 2 GB | 20 GB | $30/yr | [ Standard](https://my.starrydns.com/aff.php?aff=1046) |
| Premium | 5 GB | 30 GB | $55/yr | [ Premium](https://my.starrydns.com/aff.php?aff=1046) |
| Ultimate | 20 GB | 100 GB | $200/yr | [ Ultimate](https://my.starrydns.com/aff.php?aff=1046) |

All four run DirectAdmin with unlimited domains, FTP accounts and MySQL databases. If you were expecting cPanel, this isn't it.

Dedicated servers also exist, with IPMI so you can reboot and reinstall yourself. There's no public price list for them, so that conversation starts with a quote.

## Where StarryDNS actually beats Vultr

Asia-Pacific coverage with local peering is the whole argument. Tokyo and Osaka, Hong Kong, Singapore and Seoul are all first-party locations, with private hardware colocated in Tier 3 datacenters and direct peering at HKIX, JPIX, SGIX and AMS-IX. The carrier mix is location-specific: NTT, KDDI, IIJ and Softbank in Japan; PCCW, TATA, NTT and Hurricane Electric in Hong Kong; Singtel, PCCW and TATA in Singapore; Korea Telecom in Seoul. That peering is the reason latency to Southeast Asia can be 20 ms instead of 120 ms, and it's the part of the offer you can't replicate by picking the cheapest box on a global cloud.

The ports are also better than budget-Asia default. 200 Mbps on Japan, Hong Kong and Singapore plans, 1 Gbps in Amsterdam and Los Angeles, all on KVM with full root and the option to install your own OS image.

The oldest useful data point on latency comes from a June 2016 LowEndTalk review of a Japan VPS used for game tunneling. That reviewer ran a 128 MB plan of that era, not today's KVM lineup, and said: "I don't mind paying a few extra dollars for better latency (vs. Vultr) + very accommodating staff." Read it as evidence that the Japan location has been chosen over Vultr for latency for a decade, not as a benchmark of current hardware.

## Where Vultr wins

Vultr's cheapest Regular Performance plan is 1 vCPU, 1 GB RAM, 25 GB SSD and 1 TB of transfer for $5/mo, or $0.007/hour, and it runs in 33 locations across six continents. High Performance with NVMe starts at $6, dedicated-CPU plans at $30. Billing is hourly and capped at 672 hours a month, so a two-hour test costs cents and a month never bills past the cap.

The tooling is the other half. Unmanaged by default, with an API, Terraform support and one-click apps, which is a different proposition from a control panel you click through. There's a 100% SLA on network and host node availability, paid out as service credits from 12 hours up to a full month.

Two limits worth knowing before you commit. Port 25 is blocked by default, which kills a mail server until you get it opened. And a stopped instance keeps billing until you destroy it, so "powered off" is not "not paying".

Vultr also serves cities StarryDNS doesn't touch, including Mumbai, Tel Aviv and Johannesburg. If your users are in any of those, the comparison ends there.

## Side by side

|  | StarryDNS | Vultr |
| --- | --- | --- |
| Locations | Hong Kong, Tokyo, Osaka, Singapore, Seoul, Amsterdam, Los Angeles | 33 across six continents |
| Cheapest 1 GB plan | $4.5/mo (Amsterdam) | $5/mo, $0.007/hr |
| Asia 1 GB plan | $10/mo (Tokyo, Osaka, Hong Kong, Singapore, Seoul) | Not comparable from published data |
| Billing | Monthly; shared hosting annual | Hourly, capped at 672 h/mo |
| Access | KVM, full root, custom OS | Unmanaged, API, Terraform, one-click apps |
| Refunds | 3 days, first VPS only | No refund guarantee in the terms |
| Backups | None unless explicitly agreed | Extra-cost option, not in plan prices |
| Uptime claim | 99% stated | 100% SLA on network and host node, credits in hours |
| DNS hosting | Not offered | Separate product, requires Vultr nameservers |
| Notable restriction | Public proxies, public P2P, Tor nodes and mining banned in the terms | Port 25 blocked by default |

## The "DNS" in the name has nothing to do with DNS hosting

If you searched this comparison expecting two DNS services, you're looking at the wrong pair of companies, and it's worth knowing exactly why.

Vultr's DNS product manages zones and records, and it's automatable through an API, a CLI and Terraform. The requirement is that your domain has to use Vultr's authoritative nameservers. If your domain's DNS has to stay where it is, at your registrar or behind another provider's proxy, Vultr DNS isn't an option no matter how good the API is.

StarryDNS sells no DNS product at all. It's a hosting company: KVM VPS, DirectAdmin shared hosting, dedicated servers with IPMI. Nothing on its site resolves a query for your domain. The name is a coincidence, and it's probably costing them a slice of organic traffic.

## What it actually costs over twelve months

StarryDNS's coupon situation is unusual in a useful way: the discounts reported in the community are recurring, not first-month teasers, so the renewal price stays discounted as long as the code is honored.

**WHT30** is reported as 30% off, recurring, for Hong Kong, Singapore and Japan KVM. On the 1 GB plans that's $10 down to about **$7/mo**, or roughly **$84 a year** instead of $120. On the 2 GB tier, $19 becomes about $13.30.

**AQB50** is reported as 50% off for "special VPS plans" in Hong Kong, Singapore and Japan. The source doesn't say which plans qualify, so don't plan a budget around it. Try it at checkout and see.

**The Netherlands 25%** is not a public code. It's a recurring discount you ask support for. If granted, $4.5 becomes about **$3.4/mo**, or roughly $40.50 a year.

There's also a Black Friday promotion that launched on 27 November 2026 with no announced end date: 1 core, 1 GB, 20 GB SSD, 100 Mbps and 1 TB of traffic at **$20/year**, and 2 cores, 6 GB, 60 GB SSD and 3 TB at **$50/year**, on AMD EPYC 7313 hardware with RAID10 and IPv4 plus IPv6. Those are specials and the source itself warns they may sell out or be delisted, so check the order page rather than assuming. If one is live, $20/year undercuts the $84 annual figure substantially, at a third of the port speed.

👉 [Apply WHT30 at checkout and watch the recurring total change](https://my.starrydns.com/aff.php?aff=1046)

## Six things to check before you pay

**1. Korea is the same price for less machine.** $10/$19/$28/$40 buys 1,000/1,500/2,000/3,000 GB and a 200 Mbps port in Hong Kong or Singapore, and only 500/1,000/1,500/2,000 GB and 100 Mbps in Seoul. Pick Seoul only if your users are in Korea.

**2. Stock moves.** Some locations run out, and Los Angeles showed zero availability for all four plans in a recent check. Confirm the location you want is orderable before you plan a migration.

**3. The refund window is three days and applies once.** It covers your first VPS only. After that, unused days can be refunded pro rata minus 10% and fees, and not at all if the traffic is used up or the service was suspended for a violation.

**4. There are no backups by default.** Unless you've agreed otherwise, nothing is being snapshotted. Set up your own.

**5. The acceptable use policy rules out more than you'd guess.** Public proxies, public P2P networks, Tor nodes, mining, spam and network scanning are prohibited, abuse complaints need an answer within 24 hours, and a DDoS gets the IP null-routed for 24 hours. If your plan was a shared proxy for a group of friends, this is the paragraph that decides it.

**6. Traffic overage is unpriced in public.** A 2019 forum discussion put StarryDNS at about $0.020/GB, which would make an extra terabyte around $20. That's a seven-year-old figure. Ask before you stream 4 TB through a 1 TB plan.

👉 [Check which StarryDNS locations have stock and what the cart charges today](https://my.starrydns.com/aff.php?aff=1046)

## Which one to pick

Go StarryDNS if your users are in Japan, Hong Kong, Singapore or Korea and latency is the thing you're buying. JP-KVM-1GB for game servers and tunnels, HK or SG for regional sites, and accept that you're paying roughly double Vultr's per-gigabyte rate for a better path into Asia. If you only need a cheap European box, NL-KVM-1GB at $4.5 is the least expensive entry point in the entire lineup and comes with a 1 Gbps port.

Go Vultr if you need a city StarryDNS doesn't have, hourly billing for short-lived work, or infrastructure you want to create and destroy from a script rather than a panel.

Two things to confirm at checkout either way: that your coupon actually reduced the recurring total, and that the location you picked isn't showing zero available. Both take ten seconds and both have caught people out.

👉 [Open the plan you picked and confirm the total before paying](https://my.starrydns.com/aff.php?aff=1046)
