This page describes the method to obtain traces once https://github.com/h2o/quicly/pull/166 gets merged.

## DTrace / eBPF Tracing

The H2O project implements dtrace (or eBPF) probes, to let the users obtain traces in a cross-protocol-stack manner.

Each subproject defines it's own probe definition in file named `<subproject>-probes.d`.

## Generating the Trace Script

In case of quicly, a helper program is provided for generating dtrace / ebpf script from the probe definition file.

Run `misc/probe2trace.pl < quicly-probes.d > trace.d` to generate and save the trace script as `trace.d`.

## Collecting the Trace on macOS

To collect the trace log on macOS, invoke the command that you want to run via dtrace.
The example below runs the cli command, with `trace.d` script being attached.
The trace log is stored in `trace.out`.

```
% sudo dtrace -s trace.d -o trace.out -c './cli <options...>'
```

As the log would contain both the output of the dtrace command and the output from the script, apply `egrep '^{'`, to extract the output from the script (i.e., JSON logging).

## Collecting the Trace on Linux

To collect the trace log on linux, invoke the command tat you want to run via bpftrace.

TBD