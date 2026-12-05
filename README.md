# StarryDNS Japan VPS: Is the $20/yr Osaka Plan Enough, What Do the Four KVM Plans Cost, and Should You Pick Tokyo or Osaka? (Full Plan Table)

The cheapest way into StarryDNS's Japan lineup right now is a Black Friday plan: 1 CPU, 1GB RAM, 20GB storage, 1,000GB of traffic on a 100Mbps port, deployed in Osaka, at **US$20 per year** with coupon code **LEB2026BF**. The regular Japan KVM catalog costs more: the same 1GB tier is listed at **$10/month**, stepping up to $19, $28 and $40 for the 2GB, 3GB and 6GB plans. Those monthly figures come from a third-party review, because StarryDNS's own Japan cart page shows configurations with no prices attached.

Refunds last 3 days and apply to your first order only.

What follows is both sets of plans side by side, the exact hardware differences between the promo and regular versions, and which one makes sense for a proxy, a small site, a game server or a build machine.

> **Most readers should take the $20/yr Osaka plan.** 1GB and 1TB of traffic covers a proxy, a low-traffic site or a single game server, and nothing else in the Japan lineup comes close on price. Pick the $50/yr 6GB plan if memory is your bottleneck. Go regular only when you need the 300Mbps port or the 200GB disk.
> 👉 [See current Japan VPS prices and stock](https://my.starrydns.com/aff.php?aff=1046)

## The four regular Japan KVM plans

| Plan | CPU / RAM | Storage | Traffic & port | Price (monthly) | Order |
| --- | --- | --- | --- | --- | --- |
| JP-KVM-1GB | 1 CPU / 1GB | 20GB | 1,000GB @ 300Mbps | $10/mo | [Check this plan](https://my.starrydns.com/aff.php?aff=1046) |
| JP-KVM-2GB | 2 CPU / 2GB | 50GB | 1,500GB @ 300Mbps | $19/mo | [Check this plan](https://my.starrydns.com/aff.php?aff=1046) |
| JP-KVM-3GB | 2 CPU / 3GB | 100GB | 2,000GB @ 300Mbps | $28/mo | [Check this plan](https://my.starrydns.com/aff.php?aff=1046) |
| JP-KVM-6GB | 4 CPU / 6GB | 200GB | 3,000GB @ 300Mbps | $40/mo | [Check this plan](https://my.starrydns.com/aff.php?aff=1046) |

Two things to know about this table. The configurations and the 300Mbps port speed are straight from StarryDNS's Japan cart page. The dollar amounts are not: that page lists no price, no currency and no billing cycle, so the monthly numbers above come from a third-party review of the same four plan names. Treat them as a guide to the price band and confirm the actual charge on the order page before you pay.

Every plan in the lineup ships with KVM virtualization, full root access, one IPv4 address and the option to install a custom OS. StarryDNS advertises a 99% uptime guarantee and 24/7 monitoring, and says you can upgrade a plan at any time with minimal downtime.

## The Black Friday Japan plans: $20/yr and $50/yr

These are separate products on StarryDNS's Black Friday promotion page, published 29 November 2026, not discounts on the regular plans above.

| Plan | CPU / RAM | Storage | Traffic & port | Price | Location |
| --- | --- | --- | --- | --- | --- |
| BF2026-1 | 1 CPU / 1GB | 20GB | 1,000GB @ 100Mbps | **$20/year** with code **LEB2026BF** | Osaka |
| BF2026-2 | 2 CPU / 6GB | 60GB | 3,000GB @ 150Mbps | **$5/month or $50/year** | Osaka |

Both include one IPv4 plus a dedicated /64 IPv6 block and StarryDNS's in-house control panel. The same two plans are also sold in Hong Kong, Singapore and Amsterdam at the same prices, so if Osaka stock runs dry there is a fallback location, just not one physically in Japan.

The promotion page names Osaka only. A third-party review of the regular lineup lists two Japanese locations, Tokyo and Osaka, and the cart may offer a location dropdown at checkout. If Tokyo specifically matters to your latency targets, check what the order form offers before entering payment details rather than assuming both cities share the promo price.

## Promo vs regular: the two differences that matter

The promo plans are not the regular plans with a coupon applied. Strip the marketing and two hardware gaps appear.

**Port speed.** Regular Japan plans run a 300Mbps port. The $20/yr plan drops to 100Mbps, and the $50/yr plan sits at 150Mbps. For a proxy, a DNS resolver or a small site, 100Mbps is not the constraint you will hit first. For anything that pushes real throughput, such as serving large files or running a busy game server, the regular plan's 300Mbps is worth paying for.

**Disk on the 6GB tier.** The regular JP-KVM-6GB gives you 200GB of storage. The promo 6GB plan gives you 60GB, even though both carry 3,000GB of monthly traffic. If you are planning to run containers, keep local backups or compile large projects, that 140GB gap decides the choice on its own.

Then there is the money. The regular 6GB plan at $40/month works out to **$480 over a year**. The promo 6GB plan is **$50 for the same twelve months**, roughly a tenth of the cost, in exchange for 60GB instead of 200GB of disk and 150Mbps instead of 300Mbps. The regular 1GB plan at $10/month is $120/year against $20/year for the promo version, with identical storage and traffic and the same 300Mbps-to-100Mbps trade.

If you are renting a box to keep running for a year, the annual promo plans win on cost by a wide margin. If disk or port speed is the reason you are buying, the regular catalog is the only place to get them.

👉 [Compare the promo and regular Japan plans on one page](https://my.starrydns.com/aff.php?aff=1046)

## Which Japan plan fits your workload

**1GB, promo version.** A single-user proxy, a WireGuard or Xray endpoint, a small static site, a DNS resolver, a monitoring node or one game server for a handful of players. 20GB of disk is enough for the OS and a few services, and 1TB of traffic is generous at these workloads.

**2GB or 3GB regular.** A WordPress site with a database, a small API, a couple of Docker containers, or a game server for a larger group. The 3GB tier also doubles your disk to 100GB and your traffic to 2,000GB, which matters if you are logging or storing media. The 2GB tier is the smallest jump that still leaves headroom for a database alongside a web server.

**6GB, either version.** Multiple containers, CI runners, compiling large projects, a modded game server, or a handful of services on one box. Take the promo at $50/year if 60GB of disk is enough. Take the regular at $40/month if you need the 200GB, and be honest with yourself about whether that extra storage is worth roughly ten times the annual cost.

**Anyone who needs Tokyo specifically.** The promo pages say Osaka. Tokyo appears in third-party documentation of the network, not in the Black Friday material. Confirm the location on the order form.

## Refunds, payment and what you can install

The refund window is **3 days**, and it covers your first order only. VPS and shared hosting qualify; dedicated servers do not. If you are unsure whether the Osaka route performs for your users, the 3-day window is your only no-questions-asked exit, so run your own latency and throughput checks in the first 48 hours rather than at the end of the week.

Payment options include PayPal, credit cards processed through Stripe, bank transfer, Alipay, Naver Pay and cryptocurrency. Billing can be in **USD or HKD**, which is useful if you would rather not absorb a currency conversion on every invoice.

On the software side you get KVM virtualization, full root access and custom OS installation, so any Linux distribution you can boot from an ISO is fair game. Upgrades are available at any time, which means starting at 1GB and moving up later is a real option rather than a sales line.

👉 [Start a Japan VPS order and check the 3-day refund terms](https://my.starrydns.com/aff.php?aff=1046)

## What third-party reviews say, and what they leave out

The one substantive third-party review I could verify is a commercial piece carrying its own affiliate links, so weigh it accordingly. Its findings: users who bought Japan VPS plans for game acceleration and low-latency access to East Asia reported stable uptime and good latency, and support was described as responsive and accommodating. On the negative side, the review says StarryDNS is not the cheapest provider if you are comparing raw specs per dollar, and that stock in some locations has occasionally been limited.

That last point is the practical one. Cheap Japan capacity sells out, and the $20/yr plan is the cheapest thing in this lineup.

The same review describes the network as peering at BBIX Osaka for the Japan location, with NTT, KDDI, IIJ and SoftBank transit, and lists a separate Tokyo presence on JPIX. The Black Friday page adds the host node specification: AMD EPYC 7313 processors, 512GB RAM, four 2TB SSDs in hardware RAID10, on a 1Gbps uplink.

## FAQ

**Is the $20/yr Japan plan still available?**
It was published on the Black Friday promotion page dated 29 November 2026, and the code **LEB2026BF** comes from that page. No end date is stated anywhere I could verify. Enter the code at checkout and confirm the discounted total appears before you pay.

**Does the coupon work on the regular plans too?**
Nothing in the promotion material suggests it does. LEB2026BF is tied to the two Black Friday products, which have their own configuration and pricing.

**Can I get root and install my own OS?**
Yes. All plans are KVM with full root access and support custom OS installation.

**Is there a Tokyo location at the promo price?**
The promo page lists Osaka only. Tokyo shows up in third-party network documentation. Check the location selector on the order form.

**Will the renewal price be higher?**
StarryDNS does not publish a separate renewal rate for these plans in anything I could verify. The promo prices are annual figures for the term you buy. Whatever the order page shows as the renewal amount is the number to plan around.

**Can I get a refund?**
Within 3 days of your first order, for VPS and shared hosting. Dedicated servers are excluded.

## Before you order

Match the plan to the job: a proxy, a DNS node or a single small game server gets everything it needs from the **$20/yr Osaka plan**; anything memory-hungry but storage-light should take the **$50/yr 6GB plan**; and if you need 200GB of disk or a 300Mbps port, the regular **$40/month JP-KVM-6GB** is the only plan that has both.

Two things to confirm on the order page before entering payment details: that **LEB2026BF** still applies and the total actually drops, and that the location shown is the one you want, since the promo material only promises Osaka.

👉 [Check the current StarryDNS Japan VPS lineup and pricing](https://my.starrydns.com/aff.php?aff=1046)
