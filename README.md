# BuyVM Stock: What's Available Right Now, When Restocks Actually Happen, and Which Slice to Grab First

Every RYZEN KVM tier on BuyVM's stock list is out of stock as of the full inventory snapshot taken on 14 November 2026, across all four listed facilities (Las Vegas, New York, CH and Miami) and every size from 512MB to 32GB. The only products open for order are Las Vegas Block Storage Slabs, at 1TB and at 3TB through 10TB; 256GB, 512GB and 2TB are gone. Those slabs carry a condition that matters more than the stock status itself, and it's further down this page.

One clarification before the details: stock here means inventory, not shares. If you arrived from a ticker search, this isn't the page you want.

The snapshot above is a single moment. BuyVM restocks inside a fixed two-hour window every day, and stock it publishes at 8:05 can be gone before 8:40. What follows is what's live, what the restock schedule actually is, and how to avoid the two things that most often waste a drop for people: trusting a stale "in stock" badge, and ordering at the wrong point in the billing month.

> **If you already run a Las Vegas KVM slice:** a 1TB slab at $5/TB/month, or any size from 3TB to 10TB, is orderable right now. Skip 2TB, it's out.
> **If you need a new VPS:** nothing is purchasable today, so plan around the daily 8–10 AM PST window and the heavier drops on the 1st and 7th.
>
> 👉 [Check the live stock counters on the BuyVM order page](https://my.frantech.ca/aff.php?aff=7343)

## What's actually in stock right now?

Nothing in the KVM line. Every tier in every facility is listed as out of stock, and the storage line is only partly available in one location.

| Product line | Location | Tiers on the list | Status, 14 Nov 2026 |
| --- | --- | --- | --- |
| RYZEN KVM | Las Vegas | 512MB, 1GB, 2GB, 4GB, 8GB, 12GB, 16GB, 20GB, 24GB, 28GB, 32GB | All out of stock |
| RYZEN KVM | New York | Same eleven tiers | All out of stock |
| RYZEN KVM | CH (Switzerland) | Same eleven tiers | All out of stock |
| RYZEN KVM | Miami | Same eleven tiers | All out of stock |
| Block Storage Slab | Las Vegas | 256GB, 512GB, 1TB–10TB | **1TB and 3TB–10TB in stock**; 256GB, 512GB, 2TB out |
| Block Storage Slab | New York | 256GB–10TB | All out of stock |
| Block Storage Slab | CH | 256GB–10TB | All out of stock |
| Block Storage Slab | Miami | 256GB–10TB | All out of stock |
| Licences (Blesta, CloudLinux, DirectAdmin, Softaculous) | — | All | Out of stock |
| /24 IPv4 lease, DDoS-protected BGP session | — | All | Out of stock |
| Offloaded SQL | Las Vegas, New York | All | Out of stock |

BuyVM prices and sells each size in each facility as its own item, so availability is per size, not per product line. The 2TB slab being sold out while 1TB and 3TB are both available is the clearest illustration: there's no pattern to extrapolate from, you have to read the row you actually want.

## Why can't you just buy the storage that is available?

Because a Block Storage Slab can't stand alone. BuyVM's own documentation is explicit that you must have an accompanying KVM Dedicated Server Slice in the same facility to use one. With every KVM tier sold out, a new customer has nothing to attach a slab to.

For existing Las Vegas customers the maths is unusually good. The published rate is **$5.00 per TB per month**, so 1TB runs $5/month and a 10TB slab runs $50/month. Slabs attach and detach from the Stallion control panel without downtime or a reboot, and migrations between slices are hot. Two limits are worth knowing before you commit: the maximum size is 10TB, and downgrades aren't possible, so shrinking means ordering a new slab and moving the data yourself.

If you're mid-project and already have a slice in Las Vegas, that's a real purchase you can complete today:

👉 [Order a Las Vegas block storage slab while sizes last](https://my.frantech.ca/aff.php?aff=7343)

## When does BuyVM restock?

Daily, in a two-hour window, and the first and seventh of the month are the big ones. The official FAQ states restocks happen between **8–10 AM PST**, and that the days with the most stock are the **1st and the 7th**, because cancellations have been processed and returned to sale by then. The same page closes the loop: if the site still shows out of stock after that window, you're done for the day and have to check back.

In November, 8–10 AM PST is 16:00–18:00 UTC. Set the alarm for the start of the window rather than the middle of it.

## How fast does a restock sell out?

Fast enough that "it restocked" and "you got one" are different events. On 14 November, the CH 2GB tier logged 100 availability checks in a single day, and its stock timeline recorded 15 status changes that alternate between sold out and restocked, including two consecutive sold-out entries followed by another restock. The most recent check that day, at 08:12:38, still read sold out.

Read that as a pattern rather than a one-off: stock arrives repeatedly, and each arrival gets consumed. Waiting for a convenient moment to check usually means checking after the tier has already gone.

## Why do stock trackers disagree with each other?

Because some of them are showing you history. While assembling this snapshot I hit two conflicting signals: one plan page listed the Las Vegas 4GB slice as in stock, with a last-checked timestamp of **14 September 2026**, two months before the snapshot date. Another listed the Las Vegas 24GB as available while the full-page inventory showed it out of stock.

The rule that resolves this is simple. Read the "last checked" line before the status badge, and when a single-plan page and a full-page snapshot disagree, believe the full-page snapshot, which reflects the whole catalogue at one moment. A tracker is a convenience, not an authority, and any "notify me" button on a third-party site is run by that site, not by BuyVM. BuyVM's own guidance is to check back during the window.

## Will a restock order cost you two months?

Sometimes, and the date decides it. Billing is pro-rated to the first of the month, and any order placed **after the 20th** is charged the remainder of the current month plus the following month in full. Order on the 1st and the month you pay for is the month you get. Order on the 22nd and you're paying for the last days of November plus all of December.

Since the 1st is also the heaviest restock day of the month, timing a purchase there is the rare case where patience pays twice: better odds of finding stock and no double charge.

👉 [See what's open for order right now](https://my.frantech.ca/aff.php?aff=7343)

## Can a restock order get cancelled after you pay?

Yes, and panic-buying is exactly when it happens. BuyVM's FAQ says new accounts can take up to 24 hours to activate because of fraud checks and auditing, and that orders placed over a weekend may only be activated the following Monday. It also states that, given limited stock, accounts in clear violation of the terms are refunded and removed, listing four triggers: false or incomplete name and address, ordering from a VPN, proxy or other non-residential connection, paying with a card or PayPal account that isn't in your name, and holding multiple or shared accounts.

None of those are exotic mistakes during a five-minute drop. Order from your normal connection, with your own payment method, on one account, and expect a wait measured in hours rather than seconds. Typical setup during business hours is 1–3 hours, so an evening or weekend purchase can sit until the next working day.

## Which tier should you aim for?

Match the target to what you actually need, since you may only get one shot per drop:

- **A small box for DNS, a WireGuard endpoint or monitoring:** the low RAM tiers are the reason to be at the keyboard at 8 AM PST. Verified pricing in that range is the CH 2GB at **$10.00/month** for 1 core, 2GB RAM and 40GB NVMe with an IPv4 included.
- **A general-purpose slice:** the Las Vegas 4GB was priced at **$20.00/month** for 1 core, 4GB RAM and 80GB NVMe when it was last checked on 14 September 2026. That's a price and configuration sample, not a current stock claim.
- **Heavy RAM:** the Las Vegas 24GB carries **6 cores, 24GB RAM and 480GB NVMe** at **$115.00/month** in the listings I could read. Anything larger or cheaper in that band wasn't verifiable in this pass, so I'm not quoting it.
- **Cheap disk for an existing Las Vegas slice:** buy a slab today instead of waiting. You're competing with nobody.

For everything else in the catalogue, official per-tier pricing wasn't retrievable during this check, which is why the table below marks those rows as unconfirmed rather than filling in numbers.

| Plan | Verified configuration | Price | Last verified | Order |
| --- | --- | --- | --- | --- |
| CH RYZEN KVM 2GB | 1 core, 2GB RAM, 40GB NVMe, IPv4 | $10.00/mo, monthly | 14 Nov 2026, sold out | [Check stock](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 4GB | 1 core, 4GB RAM, 80GB NVMe, IPv4 | $20.00/mo, monthly | 14 Sep 2026, stale | [Check stock](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 24GB | 6 cores, 24GB RAM, 480GB NVMe, IPv4 | $115.00/mo, monthly | Timestamp incomplete | [Check stock](https://my.frantech.ca/aff.php?aff=7343) |
| All other KVM tiers (512MB–32GB, four locations) | RAM tier only | Not confirmed in this check | 14 Nov 2026, all sold out | [Check stock](https://my.frantech.ca/aff.php?aff=7343) |
| Block Storage Slab | Attaches to a KVM slice in the same facility, 10TB maximum | $5.00/TB/mo | 14 Nov 2026 | [Check slab sizes](https://my.frantech.ca/aff.php?aff=7343) |

## Two checks before you click order

First, look at the last-checked time on whatever page is telling you something is available. Anything older than today is a historical record, and single-plan pages go stale faster than full inventory pages.

Second, order from a residential connection with your own name and payment method, and pick your billing date deliberately if you can. A cancelled order costs you the slot, and an order on the 22nd costs you an extra month.

Everything else is timing. The stock exists, it comes back daily between 8 and 10 AM PST, and the 1st and 7th give you the best odds of the month.

👉 [Open the BuyVM store and check today's stock](https://my.frantech.ca/aff.php?aff=7343)
