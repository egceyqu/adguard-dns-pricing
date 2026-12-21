# AdGuard DNS Personal plan price: what $19.99 covers in year one, what it costs after, and when the free servers are enough (all plans compared)

AdGuard DNS Personal is listed at **$19.99 for the first year**, then **$29.88 a year** on renewal. AdGuard's pricing page presents $19.99 as a 33% saving on the $29.88 standard rate, and its terms of sale say discounts apply only to the first billing term, so the second year is the one to budget for: **$79.75 over three years**, not $59.97.

For that $29.88 you get 20 devices, 10 million DNS requests a month, your own blocklists, 1,000 custom rules, and the ability to unblock a site that breaks. A free Starter plan and free public servers exist too, and for plenty of households one of those is the honest answer. Below: what each plan includes, where Personal stops, how the renewal maths compares with NextDNS at $19.90 a year, and the one setup detail (a linked IP) that catches router users.

> **Quick pick:** buy Personal if you want your own blocklists, a working allowlist, and separate rules for the kids' devices. First year **$19.99**, renewal **$29.88**, 20 devices, 10M requests a month, 30-day refund on the yearly plan. 👉 [Get AdGuard DNS Personal at the first-year price](https://adguard-dns.io/en/license.html?aid=138859)

## All AdGuard DNS plans, with current prices

AdGuard sells four tiers plus a free public service. The public servers need no account and no plan; the three paid tiers are billed per account, in US dollars before VAT, with annual billing refundable for 30 days and monthly billing not refundable at all.

| Plan | Devices and limits | Price | Best for | Buy |
| --- | --- | --- | --- | --- |
| Public DNS servers | No account, no custom rules | Free | Anyone who only wants ads and trackers blocked | [Free public DNS setup](https://adguard-dns.io/en/license.html?aid=138859) |
| Starter | 5 devices, 300,000 requests a month, 2 servers, 100 rules | Free (sign-up required) | One or two people, light browsing | [Start on the free Starter plan](https://adguard-dns.io/en/license.html?aid=138859) |
| Personal | 20 devices, 10M requests a month, 1,000 rules, unlimited custom blocklists | **$19.99 first year**, renews at **$29.88/yr**; monthly billing equals $29.88/yr ($2.49/mo) | Households and home labs that need an allowlist | [Compare Personal pricing](https://adguard-dns.io/en/license.html?aid=138859) |
| Team | 200 devices, 100M requests a month, 5,000 rules, 50 servers, 2 dedicated IPv4 addresses, custom domains, role-based access | $359.77/yr or $239.99/mo +VAT | Small businesses that need fixed IPs | [See the Team plan](https://adguard-dns.io/en/license.html?aid=138859) |
| Enterprise | Unlimited devices and requests, 100,000 rules, dedicated IPv4 and IPv6, SLA, priority support | Quoted per user or per 100M requests | Organisations with central policy management | [Request Enterprise pricing](https://adguard-dns.io/en/license.html?aid=138859) |

The gap between Starter and Personal is not just device count. Starter stops at 300,000 requests a month and 100 rules, which is fine for a couple of phones and thin for a house full of screens. A 15-device household generating around a million lookups a month sits comfortably inside Personal's 10 million and nowhere near Starter's 300,000.

## What the Personal plan actually gives you

Filtering is the part that matters, and Personal is where AdGuard hands over the controls. You can import blocklists by URL, write up to 1,000 rules, and block or allow any domain, including straight from the query log when something fails to load. Rules can apply to one device or to all of them, so a child's tablet can run stricter settings and safe search without breaking your own laptop.

The dashboard breaks requests down by device, category, domain and country, which is how you find out that the smart TV is the thing calling out at 3am. Logging can be switched off entirely (statistics go with it), retention is configurable, and stored data sits in Frankfurt. On the protocol side it handles DNSCrypt, DNS-over-HTTPS, DNS-over-TLS and DNS-over-QUIC with DNSSEC validation, and AdGuard publishes setup guides for routers, smart TVs, Xbox and Nintendo Switch.

Two limits worth saying out loud. DNS filtering is coarse: AdGuard's own documentation notes it cannot remove the blank space where a blocked ad used to be, so page layouts still look broken. And the company publishes nothing about what happens when you pass 20 devices or 10 million requests; there is no documented throttle and no documented overage, just a limit.

## The renewal price is the number to compare

Three years of Personal at the rates AdGuard publishes today costs **$79.75** ($19.99, then $29.88 twice). If the $19.99 somehow renews unchanged, it is $59.97. Budget for the higher figure.

Monthly billing does not dodge this. At $2.49 a month you pay the same $29.88 over a year and lose the 30-day refund, since AdGuard refunds annual plans only. Monthly exists for people who genuinely need to stop after two months.

NextDNS Pro, the closest competitor on features, charges $19.90 a year flat with no first-year discount. Over the same three years that is $59.70, roughly $20 less than AdGuard's realistic total. AdGuard's counterweight is a real one: email support and a public status page with incident history, where NextDNS Pro offers a community forum and no status page at all. Whether support is worth $20 over three years depends on how much you enjoy debugging DNS at midnight.

Auto-renewal is on by default. You can switch it off at any time in your account at no cost, and it is worth doing in the same session you buy, because the renewal email will quote $29.88 and the first-year price will be long gone from memory. 👉 [Start Personal with auto-renewal turned off](https://adguard-dns.io/en/license.html?aid=138859)

## Three checks before you pay for Personal

**Count your requests, not your gadgets.** Starter's 300,000 a month sounds generous until you realise phones, laptops, a console and a couple of streaming boxes can burn through it. If your household resembles the one AdGuard's reviewers use as a benchmark (about 15 devices, roughly a million lookups a month), Personal is the smallest plan that fits.

**Count your devices.** Personal caps at 20. There is no 25-device plan; the next step up is Team at $359.77 a year, which is a steep jump for a household with one extra tablet. If you are near the line, use the free public servers for the overflow devices and keep Personal for the ones that need rules.

**Ask whether you ever need to unblock anything.** This is the real dividing line between paying and not paying. The free public servers block ads, trackers, malware and phishing with presets for Default, Family and Non-filtering, and cost nothing. What they cannot do is let you allowlist the domain that broke your bank's login page. If nobody in the house will ever need that, $0 is the correct price. If a single broken site would mean a support call, Personal earns its $29.88.

## Where the setup bites: linked IP and outages

Routers that only accept a plain DNS address need AdGuard's linked IP feature, and the link has to be refreshed whenever your ISP hands you a new home address. A dedicated IPv4 address, which solves this, is sold only on the Team plan. Devices that support DNS-over-HTTPS or DNS-over-TLS, including most phones and modern browsers, skip the problem entirely by using a per-device configuration.

On reliability, AdGuard is more transparent than most: a partial outage in Europe on 25 November 2025 knocked lookups out for up to 2.5 hours, documented in a published post-mortem, and the status page logs several regional incidents and query-log delays through 2026. NextDNS runs no status page, and users reported a dashboard and API outage on 4 August 2026. Control D's paid service was down at every location for about 55 minutes on 11 October 2026, with a report afterwards.

Refunds are straightforward while they last: full refund within 30 days on a yearly plan, nothing on monthly. 👉 [Buy the yearly Personal plan with the 30-day refund](https://adguard-dns.io/en/license.html?aid=138859)

## AdGuard Personal vs NextDNS vs Control D on price

All three do the same core job. The differences are device ceilings, log locations, support channels and how the billing behaves after year one.

| Service | Price | Devices and limits | Logging and support |
| --- | --- | --- | --- |
| AdGuard DNS Personal | $19.99 first year, $29.88 renewal; $2.49/mo equivalent | 20 devices, 10M requests/mo, 1,000 rules | Can be off; Frankfurt; email support, public status page |
| AdGuard DNS public servers | Free, no account | No custom rules, no allowlist | No personal data processed, per AdGuard |
| NextDNS Pro | $19.90/yr or $1.99/mo; free tier stops filtering after 300,000 queries a month | Unlimited devices and queries | Off or 1 hour to 2 years, US/EU/UK/Switzerland; forum-only support, no status page |
| Control D (Some Control) | $30/yr or $3/mo | Unlimited devices, per-device profiles | Off or on per device, up to one month of full logs; 7-business-day refund window, no published postal address |

NextDNS wins on device count and log location, and its terms ask for 90 days' notice before a renewal, though staff wrote in 2024 that you can cancel at any time. Control D wins on per-device profiles and loses on refund flexibility. AdGuard wins on allowlist ergonomics, published company address in Limassol, Cyprus, and a status page you can actually read. None of the three is a bad buy at these prices; the decision comes down to whether 20 devices is enough and where you want your logs stored.

## What to do before you order

If you want blocking plus your own rules and an allowlist, buy **Personal yearly**: $19.99 now, $29.88 from year two, 30 days to change your mind, auto-renewal switchable off in the account. If you have more than 20 devices or need a fixed IP, jump to Team. If you only want ads gone and never plan to unblock a domain, stay on the free public servers and spend nothing.

Three things to check on the order page before you pay: the price line should read $19.99 for the first term (the $29.88 figure is the standard rate it discounts), VAT is added where it applies, and the yearly option is the one with the refund attached. 👉 [Open AdGuard DNS pricing and pick the Personal yearly plan](https://adguard-dns.io/en/license.html?aid=138859)
