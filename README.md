# Sunservers ipv4 subnet rental: what a /24, /23 and /22 cost per IP, what the $250 includes, and the lease vs buy math

A /24 from SunServers costs **$250/month** for 256 addresses. The /23 is **$500/month** and the /22 is **$1,000/month**, and all three come with an LOA, an RPKI ROA, global announcement, route authorization and rDNS delegation included in the price. Blocks are checked by hand before handover and are usually usable within 24 hours. The FAQ also states, without hedging, that **IP address sales carry no refund policy**.

Those four facts answer most of what people search for when they look up SunServers IPv4 subnet rental. What follows is the rest: how the per-IP price behaves as the block grows, why the $36.99 plan on the same page is not a subnet, what the bundled paperwork is worth when you compare quotes, and how the lease stacks up against buying a block outright.

> **Pick by what you actually need**
> - One block for mail servers, SEO, proxies or VPN egress: **/24 at $250/mo** (256 addresses).
> - Several contiguous blocks, or a full block to announce for a downstream customer: **/23 at $500/mo** or **/22 at $1,000/mo**.
> - A machine with permission to route subnets, not a subnet itself: **Turbo at $36.99/mo**.
>
> 👉 [Check the current SunServers subnet plans and what each one includes](https://bill.sunservers.net/aff.php?aff=14)

## Every plan on the lease page, side by side

SunServers sells two different things on the same page, and the table keeps them separate. The first three rows are VPS plans whose feature list mentions subnet routing. The last three rows are the address blocks themselves.

| Plan | What you actually get | Price/mo | Key inclusions | Order |
| --- | --- | --- | --- | --- |
| Turbo | 2 vCPU, 4 GB DDR4, 100 GB NVMe, 5 TB traffic (a server, not a block) | $36.99 | DDoS protection, full root access, 24/7 support | [Order Turbo](https://bill.sunservers.net/aff.php?aff=14) |
| Velocity | 4 vCPU, 10 GB DDR4, 300 GB NVMe, 10 TB traffic | $49.99 | DDoS protection, full root access, 24/7 support | [Order Velocity](https://bill.sunservers.net/aff.php?aff=14) |
| Hyper | 6 vCPU, 16 GB DDR4, 400 GB NVMe, 20 TB traffic | $59.99 | DDoS protection, full root access, 24/7 support | [Order Hyper](https://bill.sunservers.net/aff.php?aff=14) |
| /24 subnet | 256 IP addresses | $250 | Clean IPs, LOA & RPKI, global announcement, route authorization, rDNS delegation | [Order a /24](https://bill.sunservers.net/aff.php?aff=14) |
| /23 subnet | 512 IP addresses | $500 | Same five items | [Order a /23](https://bill.sunservers.net/aff.php?aff=14) |
| /22 subnet | 1,024 IP addresses | $1,000 | Same five items | [Order a /22](https://bill.sunservers.net/aff.php?aff=14) |

The page says leasing is available monthly, quarterly or annually with no long-term contract, but only monthly prices are published. No annual rate or annual discount appears anywhere on the lease page, so there is no basis for assuming a yearly commitment saves money here. Ask sales directly if that matters to you.

One inconsistency worth knowing before you click: the page headline advertises "Subnet Starts @ $39" while the plan cards underneath start at $36.99. Treat the cart total as the real number.

## The $36.99 plan does not come with a /24

The single most common misread on this page is the line "/24,/23,/22 Subnets" inside the Turbo, Velocity and Hyper feature lists. It sits between the traffic allowance and the DDoS protection bullet, which makes it look like the plan ships with a block attached. It does not.

Those three are VPS plans. The subnet line describes what the server is allowed to do with address space you obtain, not address space that is included. The actual blocks are separate products, and the cheapest one is **$250/month**. If your goal is "get a /24," the entry price is $250, not $36.99. If your goal is "get a box that can route the /24 I already have or am about to lease," Turbo at $36.99 is the cheap way in, and it is genuinely cheap for 2 vCPU, 4 GB RAM, 100 GB NVMe and 5 TB of traffic.

Confusing the two leads to a bad first order. Decide which of the two you are buying before you open the cart.

## The per-IP rate is identical at every block size

There is no volume discount. Run the arithmetic on all three blocks and the same number comes out:

| Block | IPs | Monthly | Per IP/month | 12 months |
| --- | --- | --- | --- | --- |
| /24 | 256 | $250 | $0.98 | $3,000 |
| /23 | 512 | $500 | $0.98 | $6,000 |
| /22 | 1,024 | $1,000 | $0.98 | $12,000 |

250 ÷ 256, 500 ÷ 512 and 1,000 ÷ 1,024 all land on 0.9766. Rounded, you pay about **$0.98 per IP per month** whether you take one block or four.

That changes the buying question. A larger block does not lower your unit cost; it only settles how many addresses you hold at once. So size the block to the addresses you can actually put to work in the next few months, not to a discount that isn't there. Since blocks are non-refundable, unused addresses are pure cost. If you need 300 addresses, a /23 at $500 is the honest answer. If you need 40, a /24 at $250 is still the smallest thing on the menu, because SunServers publishes no smaller subnet product and no per-IP rental tier.

There is a related number worth putting on the table. SunServers' own blog states that IPv4 leasing usually runs $0.50 to $0.80 per IP per month. That figure comes from the provider's own marketing content, not from an independent market survey, and it sits below what SunServers itself charges. I'm not going to declare the price high or low on the strength of one blog paragraph; the point is that you now have the per-IP figure to compare against any other quote you collect, and you can see where this one falls.

👉 [See the /24, /23 and /22 listings with current pricing](https://bill.sunservers.net/aff.php?aff=14)

## What the $250 actually covers, and why it matters for comparison

Every subnet listing carries the same five inclusions: clean IP addresses, LOA and RPKI, global announcement, route authorization and rDNS delegation. Individually, these are the items that generate support tickets and delays when a provider treats them as extras.

- **LOA** is the letter of authorization your upstream needs before it will accept your announcement. Without it, the block is unusable no matter how clean the addresses are.
- **RPKI** means a ROA is created so the prefix validates. Misconfigured or missing ROAs are among the most common reasons an announcement gets filtered.
- **Global announcement** and **route authorization** cover getting the prefix into routing tables and having the authorization on record to keep it there.
- **rDNS delegation** hands you control of reverse DNS, which you need for mail servers and for anything where forward-confirmed reverse DNS is checked.

When you compare this against another quote, compare the same bundle. A cheaper headline rate that bills LOA preparation, ROA creation or rDNS setup separately is not cheaper once those line items are added, and it will also be slower to go live. Ask any provider whether all five are included before you treat their monthly figure as comparable to this one.

## No refunds, and "24 hours" means manual review

SunServers' FAQ is direct about the money: "due to nature of the business there is no refund policy on IP address sale." There is no free trial mentioned anywhere on the lease page either. Once you pay, the block is yours for the term.

The 24-hour delivery window has a similar practical meaning. It is not an automated, instant provisioning flow. The company says it manually verifies every subnet it leases, scanning more than 24 email blacklists and examining routing history before handover, which is why the realistic timeline is "often within just 24 hours" rather than "immediately." If you need a block live in the next ten minutes, this is not that product.

Two more constraints from the FAQ are easy to miss. Addresses ending in 0 and 255 within a range are reserved for specific purposes and cannot be leased, so a /24 does not put all 256 addresses at your disposal in the way a casual reading suggests. And there is no documented option to split a /24 or start below it, so the $250 block is the floor.

Given the no-refund policy, the sensible first order is the smallest block that covers your actual need, not the largest one you might grow into. A $250 mistake is survivable. A $1,000 mistake is not.

👉 [Start with a single /24 and see the delivery terms](https://bill.sunservers.net/aff.php?aff=14)

## Lease vs buy: the payback arithmetic

Buying a block is the alternative every serious buyer weighs, and the same SunServers blog supplies the numbers for the comparison: roughly $45 to $55 per IP as a 2025 purchase price. Treat those as the provider's own figures rather than an authoritative market index, then do the math.

A /24 at $45 to $55 per IP works out to **$11,520 to $14,080** upfront. Leasing the same block from SunServers costs $3,000 a year. Divide one by the other and the static payback period is about **3.8 to 4.7 years**, before interest, transfer or escrow fees, RIR and ASN overhead, or any decline in the value of the block.

That framing explains why renting wins for most projects. A three-to-five year horizon is a long commitment for a mail platform, a proxy pool or a VPN fleet whose address requirements can change in a quarter. Renting keeps the spend as an operating cost and lets you walk away at the end of a term, which is exactly the trade the company's own comparison page describes: faster deployment measured in hours rather than weeks or months, no ownership, and a higher long-term cost. Both sides of that ledger are real. If you are certain you will still need the same block in five years, buying is cheaper on paper. If you are not certain, paying $250 a month to avoid a five-figure upfront commitment is the easier decision to defend.

## Specs moved within a quarter, prices for blocks did not

In February 2025, SunServers advertised its VPS-style lease plans as Lease IP 1 at $39.99 (2 vCPU, 4 GB RAM, 200 GB NVMe, 10 TB traffic), Lease IP 2 at $49.99 (4 vCPU, 8 GB, 400 GB NVMe, 50 TB) and Lease IP 3 at $59.99 (6 vCPU, 16 GB, 600 GB NVMe, 50 TB). By the end of May 2025 the same slots were renamed Turbo, Velocity and Hyper, priced at $36.99, $49.99 and $59.99, with 100 GB, 300 GB and 400 GB of NVMe and 5 TB, 10 TB and 20 TB of traffic.

The subnet prices did not move at all: $250, $500 and $1,000 in both the February post and the current page. So the block pricing is stable, and the bundled server specs are the part that drifts. Any review or forum post quoting the old configuration is out of date. Verify the specs on the order page at the moment you buy rather than trusting a screenshot.

## Who this fits, and who should look elsewhere

It fits if you need a clean, US-routed block with the routing paperwork already handled, want to start on a monthly or quarterly term without a long contract, and can plan around a manual review that finishes within about a day. The advertised use cases on the page, mail servers, VPN gateways, proxies, SEO infrastructure, ad tech and CDN edge nodes, are all workloads where dedicated addresses with a defensible reputation and correct reverse DNS matter more than raw compute.

It does not fit if you need fewer than 256 addresses, want to test before paying, need address space registered outside the US, or expect instant self-service activation. It also does not fit if a five-year ownership horizon is clearly ahead of you and you have the capital; buying is cheaper over that span by the arithmetic above.

## Final selection rules and two checks before checkout

- **You need one block, and you need it to work:** take the /24 at $250/month. It is the smallest and cheapest way to get a routable block with LOA, RPKI and rDNS included.
- **You need contiguous space for several services or a downstream announcement:** take the /23 at $500 or the /22 at $1,000. The per-IP rate will be identical, so choose purely on address count.
- **You already have addresses and need a box to route them from:** take Turbo at $36.99/month, and do not expect a block to come with it.
- **You want to test the relationship before committing real money:** start with the /24, because there is no refund and no trial to fall back on.

Two things to confirm at checkout: the configuration shown in the cart on the day you order, since the bundled VPS specs have changed before, and the exact delivery date you are promised, since manual verification means the 24-hour figure is a target rather than a guarantee.

👉 [Review the current SunServers IPv4 subnet options before you order](https://bill.sunservers.net/aff.php?aff=14)
