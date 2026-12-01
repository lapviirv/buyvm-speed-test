# BuyVM Speed Test: Test IPs, 100MB and 1000MB Files and iperf3 Hosts for Every Location, Plus How to Read the Numbers and Which Slice to Buy

BuyVM runs four locations and gives each one its own looking glass. Luxembourg answers on 104.244.76.191, Miami on 45.61.191.250, and both publish IPv6 addresses, DDoS-filtered addresses, 100MB and 1000MB test files, and an iperf3 hostname you can point a client at. Nothing below is estimated: it comes from the looking glass pages themselves, so you can paste it into a terminal and start measuring in a minute.

| Parameter | Luxembourg | Miami |
| --- | --- | --- |
| Location | Roost, Mersch, Luxembourg | Miami, Florida, USA |
| IPv4 | 104.244.76.191 | 45.61.191.250 |
| IPv4 (DDoS-filtered) | 198.251.89.251 | 198.251.82.2 |
| IPv4 (Anycast) | 198.251.86.22 | not listed |
| IPv6 | 2605:6400:0030:fdd5::1 | 2605:6400:0040::250 |
| 100MB file | speedtest.lu.buyvm.net/100MB.test | speedtest.mia.buyvm.net/100MB.test |
| 1000MB file | speedtest.lu.buyvm.net/1000MB.test | speedtest.mia.buyvm.net/1000MB.test |
| iperf3 host | speedtest.lu.buyvm.net | speedtest.mia.buyvm.net |

Las Vegas and New York are reached through speedtest.lv.buyvm.net and speedtest.ny.buyvm.net. Those two pages expose the looking glass entry but do not publish the same address and file list as the other two, so test them through the looking glass interface or with the same file naming pattern once you have an account.

One line on those pages is not a test target. The "Your IP Address" field shows the IP of whoever loaded the page, which is your own connection, not anything belonging to BuyVM. Ping that and you are measuring yourself.

> Most buyers end up on **Slice 1024 (1GB RAM, 20GB SSD)** at **$5** for new orders, or **Slice 2048 (2GB, 40GB SSD)** at **$10** if the box will do more than serve static pages. Both figures come from BuyVM's October 2026 price adjustment notice. The notice quotes amounts without stating the billing term, so check the term and currency on the checkout page. 👉 [See current Slice pricing and stock](https://my.frantech.ca/aff.php?aff=7343)

## All BuyVM KVM Slice plans and prices

BuyVM raised prices in October 2026 for the first time in its history, citing facility and bandwidth increases above 15% over six months. Existing customers were repriced at their next renewal, no earlier than July 1. The table shows the rates quoted for new services.

| Plan | RAM | SSD | CPU | Price (new services, USD) | Order |
| --- | --- | --- | --- | --- | --- |
| KVM Slice 512 | 512MB | 10GB | shared | $3 | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1GB | 20GB | shared | $5 | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2GB | 40GB | shared | $10 | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4096 | 4GB | not stated | 1 dedicated core | $20 | [Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 8GB | not stated | 2 dedicated cores | $38 | [Order Slice 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 12GB | not stated | 3 dedicated cores | $56 | [Order Slice 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16GB | not stated | 4 dedicated cores | $75 | [Order Slice 16GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20GB | not stated | 5 dedicated cores | $95 | [Order Slice 20GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24GB | not stated | 6 dedicated cores | $115 | [Order Slice 24GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 28GB | 28GB | not stated | 7 dedicated cores | $130 | [Order Slice 28GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 32GB | 32GB | not stated | 8 dedicated cores | $145 | [Order Slice 32GB](https://my.frantech.ca/aff.php?aff=7343) |

Two add-ons change the effective price more than the plan choice does. A Block Storage Slab costs $1.25 per month per 256GB and can be moved between services in the same facility without a reboot. Automatic backups run at 10% of the instance's base price, or $0.50 per month on the 512MB and 1GB slices. If you need disk far more than RAM, a small slice plus a slab is cheaper than jumping two plan tiers.

## Testing it yourself without fooling yourself

Use the 1000MB file, not the 100MB one. At gigabit speeds a 100MB transfer ends in under a second, and TCP never leaves its slow-start phase, so the number you get reflects the ramp-up more than the link.

bash
curl -o /dev/null -w '%{speed_download}\n' https://speedtest.lu.buyvm.net/1000MB.test


The output is bytes per second. Roughly 125,000,000 B/s equals 1 Gbps. Run it three or four times and keep the best result, because a single transfer can be dragged down by congestion anywhere along the path.

For direction, iperf3 defaults to the client sending. Add `-R` to reverse it and measure what the server can push toward you:

bash
iperf3 -c speedtest.lu.buyvm.net -P 8 -t 15
iperf3 -c speedtest.lu.buyvm.net -P 8 -t 15 -R


Use several parallel streams (`-P 8`), run each test for at least 10 seconds, and repeat against more than one target. These are the same conditions VPSBenchmarks uses for its published BuyVM trials: multiple files, 10 threads, transfers of at least 10 seconds, repeated from four different servers with only the fastest kept. That methodology includes one detail worth copying. It deliberately excludes Speedtest servers sitting under 6ms from the VPS, because a server inside the same datacenter measures the internal switch, not the internet.

Two different things get called "speed" here. Pulling a test file from the Luxembourg looking glass tells you what a visitor downloading from that facility will see. Running iperf3 from your VPS to a third-party node tells you the slice's own uplink. A box can be fast on the second and slow on the first if the route between you and the facility is poor.

## What third-party tests measured, and when

These are dated results from independent benchmark runs, not current guarantees.

**Slice 2048, Nevada, tested 28 May 2024.** Large-file HTTP transfers measured **908 Mbps download and 1.12 Gbps upload**, with monthly transfer listed as Unlimited and the host CPU identified as an AMD Ryzen 9 3900X. The four individual transfer runs moved roughly 1GB each in about 10 seconds, at latencies of 16, 16, 15 and 9 ms to the test servers.

**A 1GB plan instance in Las Vegas, tested 7 February 2023.** This was a yabs.sh run on Debian 10, kernel 5.10, one core at 3992 MHz on a Ryzen 9 3900X. Geekbench 5 came back at **932 single-core and 899 multi-core**, and fio showed about 295 MB/s on mixed 4k read/write (roughly 73.7k and 73.9k IOPS). The instance reported 3.8 GiB of RAM and 965.9 GiB of disk, figures that do not match a 1GB plan, so treat them as what that particular test instance displayed rather than as plan specifications.

Its IPv4 iperf3 results, which are the useful part for location choice:

| iperf3 target | Ping | Send | Receive |
| --- | --- | --- | --- |
| Los Angeles (Clouvider) | 7.87 ms | 3.16 Gbits/sec | 1.04 Gbits/sec |
| Dallas (Clouvider) | 48.1 ms | 2.92 Gbits/sec | 3.05 Gbits/sec |
| New York (Clouvider) | 55.2 ms | 2.70 Gbits/sec | 2.12 Gbits/sec |
| London (Clouvider) | 122 ms | 1.45 Gbits/sec | 1.16 Gbits/sec |
| North Holland (NovoServe) | 127 ms | 1.39 Gbits/sec | 1.62 Gbits/sec |
| Paris (Scaleway) | 141 ms | 4.36 Gbits/sec | 842 Mbits/sec |
| Tashkent (Uztelecom) | 232 ms | busy | 1.02 Gbits/sec |

The 4.36 Gbits/sec send toward Paris is far above every other European node in the same run, and the IPv6 test to Los Angeles hit 7.38 Gbits/sec. Both are single-run results. Read them as evidence that the port was not capped at the time, not as a bandwidth you can count on.

## Turning latency into a location decision

Ping decides how the box feels. Throughput decides how fast files move. For most small projects the first matters more, and the numbers above give a usable map from a Las Vegas vantage point: about 8ms to Los Angeles, 48ms to Dallas, 55ms to New York, and 120 to 140ms across the Atlantic to London, Paris and Amsterdam.

That translates into four rules:

- Visitors mostly in Europe: Luxembourg. Running European traffic through a US facility adds 120ms or more to every round trip.
- Visitors mostly in western North America: Las Vegas. The 2024 Nevada test and the 2023 Las Vegas test both show single-digit to low-teens latency to Los Angeles targets.
- Visitors in the US east, the Caribbean or Latin America: Miami or New York. From Las Vegas, Dallas already costs 48ms, so anything further east is worse.
- Visitors spread across two continents: pick the side where most traffic terminates and use the Anycast or failover IP options rather than splitting a $5 plan across two facilities.

Check your own latency before ordering rather than trusting this table. One `ping` or `mtr` to 104.244.76.191 and 45.61.191.250 from the network your users are on answers the question in ten seconds, and it is the only measurement that reflects your actual path.

## What a speed test will not tell you

BuyVM advertises unmetered bandwidth on these slices, and the 2024 benchmark recorded the monthly transfer limit as Unlimited. What "unmetered" means in practice for sustained high throughput is not documented on the pages I could verify. Community threads repeat a rule of thumb involving roughly 100 Mbit/s sustained with bursting to 1 Gbit/s per 4GB of RAM, and a 2023 forum discussion questioned whether the throttling policy was reasonable, but no official page states the rule and the forum thread itself was not available in full. If you plan to push several terabytes a month, open a ticket before you order and ask what the sustained expectation is. A $5 slice moving 30TB is not a reasonable assumption to build a business on.

Two things worth confirming at checkout: whether the plan you want is in stock in your preferred facility, and what the renewal rate is for your order, since the October 2026 notice distinguishes sharply between what existing customers pay and what new services cost.

## Questions that come up when testing

**Which IP should I ping, the normal one or the DDoS-filtered one?** Ping the plain IPv4 address first. The DDoS-filtered address (198.251.89.251 for Luxembourg, 198.251.82.2 for Miami) routes through filtering and can add latency that your real visitors would also see, which makes it worth testing separately if you expect attacks.

**Why does the page show a different IP than the one in the table?** Because that field is your own IP address, filled in by the server that received your request.

**Why do I get 300 Mbps when the benchmarks show 900?** Usually a single TCP stream, a long path, or a busy home connection. Add parallel streams, use the 1000MB file, and compare against a target under 50ms away before concluding anything about the server.

**Do these test files come from the same network as a VPS in that facility?** The test hosts are BuyVM-branded per-location subdomains, so they reflect that facility's connectivity. They still will not reproduce conditions inside your specific slice, which is why the iperf3 test from your own instance is the number that matters after you buy.

## Before you order

Match the plan to the job rather than to the benchmark charts. A single static site or a VPN endpoint fits Slice 512 at $3 or Slice 1024 at $5. A database or a handful of containerised services wants Slice 2048 at $10. Anything needing a guaranteed core starts at Slice 4096 at $20, and the per-core scaling above that is linear enough that you should only climb it when you can name the workload that needs the core.

Then confirm two facts with BuyVM before paying: the sustained bandwidth expectation for your traffic profile, and the renewal price attached to your specific order. Both are answerable through a ticket, and neither is answered by a speed test.

👉 [Check current BuyVM Slice plans and availability](https://my.frantech.ca/aff.php?aff=7343)
