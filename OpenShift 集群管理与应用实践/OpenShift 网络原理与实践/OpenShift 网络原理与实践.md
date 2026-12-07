# <img src="images/emoji/openshift.png" style="width:2%"> OpenShift 网络原理与实践

## 文档目录

- [ OpenShift 网络原理与实践](#-openshift-网络原理与实践)
  - [文档目录](#文档目录)
  - [1. 文档说明](#1-文档说明)
  - [2. Service (svc) 资源对象](#2-service-svc-资源对象)
    - [2.2 service 资源对象的特性](#22-service-资源对象的特性)
    - [2.3 service 在 Kubernetes 中的底层实现](#23-service-在-kubernetes-中的底层实现)
    - [2.4 service 的 4 大类型](#24-service-的-4-大类型)
      - [2.4.1 **ClusterIP** 类型](#241-clusterip-类型)
      - [2.4.2 **NodePort** 类型](#242-nodeport-类型)
      - [2.4.3 **LoadBalancer** 类型](#243-loadbalancer-类型)
      - [2.4.4 **ExternalIPs** 类型](#244-externalips-类型)
    - [2.5 service 与 pod 的关联方式](#25-service-与-pod-的关联方式)
    - [2.6 service 与服务发现](#26-service-与服务发现)
    - [2.7 service 与实现跨节点通信的 CNI 插件的关系](#27-service-与实现跨节点通信的-cni-插件的关系)
      - [2.7.1 OCP3 中的实现方法](#271-ocp3-中的实现方法)
      - [2.7.2 OCP4 中的实现方法](#272-ocp4-中的实现方法)
  - [3. Route 资源对象](#3-route-资源对象)
    - [3.1 流量转发原理](#31-流量转发原理)
    - [3.2 HAProxy 支持的流量类型](#32-haproxy-支持的流量类型)
    - [3.3 Route 与 MetalLB 支持的流量类型](#33-route-与-metallb-支持的流量类型)
    - [3.4 Route 与 Ingress 的大一统](#34-route-与-ingress-的大一统)
      - [3.4.1 核心差异对比](#341-核心差异对比)
      - [3.4.2 选型决策说明](#342-选型决策说明)
      - [3.4.3 关键细节](#343-关键细节)
  - [4. 容器网络接口规范（CNI specification）](#4-容器网络接口规范cni-specification)
    - [4.1 CNI 规范本身解决的核心问题](#41-cni-规范本身解决的核心问题)
    - [4.2 跨节点通信是 CNI 插件的实现层问题](#42-跨节点通信是-cni-插件的实现层问题)
  - [5. CNI 如何工作？](#5-cni-如何工作)
    - [5.1 CNI 请求的生命周期遵循特定的顺序](#51-cni-请求的生命周期遵循特定的顺序)
    - [🧬 5.2 **CRI、CNI 与 CNI 插件之间的调用时序图**](#-52-cricni-与-cni-插件之间的调用时序图)
    - [5.3 **OVN-Kubernetes 调用时序说明**](#53-ovn-kubernetes-调用时序说明)
  - [6. OVN-Kubernetes CNI 组件状态](#6-ovn-kubernetes-cni-组件状态)
  - [7. **Pod \& KubeVirt 虚拟机多网口实现：Multus CNI 元插件  + CNI 插件**](#7-pod--kubevirt-虚拟机多网口实现multus-cni-元插件---cni-插件)
    - [7.1 Multus CNI 基础概述](#71-multus-cni-基础概述)
    - [7.2 CNI 插件：Macvlan 与 IPvlan 原理对比](#72-cni-插件macvlan-与-ipvlan-原理对比)
    - [7.3 CNI 插件：OVN-Kubernetes ](#73-cni-插件ovn-kubernetes-)
    - [7.4 Kubernetes NMstate Operator ](#74-kubernetes-nmstate-operator-)
    - [7.5 NetworkAttachmentDefinition (NAD) 资源：网络附加定义](#75-networkattachmentdefinition-nad-资源网络附加定义)
    - [7.6 KubeVirt 虚拟机的网络模式 ](#76-kubevirt-虚拟机的网络模式-)
    - [7.7 UserDefinedNetwork (UDN) 资源：用户定义网络](#77-userdefinednetwork-udn-资源用户定义网络)
    - [⚗️ 7.8 KubeVirt 虚拟机组网方式分析](#️-78-kubevirt-虚拟机组网方式分析)
      - [7.8.1 1️⃣ 虚拟机视角下 3 种组网模式可供选择](#781-1️⃣-虚拟机视角下-3-种组网模式可供选择)
      - [7.8.2 2️⃣ 模式 3 中附加网卡类型可采用以下多种方式](#782-2️⃣-模式-3-中附加网卡类型可采用以下多种方式)
      - [7.8.3 3️⃣ 模式 3 的网络流量路径](#783-3️⃣-模式-3-的网络流量路径)
      - [7.8.4 4️⃣ 模式 3 的默认 Pod 网络 + OVN-Kubernetes localnet 附加网络 **拓扑示意**](#784-4️⃣-模式-3-的默认-pod-网络--ovn-kubernetes-localnet-附加网络-拓扑示意)
      - [7.8.5 5️⃣ 模式 3 的默认 Pod 网络 + OVN-Kubernetes localnet 附加网络 **网络接口示意**：可参考上图中的网络接口名称](#785-5️⃣-模式-3-的默认-pod-网络--ovn-kubernetes-localnet-附加网络-网络接口示意可参考上图中的网络接口名称)
      - [7.8.6 6️⃣ 模式 2 中采用 CUDN 的 **L2 拓扑**：同一广播域中跨节点虚拟机的通信（东西向流量）](#786-6️⃣-模式-2-中采用-cudn-的-l2-拓扑同一广播域中跨节点虚拟机的通信东西向流量)
      - [7.8.7 7️⃣ 模式 2 中采用 CUDN 的 **L3 拓扑**：不同广播域中跨节点虚拟机的通信（东西向流量）](#787-7️⃣-模式-2-中采用-cudn-的-l3-拓扑不同广播域中跨节点虚拟机的通信东西向流量)
      - [7.8.8 8️⃣ 模式 2 中采用 CUDN 的 **L3 拓扑**：虚拟机访问集群外部（南北向流量）](#788-8️⃣-模式-2-中采用-cudn-的-l3-拓扑虚拟机访问集群外部南北向流量)
    - [🌾 7.9 总结：OVN 逻辑对象全览表](#-79-总结ovn-逻辑对象全览表)
  - [🔥 8. OpenShift 集群网络类型](#-8-openshift-集群网络类型)
  - [9. OpenShift 网络策略限制流量访问](#9-openshift-网络策略限制流量访问)
  - [参考链接](#参考链接)

## 1. 文档说明

- 此文档基于 OpenShift 4.18 集群撰写及测试
- 此文档包含 Pod 网络模式，也包含 KubeVirt 虚拟机的网络模式（后文简称 “虚拟机”）

## 2. Service (svc) 资源对象

### 2.2 service 资源对象的特性

- 由于 pod 经常因某些故障而重启，每次重启后其 IP 地址都将改变，因此使用 service 将一个或一组相同的 pod 进行关联。
- service 为 pod 提供统一的入口 IP 地址，该入口地址默认为 service 的虚拟 IP 地址（`ClusterIP`）。
- service 提供反向代理与负载均衡的功能，默认以 `Round Robin` 轮询的方式将流量转发至 pod。  

### 2.3 service 在 Kubernetes 中的底层实现

- service 提供三种代理模式：
  - **userspace：**
    - 早期的代理模式，由于性能较差该模式已废弃不再使用。
  - **iptables：**
    - OpenShift 当前默认的代理模式
    - 但是，该模式只能支持简单的负载均衡能力，若需实现复杂的负载均衡算法需引入其他方式。
  - **ipvs：**
    - 该模式自 `Kubernetes v1.11` 版本开始已达到 GA（一般可用性）水平，并在之后的版本中成为默认的 service 代理模式。
    - Kubernetes 既可使用 iptables 实现流量的转发规则，也可使用 ipvs 实现流量的负载均衡能力。
- service 资源由 `kube-proxy` 组件实现，其虚拟 IP 地址存在于每个节点的 iptables NAT 表中，使用 `iptables -t nat -nvL` 命令即可查看指定的 ClusterIP。
- 因此，目前开源社区使用 `eBPF` 技术为基础，开发的 `Cilium` CNI 插件可不使用 service 以实现其功能，在流量转发方面性能得到极大的提升。
- OCP3 中的 service 网段与 pod 网段的定义示意：

  ![OCP3-network-plugin](images/ocp3-network-plugin.jpg)

- OCP4 中的 service 网段与 pod 网段的定义示意：使用 **OVN-Kubernetes** 插件

  ![ocp4.18-network-poerator-pod_sdn-svc_sdn](images/ocp4.18-network-operator-pod_sdn-svc_sdn.png)

  ![service-and-pod-sdn](images/service-and-pod-sdn.png)

### 2.4 service 的 4 大类型

#### 2.4.1 **ClusterIP** 类型

为 service 分配⼀个内部 IP 地址，且该地址只能从集群内部访问。

#### 2.4.2 **NodePort** 类型

在节点 IP 地址的端⼝上公开服务，端⼝在所有集群节点上公开，每个节点将流量重定向到服务的端点（pod）。

![service-nodeport-type](images/service-nodeport-type.png)

```yaml
# NodePort 类型
apiVersion: v1
kind: Service
metadata:
  name: database
  namespace: prod2
spec:
  type: NodePort    #service 类型指定
  selector:
    vmtype: linux
  ports:
    - protocol: TCP
      port: 3306
      targetPort: 3306
      nodePort: 30336
      #nodePort 参数提供端⼝号，OpenShift 必须在所有集群节点上开放这个端⼝。
      #所选的端⼝必须在所有节点上可⽤，并处于 30000 到 32767 范围内。若不提供 nodePort 参数，OpenShift 会选择⼀个可⽤的端⼝。
```

虽然 NodePort 服务类型可以⽤于 TCP 和 UDP 流量，但红帽不建议这样做，原因如下：

- 必须在集群外部公开集群节点的 IP 地址。节点 IP 暴露存在安全⻛险。
- ⽆法选择默认范围（30000 到 32767）以外的端⼝。
- 在云环境中，集群节点的 IP 地址可能不是永久的。例如，云基础架构可能会添加或删除节点，以使集群适应负载。
- NodePort 服务可能需要额外的⽹络配置，以启⽤对端⼝的外部访问。

💥 使用 NodePort 类型 service 的资源定义文件更改后再创建 ClusterIP 类型 service 时，需删除其中的 `spec.externalTrafficPolicy` 字段，否则创建失败！
  
![change-service-type-error](images/change-service-type-error.jpg)

#### 2.4.3 **LoadBalancer** 类型

指示 Kubernetes 与运⾏集群的云提供程序交互，置备负载平衡器，并为应⽤提供可从外部访问的 IP 地址。这种类型构建在 NodePort 类型之上，其通过云供应商提供的负载均衡器将服务暴露到集群外部，因此 LoadBalancer 一样具有 NodePort 和 ClusterIP。而在裸金属环境中使用 **MetalLB Operator** 来实现这种服务类型。<br>

🧬 MetalLB 的工作原理：

- 预先安装 MetalLB Operator，该 operator 将创建 metallb-system 项目。
- 该项目中运行的 Pod 如下所示：

  ![metallb-system-pods-controller-speaker](images/metallb-system-pods-controller-speaker.png)

- MetalLB 的 L2 ARP 模式中，必须保证 MetalLB Operator 分配的地址池 IP 地址和宿主机节点的 IP 地址在同一个二层网络中。如上图，宿主机节点的 br-ex 网口 IP 为 192.168.50.X/24，因此，MetalLB 分配的地址池也在此二层网络中，从集群外部即可访问此二层网络。
- Controller Pod 分配的地址池中 VIP 的 ARP 应答由 Speaker Pod 完成，具体的工作机制如下：
  - 选主（Leader Election）：在每个节点上都运行着 Speaker Pod。为了避免多个节点同时抢答同一个 VIP 导致网络冲突，Speaker 之间会进行选举。针对某个特定的 Service VIP，只会有一个节点的 Speaker Pod 成为 Leader（主节点）。
  - 接管网卡与响应 ARP：选出的 Leader Speaker Pod 会通过底层网络驱动（通常是直接操作宿主机的内核网络栈或 eBPF）接管该 VIP。当局域网内的客户端发送 ARP 请求（询问“谁是 192.168.1.240？”）时，只有这个 Leader 节点上的 Speaker 会响应，并将自己宿主机的 MAC 地址作为应答发回。
  - 引导流量：客户端收到 ARP 应答后，就会将发往该 VIP 的流量直接发送到 Leader 节点的 MAC 地址上。随后，节点上的 OVN-Kubernetes（或其他 CNI）接管流量，将其转发给后端的 Pod。
  - 因此，在整个 L2 ARP 模式中，Controller 只负责 “发牌”（分配 IP），而真正的网络宣告和 ARP 应答工作，全权交由 Speaker Pod 来执行。

MetalLB 中的多个自定义资源（CR）：

```bash
$ oc project metallb-system
#切换至 metallb-system 项目

$ oc get metallb
NAME      AGE
metallb   5d
#MetalLB Operator 部署的 MetalLB 实例

$ oc get ipaddresspool    #查看
NAME                        AUTO ASSIGN   ...   ADDRESSES
gls-metallb-ipaddresspool   true          ...   [“192.168.50.20-192.168.50.40”]
#MetalLB 的 IP 地址池包含 192.168.50.20 到 192.168.50.40 范围内的地址

$ oc get l2advertisement
NAME                          IPADDRESSPOOLS                  ...
gls-metallb-l2advertisement   [“gls-metallb-ipaddresspool”]   ...
#MetalLB 为 gls-metallb-ipaddresspool IP 地址池中的负载平衡器 IP 地址创建第 2 层公告
```

MetalLB 的使用示例：SSH over LoadBalancer 实现外部登录虚拟机 + 外部访问虚拟机中的 MySQL 数据库

![metallb-svc-and-ssh-over-loadbalancer](images/metallb-svc-and-ssh-over-loadbalancer.png)

#### 2.4.4 **ExternalIPs** 类型

将服务映射到 DNS 名称

![K8s-service-type](images/K8s-service-type.jpg)

### 2.5 service 与 pod 的关联方式

service 通过 `selector` 与具有相同 `label` 的 pod 关联，将固定的 IP 地址与 pod 解耦，提高 pod 部署的灵活性，OCP 可根据 scheduler 调度器将 pod 部署至不同的 node 节点上，根据 ReplicationController (OCP3) 或 Deployment (OCP4) 部署相应副本数量的 pod，保证 pod 的服务高可用，此类 pod 应用一般为无状态类型服务。

![ocp-service-selector-match-pod-label](images/ocp-service-selector-match-pod-label.jpg)

> 💥 无论 OCP 集群使用 `ovs-subnet` 或 `ovs-multitenent` 类型的 SDN 插件，同一项目的 pod 间可直接通信，无需使用 service！

### 2.6 service 与服务发现

service 作为前端 pod 访问后端 pod 的入口点，实现服务发现。服务发现的实现方式如下：

1️⃣ **service 环境变量：**

- 前端应用 pod 使用后端应用的 `service 环境变量` 来发现后端应用 pod
- 对于项目内的每个 service，将自动定义环境变量，并注入到同一项目中的所有 pod 中。
- service 环境变量的服务发现方式：
  - *svc_name*_SERVICE_HOST：service 的 IP 地址
  - *svc_name*_SERVICE_PORT：service 的 TCP 端口号

  > 💥 使用 service 环境变量实现服务发现时，必须先创建后端 service，再创建启动前端 pod，才能实现后端 service 环境变量的注入。

2️⃣ **SkyDNS（OCP4 中已淘汰）：**

- OCP3 中通过 `SkyDNS` 的 `SRV 记录` 实现前端应用对后端应用的服务发现。
- `SkyDNS` 服务发现方式：
  - SkyDNS 进程集成于 OpenShift master 与 node 进程中，无需进一步额外配置。
  - SkyDNS 将每个 service 动态分配一个 `FQDN` 格式的 `SRV 记录`：*svc_name*.*project_name*.svc.cluster.local

   > ✅ 在 pod 中使用 DNS 查询来实现服务发现，可在 pod 启动后再查找相应的 service。

3️⃣ **CoreDNS（主流方式）：**

- OCP4 中通过名为 dns 的 `ClusterOperator` 部署 `CoreDNS`，CoreDNS 是 CNCF 毕业的成熟的云原生领域域名解析系统。
- 集群中各个 pod 可通过其 `/etc/resolv.conf` 中的 nameserver 实现服务发现，其中 nameserver 的 IP 地址为 CoreDNS pod 的 `service IP`。
- 每个 pod 都可通过 CoreDNS 查询动态分配的 service 与 `FQDN` 格式的 `SRV 记录`，每条 SRV 记录中的 FQDN 对应一条 A 记录，而 A 记录中的 IP 地址即为一组 pod 的 service IP。其中 SRV 记录的 FQDN 格式为 *svc_name*.*project_name*.svc.cluster.local。通过这种方式不同 pod 间可发现其他 pod 中的服务。以下示例为 web-server pod 可通过 DNS 查询发现 gcw 应用的 service IP：

  ![ocp4-coredns-service-discovery-demo](images/ocp4-coredns-service-discovery-demo.png)

  ![coredns-pod-resolv-2](images/coredns-pod-resolv-2.png)

### 2.7 service 与实现跨节点通信的 CNI 插件的关系

- service 的虚拟 IP 地址与 pod 的 IP 地址面向 OCP 集群内部，OCP 集群外部不可访问，若使外部能够访问，需要使用 `route` 资源进行暴露。

#### 2.7.1 OCP3 中的实现方法

- OCP3 中建议将 service 整合入 DeploymentConfig 中，而 Kubernetes 中建议将 service 定义在 Deployment 中。
- 💥 service 从逻辑层面解决了 service 与 pod 间的网络通信问题，而 pod 与 pod 间的跨节点间通信必须使用 CNI 插件加以解决。
- OCP3 中默认使用 `OVS` 作为 SDN 插件，其共有 3 种工作类型，包括 `ovs-subnet`、`ovs-multitenent` 与 `ovs-networkpolicy`。
- 其中 ovs-subnet 将所有项目的 pod 置于扁平化（flat）网络中，彼此之间均能通信。
- ovs-multitenant 使用 `VNID` 实现不同项目间的 pod 二层隔离，其使用 VXLAN 隧道打通 pod 间在各节点之间的联系。
- 🚀 OCP3 OVS 网络拓扑示意：

  ![OCP3-ovs-1](images/ocp3-ovs-1.png)

  ![OCP3-ovs-2](images/ocp3-ovs-2.png)
  
- OCP3 同一节点上 pod 间的通信示意：

  ![OCP3-ovs-3](images/ocp3-ovs-3.png)

- 🚀 OCP3 OVS 流表分析示意：

  ![OCP3-ovs-openflow-1](images/ocp3-ovs-openflow-1.jpg)
  
- 🚀 OCP3 中访问使用 `NodePort` service 类型的 pod 跨节点流量分析：
  以下为 iptables NAT 表与 OVS 流表部分条目，并且 OCP3 集群使用 ovs-subnet SDN 插件，无 `networkpolicy` 策略存在。

  ![NodePort-service-iptables-nat-ovs-analyze](images/NodePort-service-iptables-nat-ovs-analyze.jpg)

#### 2.7.2 OCP4 中的实现方法

- OCP4 中的 SDN 插件版本演进关键时间线：
  - OpenShift 4.11 默认地位确立：从 4.11 版本开始，OVN-Kubernetes 成为新安装集群的默认网络插件。
  - OpenShift 4.14 正式弃用：OpenShift SDN 从 4.14 版本起被正式标记为弃用（Deprecated），但现有集群仍可继续使用。
  - OpenShift 4.15 新安装通道关闭：从 4.15 开始，OpenShift SDN 不再是新安装时可选的网络插件，这意味着新集群只能选择 OVN-Kubernetes。
  - **OpenShift 4.17 彻底移除**：OpenShift SDN 在 4.17 版本中被完全删除，不再受支持。因此，任何仍在使用 OpenShift SDN 的集群，必须在升级到 4.17 之前完成迁移。
- OCP4 中可同时使用 `Multus CNI` 元插件调用其他 CNI 插件使单 pod 同时具备多个网口，以同时满足集群的网络流量与需要较高网络性能的业务流量。
- 可参考官方文档 [Understanding multiple networks](https://docs.openshift.com/container-platform/4.6/networking/multiple_networks/understanding-multiple-networks.html)

## 3. Route 资源对象

### 3.1 流量转发原理
  
- 中文名称：路由
- Service 除了可将流量负载转发至端点（endpoint）Pod 内，还能实现前后端多个不同 Pod 间的通信。
- **在 OpenShift 的 Route 转发过程中，Router Pod（底层为 HAProxy）中的 Controller 逻辑进程（openshift-router 进程）会直接监听 Route 和 Service 的 Endpoints/EndpointSlices。它会将后端 Pod 的 IP 和端口动态写入 HAProxy 的配置文件，然后直接向 Pod IP 发起连接。流量完全绕过了 Service 的 ClusterIP。Service 在这里仅作为 Route 关联后端 Pod 集合的逻辑标签和声明式绑定（通过 Endpoints 提供真实的 Pod 列表），不参与实际的数据转发。**
- OCP3 集群外部对内部 pod 的访问默认需要使用 default 项目的 Router Pod 来实现；OCP4 集群使用 openshift-ingress 项目的 router-default-xxxx Pod 来实现。
- OCP3 或 OCP4 集群外部通过泛域名解析（wildcard）指向特定 Router Pod 所在节点（比如 infra 节点），这些 Pod 与 infra 节点使用相同网络命名空间。在整个集群前端可加负载均衡与高可用系统。
- **Router 路由原理架构示例：**

  ![route-service-pod-to internal](images/route-service-pod-to-internal.png)

  ![ocp-ingress-controller-arch](images/ocp-ingress-controller-arch.png)

### 3.2 HAProxy 支持的流量类型

- HAProxy 是双模负载均衡器，模式决定它工作在哪一层。
- HAProxy **同时支持 L4（TCP）模式 和 L7（HTTP/HTTPS）模式**。
- **mode tcp** 做四层转发：
  - **不解析应用层协议，只看 TCP 流。**
  - 可以转发任意 TCP 流量：数据库、Redis、SSH、自定义私有 TCP 协议
  - 搭配 `tcp-request inspect-delay` + `ssl-fetch-sni` 就可以实现 **SNI 透传（SNI 路由）**
  - 👉 HAProxy 只读取 TLS 握手包里面明文的 SNI 字段，**不做 TLS 解密**，然后把整条 TCP 流原封不动转发给后端，这就是四层 SNI passthrough。
- **mode http** 做七层 HTTP 解析：
  - 解析 HTTP 协议：Host、Path、Header、Cookie
  - 只能处理 HTTP/HTTPS（TLS 之后的 HTTP）
  - 这就是 OpenShift Route 默认使用的模式，对应 `haproxy` 里的 7 层规则，读取 Host，转发到后端 Pod IP。
  - ✅ 可以做 Edge TLS 终结（在 HAProxy/router 上解密证书）

### 3.3 Route 与 MetalLB 支持的流量类型

OpenShift 中 Route / Ingress（HAProxy router）支持的类型：

- [x] **Edge 边缘加密**：mode http，HAProxy 在本机解密 TLS（L7），后端明文 HTTP。
- [x] **Reencrypt 重加密**：mode http，HAProxy 解密 + 再加密转发给后端 HTTPS（L7）。
- [x] **Passthrough 透传**：**mode tcp + SNI 匹配**，HAProxy 不解密 TLS，原始 TCP 流直接转给 Pod（L4）。

  > ✅ 适用：Passthrough Route 就是用 HAProxy 的 TCP 模式实现的，专门给非 HTTP 的 TLS 流量，或者需要端到端加密的场景。
  > ❌ 限制：**必须带 SNI**；纯 TCP、UDP、无 SNI 的加密流量，Route 无能为力，HAProxy router 是 L7 网关，没法通用四层转发。

Route 资源本身 **只设计给 HTTP/HTTPS**，所以 Passthrough Route 虽然走 TLS TCP，但它依然是 Route 对象；**完全无 TLS 的裸 TCP 流量，不能用 Route，这时候才用 Service + MetalLB/NodePort**。

三种类型总结如下：

- [x] 1️⃣ HTTP/HTTPS → Route / Ingress
- [x] 2️⃣ 带 SNI 的 TLS 协议 → Route Passthrough
- [x] 3️⃣ 剩下所有普通 TCP/UDP、无 SNI 协议 → LoadBalancer（MetalLB） / NodePort / ExternalIP

MetalLB **不是网关 / 代理**，它只是 **LoadBalancer 类型 Service 的 IP 分配器 + 宣告器**：

- 工作在 L2（ARP）或者 BGP 模式，给 `spec.type: LoadBalancer` 的 Service 分配一个外部 VIP。
- 流量模型：外部 IP → 集群节点 → Service（iptables/IPVS） → 后端 Pod
- **四层直通，不解析协议**：TCP、UDP 都支持，MySQL、Redis、SFTP、游戏二进制协议都可以。
- 适用场景：**每个服务独立一个对外 VIP**，一个 VIP 对应一个后端业务。

> 对比 Route：Route 是 **共享统一入口（router 的 VIP），按域名 SNI 多路复用**，多个服务共用 80/443；
> MetalLB 的 LoadBalancer Service：**一个服务一个独立 VIP**，端口可以任意（3306、6379 等），没法做域名复用。

| 流量类型 | 推荐方案 | 说明 |
| ----- | ----- | ----- |
| HTTP / HTTPS | Edge / Reencrypt Route / Ingress | 七层路由、证书托管、域名分流 |
| TLS 协议（带 SNI，非 HTTP）| Passthrough Route | router 只看 SNI，不解密，加密流直传 Pod |
| 普通 TCP、UDP，无 SNI（MySQL/Redis 等）| LoadBalancer + MetalLB | 四层直通，独立 VIP，裸机首选 |

### 3.4 Route 与 Ingress 的大一统

- OCP4 中名为 `ingress` 的 ClusterOperator 提供 `ingress controller`。Kubernetes 中的 Ingress 包含两个重要组件，分别为 Ingress Controller 与 Ingress，而在 OpenShift 中 Ingress Controller 对应为 HAProxy Router Pod，而 Ingress 对应为 Route。
- 在 OpenShift 中，Route 和 Ingress 共享同一个底层数据平面（基于 HAProxy 的 Ingress Controller），但 Route 是 OpenShift 原生的、功能更丰富的选择，而 Ingress 则是为了跨 Kubernetes 平台的可移植性而存在的。

#### 3.4.1 核心差异对比

| 维度 | OpenShift Route | Kubernetes Ingress |
| ----- | ----- | ----- |
| 平台归属 | OpenShift 专有资源，API 为 route.openshift.io/v1 | Kubernetes 标准资源，API 为 networking.k8s.io/v1 |
| 核心优势 | 原生集成，无需额外配置即可使用，功能更丰富 | 跨平台兼容性好，可以运行在任何标准Kubernetes集群上 |
| TLS支持 | 原生支持 Edge、Passthrough、Re-encrypt 三种模式，配置直观 | 仅原生支持 Edge 终结。实现 Re-encrypt 或 Passthrough 需要 OpenShift 特有的注解，破坏了可移植性 |
| 流量管理 | 通过 haproxy.router.openshift.io/* 注解，支持加权后端（金丝雀发布）、超时、连接数限制等高级功能 | 功能相对基础，复杂的流量管理通常需依赖 Ingress Controller 的特定注解，标准API支持有限。 |
| 路径路由 | 每个 Route 对象默认仅支持一个路径前缀，灵活性受限 | 原生支持基于路径的多规则路由，更为灵活。 |

#### 3.4.2 选型决策说明

优先选择 OpenShift Route 的场景：

- 工作负载仅在 OpenShift 上运行，或希望充分利用平台原生特性。
- 需要开箱即用的 TLS 高级模式（Passthrough 用于端到端加密，Re-encrypt 用于在路由器处检查流量后再加密转发）。
- 需要进行蓝绿部署或金丝雀发布，利用 Route 的加权后端功能轻松实现流量拆分。
- 希望通过注解快速实现超时调整、IP 白名单等细粒度流量控制。

优先选择 Kubernetes Ingress 的场景：

- 跨平台可移植性是首要考虑，应用清单（Manifests）或 Helm Charts 需要同时部署到 OpenShift 和其他 Kubernetes 发行版（如 EKS, GKE, AKS）。
- 使用的Helm Chart 或 Operator 自动生成 Ingress 资源，为避免修改上游 Chart，直接使用 Ingress 更为便捷。
- 路由规则非常复杂，需要原生支持基于路径的多规则路由（尽管 OpenShift 的 Ingress 最终会转换为多个 Route，但编写时更符合标准）。

#### 3.4.3 关键细节

在 OpenShift 中创建 Ingress 对象时，它并不会被直接处理。OpenShift 的 ingress-to-route 控制器会自动将其转换成一个或多个 Route 对象。这意味着，使用 Ingress 相当于在 Route 之上增加了一层 “翻译”，这将继承 Route 的所有限制，并额外承担这层转换带来的开销。因此，除非有明确的可移植性需求，否则在 OpenShift 上直接使用 Route 是更直接、更高效的选择。

## 4. 容器网络接口规范（CNI specification）

CNI 真正解决的核心问题：如何把一个容器（pod）"插" 进网络里。

### 4.1 CNI 规范本身解决的核心问题
  
CNI 只是一份接口规范（ADD / DEL / CHECK 命令 + JSON 网络配置 + IPAM 插件协议），它定义的是 runtime（kubelet/containerd）与网络插件之间的契约，而 **不规定网络如何实现**。对应的核心职责：

- [x] 接口创建：在容器 netns 里建网卡（通常是 veth pair，一端在容器、一端落在宿主网络）。
- [x] IPAM：给 pod 分配 IP 地址和路由（由独立的 IPAM 插件如 host-local、static 或 DHCP 完成）。
- [x] 连通性保证：让 pod 的流量能进入宿主机网络栈，并按规则转发。

跨节点通信不在 CNI 规范强制范围内 —— 规范只要求插件返回结果（interfaces、IPs、routes、dns），至于 pod 在 node2 上怎么找到 node1 上的 pod，是具体 CNI 插件的实现选型。

### 4.2 跨节点通信是 CNI 插件的实现层问题

**首先**，CNI 的重要职责是 IPAM、veth 接入、本机网桥/流表。

**其次**，CNI 插件要解决的通信问题：

- [x] pod ↔ 同节点 pod
- [x] pod ↔ 宿主机
- [x] pod ↔ Service/kubelet 的本地连通
- [x] pod ↔ 跨节点 pod

不同 CNI 插件对 "跨节点" 给出了不同的解决方案，这恰好说明它是 CNI 之上的设计选择：

| 插件 | 跨节点方案 |
| ----- | ----- |
| Flannel | VXLAN 覆盖网络（UDP 封装），节点间只要 IP 可达 |
| Calico | 默认 BGP 路由宣告（underlay），或 IPIP/VXLAN 模式 |
| OVN-Kubernetes | 基于 OVN 的逻辑交换机 + Geneve 隧道，逻辑拓扑与物理解耦 |

从 *OpenShift 4.12* 起默认 CNI 已是 *OVN-Kubernetes*（OpenShiftSDN 已废弃）。它的模型恰好能说明分层：

- **CNI 层（kubelet 调用）**：ovn-kubernetes 的 CNI 二进制把 pod 接口接入 OVN 逻辑交换机，分配 pod IP。
- **跨节点层**：OVN 控制器在每个节点建 Geneve 隧道，逻辑流量经隧道到目标节点，完全覆盖物理拓扑。
- **策略层**：NetworkPolicy 由 OVN ACL 实现 —— 这也是 CNI 之上附加的能力，同样不属于 CNI 规范。

## 5. CNI 如何工作？

CNI 通过容器引擎（如 CRI-O 或 Containerd）与 CNI 插件之间的交互来运行。容器引擎并不直接管理网络，而是当 Pod 被创建或删除时，调用 CNI 插件。

### 5.1 CNI 请求的生命周期遵循特定的顺序

1️⃣ 容器引擎为 Pod 创建一个网络命名空间。<br>
2️⃣ 引擎在 `/etc/cni/net.d/` 目录中识别 CNI 配置文件。<br>
3️⃣ 引擎会调用 CNI 插件，并传递特定的环境变量和 JSON 配置。<br>

### 🧬 5.2 **CRI、CNI 与 CNI 插件之间的调用时序图**

| 组件 | 代码归属（谁写的） | 运行时位置（在哪执行） |
| ----- | ----- | ----- |
| **skel** | CNI 官方库（`containernetworking/cni/pkg/skel`） | **编译进插件二进制**，随插件进程启动 |
| **cmdAdd** | 插件作者自己写的 | 插件进程内，被 skel 分发调用 |

关键点：Go 库没有独立进程。skel 是静态链接进 /opt/cni/bin/xxx 的 —— 所以用户看到的 "插件进程" 里其实跑着两部分代码：CNI 库提供的框架（skel）+ 插件自己的业务（cmdAdd）。

```mermaid
sequenceDiagram
    autonumber
    participant K as kubelet
    participant C as CRI (containerd + libcni)
    box rgb(235, 242, 250) 插件进程（一个二进制，含两套代码）
        participant S as skel 框架<br/>[代码归属: CNI库]
        participant P as cmdAdd 回调<br/>[代码归属: 插件]
    end
    participant I as IPAM 插件 (独立二进制)

    K->>C: RunPodSandbox(PodConfig)
    C->>C: 创建 netns，选择 /etc/cni/net.d/*.conflist

    Note over C,S: libcni 现拼 env（CNI_COMMAND=ADD）+ stdin JSON
    C->>S: execve fork 插件进程
    activate S

    rect rgb(255, 235, 235)
        Note over S: skel 阶段<br/>getCmdArgsFromEnv() 解析 env<br/>解析 stdin JSON + 版本协商<br/>（CNI 库代码，在插件进程内执行）
    end

    S->>P: 按 CNI_COMMAND 分发调用
    activate P

    rect rgb(235, 250, 235)
        Note over P: cmdAdd 阶段<br/>调 IPAM、建 veth、配接口<br/>（插件自己写的代码）
    end
    P->>I: ExecAdd（再次 fork，CNI 协议嵌套）
    I-->>P: IP 分配结果
    P-->>S: return types.Result
    deactivate P

    S-->>C: stdout 输出 result JSON
    deactivate S
    C-->>K: Sandbox Ready
```

### 5.3 **OVN-Kubernetes 调用时序说明**

OVN-Kubernetes 有个重要特点：**CNI 插件二进制（ovn-k8s-cni-overlay）本身不干活，它只是客户端** —— 解析 ADD 后通过 Unix socket 把请求转发给常驻的 ovnkube-node pod 里的 CNI Server（ovnkube-node 主进程里的一个 *goroutine*），它内部包含的 `setupInterface()` 与 `ConfigureOVS()` 均运行在特权模式中。`setupInterface()` 可创建 veth 对及配置 pod 网络命名空间；`ConfigureOVS()` 使用 external_ids 将主机侧 veth 接口添加到 br-int 集成网桥上，在特权模式中以 libovsdb 实现。

```plaintext
ovnkube-node pod 内的 goroutine (ConfigureOVS)
    │ libovsdb（OVSDB 协议客户端，纯 RPC，无任何特权语义）
    ▼ unix domain socket
/run/openvswitch/db.sock   ← hostPath，就是宿主机 ovsdb-server 监听的 socket
    ▼
宿主机的 ovsdb-server（也在同 pod 的 ovsdb-server 容器里跑，管理宿主机内核 OVS）
    ▼ 事务提交
宿主机的 br-int 增加 Port/Interface 记录（含 external_ids）
    ▼
ovs-vswitchd 用 netlink 在内核创建/绑定端口 → 宿主机上 ip link 能看到 veth
```

```mermaid
sequenceDiagram
    autonumber
    participant K as kubelet
    participant C as CRI-O (ocicni)
    box rgb(235, 242, 250) ovn-k8s-cni-overlay 插件进程<br/>（fork 几十毫秒即退出的短进程）
        participant S as skel 框架 [代码: CNI库]
        participant P as cmdAdd [代码: ovn-kubernetes]
    end
    participant N as ovnkube-node 常驻进程<br/>(CNI Server + OVS 配置)
    participant O as OVS / OVN 北向数据库

    K->>C: RunPodSandbox(PodConfig)
    C->>C: 创建 netns<br/>读 /etc/cni/net.d/10-ovn-kubernetes.conflist
    Note over C,S: ocicni 现拼 env: CNI_COMMAND=ADD<br/>CNI_CONTAINERID / CNI_NETNS / CNI_IFNAME / CNI_ARGS(K8S_POD_*)
    C->>S: execve fork 插件进程 (stdin = conflist JSON)
    activate S
    rect rgb(255,235,235)
        Note over S: skel 阶段：解析 env + stdin JSON<br/>确认动词 = ADD
    end
    S->>P: 分发调用
    activate P
    rect rgb(235,250,235)
        Note over P: cmdAdd 阶段（ovn-k8s-cni-overlay）<br/>不建任何接口！只读 conf 里的 socket 路径<br/>把 CNI 请求编码后经 Unix socket 转发
    end
    P->>N: Unix socket (宿主机 /var/run/ovn-kubernetes/cni/ovn-cni-server.sock)<br/>发送 CNIRequest{cmd=ADD, args}
    deactivate P
    deactivate S
    N->>O: 查 pod annotation 中预分配的 IP/MAC<br/>（由 ovnkube-master 分配）
    O-->>N: 10.244.1.5/24, MAC
    N->>N: 创建 veth pair，一端插 pod netns<br/>创建 OVS 端口并下发流表
    N-->>C: CNI 结果经 socket 原路返回<br/>(ips/routes/dns)
    C->>C: 解析 result JSON → 记录 sandbox 网络
    C-->>K: Sandbox Ready
    Note over K,N: ADD 语义落点总结：<br/>env 解析在 skel | 动词常量在 ocicni<br/>业务实现在 ovnkube-node（长进程），插件二进制只是代理
```

## 6. OVN-Kubernetes CNI 组件状态

与集群网络相关的 Operator：OCP4 集群提供 `Cluster Network Operator (CNO)` 配置集群网络，通过 CNO 加载与配置 CNI 插件。

```bash
$ oc get deployment/network-operator -n openshift-network-operator
#查看 CNO 部署的 deployment 与 pod
```

![ocp4-network-dns-ingress-operator](images/ocp4-network-dns-ingress-operator.png)

```bash
$ oc get clusteroperators network
#查看 network operator 状态

$ oc get network.config.openshift.io cluster -o yaml
$ oc get network.config/cluster -o yaml
# 以上命令等效
#查看集群部署的 pod SDN 与 service SDN 的网段范围

$ oc get node master01 -o yaml | grep node-subnets
    k8s.ovn.org/node-subnets: '{"default":["10.10.0.0/23"]}'
#master01 节点上 ovn-k8s-mp0 逻辑接口 IP 地址

$ oc get pods -n openshift-ovn-kubernetes
NAME                          READY    STATUS   ...
ovnkube-control-plane-5f...   2/2      Running  ...
ovnkube-control-plane-5f...   2/2      Running  ...
ovnkube-node-mdj5j            8/8      Running  ...
ovnkube-node-pqxqw            8/8      Running  ...
ovnkube-node-zj56j            8/8      Running  ...
#查看 OVN-Kubernetes 组件部署 Pod 状态
```

## 7. **Pod & KubeVirt 虚拟机多网口实现：Multus CNI 元插件 <img src="images/emoji/Multus.png" style="width:8%"> + CNI 插件**

说明：用于 KubeVirt 虚拟机的组网方式同样可适配用于 Pod。

### 7.1 Multus CNI 基础概述

在没有 Multus CNI 插件的场景中，集群中的 Pod 只能支持单个网络接口的 Pod 网络，集群管理流量与数据流量均使用此接口。而在一些对数据吞吐和延迟要求较高的场景中，这种方式不能满足需求。因此，可考虑在 Pod 上单独添加独立的网络接口以满足高性能、低延迟的要求，Multus CNI 插件（元插件）即可解决这种问题。

图示：Multus 元插件作用原理（Macvlan + SR-IOV）

![pod-with-multus](images/pod-with-multus.png)

![multus_sriov](images/OpenShift%20-%20%20Multus%20+%20SR-IOV.jpg)

OpenShift 中默认已集成 Multus CNI 插件与其他 CNI 插件，包括 bridge、host-device、macvlan、ipvlan 等，但若要使用 SR-IOV 功能必须安装 SR-IOV Operator。

图示：Multus CNI 插件由 Network Operator 安装部署

![multus-ownerrefences](images/multus-ownerrefences.png)

图示：集群节点预安装的多种 CNI 插件

![cni-network-addons](images/cni-network-addons.png)

```bash
$ for CRD in $(oc get crd | grep network | awk '{print $1}'); do echo "--- $CRD ---"; oc get crd $CRD -o yaml | grep -A4 ownerReferences; done
#查询各个 network CRD 的所属资源
```

### 7.2 CNI 插件：Macvlan 与 IPvlan 原理对比

**总体架构对比图：**

![macvlan-ipvlan-contrast-1](images/macvlan-ipvlan-contrast-1.png)

**数据流向对比图：**

![macvlan-ipvlan-contrast-2](images/macvlan-ipvlan-contrast-2.png)

**两者特性对比图：**

![macvlan-ipvlan-contrast-3](images/macvlan-ipvlan-contrast-3.png)

**选型决策对比：**

<center><img src="images/macvlan-ipvlan-contrast-4.png" style="width:50%"></center>

### 7.3 CNI 插件：OVN-Kubernetes <img src="images/emoji/ovn-inside-k8s.png" style="width:2%">

- 默认集群 Pod 网络：大二层覆盖网络
  - OVN ⽀持多个覆盖⽹络的概念，即虚拟 L2 ⽹络。Pod 和 Service ⽹络是 OVN 覆盖⽹络。可以创建覆盖⽹络，将 Pod 连接到其他⽹络。
  - **OVN-Kubernetes 的 L2 覆盖⽹络仅⽀持东西流量，这些⽹络上的 NIC ⽆法与集群外部通信。**
- 辅助⽹络的 Localnet 拓扑：
  - OVN-Kubernetes 还⽀持 **辅助⽹络的 localnet 拓扑**。此拓扑将辅助⽹络连接到物理⽹络，使 Pod 和虚拟机能够与集群外部的设备通信。但是，它需要在集群节点上对底层 Open vSwitch 系统进⾏额外配置。
  - 可以创建 Multus ⽹络附加定义（NAD）资源（后文介绍），⽤于创建额外的 OVN 覆盖⽹络，并将 Pod 和虚拟机连接⾄这些覆盖⽹络作为辅助⽹络。
  - localnet 拓扑需要⼀个⽹桥映射，将节点上的 OVS ⽹桥连接到物理⽹络接⼝。集群管理员可以使⽤ `NodeNetworkConfigurationPolicy` 资源来配置此⽹桥和映射。附加到 localnet ⽹络的虚拟机可以直接与物理⽹络上的外部设备通信。
  - **OVN-Kubernetes localnet 拓扑既⽀持东西向集群流量，也⽀持访问集群外部运⾏的服务。**

### 7.4 Kubernetes NMstate Operator <img src="images/emoji/nmstate.png" style="width:2%">

- **Kubernetes NMstate Operator** 在 OpenShift 集群中提供⼀个集中的声明式主机⽹络配置⼯具。此 operator 可以通过 `NodeNetworkConfigurationPolicy` (NNCP) 与 `NodeNetworkConfigurationEnactment` (NNCE) 资源报告集群中每个节点⽹络配置，验证配置语法，并在不重新启动节点的情况下应⽤⽹络配置更改。借助 NMState Operator，集群管理员可以配置额外的节点⽹络设备（如 Linux ⽹桥），并在⽹络附加定义中使⽤它们。NNCP 可直接定义创建指定的节点网络设备，无需手动提前创建。
- NMstate Operator 安装完毕后，集群管理员必须使⽤ **nmstate 名称** 来创建⼀个 NMState 实例，以在所有 OpenShift 节点上部署 NMState 控制器。
- NMState operator 提供了三个 API 资源来管理⽹络配置：
  - **NodeNetworkState**：
    - 节点网络状态（NNS）
    - 每个集群节点上都存在⼀个节点⽹络状态（NNS）资源，该资源会定期更新以包含该节点的⽹络状态。
  
      ```bash
      $ oc get nns/<node-name> -o yaml
      # 检查特定节点的当前网络状态
      ```

  - **NodeNetworkConfigurationPolicy**：
    - 节点网络配置策略（NNCP）

      ```bash
      $ oc get nncp <nncp-name> -o yaml
      #查看指定 NNCP 资源的详细信息
      ```

    - 描述了 OpenShift 节点的预期⽹络配置。集群管理员可以使⽤ NNCP 来创建和管理节点⽹络接⼝，例如声明 Linux ⽹桥、OVS 网桥等。
    - 默认情况下，NNCP 资源应⽤到集群中的所有节点。但是，可以在通过 NNCP 中包含具有相应标签的节点选择器（nodeSelector）来指定要将策略应⽤到哪些节点，例如仅应⽤到计算节点。
    - 1️⃣ 示例：**在节点 ens4 网络接口上配置 OVS ⽹桥的 NNCP**

      ```yaml
      # file: ovs-br0-network-nncp.yaml
      apiVersion: nmstate.io/v1
      kind: NodeNetworkConfigurationPolicy
      metadata:
        name: br0-ovs-bridge-policy 
      spec:
        nodeSelector:
          node-role.kubernetes.io/worker: "" 
        desiredState:
          interfaces:
          - name: br0-ovs
            description: OVS bridge with ens4 as a port
            type: ovs-bridge
            state: up
            bridge:
              #options: {}
              options:
                stp: true
              port:
              - name: ens4 
            ipv4:
              dhcp: true
              enabled: true

          ovn:
            bridge-mappings:           #将 localnet 定义的逻辑网络（br0-network）映射至 OVS br0 逻辑网桥上的 ens4 物理网口
            - bridge: br0-ovs
              localnet: br0-network    #网络名称标识，必须与 NAD 中的定义 spec.config.name 匹配！
              state: present
      ```

    - 2️⃣ 示例：**在节点 ens4 ⽹络接⼝上定义 Linux ⽹桥的 NNCP**

      ```yaml
      apiVersion: nmstate.io/v1
      kind: NodeNetworkConfigurationPolicy
      metadata:
        name: br1-policy 
      spec:
        nodeSelector:
          node-role.kubernetes.io/worker: ""
          #nodeSelector 指定将此策略应⽤到集群中的所有计算节点。如果未包含 nodeSelector 参数，策略会应⽤到集群中的所有节点。
        desiredState:
          interfaces:
          - name: br1 
            description: Linux bridge with ens4 as a port 
            type: linux-bridge 
            state: up
            ipv4:
              dhcp: true
              enabled: true
            bridge:
              options:
                stp:
                  enabled: false
              port:
              - name: ens4         
      ```

      ```bash
      ### 验证 NNCP 构建的 OVN 逻辑网络 ###
      [root@master01 ~]# ovs-vsctl get open_vswitch . external_ids:ovn-bridge-mappings    #OVS 侧：映射本身
      "br0-network:br0-ovs,physnet:br-ex"
      
      ```

    - 要从节点删除接⼝，必须修改或创建 NNCP，在 state 参数下将接⼝指定为 `absent`。接⼝状态设为 absent 时， 通过⽹桥或绑定接⼝配置的⽹络接⼝将置于 down 状态， 并且连接会丢失。
    - 如果删除⽹桥或绑定接⼝，则集群中之前附加或从属于该⽹桥或绑定接⼝的 **任何节点⽹络接⼝卡** 都将处于 down 状态，且⽆法访问。为避免失去与节点⽹络接⼝卡的连接，在同⼀策略中将节点⽹络接⼝卡配置为 up 状态，并配置 DHCP 或静态 IP 地址。此配置可确保在删除⽹桥或绑定接⼝后，节点⽹络接⼝卡仍然可以访问。

  - **NodeNetworkConfigurationEnactment**：
    - 节点网络配置实施（NNCE）

      ```bash
      $ oc get nnce <nnce-name> -o yaml
      #查看指定 NNCE 资源的详细信息
      ```

    - 将节点⽹络配置策略应⽤到集群时，NMState Operator 会为策略影响的 **每个集群节点** ⽣成⼀个 NodeNetworkConfigurationEnactment（NNCE）对象。NNCE 对象报告所应⽤策略的执⾏状态，并且包含由策略在各个节点上实施的定义设置。如果发⽣故障，节点将回滚到其之前的配置，⽽且 NNCE 提供了回溯数据来⽤于故障排除。

NMState operator 管理 OpenShift 集群中主机节点的⽹络配置。Multus CNI 管理 Kubernetes 集群中 Pod 的⽹络配置。Multus 可以与 NMState operator 搭配使⽤，后者提供了在集群节点上配置这些⽹络设备的声明⽅式。

### 7.5 NetworkAttachmentDefinition (NAD) 资源：网络附加定义

- 可以将虚拟机附加到同⼀命名空间中的任何 NAD。在 default 命名空间中创建的任何 NAD 都可供集群中的所有虚拟机使⽤。
- Pod 或虚拟机添加辅助网络接口的流程：
  - 定义 NNCP 资源，用以创建宿主机节点的逻辑网络设备。
  - NAD 定义与 NNCP 中的资源需要对应匹配
  - Multus CNI 插件使用 NAD 中的资源定义创建辅助网络接口
- 🧪 NAD 示例：**使⽤ OVN CNI 插件将虚拟机连接到 OVN-Kubernetes localnet 辅助⽹络**

  ```yaml
  # file: ovs-br0-network-nad.yaml
  apiVersion: k8s.cni.cncf.io/v1
  kind: NetworkAttachmentDefinition
  metadata:
    name: br0-network
    namespace: myvms
  spec:
    config: '{
      "cniVersion": "0.4.0",
      "name": "br0-network", 
      "type": "ovn-k8s-cni-overlay", 
      "netAttachDefName": "myvms/br0-network", 
      "topology": "localnet" 
  }'
  ```

  ```bash
  $ oc apply -f ovs-br0-network-nncp.yaml
  $ oc apply -f ovs-br0-network-nad.yaml

  $ oc get net-attach-def -n <vm-namespace>
  #查看指定项目中的网络附加定义状态
  ```

### 7.6 KubeVirt 虚拟机的网络模式 <img src="images/emoji/KubeVirt_icon.png" style="width:2%">

在 OpenShift 虚拟化中，虚拟机在 `virt-launcher pod` 内运⾏。由于虚拟机在 pod 内， 因此它们默认位于 pod ⽹络中。virt-launcher pod 从 pod ⽹络获取 IP 地址，管理虚拟机的⽹络流量，将⼊站流量重定向到虚拟机，并路由来⾃虚拟机的出站流量。这种集成意味着虚拟机之间以及虚拟机与容器集之间的通信均通过集群 SDN 实现。

在 OpenShift 虚拟化中，虚拟机默认连接到 pod ⽹络。因此，虚拟机可以与集群中的任何其他虚拟机或 pod 通信，即使它们位于不同的命名空间中也是如此。

图示：virt-launcher pod、VM service、endpoint 之间的关系

![virt-launcher-vmi-vm-service](images/virt-launcher-vmi-vm-service.png)

### 7.7 UserDefinedNetwork (UDN) 资源：用户定义网络

UDN 所在命名空间的要求：

- 要使⽤⼾能够在其命名空间中创建 UDN，必须先为 UDN 准备好相应的命名空间。
- 此命名空间必须存在 `k8s.ovn.org/primary-user-defined-network` 标签（label）才能用于创建 UDN。
- ⽆法将 UDN 标签添加到现有命名空间，OpenShift 管理员必须创建⼀个带有标签的命名空间。如果⽬标命名空间没有 UDN 标签，则创建 UDN 的操作将失败。

UDN 实现主要网络接口：

- 从 Web 控制台，只能为每个命名空间创建⼀个 UDN，OpenShift 会将该 UDN ⽤作 Pod 和虚拟机的 **主要⽹络接⼝**（primary）。
- 当命名空间上设置 UDN 标签时，必须创建相应的 UDN。在创建 UDN 之前，OpenShift ⽆法在命名空间中创建任何 Pod 或虚拟机。
- 创建带有 UDN 标签的命名空间后，该命名空间中的 Pod 和虚拟机不再使⽤集群 Pod ⽹络，⽽是使⽤该命名空间中的 UDN。如果命名空间中不存在 UDN，则 OpenShift ⽆法在该命名空间中启动任何 Pod。
- ✅ 从 OpenShift 虚拟化 4.18 开始，只能创建 UDN 作为虚拟机的 **主要⽹络接⼝**。此外，只能使⽤ **第 2 层拓扑** 来创建 UDN。
- ✅ 创建 UDN 后，OpenShift 会在命名空间中创建所有 Pod，并将 UDN 作为主要⽹络接⼝，⽽不是集群 Pod ⽹络。
- ✅ 使⽤ YAML 定义创建虚拟机时，必须将 **l2bridge 绑定插件** ⽤于虚拟机的⽹络接⼝，以将 UDN ⽤作主要⽹络接⼝。

### ⚗️ 7.8 KubeVirt 虚拟机组网方式分析

#### 7.8.1 1️⃣ 虚拟机视角下 3 种组网模式可供选择

| **模式** | **guest 网卡** | **经过 NAD/Multus** | **外部可访问？** |
| ----- | ----- | ----- | ----- |
| **1. 默认网络** | eth0 = pod 默认网络（masquerade/bridge binding） | ❌（主 CNI 直供） | ✅ 经 Service/Route |
| **2. UDN Primary** | eth0 = UDN（仅支持 primary，L2/L3 overlay 拓扑） | ✅（UDN 自动生成 NAD →  Multus） | ❌ Geneve overlay，集群内逻辑网 |
| **3. 双网卡** | eth0 = 默认网络 + eth1 = 普通 NAD 附加网络（macvlan/bridge/host-device/SR-IOV/**localnet** 等） | ✅（仅 eth1） | ✅ eth0 经 Service/Route；eth1 直连外部 |

> 说明：集群管理员可设置 CUDN（集群用户定义网络）连接多个 UDN

#### 7.8.2 2️⃣ 模式 3 中附加网卡类型可采用以下多种方式

| 附加网卡类型 | VM 支持 | 外部可访问？ | 性能 | 原理 |
| ----- | ----- | ----- | ----- | ----- |
| **host-device** | ✅ | ✅ | 最高（接近裸机） | 整个物理接口/VF 直通进 VM |
| **Linux bridge** | ✅ | ✅ | 中 | 传统 Linux 网桥，二层直连外部 |
| **macvlan / ipvlan** | ✅ | ✅ | 高 | 共享节点物理接口的 MAC/VLAN，直接接入物理网络 |
| **SR-IOV**（需额外装 operator） | ✅ | ✅ | 最高 | VF 直通，绕过内核网络栈 |
| **localnet（NNCP + NAD）** | ✅ | ✅ | 高 | NNCP 在节点上配好承载桥（如 br0-ovs + ens4），NAD 声明 networkName=physnet 匹配 ovn-bridge-mappings="physnet:br0-ovs"，OVS 逻辑 localnet 端口映射到物理 underlay |
| overlay 型 secondary UDN（Geneve） | ❌ | —— | 中 | 仅普通 pod 可用 |

#### 7.8.3 3️⃣ 模式 3 的网络流量路径

```plaintext
guest eth0（默认 pod 网络）→ 集群内 Service/Route 访问（管理面、普通业务面）
guest eth1（macvlan/host-device/SR-IOV/localnet）→ 直连物理外部网络（大流量、低时延、独立安全域）
```

#### 7.8.4 4️⃣ 模式 3 的默认 Pod 网络 + OVN-Kubernetes localnet 附加网络 **拓扑示意**

<img src="images/multus-nmstate-nncp-nad-arch.png" style="width:100%">

#### 7.8.5 5️⃣ 模式 3 的默认 Pod 网络 + OVN-Kubernetes localnet 附加网络 **网络接口示意**：可参考上图中的网络接口名称

```mermaid
graph TB
    subgraph GUEST["虚拟机 Guest OS（rhel10-external）"]
        GETH0["guest eth0（默认网络）<br/>masquerade：10.0.2.x/24，网关 10.0.2.1"]
        GETH1["guest eth1（外部网络）<br/>外部网络 IP，直连物理网"]
    end

    subgraph PODNS["virt-launcher pod netns"]
        subgraph DEFNET["默认网络链路（masquerade）"]
            TAP0["tap0 → k6t-eth0 (bridge)<br/>10.0.2.1/24"]
            NAT["nftables MASQUERADE<br/>10.0.2.0/24 → eth0"]
        end
        ETH0["eth0@if91<br/>10.10.0.5/23"]

        subgraph EXTNET["Multus 外部网络链路"]
            TAP1["tap4009f3a67ff → k6t-4009f3a67ff (bridge)"]
            NIC["4009f3a67ff-nic@if92<br/>veth pod 端"]
            DUMMY["pod4009f3a67ff<br/>dummy 占位（DOWN）"]
        end
    end

    subgraph HOST["宿主机"]
        VETH91["veth 对端@if91<br/>iface-id 绑定默认网络逻辑端口"]
        VETH92["veth 对端@if92<br/>iface-id 绑定外部网络逻辑端口"]
        BRINT["br-int (OVS)<br/>OVN 逻辑管道<br/>（两条逻辑链路的共同入口）"]

        subgraph EXIT1["出口 1：默认网络"]
            P1["patch 口<br/>patch-br-int ↔ phy-br-ex"]
            BREX["br-ex (OVS)<br/>默认网络承载桥<br/>（网关 NAT / EgressIP）"]
            ENS3["ens3 物理网卡<br/>（节点主网络）"]
        end

        subgraph EXIT2["出口 2：Multus 外部网络"]
            P2["patch 口<br/>patch-br-int ↔ phy-br0-ovs"]
            BR0["br0-ovs (OVS)<br/>physnet 承载桥<br/>ovn-bridge-mappings"]
            ENS4["ens4 物理网卡"]
        end
    end

    EXT3["外部网络 A<br/>（集群东西向流量）"]
    EXT4["外部网络 B<br/>（localnet 物理网）"]

    %% ===== 链路 1：默认网络 =====
    GETH0 --> TAP0
    TAP0 --> NAT
    NAT --> ETH0
    ETH0 -. "@if91" .- VETH91
    VETH91 --> BRINT
    BRINT --- P1
    P1 --- BREX
    BREX --- ENS3
    ENS3 --> EXT3

    %% ===== 链路 2：外部网络 =====
    GETH1 --> TAP1
    TAP1 --- NIC
    NIC -. "veth pair" .- VETH92
    VETH92 --> BRINT
    BRINT --- P2
    P2 --- BR0
    BR0 --- ENS4
    ENS4 --> EXT4

    DUMMY -. "仅登记地址" .- NIC

    classDef defnet fill:#d4f7d4,stroke:#333;
    classDef extnet fill:#fff2cc,stroke:#333;
    classDef phys fill:#dbe9f9,stroke:#333;
    classDef idle fill:#f0f0f0,stroke:#999,stroke-dasharray:5 5;
    class GETH0,TAP0,NAT,ETH0,VETH91,BRINT defnet;
    class GETH1,TAP1,NIC,VETH92 extnet;
    class P1,BREX,ENS3,P2,BR0,ENS4,EXT3,EXT4 phys;
    class DUMMY idle;
```

virt-launcher pod 的网络命名空间中通过 nftable 的 masquerade 完成了内部虚拟机地址至 pod 默认网络接口的地址转换。但在 OpenShift 中的 pod 内无 root 执行权限，无法直接在 pod 中执行 nft 查询命令。因此，直接找到此 pod，并通过底层进入其网络命名空间，再执行 nft 查询命令进行验证：

![virt-launcher-pod-masquerade-1](images/virt-launcher-pod-masquerade-1.png)

![virt-launcher-pod-masquerade-2](images/virt-launcher-pod-masquerade-2.png)

#### 7.8.6 6️⃣ 模式 2 中采用 CUDN 的 **L2 拓扑**：同一广播域中跨节点虚拟机的通信（东西向流量）

```mermaid
graph TB
    %% ========== 样式 ==========
    classDef cudnsw fill:#d4f7d4,stroke:#333;
    classDef cudnrt fill:#fff2cc,stroke:#333;
    classDef defsw fill:#dbe9f9,stroke:#333;
    classDef defrt fill:#f6d9ff,stroke:#333;
    classDef pod fill:#ffe0b3,stroke:#333;
    classDef phys fill:#e8e8e8,stroke:#333;
    classDef flow stroke:#ff0000,stroke-width:6px,color:#ff0000,font-weight:bold;

    %% ========== master01 节点层 ==========
    subgraph N1["master01 节点"]
        direction TB
        subgraph P1["virt-launcher pod：virt-launcher-sakila-web-sszk9（命名空间 createudn-web，web VM）"]
            G1["guest 网卡 eth1<br/>IP 192.168.1.5/24<br/>MAC 0a:58:c0:a8:01:05"]
            T1["tap0（master: k6t-ovn-udn1 桥）<br/>qemu virtio-net 后端"]
            K1["k6t 桥（无 IP，二层转发）"]
            V1["veth 对端@if92<br/>iface-id=createudn.web.cluster.udn.fortunate.swallow_createudn-web_virt-launcher-sakila-web-sszk9"]
        end
        BI1["br-int (OVS)"]
        GV1["geneve 隧道口 ovn-4fdd0c-0<br/>local_ip=192.168.50.10, remote_ip=192.168.50.11"]
        BX1["br-ex (OVS)"]
        PA1["patch 口对：<br/>patch-br-ex_master01-to-br-int ↔ patch-br-int-to-br-ex_master01（默认网络）<br/>patch-br-ex_cluster_udn_cluster.udn.fortunate.swallow_master01-to-br-int ↔ 对端（CUDN 专属）"]
        E31["ens3 物理网卡<br/>IP 192.168.50.10"]
        G1 --> T1
        T1 --- K1
        K1 --- V1
        V1 --> BI1
        BI1 --- GV1
        BX1 --- PA1
        BX1 --- E31
    end

    %% ========== master02 节点层 ==========
    subgraph N2["master02 节点"]
        direction TB
        subgraph P2["virt-launcher pod：virt-launcher-sakila-db-mpq7b（命名空间 createudn-db，db VM）"]
            G2["guest 网卡 eth1<br/>IP 192.168.1.4/24<br/>MAC 0a:58:c0:a8:01:04"]
            T2["tap0（master: k6t-ovn-udn1 桥）<br/>qemu virtio-net 后端"]
            K2["k6t 桥（无 IP，二层转发）"]
            V2["veth 对端@if92<br/>iface-id=createudn.db.cluster.udn.fortunate.swallow_createudn-db_virt-launcher-sakila-db-mpq7b"]
        end
        BI2["br-int (OVS)"]
        GV2["geneve 隧道口 ovn-xxxxxxxx-0<br/>local_ip=192.168.50.11, remote_ip=192.168.50.10"]
        BX2["br-ex (OVS)<br/>masquerade 网关 169.254.0.2/17"]
        PA2["patch 口对：<br/>patch-br-ex_master02-to-br-int ↔ patch-br-int-to-br-ex_master02（默认网络）<br/>patch-br-ex_cluster_udn_cluster.udn.fortunate.swallow_master02-to-br-int ↔ 对端（CUDN 专属）"]
        E32["ens3 物理网卡<br/>IP 192.168.50.11"]
        G2 --> T2
        T2 --- K2
        K2 --- V2
        V2 --> BI2
        BI2 --- GV2
        BX2 --- PA2
        BX2 --- E32
    end

    GV1 <-->|"Geneve underlay 192.168.50.0/24"| GV2

    %% ========== CUDN 逻辑拓扑 ==========
    subgraph CUDN["CUDN 逻辑拓扑（cluster.udn.fortunate.swallow，Layer2）"]
        direction TB
        LSUDN["逻辑交换机<br/>cluster_udn_cluster.udn.fortunate.swallow_ovn_layer2_switch<br/>大二层域 192.168.1.0/24（用户子网）<br/>+ join 子网 100.65.0.0/16（GR 互联）"]
        RTUDN["CUDN 段路由器<br/>(rtos-..._ovn_layer2_switch 对接)"]

        GRU1["逻辑路由器 GR_cluster_udn_cluster.udn.fortunate.swallow_master01<br/>(CUDN 网关路由器)"]
        GRU2["逻辑路由器 GR_cluster_udn_cluster.udn.fortunate.swallow_master02<br/>(CUDN 网关路由器)"]

        EXTU1["逻辑交换机 ext_cluster_udn_cluster.udn.fortunate.swallow_master01"]
        EXTU2["逻辑交换机 ext_cluster_udn_cluster.udn.fortunate.swallow_master02"]

        VMWEBP["端口 createudn.web.cluster.udn.fortunate.swallow_createudn-web_virt-launcher-sakila-web-sszk9<br/>192.168.1.5 (type: remote → master02/03)"]
        VMDBP["端口 createudn.db.cluster.udn.fortunate.swallow_createudn-db_virt-launcher-sakila-db-mpq7b<br/>192.168.1.4（本地）"]
        MGMT1["端口 k8s-cluster_udn_cluster.udn.fortunate.swallow_master01<br/>192.168.1.2（master01 节点管理口）"]
        STORM3["端口 stor-cluster_udn_cluster.udn.fortunate.swallow_master03<br/>100.65.0.2/16 (type: remote, MAC 0a:58:64:41:00:02)"]

        LSUDN ---|"端口对 stor-/rtos-cluster_udn_cluster.udn.fortunate.swallow_ovn_layer2_switch"| RTUDN
        LSUDN ---|"端口 stor-..._master01（截图截断，推断 100.65.0.1/16）<br/>附加 anycast 网关 192.168.1.1"| GRU1
        LSUDN ---|"端口 stor-..._master02 100.65.0.3/16 (type: remote)<br/>附加 anycast 网关 192.168.1.1"| GRU2
        LSUDN --- STORM3
        GRU1 ---|"端口 etor-GR_cluster_udn_cluster.udn.fortunate.swallow_master01（交换机侧）<br/>↔ rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master01（路由器侧，IP 169.254.0.11）"| EXTU1
        GRU2 ---|"端口 etor-GR_cluster_udn_cluster.udn.fortunate.swallow_master02<br/>↔ rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master02"| EXTU2
    end

    %% ========== 默认网络逻辑拓扑 ==========
    subgraph DEF["默认网络逻辑拓扑"]
        direction TB
        SWM1["逻辑交换机 master01（默认网络节点交换机）"]
        SWM2["逻辑交换机 master02（默认网络节点交换机）"]
        OCR["逻辑路由器 ovn_cluster_router"]
        JOIN["逻辑交换机 join<br/>(100.64.0.0/16 默认 join 子网)"]
        GRM1["逻辑路由器 GR_master01"]
        GRM2["逻辑路由器 GR_master02"]
        EXTM1["逻辑交换机 ext_master01"]
        EXTM2["逻辑交换机 ext_master02"]
        TSW["逻辑交换机 transit_switch<br/>100.88.0.0/16<br/>端口 tstor-master01（rtots-master01，100.88.0.1）<br/>tstor-master02（remote，100.88.0.3）<br/>tstor-master03（remote，100.88.0.2）"]

        SWM1 ---|"端口 stor-master01 ↔ rtos-master01"| OCR
        SWM2 ---|"端口 stor-master02 ↔ rtos-master02"| OCR
        OCR ---|"端口 rtoj-ovn_cluster_router ↔ jtor-ovn_cluster_router"| JOIN
        JOIN ---|"端口 rtoj-GR_master01 ↔ jtor-GR_master01"| GRM1
        JOIN ---|"端口 rtoj-GR_master02 ↔ jtor-GR_master02"| GRM2
        GRM1 ---|"端口 etor-GR_master01 ↔ rtoe-GR_master01"| EXTM1
        GRM2 ---|"端口 etor-GR_master02 ↔ rtoe-GR_master02"| EXTM2
        TSW ---|"tstor- 端口（GR 间骨干，服务 EgressIP）"| GRM1
        TSW ---|"tstor- 端口"| GRM2
    end

    %% ========== 物理网络 ==========
    subgraph PHYS["物理网络"]
        U1["underlay 网络 192.168.50.0/24<br/>(节点互联/Geneve 承载)"]
        EXT["外部网络 / 集群南北向出口"]
    end

    %% ========== 端口绑定关系（OVS ↔ 逻辑拓扑） ==========
    V1 -.->|"iface-id 绑定（CUDN 端口）"| LSUDN
    V2 -.->|"iface-id 绑定（CUDN 端口）"| LSUDN
    BI1 -.->|"iface-id=k8s-<pod>（默认网络端口）"| SWM1
    BI2 -.->|"iface-id=k8s-<pod>（默认网络端口）"| SWM2
    EXTU1 ---|"localnet 端口 br-ex_cluster_udn_cluster.udn.fortunate.swallow_master01<br/>+ 专属 patch"| PA1
    EXTU2 ---|"localnet 端口 br-ex_cluster_udn_cluster.udn.fortunate.swallow_master02<br/>+ 专属 patch"| PA2
    EXTM1 ---|"localnet 端口 br-ex_master01 + patch"| PA1
    EXTM2 ---|"localnet 端口 br-ex_master02 + patch"| PA2
    E31 --> U1
    E32 --> U1
    U1 --> EXT

    %% ========== 东西向流量路径（web VM → db VM，纯二层） ==========
    G1 ==>|"①"| T1
    T1 ==>|"②"| K1
    K1 ==>|"③"| V1
    V1 ==>|"④ br-int"| BI1
    BI1 ==>|"⑤ 进入 CUDN L2 交换机"| LSUDN
    LSUDN ==>|"⑥ MAC 查表 → Geneve 直达（不经路由器）"| GV1
    GV1 ==>|"⑦ 隧道"| GV2
    GV2 ==>|"⑧ 解封装回交换机"| BI2
    BI2 ==>|"⑨"| V2
    V2 ==>|"⑩"| K2
    K2 ==>|"⑪"| T2
    T2 ==>|"⑫ 送达 db VM"| G2

    %% ========== 南北向流量路径（VM → 外部，经 GR 双 SNAT） ==========
    G2 -.->|"南北向：→ anycast 网关 192.168.1.1（本地 GR）→ GR SNAT 169.254.x → ext → br-ex → SNAT 节点 IP → ens3"| GRU2

    class LSUDN,EXTU1,EXTU2 cudnsw;
    class RTUDN,GRU1,GRU2 cudnrt;
    class SWM1,SWM2,JOIN,EXTM1,EXTM2,TSW defsw;
    class OCR,GRM1,GRM2 defrt;
    class G1,T1,K1,V1,G2,T2,K2,V2 pod;
    class BI1,BI2,GV1,GV2,BX1,BX2,PA1,PA2,E31,E32,U1,EXT phys;
    class G1,T1,K1,V1,BI1,LSUDN,GV1,GV2,BI2,V2,K2,T2,G2 flow;
```

#### 7.8.7 7️⃣ 模式 2 中采用 CUDN 的 **L3 拓扑**：不同广播域中跨节点虚拟机的通信（东西向流量）

```mermaid
graph TB
    %% ========== 样式 ==========
    classDef flow_red stroke:#ff0000,stroke-width:6px,color:#ff0000,font-weight:bold;
    classDef cudnsw fill:#d4f7d4,stroke:#333;
    classDef cudnrt fill:#fff2cc,stroke:#333;
    classDef defsw fill:#dbe9f9,stroke:#333;
    classDef defrt fill:#f6d9ff,stroke:#333;
    classDef pod fill:#ffe0b3,stroke:#333;
    classDef phys fill:#e8e8e8,stroke:#333;

    %% ========== master01 节点层 ==========
    subgraph N1["master01 节点"]
        direction TB
        subgraph P1["virt-launcher pod（web VM）"]
            G1["guest eth1<br/>IP 192.168.1.11/24，默认网关 192.168.1.1"]
            T1["tap0（qemu virtio-net 后端）<br/>master: k6t 桥"]
            V1["veth 对端@if92<br/>iface-id=createudn.web.cluster.udn.fortunate.swallow_createudn-web_virt-launcher-sakila-web-sszk9"]
        end
        BI1["br-int (OVS)"]
        GV1["geneve 隧道口 ovn-4fdd0c-0<br/>local_ip=192.168.50.10, remote_ip=192.168.50.11"]
        BX1["br-ex (OVS)<br/>节点 IP 192.168.50.10（shared-gateway 模式：IP 在 br-ex 内部口）"]
        PA1["patch 口对：<br/>patch-br-ex_master01-to-br-int ↔ patch-br-int-to-br-ex_master01（默认网络）<br/>patch-br-ex_cluster_udn_cluster.udn.fortunate.swallow_master01-to-br-int ↔ 对端（CUDN 专属）"]
        E31["ens3 物理网卡"]
        G1 --> T1
        T1 --- V1
        V1 --> BI1
        BI1 --- GV1
        BX1 --- PA1
        BX1 --- E31
    end

    %% ========== master02 节点层 ==========
    subgraph N2["master02 节点"]
        direction TB
        subgraph P2["virt-launcher pod（db VM）"]
            G2["guest eth1<br/>IP 192.168.2.11/24，默认网关 192.168.2.1"]
            T2["tap0（qemu virtio-net 后端）<br/>master: k6t 桥"]
            V2["veth 对端@if92<br/>iface-id=createudn.db.cluster.udn.fortunate.swallow_createudn-db_virt-launcher-sakila-db-mpq7b"]
        end
        BI2["br-int (OVS)"]
        GV2["geneve 隧道口 ovn-xxxxxxxx-0<br/>local_ip=192.168.50.11, remote_ip=192.168.50.10"]
        BX2["br-ex (OVS)<br/>节点 IP 192.168.50.11（shared-gateway 模式）"]
        PA2["patch 口对：<br/>patch-br-ex_master02-to-br-int ↔ patch-br-int-to-br-ex_master02（默认网络）<br/>patch-br-ex_cluster_udn_cluster.udn.fortunate.swallow_master02-to-br-int ↔ 对端（CUDN 专属）"]
        E32["ens3 物理网卡"]
        G2 --> T2
        T2 --- V2
        V2 --> BI2
        BI2 --- GV2
        BX2 --- PA2
        BX2 --- E32
    end

    GV1 <-->|"Geneve underlay 192.168.50.0/24"| GV2

    %% ========== CUDN 逻辑拓扑（双网段 = Layer3：每子网一座逻辑交换机） ==========
    subgraph CUDN["CUDN 逻辑拓扑（cluster.udn.fortunate.swallow）"]
        direction TB
        LSUDN1["逻辑交换机：cluster_udn_cluster.udn.fortunate.swallow_ovn_layer2_switch（子网1）<br/>192.168.1.0/24，anycast 网关 192.168.1.1（每个节点 GR 均携带）"]
        LSUDN2["逻辑交换机：cluster_udn_cluster.udn.fortunate.swallow_ovn_layer2_switch（子网2）<br/>192.168.2.0/24，anycast 网关 192.168.2.1"]
        GRU1["逻辑路由器：GR_cluster_udn_cluster.udn.fortunate.swallow_master01（master01 网关路由器）<br/>子网1 侧端口 stor-..._master01：joinIP 100.65.0.1/16 + 附加地址 192.168.1.1<br/>ext 侧端口 rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master01：169.254.0.11"]
        GRU2["逻辑路由器：GR_cluster_udn_cluster.udn.fortunate.swallow_master02（master02 网关路由器）<br/>子网2 侧端口 stor-..._master02：joinIP 100.65.0.3/16 + 附加地址 192.168.2.1<br/>ext 侧端口 rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master02：169.254.0.x"]
        EXTU1["逻辑交换机：ext_cluster_udn_cluster.udn.fortunate.swallow_master01<br/>localnet 端口 br-ex_cluster_udn_cluster.udn.fortunate.swallow_master01 → 物理 br-ex（专属 patch）"]
        EXTU2["逻辑交换机：ext_cluster_udn_cluster.udn.fortunate.swallow_master02<br/>localnet 端口 br-ex_cluster_udn_cluster.udn.fortunate.swallow_master02 → 物理 br-ex（专属 patch）"]

        LSUDN1 ---|"网关 192.168.1.1 = GRU1 在子网1 的 LRP（anycast）"| GRU1
        LSUDN2 ---|"网关 192.168.2.1 = GRU2 在子网2 的 LRP（anycast）"| GRU2
        GRU1 ---|"端口 etor-GR_cluster_udn_cluster.udn.fortunate.swallow_master01 ↔ rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master01"| EXTU1
        GRU2 ---|"端口 etor-GR_cluster_udn_cluster.udn.fortunate.swallow_master02 ↔ rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master02"| EXTU2
    end

    %% ========== 默认网络逻辑拓扑 ==========
    subgraph DEF["默认网络逻辑拓扑"]
        direction TB
        SWM1["逻辑交换机：master01（默认网络节点交换机）"]
        SWM2["逻辑交换机：master02（默认网络节点交换机）"]
        OCR["逻辑路由器：ovn_cluster_router"]
        JOIN["逻辑交换机：join（100.64.0.0/16）"]
        GRM1["逻辑路由器：GR_master01"]
        GRM2["逻辑路由器：GR_master02"]
        EXTM1["逻辑交换机：ext_master01"]
        EXTM2["逻辑交换机：ext_master02"]
        TSW["逻辑交换机：transit_switch（100.88.0.0/16）<br/>tstor-master01（rtots-master01，100.88.0.1）/ tstor-master02（remote）/ tstor-master03（remote）"]

        SWM1 ---|"端口 stor-master01 ↔ rtos-master01"| OCR
        SWM2 ---|"端口 stor-master02 ↔ rtos-master02"| OCR
        OCR ---|"端口 rtoj-ovn_cluster_router ↔ jtor-ovn_cluster_router"| JOIN
        JOIN ---|"端口 rtoj-GR_master01 ↔ jtor-GR_master01"| GRM1
        JOIN ---|"端口 rtoj-GR_master02 ↔ jtor-GR_master02"| GRM2
        GRM1 ---|"端口 etor-GR_master01 ↔ rtoe-GR_master01"| EXTM1
        GRM2 ---|"端口 etor-GR_master02 ↔ rtoe-GR_master02"| EXTM2
        TSW ---|"tstor- 端口（默认网络 GR 间骨干，服务 EgressIP）"| GRM1
        TSW ---|"tstor- 端口"| GRM2
    end

    %% ========== 物理网络 ==========
    subgraph PHYS["物理网络"]
        U1["underlay 网络 192.168.50.0/24<br/>节点互联 / Geneve 隧道承载"]
        EXT["外部网络 / 集群南北向出口"]
    end

    %% ========== 端口绑定关系 ==========
    V1 -.->|"iface-id 绑定（CUDN 子网1 端口）"| LSUDN1
    V2 -.->|"iface-id 绑定（CUDN 子网2 端口）"| LSUDN2
    BI1 -.->|"iface-id=k8s-<pod>（默认网络端口）"| SWM1
    BI2 -.->|"iface-id=k8s-<pod>（默认网络端口）"| SWM2
    EXTU1 ---|"localnet 口 + CUDN 专属 patch"| PA1
    EXTM1 ---|"localnet 口 br-ex_master01 + patch"| PA1
    EXTU2 ---|"localnet 口 + CUDN 专属 patch"| PA2
    EXTM2 ---|"localnet 口 br-ex_master02 + patch"| PA2
    E31 --> U1
    E32 --> U1
    U1 --> EXT

    %% ========== 红色流量路径：web VM（192.168.1.x）→ db VM（192.168.2.x）跨节点跨网段 ==========
    G1 ==>|"① 跨网段包 dst=192.168.2.11，发往本网关 192.168.1.1"| T1
    T1 ==>|"②"| V1
    V1 ==>|"③ 进入 br-int"| BI1
    BI1 ==>|"④ 进入 CUDN 子网1 逻辑交换机"| LSUDN1
    LSUDN1 ==>|"⑤ L3 转发：dst 非本子网 → 命中网关，送本节点 GR"| GRU1
    GRU1 ==>|"⑥ GR 查路由：192.168.2.0/24 在对端节点 → next-hop 对端 joinIP 100.65.0.3，封装 Geneve"| GV1
    GV1 ==>|"⑦ underlay 192.168.50.0/24（ens3）"| GV2
    GV2 ==>|"⑧ 解封装，命中对端 GR"| GRU2
    GRU2 ==>|"⑨ 从网关 192.168.2.1 侧路由回子网2 交换机"| LSUDN2
    LSUDN2 ==>|"⑩ 二层寻址 db VM MAC → 出端口"| BI2
    BI2 ==>|"⑪"| V2
    V2 ==>|"⑫"| T2
    T2 ==>|"⑬ 送达 db VM（192.168.2.11）"| G2

    class LSUDN1,LSUDN2,EXTU1,EXTU2 cudnsw;
    class GRU1,GRU2 cudnrt;
    class SWM1,SWM2,JOIN,EXTM1,EXTM2,TSW defsw;
    class OCR,GRM1,GRM2 defrt;
    class G1,T1,V1,G2,T2,V2 pod;
    class BI1,BI2,GV1,GV2,BX1,BX2,PA1,PA2,E31,E32,U1,EXT phys;
    class G1,T1,V1,BI1,LSUDN1,GRU1,GV1,GV2,GRU2,LSUDN2,BI2,V2,T2,G2 flow_red;
```

#### 7.8.8 8️⃣ 模式 2 中采用 CUDN 的 **L3 拓扑**：虚拟机访问集群外部（南北向流量）

```mermaid
graph TB
    %% ========== 样式 ==========
    classDef flow_out stroke:#ff0000,stroke-width:6px,color:#ff0000,font-weight:bold;
    classDef flow_l2 stroke:#ff9900,stroke-width:4px,stroke-dasharray:5 5,color:#ff9900;
    classDef cudnsw fill:#d4f7d4,stroke:#333;
    classDef cudnrt fill:#fff2cc,stroke:#333;
    classDef defsw fill:#dbe9f9,stroke:#333;
    classDef defrt fill:#f6d9ff,stroke:#333;
    classDef pod fill:#ffe0b3,stroke:#333;
    classDef phys fill:#e8e8e8,stroke:#333;

    %% ========== master01 节点层 ==========
    subgraph N1["master01 节点"]
        direction TB
        subgraph P1["virt-launcher pod（web VM）"]
            G1["guest eth1<br/>IP 192.168.1.5/24，网关 192.168.1.1"]
            T1["tap0 → k6t 桥（二层转发）"]
            V1["veth 对端@if92<br/>iface-id=createudn.web.cluster.udn.fortunate.swallow_createudn-web_virt-launcher-sakila-web-sszk9"]
        end
        BI1["br-int (OVS)"]
        GV1["geneve 隧道口 ovn-4fdd0c-0<br/>local_ip=192.168.50.10"]
        BX1["br-ex (OVS)<br/>节点 IP 192.168.50.10（shared-gateway：IP 在 br-ex 内部口）"]
        PA1["patch 口对：<br/>patch-br-ex_cluster_udn_cluster.udn.fortunate.swallow_master01-to-br-int ↔ 对端（CUDN 专属）<br/>patch-br-ex_master01-to-br-int ↔ patch-br-int-to-br-ex_master01（默认网络）"]
        E31["ens3 物理网卡<br/>无 IP（桥接入 br-ex）"]
        G1 --> T1
        T1 --- V1
        V1 --> BI1
        BI1 --- GV1
        BX1 --- PA1
        BX1 --- E31
    end

    %% ========== master02 节点层 ==========
    subgraph N2["master02 节点"]
        direction TB
        subgraph P2["virt-launcher pod（db VM）"]
            G2["guest eth1<br/>IP 192.168.1.4/24"]
            T2["tap0 → k6t 桥（二层转发）"]
            V2["veth 对端@if92<br/>iface-id=createudn.db.cluster.udn.fortunate.swallow_createudn-db_virt-launcher-sakila-db-mpq7b"]
        end
        BI2["br-int (OVS)"]
        GV2["geneve 隧道口<br/>local_ip=192.168.50.11"]
        BX2["br-ex (OVS)<br/>节点 IP 192.168.50.11"]
        E32["ens3 物理网卡（无 IP）"]
        G2 --> T2
        T2 --- V2
        V2 --> BI2
        BI2 --- GV2
        BX2 --- E32
    end

    GV1 <-->|"Geneve underlay 192.168.50.0/24"| GV2

    %% ========== CUDN 逻辑拓扑 ==========
    subgraph CUDN["CUDN 逻辑拓扑（两套节点共用一张）"]
        LSUDN["逻辑交换机：cluster_udn_cluster.udn.fortunate.swallow_ovn_layer2_switch<br/>大二层域 192.168.1.0/24 + join 子网 100.65.0.0/16"]
        GRU1["逻辑路由器：GR_cluster_udn_cluster.udn.fortunate.swallow_master01"]
        GRU2["逻辑路由器：GR_cluster_udn_cluster.udn.fortunate.swallow_master02"]
        EXTU1["逻辑交换机：ext_cluster_udn_cluster.udn.fortunate.swallow_master01"]
        EXTU2["逻辑交换机：ext_cluster_udn_cluster.udn.fortunate.swallow_master02"]

        LSUDN ---|"端口 stor-..._master01（交换机侧）↔ rtos-...（路由器侧）<br/>joinIP 100.65.0.1/16 + 附加 anycast 网关 192.168.1.1"| GRU1
        LSUDN ---|"端口 stor-..._master02 100.65.0.3/16 (type: remote)"| GRU2
        GRU1 ---|"端口 rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master01<br/>IP: 169.254.0.11（masquerade）"| EXTU1
        GRU2 ---|"端口 rtoe-GR_cluster_udn_cluster.udn.fortunate.swallow_master02"| EXTU2
    end

    %% ========== 默认网络逻辑拓扑 ==========
    subgraph DEF["默认网络逻辑拓扑"]
        SWM1["逻辑交换机：master01（默认网络节点交换机）"]
        SWM2["逻辑交换机：master02（默认网络节点交换机）"]
        OCR["逻辑路由器：ovn_cluster_router"]
        JOIN["逻辑交换机：join（100.64.0.0/16）"]
        GRM1["逻辑路由器：GR_master01"]
        GRM2["逻辑路由器：GR_master02"]
        EXTM1["逻辑交换机：ext_master01"]
        EXTM2["逻辑交换机：ext_master02"]
        TSW["逻辑交换机：transit_switch（100.88.0.0/16）"]

        SWM1 ---|"stor-master01 ↔ rtos-master01"| OCR
        SWM2 ---|"stor-master02 ↔ rtos-master02"| OCR
        OCR ---|"rtoj-ovn_cluster_router ↔ jtor-ovn_cluster_router"| JOIN
        JOIN ---|"rtoj-GR_master01 ↔ jtor-GR_master01"| GRM1
        JOIN ---|"rtoj-GR_master02 ↔ jtor-GR_master02"| GRM2
        GRM1 ---|"etor-GR_master01 ↔ rtoe-GR_master01"| EXTM1
        GRM2 ---|"etor-GR_master02 ↔ rtoe-GR_master02"| EXTM2
        TSW ---|"tstor- 端口（GR 间骨干）"| GRM1
        TSW ---|"tstor- 端口"| GRM2
    end

    %% ========== 物理网络 ==========
    subgraph PHYS["物理网络"]
        U1["underlay 网络 192.168.50.0/24"]
        EXT["外部网络 / Internet"]
    end

    %% ========== 端口绑定关系 ==========
    BI1 -.->|"iface-id 绑定：createudn.web_...-sszk9（192.168.1.5）"| LSUDN
    BI2 -.->|"iface-id 绑定：createudn.db_...-mpq7b（192.168.1.4）"| LSUDN
    BI1 -.->|"iface-id=k8s-<pod>（默认网络）"| SWM1
    BI2 -.->|"iface-id=k8s-<pod>（默认网络）"| SWM2
    EXTU1 ---|"localnet 口 br-ex_cluster_udn_..._master01 + CUDN 专属 patch"| PA1
    EXTM1 ---|"localnet 口 br-ex_master01 + patch"| PA1
    E31 --> U1
    E32 --> U1
    U1 --> EXT

    %% ========== 路径 1（红色加粗）：web VM → 外部网络（南北向） ==========
    G1 ==>|"① 访问外网，发给网关 192.168.1.1"| T1
    T1 ==>|"②"| V1
    V1 ==>|"③ br-int"| BI1
    BI1 ==>|"④ 进入 CUDN L2 交换机"| LSUDN
    LSUDN ==>|"⑤ 命中 anycast 网关"| GRU1
    GRU1 ==>|"⑥ SNAT#1：192.168.1.5 → 169.254.0.x（masquerade），从 rtoe 口出"| EXTU1
    EXTU1 ==>|"⑦ localnet 口经专属 patch"| PA1
    PA1 ==>|"⑧ 到物理 br-ex"| BX1
    BX1 ==>|"⑨ SNAT#2：169.254.0.x → 192.168.50.10（节点 IP），出 ens3"| E31
    E31 ==>|"⑩ underlay"| U1
    U1 ==>|"⑪ 到达外部网络"| EXT

    %% ========== 路径 2（橙色虚线）：web VM → db VM（东西向，同网段不过 GR） ==========
    G1 -.->|"①"| T1
    T1 -.->|"②"| V1
    V1 -.->|"③"| BI1
    BI1 -.->|"④ MAC 查表"| LSUDN
    LSUDN -.->|"⑤ 走 Geneve 隧道直达对端"| GV1
    GV1 -.->|"⑥ underlay"| GV2
    GV2 -.->|"⑦ 解封装回交换机"| BI2
    BI2 -.->|"⑧"| V2
    V2 -.->|"⑨"| T2
    T2 -.->|"⑩ 送达 db VM"| G2

    class LSUDN,EXTU1,EXTU2 cudnsw;
    class GRU1,GRU2 cudnrt;
    class SWM1,SWM2,JOIN,EXTM1,EXTM2,TSW defsw;
    class OCR,GRM1,GRM2 defrt;
    class G1,T1,V1,G2,T2,V2 pod;
    class BI1,BI2,GV1,GV2,BX1,BX2,PA1,E31,E32,U1,EXT phys;
    class G1,T1,V1,BI1,LSUDN,GRU1,EXTU1,PA1,BX1,E31,U1,EXT flow_out;
    class G2,T2,V2,BI2,GV1,GV2 flow_l2;
```

### 🌾 7.9 总结：OVN 逻辑对象全览表

**OVN 逻辑交换机**：

| 名称 | 所属网络 | 关键地址 | 功能 |
| ----- | ----- | ----- | ----- |
| cluster_udn_cluster.udn.fortunate.swallow_ovn_layer2_switch | CUDN（唯一） | 192.168.1.0/24（用户大二层）+ 100.65.0.0/16（GR join 子网共存于同一广播域）| 	CUDN 的大二层交换机，跨全部节点/命名空间；承载 VM 端口、k8s- 节点管理口、每节点 GR 的 stor- 端口——东西向流量的中枢 |
| ext_cluster_udn_cluster.udn.fortunate.swallow_master01/02 | CUDN（每节点一座） | 无独立网段（二层转接）| CUDN 每节点的"外部交换机"：localnet 端口对接物理 br-ex（经专属 patch），etor 端口接本节点 GR——CUDN 南北向出口 |
| master01 / master02 | 默认网络（每节点一座）| 各节点 pod 子网（如 10.10.0.0/23） | 默认网络的节点交换机，承载本节点 pod 端口，东西向跨节点走 ovn_cluster_router 路由 |
| ext_master01/02 | 默认网络（每节点一座） | 无 | 默认网络的节点外部交换机：localnet 口接 br-ex（普通 patch），etor 接 GR_masterXX——默认网络南北向出口 |
| join | 默认网络（集群一座） | 100.64.0.0/16（默认 join 子网） | 连接 ovn_cluster_router 与各节点 GR_masterXX 的转接交换机——集群路由器到节点网关的 "走廊" |
| transit_switch | 默认网络（集群一座） | 100.88.0.0/16 | 互联所有默认网络 GR（tstor- 端口，每节点 100.88.0.x）—— 为 EgressIP 等功能提供 GR 间骨干；与 CUDN 无关 |

**OVN 逻辑路由器**：

| 名称 | 所属网络 | 关键端口 | 功能 |
| ----- | ----- | ----- | ----- |
| GR_cluster_udn_cluster.udn.fortunate.swallow_master01/02 | CUDN（每节点一座） | stor-..._masterXX（在 L2 交换机上，joinIP 100.65.0.x）+ rtoe-GR_...（在 ext 交换机上） | CUDN 每节点的网关路由器：东西向负责 VM 跨节点路由（经对端 joinIP + SNAT/conntrack）；南北向负责出 CUDN 的转发，经 ext→br-ex→ens3 时做 SNAT 到节点 IP |
| GR_master01/02 | 默认网络（每节点一座） | rtoj-（join 侧）、rtoe-（ext 侧）、rtots-（transit 侧） | 默认网络每节点网关路由器：pod 出集群 SNAT、NodePort/EgressIP 落地 |
| ovn_cluster_router | 默认网络（集群一座） | rtos-masterXX（各节点交换机）、rtoj-ovn_cluster_router（join 侧） | 默认网络的集群中心路由器：跨节点 pod 子网路由、Service 集群内路由 |
| cluster_udn_..._ovn_layer2_switch（路由器，与交换机同名基） | CUDN | rtos-..._ovn_layer2_switch（在 L2 交换机上，与 stor- 成对） | CUDN 段路由接入点（anycast 网关/段间路由的实现载体，L2 拓扑下不承载用户子网间路由） |

## 🔥 8. OpenShift 集群网络类型

| 网络类型 | 默认集成 | 实现方式 | 关键资源 / 配置 | 外部访问方式 |
| ----- | ----- | ----- | ----- | ----- |
| **Service SDN 网络** | ✅ | OVN-Kubernetes（OVN Load\_Balancer 流表取代 kube-proxy，无 iptables/IPVS 规则） | Service、EndpointSlice；流表存于 OVN NB DB `Load_Balancer` 表 | ① **Ingress Controller（即 OpenShift Router，HAProxy）**：HTTP/HTTPS 七层路由，Routes 对象 <br> ② **LoadBalancer 类型 Service**：云上走 CCM 调云 LB；裸金属/虚机化走 **MetalLB**（L2/BGP）<br> ③ NodePort：直连节点端口 |
| **Pod SDN 网络** | ✅ | OVN-Kubernetes（Geneve 隧道 + OVS 流表；4.12 起默认，OpenShiftSDN 已废弃） | 节点子网分配、`k8s.ovn.org/pod-networks` 注解、br-int/br-ex、ovn-k8s-mp0 | 不直接对外：入向必须经过 Service；出向经 SNAT（可配 EgressIP 固定出口地址） |
| **UDN 网络** | ✅（4.17 Tech Preview → 4.18 GA） | OVN-Kubernetes 提供的 UserDefinedNetwork CRD（底层仍走 OVN 逻辑交换机/路由器） | UserDefinedNetwork CR、NetworkAttachmentDefinition；注解 `k8s.ovn.org/pod-networks` | Primary UDN：支持 Service（ClusterIP 由 OVN LB 提供，LoadBalancer 可用 MetalLB）；Secondary UDN：仅供集群内/二层互通，无外部访问能力 |
| **辅助网络** | ✅（Multus 元插件默认随集群安装） | Multus CNI（元插件）+ 各 CNI 插件：<br> ✅ ovn-k8s-cni-overlay（与 Pod 网络同栈）<br> ✅ bridge、host-device、macvlan、ipvlan <br> ❌ SR-IOV：默认不带，需额外安装 **SR-IOV Network Operator** | **NAD**（NetworkAttachmentDefinition）：定义附加网络 <br> **NNCP / NNCE**（NodeNetworkConfigurationPolicy/Enactment）：nmstate 节点网络配置 <br> Pod 注解 `k8s.v1.cni.cncf.io/networks` 引用 | 取决于插件：<br> macvlan/ipvlan/host-device → 直接共享节点物理接口所在网络 <br> bridge → 映射节点网桥 <br> SR-IOV → VF 直通物理网络 |

## 9. OpenShift 网络策略限制流量访问

配置网络策略如下示例：

发起访问的项目为 *another-ns*，其中运行 client-another-ns 虚拟机；被访问的项目为 *network-policy*，其中运行 client 虚拟机与提供 HTTPD 服务的 httpd-server 虚拟机。需要使得 client-another-ns 虚拟机能访问 httpd-server 虚拟机，而 *network-policy* 项目中的 client 虚拟机无法访问同一项目中的 httpd-server 虚拟机。

1️⃣ 设置命名空间标签：<br>

```bash
$ oc label namespaces another-ns app=allow-http
# 发起访问的命名空间标签
$ oc label namespaces network-policy app=allow-local-http
# 被访问的命名空间标签
```

2️⃣ 声明各类网络策略：<br>

**策略1**：拒绝本命名空间中的全部入站与出站流量

```yaml
# file: deny-all-default.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  generation: 2
  name: deny-all-default
  namespace: network-policy
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

**策略2**：设置 Ingress 规则，允许不同命名空间中的 client-another-ns 虚拟机和同一命名空间中的 client 虚拟机可访问 httpd-server 虚拟机

```yaml
# file: allow-httpd-server.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  generation: 1
  name: allow-httpd-server
  namespace: network-policy
spec:
  podSelector:
    matchLabels:
      vm.kubevirt.io/name: httpd-server    #被访问的虚拟机
  policyTypes:
    - Ingress    #被访问的策略类型
  ingress:
    - from:
      - namespaceSelector:
          matchLabels:
            app: allow-http    #允许来自带有 allow-http 标签的命名空间访问
        podSelector:
          matchLabels:
            vm.kubevirt.io/name: client-another-ns    #允许名为 client-another-ns 虚拟机的访问
      - namespaceSelector:
          matchLabels:
            app: allow-local-http    #允许来自带有 allow-local-http 标签的命名空间访问
        podSelector:
          matchLabels:
            vm.kubevirt.io/name: client    #允许名为 client 虚拟机的访问
      ports:    #访问的 httpd-server 的端口
        - port: 80
          protocol: TCP
```

**策略3**：设置 Egress 规则，由于默认拒绝 network-policy 命名空间中的全部出站流量，因此，必须添加 client 虚拟机对 openshift-dns 项目和对 httpd-server 虚拟机的出站请求。

```yaml
# file: allow-curl-httpd.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-curl-httpd
  namespace: network-policy
spec:
  podSelector:
    matchLabels:
      vm.kubevirt.io/name: client    #egress 请求从 client 虚拟机发出
  policyTypes:
    - Egress    #出站的策略类型
  egress:
    - to:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: openshift-dns
            #重要：策略1中的 egress 规则会默认拒绝全部出站流量，因此，需要加上对 openshift-dns 项目的访问才能完成对域名的解析！
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
    - to:
      - podSelector:    #未加 namespaceSelector 表示同一命名空间内
          matchLabels:
            vm.kubevirt.io/name: httpd-server    #egress 规则允许对 httpd-server 的访问
      ports:
        - port: 80
          protocol: TCP
```

**策略4**：设置 route 规则

```yaml
# file: allow-ingress-from-route
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-ingress-from-route
  namespace: network-policy
spec:
  podSelector:
    matchLabels:
      vm.kubevirt.io/name: httpd-server    #被访问的虚拟机
  policyTypes:
    - Ingress    #被访问的策略类型
  ingress:
    - from:
      - namespaceSelector:
          matchLabels:
            policy-group.network.openshift.io/ingress: ''
```

3️⃣ 创建各类网络策略：<br>

```bash
$ oc apply -f deny-all-default.yaml
$ oc apply -f allow-httpd-server.yaml
$ oc apply -f allow-curl-httpd.yaml
$ oc apply -f allow-ingress-from-route
```

4️⃣ 验证连通性测试：<br>

![networkpolicy-connection-test](images/networkpolicy-connection-test.png)

## 参考链接

- [Headless Services | Kubernetes Docs](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services)
- [DNS records | KubeVirt user guide](https://kubevirt.io/user-guide/network/dns/)
- [**OpenShift 资源对象详解：Service | GitHub**](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/OpenShift%20%E8%B5%84%E6%BA%90%E5%AF%B9%E8%B1%A1%E8%AF%A6%E8%A7%A3/OpenShift%20%E8%B5%84%E6%BA%90%E5%AF%B9%E8%B1%A1%E8%AF%A6%E8%A7%A3.md#-11-service-svc-%E8%B5%84%E6%BA%90%E5%AF%B9%E8%B1%A1)
- [CNI](https://www.cni.dev/)
- [CNI - the Container Network Interface | GitHub](https://github.com/containernetworking/cni)
- [**Container Network Interface (CNI) Specification | GitHub**](https://github.com/containernetworking/cni/blob/spec-v1.0.0/SPEC.md)
- [Multus-CNI | GitHub](https://github.com/k8snetworkplumbingwg/multus-cni)
- [OVN-Kubernetes network plugin | Red Hat Docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/ovn-kubernetes_network_plugin/index)
- [**Pod Creation Workflow | OVN-Kubernetes Docs**](https://ovn-kubernetes.io/master/design/pod-creation-workflow/)
- [MetalLB on OpenShift OCP | MetalLB Docs](https://metallb.universe.tf/installation/clouds/#metallb-on-openshift-ocp)
- [Configuration | MetalLB Docs](https://metallb.universe.tf/configuration/)
- [Networking overview | Red Hat Docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/networking_overview/index)
- [Multiple networks | Red Hat Docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html-single/multiple_networks/index)
- [Network Policies | Kubernetes Docs](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
