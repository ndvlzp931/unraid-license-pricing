# Unraid discount code: is there a working code right now, what each license costs after year one, and which tier fits your drives? (Full price table and sale history)

Unraid doesn't issue discount codes. There's no code field at checkout, and the codes filling the coupon aggregator pages, the ones promising 45% or 70% off, don't appear on unraid.net, in Unraid's own sale announcements, or anywhere else the company publishes. What Unraid does instead is cut the list price during two sale windows a year and leave it alone the rest of the time.

Checked on December 21, 2026, the official pricing page lists three perpetual licenses in USD: **Starter $49**, **Unleashed $109**, **Lifetime $249**. One payment each. No subscription, no renewal, no per-month billing.

> Most people should buy **Starter at $49**. Count every drive you intend to attach, parity included: Starter covers six total, so five data drives plus one parity drive fills it exactly. Past that, **Unleashed at $109** removes the drive cap and is the tier to buy if you're pooling mismatched drives from an old desktop. **Lifetime at $249** only beats Unleashed if you'd otherwise keep paying the $36 yearly update fee for four years or more.
>
> 👉 [See all three Unraid licenses and the current prices](https://unraid.net/pricing?via=a68991)

## Every Unraid license, and the limits that actually differ

All three tiers run the same operating system with the same features: parity-protected array, Docker containers, virtual machines, ZFS/BTRFS/XFS pools, remote access. What changes between them is how many drives you can attach and how long updates are included.

| License | Storage devices | Updates included | Price (USD) | Buy |
| --- | --- | --- | --- | --- |
| Starter | Up to 6 total, **parity drive counts toward the 6** | 1 year, then optional $36/year | **$49** one-time | [Get Starter for $49](https://unraid.net/pricing?via=a68991) |
| Unleashed | Unlimited attached devices; array up to 30 (28 data + 2 parity); up to 34 named pools | 1 year, then optional $36/year | **$109** one-time | [Get Unleashed for $109](https://unraid.net/pricing?via=a68991) |
| Lifetime | Same as Unleashed | Life of the product | **$249** one-time | [Get Lifetime for $249](https://unraid.net/pricing?via=a68991) |

Prices are USD. Tax and regional pricing can change the total at checkout.

Unraid also hands out a free trial license you install on your own USB drive and hardware before paying anything. The deal trackers we checked list it as 30 days with no credit card required; confirm the current length on the trial signup page, since it isn't stated on the pricing page itself.

## Why the "Unraid discount code" pages can't give you a code

Three things on those pages give them away.

One of them advertises "a lifetime license for $249 only" as a deal. That's the list price. It was $249 during the July sale, it was $249 during the November sale, and it's $249 today. Nothing was discounted.

Several still quote the old Basic $59, Plus $89 and Pro $129 tiers. The pricing page sells Starter, Unleashed and Lifetime, and the numbers you'd budget from those old guides won't match what you get charged.

Then there's the size of the claimed discounts: 45%, 55%, 65%, 70%. The largest discount Unraid itself has published this year was **30%**, and that was on upgrades to Unleashed, not on a license bought fresh. New licenses topped out at 20% off Starter and 25% off Unleashed. A 70% code is more than double anything the company has actually run.

## What you'll pay over four and six years

The $36 annual extension is the part almost nobody mentions, and it's optional. Starter and Unleashed each include one year of updates. After that you can pay $36 per year to keep receiving them, or decline and keep running the version you have indefinitely, including patch releases for your minor version while it's one of the two most recent public releases.

That makes the real comparison look like this:

| Path | Total after 1 year | After 4 years | After 6 years |
| --- | --- | --- | --- |
| Starter, never extending updates | $49 | $49 | $49 |
| Starter + update extensions | $49 | $157 | $229 |
| Unleashed + update extensions | $109 | $217 | $289 |
| Lifetime | $249 | $249 | $249 |

Unleashed plus update fees passes the $249 Lifetime price during year five. If you're building a server you intend to keep current for half a decade, Lifetime is the cheaper route and it removes the yearly decision. If you're the type who's happy to sit on a stable version for years, Starter or Unleashed without extensions is genuinely fine, and Unraid keeps the license active either way.

👉 [Buy Lifetime for $249 and stop paying for updates](https://unraid.net/pricing?via=a68991)

## Count every drive, including parity, before you pick a tier

The Starter limit is six devices total, and parity counts. One parity drive leaves you five data drives. Two parity drives leave you four. This is where people buy Starter, migrate eight drives out of an old tower, and discover on install day that they're two slots short.

Unleashed and Lifetime both allow an array of up to 30 devices, split as 28 data plus 2 parity, plus up to 34 named pools with up to 200 devices per pool.

A practical rule: add up every drive you own now, add one for parity (two if the data matters enough that you want dual parity), and if the total clears six, skip Starter. The $60 difference between Starter and Unleashed is smaller than the cost of the drive you'd have to leave out.

👉 [Compare Starter and Unleashed on the official pricing page](https://unraid.net/pricing?via=a68991)

## When Unraid actually discounts, and what never gets one

Unraid ran two promotions in 2026, both announced on its own site and forums with prices rather than codes.

| Sale | Window | Starter | Unleashed | Lifetime |
| --- | --- | --- | --- | --- |
| Summer Sale | through July 19 | $39.20 (20% off) | $87.20 (20% off) | $249, no discount |
| Cyber Weekend | Nov 25–30 | $39.20 (20% off) | $81.75 (25% off) | $249, no discount |

Both sales also took 30% off upgrades to Unleashed and offered a second Starter or Unleashed license at 50% off retail ($24.50 and $54.50) with a qualifying purchase. In the announcement thread, that add-on was confirmed to be a separate key, so it can go on a different account or a second machine.

Two patterns are worth internalizing. Lifetime has never been part of a sale, so waiting for a discount on it costs you time and saves nothing. And the discount on Starter and Unleashed is worth roughly $10 to $27, which matters if you were buying this week anyway and not much otherwise.

As of December 21, 2026, Cyber Weekend has ended and no new promotion is posted on the pricing page.

👉 [Check whether a sale is live before you pay list price](https://unraid.net/pricing?via=a68991)

## Who should skip Unraid entirely

Unraid is a server operating system for hardware you already own or plan to build. If any of these describe you, the $49 is better spent elsewhere.

You want off-site backup and nothing else. Unraid protects against a failed drive inside one machine. It does nothing about fire, theft or a house flood, and it doesn't replace a separate backup copy.

You want an appliance with a support line and no assembly. A prebuilt NAS from a mainstream vendor gets you there with less work, at hardware prices that include the software.

You want a fixed, predictable storage box for one job. If you're never going to run containers or virtual machines, you're paying for flexibility you won't use.

You already have a license that fits your array. Buying a higher tier because a sale is on is the most common way to overspend here.

## Before you pay: the USB key, transfers, and upgrades

Unraid boots from a USB flash drive, and the license is tied to that drive's GUID. When the drive dies, and eventually it will, you replace the key from Tools → Registration → Replace Key. The first transfer can be done at any time; later transfers are allowed once every 12 months through the automated system. Anything sooner needs support, with both the old and new GUIDs.

Upgrades between tiers exist and are handled inside your account. The pricing page doesn't publish upgrade prices, so check the figure in your account before assuming it matches the difference between list prices. During both 2026 sales, upgrades to Unleashed were 30% off.

A second machine needs a second license. That's the reason the half-price add-on exists during sale windows, and it's cheaper than buying two full-price licenses in the same order.

## FAQ

**Is there a student, teacher or military discount on Unraid?**
Neither the pricing page nor the licensing documentation lists one. One coupon site claims educators get 25–40% and students about 40% by emailing support with a school address, while another deals site states it found no such discounts at all. Those claims conflict and neither is confirmed by Unraid, so ask support directly before you budget for it.

**Can I start with Starter and upgrade to Unleashed later?**
Yes. Upgrades are sold from your account, and you keep the license you already paid for. Upgrade pricing isn't on the public pricing page, so confirm the number in your account.

**Is the free trial the full product?**
It's the full OS on your own hardware, which is the honest way to test whether parity, Docker and your mixed drive sizes behave the way you expect. Check the trial page for the current length rather than trusting a coupon site's countdown.

**What happens if I stop paying the $36 update fee?**
Nothing breaks. You keep the license, keep running your installed version, and keep receiving patch releases for your minor version until that version reaches end of support. You only lose new feature and major version updates.

## The decision, in one pass

Six drives or fewer, parity included, and no plan to grow past that: Starter at $49. More drives than that, or mismatched drives you want to pool: Unleashed at $109. Planning to keep the server current for five years or more: Lifetime at $249, because the update fees would pass it anyway.

Before you check out, do two things. Count your drives one more time with parity included, since that's the only mistake here that costs you a second purchase. And check whether a sale window is open, because $10 to $27 off Starter or Unleashed is real money, while waiting for a Lifetime discount is not.

👉 [Pick your tier and buy the license directly from Unraid](https://unraid.net/pricing?via=a68991)
