# app-sample-usp-metrics

A sample app from [cpecontainers](https://github.com/cpecontainers): a USP
Service that publishes the gateway's CPU and memory.

It shows the other way an app on a gateway can be reached. The
[probe sample](https://github.com/cpecontainers/app-sample-probe) reports
over HTTP to a collector it is told about. This one registers an object
of its own with the gateway's USP Broker, so a Controller reads it, sets
it and subscribes to it through the gateway's agent, over the management
session the gateway already has. No collector, no credential, no second
path.

A gateway's own data model usually has CPU and memory already
(`Device.DeviceInfo.ProcessStatus.`, `Device.DeviceInfo.MemoryStatus.`).
The figures are not the point. The point is how little the app has to
say to get there: a schema, two methods and one call, on the
[usp](https://github.com/cpecontainers/usp) library, which was lifted
out of this sample.

It is built from the
[cpecontainers app template](https://github.com/cpecontainers/app-template).

## The object

`Device.X_CPECONTAINERS-IO_Metrics.`

| Parameter | Type | Access | |
|---|---|---|---|
| `Interval` | unsignedInt | read and write | Seconds between samples, 1 to 3600. Default 60 |
| `Samples` | unsignedInt | read | Samples taken since start |
| `CPUUsage` | unsignedInt | read | Percent of CPU time busy over the last interval, all cores |
| `MemoryTotal` | unsignedInt | read | KiB |
| `MemoryFree` | unsignedInt | read | KiB |
| `MemoryAvailable` | unsignedInt | read | KiB |
| `LoadAverage` | string | read | One-minute load average |
| `Uptime` | unsignedInt | read | Seconds |

| Event | Arguments | |
|---|---|---|
| `Sample!` | `CPUUsage`, `MemoryFree`, `MemoryAvailable`, `LoadAverage` | Sent after each sample to every subscription that asks for it |

A figure the app could not read is left out of a Get and of the event.
It is never reported as zero.

The figures come from `/proc`. A container shares the gateway's kernel,
so unless the runtime virtualises `/proc` they describe the whole
gateway, not the container. On both firmwares below `MemoryTotal`
was the gateway's.

## Use it from a Controller

```
Get      Device.X_CPECONTAINERS-IO_Metrics.
Set      Device.X_CPECONTAINERS-IO_Metrics.Interval = 10
Add      Device.LocalAgent.Subscription.
           NotifType = Event
           ReferenceList = Device.X_CPECONTAINERS-IO_Metrics.Sample!
           Enable = true
```

A Set takes effect within a second. Each `Sample!` then arrives as a
Notify on the Controller's own transport. To collect on a schedule
instead of being pushed to, point one of the gateway's Bulk Data
profiles at the object: the gateway's agent reads it like any other
part of its data model.

Value changes are not notified. `CPUUsage` changes with every sample,
and the event carries the sample whole.

## Settings

| Variable | Sets | Default |
|---|---|---|
| `USP_METRICS_INTERVAL_SECONDS` | `Interval` at start | 60 |
| `USP_METRICS_SOCKET` | The Broker's socket for Services | `/var/run/usp/broker_controller_path`, then `/run/usp/broker_controller_path` |

`Interval` set over USP is not kept across a restart.

## Install

The app needs the Broker's sockets inside its container and nothing
else: no network.

On prplOS the install asks for them:

```
Device.SoftwareModules.InstallDU(
  URL="docker://ghcr.io/cpecontainers/app-sample-usp-metrics:<version>-amd64",
  UUID="<a version 5 UUID>",
  ExecutionEnvRef="generic",
  HostObject=[{Source="/var/run/usp", Destination="/run/usp", Options="type=mount,bind,create=dir"}])
```

The tag names the gateway's architecture. A release's plain tag,
`<version>`, is a multi-architecture image, which prplOS 5.2.1 cannot
pull; `<version>-amd64`, `<version>-arm64`, `<version>-armv7` and `<version>-mips64` each
name one architecture's image by itself.

On OpenWrt with swmodd, as cpe-labs builds it, every container gets them:

```
Device.SoftwareModules.InstallDU(
  URL="docker://ghcr.io/cpecontainers/app-sample-usp-metrics:<version>",
  UUID="<a UUID>",
  ExecutionEnvRef="Device.SoftwareModules.ExecEnv.1")
```

Then, on the gateway, `obuspa -c get Device.X_CPECONTAINERS-IO_Metrics.`
shows the object served by the gateway's agent.

### On RDK-B

RDK-B's software module manager fetches a tar of an OCI bundle over
HTTP, and an install passes the app no settings: they are in the bundle.
The release's `usp-metrics-rdkb-arm64.tar` works as it is. To change a
setting, make a bundle around the released binary with
[`rdkb/bundle.sh`](rdkb/bundle.sh), which needs `jq`:

```bash
rdkb/bundle.sh usp-metrics-aarch64-unknown-linux-musl arm64 usp-metrics.tar \
  USP_METRICS_INTERVAL_SECONDS=10
```

Serve it from a host whose name has a dot in it, then:

```
Device.SoftwareModules.InstallDU(
  URL="http://<host>/usp-metrics.tar",
  UUID="<a UUID>",
  ExecutionEnvRef="default")
```

The bundle gives the app a network namespace of its own with nothing in
it, and binds in the Broker's sockets: it reaches the Broker and nothing
else.

## Footprint

| | |
|---|---|
| Binary, armv7 | 397 KB |
| Binary, aarch64 | 384 KB |
| Binary, mips64 | 564 KB |
| Binary, x86_64 and the image | 420 KB |
| Resident memory, running on prplOS 5.2.1 | 392 KB |
| Threads | 2: the sampler and the Broker connection |
| Writes to storage | none |

The USP Service costs about 40 KB of binary over the template's
heartbeat. CI fails a binary over 1 MB.

## Where it has run

`compatibility.yaml` holds the records: prplOS 5.2.1 and OpenWrt 24.10.8
with the iopsys TR-181 stack, both emulated in the
[cpe-labs](https://github.com/ispx-limited/cpe-labs) harnesses, with an
MQTT broker standing in for the Controller. On each: installed,
registered, read and set through the gateway's agent, `Sample!` seen on
the Controller's topic every interval, and gone from the data model
after an uninstall.

## Build

```bash
cargo run -- --once                         # one sample to stdout, no Broker
docker build --target binaries -o out .     # static binaries per architecture
```

## Releases

Each release publishes static binaries for armv7, aarch64, x86_64 and mips64
with `SHA256SUMS` and a build provenance attestation each, and an image
for the same architectures at
`ghcr.io/cpecontainers/app-sample-usp-metrics:<version>`, signed with
cosign's keyless signing. `image.txt` on the release gives the image by
digest.

Each architecture's image is also tagged by itself, `<version>-amd64`,
`<version>-arm64`, `<version>-armv7` and `<version>-mips64`, for gateways whose puller
cannot read a multi-architecture image. `images-by-architecture.txt` on
the release lists them by digest, and each is signed.

Each release also carries `usp-metrics-rdkb-arm64.tar` and
`usp-metrics-rdkb-armv7.tar`, for RDK-B, which pulls no image: OCI
bundles around the same binaries, in the same `SHA256SUMS` and
attestations.

## Limitations

- Releases before 0.2.0 were signed when the organisation was named
  broadbandhub. To verify one, give
  `https://github.com/broadbandhub/app-sample-usp-metrics/` as the certificate identity.
- One object: no tables, no commands, no search expressions in paths.
  That is the limit of the library's Service today.
- The data model is described in this README only. There is no BBF data
  model document for it.
- Not run through a reboot. On RDK-B an app does not start again after a reboot until its
  execution unit is set `Active`.
- The armv7 RDK-B bundle has not been run. The template's has, as a
  32-bit process on the 64-bit reference image.
- The Unix domain socket is the only transport to the Broker.
- Without a Broker the app samples and prints, and nobody can reach it.
