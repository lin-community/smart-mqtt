# smart-mqtt

[English Documentation](./README.md)

基于 [`lin-community/smart-socket`](https://github.com/lin-community/smart-socket) 与 [`lin-community/mqtt`](https://github.com/lin-community/mqtt) 构建的纯 Lin、零 FFI、单二进制轻量 **MQTT 3.1.1 / 5.0 Broker**（Mosquitto 平替 + 可内嵌库）。

## 核心特性

- **100% 纯 Lin（`[pure]`）**：零 C 依赖、零 OpenSSL/libc 动态库、零 `std.ffi`/`@Extern`/`@Link`、零 `unsafe`。
- **双交付形态**：既可作为库直接内嵌（`import smart_mqtt` + `PublishLocal`），也可编译为独立静态 `smart-mqtt` 单二进制 CLI。
- **MQTT 3.1.1 & 5.0 核心子集**：支持 `CONNECT`/`CONNACK`、`PUBLISH`（QoS 0 & QoS 1）、`PUBACK`、`SUBSCRIBE`/`SUBACK`、`UNSUBSCRIBE`/`UNSUBACK`、`PINGREQ`/`PINGRESP`、`DISCONNECT`，严格区分 V311 与 V5 返回码/原因码。
- **零丢粘包版本升级**：每连接独立 `SwitchableProtocol[mqtt.Packet]`，单包粘着 `CONNECT(V5)+SUBSCRIBE(V5)` 零字节丢失。
- **QoS 0 零拷贝广播扇出**：按协议版本仅编码 **1 次**并装入 `smart_socket.SharedBytes`，通过 `Session.WriteShared` 扇出给全部订阅者。
- **Fail-Closed 安全与资源预算**：分配前 VarInt `maxPacketBytes` 预检、`maxClients`、`maxTopicBytes`、`maxTopicLevels`、`maxSubscriptionsPerClient`、有界 `RetainStore`、常量时间 `StaticUsersAuth`、`AclHook`、`KeepAlive` 超时踢人与可选 `RateLimiterPlugin`。
- **原生 TLS 1.3 与可插拔传输**：内置 `std.tls`（`BrokerOptions.tlsServer`）并支持 `WithTransportAdapter`（可外部接入国密 TLCP 等传输层）。
- **零泄漏通配符订阅树**：支持 `+`/`#`（基于栈上 `TopicSpan` 匹配，避免每次调用分配 `List[String]`）、MQTT-4.7.2-1 `$SYS` 隔离、同客户端去重取最高 QoS、退订/断连自动剪除空分支（活跃节点归零）。
- **精确遗嘱与同 ClientId 接管**：每会话原子标记 `suppressWill`，确保正常 `DISCONNECT` 与同 `ClientId` 踢旧接管绝不误发遗嘱（`--race` 零竞争）。

## 与 Mosquitto 对比

| 维度 | `smart-mqtt` (0.1.4) | Mosquitto |
|---|---|---|
| 运行时与依赖 | 100% 纯 Lin，静态单二进制 | C + 可选 OpenSSL / libwebsockets |
| 进程内嵌入 | 原生支持（`Broker.New` + `PublishLocal`） | 需封装 C 库 |
| 协议范围 | MQTT 3.1.1 & 5.0 核心（QoS 0 & 1） | 完整 MQTT 3.1/3.1.1/5.0（含 QoS 2、桥接） |
| 传输安全 | TCP、原生 TLS 1.3、`WithTransportAdapter` | TCP、TLS (OpenSSL)、WebSockets |
| 鉴权与 ACL | 常量时间 `StaticUsersAuth`、`AuthHook`、`AclHook` | 密码文件、动态安全插件 |
| 定位 | 边缘网关、内嵌服务、单元/集成测试 | 通用独立 Broker |

## 安装

要求 Lin `>=0.22.0`。在 `lin.toml` 中添加依赖：

```toml
[dependencies]
smart_mqtt = { pkg = "lin-community/smart-mqtt", version = "^0.1.4" }
```

或编译独立 CLI 二进制：

```sh
lin build -o smart-mqtt cmd/smart-mqtt
```

## 内嵌库示例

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

## 独立 CLI 使用

```sh
# 默认监听 0.0.0.0:1883
./smart-mqtt --listen 0.0.0.0:1883

# 开启 Fail-Closed 静态用户鉴权
./smart-mqtt --listen 0.0.0.0:1883 --allow-anonymous=false --user admin:secret --user edge1:pass1

# 同时开启 TCP + 原生 TLS 1.3（MQTTS）
./smart-mqtt --listen 127.0.0.1:1883 --tls-listen 0.0.0.0:8883 --cert cert.pem --key key.pem --max-clients 10000 --max-packet-bytes 1048576
```

## 性能基准

基于 Apple Silicon 实测（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench --opt speed --samples 5 --time 200ms .`）：

| 基准用例 | 0.1.3 | 0.1.4 | 提速 | B/op | allocs/op |
|---|---:|---:|---:|---:|---:|
| `BenchTopicTrieMatch10K` | 827.9 ns | **324.4 ns** | **2.55x** | 48 B | 1 |
| `BenchBrokerBroadcastQoS0_100` | 44.9 us (2.12 GB/s) | **22.6 us (4.23 GB/s)** | **1.99x** | 1.4 KB | 4 |

## 许可证

Apache-2.0
