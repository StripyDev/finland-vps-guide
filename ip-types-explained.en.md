# Residential, business, native and datacenter IPs: VPS IP types explained (2026)

[中文](ip-types-explained.zh.md)

> This article sticks to facts and sources and does not run down other providers. The examples come from public third-party reviews, with links.
> Last updated: 2026-12-27.

## Short answer

- A provider does not decide its IP type. IP databases decide it from **who owns the ASN** and **what the traffic in that range looks like**.
- Different databases can label the same IP differently, so check several.
- "Residential", "native" and "dual ISP" describe three different things and do not replace each other.
- "Pseudo-residential" is not real residential. A range that a carrier announces for someone else, with the server in a datacenter, may show as ISP in databases, but it is not a broadband line.
- No IP type can promise how a platform will treat your account.

## The common labels

| Label | What it is | How databases usually label it |
| --- | --- | --- |
| Datacenter IP | The range belongs to a cloud or hosting company | Hosting, Data Center |
| Announced (broadcast) IP | A bought or leased range announced from a datacenter in another country | Mostly Hosting, and the registered country may differ from the real location |
| Native IP | The registered country and the country of use are the same | Says only that the location matches, not that the line is residential |
| Pseudo-residential, also called ISP IP | A carrier or backbone network announces the range for someone else, or the range is only registered as ISP, and the server sits in a datacenter. It is not a broadband line and does not count as real residential | ISP in most databases, Hosting or Business in a few |
| Business broadband | A carrier's line sold to companies, with the same upstream and access as its household lines, often with a fixed IP and an SLA. It is residential too | ISP in most databases, Business in some |
| Residential broadband | A carrier's line sold to households, mostly with dynamic IPs | ISP, Residential |
| Mobile | A cellular network, where many users usually share one public IP | Mobile, Cellular |
| Dual ISP | Both the usage type and the company type show ISP | A description of lookup results, not a kind of line |

## How databases decide

1. **The ASN.** Every range is announced by an autonomous system. If the ASN belongs to a carrier that serves homes and businesses, the label leans to ISP. If it belongs to a cloud company, the label is Hosting.
2. **Registry records.** The company name and purpose registered for the range at RIPE, ARIN and the other registries.
3. **Behaviour.** If a range carries server-like traffic for a long time, databases relabel it as Hosting even when the ASN is a carrier. The reverse also happens.
4. **Abuse history.** Spam, scanning and abuse reports feed a risk score, which is a separate field from the IP type.

This is why business broadband is often labelled residential. It shares the carrier's ASN with household lines, and many databases only go as far as ISP.

## Real examples

These figures come from the database summary in MeowVPS reviews (in Chinese).

| Product | Line | Databases that say residential or ISP |
| --- | --- | --- |
| [Koti Networks Agent Box](https://www.nodeseek.com/post-1157029-1) (Finland) | DNA business broadband, AS16086 | 4 of 6 |
| [k.pl](https://meowvps.com/blog/kplvps/) (Poland) | Korbank, AS35179 | 4 of 5 |
| [JCloudHosting](https://meowvps.com/blog/jcloudhosting/) (Spain) | Sistec Telecom, AS198454 | 4 of 6 |
| [residential-service](https://meowvps.com/blog/residentialserviceuk/) (UK) | BT, AS2856 | 4 of 5 |
| [Zorocloud](https://meowvps.com/blog/zorocloudde/) (Germany) | GTT, AS3257 | 3 of 7, plus 1 that says residential |

No product gets the same answer from every database.

## How to check an IP yourself

```bash
# On the server, show the ASN and type of the outbound IP
curl -s https://ipinfo.io/json
```

Then look the IP up in each of these and compare the usage type, the company type and the risk score:

- ipinfo.io
- IP2Location
- Scamalytics
- AbuseIPDB
- bgp.he.net (which ranges the ASN announces and who its upstreams are)

Compare at least three databases. A screenshot from one database is not enough.

## Common misunderstandings

- **Residential does not mean clean.** Type and risk score are separate fields. A residential IP that the previous user abused still has a high risk score.
- **An ISP label does not mean real residential.** A range that a carrier announces for someone else also shows as ISP, but the server is in a datacenter and there is no broadband line. Check whether the line itself is broadband sold by the carrier.
- **Native does not mean residential.** Native only says that the registered country matches the country of use. A datacenter IP can be native too.
- **A static "residential" IP is usually business broadband.** Household lines mostly get dynamic IPs, and a fixed IP normally comes with a business plan.
- **Labels change.** Databases reclassify ranges by behaviour, so today's result may not hold in six months.

## FAQ

**What is the difference between residential and business broadband?**
Both are carrier broadband lines with the same upstream and the same access. The difference is the contract. One is sold to households and the other to companies. Business lines usually have a fixed IP and an SLA and are steadier. So business broadband is residential too, and most databases label both as ISP.

**Is a native IP residential?**
Not necessarily. Native is about location, and residential is about the kind of line.

**What does "pseudo-residential" mean?**
It is not real residential. The term comes from Chinese forums and means a product whose range a carrier or backbone network announces for the provider while the server sits in a datacenter. Most databases label it ISP, but it is not a broadband line. It usually costs less than real residential.

**Does a range announced by a carrier count as residential?**
No. The carrier's ASN only announces the range, and the server is still in a datacenter. Real residential and business broadband are lines that the carrier sells.

**What is dual ISP?**
It means that both the usage type and the company type in a database show ISP. It describes a lookup result.

**How do I check whether an IP is residential?**
Look at who owns the ASN, then compare the usage type in at least three databases. See "How to check an IP yourself" above.

**Why is business broadband labelled residential?**
It uses the same carrier ASN as household lines, and many databases cannot tell the two apart.

**Does a residential IP keep an account from being restricted?**
No. Websites look at more than the IP type, including the device, behaviour and payment method.

Related: [Residential VPS in Europe compared](europe-isp-vps-comparison.en.md), [Finland residential VPS: who Koti Networks is for](finland-vps-koti-networks.en.md)
