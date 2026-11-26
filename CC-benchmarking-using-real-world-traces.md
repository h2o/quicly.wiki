This page gives an overview of how quicly's congestion controllers are compared by replaying recorded bandwidth traces through a Linux TUN interface. The procedure, the scripts and every setting are in the [README of the `experiment/tunulator-ccbench` branch](https://github.com/h2o/quicly/blob/experiment/tunulator-ccbench/README.md), which is the reference: where this page and that README differ, follow the README.

## Programs

The emulator and the endpoints are built from the quicly repository:

| Program | Source | Role |
| --- | --- | --- |
| `tunulator` | [`t/tunulator.c`](https://github.com/h2o/quicly/blob/master/t/tunulator.c) | Emulates the path for IPv4 TCP and UDP between local endpoints: trace-driven downstream bandwidth, propagation delay, and a bottleneck queue with tail drop, CoDel or DualPI2. `tunulator -h` describes its options and output. |
| `http09` | [`t/http09.c`](https://github.com/h2o/quicly/blob/master/t/http09.c) | Transfers a large response over TCP and TLS, using a selected Linux congestion controller. |
| `cli` | [`src/cli.c`](https://github.com/h2o/quicly/blob/master/src/cli.c) | Transfers a large response over QUIC, using a selected quicly congestion controller. |

The client connects to a virtual peer address routed to the TUN interface; tunulator swaps the IPv4 addresses and delivers the packets back to the server on `127.0.0.1`, so client, server and emulator run on one host and no traffic crosses a physical link.

## Traces

The benchmarks use [Soheil-ab/Cellular-Traces-NYC](https://github.com/Soheil-ab/Cellular-Traces-NYC): 23 cellular bandwidth traces recorded in New York City in 2019, covering walking, stationary users, and bus/taxi rides. The dataset authors ask users to cite their SIGCOMM 2020 paper, *Classic Meets Modern: a Pragmatic Learning-Based Congestion Control for the Internet*; see the [dataset README](https://github.com/Soheil-ab/Cellular-Traces-NYC/blob/master/README).

Each line of a trace is a millisecond timestamp allowing 1,500 IP bytes of downstream service; tunulator reads the files without conversion. The upstream direction is left effectively unconstrained: this is a downstream-bandwidth experiment, not a replay of every characteristic of the original cellular link.

## Method

The `experiment/tunulator-ccbench` branch contains the kit: scripts that run one transfer or a whole matrix of traces, queue conditions and policies, record the commands, binaries and host settings of each transfer, and render an HTML report. In outline:

- Every policy gets the same path: a 60 ms base RTT, the trace as downstream bandwidth, and a queue holding 60 ms at the trace's peak one-second rate (an experimental choice, not the buffer of the original cellular link). Initial window, pacing and packet size are the same for all policies.
- Each trace is measured under tail drop and under CoDel with ECN, at one or more target/interval settings.
- The policies are Linux TCP congestion controllers (CUBIC, BBRv1, and others loaded as modules, such as BBRv3), quicly's controllers with and without ABE and ABBA, and, for comparison, Google QUICHE's BBRv3 serving the quicly client.
- The report gives, per queue condition and per trace, goodput, IP bytes forwarded, the share of IP bytes not delivered, and the distribution of the delay of the stream's bytes from the bottleneck to the client.

Enabling ECN does not make every controller respond to CE marks in the same way, and bandwidth traces do not make the experiment deterministic: host scheduling, ACK timing, queue overflow and recovery vary between runs. The README describes what to record and how to repeat runs.
