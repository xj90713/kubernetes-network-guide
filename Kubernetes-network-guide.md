# Kubernetes 网络原理详解：Flannel、Calico 与 Cilium

要真正理解 Kubernetes 网络插件，不能仅仅记住 Flannel 使用 VXLAN、Calico 使用 BGP、Cilium 使用 eBPF。

因为这些技术解决的其实是不同层面的问题，而且 Calico、Cilium 同样支持 VXLAN。

理解 Kubernetes 网络，需要搞清楚下面几个问题：

- Pod 的网卡、IP 地址是如何创建的？
- 同一个节点上的两个 Pod 如何通信？
- 不同节点上的两个 Pod 如何通信？
- Pod 如何访问 Service 和集群外部服务？
- 网络策略、负载均衡、网络观测是在哪里实现的？

本文从 Linux 网络基础开始，逐步深入到三种网络插件的底层实现。

# 第一部分：Linux 网络基础

## 1. Linux 网络整体架构

![图 1：Linux 网络协议栈简化示意图](images/fig-01.png)

*图 1：Linux 网络协议栈简化示意图*

假设 Java 应用需要访问 MySQL，应用程序通过 Socket 将数据交给内核，内核负责 TCP 连接、IP 路由、数据包封装以及最终的网络传输。

Kubernetes 网络插件并没有重新实现一整套 TCP/IP 协议栈，而是利用 Linux 已有的网络能力，实现容器之间的网络互通。

---

## 2. Network Namespace（网络命名空间）

Linux 的 Network Namespace 是容器网络隔离的基础。

不同的 Network Namespace 可以拥有独立的：

- 网卡及 IP 地址。
- 路由表。
- ARP / Neighbor 表。
- 网络端口及 Socket。
- 网络防火墙规则。
- Loopback 接口。

![图 2：Pod 网络命名空间隔离](images/fig-02.png)

*图 2：Pod 网络命名空间隔离*

因此，两个 Pod 即使在同一台宿主机上，也可以同时监听 `8080` 端口，不会发生端口冲突。

但是同一个 Pod 中的多个容器，共享同一个 Network Namespace，所以它们之间可以通过 `localhost` 通信，也不能同时绑定相同的 IP、协议和端口。

### 常用查看命令

```bash
# 查看 Linux 网络命名空间
lsns -t net

# 查看通过 ip netns 注册的命名空间
ip netns list

# 查看指定进程所属的网络命名空间
readlink /proc/<PID>/ns/net

# 进入指定进程的网络命名空间查看网卡
nsenter -t <PID> -n ip addr

# 查看该网络命名空间的路由表
nsenter -t <PID> -n ip route
```

注意：`ip netns list` 不一定能列出所有 Kubernetes Pod 的网络命名空间，因为容器运行时不一定将它们注册到 `/var/run/netns`。

---

## 3. veth Pair（虚拟网卡对）

Network Namespace 之间是隔离的，那么如何实现通信呢？

Linux 提供了 veth Pair。

**veth Pair 就像一根虚拟网线，两端分别是一张虚拟网卡。一端发送的数据，会从另一端收到。**

![图 3：veth Pair 连接 Pod 与宿主机](images/fig-03.png)

*图 3：veth Pair 连接 Pod 与宿主机*

三个网络插件在典型 Linux veth 模式下，都会使用类似的网络结构。

| 网络插件 | Pod 内网卡 | 宿主机侧网卡 |
|---|---|---|
| Flannel | eth0 | vethxxxx |
| Calico | eth0 | calixxxx |
| Cilium | eth0 | lxcxxxx |

Cilium 还支持其他数据路径模式，例如 netkit，因此 veth 并不是唯一的实现方式。

### 动手实验：不借助 Kubernetes 创建两个容器网络

以下实验可以在独立 Linux 测试环境中执行。

```bash
# 创建两个网络命名空间
ip netns add demo-a
ip netns add demo-b

# 创建一对 veth 网卡
ip link add veth-a type veth peer name veth-b

# 分别放入两个命名空间
ip link set veth-a netns demo-a
ip link set veth-b netns demo-b

# 设置 IP
ip -n demo-a addr add 10.200.0.1/24 dev veth-a
ip -n demo-b addr add 10.200.0.2/24 dev veth-b

# 启动网卡
ip -n demo-a link set veth-a up
ip -n demo-b link set veth-b up
ip -n demo-a link set lo up
ip -n demo-b link set lo up

# 测试通信
ip netns exec demo-a ping -c 3 10.200.0.2
```

实验结束后清理：

```bash
ip netns del demo-a
ip netns del demo-b
```

这就是容器虚拟网络最基础的实现。

---

## 4. Linux Bridge（Linux 网桥）

Linux Bridge 可以理解为一个软件实现的二层交换机。

一对 veth 只能直接连接两个端点。如果宿主机上有多个 Pod，可以将它们连接到同一个 Linux Bridge。

![图 4：Linux Bridge 实现同节点多个 Pod 通信](images/fig-04.png)

*图 4：Linux Bridge 实现同节点多个 Pod 通信*

Bridge 根据 MAC 地址转发以太网帧，其转发表称为 FDB（Forwarding Database）。

查看命令：

```bash
# 查看 Linux 网桥
ip -d link show type bridge

# 查看连接到网桥的网卡
bridge link show

# 查看 MAC 地址转发表
bridge fdb show

# 查看 cni0 相关转发表
bridge fdb show br cni0
```

Flannel 默认的 Bridge CNI 实现通常会使用 `cni0`。

而 Calico 和 Cilium 的典型实现不需要使用 `cni0` 来连接所有 Pod，它们主要采用三层路由或 eBPF 转发。

---

## 5. 二层网络与三层网络

这是理解 Flannel host-gw、Calico BGP、Cilium Native Routing 的重要基础。

| 对比项 | 二层网络 L2 | 三层网络 L3 |
|---|---|---|
| 地址 | MAC 地址 | IP 地址 |
| 转发依据 | MAC 地址表 | IP 路由表 |
| 典型设备 | 交换机、Bridge | 路由器、Linux Router |
| 数据单位 | Ethernet Frame | IP Packet |
| 地址解析 | ARP（IPv4） | 路由查找 |
| 常见场景 | 同一个广播域 | 跨网段通信 |

![图 5：二层交换与三层路由](images/fig-05.png)

*图 5：二层交换与三层路由*

### ARP 是做什么的？

假设：

```text
主机 A：192.168.1.10
主机 B：192.168.1.20
```

主机 A 知道 B 的 IP，但是发送以太网帧需要知道目标 MAC 地址。

因此 A 会发出 ARP 请求，询问哪个设备拥有 `192.168.1.20`。

B 返回自己的 MAC 地址，A 就可以发送数据了。

```bash
# 查看 ARP / Neighbor 表
ip neigh show
```

如果目标不在本地网段，主机通常解析的是**下一跳网关的 MAC 地址**，而不是远程目标主机的 MAC 地址。

### 路由表是做什么的？

例如：

```text
10.244.1.0/24 dev cni0
10.244.2.0/24 via 192.168.10.12 dev eth0
default via 192.168.10.1 dev eth0
```

含义是：

| 目标地址 | 转发方式 |
|---|---|
| 10.244.1.0/24 | 发送到本机 cni0 |
| 10.244.2.0/24 | 经过 Node B 转发 |
| 其他地址 | 经过默认网关转发 |

Linux 会根据最长前缀匹配等规则选择路由。

排查网络时非常有用的一条命令：

```bash
ip route get 10.244.2.20
```

它可以帮助我们了解 Linux 路由系统会选择哪个出口和下一跳。但如果数据包被 eBPF 提前重定向，实际转发路径不一定完全等同于普通路由查找结果。

## 6. Underlay 与 Overlay 网络

这是 Kubernetes 网络中非常重要的两个概念。

### Underlay：底层真实网络

也就是我们实际部署服务器时使用的网络，包括物理网卡、交换机、路由器以及服务器 IP 地址。

### Overlay：叠加虚拟网络

在已有物理网络之上，通过隧道等技术构建一层虚拟网络，让容器能够使用独立的 IP 地址进行通信。

![图 6：Overlay 网络建立在 Underlay 网络之上](images/fig-06.png)

*图 6：Overlay 网络建立在 Underlay 网络之上*

物理交换机不一定需要知道 `10.244.1.10`、`10.244.2.20` 这些 Pod IP，只需要能够正常转发两个 Node IP 之间的数据。

这就是 Overlay 网络的重要价值：**降低容器网络对底层物理网络的依赖。**

---

## 7. VXLAN、IPIP、直接路由有什么区别？

假设 Pod A 访问 Pod B。

```text
Node A：192.168.10.11
Node B：192.168.10.12

Pod A：10.244.1.10
Pod B：10.244.2.20
```

### 7.1 VXLAN 封装

VXLAN 全称 Virtual Extensible LAN，是一种通过 UDP 隧道承载内层以太网帧的技术。

通俗来说，就是把 Pod 的原始网络数据包装进一个新的网络数据包里面。

![图 7：VXLAN 数据包封装结构（简化）](images/fig-07.png)

*图 7：VXLAN 数据包封装结构（简化）*

VXLAN 中几个重要的概念：

| 概念 | 作用 |
|---|---|
| VTEP | VXLAN 隧道端点，负责封装和解封装 |
| VNI | VXLAN 网络标识符，用于区分虚拟网络 |
| UDP | 用于在底层物理网络传输封装数据 |
| FDB | 在部分实现中维护虚拟 MAC 与远端 VTEP 的映射 |

三种 CNI 插件使用的常见 VXLAN 端口不同：

| 网络插件 | 默认 VXLAN UDP 端口 |
|---|---:|
| Flannel | 8472 |
| Calico | 4789 |
| Cilium | 8472 |

**注意：你的 Cilium 集群在之前的迁移中配置的是 UDP 8473，这是自定义端口，不是 Cilium 的默认值。**

在你的环境中抓包：

```bash
tcpdump -ni any 'udp port 8473'
```

### 7.2 IPIP 封装

IPIP 是 IP in IP，也就是在原始 IP 数据包外面再增加一个 IP Header。

![图 8：IPIP 封装，不额外使用 UDP Header](images/fig-08.png)

*图 8：IPIP 封装，不额外使用 UDP Header。*

IPIP 使用 IP 协议号 4，并不是 TCP 4 端口或者 UDP 4 端口。

Calico 的传统 IPIP 模式通常使用 `tunl0` 隧道网卡。

```bash
ip -d link show tunl0

tcpdump -ni eth0 'ip proto 4'
```

### 7.3 Native Routing（直接路由）

直接路由不需要隧道封装。

物理网络直接承载以 Pod IP 为源地址和目标地址的 IP 数据包。

![图 9：没有额外隧道封装](images/fig-09.png)

*图 9：没有额外隧道封装，链路上的以太网帧仍然会按正常网络规则处理。*

这种方式要求底层网络具备 Pod 网段的路由能力。对于同一二层网络中的节点，可以通过静态路由实现；对于更复杂的跨网段场景，可以通过 BGP 等机制传播路由。

### 三种模式的封装开销

假设底层物理网络 MTU 为 1500，外层使用 IPv4，没有额外加密、VLAN 或其他封装：

![典型可用 Pod IP MTU](images/mtu-comparison.png)

| 对比 | VXLAN | IPIP | 直接路由 |
|---|---|---|---|
| 封装类型 | L2 over UDP | IP over IP | 无隧道封装 |
| 典型 IPv4 开销 | 50 字节 | 20 字节 | 0 字节 |
| 对物理网络要求 | Node IP 可达 | Node IP 可达，允许协议 4 | 具备 Pod 网段路由 |
| 是否需要底层知道 Pod CIDR | 通常不需要 | 通常不需要 | 需要相应路由能力 |
| MTU 配置复杂度 | 较高 | 中等 | 较低 |

MTU 设置错误可能导致一个非常典型的问题：小数据包正常，但是大数据包、文件上传或者部分 HTTP 请求出现超时。

```bash
# 查看网卡 MTU
ip link show

# 检查路径 MTU
tracepath <目标IP>

# 测试 IPv4 MTU 1450
# 1422 字节 ICMP Payload + 28 字节 IP/ICMP Header
ping -M do -s 1422 -c 3 <目标PodIP>
```

以上是简化计算，实际还应考虑 IPv6、加密、底层网络 MTU 及 ICMP 是否被过滤。

---

## 8. BGP（边界网关协议）

BGP 是一种动态路由协议。

**BGP 负责告诉其他路由设备应该如何到达某个 IP 网段，本身并不负责转发业务数据包。**

![图 10：BGP 控制面交换路由](images/fig-10.png)

*图 10：BGP 控制面交换路由，Linux 内核数据面负责实际转发。*

例如 Node B 告诉 Node A：

```text
10.244.2.0/24 这个 Pod 网段在我这里。
如果你要访问这个网段，可以将数据交给我。
```

Node A 获得路由后，就可以在 Linux 路由表中建立类似记录：

```text
10.244.2.0/24 via 192.168.10.12 dev eth0 proto bird
```

BGP 可以运行在物理路由器、三层交换机以及 Linux 服务器上。

Linux 中常见的 BGP 软件有 BIRD、FRRouting、GoBGP。

### BGP Full Mesh 与 Route Reflector

![BGP Full Mesh 与 Route Reflector](images/bgp-topologies.png)

**Full Mesh 全互联**：4 个节点：6 条 BGP 会话。节点越多，会话数量增长越快。

**Route Reflector**：节点通过 RR 交换路由。大型集群通常部署多个 RR 保证高可用。

全互联模式的会话数量计算公式：

$$
N = \frac{n(n-1)}{2}
$$

例如 100 个节点需要建立 4950 条 BGP 会话。

另外，Route Reflector 主要负责路由信息分发，业务数据包通常不需要经过它。

---

## 9. Netfilter、iptables、nftables 与 Conntrack

Linux 内核提供了 Netfilter 网络处理框架。

iptables 和 nftables 可以配置内核中的网络过滤、NAT 等规则。

![图 11：Netfilter 主要 Hook 点](images/fig-11.png)

*图 11：Netfilter 主要 Hook 点的简化逻辑，省略部分路由及本地输出处理细节。*

其中几个概念需要特别掌握：

| 技术 | 作用 |
|---|---|
| Netfilter | Linux 内核网络过滤及处理框架 |
| iptables | 传统规则配置工具及对应内核规则体系 |
| nftables | 更新的规则配置体系，支持集合、映射等结构 |
| Conntrack | 跟踪网络连接状态 |
| DNAT | 修改目标 IP 或端口 |
| SNAT | 修改源 IP 或端口 |
| MASQUERADE | 一种动态源地址转换方式 |

查看命令：

```bash
iptables-save

nft list ruleset

conntrack -L

conntrack -S

sysctl net.netfilter.nf_conntrack_count

sysctl net.netfilter.nf_conntrack_max
```

`iptables-nft` 与直接使用 nftables API 配置原生 nftables 规则也不是完全相同的概念。

这一点在 Calico 和 kube-proxy 迁移到 nftables 模式时尤其需要注意。

---

## 10. eBPF 网络处理

传统网络插件大量使用 Linux 路由表和 Netfilter 处理网络。

Cilium 则通过 eBPF 在网络路径的关键位置执行自己的处理逻辑。

![图 12：eBPF 网络挂载位置示意](images/fig-12.png)

*图 12：eBPF 网络挂载位置示意。XDP 主要处于收包路径，图中不是统一的双向执行顺序。*

通过 eBPF，可以在适用的 Hook 点完成：

- 查询 BPF Map 获取目标 Pod 的信息。
- 判断网络策略是否允许当前请求。
- 选择 Service 对应的后端 Pod。
- 修改 IP、端口等信息。
- 将数据包重定向到目标网卡。
- 记录网络观测事件供 Hubble 使用。

但 eBPF 并不意味着完全不使用 Linux 协议栈、路由表或者 Netfilter。

具体是否使用这些机制，取决于所启用的 Cilium 功能以及数据路径模式。

# 第二部分：Kubernetes 公共网络基础

## 11. Kubernetes 网络模型

Kubernetes 网络有几个基本要求：

1. 每个普通 Pod 拥有独立的集群内 IP 地址。
2. 同一个 Pod 中的容器共享网络命名空间。
3. 在网络策略允许的情况下，Pod 之间可以直接使用 Pod IP 通信，而不需要地址转换。
4. 节点能够与本节点上的 Pod 通信。
5. Service 提供稳定的访问入口，后端 Pod 可以动态变化。

Kubernetes 定义网络模型，但 Pod 网络的具体实现通常交给 CNI 插件。[官方文档](https://kubernetes.io/docs/concepts/services-networking/)

### Kubernetes 中的三类 IP 地址

| 类型 | 示例 | 作用 |
|---|---|---|
| Node IP | 192.168.10.11 | 物理机或虚拟机地址 |
| Pod IP | 10.244.1.10 | Pod 的网络地址 |
| Service IP | 10.96.0.100 | 服务的虚拟访问地址 |

Pod CIDR、Service CIDR 与物理网络网段原则上应该合理规划，避免重叠导致路由或访问冲突。

---

## 12. CNI 到底是什么？

CNI 全称 Container Network Interface。

它不是具体的网络技术，而是容器运行时调用网络插件的接口规范。

Flannel、Calico、Cilium 都提供符合 CNI 规范的组件。

![图 13：普通 Pod 创建时的网络初始化流程](images/fig-13.png)

*图 13：普通 Pod 创建时的网络初始化流程。*

CNI 常见操作包括：

| 操作 | 作用 |
|---|---|
| ADD | 为容器配置网络 |
| DEL | 删除容器网络并释放资源 |
| CHECK | 检查网络配置是否符合预期 |
| VERSION | 查询支持的 CNI 规范版本 |

对应的宿主机目录通常是：

```text
/etc/cni/net.d/     CNI 网络配置
/opt/cni/bin/      CNI 插件可执行程序
```

查看：

```bash
ls -l /etc/cni/net.d/

ls -l /opt/cni/bin/

cat /etc/cni/net.d/*.conflist
```

**CNI 插件与常驻的网络 Agent 不完全是同一个组件。**

CNI 插件主要在 Pod 网络创建和删除时执行；Flanneld、Felix、Cilium Agent 等常驻组件则持续维护网络状态。

这也是为什么迁移 CNI 时，仅修改 CNI 配置文件，通常不会立即改变已经运行的 Pod 的网络接口。

---

## 13. IPAM（IP 地址管理）

IPAM 全称 IP Address Management。

主要负责：

- IP 网段管理。
- Pod IP 分配。
- Pod IP 回收。
- 避免地址冲突。

假设集群拥有 `10.244.0.0/16` 网段。

![图 14：按节点分配 Pod 子网的 IPAM 示例](images/fig-14.png)

*图 14：按节点分配 Pod 子网的 IPAM 示例。*

三种插件的 IPAM 实现有区别：

| 插件 | 常见 IPAM 方式 |
|---|---|
| Flannel | Kubernetes Node PodCIDR + host-local |
| Calico | Calico IPPool + 地址块分配 |
| Cilium | Kubernetes IPAM、cluster-pool、multi-pool 等 |

后面分别详细说明。

---

## 14. Kubernetes Service 如何实现负载均衡？

Service 是逻辑资源，ClusterIP 通常不是一个真正配置在普通网卡上的 IP 地址。

假设：

```yaml
Service: customer-service
ClusterIP: 10.96.0.100
Port: 8080

Backend Pod A: 10.244.1.10:8080
Backend Pod B: 10.244.2.20:8080
Backend Pod C: 10.244.3.30:8080
```

![图 15：Service 的虚拟 IP 到真实后端 Pod 的映射](images/fig-15.png)

*图 15：Service 的虚拟 IP 到真实后端 Pod 的映射。*

例如客户端访问 `10.96.0.100:8080`，最终可能被转换为访问 `10.244.2.20:8080`。

| 模式 | Service 负载均衡实现 |
|---|---|
| kube-proxy iptables | Netfilter iptables 规则 |
| kube-proxy nftables | nftables 集合、映射及 NAT 规则 |
| kube-proxy IPVS | Linux IPVS 等机制 |
| Cilium kube-proxy replacement | eBPF Socket LB、TC 等数据路径 |

需要区分：

**CNI 主要解决 Pod 网络互通，kube-proxy 主要解决 Service 转发。**

Cilium 和 Calico eBPF 数据面可以在适当配置下承担 Service 转发职责，但它们并不是所有部署模式都必须替代 kube-proxy。

## 15. Pod 访问集群外服务：SNAT 原理

假设 Kubernetes 中的 Java 应用访问外部 MySQL：

```text
Pod IP：10.244.1.10
Node IP：192.168.10.11
MySQL IP：192.168.20.100
```

外部 MySQL 所在的网络通常没有到 Pod CIDR 的回程路由。

因此，网络插件通常会在 Pod 流量离开集群时执行 SNAT。

![图 16：Pod 访问外部服务时的源地址转换](images/fig-16.png)

*图 16：Pod 访问外部服务时的源地址转换。*

MySQL 看到的客户端地址通常是 Node IP，而不是 Pod IP。

当 MySQL 返回数据时，节点根据连接跟踪信息完成反向地址转换，再将数据交给原来的 Pod。

当然，如果外部网络已经具备 Pod CIDR 的回程路由，也可以针对相应目标配置不进行 SNAT。

这就是之前 Calico 和 Cilium 迁移过程中，需要解决两个 Pod 网段之间 No-NAT 问题的底层原因。

---

# 第三部分：Flannel 实现原理

## 16. Flannel 整体架构

Flannel 的设计思想非常简单：

**通过为每个节点分配独立的 Pod 子网，并维护不同节点子网之间的通信路径，实现整个 Kubernetes 集群的网络互通。**

![图 17：Flannel VXLAN 整体架构](images/fig-17.png)

*图 17：Flannel VXLAN 整体架构。*

Flannel 主要由以下组件组成：

| 组件 | 作用 |
|---|---|
| flanneld | 常驻节点 Agent，维护子网和跨节点网络 |
| flannel CNI | 容器网络配置入口 |
| bridge CNI | 创建网桥和 veth |
| host-local IPAM | 分配本节点 Pod IP |
| flannel.1 | VXLAN 隧道接口 |
| cni0 | 默认 Linux Bridge |
| subnet.env | 保存本节点子网、MTU 等配置 |

Flannel 本身主要负责节点间网络传输，Pod 与宿主机的连接通常交给其他 CNI 插件完成。[Flannel](https://github.com/flannel-io/flannel) · [Flannel CNI](https://github.com/flannel-io/cni-plugin)

## 17. Flannel 如何为 Pod 分配 IP？

以常见的 Kubernetes subnet manager 模式为例。

kube-controller-manager 为节点分配 PodCIDR：

```text
Node A：10.244.1.0/24
Node B：10.244.2.0/24
```

flanneld 获取对应的节点信息，并在本地生成文件：

```bash
cat /run/flannel/subnet.env
```

示例：

```ini
FLANNEL_NETWORK=10.244.0.0/16
FLANNEL_SUBNET=10.244.1.1/24
FLANNEL_MTU=1450
FLANNEL_IPMASQ=true
```

当 containerd 调用 Flannel CNI 时，Flannel CNI 读取这个文件，再调用 bridge 和 host-local 插件，为 Pod 创建网卡并分配 IP。

```mermaid
flowchart TD
    A["Kubernetes Node PodCIDR"] --> B["flanneld"]
    B --> C["/run/flannel/subnet.env"]
    D["containerd CNI ADD"] --> E["Flannel CNI"]
    C --> E
    E --> F["host-local IPAM"]
    E --> G["bridge CNI"]
    F --> H["分配 Pod IP"]
    G --> I["创建 veth 并连接 cni0"]
```

flanneld 并不需要亲自处理每一个业务数据包。它主要负责配置网络，实际数据转发由 Linux 内核完成。

## 18. Flannel 同节点 Pod 通信

假设两个 Pod 都在 Node A。

![图 18：Flannel 同节点 Pod 二层转发](images/fig-18.png)

*图 18：Flannel 同节点 Pod 通过 Linux Bridge 进行二层转发。*

通信过程：

1. Pod A 发现 Pod B 位于同一个子网。
2. Pod A 通过 ARP 获取 Pod B 的 MAC 地址。
3. 数据经过 eth0 和 veth 进入 cni0 网桥。
4. cni0 根据 MAC 地址转发表将数据交给 Pod B 的 veth。
5. Pod B 接收数据。

这种场景不需要 VXLAN，也不需要经过物理网卡。

---

## 19. Flannel 跨节点通信：VXLAN 模式

这是 Flannel 最常见的部署方式。

![图 19：Flannel VXLAN 跨节点完整通信路径](images/fig-19.png)

*图 19：Flannel VXLAN 跨节点完整通信路径，省略部分 Linux 路由处理细节。*

假设 Pod A 访问 `10.244.2.20`。

### 第一步：查询 Pod 路由

Pod A 的路由表类似：

```text
10.244.1.0/24 dev eth0 scope link
default via 10.244.1.1 dev eth0
```

目标不在本地网段，所以将数据交给默认网关 `10.244.1.1`，也就是宿主机的 cni0。

### 第二步：宿主机查询路由

Node A 的路由表可能类似：

```text
10.244.1.0/24 dev cni0 scope link

10.244.2.0/24 via 10.244.2.0 dev flannel.1 onlink

default via 192.168.10.1 dev eth0
```

发现目标 Pod 位于 Node B，因此交给 `flannel.1`。

### 第三步：查找远端 VTEP

Flannel 维护了三类重要的网络信息：

| 信息 | 作用 |
|---|---|
| Linux 路由表 | 确定目标 Pod 子网经过哪个接口 |
| Neighbor 表 | 确定远端 VTEP 对应的虚拟 MAC |
| VXLAN FDB | 确定虚拟 MAC 对应的远端 Node IP |

查看命令：

```bash
ip route show

ip neigh show dev flannel.1

bridge fdb show dev flannel.1
```

模拟结果：

```text
# 路由表
10.244.2.0/24 via 10.244.2.0 dev flannel.1 onlink

# Neighbor
10.244.2.0 lladdr aa:bb:cc:dd:ee:ff PERMANENT

# FDB
aa:bb:cc:dd:ee:ff dst 192.168.10.12 self permanent
```

可以把这三个表理解为一个逐步查找过程：

```mermaid
flowchart TD
    A["目标 Pod IP：10.244.2.20"] --> B["路由表：10.244.2.0/24"]
    B --> C["远端 VTEP：10.244.2.0"]
    C --> D["Neighbor：VTEP MAC 地址"]
    D --> E["FDB：Node B IP"]
    E --> F["VXLAN 封装，发送到 192.168.10.12"]
```

这些信息通常由 flanneld 根据集群节点网络信息进行配置。

### 第四步：物理网络发送数据

物理网卡上看到的是：

```text
192.168.10.11 → 192.168.10.12

UDP Destination Port: 8472
```

底层交换机只需要知道如何将数据送到 Node B。

### 第五步：Node B 解封装

Node B 的 Linux VXLAN 驱动解封装，恢复原始 Pod IP 数据包。

然后通过本地路由和 cni0，将数据交给 Pod B。

整个跨节点通信过程，原始 Pod 源 IP 和目标 IP 都可以保持不变。

---

## 20. Flannel host-gw 模式

如果所有 Kubernetes 节点之间都具备直接二层连接，可以使用 host-gw 模式。

配置：

```json
{
  "Network": "10.244.0.0/16",
  "Backend": {
    "Type": "host-gw"
  }
}
```

![图 20：Flannel host-gw 模式](images/fig-20.png)

*图 20：Flannel host-gw 模式。*

Node A 上的路由：

```text
10.244.2.0/24 via 192.168.10.12 dev eth0
```

Node B 上的路由：

```text
10.244.1.0/24 via 192.168.10.11 dev eth0
```

这种模式不需要 VXLAN，数据直接交给目标 Node。

它的优势是实现简单、没有额外隧道封装开销。

缺点是标准 host-gw 模式要求节点之间具备直接二层连通性。[Flannel Backends](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md)

## 21. Flannel 的优缺点

| 优点 | 缺点 |
|---|---|
| 架构简单 | flanneld 本身不执行 NetworkPolicy |
| 容易安装维护 | 网络安全需要额外组件 |
| VXLAN 对物理网络要求较低 | 网络可观测能力相对有限 |
| host-gw 模式开销较低 | host-gw 对底层网络有要求 |
| 适合基础容器网络 | 不提供完整 kube-proxy 替代能力 |

Flannel 可以通过附加网络策略控制器实现 NetworkPolicy，例如 Canal 等组合方案。

**Flannel 的核心思想：本地使用网桥连接 Pod，跨节点使用隧道或者静态路由连接节点子网。**

---

# 第四部分：Calico 实现原理

## 22. Calico 整体架构

相比 Flannel，Calico 更加强调三层网络、动态路由和网络安全。

其典型设计思想是：

**把每个 Kubernetes 节点当作一台虚拟路由器，让节点负责其本地 Pod 的网络转发，再通过 BGP 或其他方式建立跨节点网络。**

![图 21：Calico 组件架构](images/fig-21.png)

*图 21：Calico 组件架构，BIRD 适用于启用了 BGP 的部署模式。*

Calico 核心组件：

| 组件 | 作用 |
|---|---|
| Calico CNI | 创建 Pod 网络接口 |
| Calico IPAM | 管理 IPPool、分配 Pod IP |
| Felix | 配置路由、接口、网络策略和数据面 |
| BIRD | 在传统 BGP 模式中传播路由 |
| confd | 根据数据存储信息生成 BIRD 配置 |
| Typha | 优化大型集群中的状态分发 |
| kube-controllers | 资源同步及相关控制逻辑 |
| calicoctl | 管理及诊断工具 |

Felix 和 BIRD 的区别尤其重要：Felix 负责配置节点数据面，BIRD 负责路由信息交换。[Calico Component Architecture](https://docs.tigera.io/calico/latest/reference/architecture/overview)

---

## 23. Calico IPAM 实现原理

Calico 不一定依赖 Kubernetes 为每个 Node 分配的 PodCIDR。

它可以通过自己的 IPPool 管理地址池，并按 Block 为节点分配 IP 地址。

例如：

```yaml
apiVersion: projectcalico.org/v3
kind: IPPool
metadata:
  name: default-ipv4-ippool
spec:
  cidr: 10.244.0.0/16
  blockSize: 26
  ipipMode: Always
  vxlanMode: Never
  natOutgoing: true
  nodeSelector: all()
```

这是一个用于理解 IPAM 和 IPIP 的配置示例，并非直接用于修改现有生产环境。

![图 22：Calico IPPool 与 IPAM Block 分配示意](images/fig-22.png)

*图 22：Calico IPPool 与 IPAM Block 分配示意。*

Calico IPv4 默认 BlockSize 通常是 `/26`，每个 Block 包含 64 个地址。[IPPool 参考](https://docs.tigera.io/calico/latest/reference/resources/ippool)

一个节点可以获得多个 Block，在特定情况下也可以借用其他 Block 的地址。

Block 的意义不仅是 IP 地址管理，还可以减少需要传播的路由条目数量。

---

## 24. Calico 同节点 Pod 通信

Calico 与 Flannel 的一个明显区别是：Calico 典型数据面不需要使用 cni0 网桥。

假设有两个 Pod：

```text
Pod A：10.244.1.10
Pod B：10.244.1.20
```

![图 23：Calico 同节点三层路由](images/fig-23.png)

*图 23：Calico 同节点 Pod 通过宿主机三层路由通信，而不是通过共享网桥。*

### 为什么 Calico Pod 通常使用 /32 地址？

Pod 内部可能看到：

```text
10.244.1.10/32
```

路由表：

```text
default via 169.254.1.1 dev eth0
169.254.1.1 dev eth0 scope link
```

`169.254.1.1` 是常见的 Calico 虚拟网关地址。

宿主机侧的 cali 接口通过代理 ARP 等机制响应 Pod 对下一跳的地址解析请求，Pod 因此可以把数据交给宿主机。

宿主机路由表：

```text
10.244.1.10 dev caliabc123 scope link
10.244.1.20 dev calidef456 scope link
```

通信过程：

```text
Pod A
  ↓
eth0
  ↓
caliabc123
  ↓
宿主机 Linux 路由及策略判断
  ↓
calidef456
  ↓
Pod B
```

这种设计使宿主机能够对每个 Pod 的流量进行独立的路由和网络安全控制。

---

## 25. Calico 跨节点通信：BGP 无封装模式

假设：

```text
Node A：192.168.10.11
Pod A：10.244.1.10

Node B：192.168.10.12
Pod B：10.244.2.20
```

![图 24：Calico BGP 无封装模式](images/fig-24.png)

*图 24：Calico BGP 无封装模式，控制面负责 BGP 路由交换，绿色为数据面。*

BIRD 学习到远端 Pod 网段后，Node A 上可能出现：

```text
10.244.2.0/26 via 192.168.10.12 dev eth0 proto bird
```

通信过程：

1. Pod A 将数据交给宿主机。
2. 宿主机执行网络策略判断并查找目标 Pod IP 路由。
3. 根据 BGP 学习到的路由，将数据直接发送给 Node B。
4. Node B 根据本地 Pod `/32` 路由将数据交给 Pod B。

BGP 不参与每个数据包的转发。

即使 BGP 路由传播进程不在业务数据路径上，它仍然非常重要，因为路由撤销或者收敛异常可能最终导致转发路径不可用。

### 查看 BGP 状态

```bash
calicoctl node status
```

模拟输出：

```text
Peer address      Peer type         State
192.168.10.12     node-to-node      up
192.168.10.13     node-to-node      up
```

查看宿主机路由：

```bash
ip route show proto bird
```

这种模式适合需要减少隧道开销，且能够控制底层路由网络的企业环境。

---

## 26. Calico 跨节点通信：BGP + IPIP 模式

BGP 和 IPIP 并不冲突。

- BGP 负责路由分发。
- IPIP 负责实际数据包的隧道封装。

![图 25：Calico BGP + IPIP 跨节点通信](images/fig-25.png)

*图 25：Calico BGP + IPIP 跨节点通信。*

Node A 路由表可能如下：

```text
10.244.2.0/26 via 192.168.10.12 dev tunl0 proto bird onlink
```

相比 BGP 无封装模式，最大的区别就是远端 Pod 网段的出口变成了 `tunl0`。

物理网卡抓包：

```bash
tcpdump -ni eth0 'ip proto 4'
```

隧道接口抓包：

```bash
tcpdump -ni tunl0 host 10.244.2.20
```

前者可以观察外层 IPIP 数据包，后者可以观察原始 Pod IP 数据包。

---

## 27. Calico 跨节点通信：VXLAN 模式

Calico 也支持 VXLAN，而且在典型 VXLAN 配置中，不需要 BGP 来维护内部 Pod 路由。

![图 26：Calico VXLAN 模式](images/fig-26.png)

*图 26：Calico VXLAN 模式。*

配置示例：

```yaml
spec:
  cidr: 10.244.0.0/16
  ipipMode: Never
  vxlanMode: Always
  natOutgoing: true
```

Calico Felix 根据集群网络信息维护 VXLAN 相关路由和隧道端点。

因此，与 Flannel VXLAN 相比，主要区别在于：

| 项目 | Flannel VXLAN | Calico VXLAN |
|---|---|---|
| 本地 Pod 接入 | cni0 网桥 | 独立 cali 接口 |
| 节点路由维护 | flanneld | Felix |
| 隧道接口 | flannel.1 | vxlan.calico |
| 网络策略 | 需要附加组件 | 原生支持 |
| IPAM | 常用节点子网 | Calico IPPool / Block |
| 是否必须使用 BGP | 否 | 否 |

Calico 新版本也支持 Felix 为无封装和 IPIP 模式编程内部集群路由，因此不能认为 Calico 一定依赖 BGP。[Calico Overlay Networking](https://docs.tigera.io/calico/latest/networking/configuring/vxlan-ipip)

---

## 28. Calico CrossSubnet 模式

这是 Calico 一个比较实用的能力。

假设：

```text
Node A：192.168.10.11
Node B：192.168.10.12
Node C：192.168.20.13
```

Node A 和 Node B 在同一个物理子网，而 Node C 在另一个物理子网。

![图 27：CrossSubnet 按底层节点子网决定是否封装](images/fig-27.png)

*图 27：CrossSubnet 按底层节点子网决定是否封装。*

配置：

```yaml
ipipMode: CrossSubnet
```

或者：

```yaml
vxlanMode: CrossSubnet
```

好处是尽量减少不必要的隧道封装，同时解决跨物理子网时底层路由器不认识 Pod CIDR 的问题。

前提是正确识别节点 IP 和网络掩码。

---

## 29. Calico 如何实现网络策略？

例如，我们希望 MySQL 只允许后端服务访问，不允许前端 Pod 直接访问。

![图 28：Calico 网络安全策略执行示意](images/fig-28.png)

*图 28：Calico 网络安全策略执行示意。*

当用户创建 Kubernetes NetworkPolicy 后：

```mermaid
flowchart TD
    A["创建 NetworkPolicy"] --> B["API Server"]
    B --> C["Calico Felix"]
    C --> D["计算 Endpoint 与规则"]
    D --> E["iptables / nftables / eBPF"]
    E --> F["Linux 内核执行放行或拒绝"]
```

Calico 支持多种数据面：

| 数据面 | 实现 |
|---|---|
| iptables | 使用 iptables 规则实现网络策略及相关处理 |
| nftables | 使用原生 nftables 规则 |
| eBPF | 使用 eBPF 程序和 Map，实现网络策略及相关网络功能 |

你之前的 Calico 环境使用的就是 nftables 数据面。Calico 官方要求该数据面与 nftables 模式的 kube-proxy 配合使用。[Calico 官方文档](https://docs.tigera.io/calico/latest/)

查看方式：

```bash
nft list ruleset | grep -i cali

nft list tables
```

如果是传统 iptables 数据面，则主要查看：

```bash
iptables-save | grep cali
```

**Calico 并不是只能使用 iptables，也不是只能通过 BGP 实现网络互通。**

# 第五部分：Cilium 实现原理

## 30. Cilium 整体架构

Cilium 与 Flannel、传统 Calico 最大的区别，在于它的核心网络数据面建立在 eBPF 之上。

它可以通过 eBPF 实现：

- Pod 网络转发。
- 网络安全策略。
- Service 负载均衡。
- 网络地址转换。
- 网络流量观测。
- 基于身份的访问控制。

![图 29：Cilium 整体架构](images/fig-29.png)

*图 29：Cilium 整体架构，Hubble 消费各节点产生的网络观测事件。*

Cilium 主要组件如下：

| 组件 | 作用 |
|---|---|
| Cilium Agent | 每节点运行，维护 Endpoint、策略、BPF 程序及 Map |
| Cilium Operator | 处理集群级 IPAM、资源回收等任务 |
| Cilium CNI | 配置 Pod 网络 |
| eBPF Program | 内核中实际执行网络处理逻辑 |
| BPF Maps | 保存网络状态、路由相关信息、策略等 |
| Cilium Envoy | 在启用相应功能时处理七层代理及策略 |
| Hubble Server | 提供本节点网络观测事件 |
| Hubble Relay | 汇总多个节点的观测信息 |
| Hubble UI | 展示网络拓扑与流量信息 |

和 Flannel、Calico 一样，Cilium Agent 也不需要在用户态逐个转发业务数据包。

实际数据处理主要发生在 Linux 内核中。

---

## 31. Cilium IPAM 工作原理

以你目前使用的 Cluster Pool IPAM 为例：

```yaml
ipam:
  mode: cluster-pool
  operator:
    clusterPoolIPv4PodCIDRList:
      - 10.245.0.0/16
    clusterPoolIPv4MaskSize: 24
```

![图 30：Cilium Cluster Pool IPAM](images/fig-30.png)

*图 30：Cilium Cluster Pool IPAM。*

具体流程：

1. Cilium Operator 从集群地址池为每个节点分配 PodCIDR。
2. 分配结果保存到 CiliumNode CRD。
3. 本节点 Cilium Agent 监听 CiliumNode。
4. 创建 Pod 时，Agent 从本节点地址池分配 IP。
5. Cilium CNI 设置 Pod 网卡、路由，并建立 Endpoint。

Cluster Pool IPAM 不依赖 Kubernetes Node 的 `spec.podCIDR` 进行地址分配。[Cilium IPAM](https://docs.cilium.io/en/stable/network/concepts/ipam/)

这也是之前 Calico 向 Cilium 迁移时，可以为 Cilium 单独配置一个 Pod CIDR 的原因之一。

查看命令：

```bash
kubectl get ciliumnodes

kubectl get ciliumnodes -o json | jq '
.items[] |
{
  node: .metadata.name,
  podCIDRs: .spec.ipam.podCIDRs
}'
```

---

## 32. Cilium 创建 Pod 网络的过程

当创建一个新 Pod 时，containerd 调用 Cilium CNI。

![图 31：Cilium Pod 网络初始化流程](images/fig-31.png)

*图 31：Cilium Pod 网络初始化流程，具体步骤可能并行执行。*

查看宿主机接口：

```bash
ip -br link | grep -E 'lxc|cilium'
```

通常可以看到：

| 接口 | 作用 |
|---|---|
| lxcxxxx | Pod 对应的宿主机侧 veth |
| cilium_host | 宿主机与 Cilium 网络之间的逻辑接口 |
| cilium_net | 与 cilium_host 配对的虚拟接口 |
| cilium_vxlan | VXLAN 隧道设备 |
| cilium_geneve | Geneve 模式下的隧道设备 |

实际接口名称和是否存在，取决于当前数据路径模式及配置。

## 33. Cilium 的 BPF Map 到底是什么？

这个知识点是理解 Cilium 的核心。

传统 Calico 主要通过 Linux 路由表以及 Netfilter 规则保存转发和策略信息。

Cilium 除了利用 Linux 已有的网络设施，还会使用 BPF Maps 保存相关网络状态，供 eBPF 程序快速查询。

![图 32：Cilium Agent 与 eBPF 数据面之间的 Map 信息交互](images/fig-32.png)

*图 32：Cilium Agent 与 eBPF 数据面之间的 Map 信息交互。*

| Map 类型 | 主要作用 |
|---|---|
| Endpoint Map | 查询本节点 Pod Endpoint |
| IP Cache | 查询 IP 对应的安全身份及相关节点信息 |
| Policy Map | 查询是否允许相应身份和端口通信 |
| Service LB Map | 查询 Service 及后端地址 |
| Conntrack Map | 保存 eBPF 数据面连接跟踪状态 |
| NAT Map | 保存相关地址转换状态 |
| Tunnel Map | 在适用配置中保存远端隧道相关信息 |

例如，IP Cache 可以抽象理解为：

```text
IP 地址           Security Identity    Tunnel Endpoint
10.245.0.10       12001                Node A
10.245.1.20       12002                Node B
10.245.2.30       12003                Node C
```

上述是用于理解原理的简化表格，不是实际 BPF Map 的完整数据结构。

当 Pod A 访问 Pod B 时，eBPF 程序可以利用这些信息进行身份识别、网络策略判断和转发。

查看命令：

```bash
# 在 Cilium Agent 容器内执行
cilium-dbg bpf endpoint list

cilium-dbg bpf ipcache list

cilium-dbg bpf lb list

cilium-dbg bpf ct list global
```

在宿主机上，如果安装了 bpftool：

```bash
bpftool prog show

bpftool map show

bpftool net show
```

注意生产环境中连接跟踪 Map 可能非常大，不建议频繁进行全量 Dump。

---

## 34. Cilium 同节点 Pod 通信

假设 Pod A 和 Pod B 在同一个节点上。

![图 33：Cilium 同节点 eBPF 转发逻辑](images/fig-33.png)

*图 33：Cilium 同节点 eBPF 转发逻辑，具体 Hook 和重定向方式随配置变化。*

典型过程：

1. Pod A 发送数据。
2. 数据进入宿主机侧 lxc 接口。
3. 挂载在相关接口上的 eBPF 程序被触发。
4. 查询连接跟踪、Endpoint 和策略信息。
5. 判断目标 Pod B 是本节点 Endpoint。
6. 在适用的数据路径中直接重定向数据到目标接口。
7. 完成目标 Endpoint 对应的安全策略检查，将数据交给 Pod B。

这里不需要类似 Flannel 的共享 Linux Bridge。

Cilium 在适用场景中可以减少数据包经过传统 Linux 网络处理路径的次数。

---

## 35. Cilium 跨节点通信：VXLAN 模式

这是你目前使用的网络模式。

![图 34：Cilium VXLAN 跨节点数据路径](images/fig-34.png)

*图 34：Cilium VXLAN 跨节点数据路径。*

### 第一步：Pod A 发起访问

```text
Source IP:      10.245.0.10
Destination IP: 10.245.1.20
```

### 第二步：eBPF 处理

数据进入宿主机侧 lxc 网卡后，eBPF 程序查询相关 Map。

可能获得以下信息：

```text
目标 Pod：10.245.1.20
Security Identity：12002
目标节点：192.168.10.12
目标位置：Remote Endpoint
```

### 第三步：网络策略判断

如果启用了对应的网络策略，eBPF 程序会根据源身份、目标身份、协议和端口判断是否允许访问。

### 第四步：VXLAN 封装

eBPF 程序设置隧道目的地及相关元数据，并利用 Linux VXLAN 设备完成封装。

Cilium 隧道模式还能够传递安全身份等上下文信息。

### 第五步：通过物理网络传输

外层数据包：

```text
Source IP:      192.168.10.11
Destination IP: 192.168.10.12
Protocol:       UDP
Port:           8472（默认）
```

### 第六步：目标节点解封装

Node B 接收 VXLAN 数据包并解封装。

eBPF 数据面利用相关 Endpoint、连接和策略信息，将数据交给目标 Pod。

### Flannel VXLAN 与 Cilium VXLAN 的区别

两者底层都可以使用 Linux VXLAN 隧道技术，区别主要在于 Pod 接入和转发控制逻辑。

![图 35：相同的隧道技术，不同的本地网络数据面](images/fig-35.png)

*图 35：相同的隧道技术，不同的本地网络数据面。*

所以，Cilium 的 eBPF 并不是用来替代 VXLAN 的。

**eBPF 负责网络处理逻辑，VXLAN 负责跨节点隧道传输。**

两者可以同时使用。

---

## 36. Cilium Native Routing 模式

如果底层网络能够直接路由 Pod CIDR，那么 Cilium 也可以不使用 VXLAN。

配置示例：

```yaml
routingMode: native

ipv4NativeRoutingCIDR: 10.245.0.0/16

autoDirectNodeRoutes: true
```

其中 `autoDirectNodeRoutes` 适用于具备相应直接网络连接的节点。跨三层网络时，需要另外解决路由可达性。

![图 36：Cilium Native Routing 模式](images/fig-36.png)

*图 36：Cilium Native Routing 模式。*

Node A 可能存在类似路由：

```text
10.245.1.0/24 via 192.168.10.12 dev eth0
```

这个场景和 Calico BGP 无封装模式非常相似，但 Cilium 的 Endpoint、安全策略以及其他相关网络处理仍然主要使用 eBPF。

Cilium Native Routing 要求底层网络具备 Pod IP 的路由能力。[Cilium Routing](https://docs.cilium.io/en/stable/network/concepts/routing/)

### Cilium 也支持 BGP 吗？

支持。

Cilium BGP Control Plane 可以向外部路由器宣告 Pod CIDR 或 Service 地址。

但是，它与 Calico 传统 BIRD 方案存在一个重要区别：

**Cilium BGP Control Plane 本身不负责配置集群内部的数据转发路径。**

因此，仅开启 Cilium BGP 功能，并不代表集群内部 Pod 网络的路由问题就自动解决了。[Cilium BGP Control Plane](https://docs.cilium.io/en/stable/network/bgp-control-plane/bgp-control-plane/)

---

## 37. Cilium 如何使用 eBPF 实现 Service 负载均衡？

传统 kube-proxy 通常通过 iptables、nftables 或 IPVS 实现 Service 转发。

Cilium 开启完整的 kube-proxy replacement 后，可以利用 cgroup Socket Hook 和 TC 等 eBPF 挂载点实现 Service 转发。

![图 37：传统 Netfilter 负载均衡与 Cilium Socket LB 对比](images/fig-37.png)

*图 37：传统 Netfilter 负载均衡与 Cilium Socket LB 对比。*

Socket LB 的优势之一是，可以在应用调用 `connect()` 时就完成后端地址选择，而不一定等到数据包进入 Netfilter 后才执行地址转换。

外部 NodePort、LoadBalancer 等访问场景，还可能使用 TC 或 XDP 等数据面处理方式。

配置完整替代模式：

```yaml
kubeProxyReplacement: true
```

Cilium 官方支持在隧道模式和直接路由模式下实现 kube-proxy replacement。[Cilium kube-proxy Replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)

不过，**你当前的环境保留了 kube-proxy nftables，没有开启完整替代模式。**

这里还有一个容易忽略的细节：Cilium 1.20.5 在 `kubeProxyReplacement=false` 时，仍然可以启用集群内部的逐包 ClusterIP 负载均衡。因此，不能认为关闭 kube-proxy replacement 就等于完全关闭所有 Cilium Service BPF 功能。

---

## 38. Cilium 如何实现基于身份的网络策略？

传统网络安全规则通常需要匹配具体的 IP 地址。

但是 Kubernetes 中的 Pod 经常重建，IP 会发生变化。

Cilium 引入了 Security Identity（安全身份）的概念。

例如：

```yaml
labels:
  app: customer-service
  environment: production
```

Cilium 根据相关安全标签分配 Identity。

![图 38：多个 Pod 可以共享相同的安全身份](images/fig-38.png)

*图 38：多个 Pod 可以共享相同的安全身份。*

例如安全策略可以抽象为：

```text
允许 Identity 12001
访问 Identity 12002
目标 TCP 端口 8080
```

当某个 Pod 重启，IP 发生变化，只要相应安全标签保持一致，就可以继续使用对应的安全身份及策略。

当然，Calico 也支持基于标签的 NetworkPolicy。区别不是 Calico 只能写 IP 策略，而是 Cilium 在数据面中使用数字安全身份和 BPF Map 进行相关策略处理。

---

## 39. Hubble 如何实现网络观测？

这是 Cilium 相比另外两个网络插件很有特色的地方。

Cilium 在执行 eBPF 网络处理逻辑时，可以产生相关观测事件。

![图 39：Cilium eBPF 产生网络观测事件](images/fig-39.png)

*图 39：Cilium eBPF 产生网络观测事件，Hubble 负责汇总、解析与展示。*

例如：

```text
Source:      customer-service
Destination: mysql
Protocol:    TCP
Port:        3306
Verdict:     FORWARDED
```

如果网络策略拒绝了访问：

```text
Verdict: DROPPED
Reason:  Policy denied
```

Hubble 不需要再安装一个完全独立的抓包 Agent，就能够获得 Cilium 数据面提供的网络事件。

但需要注意，Hubble 的事件并不是完整的原始数据包记录，DNS、HTTP 等七层可见性通常需要启用相应的代理或策略功能。

---

# 第六部分：Flannel、Calico、Cilium 全面对比

## 40. 三种网络插件的核心架构对比

![图 40：三种 CNI 的典型网络实现方式](images/fig-40.png)

*图 40：三种 CNI 的典型网络实现方式，不包含所有高级模式。*

## 41. 核心功能对比

| 对比项目 | Flannel | Calico | Cilium |
|---|---|---|---|
| 核心定位 | 简单容器网络 | 网络与安全 | 网络、安全、可观测 |
| IPAM | 节点子网、host-local | IPPool、Block | 多种 IPAM |
| Pod 接入 | veth + Bridge | 独立 veth | veth / netkit |
| 默认典型网桥 | cni0 | 不需要 | 不需要 |
| 同节点通信 | 二层交换 | 三层路由等 | eBPF 等 |
| VXLAN | 支持 | 支持 | 支持 |
| IPIP | 非主流模式 | 支持 | 非主要模式 |
| Geneve | 非主要模式 | 非主要模式 | 支持 |
| 直接路由 | host-gw | 支持 | 支持 |
| BGP | 非核心能力 | 支持 | 支持路由宣告 |
| iptables | 用于部分网络处理 | 支持数据面 | 部分配置仍使用 |
| nftables | 支持相关网络处理 | 支持原生数据面 | 可与 nftables kube-proxy 共存 |
| eBPF 数据面 | 非核心能力 | 支持 | 核心能力 |
| NetworkPolicy | 需要附加组件 | 原生支持 | 原生支持 |
| L7 网络策略 | 无原生完整方案 | 取决于扩展及版本 | 支持特定协议 |
| kube-proxy 替代 | 不支持 | eBPF 模式支持 | 支持 |
| 网络加密 | WireGuard 等 | WireGuard | WireGuard、IPsec |
| 网络可观测 | 基础 | 有相关能力 | Hubble |
| 运维复杂度 | 较低 | 中等 | 相对较高 |

---

## 42. 三种插件的性能比较

不能简单地说 Cilium 一定比 Calico 快，Calico 一定比 Flannel 快。

因为实际性能与以下因素都有关系：隧道模式、内核版本、网卡性能、Offload、网络策略数量、并发连接数、数据包大小，以及是否启用 BPF Host Routing 等。

| 网络模式 | 理论特点 |
|---|---|
| Flannel host-gw | 无封装，网络路径相对简单 |
| Flannel VXLAN | 存在 VXLAN 封装开销 |
| Calico BGP 无封装 | 无隧道开销 |
| Calico IPIP | 较小的隧道封装开销 |
| Calico VXLAN | 存在 VXLAN 封装开销 |
| Calico eBPF | 可优化策略和 Service 数据处理 |
| Cilium VXLAN | eBPF 数据处理结合 VXLAN |
| Cilium Native Routing | 无隧道开销，可结合 eBPF 优化 |

对于千兆网卡，如果 Flannel、Calico、Cilium 都能接近物理网卡带宽，那么仅测试吞吐量可能无法体现它们真正的性能差异。

还应该测试：

| 测试指标 | 工具 |
|---|---|
| TCP 吞吐量 | iperf3 |
| UDP 丢包及抖动 | iperf3 UDP |
| 网络 RTT | ping |
| HTTP QPS | wrk、Fortio |
| P95、P99 延迟 | Fortio、wrk2 |
| TCP 重传 | ss、bpftrace、DeepFlow |
| 每秒新建连接数 | 专用连接压测工具 |
| CPU 网络处理开销 | perf、mpstat |
| 网络策略规模影响 | 多策略场景压测 |
| 大量 Service 转发 | Service 并发压测 |

特别是大型 Kubernetes 集群，高并发连接数、Service 数量以及网络策略规模下的性能，通常比单连接带宽更加值得关注。

---

# 第七部分：结合你的 Cilium 集群分析实际网络路径

## 43. 当前集群网络架构

根据你之前完成的 Calico 到 Cilium 迁移，你的集群主要配置如下。

| 配置 | 当前环境 |
|---|---|
| Kubernetes | v1.35.5 |
| Cilium | v1.20.5 |
| 操作系统 | Debian 12 |
| Linux Kernel | 6.1.0-51-amd64 |
| 容器运行时 | containerd 2.2.1 |
| 节点 | testnode41、42、43、44 |
| Pod CIDR | 10.245.0.0/16 |
| IPAM | Cluster Pool |
| Routing Mode | Tunnel |
| Tunnel Protocol | VXLAN |
| Tunnel Port | UDP 8473 |
| kube-proxy | nftables |
| kubeProxyReplacement | false |
| BPF Masquerade | false |
| Host Legacy Routing | true |
| 网络观测 | Hubble |

以下分析按照之前讨论和验证过的配置展开，未重新读取你当前服务器上的实际 Helm Values。

![图 41：当前 Kubernetes 与集群外大数据服务的混合网络架构示意](images/fig-41.png)

*图 41：当前 Kubernetes 与集群外大数据服务的混合网络架构示意。*

## 44. 当前集群的四种实际通信场景

### 场景一：同节点 Pod 访问

```text
Pod A
  ↓
eth0 / lxc veth
  ↓
Cilium eBPF
  ↓
目标 Endpoint 网络接口
  ↓
Pod B
```

不需要 VXLAN 封装。

### 场景二：跨节点 Pod 访问

```text
Pod A
  ↓
lxc veth
  ↓
Cilium eBPF / 策略判断
  ↓
cilium_vxlan
  ↓
物理网卡
  ↓
UDP 8473
  ↓
目标节点
  ↓
VXLAN 解封装 / eBPF 处理
  ↓
Pod B
```

### 场景三：Pod 访问 Service

```text
Pod A
  ↓
Service ClusterIP
  ↓
Cilium ClusterIP BPF 处理
或者 kube-proxy nftables
  ↓
选择真实 Backend Pod
  ↓
本节点或跨节点转发
```

具体某个数据包在哪一层完成 Service 地址转换，应结合 BPF LB Map、nftables 规则和抓包结果判断。

### 场景四：Pod 访问外部 MySQL

```text
Pod A
  ↓
Cilium eBPF
  ↓
Linux Host 网络栈
  ↓
CILIUM_POST_nat 等相关 NAT 规则
  ↓
SNAT / MASQUERADE
  ↓
物理网卡
  ↓
外部 MySQL
```

因为你没有启用 BPF Masquerade，Cilium 的 IPv4 出站地址转换主要采用传统 iptables 实现。[Cilium Masquerading](https://docs.cilium.io/en/stable/network/concepts/masquerading/)

这就解释了为什么你现在虽然已经使用 Cilium，但宿主机仍然可以看到 iptables 相关规则。

**使用 Cilium 不等于完全不使用 iptables、nftables 和 Linux 路由表。**

---

# 第八部分：网络原理实战验证

## 45. 建议掌握的 Linux 网络排查命令

| 命令 | 作用 |
|---|---|
| `ip addr` | 查看接口 IP |
| `ip -d link` | 查看详细网卡及隧道信息 |
| `ip route` | 查看路由表 |
| `ip rule` | 查看策略路由 |
| `ip route get` | 查询目标地址的 Linux 路由 |
| `ip neigh` | 查看 ARP、Neighbor |
| `bridge fdb show` | 查看 FDB |
| `lsns -t net` | 查看网络 Namespace |
| `nsenter` | 进入 Pod 网络 Namespace |
| `iptables-save` | 查看 iptables 规则 |
| `nft list ruleset` | 查看 nftables 规则 |
| `conntrack -S` | 查看内核连接跟踪统计 |
| `tc filter show` | 查看 TC 过滤器 |
| `bpftool prog show` | 查看 eBPF 程序 |
| `bpftool map show` | 查看 eBPF Map |
| `tcpdump` | 抓取数据包 |
| `ss -tin` | 查看 TCP 连接及性能信息 |
| `ethtool -S` | 查看网卡统计 |

## 46. Cilium 专用排查命令

首先找到具体节点上的 Cilium Agent：

```bash
kubectl -n kube-system get pods \
  -l k8s-app=cilium -o wide
```

查看集群状态：

```bash
cilium status
```

查看当前配置：

```bash
helm get values cilium -n kube-system -a

kubectl -n kube-system get cm cilium-config -o yaml
```

查看 Agent 状态：

```bash
kubectl -n kube-system exec ds/cilium -- \
  cilium-dbg status --verbose
```

查看 Endpoint：

```bash
kubectl -n kube-system exec ds/cilium -- \
  cilium-dbg endpoint list
```

查看 IPCache：

```bash
kubectl -n kube-system exec ds/cilium -- \
  cilium-dbg bpf ipcache list
```

查看 Service：

```bash
kubectl -n kube-system exec ds/cilium -- \
  cilium-dbg service list
```

查看 eBPF 负载均衡：

```bash
kubectl -n kube-system exec ds/cilium -- \
  cilium-dbg bpf lb list
```

查看 Hubble 丢包事件：

```bash
hubble observe --verdict DROPPED --follow
```

观察指定 Pod 网络流量：

```bash
hubble observe \
  --from-pod default/verify-cilium44 \
  --follow
```

其中 `exec ds/cilium` 通常只会选择一个 Agent Pod。如果要排查指定节点，应当选择运行在该节点上的具体 Cilium Pod。

## 47. 通过 tcpdump 验证三种网络插件

在宿主机上分别抓取隧道外层与内层数据包，是理解 CNI 原理非常有效的方法。

| 插件及模式 | 抓包命令 |
|---|---|
| Flannel VXLAN | `tcpdump -ni any udp port 8472` |
| Calico IPIP | `tcpdump -ni any 'ip proto 4'` |
| Calico VXLAN | `tcpdump -ni any udp port 4789` |
| Cilium VXLAN 默认 | `tcpdump -ni any udp port 8472` |
| 你的 Cilium VXLAN | `tcpdump -ni any udp port 8473` |
| Native Routing | `tcpdump -ni eth0 host <PodIP>` |

例如你的 Cilium 测试环境，可以打开三个终端分别执行：

**终端一：观察 Pod 原始 IP 数据包**

```bash
tcpdump -ni cilium_vxlan host <目标PodIP>
```

**终端二：观察物理网络中的 VXLAN 封装包**

```bash
tcpdump -ni eth0 -vv 'udp port 8473'
```

将 eth0 替换成实际物理网卡名称。使用自定义 VXLAN 端口时，tcpdump 不一定自动识别内层协议。

**终端三：从源 Pod 发起请求**

```bash
kubectl exec -it <源Pod> -- ping <目标PodIP>
```

通过这个实验，可以直观理解原始 Pod 数据包如何经过 VXLAN 封装，并通过物理网络传输。

---

## 48. Kubernetes 网络异常排查流程图

![图 42：Kubernetes 网络分层故障排查思路](images/fig-42.png)

*图 42：Kubernetes 网络分层故障排查思路。*

---

# 第九部分：学习规划及知识点总结

## 49. 推荐学习顺序

### Kubernetes 网络学习清单

六个阶段 · 35 个核心知识点

#### 阶段一：Linux 网络基础

- [ ] Network Namespace
- [ ] veth Pair
- [ ] Linux Bridge
- [ ] ARP、FDB、Neighbor
- [ ] IP 路由、策略路由
- [ ] CIDR、子网掩码、MTU

#### 阶段二：网络转发技术

- [ ] Underlay / Overlay
- [ ] VXLAN 封装与解封装
- [ ] IPIP 隧道
- [ ] BGP 原理与路由传播
- [ ] Netfilter、iptables、nftables
- [ ] SNAT、DNAT、Conntrack

#### 阶段三：Kubernetes 网络基础

- [ ] CNI 接口规范
- [ ] containerd 创建 Pod 网络的过程
- [ ] IPAM 地址分配
- [ ] Service 与 EndpointSlice
- [ ] kube-proxy 工作原理
- [ ] CoreDNS 与 NetworkPolicy

#### 阶段四：Flannel 原理

- [ ] flanneld 与 subnet.env
- [ ] bridge CNI 与 host-local
- [ ] 同节点 Pod 通信
- [ ] VXLAN 路由、Neighbor 和 FDB
- [ ] host-gw 模式

#### 阶段五：Calico 原理

- [ ] Felix、BIRD、Typha
- [ ] IPPool 与 Block
- [ ] BGP Full Mesh / Route Reflector
- [ ] IPIP、VXLAN、CrossSubnet
- [ ] iptables / nftables / eBPF 数据面

#### 阶段六：Cilium 原理

- [ ] eBPF Hook、Verifier、BPF Map
- [ ] Agent、Operator 与 Endpoint
- [ ] Security Identity
- [ ] VXLAN / Native Routing
- [ ] Service LB 与 kube-proxy replacement
- [ ] Hubble 网络观测
- [ ] eBPF 网络排查与性能分析

## 50. 常见面试问题

| 面试问题 | 核心回答关键词 |
|---|---|
| Pod 为什么可以使用独立 IP？ | Network Namespace、CNI、IPAM |
| 同一个 Pod 为什么可以 localhost 通信？ | 共享网络 Namespace |
| veth Pair 是什么？ | 成对虚拟网络设备 |
| Bridge 和 Router 有什么区别？ | 二层 MAC 转发、三层 IP 路由 |
| VXLAN 为什么能够实现跨节点通信？ | VTEP、UDP、隧道封装 |
| BGP 和 VXLAN 有什么区别？ | 路由控制面、隧道数据面 |
| Flannel 如何实现跨节点通信？ | 路由、Neighbor、FDB、VXLAN |
| Flannel host-gw 有什么限制？ | 节点直接二层可达 |
| Calico 为什么不需要网桥？ | 独立 veth、宿主机三层路由 |
| Calico 为什么使用 /32？ | 独立 Endpoint 路由、代理 ARP |
| Calico BGP 不通有什么影响？ | 路由传播及收敛异常 |
| Calico IPIP 和 VXLAN 区别？ | 封装方式、开销、路由维护 |
| Cilium 为什么使用 eBPF？ | 可编程内核数据面 |
| Cilium 的 BPF Map 保存什么？ | Endpoint、Identity、Policy、LB、CT |
| Cilium 是否必须使用 VXLAN？ | 否，支持 Native Routing 等 |
| Cilium 是否完全替代 iptables？ | 不一定，取决于配置 |
| Cilium 如何替代 kube-proxy？ | Socket LB、TC、BPF LB Map |
| Hubble 如何观察网络？ | Cilium 数据面观测事件 |
| Pod 访问外部为什么需要 SNAT？ | 解决源地址及回程路由问题 |
| 为什么 CNI 迁移需要重建 Pod？ | 已有 Pod 的网络接口由旧 CNI 创建 |

---

## 51. 官方学习资料

| 资料 | 推荐学习内容 |
|---|---|
| [Kubernetes 网络模型](https://kubernetes.io/docs/concepts/services-networking/) | Kubernetes 网络基础 |
| [CNI Specification](https://github.com/containernetworking/cni) | CNI 接口规范 |
| [Flannel GitHub](https://github.com/flannel-io/flannel) | Flannel 实现 |
| [Flannel Backends](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md) | VXLAN、host-gw |
| [Flannel CNI Plugin](https://github.com/flannel-io/cni-plugin) | Pod 网络初始化 |
| [Calico Component Architecture](https://docs.tigera.io/calico/latest/reference/architecture/overview) | Felix、BIRD、Typha |
| [Calico Data Path](https://docs.tigera.io/calico/latest/reference/architecture/data-path) | Calico 网络转发 |
| [Calico Overlay Networking](https://docs.tigera.io/calico/latest/networking/configuring/vxlan-ipip) | IPIP、VXLAN |
| [Cilium Routing](https://docs.cilium.io/en/stable/network/concepts/routing/) | 隧道及直接路由 |
| [Cilium eBPF Datapath](https://docs.cilium.io/en/stable/network/ebpf/) | Cilium 内核数据面 |
| [Cilium IPAM](https://docs.cilium.io/en/stable/network/concepts/ipam/) | IP 地址管理 |
| [Cilium kube-proxy Replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/) | eBPF Service 转发 |
| [eBPF 官方网站](https://ebpf.io/) | eBPF 基础原理 |

---

## 最终总结

学习这三个网络插件，可以把它们抽象为四个共同的核心问题。

![三种 CNI 的四个核心问题](images/final-summary.png)

| 核心问题 | 说明 |
|---|---|
| IPAM | Pod IP 怎么分配？ |
| Routing | 数据包怎么到达目标？ |
| Policy | 哪些流量允许通过？ |
| Observability | 如何观察网络运行状态？ |

**Flannel**

主要解决网络互通，通过 Linux Bridge、路由及隧道连接 Pod。

**Calico**

在网络互通基础上，加强三层路由、IPAM 和网络安全策略。

**Cilium**

通过 eBPF 构建可编程数据面，进一步整合网络、安全、负载均衡及可观测性。

对于你目前的技术学习方向，我建议重点深入 **Linux 网络协议栈、Calico BGP 路由机制，以及 Cilium eBPF 数据面**。

特别是亲自在宿主机上通过 `ip route`、`ip neigh`、`tc`、`bpftool` 和 `tcpdump` 观察一次完整的 Pod 跨节点通信过程。理解这些底层机制之后，不管后续使用 Flannel、Calico、Cilium，还是其他新的 CNI 网络插件，排查问题的基本思路都是相通的。

本文中的 IP 地址、部分路由输出及数据路径图是用于教学的简化示例。实际路径可能受到内核版本、网络策略、Host Routing、Socket LB、隧道及加密配置影响，不应将示例配置直接应用到生产集群。
