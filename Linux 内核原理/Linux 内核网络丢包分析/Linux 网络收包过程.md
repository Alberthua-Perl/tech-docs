# Linux 网络收包完整过程

> 本文以 **x86_64 + Linux 4.18 内核 + TCP/IPv4 + Intel 万兆网卡（ixgbe / i40e 风格）** 为背景，描述一个以太网帧从网卡物理引脚进入，到最终通过 `recv()` 到达用户态缓冲区的完整链路。
>
> 与千兆网卡（如 e1000e）最大的不同在于：万兆网卡普遍采用 **多队列（Multi-Queue）+ MSI-X 中断 + RSS（Receive Side Scaling）** 架构，可把不同流的数据分发到多个 CPU 核心并行处理，从而突破单核软中断瓶颈。
>
> 每一阶段均标注：
> - **物理地点**：网卡、内存、哪个 CPU 核心、用户态/内核态
> - **关键函数**：内核调用链
> - **关键数据结构**：核心结构体及字段含义

---

- [Linux 网络收包完整过程](#linux-网络收包完整过程)
  - [0. 整体鸟瞰](#0-整体鸟瞰)
  - [1. 物理层：网卡接收与 DMA](#1-物理层网卡接收与-dma)
    - [1.1 物理地点](#11-物理地点)
    - [1.2 关键数据结构](#12-关键数据结构)
      - [`struct sk_buff`（后续包装用）](#struct-sk_buff后续包装用)
      - [`struct napi_struct`](#struct-napi_struct)
      - [`struct net_device`](#struct-net_device)
      - [`struct ixgbe_q_vector`（每队列一个 NAPI 上下文）](#struct-ixgbe_q_vector每队列一个-napi-上下文)
      - [`struct ixgbe_ring`（每个 RX/TX 队列一个）](#struct-ixgbe_ring每个-rxtx-队列一个)
      - [RSS 重定向表 / 哈希函数配置](#rss-重定向表--哈希函数配置)
      - [网卡 RX Descriptor Ring（以 ixgbe 为例）](#网卡-rx-descriptor-ring以-ixgbe-为例)
    - [1.3 发生的事情](#13-发生的事情)
  - [1.5 万兆网卡的多队列与 RSS 架构](#15-万兆网卡的多队列与-rss-架构)
    - [1.5.1 RSS（Receive Side Scaling）](#151-rssreceive-side-scaling)
    - [1.5.2 MSI-X 中断映射](#152-msi-x-中断映射)
    - [1.5.3 ixgbe 与 i40e 的差异](#153-ixgbe-与-i40e-的差异)
    - [1.5.4 为什么千兆网卡不需要这么复杂？](#154-为什么千兆网卡不需要这么复杂)
  - [2. 硬中断阶段：CPU 响应与 NAPI 调度](#2-硬中断阶段cpu-响应与-napi-调度)
    - [2.1 物理地点](#21-物理地点)
    - [2.2 关键函数调用链](#22-关键函数调用链)
    - [2.3 关键数据结构](#23-关键数据结构)
      - [`struct softnet_data`（每 CPU 一个）](#struct-softnet_data每-cpu-一个)
    - [2.4 发生的事情](#24-发生的事情)
  - [3. 软中断阶段：NAPI 轮询与 skb 构建](#3-软中断阶段napi-轮询与-skb-构建)
    - [3.1 物理地点](#31-物理地点)
    - [3.2 关键函数调用链](#32-关键函数调用链)
    - [3.3 关键函数详解](#33-关键函数详解)
      - [`net_rx_action()`](#net_rx_action)
      - [`ixgbe_clean_rx_irq()` 典型流程](#ixgbe_clean_rx_irq-典型流程)
    - [3.4 发生的事情](#34-发生的事情)
  - [4. 数据链路层与协议栈分发](#4-数据链路层与协议栈分发)
    - [4.1 物理地点](#41-物理地点)
    - [4.2 关键函数调用链](#42-关键函数调用链)
    - [4.3 关键数据结构](#43-关键数据结构)
      - [`struct packet_type`](#struct-packet_type)
      - [`eth_type_trans()` 设置 `skb->protocol`](#eth_type_trans-设置-skb-protocol)
    - [4.4 发生的事情](#44-发生的事情)
  - [5. 网络层：IP 处理与路由](#5-网络层ip-处理与路由)
    - [5.1 物理地点](#51-物理地点)
    - [5.2 关键函数调用链](#52-关键函数调用链)
    - [5.3 关键函数详解](#53-关键函数详解)
      - [`ip_rcv()`](#ip_rcv)
      - [`ip_rcv_finish()`](#ip_rcv_finish)
      - [`ip_local_deliver()`](#ip_local_deliver)
      - [`ip_local_deliver_finish()`](#ip_local_deliver_finish)
    - [5.4 关键数据结构](#54-关键数据结构)
      - [`struct iphdr`](#struct-iphdr)
      - [`struct rtable` / `struct dst_entry`](#struct-rtable--struct-dst_entry)
    - [5.5 发生的事情](#55-发生的事情)
  - [6. 传输层：TCP 接收处理](#6-传输层tcp-接收处理)
    - [6.1 物理地点](#61-物理地点)
    - [6.2 关键函数调用链](#62-关键函数调用链)
    - [6.3 关键函数详解](#63-关键函数详解)
      - [`tcp_v4_rcv()`](#tcp_v4_rcv)
      - [`tcp_rcv_established()`](#tcp_rcv_established)
      - [`tcp_queue_rcv()` / `tcp_data_queue()`](#tcp_queue_rcv--tcp_data_queue)
      - [`tcp_data_ready()` / `sock_def_readable()`](#tcp_data_ready--sock_def_readable)
    - [6.4 关键数据结构](#64-关键数据结构)
      - [`struct tcphdr`](#struct-tcphdr)
      - [`struct tcp_sock`（继承自 `inet_connection_sock` → `inet_sock` → `sock`）](#struct-tcp_sock继承自-inet_connection_sock--inet_sock--sock)
      - [`struct sock`（通用 socket 内核表示）](#struct-sock通用-socket-内核表示)
      - [`struct socket`](#struct-socket)
    - [6.4.1 重点标注：`listen_sock->sk_lock` 锁](#641-重点标注listen_sock-sk_lock-锁)
      - [数据结构：`struct sock_lock`](#数据结构struct-sock_lock)
      - [两把锁 API 的语义](#两把锁-api-的语义)
      - [Listen socket 上的典型代码路径](#listen-socket-上的典型代码路径)
      - [`sk_backlog` 积压队列机制](#sk_backlog-积压队列机制)
      - [`sk_lock` 保护的数据](#sk_lock-保护的数据)
      - [与 `tcp_hashinfo` 锁的关系](#与-tcp_hashinfo-锁的关系)
      - [为什么 Listen socket 特别需要这把锁？](#为什么-listen-socket-特别需要这把锁)
      - [常见误区](#常见误区)
    - [6.5 发生的事情](#65-发生的事情)
  - [7. 系统调用：用户态 `recv()` 读取数据](#7-系统调用用户态-recv-读取数据)
    - [7.1 物理地点](#71-物理地点)
    - [7.2 关键函数调用链](#72-关键函数调用链)
    - [7.3 关键函数详解](#73-关键函数详解)
      - [`tcp_recvmsg()`](#tcp_recvmsg)
      - [`skb_copy_datagram_msg()`](#skb_copy_datagram_msg)
    - [7.4 关键数据结构](#74-关键数据结构)
      - [`struct msghdr`](#struct-msghdr)
      - [`struct iov_iter`](#struct-iov_iter)
    - [7.5 发生的事情](#75-发生的事情)
  - [8. 物理地点总览](#8-物理地点总览)
  - [9. 关键优化点](#9-关键优化点)
    - [9.1 万兆网卡必备优化](#91-万兆网卡必备优化)
    - [9.2 更激进的优化路径](#92-更激进的优化路径)
    - [9.3 千兆 vs 万兆设计差异总结](#93-千兆-vs-万兆设计差异总结)
  - [10. 数据包在内存中的形态变化](#10-数据包在内存中的形态变化)
  - [参考源码路径（Linux 4.18）](#参考源码路径linux-418)
    - [ixgbe（82599 / X520 / X540）](#ixgbe82599--x520--x540)
    - [i40e（X710 / XL710 / XXV710）](#i40ex710--xl710--xxv710)
    - [核心网络栈](#核心网络栈)

---

## 0. 整体鸟瞰

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  用户态进程                                                                  │
│  ┌─────────────┐                                                            │
│  │ recv(fd,..) │──────────────────────────────────────────────────────┐     │
│  └─────────────┘                                                      │     │
└───────────────────────────────────────────────────────────────────────┼─────┘
        ▲                                                               │
        │  5. 拷贝到用户空间                                              │
        │     copy_skb_to_iter() / tcp_recvmsg()                        │
        │                                                               │
┌───────┼───────────────────────────────────────────────────────────────┼─────┐
│ 内核态 │                                                               │     │
│       │    4. 传输层：TCP 处理                                         │     │
│       │       tcp_v4_rcv() → tcp_v4_do_rcv() → tcp_rcv_established()   │     │
│       │                                                               │     │
│       │    3. 网络层：IP 处理 / 路由                                    │     │
│       │       ip_rcv() → ip_rcv_finish() → dst_input()                 │     │
│       │                                                               │     │
│       │    2. 数据链路层：软中断 (NET_RX_SOFTIRQ)                       │     │
│       │       net_rx_action() → napi_poll() → ixgbe_poll()             │     │
│       │                                                               │     │
│       │    1. 硬中断 + NAPI 调度                                       │     │
│       │       irq_handler() → napi_schedule()                          │     │
│       │                                                               │     │
└───────┼───────────────────────────────────────────────────────────────┼─────┘
        │
        │  DMA 写入 RX Ring
        │
┌───────┴───────────────────────────────────────────────────────────────────┐
│ 网卡 (NIC)                                                                 │
│  PHY → MAC → RX FIFO → DMA 引擎 → 内存 RX Descriptor Ring                 │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 1. 物理层：网卡接收与 DMA

### 1.1 物理地点
- **网卡 PCB / PHY 芯片**：电信号/光信号进入 **SFP+/SFP28/QSFP+** 光模块或 RJ45 接口（万兆通常使用光口）。
- **网卡 MAC**：帧校验（FCS）、地址过滤、CRC 检查、VLAN 标签解析、RSS 哈希计算。
- **网卡 RX FIFO / Packet Buffer**：临时缓存完整帧，万兆网卡通常有更大的片上缓存以吸收突发流量。
- **网卡 RSS 引擎**：根据四元组（源 IP、目的 IP、源端口、目的端口）或仅 IP 地址计算哈希，决定把包放入哪个 **RX Queue**。
- **系统内存（RAM）**：为每个 RX Queue 预先分配好的 **RX Descriptor Ring**（DMA 区域），彼此独立。

### 1.2 关键数据结构

#### `struct sk_buff`（后续包装用）
```c
// include/linux/skbuff.h
struct sk_buff {
    struct sk_buff          *next;
    struct sk_buff          *prev;
    struct sock             *sk;          // 关联的 socket
    struct net_device       *dev;         // 接收网卡
    unsigned int            len;          // 数据总长度
    unsigned int            data_len;     // paged/frags 长度
    unsigned int            mac_len;      // MAC 头长度
    __u16                   protocol;     // 三层协议 ETH_P_IP/IPv6
    __u16                   transport_header; // 四层头偏移
    __u16                   network_header;   // 三层头偏移
    __u16                   mac_header;       // 二层头偏移
    unsigned char           *head, *data, *tail, *end;
    struct skb_shared_info  *cb;
    /* ... */
};
```

#### `struct napi_struct`
```c
// include/linux/netdevice.h
struct napi_struct {
    struct list_head    poll_list;    // 挂在 softnet_data->poll_list
    unsigned long       state;        // NAPI_STATE_SCHED 等
    int                 weight;       // 本次轮询预算，默认 64
    unsigned int        gro_count;
    struct net_device   *dev;
    struct list_head    dev_list;
    /* ... */
};
```

#### `struct net_device`
```c
// include/linux/netdevice.h
struct net_device {
    char                name[IFNAMSIZ];   // "eth0"
    unsigned int        flags;
    unsigned int        mtu;
    unsigned short      type;             // ARPHRD_ETHER
    unsigned int        num_rx_queues;    // 网卡 RX 队列数
    unsigned int        num_tx_queues;    // 网卡 TX 队列数
    const struct net_device_ops *netdev_ops;
    const struct ethtool_ops    *ethtool_ops;
    struct napi_struct  *napi_list;
    /* ... */
};
```

#### `struct ixgbe_q_vector`（每队列一个 NAPI 上下文）
```c
// drivers/net/ethernet/intel/ixgbe/ixgbe.h
struct ixgbe_q_vector {
    struct ixgbe_adapter *adapter;
    u16 v_idx;                  // 队列向量索引
    struct napi_struct napi;    // 每个 q_vector 独立的 NAPI 结构
    struct ixgbe_ring_container rx, tx;
    struct ixgbe_ring *rx.ring;
    struct ixgbe_ring *tx.ring;
    u16 itr;                    // 中断调节（Interrupt Throttling）
    /* ... */
};
```

#### `struct ixgbe_ring`（每个 RX/TX 队列一个）
```c
// drivers/net/ethernet/intel/ixgbe/ixgbe.h
struct ixgbe_ring {
    struct ixgbe_q_vector *q_vector;    // 所属 NAPI 上下文
    void *desc;                         // DMA 描述符数组虚拟地址
    dma_addr_t dma;                     // DMA 描述符数组总线地址
    struct sk_buff **rx_buffer_info;    // 每个 descriptor 对应的 skb
    u16 count;                          // 描述符数量（如 512/1024/4096）
    u16 next_to_use;
    u16 next_to_clean;
    u8 queue_index;                     // 队列编号
    /* ... */
};
```

#### RSS 重定向表 / 哈希函数配置
```c
// drivers/net/ethernet/intel/ixgbe/ixgbe.h
struct ixgbe_adapter {
    struct net_device *netdev;
    u16 rss_queues;                     // 当前启用的 RSS 队列数
    u32 rss_key[10];                    // RSS 哈希密钥（Toeplitz）
    u16 *rss_indir_tbl;                 // 重定向表：hash -> queue_id
    /* ... */
};
```

网卡根据 RSS 哈希结果查 `rss_indir_tbl`，把包放到对应的 RX Queue，随后由绑定到该队列的 CPU 核心处理。

#### 网卡 RX Descriptor Ring（以 ixgbe 为例）
```c
// drivers/net/ethernet/intel/ixgbe/ixgbe.h
union ixgbe_adv_rx_desc {
    struct {
        __le64 pkt_addr;      // DMA 地址：指向 skb 数据页
        __le64 hdr_addr;      // 头部分裂地址
    } read;
    struct {
        __le32 status_error;  // DD(Descriptor Done), EOP(End of Packet)
        __le16 length;        // 本描述符承载长度
        __le16 vlan;
    } wb;                       // write-back：网卡回写
};
```

### 1.3 发生的事情
1. 电平信号经 PHY 解码为比特流（万兆通常是 10GBase-SR/LR/CR 等 SERDES 信号）。
2. MAC 层识别前导码、SFD，开始接收以太网帧。
3. 帧尾 FCS/CRC 校验通过；若失败则丢弃（`rx_crc_errors` 计数）。
4. **RSS 引擎计算哈希**：根据配置对 L2/L3/L4 头计算 Toeplitz 哈希（如四元组）。
5. 通过 `rss_indir_tbl` 把包映射到某个 **RX Queue `N`**。
6. 网卡 DMA 引擎把帧内容写入 **属于 RX Queue `N` 的 RX Ring 物理页**。
7. 网卡在该 RX descriptor 的 `wb.status_error` 中设置 **DD (Descriptor Done)** 位。
8. 网卡通过 **MSI-X** 向绑定到该 RX Queue 的 CPU 核心发送中断请求（每个队列可独立映射到一个 CPU）。

---

## 1.5 万兆网卡的多队列与 RSS 架构

万兆网卡与千兆网卡最核心的架构差异在于：**单条链路的速度远超单个 CPU 核处理软中断的能力**，因此必须多队列并行。

### 1.5.1 RSS（Receive Side Scaling）

RSS 是网卡硬件把入站流量分散到多个 RX Queue 的机制。

```
┌────────────────────────────────────────────────────────────┐
│                         网卡                                │
│  PHY → MAC → 解析 L2/L3/L4 → RSS 哈希 → 查重定向表 → 选择 RX Queue │
└────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   RX Queue 0            RX Queue 1            RX Queue N
   CPU 0 / NAPI 0         CPU 2 / NAPI 1         CPU 4 / NAPI N
```

**RSS 配置方式**：

```bash
# 查看 RSS 队列数
ethtool -l eth0

# 查看/设置 RSS 重定向表
ethtool -x eth0
ethtool -X eth0 equal 4

# 查看 RSS 哈希密钥和字段
ethtool -n eth0 rx-flow-hash tcp4
ethtool -N eth0 rx-flow-hash tcp4 sdfn
```

### 1.5.2 MSI-X 中断映射

万兆网卡通常为每个 RX Queue 分配独立的 MSI-X 中断向量，可绑定到不同 CPU：

```bash
# 查看中断分布
cat /proc/interrupts | grep eth0

# 设置队列 0 的中断绑定到 CPU 0
echo 1 > /proc/irq/128/smp_affinity
```

对应内核结构：

```c
// drivers/net/ethernet/intel/ixgbe/ixgbe.h
struct ixgbe_q_vector {
    u16 v_idx;
    struct napi_struct napi;
    struct ixgbe_ring *rx.ring;
    cpumask_t affinity_mask;        // 中断亲和性掩码
    /* ... */
};
```

### 1.5.3 ixgbe 与 i40e 的差异

| 特性 | ixgbe（82599/X520/X540） | i40e（X710/XL710/XXV710） |
|---|---|---|
| 典型速率 | 10 GbE | 10/25/40 GbE |
| 最大 RSS 队列 | 64（部分型号 16） | 64 / 128 |
| 描述符格式 | `ixgbe_adv_rx_desc` | `i40e_rx_desc` / `i40e_rx_ptype_desc` |
| 头部分拆 | 支持 | 更灵活的 Packet Type 解码 |
| SR-IOV VF | 支持 64 VF | 支持 128 VF |
| DCB | 支持 | 支持更完善的 QoS |
| 驱动主文件 | `ixgbe_main.c` | `i40e_main.c` |

### 1.5.4 为什么千兆网卡不需要这么复杂？

千兆网卡（e1000e）通常只有 **1 个 RX Queue + 1 个 MSI 中断**，单核即可跑满 1 Gbps。万兆网卡若沿用此设计，CPU 单核软中断会被打满，所以必须引入多队列、RSS、MSI-X 并行处理。

---

## 2. 硬中断阶段：CPU 响应与 NAPI 调度

### 2.1 物理地点
- **CPU 核心**：由网卡中断亲和性（`smp_affinity`）决定的核心。万兆网卡通常每个 RX Queue 绑定一个独立 CPU 核心，例如 Queue 0 → CPU 0，Queue 1 → CPU 2。
- **内核态中断上下文**：此时正在执行中断处理函数，**不可睡眠**。
- **每队列 NAPI 上下文**：每个 RX Queue 有独立的 `q_vector` 和 `napi_struct`，挂到对应 CPU 的 `softnet_data.poll_list`。

### 2.2 关键函数调用链

```
CPU 收到中断
    │
    ▼
irq_entries_start()          // arch/x86/entry/entry_64.S
    │
    ▼
do_IRQ(struct pt_regs *regs) // arch/x86/kernel/irq.c
    │
    ▼
handle_irq_event()           // kernel/irq/handle.c
    │
    ▼
ixgbe_msix_clean_rings()     // drivers/net/ethernet/intel/ixgbe/ixgbe_main.c
    │
    ▼
napi_schedule_irqoff(&q_vector->napi)
    │
    ▼
__napi_schedule(this_cpu_ptr(&softnet_data), napi)
    │
    ▼
list_add_tail(&napi->poll_list, &sd->poll_list);   // 加入本 CPU 的 NAPI 轮询链表
raise_softirq_irqoff(NET_RX_SOFTIRQ);               // 触发 NET_RX_SOFTIRQ
```

### 2.3 关键数据结构

#### `struct softnet_data`（每 CPU 一个）
```c
// include/linux/netdevice.h
struct softnet_data {
    struct list_head    poll_list;          // 待轮询的 napi_struct 链表
    struct sk_buff_head process_queue;      // 输入包队列（RPS 用）
    struct sk_buff      *completion_queue;  // 待释放 skb
    struct sk_buff_head input_pkt_queue;    // 非 NAPI 设备的 backlog
    unsigned int        dropped;
    struct napi_struct  backlog;
    /* ... */
};
```

### 2.4 发生的事情
1. CPU 保存当前进程上下文，切换到中断栈。
2. 执行网卡驱动注册的 **MSI-X handler**（如 `ixgbe_msix_clean_rings`）。
3. handler 通常只做两件事：
   - 关闭本网卡中断（或设置中断延迟）。
   - 调用 `napi_schedule_irqoff()` 把 `napi_struct` 挂到当前 CPU 的 `softnet_data.poll_list`，并触发软中断 `NET_RX_SOFTIRQ`。
4. 硬中断返回，CPU 回到被中断进程或进入软中断处理。

> **设计意图**：硬中断执行时间极短，把大量收包工作推迟到软中断，避免“中断风暴”。

---

## 3. 软中断阶段：NAPI 轮询与 skb 构建

### 3.1 物理地点
- **CPU 核心**：与硬中断同一个核心（即该 RX Queue 绑定的 CPU）。万兆网卡有多个 RX Queue，每个队列的软中断可在不同 CPU 上并行执行。
- **内核态软中断上下文**：可执行时间较长，但仍不可睡眠。
- **内存**：对应 RX Queue 的 RX Ring、新分配的 `skb`、页缓存。
- **NAPI 链表**：本 CPU `softnet_data.poll_list` 上可能挂有多个 `napi_struct`（来自不同网卡或不同队列）。

### 3.2 关键函数调用链

```
ksoftirqd/n 或 do_softirq() 入口
    │
    ▼
do_softirq()                 // kernel/softirq.c
    │
    ▼
__do_softirq()
    │
    ▼
net_rx_action()              // net/core/dev.c
    │
    ▼
napi_poll()                  // net/core/dev.c
    │
    ▼
ixgbe_poll()                 // drivers/net/ethernet/intel/ixgbe/ixgbe_main.c
    │
    ▼
ixgbe_clean_rx_irq()         // 遍历 RX Ring，构建 skb
    │
    ▼
napi_gro_receive()           // 进入 GRO / 协议栈
    │
    ▼
netif_receive_skb()          // net/core/dev.c
    │
    ▼
__netif_receive_skb()        // 处理 skb 并递交给上层
```

### 3.3 关键函数详解

#### `net_rx_action()`
```c
// net/core/dev.c
static __latent_entropy void net_rx_action(struct softirq_action *h)
{
    struct softnet_data *sd = this_cpu_ptr(&softnet_data);
    unsigned long time_limit = jiffies + 2;   // 时间片限制
    int budget = netdev_budget;               // 默认 300

    while (!list_empty(&sd->poll_list)) {
        struct napi_struct *n;
        int work, weight;

        n = list_first_entry(&sd->poll_list, struct napi_struct, poll_list);
        weight = n->weight;                   // 默认 64

        work = n->poll(n, weight);            // 调用驱动的 poll 函数
        budget -= work;

        if (work < weight) {
            list_del(&n->poll_list);          // 预算没用完，移除 NAPI
            n->state &= ~NAPI_STATE_SCHED;
        } else {
            if (budget <= 0 || time_after(jiffies, time_limit))
                break;                        // 全局预算/时间耗尽，下次软中断继续
        }
    }
}
```

#### `ixgbe_clean_rx_irq()` 典型流程
```c
// drivers/net/ethernet/intel/ixgbe/ixgbe_main.c
static int ixgbe_clean_rx_irq(struct ixgbe_q_vector *q_vector,
                              struct ixgbe_ring *rx_ring,
                              const int budget)
{
    unsigned int total_rx_bytes = 0, total_rx_packets = 0;

    while (likely(total_rx_packets < budget)) {
        union ixgbe_adv_rx_desc *rx_desc = IXGBE_RX_DESC(rx_ring, rx_ring->next_to_clean);

        if (!ixgbe_test_staterr(rx_desc, IXGBE_RXD_STAT_DD))
            break;                          // 没有新的描述符

        /* 从 RX Ring 取出一个 skb */
        skb = rx_ring->skb_buff[rx_ring->next_to_clean];

        /* 剥离 DMA 映射，设置 skb 长度、校验和状态 */
        dma_unmap_page(...);
        skb_put(skb, le16_to_cpu(rx_desc->wb.length));

        /* 设置协议相关字段 */
        skb->protocol = eth_type_trans(skb, netdev);

        /* 进入 GRO / 协议栈 */
        napi_gro_receive(&q_vector->napi, skb);

        total_rx_packets++;
    }

    return total_rx_packets;
}
```

### 3.4 发生的事情
1. `ksoftirqd` 内核线程或中断返回前的 `do_softirq()` 执行 `net_rx_action()`。
2. 从当前 CPU 的 `softnet_data.poll_list` 取出 `napi_struct`，调用驱动的 `poll()`。
3. 驱动遍历该 `q_vector` 对应的 RX Ring：
   - 检查 descriptor 的 DD 位。
   - 解 DMA 映射，把物理页关联到 `skb`。
   - `skb_put()` 调整 `skb->tail/len`。
   - `eth_type_trans()` 解析二层头，设置 `skb->protocol`。
4. 调用 `napi_gro_receive()` 进入 **GRO (Generic Receive Offload)** 或直接 `netif_receive_skb()`。
5. 如果本次处理的包数达到 `weight`（默认 64）或全局 `netdev_budget`（默认 300）耗尽，则保留在 poll_list，等待下一次软中断继续。
6. 万兆网卡还会在中断返回前根据流量动态调节 **ITR（Interrupt Throttling Rate）**，在高吞吐时减少中断次数，降低 CPU 开销。

---

## 4. 数据链路层与协议栈分发

### 4.1 物理地点
- **CPU 核心**：仍在接收软中断的 CPU（除非 RPS 把包转发到其他 CPU）。
- **内存**：`skb` 数据已经在内核空间。

### 4.2 关键函数调用链

```
netif_receive_skb(skb)
    │
    ▼
__netif_receive_skb(skb)
    │
    ▼
__netif_receive_skb_core(skb)
    │
    ├──> skb_vlan_untag()           // 剥离 VLAN tag
    │
    ├──> tap/snoop devices (tcpdump 抓包点)
    │
    └──> deliver_skb(skb, pt_prev, orig_dev)
            │
            ▼
            packet_type->func(skb, dev, pt, orig_dev)
            │
            ▼
            ip_rcv()                // 如果是 ETH_P_IP
```

### 4.3 关键数据结构

#### `struct packet_type`
```c
// include/linux/netdevice.h
struct packet_type {
    __be16              type;       // ETH_P_IP / ETH_P_IPV6 / ETH_P_ARP
    struct net_device   *dev;       // NULL 表示所有设备
    int                 (*func)(struct sk_buff *,
                                struct net_device *,
                                struct packet_type *,
                                struct net_device *);
    struct list_head    list;
    /* ... */
};
```

#### `eth_type_trans()` 设置 `skb->protocol`
```c
// net/ethernet/eth.c
__be16 eth_type_trans(struct sk_buff *skb, struct net_device *dev)
{
    struct ethhdr *eth = eth_hdr(skb);     // 指向 MAC 头

    if (is_multicast_ether_addr(eth->h_dest)) {
        if (is_broadcast_ether_addr(eth->h_dest))
            skb->pkt_type = PACKET_BROADCAST;
        else
            skb->pkt_type = PACKET_MULTICAST;
    } else if (unlikely(!ether_addr_equal_64bits(eth->h_dest, dev->dev_addr)))
        skb->pkt_type = PACKET_OTHERHOST;

    skb->mac_header = skb->data - skb->head;

    if (ntohs(eth->h_proto) >= ETH_P_802_3_MIN)
        return eth->h_proto;               // 0x0800 = IP, 0x86DD = IPv6

    /* ... LLC/SNAP 处理 ... */
}
```

### 4.4 发生的事情
1. `__netif_receive_skb_core()` 遍历 `ptype_all` 和 `ptype_base` 链表（按 `protocol` 哈希）。
2. 匹配到 `ETH_P_IP`，调用 `ip_rcv()`。
3. 同时 `ptype_all` 上的抓包程序（如 `tcpdump` 的 `AF_PACKET`）也会收到副本。

---

## 5. 网络层：IP 处理与路由

### 5.1 物理地点
- **CPU 核心**：仍在软中断上下文（或 RPS 后的目标核心）。
- **内存**：skb 数据区。

### 5.2 关键函数调用链

```
ip_rcv(skb, skb->dev, pt, orig_dev)
    │
    ▼
NF_INET_PRE_ROUTING 钩子点   // netfilter: iptables PREROUTING
    │
    ▼
ip_rcv_finish(skb)
    │
    ▼
dst_input(skb)              // 调用 skb->_skb_refdst->input()
    │
    ▼
ip_local_deliver(skb)       // 目的地址是本机
    │
    ▼
NF_INET_LOCAL_IN 钩子点      // iptables INPUT 链
    │
    ▼
ip_local_deliver_finish(skb)
    │
    ▼
inet_protos[protocol]->handler(skb)
    │
    ▼
    tcp_v4_rcv(skb)   或   udp_rcv(skb)
```

### 5.3 关键函数详解

#### `ip_rcv()`
```c
// net/ipv4/ip_input.c
int ip_rcv(struct sk_buff *skb, struct net_device *dev,
           struct packet_type *pt, struct net_device *orig_dev)
{
    const struct iphdr *iph;
    u32 len;

    /* 基本校验：版本、头部长度、总长度、校验和 */
    iph = ip_hdr(skb);
    if (iph->ihl < 5 || iph->version != 4)
        goto drop;

    len = ntohs(iph->tot_len);
    if (skb->len < len)
        goto drop;

    if (ip_fast_csum((u8 *)iph, iph->ihl))
        goto drop;

    return NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING,
                   net, NULL, skb, dev, NULL,
                   ip_rcv_finish);
drop:
    kfree_skb(skb);
    return NET_RX_DROP;
}
```

#### `ip_rcv_finish()`
```c
static int ip_rcv_finish(struct net *net, struct sock *sk, struct sk_buff *skb)
{
    const struct iphdr *iph = ip_hdr(skb);
    struct rtable *rt;

    /* 设置路由缓存 dst_entry */
    rt = skb_rtable(skb);
    if (!rt) {
        rt = ip_route_input_noref(skb, iph->daddr, iph->saddr,
                                  iph->tos, skb->dev);
        if (IS_ERR(rt)) {
            kfree_skb(skb);
            return NET_RX_DROP;
        }
        skb_dst_set_noref(skb, &rt->dst);
    }

    /* TTL 处理、选项处理 */
    /* ... */

    return dst_input(skb);
}
```

#### `ip_local_deliver()`
```c
// net/ipv4/ip_input.c
int ip_local_deliver(struct sk_buff *skb)
{
    struct net *net = dev_net(skb->dev);

    if (ip_is_fragment(ip_hdr(skb))) {
        if (ip_defrag(net, skb, IP_DEFRAG_LOCAL_DELIVER))
            return 0;          // 分片重组
    }

    return NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_IN,
                   net, NULL, skb, skb->dev, NULL,
                   ip_local_deliver_finish);
}
```

#### `ip_local_deliver_finish()`
```c
static int ip_local_deliver_finish(struct net *net, struct sock *sk,
                                   struct sk_buff *skb)
{
    int protocol = ip_hdr(skb)->protocol;
    const struct net_protocol *ipprot;

    ipprot = rcu_dereference(inet_protos[protocol]);
    if (ipprot) {
        int ret;
        ret = ipprot->handler(skb);      // tcp_v4_rcv / udp_rcv / icmp_rcv
        if (ret < 0)
            protocol = -ret;
        else
            return 0;
    }

    kfree_skb(skb);                      // 未知协议
    return 0;
}
```

### 5.4 关键数据结构

#### `struct iphdr`
```c
// include/uapi/linux/ip.h
struct iphdr {
#if defined(__LITTLE_ENDIAN_BITFIELD)
    __u8    ihl:4, version:4;
#elif defined (__BIG_ENDIAN_BITFIELD)
    __u8    version:4, ihl:4;
#endif
    __u8    tos;
    __be16  tot_len;
    __be16  id;
    __be16  frag_off;
    __u8    ttl;
    __u8    protocol;     // IPPROTO_TCP = 6, IPPROTO_UDP = 17
    __sum16 check;
    __be32  saddr;
    __be32  daddr;
};
```

#### `struct rtable` / `struct dst_entry`
```c
// include/net/route.h
struct rtable {
    struct dst_entry    dst;
    int                 rt_iif;
    __be32              rt_gateway;
    u32                 rt_pmtu;
    /* ... */
};
```

### 5.5 发生的事情
1. `ip_rcv()` 做 IP 头校验、长度检查。
2. 经过 `NF_INET_PRE_ROUTING` Netfilter 钩子（可被 iptables 拦截/NAT）。
3. `ip_rcv_finish()` 查找路由 `rtable`，决定包是 **本机接收**、**转发** 还是 **丢弃**。
4. 若是本机，调用 `ip_local_deliver()`。
5. 经过 `NF_INET_LOCAL_IN` 钩子（iptables INPUT 链）。
6. 根据 `iph->protocol` 查 `inet_protos[]`，调用 `tcp_v4_rcv()` 或 `udp_rcv()`。

---

## 6. 传输层：TCP 接收处理

### 6.1 物理地点
- **CPU 核心**：软中断上下文（或 RPS 后的目标核心）。
- **内存**：`skb` 数据、TCP 控制块 `tcp_sock`、socket 接收队列 `sk_receive_queue`。

### 6.2 关键函数调用链

```
tcp_v4_rcv(skb)
    │
    ▼
tcp_v4_do_rcv(sk, skb)
    │
    ├──> tcp_rcv_state_process(sk, skb)     // 非 ESTABLISHED 状态
    │
    └──> tcp_rcv_established(sk, skb, tcp_hdr(skb), skb->len)  // 已连接
            │
            ├──> tcp_queue_rcv(sk, skb, hdrlen, &fragstolen)  // 入接收队列
            │
            ├──> tcp_data_ready(sk)         // 唤醒等待进程
            │       └──> sk->sk_data_ready(sk)  // 默认 sock_def_readable()
            │
            └──> tcp_ack(sk, skb, FLAG_SLOWPATH) // ACK 处理、窗口更新
```

### 6.3 关键函数详解

#### `tcp_v4_rcv()`
```c
// net/ipv4/tcp_ipv4.c
int tcp_v4_rcv(struct sk_buff *skb)
{
    const struct iphdr *iph;
    const struct tcphdr *th;
    struct sock *sk;
    int ret;

    if (skb->pkt_type == PACKET_OTHERHOST)
        goto drop;

    TCP_SKB_CB(skb)->seq = TCP_SKB_CB(skb)->end_seq = ntohl(th->seq);
    TCP_SKB_CB(skb)->ack_seq = ntohl(th->ack_seq);
    TCP_SKB_CB(skb)->tcp_flags = tcp_flag_byte(th);
    TCP_SKB_CB(skb)->sacked  = 0;

    /* 根据四元组查找 socket */
    sk = __inet_lookup_skb(&tcp_hashinfo, skb, __tcp_hdrlen(th),
                           iph->saddr, th->source,
                           iph->daddr, th->dest, sdif);
    if (!sk)
        goto no_tcp_socket;

    process_backlog = false;
    bh_lock_sock_nested(sk);
    ret = 0;
    if (!sock_owned_by_user(sk)) {       // 用户态没有持有锁
        if (!tcp_prequeue(sk, skb))
            ret = tcp_v4_do_rcv(sk, skb);
    } else if (tcp_add_backlog(sk, skb)) {
        goto discard_and_relse;
    }
    bh_unlock_sock(sk);
    sock_put(sk);
    return ret;

    /* ... */
}
```

#### `tcp_rcv_established()`
```c
// net/ipv4/tcp_input.c
int tcp_rcv_established(struct sock *sk, struct sk_buff *skb,
                        const struct tcphdr *th, unsigned int len)
{
    struct tcp_sock *tp = tcp_sk(sk);

    /* Fast path: 预测下一个期望的数据包 */
    if ((tcp_flag_word(th) & TCP_HP_BITS) == tp->pred_flags &&
        TCP_SKB_CB(skb)->seq == tp->rcv_nxt &&
        !after(TCP_SKB_CB(skb)->ack_seq, tp->snd_nxt)) {

        /* 直接拷贝到用户空间或 socket 缓冲，避免入队 */
        if (tcp_header_len_th(th) == sizeof(struct tcphdr) &&
            tp->rcv_nxt == tp->copied_seq &&
            !READ_ONCE(sk->sk_receive_queue.lockless)) {
            /* 可能走 tcp_copy_to_iovec() 直接到用户缓存 */
        }

        tcp_rcv_rtt_measure_ts(sk, skb);

        __skb_pull(skb, tcp_header_len_th(th));
        eaten = tcp_queue_rcv(sk, skb, &len, &fragstolen);
        tcp_data_queue(sk, skb);
        tcp_data_ready(sk);
        return 0;
    }

    /* Slow path：处理乱序、SACK、窗口异常等 */
    /* ... */
}
```

#### `tcp_queue_rcv()` / `tcp_data_queue()`
```c
// net/ipv4/tcp_input.c
static void tcp_data_queue(struct sock *sk, struct sk_buff *skb)
{
    struct tcp_sock *tp = tcp_sk(sk);
    int eaten;

    if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt) {
        /* 顺序包：直接追加到接收队列 */
        if (tcp_queue_rcv(sk, skb, tcp_header_len(skb), &eaten)) {
            tp->rcv_nxt += tcp_skb_len(skb);
            tcp_rcv_space_adjust(sk);
        }
    } else {
        /* 乱序包：放入 out_of_order_queue */
        tcp_data_queue_ofo(sk, skb);
    }

    tcp_fast_path_check(sk);
}
```

#### `tcp_data_ready()` / `sock_def_readable()`
```c
// net/core/sock.c
void sock_def_readable(struct sock *sk)
{
    struct socket_wq *wq;

    rcu_read_lock();
    wq = rcu_dereference(sk->sk_wq);
    if (skwq_has_sleeper(wq))
        wake_up_interruptible_sync_poll(&wq->wait, EPOLLIN | EPOLLPRI |
                                        EPOLLRDNORM | EPOLLRDBAND);
    sk_wake_async(sk, SOCK_WAKE_WAITD, POLL_IN);
    rcu_read_unlock();
}
```

### 6.4 关键数据结构

#### `struct tcphdr`
```c
// include/uapi/linux/tcp.h
struct tcphdr {
    __be16  source;
    __be16  dest;
    __be32  seq;
    __be32  ack_seq;
#if defined(__LITTLE_ENDIAN_BITFIELD)
    __u16   res1:4, doff:4, fin:1, syn:1, rst:1, psh:1, ack:1, urg:1, ece:1, cwr:1;
#elif defined(__BIG_ENDIAN_BITFIELD)
    __u16   doff:4, res1:4, cwr:1, ece:1, urg:1, ack:1, psh:1, rst:1, syn:1, fin:1;
#endif
    __be16  window;
    __sum16 check;
    __be16  urg_ptr;
};
```

#### `struct tcp_sock`（继承自 `inet_connection_sock` → `inet_sock` → `sock`）
```c
// include/linux/tcp.h
struct tcp_sock {
    struct inet_connection_sock inet_conn;

    __u32   pred_flags;         // 快速路径预测标志
    __u32   rcv_nxt;            // 下一个期望接收的序号
    __u32   copied_seq;         // 已拷贝到用户空间的序号
    __u32   write_seq;          // 下一个要发送的序号
    __u32   snd_nxt;            // 已发送未确认的序号
    __u32   snd_una;            // 已发送且未确认的最小序号

    struct sk_buff_head out_of_order_queue;  // 乱序队列
    u32     rcv_wnd;            // 接收窗口
    u32     snd_wnd;            // 发送窗口
    u32     srtt_us;            // 平滑 RTT
    /* ... */
};
```

#### `struct sock`（通用 socket 内核表示）
```c
// include/net/sock.h
struct sock {
    struct socket           *sk_socket;     // 指向 struct socket
    struct sock_common      __sk_common;
    struct sk_buff_head     sk_receive_queue;   // 接收数据包队列
    struct sk_buff_head     sk_write_queue;     // 发送数据包队列
    int                     sk_rcvbuf;          // 接收缓冲区大小
    int                     sk_sndbuf;          // 发送缓冲区大小
    unsigned long           sk_flags;
    void                    (*sk_data_ready)(struct sock *sk);
    void                    (*sk_write_space)(struct sock *sk);
    /* ... */
};
```

#### `struct socket`
```c
// include/linux/net.h
struct socket {
    socket_state        state;
    short               type;           // SOCK_STREAM / SOCK_DGRAM
    unsigned long       flags;
    struct file         *file;
    struct sock         *sk;
    const struct proto_ops  *ops;       // inet_stream_ops / inet_dgram_ops
};
```

---

### 6.4.1 重点标注：`listen_sock->sk_lock` 锁

`listen_sock->sk_lock` 是 **监听 socket（listening socket）** 的核心互斥锁，用于协调 **软中断上下文** 与 **用户态进程上下文** 对 `struct sock` 的并发访问。

#### 数据结构：`struct sock_lock`

```c
// include/net/sock.h
struct sock {
    /* ... */
    socket_lock_t       sk_lock;
    struct sk_buff_head sk_backlog;     // 锁被占用时暂存skb的队列
#define sk_rcvbuf       sk_backlog.rmem_alloc
    int                 sk_backlog.len; // 当前backlog队列长度
    unsigned int        sk_backlog.cap; // backlog容量上限
    /* ... */
};

// include/linux/spinlock_types.h
typedef struct {
    spinlock_t  slock;
    int         owned;
    wait_queue_head_t wq;
} socket_lock_t;
```

| 字段 | 含义 |
|---|---|
| `slock` | 底层自旋锁，保护 `owned` 标志和等待队列。 |
| `owned` | 标识当前哪个上下文持有该锁：用户进程 PID（>0）或 0（软中断持有）。 |
| `wq` | 等待队列，软中断发现锁被用户进程占用时在此睡眠等待。 |
| `sk_backlog` | 当软中断无法立即获得锁时，skb 临时挂到这里，等释放锁时再处理。 |

#### 两把锁 API 的语义

| API | 调用上下文 | 行为 |
|---|---|---|
| `lock_sock(sk)` | 进程上下文 | 获取 `sk_lock`，可睡眠；成功后将 `owned` 设为当前 PID。 |
| `release_sock(sk)` | 进程上下文 | 释放 `sk_lock`，并处理 `sk_backlog` 中积压的 skb。 |
| `bh_lock_sock_nested(sk)` | 软中断上下文 | 关 BH 后尝试获取自旋锁部分，**不可睡眠**。 |
| `bh_unlock_sock(sk)` | 软中断上下文 | 释放自旋锁。 |
| `sock_owned_by_user(sk)` | 任意 | 判断 `owned != 0`，即用户进程是否正持有锁。 |

#### Listen socket 上的典型代码路径

**路径 A：用户进程调用 `listen()` / `accept()`**

```c
// net/ipv4/af_inet.c → inet_listen()
int inet_listen(struct socket *sock, int backlog)
{
    struct sock *sk = sock->sk;

    lock_sock(sk);                      // 获取 listen_sock->sk_lock

    /* 设置 sk->sk_max_ack_backlog、sk_state = TCP_LISTEN 等 */
    err = inet_csk_listen_start(sk, backlog);

    release_sock(sk);                   // 释放锁，并处理 backlog
    return err;
}
```

**路径 B：用户进程调用 `accept()`**

```c
// net/ipv4/inet_connection_sock.c → inet_csk_accept()
struct sock *inet_csk_accept(struct sock *sk, int flags, int *err, bool kern)
{
    struct request_sock_queue *queue = &inet_csk(sk)->icsk_accept_queue;

    lock_sock(sk);                      // 获取 listen_sock->sk_lock

    if (reqsk_queue_empty(queue)) {     // 没有已完成三次握手的 socket
        error = inet_csk_wait_for_connect(sk, timeo);   // 睡眠等待
        if (error)
            goto out_err;
    }

    newsk = reqsk_queue_get_child(queue, sk);   // 取出 ESTABLISHED 的 child sock

out:
    release_sock(sk);                   // 释放锁
    return newsk;
}
```

**路径 C：软中断收到 SYN 包**

```c
// net/ipv4/tcp_ipv4.c → tcp_v4_rcv()
int tcp_v4_rcv(struct sk_buff *skb)
{
    struct sock *sk;
    /* 根据四元组查找 listening socket */
    sk = __inet_lookup_skb(&tcp_hashinfo, skb, ...);

    bh_lock_sock_nested(sk);            // 软中断尝试获取 sk_lock

    if (sock_owned_by_user(sk)) {       // 用户进程正在 accept/close？
        if (tcp_add_backlog(sk, skb))   // 加入 sk_backlog，稍后处理
            goto discard_and_relse;
    } else {
        ret = tcp_v4_do_rcv(sk, skb);   // 直接处理 SYN
    }

    bh_unlock_sock(sk);
    return ret;
}
```

对于 **LISTEN socket**，`tcp_v4_do_rcv()` 会进入 `tcp_rcv_state_process()` → `tcp_v4_conn_request()`，创建 `request_sock` 并发送 `SYN+ACK`。

#### `sk_backlog` 积压队列机制

这是 `sk_lock` 设计中非常关键的一部分：

```c
// net/ipv4/tcp.c
bool tcp_add_backlog(struct sock *sk, struct sk_buff *skb)
{
    u32 limit = sk->sk_rcvbuf + sk->sk_sndbuf;

    if (sk->sk_backlog.len >= limit)    // 容量检查
        return true;                    // 丢弃

    __sk_add_backlog(sk, skb);          // 挂到 sk_backlog 队列尾部
    sk->sk_backlog.len += skb->truesize;
    return false;
}
```

当用户进程释放锁时：

```c
// net/core/sock.c
void release_sock(struct sock *sk)
{
    spin_lock_bh(&sk->sk_lock.slock);

    if (sk->sk_backlog.tail) {
        /* 把 sk_backlog 中的 skb 倒到临时队列并清空 backlog */
        skb = sk->sk_backlog.head;
        sk->sk_backlog.head = sk->sk_backlog.tail = NULL;
        sk->sk_backlog.len = 0;

        spin_unlock_bh(&sk->sk_lock.slock);

        /* 在进程上下文中处理这些 skb */
        do {
            struct sk_buff *next = skb->next;
            skb->next = NULL;
            sk_backlog_rcv(sk, skb);    // 对 TCP 即 tcp_v4_do_rcv()
            skb = next;
        } while (skb != NULL);
    } else {
        spin_unlock_bh(&sk->sk_lock.slock);
    }

    sk->sk_lock.owned = 0;
    wake_up(&sk->sk_lock.wq);           // 唤醒等待的软中断
}
```

#### `sk_lock` 保护的数据

对 listen socket 而言，`sk_lock` 主要保护：

1. **连接请求队列**：
   - `inet_connection_sock->icsk_accept_queue`（包含 `request_sock` 链表和已完成三次握手的 child socket 队列）。
2. **Socket 状态**：
   - `sk->sk_state`（TCP_CLOSE / TCP_LISTEN / TCP_SYN_RECV 等）。
3. **Backlog 队列**：
   - `sk->sk_backlog` 本身。
4. **接收/发送缓冲区参数**：
   - `sk_rcvbuf`、`sk_sndbuf` 等。

#### 与 `tcp_hashinfo` 锁的关系

| 锁 | 保护范围 | 持有时间 |
|---|---|---|
| `tcp_hashinfo.ehash_lock` / `lhash_lock` | 全局 TCP socket 哈希表（established / listening） | 查找 socket 时短暂持有 |
| `listen_sock->sk_lock` | 单个 listening socket 的内部状态 | 处理 SYN、accept、listen 等期间 |

**典型协作流程**：

```
软中断收到 SYN
    │
    ▼
读锁 tcp_hashinfo.lhash_lock   ← 保护 listening hash 表
    │
    ▼
找到 listen_sock
    │
    ▼
bh_lock_sock_nested(listen_sock)   ← 获取 sk_lock
    │
    ▼
处理 SYN / 或加入 sk_backlog
    │
    ▼
bh_unlock_sock(listen_sock)
    │
    ▼
解锁 tcp_hashinfo.lhash_lock
```

#### 为什么 Listen socket 特别需要这把锁？

1. **高并发 SYN 洪水**：大量 SYN 包由不同 CPU 的软中断处理，必须通过 `sk_lock` 串行化对 `icsk_accept_queue` 的修改。
2. **accept() 与软中断并发**：用户进程 `accept()` 会读取 `icsk_accept_queue`，软中断会写入，必须互斥。
3. **listen() 状态转换**：设置 `TCP_LISTEN` 状态、初始化请求队列时需要原子性。
4. **Backlog 兜底**：即使软中断和用户进程冲突，也能通过 `sk_backlog` 避免丢包（除非 backlog 满）。

#### 常见误区

- **`sk_lock` 不是保护 `sk_receive_queue` 的唯一锁**：`sk_receive_queue` 本身有自旋锁（`sk_receive_queue.lock`），但 `sk_lock` 保证更高层的状态一致性。
- **`listen_sock->sk_lock` 与 `child_sock->sk_lock` 是独立的**：三次握手完成后创建的 `child sock` 有自己的 `sk_lock`，accept() 返回的是 child sock，不再受 listen sock 锁保护。
- **软中断不能睡眠**：所以用 `bh_lock_sock_nested()` + `sk_backlog` 机制，而不是 `lock_sock()`。

---

### 6.5 发生的事情
1. `tcp_v4_rcv()` 根据 **源 IP、目的 IP、源端口、目的端口** 四元组在 `tcp_hashinfo` 中查找 `struct sock`。
2. 找到 listen socket 后，通过 `bh_lock_sock_nested()` 尝试获取 `sk_lock`；若用户进程正持有锁，skb 进入 `tcp_add_backlog()` 暂存；否则直接处理。
3. `tcp_v4_do_rcv()` 对 listen socket 进入 `tcp_rcv_state_process()`，处理 SYN 并创建 `request_sock`。
4. `tcp_rcv_established()` 对已连接 socket 走 **Fast Path** 或 **Slow Path**。
5. 顺序数据调用 `tcp_queue_rcv()` 进入 `sk->sk_receive_queue`。
6. `tcp_data_ready()` 唤醒阻塞在 `recv()` / `accept()` 上的进程。
7. ACK 处理更新窗口、发送确认等。

---

## 6.6 TCP 三次握手：SYN / ACK 状态机与半连接/全连接队列

### 6.6.1 状态机总览

```
客户端                          服务端（listen socket）
  │                                    │
  │ ----------- SYN ------------>      │  收到 SYN
  │                                    │  状态：LISTEN → 创建 request_sock 状态 TCP_SYN_RECV
  │                                    │  放入半连接队列（syn queue）
  │ <--------- SYN+ACK ---------       │  发送 SYN+ACK
  │                                    │
  │ ----------- ACK ------------>      │  收到 ACK（第三次握手）
  │                                    │  状态：TCP_SYN_RECV → TCP_ESTABLISHED
  │                                    │  创建 child sock，放入全连接队列（accept queue）
  │                                    │  唤醒阻塞在 accept() 的进程
  │ <==== 应用层数据交互 =====>        │  用户进程 accept() 取出 child sock
```

### 6.6.2 关键数据结构

#### `struct request_sock`（半连接队列元素）

```c
// include/net/request_sock.h
struct request_sock {
    struct sock_common      __req_common;
    struct request_sock     *dl_next;           // 哈希表链表指针
    u16                     mss;
    u8                      num_retrans;        // SYN+ACK 重传次数
    u8                      cookie_ts:1;
    u8                      num_timeout:7;
    u32                     ts_recent;
    struct timer_list       rto_timer;          // SYN+ACK 重传定时器
    struct request_sock_ops *rsk_ops;
    struct sock             *sk;                // 指向监听 socket
    u32                     secid;
    u32                     peer_secid;
};
```

| 字段 | 含义 |
|---|---|
| `__req_common` | 包含 `skc_state`（TCP_SYN_RECV）、四元组等通用字段。 |
| `dl_next` | 半连接哈希表（`inet_ehash`）链表指针。 |
| `num_retrans` | SYN+ACK 已重传次数，达到上限后删除 request_sock。 |
| `rto_timer` | 控制 SYN+ACK 超时重传。 |
| `sk` | 指向监听 socket，用于反向查找。 |

#### `struct request_sock_queue`（监听 socket 的队列管理器）

```c
// include/net/request_sock.h
struct request_sock_queue {
    spinlock_t              rskq_lock;          // 保护本结构
    u8                      rskq_defer_accept;
    u16                     rskq_handled;       // 已处理连接数
    u16                     rskq_young;
    struct request_sock     *rskq_accept_head;  // 全连接队列头
    struct request_sock     *rskq_accept_tail;  // 全连接队列尾
    struct listen_sock      *listen_opt;        // 半连接队列（syn table）
};
```

| 字段 | 含义 |
|---|---|
| `rskq_lock` | 保护全连接队列的自旋锁。 |
| `rskq_accept_head/tail` | **全连接队列**（accept queue），保存已完成三次握手的 `request_sock`。 |
| `listen_opt` | **半连接队列**（syn queue / listen table），指向 `struct listen_sock`。 |

#### `struct listen_sock`（半连接队列实体）

```c
// include/net/inet_connection_sock.h
struct listen_sock {
    u8                      max_qlen_log;       // 半连接队列最大长度 log2
    u8                      sk_ackq_len;        // 全连接队列当前长度（旧字段，现已不直接用）
    int                     qlen;               // 半连接队列当前长度
    int                     qlen_young;         // 最近加入的半连接数
    int                     laddr_count;        // 监听地址数
    struct hlist_head       addr_table[0];      // 半连接哈希表，按四元组哈希
};
```

| 字段 | 含义 |
|---|---|
| `qlen` | 当前半连接队列长度。 |
| `qlen_young` | 新加入（未重传过）的半连接数，用于 SYN Cookies 判断。 |
| `addr_table[]` | 半连接哈希桶数组，挂 `request_sock->dl_next` 链表。 |

#### `struct inet_connection_sock`

```c
// include/net/inet_connection_sock.h
struct inet_connection_sock {
    struct inet_sock        icsk_inet;
    struct request_sock_queue icsk_accept_queue;    // 监听队列管理器
    struct inet_bind_bucket *icsk_bind_hash;
    unsigned long           icsk_timeout;
    struct timer_list       icsk_retransmit_timer;
    struct timer_list       icsk_delack_timer;
    __u32                   icsk_rto;
    __u32                   icsk_pmtu_cookie;
    const struct tcp_congestion_ops *icsk_ca_ops;
    /* ... */
};
```

### 6.6.3 关键函数调用链（三次握手完整路径）

#### 第一次握手：服务端收到 SYN

```
tcp_v4_rcv(skb)
    │
    ▼
__inet_lookup_skb(&tcp_hashinfo, skb, ...)   // 在 listening hash 中找到 listen_sock
    │
    ▼
bh_lock_sock_nested(listen_sk)
    │
    ▼
tcp_v4_do_rcv(listen_sk, skb)
    │
    ▼
tcp_rcv_state_process(listen_sk, skb)
    │
    ▼
tcp_v4_conn_request(listen_sk, skb)          // 【关键】处理 SYN
    │
    ├──> inet_reqsk_alloc(&tcp_request_sock_ops)   // 分配 request_sock
    │
    ├──> tcp_parse_options(skb, &req->mss, ...)    // 解析 TCP 选项（MSS、窗口缩放、SACK、TS）
    │
    ├──> tcp_openreq_init(req, skb, sk)            // 初始化 request_sock
    │
    ├──> tcp_v4_init_req(req, skb, sk)             // 设置 IPv4 相关字段
    │
    ├──> inet_csk_reqsk_queue_hash_add(sk, req, timeout)   // 【入半连接队列】
    │
    └──> tcp_v4_send_synack(sk, dst, req, ...)     // 构造并发送 SYN+ACK
```

#### 源码注解：`tcp_v4_conn_request()`

```c
// net/ipv4/tcp_ipv4.c
int tcp_v4_conn_request(struct sock *sk, struct sk_buff *skb)
{
    struct tcp_options_received tmp_opt;
    struct request_sock *req;
    struct inet_request_sock *ireq;
    bool want_cookie = false;
    struct flowi4 fl4;

    /* 检查半连接队列是否已满 */
    if (inet_csk_reqsk_queue_is_full(sk) && !isn) {
        want_cookie = tcp_syn_flood_action(sk, skb, "TCP");
        if (!want_cookie)
            goto drop;                  // 队列满且未开启 SYN Cookies，丢弃
    }

    /* 检查全连接队列是否已满 */
    if (sk_acceptq_is_full(sk) && inet_csk_reqsk_queue_young(sk) > 1) {
        NET_INC_STATS(sock_net(sk), LINUX_MIB_LISTENOVERFLOWS);
        goto drop;
    }

    /* 分配 request_sock */
    req = inet_reqsk_alloc(&tcp_request_sock_ops, sk, true);
    if (!req)
        goto drop;

    ireq = inet_rsk(req);

    /* 解析 SYN 中的 TCP 选项 */
    tcp_parse_options(skb, &tmp_opt, 0, want_cookie ? NULL : &ireq->mss);
    if (want_cookie) {
        /* SYN Cookies 路径：不保存状态，用 cookie 编码信息 */
        tcp_syn_cookie_off = get_seconds() << 6;
    }

    /* 初始化 request_sock */
    tcp_openreq_init(req, &tmp_opt, skb, sk);
    ireq->ir_mark = inet_request_mark(sk, skb);
    ireq->ir_num = ntohs(th->dest);

    /* 计算初始序列号 ISN */
    tcp_v4_init_req(req, skb, sk);

    /* 设置超时：SYN+ACK 重传定时器 */
    inet_csk_reqsk_queue_hash_add(sk, req,
            TCP_TIMEOUT_INIT << req->num_timeout);

    /* 发送 SYN+ACK */
    af_specific->send_synack(sk, dst, &fl4, req, &foc,
                             !want_cookie ? TCP_SYNACK_NORMAL :
                                            TCP_SYNACK_COOKIE);
    return 0;

drop:
    NET_INC_STATS(sock_net(sk), LINUX_MIB_LISTENDROPS);
    return 0;
}
```

**关键状态标注**：
- `req->rsk_refcnt` 初始化后，`req` 状态为 `TCP_SYN_RECV`。
- `inet_csk_reqsk_queue_hash_add()` 将 `req` 挂入 `listen_sock->addr_table[]` **半连接队列**。
- `send_synack` 对应 `tcp_v4_send_synack()`，构造 SYN+ACK 段。

#### 第二次握手：服务端发送 SYN+ACK

```c
// net/ipv4/tcp_ipv4.c
static int tcp_v4_send_synack(struct sock *sk, struct dst_entry *dst,
                              struct flowi *fl,
                              struct request_sock *req,
                              struct tcp_fastopen_cookie *foc,
                              enum tcp_synack_type synack_type)
{
    struct sk_buff *skb;
    /* 构造 SYN+ACK skb */
    skb = tcp_make_synack(sk, dst, req, foc, synack_type);
    if (skb) {
        __tcp_v4_send_check(skb, ireq->ir_loc_addr, ireq->ir_rmt_addr);
        skb->ip_summed = CHECKSUM_PARTIAL;
        ip_build_and_send_pkt(skb, sk, ireq->ir_loc_addr,
                              ireq->ir_rmt_addr,
                              ireq->opt);
    }
    return 0;
}
```

**状态标注**：
- 此时 `request_sock` 保持在 `TCP_SYN_RECV` 状态。
- 服务端启动 `req->rto_timer` 定时器，等待客户端 ACK；超时则重传 SYN+ACK。

#### 第三次握手：服务端收到 ACK

```
tcp_v4_rcv(skb)
    │
    ▼
__inet_lookup_skb(&tcp_hashinfo, skb, ...)   // 此时在 established hash 中找到 request_sock
    │
    ▼
bh_lock_sock_nested(req->sk)                 // 对 listen socket 加锁
    │
    ▼
tcp_v4_do_rcv(req->sk, skb)                  // 注意：sk 仍是 listen socket
    │
    ▼
tcp_rcv_state_process(req->sk, skb)
    │
    ▼
tcp_check_req(sk, skb, req, false)           // 【关键】校验 ACK 并创建 child sock
    │
    ├──> tcp_v4_syn_recv_sock(sk, skb, req, dst, ...)   // 创建 child sock
    │
    ├──> inet_csk_reqsk_queue_unlink(sk, req)           // 从半连接队列移除
    │
    └──> inet_csk_reqsk_queue_add(sk, req, child)       // 【入全连接队列】
```

#### 源码注解：`tcp_check_req()` / `tcp_v4_syn_recv_sock()`

```c
// net/ipv4/tcp_ipv4.c
struct sock *tcp_check_req(struct sock *sk, struct sk_buff *skb,
                           struct request_sock *req,
                           struct request_sock **prev,
                           bool fastopen)
{
    struct tcp_options_received tmp_opt;
    struct sock *child;
    const struct tcphdr *th = tcp_hdr(skb);

    /* 校验 ACK 号是否匹配我们发送的 SYN+ACK */
    if ((flg & TCP_FLAG_ACK) &&
        (TCP_SKB_CB(skb)->ack_seq !=
         tcp_rsk(req)->snt_isn + 1))
        goto embryonic_reset;

    /* 解析选项 */
    tcp_parse_options(skb, &tmp_opt, 0, NULL);

    /* 创建 child socket */
    child = inet_csk(sk)->icsk_af_ops->syn_recv_sock(sk, skb, req, NULL);
    if (child == NULL)
        goto listen_overflow;

    /* 从半连接队列移除 request_sock */
    inet_csk_reqsk_queue_unlink(sk, req, prev);

    /* 将 request_sock 挂到全连接队列 */
    inet_csk_reqsk_queue_add(sk, req, child);

    return child;

listen_overflow:
    /* 全连接队列满，可能发送 RST 或丢弃 */
    if (!sysctl_tcp_abort_on_overflow) {
        __reqsk_queue_add_token(&inet_csk(sk)->icsk_accept_queue);
        return NULL;
    }

embryonic_reset:
    /* ACK 不合法，发送 RST */
    net_dbg_ratelimited("Resetting embryonic connection\n");
    req->rsk_ops->send_reset(sk, skb);
    inet_csk_reqsk_queue_drop(sk, req, prev);
    return NULL;
}
```

**关键状态标注**：
- `tcp_v4_syn_recv_sock()` 分配新的 `struct sock *child`，状态初始化为 `TCP_SYN_RECV`，随后设置为 `TCP_ESTABLISHED`。
- `inet_csk_reqsk_queue_unlink()` 把 `req` 从 `listen_sock->addr_table[]` **半连接队列** 中移除，`listen_sock->qlen--`。
- `inet_csk_reqsk_queue_add()` 把 `req` 挂到 `request_sock_queue->rskq_accept_head` **全连接队列** 尾部。
- `req->sk = child`，建立 request_sock 与 child sock 的关联。

#### 源码注解：`inet_csk_reqsk_queue_add()`

```c
// net/ipv4/inet_connection_sock.c
static inline void inet_csk_reqsk_queue_add(struct sock *sk,
                                            struct request_sock *req,
                                            struct sock *child)
{
    struct request_sock_queue *queue = &inet_csk(sk)->icsk_accept_queue;

    req->sk = child;                    // request_sock 指向 child sock
    child->sk_wq = &req->dl_wait;       // 复用等待队列

    spin_lock(&queue->rskq_lock);
    if (queue->rskq_accept_tail == NULL)
        queue->rskq_accept_head = req;
    else
        queue->rskq_accept_tail->dl_next = req;
    queue->rskq_accept_tail = req;
    req->dl_next = NULL;
    spin_unlock(&queue->rskq_lock);

    sk_acceptq_added(sk);               // 全连接队列计数 ++

    /* 唤醒阻塞在 accept() 的进程 */
    sk->sk_data_ready(sk);
}
```

### 6.6.4 半连接队列与全连接队列在源码中的位置总结

| 队列 | 结构位置 | 入队函数 | 出队函数 | 容量参数 |
|---|---|---|---|---|
| **半连接队列（syn queue）** | `icsk_accept_queue.listen_opt->addr_table[]` | `inet_csk_reqsk_queue_hash_add()` | `inet_csk_reqsk_queue_unlink()` / `inet_csk_reqsk_queue_drop()` | `net.ipv4.tcp_max_syn_backlog` / `listen(backlog)` |
| **全连接队列（accept queue）** | `icsk_accept_queue.rskq_accept_head/tail` | `inet_csk_reqsk_queue_add()` | `reqsk_queue_get_child()`（在 `inet_csk_accept()` 中） | `sk->sk_max_ack_backlog`（由 `listen(backlog)` 设置） |

### 6.6.5 队列溢出处理

#### 半连接队列溢出（SYN Flood）

```c
// net/ipv4/tcp_ipv4.c → tcp_v4_conn_request()
if (inet_csk_reqsk_queue_is_full(sk) && !isn) {
    want_cookie = tcp_syn_flood_action(sk, skb, "TCP");
    if (!want_cookie)
        goto drop;
}
```

- 若 `tcp_max_syn_backlog` 满，内核检查是否启用 **SYN Cookies**（`net.ipv4.tcp_syncookies = 1`）。
- 启用 SYN Cookies：不分配 `request_sock`，用 cookie 编码信息，直接发送 SYN+ACK。
- 未启用：丢弃 SYN，防御 SYN Flood 攻击。

#### 全连接队列溢出

```c
// net/ipv4/tcp_ipv4.c → tcp_check_req()
listen_overflow:
    if (!sysctl_tcp_abort_on_overflow) {
        /* 默认：静默丢弃 ACK，让客户端重传 */
        return NULL;
    }
    /* tcp_abort_on_overflow=1 时发送 RST 终止连接 */
    req->rsk_ops->send_reset(sk, skb);
```

- 默认行为：不发送 RST，直接丢弃第三次握手的 ACK，客户端超时重传。
- `tcp_abort_on_overflow=1`：发送 RST 立即终止连接。

### 6.6.6 状态转换在源码中的位置

| 状态转换 | 发生位置 | 触发条件 |
|---|---|---|
| `LISTEN → TCP_SYN_RECV` | `inet_reqsk_alloc()` / `tcp_openreq_init()` | 收到 SYN，分配 `request_sock` |
| `TCP_SYN_RECV（req） → 发送 SYN+ACK` | `tcp_v4_send_synack()` | 构造并发送 SYN+ACK |
| `TCP_SYN_RECV（req） → 创建 child` | `tcp_v4_syn_recv_sock()` | 收到合法 ACK |
| `child: TCP_SYN_RECV → TCP_ESTABLISHED` | `tcp_v4_syn_recv_sock()` 内 `tcp_sk(child)->state` 设置 | child sock 初始化完成 |
| `req 入全连接队列` | `inet_csk_reqsk_queue_add()` | 三次握手完成 |
| `全连接队列 → 用户态` | `reqsk_queue_get_child()` in `inet_csk_accept()` | 用户调用 `accept()` |

### 6.6.7 关键调用链图示

```
收到 SYN
    │
    ▼
tcp_v4_rcv()
    │
    ▼
__inet_lookup_skb()  ──▶  tcp_hashinfo.listening_hash[listen_sock]
    │
    ▼
tcp_v4_do_rcv(listen_sk, skb)
    │
    ▼
tcp_rcv_state_process(listen_sk, skb)  [sk_state == TCP_LISTEN]
    │
    ▼
tcp_v4_conn_request(listen_sk, skb)
    │
    ├──▶ inet_reqsk_alloc()              创建 request_sock，状态 TCP_SYN_RECV
    │
    ├──▶ inet_csk_reqsk_queue_hash_add()  入半连接队列 listen_opt->addr_table[]
    │
    └──▶ tcp_v4_send_synack()            发送 SYN+ACK

─────────────────────────────────────────────────────────────────

收到 ACK（第三次握手）
    │
    ▼
tcp_v4_rcv()
    │
    ▼
__inet_lookup_skb()  ──▶  tcp_hashinfo.ehash[request_sock]
    │
    ▼
tcp_v4_do_rcv(listen_sk, skb)
    │
    ▼
tcp_rcv_state_process(listen_sk, skb)
    │
    ▼
tcp_check_req(listen_sk, skb, req)
    │
    ├──▶ tcp_v4_syn_recv_sock()          创建 child sock
    │
    ├──▶ inet_csk_reqsk_queue_unlink()   从半连接队列移除
    │
    └──▶ inet_csk_reqsk_queue_add()      入全连接队列 rskq_accept_head/tail
              │
              └──▶ sk->sk_data_ready()   唤醒 accept()

─────────────────────────────────────────────────────────────────

用户调用 accept()
    │
    ▼
inet_csk_accept(listen_sk)
    │
    ▼
reqsk_queue_get_child(queue)             从全连接队列取出 request_sock
    │
    └──▶ req->sk                         返回 ESTABLISHED 的 child sock
```

---

## 7. 系统调用：用户态 `recv()` 读取数据

### 7.1 物理地点
- **CPU 核心**：用户进程被调度到的任意核心（可与软中断核心不同）。
- **用户态**：进程地址空间。
- **内核态**：进入系统调用，访问 `sk_receive_queue`。
- **内存拷贝**：内核 `skb` 数据 → 用户缓冲区（`copy_to_user`）。

### 7.2 关键函数调用链

```
用户态：recv(fd, buf, len, 0)
    │
    ▼ 系统调用入口
__x64_sys_recvfrom()         // arch/x86/entry/syscall_64.c → net/socket.c
    │
    ▼
sys_recvfrom(int fd, void __user *ubuf, size_t size,
             unsigned int flags, struct sockaddr __user *addr,
             int __user *addr_len)
    │
    ▼
sock_recvmsg(sock, msg, flags)
    │
    ▼
inet_recvmsg(sock, msg, size, flags)
    │
    ▼
tcp_recvmsg(sk, msg, len, nonblock, flags, addr_len)
    │
    ├──> tcp_recvmsg_locked(sk, msg, len, flags, cm, cmsg_flags)
    │       │
    │       ├──> skb_queue_walk(&sk->sk_receive_queue, skb)
    │       │       // 遍历接收队列
    │       │
    │       ├──> skb_copy_datagram_msg(skb, offset, msg, used)
    │       │       // 拷贝 skb 数据到用户 iovec
    │       │
    │       └──> tcp_rcv_space_adjust(sk)   // 更新窗口/接收缓存
    │
    └──> tcp_cleanup_rbuf(sk, copied)       // 发送 ACK / 窗口更新
```

### 7.3 关键函数详解

#### `tcp_recvmsg()`
```c
// net/ipv4/tcp.c
int tcp_recvmsg(struct sock *sk, struct msghdr *msg, size_t len,
                int nonblock, int flags, int *addr_len)
{
    struct tcp_sock *tp = tcp_sk(sk);
    int copied = 0;
    u32 peek_seq;
    long timeo;

    lock_sock(sk);                  // 获取 socket 锁
    /* ... */

    do {
        struct sk_buff *skb;
        u32 offset;

        /* 从接收队列取 skb */
        skb = skb_peek(&sk->sk_receive_queue);
        if (skb) {
            offset = tp->copied_seq - TCP_SKB_CB(skb)->seq;
            if (offset < skb->len)
                goto found_ok_skb;
        }

        /* 没有数据：阻塞或返回 -EAGAIN */
        if (copied)
            break;
        if (sk->sk_err || sk->sk_state == TCP_CLOSE)
            break;

        tcp_cleanup_rbuf(sk, copied);
        if (!timeo) {
            copied = -EAGAIN;
            break;
        }

        error = sk_wait_data(sk, &timeo, last);   // 睡眠等待 tcp_data_ready 唤醒
        if (error)
            break;
        continue;

found_ok_skb:
        /* 拷贝数据到用户空间 */
        used = skb->len - offset;
        if (len < used)
            used = len;

        if (!(flags & MSG_TRUNC)) {
            err = skb_copy_datagram_msg(skb, offset, msg, used);
            if (err) {
                /* ... */
            }
        }

        tp->copied_seq += used;
        copied += used;
        len -= used;

        if (used + offset < skb->len)
            break;                  // 当前 skb 还有剩余数据

        /* skb 已读完，释放 */
        if (!(flags & MSG_PEEK))
            skb_unlink(skb, &sk->sk_receive_queue);
        kfree_skb(skb);

    } while (len > 0);

    tcp_rcv_space_adjust(sk);
    release_sock(sk);
    return copied;
}
```

#### `skb_copy_datagram_msg()`
```c
// net/core/datagram.c
int skb_copy_datagram_msg(struct sk_buff *skb, int offset,
                          struct msghdr *msg, int len)
{
    return skb_copy_datagram_iter(skb, offset, &msg->msg_iter, len);
}

static int skb_copy_datagram_iter(const struct sk_buff *skb, int offset,
                                  struct iov_iter *to, int len)
{
    int start = skb_headlen(skb);
    int i, copy;

    /* 拷贝线性数据区 */
    if (offset < start) {
        copy = start - offset;
        if (copy > len)
            copy = len;
        if (copy_to_iter(skb->data + offset, copy, to))
            return -EFAULT;
        len -= copy;
        if (!len)
            return 0;
        offset += copy;
    }

    /* 拷贝 paged/frags 区 */
    for (i = 0; i < skb_shinfo(skb)->nr_frags; i++) {
        int end = start + skb_frag_size(&skb_shinfo(skb)->frags[i]);
        /* ... */
    }

    /* 拷贝 frag_list */
    /* ... */
}
```

### 7.4 关键数据结构

#### `struct msghdr`
```c
// include/linux/socket.h
struct msghdr {
    void            *msg_name;      // 对端地址（可选）
    int             msg_namelen;
    struct iov_iter msg_iter;       // 用户缓冲区 iovec
    void            *msg_control;   // 辅助数据（如 cmsg）
    unsigned long   msg_flags;
};
```

#### `struct iov_iter`
```c
// include/linux/uio.h
struct iov_iter {
    int             type;
    size_t          iov_offset;
    size_t          count;
    union {
        const struct iovec *iov;
        const struct bio_vec *bvec;
        struct pipe_inode_info *pipe;
    };
    unsigned long   nr_segs;
};
```

### 7.5 发生的事情
1. 用户进程调用 `recv()`，触发系统调用，进入内核态。
2. `tcp_recvmsg()` 获取 `sk->sk_lock.slock`。
3. 检查 `sk_receive_queue`：
   - 有数据：从 skb 拷贝到用户缓冲区，更新 `tp->copied_seq`。
   - 无数据且非阻塞：返回 `-EAGAIN`。
   - 无数据且阻塞：调用 `sk_wait_data()` 睡眠，等待 `tcp_data_ready()` 唤醒。
4. 拷贝完成后，`tcp_cleanup_rbuf()` 可能触发 ACK / 窗口更新发送。
5. 释放 socket 锁，返回用户态，用户缓冲区中已有数据。

---

## 8. 物理地点总览

| 阶段 | 物理地点 | 运行上下文 | 关键函数 |
|------|---------|-----------|---------|
| 信号进入 | 网线/SFP+ → 网卡 PHY | 硬件 | — |
| MAC/帧校验 + RSS 哈希 | 网卡 MAC / RSS 引擎 | 硬件 | — |
| 选择 RX Queue | 网卡重定向表 `rss_indir_tbl` | 硬件 | — |
| DMA 写内存 | 网卡 DMA 引擎 → RAM (RX Queue N 的 Ring) | 硬件 DMA | — |
| 中断通知 | NIC → CPU 引脚 → LAPIC（MSI-X 向量 N） | 硬件中断 | `ixgbe_msix_clean_rings` |
| NAPI 调度 | CPU 核心 M（Queue N 绑定的 CPU） | 硬中断上下文 | `napi_schedule_irqoff` |
| 软中断轮询 | 同核心 `ksoftirqd` | 软中断上下文 | `net_rx_action` → `ixgbe_poll` |
| 构建 skb / 二层解析 | CPU M + RAM | 软中断 | `eth_type_trans` |
| IP 处理 / 路由 | CPU M + RAM | 软中断 | `ip_rcv` → `ip_local_deliver` |
| TCP 处理 / 入队 | CPU M + RAM | 软中断 | `tcp_v4_rcv` → `tcp_rcv_established` |
| 唤醒进程 | CPU M + RAM | 软中断 | `tcp_data_ready` → `wake_up` |
| 用户态读取 | 任意 CPU 核心（可能不是 M） | 进程上下文 | `tcp_recvmsg` → `copy_to_iter` |
| 数据到达应用 | 用户进程地址空间 | 用户态 | `recv()` 返回 |

> 注：多个 RX Queue 可在不同 CPU 核心上并行执行从“中断通知”到“TCP 入队”的全过程，这是万兆网卡与千兆网卡最大的架构区别。

---

## 9. 关键优化点

### 9.1 万兆网卡必备优化

1. **多队列 + RSS**：万兆网卡必须启用多个 RX Queue，把流量分散到多个 CPU 核心，否则单核软中断会被 10 Gbps 流量打满。
2. **MSI-X 中断亲和性**：每个 RX Queue 的 MSI-X 中断绑定到独立 CPU，避免 IRQ 集中在单个核心。
3. **NAPI（New API）**：把中断驱动改为轮询驱动，避免每个包都触发硬中断。
4. **ITR（Interrupt Throttling）**：动态调节中断频率，高吞吐时降低中断次数。
5. **GRO（Generic Receive Offload）**：在软中断中把多个小包合并，减少协议栈遍历次数。
6. **RPS/RFS / aRFS**：当网卡队列数少于 CPU 核心数时，通过 RPS 把软中断进一步分发；aRFS 让网卡直接把包送到运行目标 socket 的 CPU。
7. **Fast Path TCP**：在 `tcp_rcv_established` 中直接处理顺序包，避免慢路径。

### 9.2 更激进的优化路径

- **SR-IOV（Single Root I/O Virtualization）**：网卡硬件虚拟出多个 VF（Virtual Function），每个 VF 有独立的 RX/TX Queue，可直接透传给虚拟机，绕过宿主机软件交换机。
- **DPDK / AF_XDP**：绕过内核网络栈，直接从用户态轮询网卡 Ring，达到接近线速的包处理性能。
- **零拷贝 / busy polling**：如 `SO_BUSY_POLL`，让应用进程直接轮询网卡，减少软中断和上下文切换。

### 9.3 千兆 vs 万兆设计差异总结

| 维度 | 千兆网卡（e1000e） | 万兆网卡（ixgbe / i40e） |
|---|---|---|
| RX Queue | 通常 1 个 | 4~128 个 |
| 中断 | 单个 MSI/传统 IRQ | 每队列独立 MSI-X |
| CPU 需求 | 单核即可跑满 | 必须多核并行 |
| RSS | 可选/简单 | 必备 |
| 最大吞吐 | ~1 Gbps | 10~100 Gbps |
| 典型优化 | NAPI、GRO | RSS、MSI-X 亲和、RPS、aRFS、SR-IOV |

---

## 10. 数据包在内存中的形态变化

```
网卡 DMA 写入          RX Ring 中的页
┌─────────────────┐     ┌────────────────────────┐
│  以太网帧原始字节  │ --> │ 物理页 (dma_addr)       │
└─────────────────┘     └────────────────────────┘
                                │
                                ▼ 驱动构建 skb
                        ┌────────────────────────┐
                        │ struct sk_buff          │
                        │ head/data/tail/end      │
                        │ data 指向以太网帧首部    │
                        └────────────────────────┘
                                │
                                ▼ eth_type_trans
                        skb->protocol = ETH_P_IP
                                │
                                ▼ ip_rcv
                        校验 IP 头，设置 network_header
                                │
                                ▼ tcp_v4_rcv
                        设置 transport_header，查找 sock
                                │
                                ▼ tcp_queue_rcv
                        挂入 sk->sk_receive_queue
                                │
                                ▼ tcp_recvmsg
                        copy_to_iter() 到用户缓冲区
```

---

## 参考源码路径（Linux 4.18）

### ixgbe（82599 / X520 / X540）
- `drivers/net/ethernet/intel/ixgbe/ixgbe_main.c` — 驱动入口、NAPI poll、中断处理
- `drivers/net/ethernet/intel/ixgbe/ixgbe.h` — `ixgbe_q_vector`、`ixgbe_ring`、`ixgbe_adapter` 等结构
- `drivers/net/ethernet/intel/ixgbe/ixgbe_ethtool.c` — RSS、Ring、ITR 等 ethtool 配置

### i40e（X710 / XL710 / XXV710）
- `drivers/net/ethernet/intel/i40e/i40e_main.c` — 驱动主文件
- `drivers/net/ethernet/intel/i40e/i40e.h` — `i40e_vsi`、`i40e_q_vector` 等结构

### 核心网络栈
- `net/core/dev.c` — `net_rx_action`、`netif_receive_skb`
- `net/core/skbuff.c` — `sk_buff` 操作
- `net/core/sock.c` — `sock_def_readable`
- `net/ipv4/ip_input.c` — `ip_rcv`、`ip_local_deliver`
- `net/ipv4/tcp_ipv4.c` — `tcp_v4_rcv`
- `net/ipv4/tcp_input.c` — `tcp_rcv_established`
- `net/ipv4/tcp.c` — `tcp_recvmsg`
- `include/linux/skbuff.h`
- `include/linux/netdevice.h`
- `include/net/sock.h`
- `include/net/tcp.h`

---

*文档生成时间：2026-07-13*
