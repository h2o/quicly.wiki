This page explains how the CPU usage of quicly serving at a fixed rate can be taken, by describing how the benchmark numbers shown in https://github.com/h2o/quicly/pull/359 have been taken.

## Setup

||Sender|Receiver|
|:---:|---|---|
|CPU|Intel Core i5 9400 @ 4GHz|AMD Ryzen 3 3200G @ 3.6GHz|
|NIC|Intel X550|Aquantia aqc107|

To eliminate confusion caused by tasks being distributed differently among multiple CPU cores, both the sender and receiver had all the CPU cores disabled except one core. This was done by setting `/sys/devices/system/cpu/cpuX/online` to zero for all X but zero. CPU clocks were set to the respective rates by adjusting /sys/devices/system/cpu/cpu*/scaling_(min|max)_freq.

The throughput of the receiver was capped to 5gbe by using `ethtool`, as quicly/cli command running as client does not yet support GRO and therefore cannot handle data arriving at 10gbe line rate.

net.core.wmem_(default|max) were set to 2MB. net.core.rmem_(default|max) were set to 8MB.

To change the GSO size used by the quicly/cli command, change `#define MAX_BURST_PACKETS 10` in src/cli.c to the desired number of packets.

## Running Endpoints

### quicly

On the sender-side, run `cli -k server.key -c server.crt -y aes128gcmsha256 -G 0.0.0.0 4433`.

On the receiver-side, run `cli -M 10000000000 -m 10000000000 -p /20000000000 -O -u 1472 <sender-address> 4433`. This instructs the receiver to fetch 20GB of data from the server, using a UDP datagrams with payload size of 1,472 bytes. It sets connection- and stream-level flow control to 10GB to avoid potential issues caused by flow control limits.

### picotls

On the receiver-side, run `cli -k server.key -c server.crt -y aes128gcmsha256 -B 0.0.0.0 4433`.

On the sender-side, run `cli -B <receiver-address> 4433`. This instructs the sender to continue pushing data at full speed. When enough data is taken, press Ctrl-C to stop the sender.