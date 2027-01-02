# smart-mqtt

[中文文档](./README.zh-CN.md)

Pure-Lin, zero-FFI, single-binary lightweight **MQTT 3.1.1 / 5.0 Broker** (Mosquitto-lite + embeddable library) built on [`lin-community/smart-socket`](https://github.com/lin-community/smart-socket) and [`lin-community/mqtt`](https://github.com/lin-community/mqtt).

## Highlights

- **100% Pure Lin (`[pure]`)**: Zero C dependencies, zero OpenSSL/libc dynamic libraries, zero `std.ffi`/`@Extern`/`@Link`, zero `unsafe`.
- **Dual Delivery**: Embed directly as a library (`import smart_mqtt`) or install/build the standalone `smart-mqtt` CLI binary.
- **OASIS MQTT 3.1.1 & 5.0 Core Subset**: `CONNECT`/`CONNACK`, `PUBLISH` (QoS 0 & QoS 1), `PUBACK`, `SUBSCRIBE`/`SUBACK`, `UNSUBSCRIBE`/`UNSUBACK`, `PINGREQ`/`PINGRESP`, `DISCONNECT`, with version-aware return/reason codes.
- **Zero-Loss V311 -> V5 Upgrade**: Per-connection `SwitchableProtocol[mqtt.Packet]` handles sticky `CONNECT(V5)+SUBSCRIBE(V5)` TCP segments without dropping a single byte.
- **Zero-Copy QoS 0 Fan-Out**: Encodes each QoS 0 broadcast **once per protocol version** into immutable `smart_socket.SharedBytes` and fans out via `Session.WriteShared`.
- **Fail-Closed Security & Limits**: Pre-allocation Variable Byte Integer `maxPacketBytes` check, `maxClients`, `maxTopicBytes`, `maxTopicLevels`, `maxSubscriptionsPerClient`, bounded `RetainStore`, bounded per-session write queues with `.CloseSession` fail-closed backpressure, constant-time `StaticUsersAuth`, `AclHook`, `KeepAlive` timeout reaper, and optional `RateLimiterPlugin`.
- **Native TLS 1.3 & Custom Transports**: Built-in `std.tls` (`BrokerOptions.tlsServer`) plus pluggable `WithTransportAdapter` (e.g., TLCP or mTLS).
- **Zero-Leak Topic Trie**: Full `+`/`#` wildcard matching (stack-based `TopicSpan` avoiding per-call `List[String]` allocations), MQTT-4.7.2-1 `$SYS` isolation, per-client dedup upgrading QoS, and automatic empty-branch pruning on unsubscribe/disconnect.
- **Deterministic Will & Takeover Handling**: Atomic per-session `suppressWill` guarantees clean `DISCONNECT` and same-`ClientId` takeover never fire stale Wills (`--race` clean).

## Comparison vs Mosquitto

| Dimension | `smart-mqtt` (0.1.6) | Mosquitto |
|---|---|---|
| Runtime / Deps | 100% Pure Lin, static single binary | C + optional OpenSSL / libwebsockets |
| Embeddable in-process | Native (`Broker.New` + `PublishLocal`) | C library wrapper required |
| Protocol | MQTT 3.1.1 & 5.0 core (QoS 0 & 1) | Full MQTT 3.1/3.1.1/5.0 (incl. QoS 2, bridge) |
| Transport | TCP, native TLS 1.3, `WithTransportAdapter` | TCP, TLS (OpenSSL), WebSockets |
| Auth / ACL | `AuthHook` (constant-time), `AclHook` | Password file, dynamic security plugin |
| Scope | Edge gateways, embedded services, tests | General-purpose standalone broker |

## Installation

Requires Lin `>=0.22.0`. Add to `lin.toml`:

```toml
[dependencies]
smart_mqtt = { pkg = "lin-community/smart-mqtt", version = "^0.1.6" }
```

Or build the standalone CLI binary:

```sh
lin build -o smart-mqtt cmd/smart-mqtt
```

## Embedded Library Example

```lin
import mqtt
import smart_mqtt

pub fun Main() {
	let users = Map[String, String].New()
	users.Set("device1", "s3cr3t")

	let opts = smart_mqtt.BrokerOptions{
		listenAddr: "127.0.0.1:1883"
		maxClients: 1_000
		maxPacketBytes: 262_144
	}
	var broker = smart_mqtt.Broker.New(opts)
		.WithAuth(smart_mqtt.StaticUsersAuth(users))
		.WithAcl((_clientId, username, topic, _isPublish) => {
			match username {
				.Some(u) => u == "device1" && topic != "admin/secret"
				.None => false
			}
		})

	match broker.Start() {
		.Ok(_) => {}
		.Err(e) => {
			println("start failed: " + e.ToString())
			return
		}
	}
	defer { broker.Stop() }

	_ = broker.PublishLocal("sensors/ready", mqtt.StringToBytes("online"), true)
	let stats = broker.Stats()
	println("listening on port ${broker.BoundPort()}, retained=${stats.retainedMessages}")
}
```

## Standalone CLI Usage

```sh
# Plain TCP on default 0.0.0.0:1883
./smart-mqtt --listen 0.0.0.0:1883

# Fail-Closed auth with static users
./smart-mqtt --listen 0.0.0.0:1883 --allow-anonymous=false --user admin:secret --user edge1:pass1

# Dual TCP + TLS 1.3 (MQTTS)
./smart-mqtt --listen 127.0.0.1:1883 --tls-listen 0.0.0.0:8883 --cert cert.pem --key key.pem --max-clients 10000 --max-packet-bytes 1048576
```

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`):

| Benchmark | 0.1.6 Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchTopicTrieMatch10K` | **308.7 ns** | - | 48 B | 1 |
| `BenchBrokerBroadcastQoS0_100` | **22.5 us** | **4.24 GB/s** | 1.3 KB | 4 |

## License

Apache-2.0
