This page describes how to compare congestion controllers by replaying recorded bandwidth traces through a Linux TUN interface. Both endpoints run on the same machine; the emulator controls the bandwidth, propagation delay, queue, and optional random loss between them.

The three programs are built from the quicly repository:

| Program | Source | Role |
| --- | --- | --- |
| `tunulator` | [`t/tunulator.c`](https://github.com/h2o/quicly/blob/master/t/tunulator.c) | Emulates the path for IPv4 TCP and UDP, using IP bytes for bandwidth and queue accounting. |
| `http09` | [`t/http09.c`](https://github.com/h2o/quicly/blob/master/t/http09.c) | Transfers an unlimited response over TCP and TLS, using a selected Linux congestion controller. |
| `cli` | [`src/cli.c`](https://github.com/h2o/quicly/blob/master/src/cli.c) | Transfers a large response over QUIC, using a selected quicly congestion controller. |

## Traces

The examples use [Soheil-ab/Cellular-Traces-NYC](https://github.com/Soheil-ab/Cellular-Traces-NYC), the same dataset used for these benchmarks. It contains 23 cellular bandwidth traces recorded in New York City in 2019, covering walking, stationary users, and bus/taxi rides. See its [`trace-info`](https://github.com/Soheil-ab/Cellular-Traces-NYC/blob/master/trace-info) for the categories. The dataset authors ask users to cite their SIGCOMM 2020 paper, *Classic Meets Modern: a Pragmatic Learning-Based Congestion Control for the Internet*; see the [dataset README](https://github.com/Soheil-ab/Cellular-Traces-NYC/blob/master/README).

```sh
git clone https://github.com/Soheil-ab/Cellular-Traces-NYC.git
git -C Cellular-Traces-NYC rev-parse HEAD
```

Each line is a millisecond timestamp providing a transmission opportunity for **1,500 IP bytes**. Repeated timestamps add capacity at that instant. Unused capacity expires; it does not accumulate while the sender is idle. These files can be passed directly to tunulator, without conversion.

`-F file start_ms` selects the downstream trace and starting offset. The trace clock starts when tunulator enters its event loop, before the client connects. Playback wraps after the final timestamp plus one millisecond, so a benchmark must select a finite measurement window explicitly.

The examples below use the interval from 1,000 ms to one second before the final timestamp, with the end excluded. For `trace-2768760-taxi3`, that is [1,000, 103,814) ms: a 102.814-second window. This leaves a margin at each end and avoids wrapping within the measurement. The upstream direction is left effectively unconstrained; this is a downstream-bandwidth experiment, not a replay of every characteristic of the original cellular link.

## Build

Use Linux with a C compiler, CMake, Perl, OpenSSL development files, Python 3, and iproute2. From a quicly checkout containing the three programs:

```sh
git submodule update --init --recursive
cmake -S . -B build/ccbench -DCMAKE_BUILD_TYPE=Release
cmake --build build/ccbench --target tunulator http09 cli -j 4
build/ccbench/tunulator -h
build/ccbench/http09 -h
build/ccbench/cli -h
```

Keep the build configuration and dependencies the same between controller variants. Record the quicly revision and binary hashes; controller names alone do not identify an implementation. For TCP, also record the kernel version and available controllers:

```sh
uname -r
sysctl net.ipv4.tcp_available_congestion_control
```

`http09 -C bbr` requires a kernel with BBR available. Loading the relevant kernel module, if necessary, is a separate host setup step; the transfer program does not install or load controllers.

## Configure the TUN interface

Run this setup once on the benchmark machine. It requires administrator privileges; the emulator and endpoints subsequently run as the ordinary user who owns the TUN interface.

```sh
sudo ip tuntap add dev tun0 mode tun user "$(id -u)"
sudo ip link set dev tun0 mtu 1500 up
sudo sysctl -w net.ipv4.conf.tun0.route_localnet=1
sudo ip route replace 192.0.2.1/32 dev tun0 src 127.0.0.1 initcwnd 30
```

Do not assign `192.0.2.1` to a local interface. The client connects to that virtual peer address, while the server listens on `127.0.0.1`. Tunulator swaps the IPv4 source and destination addresses in both directions, preserving TCP/UDP ports. The route sends both directions through the emulator. `route_localnet` permits the loopback addresses on this path; see the [Linux networking sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html).

Tunulator disables TUN checksum and segmentation offload when it attaches. The examples use a fixed 1,500-byte MTU and unfragmented IPv4 packets. No IP forwarding or NAT configuration is needed for this arrangement.

For experiments that use ECN, enable TCP ECN negotiation before starting the TCP connections:

```sh
sudo sysctl -w net.ipv4.tcp_ecn=1
```

QUIC ECN is enabled by default in `cli`. Do not pass `--disable-ecn` for an ECN experiment. Enabling negotiation does not make all congestion controllers react identically to CE marks; record the controller and kernel versions.

## Choose the path and queue

The following settings give all controllers the same offered path:

| Setting | Example |
| --- | --- |
| Added base RTT | 60 ms: `-p 0 -P 60000` (delay options are in microseconds). |
| Downstream bandwidth | `-F TRACE 1000`; this replaces the fixed-rate `-W` setting. |
| Downstream queue | 60 ms of data at the trace's highest one-second-bin rate. |
| Random loss | `-r 0 -R 0`; queue overflow can still drop packets. |
| Initial window | 30 packets: TCP route `initcwnd 30`, QUIC `-C cubic:30:p`. |
| Pacing | `http09 -p` for TCP; the final `:p` in QUIC's `-C` argument. |
| QUIC UDP payload | 1,472 bytes, giving 1,500-byte IPv4 packets. |

For taxi3, the highest one-second-bin rate is 20.376 Mbps, giving a queue of 152,820 bytes. This is an experimental queue-sizing choice, not a property inferred about the original cellular buffer.

Select the downstream queue discipline with `-Q`:

| Argument | Behavior |
| --- | --- |
| `fifo` | Tail drop when the buffer is full. |
| `codel:5:100` | CoDel with a 5 ms target and 100 ms interval; marks ECN-capable packets, otherwise drops. |
| `codel/noecn:5:100` | The same CoDel thresholds, using drops instead of ECN marks. |

`codel` and `codel/noecn` use those thresholds by default. For example, `codel:15:100` changes only the target. CoDel measures queueing delay separately from the configured propagation delay. Its buffer can still overflow, including when ECN is enabled. Random loss, if configured, happens after the bottleneck and consumes bandwidth.

## Run and capture one experiment

Run one experiment at a time on `tun0`. Save the following as `run-cc-trace.py` in the quicly checkout. It selects the trace interval and queue size, launches the server, emulator, and client in that order, and stops their process groups after capture. The extra second allows idle statistics streams to flush; only the selected trace interval contributes to the result.

```python
import argparse
from collections import Counter
import csv
import hashlib
import json
import os
from pathlib import Path
import platform
import signal
import subprocess
import sys
import time

p = argparse.ArgumentParser()
p.add_argument("protocol", choices=["tcp", "quic"])
p.add_argument("--cc", default="cubic")
p.add_argument("--trace", type=Path, required=True)
p.add_argument("--queue", default="fifo")
p.add_argument("--offset", type=int, default=1000)
p.add_argument("--end", type=int, help="Exclusive trace end in ms; defaults to last timestamp minus 1000")
p.add_argument("--build", type=Path, default=Path("build/ccbench"))
p.add_argument("--output", type=Path, required=True)
args = p.parse_args()
trace = args.trace.resolve()
entries = [int(line) for line in trace.read_text().splitlines()]
assert entries and entries == sorted(entries) and entries[0] >= 0
end_ms = args.end if args.end is not None else entries[-1] - 1000
assert 0 <= args.offset < end_ms <= entries[-1] + 1
duration_ms = end_ms - args.offset
peak_bytes_per_second = max(Counter(ms // 1000 for ms in entries).values()) * 1500
buffer_bytes = max(1500, (peak_bytes_per_second * 60 + 999) // 1000)
capacity_bytes = sum(args.offset <= ms < end_ms for ms in entries) * 1500
build = args.build.resolve()
out = args.output.resolve()
out.mkdir(parents=True, exist_ok=False)  # never overwrite a previous run
port = "4433"
credentials = ["-c", "t/assets/server.crt", "-k", "t/assets/server.key"]
if args.protocol == "tcp":
    binary = build / "http09"
    options = ["-C", args.cc, "-p"]
    request = []
else:
    binary = build / "cli"
    options = ["-C", args.cc + ":30:p", "-y", "aes128gcmsha256",
               "-u", "1472", "-U", "1472", "-M", "16777216",
               "--jumpstart-default", "0", "--jumpstart-max", "0"]
    request = ["--delivery-stats", "-p", "/10000000000"]
commands = {
    "server": [str(binary), *credentials, *options, "127.0.0.1", port],
    "tunulator": [str(build / "tunulator"), "-t", "/dev/net/tun", "-n", "tun0",
                  "-F", str(trace), str(args.offset), "-p", "0", "-P", "60000",
                  "-B", str(buffer_bytes), "-r", "0", "-R", "0",
                  "-Q", args.queue, "192.0.2.1", port],
    "client": [str(binary), *options, *request, "192.0.2.1", port],
}
route = subprocess.check_output(["ip", "route", "show", "192.0.2.1/32"], text=True)
assert all(s in route for s in ["dev tun0", "src 127.0.0.1", "initcwnd 30"]), route
metadata = dict(commands=commands, route=route, kernel=platform.release(),
    commit=subprocess.check_output(["git", "rev-parse", "HEAD"], text=True).strip(),
    tcp_ecn=Path("/proc/sys/net/ipv4/tcp_ecn").read_text().strip(),
    trace_sha256=hashlib.sha256(trace.read_bytes()).hexdigest(),
    binary_sha256={str(b): hashlib.sha256(b.read_bytes()).hexdigest()
                   for b in [binary, build / "tunulator"]},
    start_ms=args.offset, end_ms=end_ms, duration_ms=duration_ms,
    buffer_bytes=buffer_bytes, capacity_bytes=capacity_bytes)
(out / "metadata.json").write_text(json.dumps(metadata, indent=2) + "\n")
processes, files = [], []
signal.signal(signal.SIGTERM, lambda *_: sys.exit(143))

def start(name):
    stdout = (out / (name + ".jsonl")).open("w")
    stderr = (out / (name + ".log")).open("w")
    files.extend([stdout, stderr])
    processes.append(subprocess.Popen(commands[name], stdout=stdout, stderr=stderr,
                                      start_new_session=True))

try:
    start("server")
    time.sleep(0.05)
    start("tunulator")
    time.sleep(0.1)
    assert all(proc.poll() is None for proc in processes), "See server/tunulator.log"
    start("client")
    deadline = time.monotonic() + duration_ms / 1000 + 1.05
    while time.monotonic() < deadline:
        assert all(proc.poll() is None for proc in processes), "See the run's .log files"
        time.sleep(min(1, max(0, deadline - time.monotonic())))
finally:
    for proc in reversed(processes):
        try:
            os.killpg(proc.pid, signal.SIGKILL)
        except ProcessLookupError:
            pass
        proc.wait()
    for f in files:
        f.close()

application = [int(line) for line in (out / "client.jsonl").read_text().splitlines()]
assert len(application) >= duration_ms
first_up = None
app = forwarded = received = seen = 0
with (out / "tunulator.jsonl").open() as raw, (out / "curves.csv").open("w") as dst:
    writer = csv.writer(dst)
    writer.writerow(["elapsed_seconds", "application_bytes", "IP_forwarded", "IP_received"])
    writer.writerow([0, 0, 0, 0])
    for ms, line in enumerate(raw):
        if ms >= duration_ms:
            break
        flows = json.loads(line)
        if first_up is None and any(v[0] for v in flows.values()):
            first_up = ms
        if first_up is not None:
            app += application[ms - first_up]
        forwarded += sum(v[3] for v in flows.values())
        received += sum(v[2] for v in flows.values())
        seen += 1
        if seen % 10 == 0 or seen == duration_ms:
            writer.writerow([seen / 1000, app, forwarded, received])
assert seen == duration_ms and first_up is not None
assert 0 < app <= forwarded <= capacity_bytes
result = dict(application_bytes=app, IP_forwarded=forwarded, IP_received=received,
    IP_not_delivered=received - forwarded, goodput_Mbps=app * 0.008 / duration_ms,
    IP_utilization=forwarded / capacity_bytes, first_up_ms=first_up)
(out / "result.json").write_text(json.dumps(result, indent=2) + "\n")
print(json.dumps(result, indent=2))
```

For example, from the quicly checkout:

```sh
python3 run-cc-trace.py tcp --cc cubic --queue fifo \
  --trace Cellular-Traces-NYC/trace-2768760-taxi3 --output results/taxi3-tcp-cubic-fifo
python3 run-cc-trace.py tcp --cc bbr --queue fifo \
  --trace Cellular-Traces-NYC/trace-2768760-taxi3 --output results/taxi3-tcp-bbr-fifo
python3 run-cc-trace.py quic --cc cubic --queue fifo \
  --trace Cellular-Traces-NYC/trace-2768760-taxi3 --output results/taxi3-quic-cubic-fifo
```

Repeat with `--queue codel:5:100` or `--queue codel/noecn:5:100`, using a new output directory for every run. Choose TCP and QUIC congestion-control names supported by their respective implementations; a name supported by Linux is not necessarily supported by quicly.

The test credentials under `t/assets/` are sufficient for this local benchmark. The client statistics count decrypted application bytes, so TLS/QUIC and IP overhead are excluded from application goodput. `http09 -p` enables pacing with a 1 Gbit/s ceiling; QUIC pacing is selected by `:p`. Neither is the emulated bottleneck rate.

To cover all 23 cellular traces, enumerate `Cellular-Traces-NYC/trace-*` and exclude `trace-info`. Keep the start offset, queue rule, RTT, initial window, pacing, and ECN setting identical across the policies being compared. The script recomputes duration and queue size for each trace. Record the dataset revision along with the per-file hashes.

## Read the results

Tunulator stdout is JSON Lines, with one object per millisecond. Keys identify the protocol (`t` for TCP, `u` for UDP) and client port. Each array is:

```text
[upstream IP received, upstream IP forwarded,
 downstream IP received, downstream IP forwarded]
```

“Received” is counted before emulator drops; “forwarded” counts successful writes to the TUN interface. The example sums flows because it runs a single transfer at a time. If studying competing flows, retain the per-flow keys; server ports listed on one tunulator invocation share the same bottleneck in each direction.

Both `http09` client stdout and `cli --delivery-stats` contain one integer per millisecond: application bytes delivered in that interval, including zero-valued intervals. Their clock starts before connect, while tunulator has its own start time. The runner aligns application counters to the first upstream packet read by tunulator. This is an approximation at millisecond resolution, with additional client-to-TUN scheduling delay. It includes connection startup and measures the same trace window for each policy.

Useful comparisons are:

- **Application MB:** delivered application bytes divided by 1,000,000.
- **Goodput Mbps:** application bytes × 8 / duration in seconds / 1,000,000.
- **IP utilization:** downstream IP bytes forwarded / trace IP capacity over the measurement window.
- **IP not delivered:** downstream IP bytes received minus forwarded. This includes packets still in the emulator at cutoff, including its propagation-delay stage; it is not an exact packet-drop counter. Forwarded CE-marked packets do not count as undelivered.

`curves.csv` contains cumulative application and IP counters sampled every 10 ms. Plot these against elapsed time, using the same color for each controller across queue conditions. Preserve the raw logs and metadata so timing differences and loss bursts can be examined later.

A real bandwidth trace does not make the whole experiment deterministic: host scheduling, ACK timing, queue overflow, and recovery can vary between runs. Repeat each configuration, alternate the order of variants, and compare distributions as well as individual totals. When aggregating profiles, use the same completed trace set for every row. Keep the host otherwise quiet and do not overlap independent replays on the same TUN interface.
