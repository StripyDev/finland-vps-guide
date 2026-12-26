# Finland to China latency: measurements from Helsinki VPS servers (2026)

[中文](finland-china-latency.zh.md)

> Disclosure: I run Koti Networks, and all of these numbers involve our servers. Third-party tests are linked.
> Last updated: 2026-12-26.

## Short answer

- **Hong Kong to a VPS in Finland: about 128 to 133 ms** when traffic uses RETN's land route across Eurasia.
- **Beijing to Finland: about 129 ms** when relayed through an optimised line in Moscow.
- **Unoptimised direct routes: about 240 ms**, because traffic detours through Western Europe.

Finland is closer to China than the US West Coast is. The route makes most of the difference.

## Measurements

| Path | Round-trip time | Tested by |
| --- | --- | --- |
| Hong Kong (Akile) to Estonian ingress, RETN | 128.5 ms | [Koti](https://www.nodeseek.com/post-1154047-1) |
| Hong Kong (DataWave) to Finnish VPS, RETN | 132.6 ms | [NodeSeek user](https://www.nodeseek.com/post-1156873-1) |
| Hong Kong (NNC) to Finnish VPS, RETN | 132.6 ms average, 0% loss over 200 packets | [MeowVPS review](https://www.nodeseek.com/post-1157029-1) |
| Beijing via optimised Moscow line to Finland | about 129 ms | Koti |
| Beijing Telecom via Moscow CN2 GIA to Finland | about 116 ms (datacenter entry), about 128 ms (inbound address) | [NodeSeek user](https://www.nodeseek.com/post-1089514-1) |
| Germany to Estonian ingress | 34.3 ms average, 0% loss | [MeowVPS review](https://www.nodeseek.com/post-1157029-1) |
| Germany to Swedish ingress | 30.5 ms average, 0% loss | [MeowVPS review](https://www.nodeseek.com/post-1157029-1) |
| Finland to Guangdong Telecom, unoptimised | about 240 ms | [NodeSeek user](https://www.nodeseek.com/post-1142982-1) |

Different people took these at different times, so read them as a guide and not as an SLA. The Beijing Telecom user test used our Fixed Shared product, and the optimised Moscow line is still in beta. The linked pages are in Chinese.

## The Hong Kong to Finland route

An excerpt from an MTR published by a NodeSeek user:

```text
 1  103.97.175.x      0.7ms  AS142433 DataWave (Hong Kong)
 2  88.135.74.x       0.4ms  AS983 Akari Networks (Hong Kong)
 8  87.245.233.132  129.0ms  AS9002 RETN
 9  139.45.218.3    128.4ms  AS9002 RETN (Tallinn)
12  86.110.x.x      132.6ms  Koti ingress
```

Traffic enters RETN in Hong Kong and next shows up in Tallinn, with no detour through Western Europe.

## Not every Hong Kong server gets 130 ms

The Hong Kong server has to hand traffic to RETN **inside Hong Kong**. The same user tested two that do not:

| Hong Kong server | Where it reaches RETN | Round-trip time |
| --- | --- | --- |
| GoMami | London, via GTT | about 239 ms |
| RFC | Europe, via PCCW | 222 to 444 ms |
| DataWave | Hong Kong | 132.6 ms |

Ask a provider for an MTR to Estonia before you buy a relay server.

The relay can be cheap. The DataWave Hong Kong Standard A2 used here cost [CNY 15 a month with 512 MB of memory and 1 TB of traffic](https://www.nodeseek.com/post-1156873-1), which is enough for forwarding. It has no optimised route to mainland China, so users there still need another server in front of it.

## Why Finland is closer than it looks

| Path | Great-circle distance | Theoretical minimum round trip in fibre |
| --- | --- | --- |
| Helsinki - Beijing | about 6,300 km | about 63 ms |
| Helsinki - Hong Kong | about 7,800 km | about 78 ms |
| Los Angeles - Shanghai | about 10,400 km | about 104 ms |

The minimum assumes 1 ms of round trip per 100 km. Real cables do not follow straight lines and pass through extra equipment, so measured values are much higher.

## How to test it yourself

```bash
# Latency and packet loss over 200 packets
ping -c 200 <target-ip>

# Route with ASNs
mtr -rwzc 100 <target-ip>

# Single-stream bandwidth, needs iperf3 on both ends
iperf3 -c <target-ip> -t 10
iperf3 -c <target-ip> -t 10 -R
```

Three tips:

1. The forward and return paths can differ, so run MTR from both ends.
2. Test again in the evening in China, because daytime results tend to look better.
3. Low latency does not mean high bandwidth. In the MeowVPS review, a single stream between Hong Kong and the Estonian ingress reached roughly 140 to 170 Mbps.

## FAQ

**Is Finland or the US West Coast closer to China?**
Finland. Helsinki to Beijing is about 6,300 km, while Los Angeles to Shanghai is about 10,400 km.

**Why do many European servers show 200 ms or more to China?**
Their traffic often goes through Western Europe and long subsea cables, or crosses congested links.

**Does the 130 ms figure include my own connection?**
No. Add the latency between you and the Hong Kong server.

Related: [Finland VPS with a local ISP IP: who Koti Networks is for](finland-vps-koti-networks.en.md)
