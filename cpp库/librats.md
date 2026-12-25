---
aliases: [librats, rats, librats P2P]
tags: [cpp库, 网络库, P2P]
---

# librats

高性能、轻量级的点对点（P2P）网络库，C++17 编写，提供 C、Node.js、Java、Python、Rust、React Native、Android、iOS 绑定。设计目标：小而快，适合低功耗与嵌入式设备；从极小核心起步，按需启用特性。官网 <https://librats.com>，仓库 <https://github.com/librats/librats>。

相关：[[libraries]]

## 一、定位与特点

- **无服务器的直接连接**：程序之间直接用加密连接通信，无需中间服务器。
- **自发现**：局域网用 mDNS、广域网用 BitTorrent Mainline DHT 找节点，还能穿透家庭路由器。
- **两种传输、一套 API**：UDP（首选）与 TCP。拨号先试 UDP，1.2 秒内不成功再并发试 TCP，因此 UDP 不友好的网络也能连上；默认拥塞控制 BBR（可选 Reno）。
- **加密与身份认证**：每条连接用 Noise 协议加密认证；peer id 即节点公钥（64 字符 hex），对方无法冒充。
- **自己 speak 自己的协议**：用 BitTorrent DHT 找节点，但只连 librats 节点，不与 WebRTC / libp2p / BitTorrent 客户端互通。
- 持久化身份：指定 `data_dir` 后密钥对（及 PeerId）跨重启保持不变。MIT 许可。

## 二、核心概念

- **node（RatsNode）**：一个 P2P 节点，由 peer id 标识。构造后需 `start()` 才运行，退出用 `destroy()`（支持 `with` 上下文）。
- **channel（通道）**：消息按命名通道发送（如 `"chat"`、`"state"`），wire 上哈希为 16 位 id。
  - 可靠、有序（实时消息除外）；仅连接存活期间有效，无存储转发；单条消息上限近 64 MiB；接收方无 handler 的消息被静默丢弃。
- **feature（子系统）**：默认全部关闭，须在 `start()` 前调用 `enable_xxx()` 启用（JSON handler 与 pub/sub 订阅例外，可运行时增删）。

## 三、最小示例（Python 绑定）

```python
from librats_py import RatsNode

node = RatsNode(8080, data_dir="./state", protocol="my-app/1.0")
node.on_peer_connected(lambda pid: node.send(pid, "chat", b"hello"))
node.on("chat", lambda pid, data: print(pid[:8], data.decode()))
node.enable_mdns()          # 局域网发现

with node:
    node.start()
    print("I am", node.local_id, "on port", node.listen_port)
    input("Enter to quit\n")
```

C++ 核心用法类似：构造 node → 注册 handler → `enable_*` → `start()` → 收发消息 → `destroy()`。handler 运行在 librats 自有线程上，应保持简短（慢活丢给业务线程队列）；不能在 handler 内 `stop()`/`destroy()` 自己。

## 四、节点发现（三种，可叠加）

| 方式 | API | 说明 |
|---|---|---|
| mDNS | `enable_mdns()` | 局域网多播，通常几秒内互相发现 |
| DHT | `enable_dht(dht_port=0, discovery_key=None)` | BitTorrent mainline DHT，全球范围；默认按相同 `protocol` 查找，`dht_set_keys([...])` 可随时改 |
| Peer exchange | `enable_peer_exchange()` | 已连接节点互相交换已知节点，一个联系人即可找到其余 |

`protocol` 字符串（默认 `"librats/1.0"`）绑定进握手，决定哪些节点能互联、DHT 搜索哪些节点——是应用隔离标识，但不是密码。

## 五、功能子系统（按需启用）

| 功能 | 启用 | 主要 API |
|---|---|---|
| JSON 消息 | `enable_json()` | `on_json` / `once_json` / `off_json` / `send_json` / `broadcast_json` |
| Pub/Sub（GossipSub） | `enable_pubsub()` | `subscribe` / `unsubscribe` / `publish`，按 topic 传播，经中间节点扩散 |
| 文件传输 | `enable_file_transfer(temp_dir)` | `send_file` / `send_directory` / `accept_file` / `reject_file` / `pause_file` / `resume_file` / `cancel_file`，回调 `on_file_offer` / `on_file_progress` / `on_file_complete` |
| 端口映射 | `enable_port_mapping(upnp, natpmp)` | UPnP / NAT-PMP 让路由器转发端口 |
| 打洞 | `enable_hole_punch()` | `punch_peer(peer_id)`，借助共同节点同时拨号穿透 NAT |
| 中继 | `enable_relay(serve)` | `connect_via_relay(peer_id)`，经共同节点转发，端到端仍加密 |
| Ping | `enable_ping()` | `peer_rtt_ms(peer_id)` |
| 重连 | `enable_reconnect()` / `enable_reconnect_lost(ms)` | `add_reconnect(host, port)` / `remove_reconnect(...)`，退避重连；`data_dir` 可持久化列表 |

**NAT 穿透三档**（成本从低到高）：端口映射 → 打洞（对称 NAT 无效）→ 中继（消耗中继者带宽）。打洞与中继同开时，打洞失败自动回退中继，后续打洞成功可切回直连。

## 六、消息发送要点

- `send()` 入队即返回；发送快于链路承载时队列增长，超过 `send_queue_limit`（默认 8 MiB）会以 `SLOW_CONSUMER` 断开。用 `peer_writable()` + `on_peer_writable` 做背压。
- 实时消息：`lifetime_ms` 参数（上限 30s、负载 4 MiB），超时未达即丢弃、不重传、不保序——适合音视频帧。可用 `path_stats()` / `on_peer_path` 获取带宽、RTT、丢包等做码率自适应。

## 七、配置与生命周期

关键配置（关键字参数）：`listen_port`（默认 0 自动选）、`protocol`、`data_dir`、`max_peers`（0 无限）、`security`（`NOISE`，`PLAINTEXT` 仅调试）、`bind_address`（`"::"`）、`dial_only`、`transports`（UDP/TCP/两者）、`preferred_transport`、`transport_fallback_ms`（1200）、`congestion_control`（BBR/Reno）、`udp_receive_window`（16 MiB）、`reactor_threads`（1）等。

生命周期：`RatsNode(...)` → `start()` → `stop()`（关闭连接，可再 start）→ `destroy()`（释放，之后调用抛错）。重启保留 id 与特性，但不保留连接。错误统一继承 `RatsError`（如 `RatsNoSuchPeerError`、`RatsAlreadyStartedError`）；查询类无结果返回 `None` 而非抛异常。

## 八、选型与适用

- 适合：无服务器聊天/消息、多机状态同步、局域网自发现、文件共享、跨语言服务互通。
- 注意：握手只认相同 `protocol`，若要限制特定节点需自行维护可信 peer id 白名单；handler 收到的数据需自行校验。
- 与 [[libev]] / [[libevent]] 的区别：librats 是带身份、加密、发现、传输的**完整 P2P 网络库**；libev/libevent 只是底层**事件循环/事件通知**机制。

## 参考

- librats 官网：<https://librats.com>
- GitHub 仓库 README（2026-12-15 查阅）：<https://github.com/librats/librats>
- Python 绑定文档（PyPI，v3.0.7，2026-12-15 查阅）：<https://pypi.org/project/librats/>

## 许可证

- **MIT**。
- 依据：librats 官方仓库 LICENSE <https://github.com/librats/librats/blob/master/LICENSE>、PyPI 项目页（2026-12-16 查阅）。
